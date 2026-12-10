---
tags:
  - Slurm
  - Bianca
---

# Using Slurm on Bianca

This page describes how to use Slurm on Bianca.

???- question "What is Slurm?"

    See [the general page on Slurm](slurm.md)

???- question "What is Bianca?"

    See [the general page on Bianca](bianca.md)

See [Slurm troubleshooting](slurm_troubleshooting.md)
how to fix Slurm errors.

## `sbatch` (and `interactive`) on Bianca

`sbatch` (and `interactive`) work the same on all UPPMAX HPC clusters.

???- question "Want to start an interactive session?"

    See [how to start an interactive session on Bianca](start_interactive_session_on_bianca.md)

Here it is shown how to submit a job with:

- command-line Slurm parameters
- Slurm parameters in the script

## `sbatch` a script with command-line Slurm parameters

The minimal command to use `sbatch` with command-line Slurm parameters is:

``` bash
sbatch -A [project_code] [script_filename]
```

where `[project_code]` is the project code, and `[script_filename]`
the name of a bash script, for example:

``` bash
sbatch -A sens2017625 my_script.sh
```

???- question "Forgot your Bianca project?"

    When [login to Bianca's remote desktop environment](../getting_started/login_bianca.md)
    webpage at [https://bianca.uppmax.uu.se](https://bianca.uppmax.uu.se) is
    helpful in showing you your Bianca projects:

    ![An example of the Bianca projects for this user](./img/bianca_login_project_hints_cropped.png)

    > An example of the Bianca projects for this user

???- question "What is in the script file?"

    The script file `my_script.sh` is a minimal example script.
    Such a minimal example script could be:

    ```bash
    #!/bin/bash
    echo "Hello"
    ```

Again, what is shown here is a minimal use of [`sbatch`](../software/sbatch.md).

## `sbatch` a script with Slurm parameters in script

The minimal command to use `sbatch` with Slurm parameters in the script:

``` bash
sbatch [script_filename]
```

where `[script_filename]` the name of a bash script, for example:

``` bash
sbatch my_script.sh
```

The script must contain at least the following lines:

```text
#SBATCH -A [project_code]
```

where `[project_code]` is the project code, for example:

```text
#SBATCH -A sens2017625
```

???- question "Forgot your Bianca project?"

    When [login to Bianca's remote desktop environment](../getting_started/login_bianca.md)
    webpage at [https://bianca.uppmax.uu.se](https://bianca.uppmax.uu.se) is
    helpful in showing you your Bianca projects:

    ![An example of the Bianca projects for this user](./img/bianca_login_project_hints_cropped.png)

    > An example of the Bianca projects for this user

A full example script would be:

```bash
#!/bin/bash
#SBATCH -A sens2017625
echo "Hello"
```

Again, what is shown here is a minimal use of `sbatch`.
See the [general page on Slurm](slurm.md).

## Scheduling an interactive job

Command                                                                                |Description
---------------------------------------------------------------------------------------|------------------------------------
`interactive -A sens2025560`                                                           |CPUs, maximum 12 hours
`interactive -A sens2025560 --qos=short`                                               |CPUs, maximum 15 minutes
`interactive -A sens2025560 --qos=normal`                                              |CPUs, maximum 1 hour
`interactive -A sens202556  --qos=interact`                                            |CPUs, maximum 12 hours
`interactive -A sens2025560 -C gpu --gpus=1 --gpus-per-node=1`                         |GPUs, maximum 12 hours
`interactive -A sens2025560 -C gpu --gpus=1 --gpus-per-node=1 --qos=short`             |GPUs, maximum 15 minutes
`interactive -A sens2025560 -C gpu --gpus=1 --gpus-per-node=1 --qos=normal`            |GPUs, maximum 1 hour
:warning: `interactive -A sens2025560 -C gpu --gpus=1 --gpus-per-node=1 --qos=interact`|:warning: **CPUs**, maximum 12 hours

## Partitions on Bianca

Partition|Description                                                                     |Example
---------|--------------------------------------------------------------------------------|--------
`core`   |(Default) For jobs using one or more cores (16 or less cores)                   |`sbatch -A sens2025560 --partition core`
`node`   |For booking one or more full nodes                                              |`sbatch -A sens2025560 --partition node`
`devel`  |Development and quick testing jobs (max 2 nodes, up to 1 hour, 1 job at a time) |:warning: `sbatch -A sens2025560 --partition devel` does not work
`devcore`|Development and quick testing jobs at the core level (up to 1 hour)             |`sbatch -A sens2025560 --partition devcore`

## Scheduling CPUs

Command                                                                                   |Description
------------------------------------------------------------------------------------------|------------------------------------
`sbatch -A sens2025560 my_job.sh`                                                         |1 CPU core, max 10 minutes
`sbatch -A sens2025560 --partition core`                                                  |1 CPU core, max 10 minutes
`sbatch -A sens2025560 --partition core --time=240:00:00`                                 |1 CPU core, max 240 hours
`sbatch -A sens2025560 --partition node my_job.sh`                                        |1 CPU node, max 10 minutes
`sbatch -A sens2025560 --partition node my_job.sh --time=240:00:00`                       |1 CPU node, max 240 hours
`sbatch -A sens2025560 --partition devel my_job.sh`                                       |:warning: does not work
`sbatch -A sens2025560 --partition devcore my_job.sh`                                     |1 CPU core, max 10 minutes
`sbatch -A sens2025560 --partition devcore my_job.sh --time=01:00:00`                     |1 CPU core, max 1 hour

## Scheduling GPUs

Command                                                                              |Description
-------------------------------------------------------------------------------------|------------------------------------
`sbatch -A sens2025560 -C gpu`                                                       |1 GPU, maximum 10 minutes
`sbatch -A sens2025560 -C gpu --gpus=1 --gpus-per-node=1`                            |1 GPU, maximum 10 minutes
`sbatch -A sens2025560 -C gpu --gpus=1 --gpus-per-node=1 --time=12:00:00`            |1 GPU, maximum 12 hours
`sbatch -A sens2025560 -C gpu --gpus=1 --gpus-per-node=1 --qos=short`                |1 GPU, maximum 10 minutes
`sbatch -A sens2025560 -C gpu --gpus=1 --gpus-per-node=1 --qos=short --time=0:15:00` |1 GPU, maximum 15 minutes
`sbatch -A sens2025560 -C gpu --gpus=1 --gpus-per-node=1 --qos=normal`               |1 GPU, maximum 10 minutes
`sbatch -A sens2025560 -C gpu --gpus=1 --gpus-per-node=1 --qos=normal --time=1:00:00`|1 GPU, maximum 1 hour

## Bianca's Quality of Service flags

Quality of Service flags helps to make HPC clusters be nicer to work with.
For example, if you state your job is short, it may get higher priority.
The most important example is when to start an interactive job:

```bash
interactive -A [your_bianca_project] --qos=interact
```

where `[your_bianca_project]` is your Bianca project, for example:

```bash
interactive -A sens123456 --qos=interact
```

With the `--qos=interact` you are allowed to book a 12 hour session
and you will get it a higher priority.

`qos` option |Scheduling policy |CPU or GPU?
-------------|------------------|----------
`short`      |Maximum 15 minutes|Any
`normal`     |Maximum 1 hour    |Any
`interactive`|Maximum 12 hours  |CPU only (GPU will be ignored)

## [More about slurm on Bianca](slurm_on_bianca_details.md)
