# Credits for the Qwen4 branches

These branches are built on other people's work. What is whose:

- **AlexSkellington/llama.cpp-pascal** (Alex Skellington): the fork itself, the Pascal (SM 6.1) kernel and runtime work all of this
  sits on, and the `lab/qwen4-hc-sm61` branch that `qwen4-hc-sm61-kt` is based on, including his commits
  `df3a8a398` (model: backport Qwen4 35B-A3B support), `fd3059cbb` (cuda: specialize BF16 narrow matvec on SM 6.1),
  `c393a4142` (cuda: reuse Pascal BF16 weights for multi-token matvec) and `d888af717`. Those commits are unchanged and keep their
  original authorship. The launch-shape commit here only adds entries to the dispatch his kernels already use, and the per-shape
  scheduler commit extends the scheduler pool already in his tree to short main-decoder batches.
- **ggml-org/llama.cpp #33626** by ngxson (model: qwen4): the Qwen4 model support applied in `qwen4-9497703`.
- **ggml-org/llama.cpp #33702** by am17an (qwen4exp: MTP eh_proj as one matmul over all streams and tokens) and
  **#33707** by 3219378872 (cuda: fuse SIGMOID -> SCALE -> DSV4_HC_POST for qwen4exp): applied in `qwen4-9497703-speed` and
  `qwen4-hc-sm61-kt`. The code is theirs; only the adaptation to this fork was done here.
- **Piggidragon/llama.cpp PR #47**, after the drafter choice in Strata by Niko1221: `--spec-select` is a port of that work.
- **Unsloth**: the Qwen4-35B-A3B GGUF files (UD-IQ4_XS, Q8_0) and importance matrix used for every measurement in the write-up.
  The UD-IQ4_XS tensor-type mix described there is Unsloth's recipe.
- **llama.cpp / ggml authors** (see `AUTHORS`): everything else. Licence: MIT, as upstream.

Added in these branches (Sam Davila): the port and integration of the above onto this fork, the optional reduced-vocabulary MTP
draft head for qwen4exp (following the draft-head scheme already in this fork), the SM 6.1 launch-shape table for Q8_0 / Q6_K / Q5_K
matvec, the per-shape schedulers for short main batches, the `LLAMA_UB_TIMING` diagnostic, and the measurements.

If an attribution here is wrong or incomplete, please say so and it will be corrected.
