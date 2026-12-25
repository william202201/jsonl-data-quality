[中文](README.md) | **English**

# JSONL Data Quality Checker

A zero-dependency Python CLI for auditing JSONL datasets against configurable rules—checking missing fields, type errors, duplicates, length bounds, and LLM-specific issues (conflicting answers, echoed prompts, and AI boilerplate)—and exporting traceable CSV issue logs alongside JSON, Markdown, and offline HTML reports.

[![CI](https://github.com/william202201/jsonl-data-quality/actions/workflows/ci.yml/badge.svg)](https://github.com/william202201/jsonl-data-quality/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB)
![License](https://img.shields.io/badge/license-MIT-green)

*Personal project created in October 2026. Includes a synthetic demo dataset and a reproducible real-world benchmark on a public 51k Chinese instruction dataset.*

![Report Preview](docs/report.png)

## Real-World Dataset Benchmark

Tested on 51,179 public Chinese instruction-tuning records (Chinese Alpaca):

| Records | Problem Lines | Conflicting Answers | Echoed Responses | Empty Answers | Median Runtime (5 runs) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 51,179 | 182 (0.36%)* | 12 | 141 | 28 | 5.2 s |

*\*Total includes 1 additional `too_short` instruction (`12 + 141 + 28 + 1 = 182`).*

See [docs/benchmark-alpaca-zh.md](docs/benchmark-alpaca-zh.md) for reproduction commands, issue breakdown, and how the rules were iteratively refined on real data.

## One-Command Quick Start

Requires Python 3.11+ using the **Python standard library only** (no `pandas` or external database required).

```bash
git clone https://github.com/william202201/jsonl-data-quality.git
cd jsonl-data-quality
python -m jsonl_quality --input examples/sample.jsonl --output outputs/demo
```

Open `outputs/demo/report.html` in a browser or `issues.csv` in Excel. Pre-generated demo outputs are also committed under [`examples/output`](examples/output).

The built-in sample (`examples/sample.jsonl`) contains 94 physical lines (80 clean records, 14 problem lines) intentionally seeded with missing fields, nulls, type errors, out-of-bounds lengths, invalid enum labels, duplicate keys, normalized content duplicates, malformed JSON, non-object JSON, and blank lines.

## Custom Data & CI Automation

```bash
# Audit multiple files with a shared cross-file duplicate index
python -m jsonl_quality --input batch_a.jsonl batch_b.jsonl --output outputs/check

# Apply custom rules and return exit code 1 when issues are found
python -m jsonl_quality --input my_data.jsonl --rules my_rules.json --fail-on-issues

# Optional: install the `jsonl-quality` console script
python -m pip install -e .
jsonl-quality --input examples/sample.jsonl

# Benchmark on the 51k Chinese Alpaca dataset with LLM content checks enabled
python scripts/download_alpaca_zh.py
python -m jsonl_quality --input data/alpaca_zh_51k.jsonl --rules examples/rules_alpaca_zh.json --output outputs/alpaca_zh

# Run the test suite
python -m unittest discover -s tests -v
```

| Exit Code | Meaning |
| --- | --- |
| `0` | Scan completed (default mode returns `0` even when data issues exist) |
| `1` | Scan completed and issues were detected (only when `--fail-on-issues` is set) |
| `2` | Input, rule configuration, or runtime error (see `stderr`) |

Source files are never modified, deleted, or auto-repaired. Outputs are generated in a temporary directory and moved into place file-by-file with `summary.json` written last (not a cross-file atomic transaction). Always check the exit code before consuming outputs.

## Output Artifacts

| File | Purpose |
| --- | --- |
| `issues.csv` | One issue per row: `file`, `line`, `code`, `field`, `message`, `first_file`, `first_line` |
| `summary.json` | Machine-readable counts, per-file stats, rule snapshot, and length-unit metadata |
| `summary.md` | Concise Markdown summary ready to paste into delivery reports |
| `report.html` | Offline HTML preview with zero external scripts or CDNs |

Reports record locations and issue codes only—raw prompt/response bodies are never copied into outputs. Duplicate basenames across inputs are labeled as `input1:filename` without leaking absolute paths. CSV output neutralizes spreadsheet formula prefixes, and HTML escapes all dynamic text.

## Rule Configuration

The built-in default rules live in [`jsonl_quality/default_rules.json`](jsonl_quality/default_rules.json):

```json
{
  "fields": {
    "id": {"type": "string", "required": true, "min_length": 1, "max_length": 80},
    "input": {"type": "string", "required": true, "min_length": 5, "max_length": 2000},
    "output": {"type": "string", "required": true, "min_length": 5, "max_length": 4000},
    "label": {"type": "string", "required": false, "enum": ["问答", "摘要", "分类"]}
  },
  "duplicate_key_fields": ["id"],
  "content_fields": ["input", "output"],
  "normalize_content": true
}
```

You can copy and customize this schema for your own fields (for example, nested dot paths like `"meta.source"` or composite keys):

- **Supported types:** `string`, `integer`, `number`, `boolean`, `array`, `object` (`bool` is rejected where `integer` or `number` is expected).
- **Nested paths:** Dot notation traverses nested JSON objects (array indices and literal dots in key names are not supported).
- **Required vs. optional:** Missing, `null`, or whitespace-only strings fail `required: true`. Optional fields may be omitted, but when present must satisfy their type, enum, and length constraints (`null`/blank values raise an error unless `allow_blank: true` is set).
- **Length semantics:** `min_length` / `max_length` apply to strings (Python `len`, i.e., Unicode code points including spaces—not tokens, bytes, or grapheme clusters) and arrays (element count).
- **Strict config validation:** `enum` defines an allowlist of values. Extra undeclared fields in records are permitted, whereas unknown keys in the rules JSON raise an error so typos are never silently ignored.
- **Deduplication:** `duplicate_key_fields` supports composite business keys (indexed only when present with valid types). `content_fields` checks content duplicates using NFKC normalization, whitespace collapsing, and case folding by default (disable via `"normalize_content": false`). Length checks always run on raw values.
- **Allowing empty strings:** Set `"allow_blank": true` for fields that are legitimately empty (such as Alpaca's `input` field when no extra context is provided).

### LLM Dataset Content Checks (Optional)

Add a `content_checks` block to enable LLM-oriented heuristics (see [`examples/rules_alpaca_zh.json`](examples/rules_alpaca_zh.json) for a real configuration; note that `examples/rules_alpaca_zh.json` intentionally omits `min_cjk_ratio` because legitimate English titles/code triggered false positives on Alpaca):

```json
"content_checks": {
  "prompt_fields": ["instruction", "input"],
  "response_field": "output",
  "conflicting_answer": true,
  "echo_response": true,
  "ai_boilerplate": true,
  "min_cjk_ratio": 0.2
}
```

- `conflicting_answer`: Same prompt with a different response—links back to the first occurrence for human adjudication (already-flagged exact/normalized content duplicates are not double-counted).
- `echo_response`: Response repeats the prompt or input verbatim (case-sensitive comparison).
- `ai_boilerplate`: Flags templated AI disclaimers (e.g., "As an AI language model...").
- `min_cjk_ratio`: Flags Chinese prompts paired with almost entirely English responses (skips prompts requesting English output or code responses). Disabled unless configured.

These checks act as **review heuristics** rather than judgments of factual correctness.

## Issue Codes & Accounting Rules

| Code | Meaning |
| --- | --- |
| `missing_field` | Required field is missing, `null`, or blank |
| `invalid_type` | Field type mismatch or blank/`null` optional value |
| `too_short` / `too_long` | String or array length outside configured bounds |
| `invalid_enum` | Value not in configured `enum` allowlist |
| `duplicate_id` | Composite business key already seen |
| `duplicate_content` | Selected content fields match a prior record (raw or normalized) |
| `conflicting_answer` | Identical prompt with a different response (requires `content_checks`) |
| `echo_response` | Response copies the prompt/input verbatim (requires `content_checks`) |
| `ai_boilerplate` | Response contains templated AI disclaimer text (requires `content_checks`) |
| `low_cjk_ratio` | Chinese prompt answered almost entirely in English (requires `min_cjk_ratio`) |
| `invalid_json` | Syntax error, duplicate JSON object keys, non-finite numbers, or excessive nesting |
| `invalid_utf8` | Physical line cannot be decoded as UTF-8 |
| `not_object` | Top-level JSON value is not an object |
| `blank_line` | Empty physical line |
| `line_too_large` | Physical line exceeds `--max-line-bytes` |

A single line can trigger multiple issues, so **`total_issues` may exceed `problem_lines`**. Duplicate checks flag only subsequent occurrences while pointing to the first occurrence (which may still be counted as clean). Passing all checks means no configured rule was triggered—not semantic correctness.

Line-count invariants:

```text
total_lines = parsed_records + invalid_lines
total_lines = clean_records + problem_lines
total_issues = number of data rows in issues.csv
```

`parsed_records` counts only valid JSON objects. Blank lines, invalid UTF-8, non-objects, duplicate keys, and non-finite numbers are counted under `invalid_lines`. UTF-8 BOM on the first line, Windows CRLF line endings, and missing trailing newlines are supported.

## Architecture & Limitations

```text
JSONL physical line → bounded byte reader → strict JSON object parser
                                                  ↓
                                 field / type / length / enum validation
                                                  ↓
                               SQLite + SHA-256 key & content dedup index
                                                  ↓
                               streaming CSV writer → JSON / Markdown / HTML
```

Lines default to a 4 MiB limit (configurable via `--max-line-bytes`); oversized lines are skipped in chunks so scanning continues on the next line. Deduplication fingerprints are stored in a temporary SQLite database rather than Python RAM, with disk usage growing proportionally to unique records. The HTML preview displays the first 12 issues. SHA-256 carries theoretical collision probability, and no scale SLA is claimed for massive corpora.

Neither structural nor LLM content checks assess factual truth, semantic equivalence, copyright, or training value, and near-duplicate semantic deduplication is not performed. Input file order determines which record is treated as the "first" occurrence.

All **20 unit tests** pass locally—covering valid inputs, cross-file deduplication, Unicode length boundaries, recovery after corrupted lines, oversized lines, empty files, nested fields, invalid configs, exit codes, CSV formula escaping, and positive/negative cases for all LLM content checks. GitHub Actions runs tests and the demo audit on Python 3.11 and 3.13, uploading output artifacts.

For design notes and trade-offs, see [`docs/walkthrough.md`](docs/walkthrough.md). Licensed under the MIT License.
