---
title: Slurm on the ICE GPU nodes
---

# Slurm on the ICE GPU nodes

The RTX 4090 nodes of the ICE group (`node26`–`node30`) are managed by the [Slurm](https://slurm.schedmd.com) scheduler. You no longer pick a free GPU by hand: you submit a job, and Slurm starts it on a free GPU or queues it until one is available. The other nodes of [Octopus](/compute/octopus) have no scheduler.

Only members of the ICE group can submit. Conda environments, containers and the `work` directories are used as on the rest of the cluster.

## Where to work

Log in to `node55` and do everything from there: editing, VS Code, `tmux`, submitting jobs. See [Advanced SSH config](/compute/octopus#advanced-ssh-config) to reach it directly from your laptop. `node26`–`node30` are for jobs only, do not log in to them.

`node55` is shared with the other groups and reads the `work` directories more slowly than the GPU nodes, so keep heavy work and large files for a job.

## Run a job

Put your commands in a batch script, for instance `run.sh`:

```sh
#!/bin/bash
#SBATCH --job-name=myrun
#SBATCH --gres=gpu:1                              # one GPU
#SBATCH --time=12:00:00                           # time limit
# Below, write /work2 or /work3 instead of /work if your directory is there.
#SBATCH --output=/work/<username>/myrun-%j.out    # %j is the job number

source ~/anaconda3/etc/profile.d/conda.sh
conda activate igm
cd /work/<username>/myproject
igm_run +experiment=params
```

Then, from `node55`:

```sh
sbatch run.sh       # submit to the prod queue
squeue --me         # your running and waiting jobs
scancel <jobid>     # stop a job
sacct -X            # today's jobs and how they ended
```

The job keeps running after you log out, so there is no need for `tmux`. With the [IGM container](/compute/octopus#igm-with-igm-ngc), drop the two conda lines and put `/soft/containers/igm-ngc` in front of `igm_run`.

For an interactive shell with a GPU:

```sh
salloc --partition=dev --gres=gpu:1
```

The shell opens on the node where a GPU is free. Inside a job your GPU is always number 0, so do not set `CUDA_VISIBLE_DEVICES`. To open a shell inside a running job, for instance to check `nvidia-smi`, use `srun --jobid=<jobid> --overlap --pty bash`.

## Queues

The three queues share the 10 GPUs of `node26`–`node30`.

| Queue | Default time | Maximum time | Per person | Meant for |
|-------|--------------|--------------|------------|-----------|
| `dev` | 30 min | 12 h | 1 GPU | tests and interactive work |
| `prod` | 24 h | 7 days | 2 GPUs | production runs; the default queue |
| `burst` | 2 h | 24 h | no limit | many short runs that can be lost |

A GPU comes with 6 CPU cores and 60 GB of memory; change this with `--cpus-per-task` and `--mem`. Jobs beyond your limit wait in the queue. A job is stopped when its time is up, so give a realistic `--time`.

`burst` runs on the GPUs that `dev` and `prod` leave free. When one of their jobs needs the GPU, the `burst` job gets a `SIGTERM`, is killed 60 seconds later and is not restarted. It suits parameter sweeps and searches: one run per job, results written as you go.

## Rules

- On `node26`–`node30`, start GPU work through Slurm only.
- Write results to your `work` directory, never to `/tmp`.
- Close interactive shells when you are done, since they hold a GPU.
- `node31` is not in Slurm and is used [as before](/compute/octopus#node-configuration).

::: info Full guide
A longer guide is on the cluster at `/soft/slurm/ICE-QUICKSTART.md`. It covers the burst queue in more detail, why a job may wait, and commands for scripts and AI coding assistants. For questions, use the Octopus channel on Discord.
:::
