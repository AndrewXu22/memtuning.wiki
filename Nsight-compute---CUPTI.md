# Nsight compute

1. Please use the 425.25 drivers provided with CUDA Toolkit 10.1 Update 1 production release or a more recent version.

2. Query metrics : `--query-metrics`

3. Permanently store the profiler report, use `-o` to specify the output filename.

4. If have error : Error: ERR_NVGPUCTRPERM - The user does not have permission to access NVIDIA GPU Performance Counters on the target device 0. Then use **sudo** with nsight.

