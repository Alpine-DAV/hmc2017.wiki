https://lc.llnl.gov

## Training Resources
Here are a few links to LLNL training resources, these webpages require you to log in with your LLNL LC account:

*  [LLNL HPC Training Home](https://hpc.llnl.gov/training/tutorials)
*  [Job Scheduling using SLURM](https://computing.llnl.gov/tutorials/moab/)

## Unix Group for Clinic Work
For our clinic work we have a shared unix group `hmc_17`, which allows us manage to file permissions on LC systems.

We also have a shared workspace directory where we can store data files, scripts etc:
* `/usr/workspace/wsa/hmc_17/`

To provide read access to everything under a specific directory with others in the group, run:
```
chgrp -R hmc_17
chmod -R g+rX
```
To provide read and write access to everything under a specific directory with others in the group, run:
```
chgrp -R hmc_17
chmod -R g+wrX
```


## Submitting Jobs
You can run jobs using one or more compute nodes in batch or interactively.

You use slurm commands to submit and manage jobs. 

Most submission commands require a `account`, which is used to track usage (think of it like a bank account you pull out off)

To check which `accounts` you can use, run
```
mdiag -u <username>
```

Most clusters partition compute nodes into groups for specifics use cases, the two primary partitions used on LLNL clusters are: 
 * ``pdebug`` nodes partition for smaller short running jobs, helpful for quick turn around with debugging
 * ``pbatch`` nodes available for larger long running batch jobs, usually includes the majority of the nodes in the cluster 

### Submitting an Interactive Job
``salloc`` Submits a job to use resources interactively in a sub shell of your current shell

 Example: Connect to one compute node:
 ```
 salloc -A <bank>
 ```


``sxterm`` Submits a job to use resources interactively in a new xterm window

 Example:  Obtain an xterm connected to two compute nodes with a total of 16 tasks:  
 ```
 sxterm 2 16 -A <bank>
 ```

### Submitting a Batch Job
 ``sbatch`` Submits a job to run in batch

Example: Submit a job to run on two compute nodes

Sbatch Script:
```
#!/bin/bash
##########
# my_job.sh
##########
#SBATCH -N 2
#SBATCH -J my_job
#SBATCH -t 1:00:00
#SBATCH -p pbatch
#SBATCH -A <bank>
#SBATCH --exclusive
#SBATCH -o _sbatch.out.my_job.%j.%N.txt

date
echo "MY JOB!"
date
```
Submit this script using:

```
sbatch my_job.sh
```

## Running MPI applications 
To launch an MPI application in your batch job script or via your interactive job, you use `srun` instead `mpiexec`.


``srun`` launches an MPI application 

Example: Launch an MPI application using 16 MPI tasks 

```
srun -n 16 my_app
```

## Managing Jobs

``squeue`` shows jobs in the queue or running

Example: Check your jobs in the queue
```
squeue | grep <username>
```

``scancel`` cancels a job by job id

Example: Cancel a job
```
scancel <jobid>
```

``sinfo`` shows info about nodes in partitions 

Example: Find the number of idle nodes
```
sinfo | grep idle
```

## Calc Pi Python Example

### Running via sxterm

Here is how to run our calc pi example using an sxterm on surface.llnl.gov

Submit a job to obtain an sxterm:
```
sxterm 2 16 10 -A wbronze
```

When the job launches and the xterm window appears: 
```
srun -n 16 python calc_pi_mpi.py 
```

Here is the output of an example session:
```
surface100@cyrush:
surface100@cyrush:pwd
/g/g24/cyrush/work/hmc2017/examples
surface100@cyrush:ls
calc_pi_mpi.py  slurm-2574594.out
surface100@cyrush:srun -n 16 python calc_pi_mpi.py 
Hello! I'm rank 5 from 16 running in total...
Hello! I'm rank 7 from 16 running in total...
Hello! I'm rank 3 from 16 running in total...
Hello! I'm rank 1 from 16 running in total...
Hello! I'm rank 9 from 16 running in total...
Hello! I'm rank 11 from 16 running in total...
Hello! I'm rank 13 from 16 running in total...
Hello! I'm rank 15 from 16 running in total...
Hello! I'm rank 10 from 16 running in total...
Hello! I'm rank 6 from 16 running in total...
Hello! I'm rank 2 from 16 running in total...
Hello! I'm rank 14 from 16 running in total...
Hello! I'm rank 4 from 16 running in total...
Hello! I'm rank 8 from 16 running in total...
Hello! I'm rank 12 from 16 running in total...
Hello! I'm rank 0 from 16 running in total...
3.14159265396
```

### Running in batch using sbatch

Here is how to run our calc pi example in a batch job on surface.llnl.gov

Sbatch Script:
```
#!/bin/bash
##########
# my_calc_pi_job.sh
##########
#SBATCH -N 2
#SBATCH -J  my_calc_pi_job
#SBATCH -t 00:10:00
#SBATCH -p pbatch
#SBATCH -A wbronze
#SBATCH --exclusive
#SBATCH -o _sbatch.out.my_calc_pi_job.%j.%N.txt

date
echo "MY CALC PI JOB!"
cd /g/g24/cyrush/work/hmc2017/examples
srun -n 16 python calc_pi_mpi.py 
date
```

Submit the job
```
sbatch my_calc_pi_job.sh
```

Here are the contents of the output file
```
surface86@cyrush:cat _sbatch.out.my_calc_pi_job.2574595.surface83.txt 
Sat Dec  2 13:01:39 PST 2017
MY CALC PI JOB!
Hello! I'm rank 1 from 16 running in total...
Hello! I'm rank 3 from 16 running in total...
Hello! I'm rank 5 from 16 running in total...
Hello! I'm rank 7 from 16 running in total...
Hello! I'm rank 9 from 16 running in total...
Hello! I'm rank 2 from 16 running in total...
Hello! I'm rank 6 from 16 running in total...
Hello! I'm rank 4 from 16 running in total...
Hello! I'm rank 0 from 16 running in total...
3.14159265396
Hello! I'm rank 11 from 16 running in total...
Hello! I'm rank 13 from 16 running in total...
Hello! I'm rank 15 from 16 running in total...
Hello! I'm rank 10 from 16 running in total...
Hello! I'm rank 14 from 16 running in total...
Hello! I'm rank 8 from 16 running in total...
Hello! I'm rank 12 from 16 running in total...
Sat Dec  2 13:01:45 PST 2017
```

## Editors

* vi 
* gedit
* /usr/global/tools/sublime_text_3/sublime_text

## Parallel Debuggers
* Totalview
* DDT 

## Parallel File Systems (lustre)
* /p/lscratchd/<username>

## TPL Installs for Ascent on LC Systems
### Chaos5 (Surface)

Python:
```
/usr/workspace/wsa/hmc_17/tpls/chaos_5_x86_64_ib/spack/opt/spack/linux-rhel6-x86_64/gcc-4.9.3/python-2.7.14-fugu7bypo3viu73fx2fafi4si6lmbpdw/bin/python
```
Includes:
* numpy
* scipy
* scikit-learn
* cython
* scikit-garden (https://github.com/jbearer/scikit-garden)

Host-config file with all Ascent TPLS:
```
/usr/workspace/wsa/hmc_17/tpls/chaos_5_x86_64_ib/surface86-chaos_5_x86_64_ib-gcc\@4.9.3-ascent.cmake 
```

