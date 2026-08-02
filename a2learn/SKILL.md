---
name: a2learn
description: >-
  Generate interactive educational websites from a topic or teaching resource
  with A2Learn. The agent authors the course JSON, then A2Learn locally parses
  it into A2UI messages and serves a viewer. Use for learning showcases,
  courses, quizzes, learning paths, and interactive explanations.
---

# A2Learn

Use this skill to turn a topic or local teaching material into an interactive
A2Learn learning website.

## Runtime repository

This skill is distributed independently from the A2Learn runtime. If the
runtime is not already available, clone the runtime repository:

```bash
git clone --depth 1 https://github.com/zc6600/A2Learn.git
cd A2Learn
```

Record the checked-out commit in generated output when reproducibility matters.
Once A2Learn publishes release tags, pin this clone to a specific tag. Run the
following from the runtime repository root:

```bash
A2LEARN_SKIP_LLM_SETUP=1 bash setup.sh
```

The workflow below does not require an OpenRouter key. The runtime's legacy
LLM-backed commands remain available separately.

## Workflow

```text
topic/resource
  -> inspect the schema and a relevant example
  -> write course_content.json
  -> run the local parser and validator
  -> start the viewer
  -> return the URL and generated file paths
```

Before writing JSON, read:

- `skill/references/parser_mode_prompt.txt` for the intermediate content
  schema;
- one or two matching files in `skill/references/examples/` for component
  usage and final A2UI layout; these examples are message arrays, not
  `course_content.json` files;
- `agent/parser.py` for the field-to-component mapping.

Use Chinese learner-facing text unless the user requests another language.
Only include `interactiveSandbox` for programming topics.

## Generate and parse

Create a task directory and write the Agent-authored JSON:

```bash
TASK_ID="$(date +%Y%m%d-%H%M%S)"
mkdir -p "outputs/$TASK_ID"
```

Write this file:

```text
outputs/<task_id>/course_content.json
```

It must be a JSON object matching the schema in
`skill/references/parser_mode_prompt.txt`. Convert and validate it locally:

```bash
python -m agent.parse_course_content \
  --input "outputs/<task_id>/course_content.json" \
  --output "outputs/<task_id>/site_messages.json" \
  --sync-viewer
```

This command makes no network or model call. If validation fails, repair the
intermediate course JSON and run the command again.

## Start the viewer

```bash
npm run viewer:dev -- --host 127.0.0.1 --port 8010
```

Return the viewer URL, normally `http://127.0.0.1:8010`, together with:

```text
outputs/<task_id>/course_content.json
outputs/<task_id>/site_messages.json
apps/viewer/public/generated/site_messages.json
```

The parser creates JSON files; only the viewer creates the browser URL.

## Safety and compatibility

- Do not expose or request API keys for the local workflow.
- Do not remove or rewrite the runtime's legacy generation path.
- Do not use absolute machine-specific paths.
- Do not commit generated output or secrets unless the user explicitly asks.
