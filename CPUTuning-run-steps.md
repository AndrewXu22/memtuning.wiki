This is a summary of the running steps for CPUTuning:

Major: **run the script 'GPUTuner_run_shared_texture_constant.sh'**

It includes:
1. make the _**activeharmony-GPUTuner**_ (install all functions related to activeharmony-GPUTuner)
2. Go to _**constant_memory**_, run the 'GPUTuner-run-directly.sh'
  2.1 It should call the make in constant_memory, which refers to the makefile in this directory.
3. Go to _**texture_memory**_, run the 'GPUTuner-run-directly.sh'
4. Go to _**shared_memory**_, run the 'GPUTuner-run-directly.sh'