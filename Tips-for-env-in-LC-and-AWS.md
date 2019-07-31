1. Check if testbed has GPU:
`lshw -C display`

# Run jobs in LC nodes:

## run interactive jobs 

find proper servers:

`sinfo`

then run the script in server:

`srun -N1 -n1 -ppvis xxx.sh`

make script in log-in node:

`module avail` : manager different version of driver

`module load cuda/10.0.130` : load specific version of driver


## Use Lassen Supercomputer

get one computation node and specify the minutes need

`lalloc 1 -W 480 `

## Interactive Jobs (pdebug):

* Most LC clusters have a pdebug partition that permits users to run "interactively" from a login node.

* Your job is launched from the login node command line using the srun command - covered in the Starting Jobs section.
* The job then runs on a pdebug compute node(s) - NOT on the login node
* stdin, stdout, stderr are handled to make it appear the job is running locally on the login node
* Important: As the name pdebug implies, interactive jobs should be short, small debugging jobs, not production runs:
* * Shorter time limit
* * Fewer number of nodes permitted
* * There is usually a "good neighbor" policy in effect - don't monopolize the queue
* Some clusters may have additional partitions permitting interactive jobs.
* Although the pdebug partition is generally associated with interactive use, it can also be used for debugging jobs submitted with a batch script (next).

Interactive use example, from the login node command line. Specifies 2 nodes (-N), 16 tasks (-n) and the interactive **pdebug** partition (-p):

`srun -N2 -n16 -ppdebug myexe`


# Run script in AWS GPU instance

1. AWS GPU instance only has a GPU, does not have driver, so the first step is to install NVIDIA Driver by following the official installation:

   [Install GPU driver](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-nvidia-driver.html)


   In the step 7, for P3 instance, get the proper driver here: [driver](https://www.nvidia.com/content/DriverDownload-March2009/confirmation.php?url=/tesla/390.116/NVIDIA-Linux-x86_64-390.116.run&lang=us&type=Tesla)

 Example: https://www.nvidia.com/content/DriverDownload-March2009/confirmation.php?url=/tesla/418.67/NVIDIA-Linux-x86_64-418.67.run&lang=us&type=Tesla

2. Now install CUDA:

3. For script: 
* Remember to get the **.out** file in spam benchmark before run the script: go to **spmv** directory then use "**make check**".
* Modify the script in nvprof ---xxx--- ./**spmv.out**

Sample output in output.log:

==1818== NVPROF is profiling process 1818, command: ./spmv.out
==1818== Some kernel(s) will be replayed on device 0 in order to collect all events/metrics.
==1818== Profiling application: ./spmv.out
==1818== Profiling result:
==1818== Metric result:
Invocations                               Metric Name                                Metric Description         Min         Max         Avg
Device "Tesla V100-SXM2-16GB (0)"
    Kernel: spmv_kernel(float const *, int const *, int const *, float const *, int, float*)
          5                         flop_count_sp_fma   Floating Point Operations(Single Precision FMA)     5193216     5193216     5193216
          5                         flop_count_dp_fma   Floating Point Operations(Double Precision FMA)           0           0           0
          5                        inst_compute_ld_st                           Load/Store Instructions    18660096    18660096    18660096
          5                             inst_executed                             Instructions Executed     2602148     2602148     2602148
          5                                inst_fp_32                           FP Instructions(Single)     5693184     5693184     5693184
          5                                inst_fp_64                           FP Instructions(Double)           0           0           0
          5                              inst_integer                              Integer Instructions    27354964    27354964    27354964
          5                    dram_read_transactions                   Device Memory Read Transactions     1370783     1372163     1371293
          5                   dram_write_transactions                  Device Memory Write Transactions      110097      110520      110358

# Install CUDA and NVIDIA Driver in AWS instance

### 1.install cuda before the driver

  get the proper cuda-toolkit from here: [link](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1804&target_type=debnetwork)

  follow the Installation Instruction (4 steps) in the page

### 2.install Nvidia driver 

  follow the instruction in AWS tutorial ([AWS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-nvidia-driver.html)). Note that use **ubuntu** and **P3** instance.

  In step 7, ge the proper driver from wget in Nvidia website: ([driver](https://www.nvidia.com/Download/index.aspx?lang=en-us))

# Use Nvidia-docker 2.0 in AWS instance:

1. First try apt-get install Nvidia-docker

  Note: if current docker version in instance is the newest, it will automatically install the Nvidia-docker. If docker is not the newest, it will show msg about it.

2. Uninstall docker and reinstall newest docker in AWS
  
  Follow this tutorial: [Install Docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

# Adding a file to a repository using the command line: [link](https://help.github.com/en/articles/adding-a-file-to-a-repository-using-the-command-line)

# Supported GPU in Nsight:

[Supported GPU](https://docs.nvidia.com/nsight-compute/ReleaseNotes/index.html#gpu-support)

[LC GPU details](https://computing.llnl.gov/tutorials/linux_clusters/#GPU)

| LC cluster | Nsight runable | Details|
|------|------|----|
| Pascal | No | Pascal GP100|
| Surface | No |  Kepler GK110B  |
| Lassen | Yes | Volta |
| Oslic | | |