---
title: Slurm on the ICE GPU nodes
---

# Slurm on the ICE GPU nodes

As of 2026-12-17. The same text is readable on the cluster at `/soft/slurm/ICE-QUICKSTART.md`.

## In short

The Slurm scheduler runs on the ICE nodes with RTX 4090 cards: **node26** (queue `dev`) and **node27 to node30**
(queues `prod` and `burst`), 2 GPUs each. You ask for a GPU; Slurm gives your job a free one with its own cores and
memory, and starts waiting jobs as soon as a GPU is free. No more checking `nvidia-smi` and picking a card by hand.

- **Who can use it:** members of the Unix group `ice`. Check with `id -Gn` on octopus. Guests can be added on request.
- **Where you work:** on **node26**, the login node of the ICE group. Connect there (ssh, VS Code, Claude Code),
  edit, test in `dev`, and submit to `prod` and `burst` from there. See "Work from node26" below.
- **What stays as it is:** your conda environments, the containers, `/home` and your folder on `/work`, `/work2` or
  `/work3`. node31 (RTX PRO 6000) is not in Slurm and is used by ssh as before.
- **Where you do not log in:** node27 to node30. They run Slurm jobs only.
- **What we ask:** on a node that is open in Slurm, start GPU work only through Slurm (see the rules below).

The earlier queue names `debug` and `gpu` no longer exist, and a job that names one of them is refused: use `dev` and `prod`.

## Work from node26

node26 is the ICE group's own login node. You sit there; your jobs run on node27 to node30.

- **Connect to it.** From octopus: `ssh node26`. From your laptop in one step, and for VS Code (Remote-SSH, host
  `node26`): add the `Host node*` entry described at [Advanced SSH config](/compute/octopus#advanced-ssh-config).
- **Keep there:** your editor (VS Code), your agent sessions (Claude Code), `tmux` for scripts that submit and watch
  jobs, and light pre- and post-processing. `sbatch`, `squeue`, `scancel` and `sacct` all work from there.
- **Need a GPU while you develop?** It is on the same node: `salloc --partition=dev --gres=gpu:1` gives you a shell
  with one of node26's two GPUs (see "Run a job"). Do not start GPU work from a plain ssh or VS Code terminal: Slurm
  cannot see it. A terminal that is not inside a job is meant to see no GPU.
- **Not on node27 to node30.** Those nodes run Slurm jobs only; you do not log in to them. To look into one of your
  running jobs, use `srun --jobid=<number> --overlap --pty bash` from node26.
- **Not on the octopus master.** It serves the whole cluster and has 4 cores. If node26 is down, you can still submit
  from the master.
- **It is shared.** Two cores and 16 GB of node26 are kept out of jobs for everyone's sessions. Quit agent sessions
  and kill VS Code servers you no longer use, and put anything heavy in a job.

## Run a job

**A batch job** is the normal way and replaces ssh + tmux: it keeps running after you log out.
Put this in a file, for example `run.sbatch`. In it, `/work/YOURLOGIN` stands for your own folder on `/work`, `/work2` or `/work3`:

```bash
#!/bin/bash
#SBATCH --job-name=myrun
#SBATCH --gres=gpu:1                              # one GPU
#SBATCH --time=12:00:00                           # how long it may run (24 h if you give none)
#SBATCH --output=/work/YOURLOGIN/myrun-%j.out     # %j = job number

source ~/anaconda3/etc/profile.d/conda.sh
conda activate igm
cd /work/YOURLOGIN/myproject
igm_run +experiment=params hydra.run.dir=outputs/myrun
```

Then submit it from node26:

```bash
sbatch run.sbatch
```

The job goes to `prod`. For a short test on node26 add `--partition=dev` (in the file, or
`sbatch --partition=dev run.sbatch`). With the IGM container, replace the two conda lines by putting
`/soft/containers/igm-ngc` in front of `igm_run`.

**An interactive shell on a GPU**, for trying things by hand:

```bash
salloc --partition=dev --gres=gpu:1
```

You get a shell on node26 with one GPU for 30 minutes (`--time=04:00:00` for longer, up to 12 h). Type `exit` to give the GPU back.

**Follow and stop:**

| Command | What it shows or does |
|---|---|
| `sinfo` | the queues and the state of their nodes (`idle`, `mix`, `alloc` = open; `drain`, `drng` = closed for now) |
| `squeue` | running and waiting jobs of everyone; `squeue --me` for yours |
| `tail -f /work/YOURLOGIN/myrun-123.out` | what job 123 prints |
| `scancel 123` | stop job 123 |
| `srun --jobid=123 --overlap --pty bash` | a shell inside running job 123, on its node, with its GPU, cores and memory (for `nvidia-smi`, `top`); `exit` leaves the job running |
| `sacct -X` | your jobs of today with their final state; add `-S 2026-12-10` for jobs since a date |
| `sacct -j 123 --format=JobID,State,ExitCode,Elapsed,MaxRSS,AllocTRES` | job 123: state, exit code, run time, peak memory, what it got |

## The queues

A job that names no queue goes to `prod`.

| Queue | Nodes | A job gets, per GPU | Time if you give none | Longest time | Limit per person | Meant for |
|---|---|---|---|---|---|---|
| `dev` | node26 | 5 cores, 50 GB of memory | 30 min | 12 h | 1 GPU and 5 cores running at a time | tests, interactive work, development |
| `prod` | node27 to node30 | 6 cores, 60 GB of memory | 24 h | 7 days | 2 GPUs and 12 cores running at a time | production runs |
| `burst` | node27 to node30 | 6 cores, 60 GB of memory | 2 h | 24 h | none | many small runs that may be lost |

All cards are RTX 4090 with 24 GB. `sinfo` shows which of node27 to node30 are open.

To ask for something else, add options to `sbatch` or `salloc` (or as `#SBATCH` lines):

| Option | Effect |
|---|---|
| `--time=2-00:00:00` | 2 days (format `days-hours:minutes:seconds`, or `hours:minutes:seconds`) |
| `--mem=80G` | 80 GB of memory instead of the default |
| `--cpus-per-task=3` | 3 cores instead of the default |
| `--gres=gpu:2` | both GPUs of one node, for one job |

Things to know:

- **Your GPU is always number 0 inside the job.** Do not set `CUDA_VISIBLE_DEVICES`; Slurm sets it, and the job cannot see the other card.
- **Each GPU comes with its own CPU.** A node has two CPUs with 6 cores each and one GPU attached to each. Your job
  gets the 6 cores next to its GPU (5 on node26). Asking for more cores per GPU takes them from the other GPU's
  CPU and can keep that GPU from being used, so do it only when you need it.
- **Jobs without a GPU are allowed, but they cost a GPU.** A card can only be used when 6 cores and 60 GB of memory
  are free on its node (5 cores and 50 GB on node26). A job without GPU takes its cores and memory out of that, so
  it keeps one card of its node idle while it runs. Ask for only what it needs (`--cpus-per-task`, `--mem`), and
  put it in `burst` if it can be lost: there it gives way when `prod` needs the cores.
- **Your GPU job waits with `Resources` although a card is free?** Cores or memory are short on that node. Ask for
  less, for example `--cpus-per-task=4 --mem=40G`.
- **Memory is a hard limit.** A job that goes over it is stopped (state `OUT_OF_MEMORY`). Ask for more with `--mem` if your run needs it.
- **A job is stopped when its time is over.** Give a realistic `--time`; shorter jobs can start earlier when the queue is busy.
- **A request over a queue's time limit is refused at once**, with the message "Requested time limit is invalid".
- **The limit per person never refuses a job.** You can submit as many as you like; at most 2 GPUs and 12 cores
  of yours run at a time in `prod` (1 GPU and 5 cores in `dev`), the rest wait and start when one of your jobs ends. Jobs without GPU count
  through their cores. A single job that asks for more than the limit would wait forever: cancel it.
- **Several processes on one GPU:** there is no queue for sharing a card between jobs (these cards cannot be
  split safely, and two jobs on one card slow each other down a lot). Inside your own job you can start several
  processes on your GPU if they fit in its 24 GB, for example `for i in 1 2 3; do python worker.py & done; wait`.

Why a job waits, as shown in the last column of `squeue`:

| Reason | Meaning |
|---|---|
| `Resources`, `Priority` | no free GPU (or cores, or memory) now; jobs submitted earlier go first |
| `QOSMaxGRESPerUser`, `QOSMaxCpuPerUserLimit` | you already run 2 GPUs or 12 cores in `prod` (1 GPU or 5 cores in `dev`) |
| `Dependency` | it waits for another job (`--dependency`) |
| `ReqNodeNotAvail, Reserved for maintenance` | a maintenance window is planned on the nodes and the job's time limit runs into it. The job starts after the window, or at once if you give a `--time` that ends before it. `scontrol show reservation` shows the window |
| `Nodes required for job are DOWN, DRAINED or reserved for jobs in higher priority partitions` | a `burst` job: `prod` needs the GPUs now. Any queue: the nodes are closed |

## The burst queue

`burst` is for work made of many runs where losing some does not matter: a hyper-parameter search (Optuna), a
genetic algorithm, a parameter sweep.

- A `burst` job runs on any GPU of node27 to node30 that `prod` does not use. There is no limit per person.
- **When a `prod` job needs that GPU, or the cores or memory that go with it, the `burst` job is cancelled.** It is not restarted. In `sacct` its state is
  `PREEMPTED`. A `burst` job never delays a `prod` job by more than about a minute and a half, and never cancels anything.
- `dev` and `prod` jobs are never cancelled this way.

```bash
sbatch --partition=burst --gres=gpu:1 --time=01:00:00 trial.sbatch
sbatch --partition=burst --gres=gpu:1 --time=01:00:00 --array=1-40 trial.sbatch    # 40 copies; $SLURM_ARRAY_TASK_ID is 1..40
```

Make such runs safe to lose:

- **Write results as you go**, to your folder on `/work`, `/work2` or `/work3`. For Optuna, give the study a storage
  file there, so that every finished trial is kept and a new job carries on with the same study.
- **One run per job** (or per array task) loses the least when a job is cancelled.
- **The warning.** Before it is killed, a cancelled job gets the signal SIGTERM. To make use of it, start your
  program with `srun` inside the script (`srun python search.py`): it then receives SIGTERM at once and has at
  least 60 seconds to save its state and exit. Without `srun` the program gets no early warning. A program that
  exits quickly on SIGTERM also lets the waiting `prod` job start sooner.
- To see what was cancelled: `sacct -X -S today -E now --state=PREEMPTED`. Submit those again if you need them.

## Rules

1. **On node26 to node30, GPU work goes through Slurm only.** A run started outside Slurm can end up on the same card as someone's job.
2. **Save results in your own folder on `/work`, `/work2` or `/work3`**, whichever you have, not in `/tmp`.
3. **Use `dev` for tests, `prod` for runs, `burst` for runs you can afford to lose.** Close an interactive shell when you are done (`exit`): it holds a GPU as long as it is open.
4. **Editors and agent sessions (VS Code, Claude Code) run on node26**, not on node27 to node30 and not on the octopus master (see "Work from node26"). Anything that needs a GPU still goes through the queue.
5. **node31 is used as before**, by ssh, with the usual `nvidia-smi` check first (GPU 0 for ICE, GPU 1 for the GRIMPACT project).

## For scripts and agents

An agent or script that launches several runs should submit them all with `sbatch` and let them queue, instead of
looking for a free card with `nvidia-smi`.

- **Run the agent session on node26.** It needs no ssh to node27 to node30: it launches with `sbatch`, follows with
  `squeue` and `sacct`, and reads the job's output file on `/work`.
- **Old habits to drop:** `ssh nodeNN "tmux …"` or `nohup` launches, `CUDA_VISIBLE_DEVICES=…` on the launch line,
  choosing the node yourself.
- **Checking once a minute is plenty**, for example `squeue --me -h -o '%i %T %M %R'` (job, state, run time, node or
  reason). Or let the command wait for you: `sbatch --wait`.
- **Tell your agent about this file.** For Claude Code, one line in `~/.claude/CLAUDE.md` (your home is the same on
  every node) is enough: `On octopus, GPU work on node26 to node30 goes through Slurm: read
  /soft/slurm/ICE-QUICKSTART.md before starting or checking a run.` Instructions written before Slurm (skills,
  notes, launch scripts that use ssh + tmux) are out of date for these nodes.

| Need | Command |
|---|---|
| Only the job number as output | `sbatch --parsable run.sbatch` |
| Wait until the job has ended and return its exit code | `sbatch --wait run.sbatch` |
| The queue in JSON | `squeue --json` |
| Final state of a job, one word | `sacct -j 123 -X -n -P --format=State` |
| Final state, exit code and run time | `sacct -j 123 -X -n -P --format=JobID,State,ExitCode,Elapsed` |
| Was a burst job cancelled for a prod job? | its state is `PREEMPTED`; submit it again if it is still needed |

A new member of the `ice` group can submit a few minutes after being added (Slurm learns new logins every 5 minutes).
Until then the answer is "Invalid account or account/partition combination specified".

Not available: e-mail notification (`--mail-type`).

## How it is set up

| Item | Setting |
|---|---|
| Software | Slurm 26.05.6, built from source |
| Controller | on the octopus master; the configuration lives only there and the nodes fetch it |
| In Slurm | node26 (queue `dev`), node27 to node30 (queues `prod` and `burst`) |
| Not in Slurm | node31 (2 × RTX PRO 6000: GPU 0 ICE, GPU 1 GRIMPACT project), node32 (DAWN), and every other node of octopus |
| Who may submit | Unix groups `ice` and `iceguest` |
| Logins by ssh | node26: members of `ice` and `iceguest`. node27 to node30: none, they run jobs only. node31: as before. A shell on node26 outside a job sees no GPU |
| What a job is confined to | its GPU, its cores and its memory; no swap |
| Order of jobs | first come, first served; a shorter job may start earlier when it delays nobody. No priorities or shares between people |
| Limit per person | `prod`: 2 GPUs and 12 cores running at a time. `dev`: 1 GPU and 5 cores. `burst`: none |
| Cores and GPUs | each node has two CPUs with 6 cores (no hyper-threading) and one GPU attached to each; a job gets the cores of its GPU's CPU |
| `burst` | gives way to `prod`: SIGTERM, then killed after 60 s, not restarted |
| Record of jobs | a database on the octopus master, read with `sacct` (state, times, GPUs, peak memory). Nobody is billed and there are no quotas |
| Kept out of jobs on node26 | cores 5 and 11, 16 GB of memory |
| Changing a limit | the time limits, defaults and limits per person are quick to change: ask the head of the group or the octopus admin |

## What comes next

- **ssh into your own running job** on node27 to node30 may be added if it is missed. Until then:
  `srun --jobid=<number> --overlap --pty bash`.
- **The numbers above are a start.** The 2 GPUs per person in `prod` and 1 in `dev`, the 12 h of `dev`, the 24 h and the 60 seconds of `burst`
  can all be changed in a minute. Say so if they do not fit how you work.

**A problem or a surprise?** Tell the octopus admin, with the job number, the command you used and the output of
`scontrol show job <number>`.
