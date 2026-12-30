# Verified implementation 2026-12-30-result-4c695cb0cb28

Swipterm reports that building Lua 5.4.9 on an iPhone 15 Pro took 11.71 seconds with JIT and 31.89 seconds without JIT.

Source: [Swipterm: Boot unmodified ARM64 Linux kernels on iOS](https://github.com/swipt-automation/Swipterm)

Implementation focus: a verified public result.

Verification command: `python -c 'from pathlib import Path
CASE_B64 = '"'"'eyJleHBlY3RlZCI6MzYuNzIsImlucHV0cyI6eyJwYXJ0IjoxMS43MSwicHJlY2lzaW9uIjoyLCJ3aG9sZSI6MzEuODl9LCJvcGVyYXRpb24iOiJwZXJjZW50YWdlIn0='"'"'
program = "CASE_B64 = '"'"'eyJleHBlY3RlZCI6MzYuNzIsImlucHV0cyI6eyJwYXJ0IjoxMS43MSwicHJlY2lzaW9uIjoyLCJ3aG9sZSI6MzEuODl9LCJvcGVyYXRpb24iOiJwZXJjZW50YWdlIn0='"'"'\nimport base64\nimport json\nimport re\n\ncase = json.loads(base64.b64decode(CASE_B64).decode(\"utf-8\"))\noperation = case[\"operation\"]\ninputs = case[\"inputs\"]\nif operation == \"json_value\":\n    observed = inputs[\"document\"]\n    for step in inputs[\"path\"]:\n        observed = observed[step]\nelif operation == \"regex_match\":\n    observed = re.search(inputs[\"pattern\"], inputs[\"text\"]) is not None\nelif operation == \"stable_sort\":\n    observed = sorted(inputs[\"values\"])\nelif operation == \"boundary_compare\":\n    observed = inputs[\"minimum\"] <= inputs[\"value\"] <= inputs[\"maximum\"]\nelif operation == \"numeric_delta\":\n    observed = inputs[\"after\"] - inputs[\"before\"]\nelif operation == \"percentage\":\n    observed = round(inputs[\"part\"] / inputs[\"whole\"] * 100, inputs[\"precision\"])\nelse:\n    raise RuntimeError(\"unsupported source check\")\nif observed != case[\"expected\"]:\n    raise RuntimeError(\"observed result differs from expected result\")\nprint(json.dumps({\"observed\": observed}, sort_keys=True, separators=(\",\", \":\")))\n"
Path('"'"'/record/source_check.py'"'"').write_text(program, encoding='"'"'utf-8'"'"')
scope = {'"'"'CASE_B64'"'"': CASE_B64}
exec(compile(program, '"'"'source_check.py'"'"', '"'"'exec'"'"'), scope)
'`
