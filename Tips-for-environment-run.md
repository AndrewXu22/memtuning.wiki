1. Check if testbed has GPU:
`lshw -C display`

# Run jobs in LC nodes:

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

 Example: download.nvidia.com/tesla/**390.116**/NVIDIA-Linux-x86_64-**390.116**.run

2. Now install CUDA:

3. For script: 
* Remember to get the **.out** file in spam benchmark before run the script: go to **spmv** directory then use "**make check**".
* Modify the script in nvprof ---xxx--- ./**spmv.out**
