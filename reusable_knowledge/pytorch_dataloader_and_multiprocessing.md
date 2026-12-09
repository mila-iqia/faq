# PyTorch `DataLoader` multiprocessing, CUDA, and `fork` vs `spawn`

## Quick overview

- This knowledge is useful when using PyTorch `DataLoader` with `num_workers > 0`, especially in code that initializes CUDA.
- `num_workers=0` keeps data loading in the main process and is much easier to debug.
- Once `num_workers > 0`, PyTorch spawns worker subprocesses, and interactions with CUDA/multithreading can cause failures or strange behavior.
- `torch.multiprocessing.set_start_method("spawn")` is often the safer multiprocessing start method in CUDA programs.
- `spawn` is safer than `fork` for CUDA workloads because worker processes start fresh and do not inherit the parent process’s CUDA state or dead threads.
- The safety of `spawn` usually comes with higher memory usage, because workers do not share parent memory the same way `fork`ed workers can unless special effort is made.

## Detailed explanation

- On Linux, new processes are commonly created with `fork()`. `fork()` creates an almost-identical child-process clone. However, in the child, all threads except the one that called `fork()` are instantly dead.
- Because those other threads may have been holding locks or manipulating data structures, almost nothing is safe to do in a `fork()` of a multithreaded process. Some multithreaded libraries can be written to survive `fork()`, but this is non-trivial.
- The safe pattern in many cases is to `fork()` and then immediately `execve()` a new process image. This replaces the child process with a fresh executable that starts single-threaded from `main`. This is how shells such as `bash` execute commands.
- CUDA is especially known for being `fork`-unsafe. Once CUDA is initialized, it creates background threads. Those threads die in any `fork()`. CUDA also opens GPU devices and maps GPU memory into CPU space, and those resources are not safe to use from a `fork()`ed child process.
- `torch.multiprocessing.set_start_method(method)` accepts multiple methods, but the commonly relevant ones are:
  - `"fork"`: the default. The child is created by `fork()` without an immediate `execve()`. It is cheaper because it does not restart Python, but it is unsafe after the parent has gone multithreaded, which CUDA typically causes.
  - `"spawn"`: the child process is started from scratch by `fork()` followed by an immediate `execve()`, after which the child re-executes Python. The child then learns that it is a worker process. This is safer because the worker starts single-threaded and does not inherit the parent’s CUDA or thread state.
- A `DataLoader` with `num_workers > 0` creates worker subprocesses. If CUDA has already been initialized in the parent process and the multiprocessing start method is not `"spawn"`, worker creation can fail in subtle ways.
- One possible failure pattern is:
  1. A training `DataLoader` is created before CUDA is initialized.
  2. CUDA is initialized during the first training iteration.
  3. A later `DataLoader`, such as a validation `DataLoader` or the second-epoch `DataLoader`, fails to create workers because the parent process is now multithreaded and has initialized CUDA.
- `spawn` starts workers “from scratch,” so they share no memory with the parent process or with each other. By contrast, `fork` can theoretically share a read-only copy of the parent’s memory, including datasets and code, as it existed at the moment of forking.
- Therefore, `spawn` usually uses more memory, growing roughly with the number of workers, unless special effort is made to reduce per-worker memory usage.
- The potential memory advantage of `fork` can easily be lost.