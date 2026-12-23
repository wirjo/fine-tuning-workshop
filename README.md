# Fine-tuning workshop

Phonely's hands-on workshop "How we fine-tuned our LLMs to outperform larger general models, and how you can
too": the notebooks, and everything that runs them.

## What you will learn

In one hour you fine-tune a small open model (Qwen3-4B-Instruct-2507) to answer a bank's phone line, and
measure it against a frontier model (Claude Haiku 5.5 on Amazon Bedrock).

- **Score the outcome, not the conversation.** Every call is checked against the bank's records and the
  caller's hidden profile. A dashboard that counts requests carried out rewards an agent that does whatever it is
  asked.
- **In supervised fine-tuning, the labels decide.** You train a LoRA adapter on the bank's logged calls, either
  copied as the old agent said them or relabelled by the bank's rule book, and test both on misheard transfers.
  At scale, a frontier model labels offline and only the labels two labellers agree on are kept.
- **Fix each failure at the cheapest level that works.** The ladder runs from the prompt, through tool
  descriptions, tool replies, fixed steps and code checks, to SFT, RL and a bigger model. The test: tell the model at
  the moment it decides. If it obeys, it was missing information; if it ignores you, it is a habit from the data,
  and the fix is training.
- **A coverage patch fixes one break and can cause another.** A short continued training run on callers who give
  details early, start over or ask why stops the model inventing values. You compare a narrow patch with a mixed
  one, seed by seed, on a caller nobody trained on.
- **Learn from outcomes, then decide on cost.** A simple form of RL (rejection sampling: keep the practice calls the
  bank scored as right and train on the model's own turns) teaches a behaviour no example showed. The hour ends with
  the cost of each correctly served caller at your traffic, the small model on GPUs against Haiku at list price.

## The task and the models

A scripted caller phones a simulated bank. The agent, the model on the phone, verifies the caller and uses the
bank's tools (`verify_caller`, `transfer_money` and others) on made-up accounts. Three numbers all hour: callers
served correctly, wrong changes and hang-ups.

The notebooks compare these adapters, all LoRA on the same base model, by the short names the stored results use:

```mermaid
flowchart LR
    base[Qwen3-4B-Instruct-2507] -->|SFT on logged calls, copied| live[copy: the bank's live model]
    base -->|SFT on logged calls, relabelled| R[R: relabelled]
    R -->|patch: habit callers only| narrow[narrow patch]
    R -->|patch: habit and ordinary callers| mixed[mixed patch]
    base -->|SFT, relabelled, half from habit callers| RH[RH]
    RH -->|RL on the simulator| final[RH + RL: final model]
    final -.->|compared with| haiku[Claude Haiku 5.5 on Bedrock]
```

Run 1 trains your own copy or relabel adapter, and run 2 your own narrow or mixed patch. Where your run is not ready,
the organisers' stored run of the same recipe stands in, and the cell says so.

## Today (AWS SageMaker HyperPod)

You work alone in SageMaker Code Editor, with your own GPU.

1. Open a terminal in Code Editor and run, with your table number, a dash and your first name in lowercase:

   ```bash
   cd ~/fine-tuning-workshop && git pull
   bootstrap/hyperpod/start.sh 07-maria
   ```

   It connects to your cluster if it is not connected yet, starts the workshop on your GPU and ends with "Done". It takes about
   12 minutes.
2. Open `content/notebooks/00_start_here.ipynb` (File > Open File).
3. Pick the kernel: Select Kernel > Jupyter Kernel > `fine-tuning-workshop (.venv)`. If it is not listed,
   click the refresh arrow.
4. Run the cells from top to bottom (click a cell, press Shift+Enter), then go on to notebooks 01, 02 and 03.

If a notebook says it cannot reach the workshop service or a GPU, run this in the terminal and rerun the
cell:

```bash
bootstrap/hyperpod/connect.sh 07-maria
```

On your own GPU there is no shared room: the room view and the posted answers show your own results, beside
the organisers' stored runs.

## The notebooks

| Notebook | What it teaches | What you do |
|---|---|---|
| `00_start_here` | Measuring the outcome; the ladder | See the organisers' stored result, start training run 1 (copy the bank's logs, or relabel them), score one call by the bank's records (about 5 min) |
| `01_the_labels` | Labels in SFT: copy or relabel | Label three logged turns yourself, predict, then test your run 1 on ordinary calls and misheard transfers (about 12 min) |
| `02_the_break_and_the_fix` | Code checks, tool replies and RL against training; coverage patches | Start run 2 (a patch, set by your table number), find where the model breaks with a caller worded differently, rewrite the bank's refusal, decide whether to ship the patch (about 20 min) |
| `03_the_room_and_production` | Where each fix belongs; cost at your traffic | Your answers to experiment 3, one failure nobody has fixed, where each fix belongs, a cost decision at your traffic, the next steps (about 8 min) |

Every number comes from a cell: run live, or read from a stored result in `content/data/cached/` whose source
the cell prints.

## For organisers

The same code runs in four modes:

| Mode | Where | For |
|---|---|---|
| HyperPod | One pod on each attendee's own GPU node runs single-machine mode (`bootstrap/hyperpod/`) | Today's event. Ready about 12 minutes after `start.sh` (AWS dry run, 2026-12-01). No shared room. |
| Pool | AWS: one JupyterHub machine and N GPU workers (`./workshop deploy`) | Large events with a shared room view |
| Single machine | One GPU machine runs everything (`bootstrap/single.sh`) | Pilots, dry runs, small groups |
| Laptop | Mock models, no GPU, no AWS (`make dev`, `make test`) | Development and tests |

- [RUNBOOK.md](RUNBOOK.md): running an event. HyperPod mode and its troubleshooting, what AWS must provide,
  deployment commands, timeline, sizing and measured speeds.
- [SPEC.md](SPEC.md): how the parts fit together (API, SDK, worker, content, hub).
- The notebooks are written by `content/build_notebooks.py`: edit that, never the `.ipynb` files.

| Path | What |
|---|---|
| `workshop` | Operator command for the pool mode (bash, AWS CLI v2). Not for attendees. |
| `infra/` | CloudFormation for the pool mode. |
| `bootstrap/` | Machine setup: `hub/`, `worker/`, `single.sh`, `hyperpod/`. |
| `src/workshop_api/` | The workshop API: queue, routing to GPUs and Bedrock, files, room view. |
| `src/workshop/` | The library notebooks use (`import workshop as ws`). |
| `src/workshop_worker/` | GPU worker: training runs and adapter loading. |
| `src/workshop_hub/` | JupyterHub settings, per-person setup, the organiser commands. |
| `src/bankdesk/` | The workshop task: simulator, scoring, the notebooks' helpers (`audit.py`), the organisers' tools. |
| `content/` | The notebooks, their builder and the synthetic data. |
| `dev/`, `tests/` | Laptop development (mock model and worker) and tests. |
| `AGENTS.md` | What an attendee's coding agent (Claude Code, Codex; installed by `bootstrap/hyperpod/agents.sh`) reads: how to check the setup, the common fixes, the rules. `CLAUDE.md` links to it. |

Laptop development:

```bash
make venv     # Python 3.12 environment
make test     # unit and integration tests, and every notebook run headless against mocks
make lint     # ruff, shellcheck, cfn-lint
make dev      # API + mock model + worker on localhost; then: source dev/.state/env.sh
```
