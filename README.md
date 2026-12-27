Aditya Jha, performance modelling at MIPS by GF

### RISC-V simulators

| Pull request | Overview | Contribution |
|---|---|---|
| Olympia [#307](https://github.com/riscv-software-src/riscv-perf-model/pull/307) | Execution-driven mode. Olympia models how fast a CPU runs a program, and used to need a recorded trace first. With this it can run an ELF directly. | Interface between Olympia and a functional simulator, hooks for retires, flushes and stores, and the Pegasus backend |
| Olympia [#311](https://github.com/riscv-software-src/riscv-perf-model/pull/311) | A second backend, Whisper, so either simulator can feed the model | Whisper adapter, and a plugin system that loads backends at run time |
| Pegasus [#328](https://github.com/sparcians/pegasus/pull/328), [#342](https://github.com/sparcians/pegasus/pull/342), [#361](https://github.com/sparcians/pegasus/pull/361) | Zknd and Zkne, the RISC-V instructions for AES. Needed to run crypto code that uses them. | Decryption, encryption and key schedule instructions for RV32 and RV64, with a follow-up S-box fix |
| Pegasus [#323](https://github.com/sparcians/pegasus/pull/323) | Zbkx, small table lookups inside a register. Useful for ciphers that shouldn't leak timing. | `xperm4` and `xperm8` instructions |
| Mavis [#109](https://github.com/sparcians/mavis/pull/109), [#111](https://github.com/sparcians/mavis/pull/111), [#121](https://github.com/sparcians/mavis/pull/121) | Mavis is the decoder that Olympia and Pegasus use. It has to know an instruction before either can run it. | Decoding for the instructions above, including a new instruction form for `aes64ks1i` |
| Mavis [#116](https://github.com/sparcians/mavis/pull/116) | Handling for ISA strings with extensions Mavis doesn't know | Tracking of unknown extensions, so a tool can check what was ignored |

### Machine learning libraries

| Pull request | Overview | Contribution |
|---|---|---|
| JAX [#33552](https://github.com/jax-ml/jax/pull/33552) | Entropy of a Poisson distribution, which SciPy had and JAX didn't | `poisson.entropy`, with separate methods for small, medium and large means, compatible with `jit` |
| JAX [#33522](https://github.com/jax-ml/jax/pull/33522) | Exported functions using Cholesky or SVD crashed when loaded in a new process | LAPACK is now set up before they run |
| TensorFlow [#99904](https://github.com/tensorflow/tensorflow/pull/99904), [#100869](https://github.com/tensorflow/tensorflow/pull/100869) | `tf.math.argmax` misread the axis when it was a small integer type like int16 | Axis is cast before it reaches the kernel, with tests for the other integer types |
| TensorFlow [#99322](https://github.com/tensorflow/tensorflow/pull/99322) | Math functions on sparse tensors, without converting them to dense first | Sparse support for `sin`, `tan`, `asin`, `atan`, `asinh` and `atanh` |
| pandas [#62960](https://github.com/pandas-dev/pandas/pull/62960) | `convert_dtypes` didn't handle complex numbers | Complex columns are now left as they are |
| Keras [#21614](https://github.com/keras-team/keras/pull/21614) | `StringLookup` turns words into ids and back. On PyTorch it didn't return PyTorch types. | Lookups return a `torch.Tensor`, and reverse lookups a Python list |
| OpenCV [#27641](https://github.com/opencv/opencv/pull/27641) | `Subdiv2D` does Delaunay triangulation, but only took whole-number bounds | Support for float rectangles, for very small coordinates |

### Currently looking into

The harder problems close to the hardware:

- **Out-of-order memory systems:** load/store queues, MSHRs, and prefetchers that help without flooding the cache
- **Vector execution:** how one RVV instruction becomes many uops, and where the cycles go
- **ML compilers, down to the metal:** following a JAX function through StableHLO and XLA to the machine code that runs
- **LLM inference on CPUs:** quantized kernels, cache behaviour and memory bandwidth limits
