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