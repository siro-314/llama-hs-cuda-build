# llama-hs CUDA build (T4 / sm_75)

Builds `llama-hs-extract-batch` from llama.cpp PR #27073 with CUDA for sm_75,
so Colab's 2-vCPU runtime does not have to compile it (60-100 min there).

- runner: ubuntu-22.04 (glibc 2.35, same as Colab)
- CUDA: 12.4.1, arch 75 only
- artifact: `llama-hs-cuda75` (tar.gz, 90 days)

Usage on Colab:

```
gh run download -R siro-314/llama-hs-cuda-build -n llama-hs-cuda75
tar -xzf llama-hs-cuda75.tar.gz -C /content/hs-cuda
LD_LIBRARY_PATH=/content/hs-cuda:$LD_LIBRARY_PATH /content/hs-cuda/llama-hs-extract-batch --help
```
