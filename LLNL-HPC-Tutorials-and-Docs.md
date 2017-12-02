Here are a few links to LLNL training resources, these webpages require you to log in with your LLNL LC account:

*  [LLNL HPC Training Home](https://hpc.llnl.gov/training/tutorials)
*  [Job Scheduling using SLURM](https://computing.llnl.gov/tutorials/moab/)

For our clinic work we have a shared unix group `hmc_17`, which allows us manage file permissions on LC systems.

We also have a shared workspace directory, where we can store data files, scripts etc:
* `/usr/workspace/wsa/hmc_17/`

To provide read access to everything under a specific directory with others in the group you can use:
```
chgrp -R hmc_17
chmod -R g+rX
```

