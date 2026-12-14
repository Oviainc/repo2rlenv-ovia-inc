> **Ovia Inc fork reference:** this repository is a fork of [huggingface/Repo2RLEnv](https://github.com/huggingface/Repo2RLEnv), kept in the Ovia Inc collection for evaluation. All credit for the project belongs to its authors; the licence (Apache-2.0, with MIT-licensed components as listed in the upstream THIRD_PARTY_NOTICES) stands exactly as in the original. Ovia modifications so far are documentation only: this header. The code is unchanged from the fork point unless a later Ovia Inc commit says otherwise.

## Ovia Inc — why this repository sits in the collection

![Ovia Inc — Repo2RLEnv banner from the upstream project assets](assets/banner.png)

Repo2RLEnv turns repositories, pull requests, agent trajectories and task seeds into Harbor tasks: each task carries an instruction, a starting environment, a verifier and a reference solution, ready to train on, evaluate against, and share on the Hugging Face Hub. It is one of the two code releases behind the Hugging Face harness adapters work (November 2026), where a model is trained with reinforcement learning inside the exact agent harness it will run in, rather than against a re-implementation of that harness.

For a studio that runs agents as managed operations, verifiable tasks are the raw material of trust: a task with a verifier is a promise that can be checked. We hold Repo2RLEnv on the training and evaluation shelf, beside the harness and agent frameworks already in the collection, and we evaluate it on three things: how faithfully its generated tasks keep a real repository's difficulty, how its review and repair loop holds task quality as volume grows, and how its Harbor task format composes with the harnesses we already run.

## Story

Repo2RLEnv comes from Hugging Face, published alongside the harness adapters research in November 2026. The research trained one LoRA adapter per agent harness (pi, OpenCode, Hermes Agent) for Qwen3.8-27B, with the harness running exactly as it ships and a proxy recording the tokens the trainer learns from. That training needed tasks by the hundreds, each one verifiable: the final mixture drew on tasks built from real repositories and merged pull requests, filtered so the base model neither always nor never solves them. Repo2RLEnv is the tool that builds those tasks from source material, with generation, control checks, review and repair revisions, and an evidence label on every task it keeps. It sits in this collection as the task factory of that recipe: the piece that turns ordinary repositories into the graded work an agent can actually learn from.

## OVIA Inc Studio Lab

OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: systems that answer, learn, create, immerse, secure and last, all of it managed end to end.

### OVIA en français

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines : des systèmes qui répondent, apprennent, créent, immergent, sécurisent et durent, le tout géré de bout en bout. Repo2RLEnv transforme des dépôts, des demandes de fusion, des trajectoires d'agents et des amorces de tâches en tâches Harbor : chaque tâche comprend une instruction, un environnement de départ, un vérificateur et une solution de référence, prête pour l'entraînement, l'évaluation et le partage sur le Hugging Face Hub. Nous maintenons ce fork pour évaluer la fidélité des tâches générées à la difficulté réelle d'un dépôt, la tenue de la boucle de révision et de réparation à mesure que le volume augmente, et la composition du format Harbor avec les harnais que nous exploitons déjà. Le crédit du projet revient à ses auteurs en amont et la licence Apache-2.0, avec les composants sous licence MIT énumérés dans le fichier THIRD_PARTY_NOTICES en amont, est préservée.

### OVIA en español

OVIA es un estudio y un laboratorio que diseña, construye y opera tecnología para cualquier persona, en cualquier dominio: sistemas que responden, aprenden, crean, sumergen, aseguran y perduran, todo gestionado de principio a fin. Repo2RLEnv convierte repositorios, solicitudes de incorporación, trayectorias de agentes y semillas de tareas en tareas Harbor: cada tarea incluye una instrucción, un entorno inicial, un verificador y una solución de referencia, lista para entrenar, evaluar y compartir en el Hugging Face Hub. Mantenemos este fork para evaluar la fidelidad de las tareas generadas a la dificultad real de un repositorio, el comportamiento del ciclo de revisión y reparación a medida que crece el volumen, y la composición del formato Harbor con los arneses que ya operamos. El crédito del proyecto corresponde a sus autores originales y se conserva la licencia Apache-2.0, con los componentes bajo licencia MIT enumerados en el archivo THIRD_PARTY_NOTICES original.

### Modifications and sync

Modifications by Ovia Inc are documentation only: the header at the top of this README, expanded on December 14, 2026 with the studio definition and the French and Spanish editions above, and with two dropped-letter typos in the fork reference corrected in the same pass. No upstream code was changed in this pass, and no fork code was diverged. Sync status at this pass, verified December 14, 2026 by cross-repository compare: diverged, ahead 1 commit and behind upstream by 32 commits. No sync was applied in this pass; a reviewed sync is the recommendation.

<h1 align="center">Repo2RLEnv</h1>

<p align="center">
  <b>Build verifiable RL environments for coding agents.</b>
</p>

<p align="center">
  <a href="https://pypi.org/project/repo2rlenv/"><img alt="PyPI" src="https://img.shields.io/pypi/v/repo2rlenv?color=blue"></a>
  <a href="https://pypi.org/project/repo2rlenv/"><img alt="Python versions" src="https://img.shields.io/pypi/pyversions/repo2rlenv"></a>
  <a href="https://github.com/huggingface/Repo2RLEnv/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/huggingface/Repo2RLEnv/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://huggingface.github.io/Repo2RLEnv/"><img alt="Docs" src="https://img.shields.io/badge/docs-huggingface.github.io-047857"></a>
  <a href="https://huggingface.co/collections/FineEnvs/repo2rlenv-verifiable-rl-environments-6aa82300d7494c050f50508d"><img alt="Datasets on the Hub" src="https://img.shields.io/badge/%F0%9F%A4%97%20datasets-Hub-FFD21F"></a>
  <a href="https://harborframework.com/"><img alt="Harbor task format" src="https://img.shields.io/badge/spec-Harbor-111111"></a>
  <a href="https://github.com/huggingface/Repo2RLEnv/blob/main/THIRD_PARTY_NOTICES.md"><img alt="License: Apache-2.0 and MIT" src="https://img.shields.io/badge/license-Apache--2.0%20AND%20MIT-green"></a>
</p>

<p align="center">
  <a href="https://huggingface.github.io/Repo2RLEnv/">Documentation</a> ·
  <a href="#quickstart">Quickstart</a> ·
  <a href="#what-you-can-build">Pipelines</a> ·
  <a href="#datasets">Datasets</a> ·
  <a href="https://huggingface.github.io/Repo2RLEnv/release_notes/HISTORY/">Changelog</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/huggingface/Repo2RLEnv/main/assets/banner.png" alt="Repo2RLEnv: source material to Harbor tasks" width="100%">
</p>

Repo2RLEnv turns repositories, pull requests, agent trajectories and task seeds into
[Harbor](https://github.com/harbor-framework/harbor) tasks. Each task includes an
instruction, a starting environment, a verifier and a reference solution.
Repo2RLEnv generates and reviews the tasks; Harbor runs agents against them.

```mermaid
flowchart LR
    S["Repo, PR, trajectory or seed"] --> G["Generate a Harbor task"]
    G --> V["Check controls and review"]
    V -->|"Repairable defect"| R["Repair a new revision"]
    R --> V
    V --> E["Keep task and evidence label"]
    E --> U["Evaluate, train or publish"]
```

## Quickstart

**Python 3.12+ and the [GitHub CLI](https://cli.github.com) are required.** This
example generates patch-similarity tasks without Docker or model calls:

```bash
pip install repo2rlenv
gh auth login

repo2rlenv generate --repo pallets/click --pipeline pr_diff \
  --pipeline-opt limit=3 --out ./tasks
repo2rlenv validate ./tasks --oracle
```

`limit` caps candidates, so this may export fewer than three tasks. `validate` is a
file check; it does not run the environment.

To execute these tasks, install the tested Harbor integration and start Docker.
Set `ANTHROPIC_API_KEY` in your shell: **PR-diff grading requires a model judge**,
including when checking the reference solution.

```bash
pip install 'repo2rlenv[harbor]'
harbor run -p ./tasks -a oracle --env docker \
  --ve ANTHROPIC_API_KEY="$ANTHROPIC_API_KEY"
harbor run -p ./tasks -a nop --env docker \
  --ve ANTHROPIC_API_KEY="$ANTHROPIC_API_KEY"
```

An unavailable judge leaves the trial **ungraded**, not a zero reward. For
test-based rewards, choose `pr_runtime` or Tasksmith instead.
[Continue the quickstart →](https://huggingface.github.io/Repo2RLEnv/quickstart/)

## What you can build

| Start with | Use | What the agent does |
|---|---|---|
| Merged PRs; no test execution during generation | [`pr_diff`](https://huggingface.github.io/Repo2RLEnv/pipelines/pr_diff/) | Reproduce a change, scored by patch similarity and a correctness judge |
| PRs or commits with runnable tests | [`pr_runtime`](https://huggingface.github.io/Repo2RLEnv/pipelines/pr_runtime/), [`commit_runtime`](https://huggingface.github.io/Repo2RLEnv/pipelines/commit_runtime/), [`cve_patches`](https://huggingface.github.io/Repo2RLEnv/pipelines/cve_patches/) | Fix failing tests while preserving passing tests |
| A merged Python PR needing custom task design | [Tasksmith](https://huggingface.github.io/Repo2RLEnv/pipelines/tasksmith/) | Implement the requested behavior, checked by private tests |
| Repository functions or APIs | [`code_instruct`](https://huggingface.github.io/Repo2RLEnv/pipelines/code_instruct/), [`equivalence_tests`](https://huggingface.github.io/Repo2RLEnv/pipelines/equivalence_tests/) | Implement functionality against generated or differential tests |
| Recorded coding-agent sessions | [`trajectory_to_env`](https://huggingface.github.io/Repo2RLEnv/pipelines/trajectory_to_env/) | Repair, build, extend or answer a data question derived from the session |
| Repositories, seeds, terminal recordings or existing tasks | [Research recipes](https://huggingface.github.io/Repo2RLEnv/pipelines/owned_recipes/) | Repository repair, reconstruction, terminal work, reasoning or optimization |

The recipes include **SWE-smith, SWE-gen, SWE-Next, R2E, R2E-Gym, SWE-Flow,
CodeMidas, SETA Seed2Synth, SETA Evol, TMax, Endless Terminals, TerminalWorld,
CLI-Gym, DataArc, SCALER and FrontierSmith**. Their implementation lives in this
repository, with [upstream credits and retained licenses](THIRD_PARTY_NOTICES.md).

```bash
repo2rlenv pipelines list
repo2rlenv pipelines describe repo_mutate --recipe swe_smith
```

Native generation uses local Docker when it executes code. Tasksmith and research
recipes execute target code on **Modal or Daytona** workers; supported GPU trials
use Modal. [Choose a pipeline](https://huggingface.github.io/Repo2RLEnv/choose-a-pipeline/)
compares inputs, rewards and requirements.

## Tasksmith: an agent that builds environments

Tasksmith uses **LangGraph with Pi or OpenCode** to investigate a merged PR,
build its dependencies, design a human-readable task and verifier, and check the
reference against the starting code. Review, verifier probes and a blind rollout
then guide bounded repairs. Failed or incomplete attempts retain their diagnoses.

Start with the [one-PR walkthrough](https://huggingface.github.io/Repo2RLEnv/pipelines/tasksmith/#run-one-pr),
then use [batch campaigns](https://huggingface.github.io/Repo2RLEnv/pipelines/tasksmith_parallel_campaigns/)
to share bootstrap work and control spending.

## Check task quality

A generated task is not automatically suitable for training. Check that the
reference works, the baseline fails as expected, and the verifier measures the
instruction. The shared [quality loop](https://huggingface.github.io/Repo2RLEnv/pipelines/quality_loop/)
can review files and rollouts, probe the verifier and repair supported offline tasks.
The optional [evidence reviewer](https://huggingface.github.io/Repo2RLEnv/pipelines/evidence_review/)
records findings with source excerpts and proposed repairs.

Tasks carry uniform labels: `unverified`, `verified`, `needs_repair` or `blocked`.
Labels describe retained evidence for that task revision; solver success is a
separate measurement. [Quality and verification →](https://huggingface.github.io/Repo2RLEnv/concepts/quality/)

## Datasets

Browse the [FineEnvs collection](https://huggingface.co/collections/FineEnvs/repo2rlenv-verifiable-rl-environments-6aa82300d7494c050f50508d)
or [Harbor Visualizer](https://huggingface.co/spaces/HuggingFaceH4/harbor-visualiser).
The [release inventory](https://huggingface.github.io/Repo2RLEnv/pipelines/releases/)
records dataset revisions, counts and validation scope. The
[yield and cost report](https://huggingface.github.io/Repo2RLEnv/pipelines/economics/)
separates generation, quality review and solver costs.

**[HF_ML_Tasksmith](https://huggingface.co/datasets/FineEnvs/HF_ML_Tasksmith)** contains
50 tasks from Accelerate, Diffusers, PEFT, Transformers and TRL, labeled verified
under the campaign's recorded checks. Other collections include unverified tasks.
Older published artifacts do not automatically receive new generator or verifier fixes.

```bash
hf download FineEnvs/HF_ML_Tasksmith tasks.tar.gz --repo-type dataset --local-dir ./hf-ml-tasksmith
tar -xzf ./hf-ml-tasksmith/tasks.tar.gz -C ./hf-ml-tasksmith
repo2rlenv tasks list ./hf-ml-tasksmith/tasks
```

## Documentation

- [Install](https://huggingface.github.io/Repo2RLEnv/installation/) and [choose a pipeline](https://huggingface.github.io/Repo2RLEnv/choose-a-pipeline/).
- [How it works](https://huggingface.github.io/Repo2RLEnv/concepts/how-it-works/): stages, execution and evidence.
- [Pipeline catalog](https://huggingface.github.io/Repo2RLEnv/pipelines/) and [exact prompts](https://huggingface.github.io/Repo2RLEnv/pipelines/prompt_reference/).
- [Run with Harbor](https://huggingface.github.io/Repo2RLEnv/guides/run-with-harbor/), [remote workers](https://huggingface.github.io/Repo2RLEnv/guides/remote-execution/) and [publishing](https://huggingface.github.io/Repo2RLEnv/guides/publishing/).
- [CLI reference](https://huggingface.github.io/Repo2RLEnv/reference/cli/), [design RFCs](https://huggingface.github.io/Repo2RLEnv/rfcs/) and [release history](https://huggingface.github.io/Repo2RLEnv/release_notes/HISTORY/).

Docs describe current `main`; PyPI installs the latest published release. Use the
[checkout installation](https://huggingface.github.io/Repo2RLEnv/installation/#from-a-checkout)
for unreleased changes. A text index is available at
[`llms.txt`](https://huggingface.github.io/Repo2RLEnv/llms.txt).

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). For a new generator, open an issue and
start with an [RFC](https://huggingface.github.io/Repo2RLEnv/rfcs/) and the
[pipeline contribution guide](https://huggingface.github.io/Repo2RLEnv/contributing/ADDING_A_PIPELINE/).

## License and credits

Repo2RLEnv's own code is [Apache-2.0](LICENSE). Bundled adaptations retain MIT
and Apache-2.0 terms, so the distribution is `Apache-2.0 AND MIT`.
[Third-party notices](THIRD_PARTY_NOTICES.md) document each source and attribution.
Generated tasks and source repositories retain their own license terms.
