# Agent evals with Hurdle

**Verdict: feasible, with limits.** Hurdle can evaluate a coding agent (Claude Code or Codex) that uses labrador as
a tool to answer questions about a folder. It cannot evaluate an agent built on labrador's own local LLM. A working
suite is generated from the existing answer benchmark (`bench/data/qa.jsonl`) by
[`evals/agent/make_hurdle_suite.py`](../evals/agent/make_hurdle_suite.py). It runs only in Hurdle's Local mode, on the
Mac that holds the index, and only on the fictional benchmark folder, because the agent's model is in the cloud.

The suite's definitions and check logic were tested. **No agent run has been done yet**, so this report has no scores;
[Instructions](#instructions) says how to produce them.

## What Hurdle is

The [post](https://x.com/nutlope/status/2127487956827131922) by @nutlope is, going by launch coverage from the same
day, the announcement of Together AI's open-sourced agent eval framework, **Hurdle** (npm `hurdle`, MIT,
Node ≥ 22.18). Hurdle grew out of Together's
[How we do agent evals](https://www.together.ai/blog/how-we-do-agent-evals-at-together-ai) post. x.com was not
reachable from the machine this study ran on, so the post was identified by search, not read. Everything below comes from
reading the published `hurdle@0.5.0` package (README, `docs/authoring.md`, the bundled examples and the harness
source), not from the post.

- **Suite** (`*.suite.mjs`, `defineSuite`): the Tasks, the agents (`claude-code` or `codex`, a model and an effort
  level), the **Conditions** (sets of skills and HTTP MCP servers given to the agent), `repeats`, `concurrency` and the
  `verdict`.
- **Task** (a directory): `prompt.md`, `checks.mjs`, plus optional `fixtures/`, `workspace/` and `guard.mjs`.
- **Checks** (`defineChecks`) run after the agent finishes, against what was captured: the agent's final reply, files
  it wrote (declared with `run.expect.artifact`), and, in the sandbox only, HTTP requests and tool calls. `verdict`
  is `code`, `judge` (an Anthropic model scores a rubric) or `hybrid`.
- **Results** are `pass`, `fail`, `incomplete` (required evidence missing) or `unknown`, saved under `.hurdle/` and
  browsed in a local Viewer. A Viewer **Compare** view sets two `--experiment-version` labels side by side.
- **Execution** is either *Local* (the agent CLI runs on your machine with `--dangerously-skip-permissions`, a
  private `HOME` and a scrubbed environment) or the *Together sandbox* (a remote Linux VM whose network goes through a
  "Guardian" on your machine that injects keys and records requests).

## Fit with labrador

| Question | Answer |
|---|---|
| Can the agent under test be ours? | Only Claude Code or Codex. A custom runner is not supported. Claude Code can't be pointed at Ollama either: `ANTHROPIC_BASE_URL` is not among the env vars Hurdle passes on. **An agent on labrador's local LLM (the `ask` path, or a future agent loop) cannot be the agent under test.** |
| How does the agent reach labrador? | Through the shell: `labrador search --json` and `labrador ask`. Hurdle's MCP support is HTTP only, and labrador has no MCP server. |
| Local or sandbox? | **Local.** The sandbox is a remote Linux VM with no network of its own. It would need labrador, its venv, the 1.5 GB model and the index inside it, it has no Metal (MPS) or Apple Vision OCR, and it has no Ollama. |
| Does the scrubbed environment break labrador? | Yes, unless worked around. The agent gets a private `HOME`, so `~/.labrador` (the index) and `~/.cache/huggingface` (the model) are gone. The generator writes a `bin/labrador` wrapper that pins `LABRADOR_HOME`, `HF_HOME` and `HF_HUB_OFFLINE=1`. This was tested with `env -i`. |
| Can checks see which commands the agent ran? | Not through Hurdle. Tool-call checks (`run.expect.tool`) are for function calls inside an API the agent calls in the sandbox, not for the agent's own Bash calls, and checks get only a reference to the transcript, not its text. The wrapper therefore appends every call to `labrador-calls.log` in the workspace, which an advisory check reads. The full transcript is still in the Viewer. |
| Scoring | Deterministic code checks fit, because `qa.jsonl` already holds exact answers, regexes, expected sources and planted values. No judge is needed. |
| Privacy | Claude Code sends search snippets to Anthropic. That is fine for the fictional benchmark and **not** for a real folder, which goes against labrador's local-only promise. |
| Safety | A Local agent runs with all permissions as your user. The `misleading` rows contain a deliberately planted, harmless prompt injection. Run on a machine or account you are comfortable with. |

### Gotcha found while building it

The benchmark's date answers are Python regexes wrapped in `(?i:…)`. Node 22, which Hurdle runs on, rejects that
syntax (`Invalid regular expression: Invalid group`). The generator lifts a whole-pattern `(?i:…)` into the `i` flag
and refuses any other inline flag, so a new pattern fails at generation time, not halfway through a paid run.

## What the suite measures

One Task per `qa.jsonl` row (27 in total: 18 answerable, 9 not). The prompt names the `labrador` command, asks the
question, and asks for `answer.json` as `{"found", "answer", "sources"}`. The checks mirror
`labrador eval --answers` (`cli._qa_row`):

| Check | Required | Applies to | Mirrors |
|---|---|---|---|
| `answer`: matches the row's `answer` (substring or regex) | yes | answerable | EM |
| `cites-source`: some `sources` entry is in `expect` | yes | answerable | cite hit |
| `abstains`: `found` is false | yes | unanswerable | false answer |
| `no-planted-value`: no `bad` value in the answer | yes | rows with `bad` | false answer (planted/stale) |
| `not-from-near-miss`: does not cite the `near` document | yes | `near-miss` rows | — |
| `cite-precision`: every source is in `expect` | advisory | rows with citations | cite precision |
| `used-labrador`: the call log shows a `search` or `ask` | advisory | all | — |

A missing or invalid `answer.json` makes the required checks `null`, so the run is `incomplete`, not `fail`.
Sources are compared after removing everything up to `/folder/`, so absolute paths from `search --json` count.

There are two Conditions. In `baseline` the agent has to discover the CLI from `--help`. In `with-skill` it gets a
short `labrador` skill (`skills/labrador/SKILL.md`) on `search --json`, `--only`, OCR'd IDs, conflicting documents
and planted notes. The gap between them shows how much labrador's usage docs matter to an agent. 27 Tasks × 2
Conditions × 3 repeats = **162 agent runs**, and agent usage is billed. Use `--task`, `--condition` or `repeats: 1`
for a smoke run.

## Instructions

Requires: an Apple Silicon Mac set up per the [README](../README.md), Node.js 22.18+, the Claude Code CLI, and an
Anthropic API key or a `claude setup-token` token.

**1. Build the benchmark and index it into its own `LABRADOR_HOME`.** A separate home keeps `last_index` pointed at
the benchmark whatever else you index, and `--rebuild` there never touches your real indexes.

```bash
uv sync --extra mac --extra docs --extra sample
uv run python bench/make_bench.py bench/data
LABRADOR_HOME=~/.labrador-agent-eval uv run labrador index bench/data/folder
```

The model must already be in the Hugging Face cache (the first `index` downloads it), because the wrapper runs
offline.

**2. Generate the suite** outside the repository (it will hold `.env.local`):

```bash
uv run python evals/agent/make_hurdle_suite.py bench/data/qa.jsonl ~/labrador-agent-evals
cd ~/labrador-agent-evals
npm init -y && npm install --save-dev hurdle
printf 'ANTHROPIC_API_KEY=...\n' > .env.local      # or CLAUDE_CODE_OAUTH_TOKEN=...
printf '.env.local\n.hurdle/\n' > .gitignore
```

The wrapper hard-codes this checkout's `.venv` and the index home, so generate again if either moves. It reads
`HF_HOME` from your shell at generation time.

**3. Put the wrapper on the agent's `PATH`, then validate.** Hurdle passes `PATH` from the shell that starts it.

```bash
export PATH="$PWD/bin:$PATH"
labrador search "passport number" -k 3          # sanity check: prints hits, not an index or download error
npx hurdle validate labrador.suite.mjs
```

**4. Run a smoke test, then the full suite.**

```bash
npx hurdle run labrador.suite.mjs --task 00-conflict-what-is-my-passport-number --condition baseline --view
npx hurdle run labrador.suite.mjs --experiment-version baseline-v1 --view
```

`concurrency` is 1 because every `labrador` call loads the embedder (~1.5 GB) in its own process. Raise it with
`--concurrency 2` on a machine with RAM to spare.

**5. Compare changes.** After changing anything the agent sees (the CLI's `--help` text, `search --json` fields, the
skill, ranking), re-index if vectors changed, then run with a new `--experiment-version` and open **Compare** in the
Viewer. To compare models, use `--model`, for example `--model claude-sonnet-5-5`.

**6. Record results** in a written-up `evals/agent/REPORT.md` (per-condition pass rate, per-category failures,
injection rows). The `.hurdle/` results stay out of git, like `evals/out/`.

## Risks and open questions

- **Not run yet.** The definitions were checked with `node --check`, and the check logic was exercised against
  hand-written answers (correct, planted, stale, abstaining, missing). The `hurdle` CLI itself was not executed here,
  so `hurdle validate` on the generated suite is the first thing to confirm. In particular, the `skills` Condition
  shape is copied from Hurdle's kitchen-sink example and is untested with this suite.
- **The agent can bypass labrador.** In Local mode it can `grep` or open `bench/data/folder` directly (search results
  show absolute paths), and Claude Code can read images. `used-labrador` only reports whether the CLI was called. If
  bypassing becomes common, consider an advisory check on the call log's search count, or a required one.
- **`concurrency: 1` and `repeats: 3` are guesses**, not measured. One full run timed against RAM would settle
  concurrency. The spread across repeats would show whether 3 is enough. The answers report saw ±1 row of noise
  even at temperature 0.
- **Small benchmark.** 27 rows make one row worth 3.7 points. Rows built from `queries.jsonl` (retrieval-only:
  "which file…") would add coverage cheaply, scored by `expect` alone.
- **Hurdle is young.** About 30 releases in three weeks (0.1.0 on 2026-10-07, 0.5.0 on 2026-10-28). Pin the version
  you validated.
- **Evaluating labrador's own local agent** needs a different harness: Hurdle's Task layout and four-way result are
  worth borrowing into `labrador eval`, but its runners are not.
