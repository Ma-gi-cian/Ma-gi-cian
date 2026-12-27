Hi, I'm Aditya. I do performance modelling at MIPS by GF.

Most of my open source work is on RISC-V simulators, in C++.

| PR | What it is and what it's for | What I did |
|---|---|---|
| Olympia [#307](https://github.com/riscv-software-src/riscv-perf-model/pull/307) | Execution-driven mode. Olympia models how fast a CPU runs a program, and used to need a recorded trace first. With this it can run an ELF directly. | Wrote the interface between Olympia and a functional simulator, the hooks for retires, flushes and stores, and the Pegasus backend |
| Olympia [#311](https://github.com/riscv-software-src/riscv-perf-model/pull/311) | A second backend, Whisper, so you can choose which simulator feeds the model | Wrote the Whisper adapter and moved the backends into plugins that load at run time |
| Pegasus [#328](https://github.com/sparcians/pegasus/pull/328), [#342](https://github.com/sparcians/pegasus/pull/342), [#361](https://github.com/sparcians/pegasus/pull/361) | Zknd and Zkne, the RISC-V instructions for AES. Needed to run crypto code that uses them. | Implemented decryption, encryption and the key schedule for RV32 and RV64, and later fixed a wrong S-box in my first version |
| Pegasus [#323](https://github.com/sparcians/pegasus/pull/323) | Zbkx, small table lookups inside a register. Useful for ciphers that shouldn't leak timing. | Implemented `xperm4` and `xperm8` |
| Mavis [#109](https://github.com/sparcians/mavis/pull/109), [#111](https://github.com/sparcians/mavis/pull/111), [#121](https://github.com/sparcians/mavis/pull/121) | Mavis is the decoder that Olympia and Pegasus use. It has to know an instruction before either can run it. | Added decoding for the instructions above, including a new instruction form for `aes64ks1i` |
| Mavis [#116](https://github.com/sparcians/mavis/pull/116) | Handling for ISA strings with extensions Mavis doesn't know | Made it keep a list of them, so a tool can check what was ignored |

I've also fixed things in ML libraries.

| PR | What it is and what it's for | What I did |
|---|---|---|
| JAX [#33552](https://github.com/jax-ml/jax/pull/33552) | Entropy of a Poisson distribution, which SciPy had and JAX didn't | Wrote it with a different method for small, medium and large means, so it works under `jit` |
| JAX [#33522](https://github.com/jax-ml/jax/pull/33522) | Exported functions using Cholesky or SVD crashed when loaded in a new process | Made JAX set up LAPACK before running them |
| TensorFlow [#99904](https://github.com/tensorflow/tensorflow/pull/99904), [#100869](https://github.com/tensorflow/tensorflow/pull/100869) | `tf.math.argmax` misread the axis when it was a small integer type like int16 | Found the cause, cast the axis before it reaches the kernel, and added tests for the other types |
| TensorFlow [#99322](https://github.com/tensorflow/tensorflow/pull/99322) | Math functions on sparse tensors, without converting them to dense first | Added `sin`, `tan`, `asin`, `atan`, `asinh` and `atanh` |
| pandas [#62960](https://github.com/pandas-dev/pandas/pull/62960) | `convert_dtypes` didn't handle complex numbers | Made it leave complex columns as they are |
| Keras [#21614](https://github.com/keras-team/keras/pull/21614) | `StringLookup` turns words into ids and back. On PyTorch it didn't return PyTorch types. | Made lookups return a `torch.Tensor`, and reverse lookups a Python list |
| OpenCV [#27641](https://github.com/opencv/opencv/pull/27641) | `Subdiv2D` does Delaunay triangulation, but only took whole-number bounds | Added support for float rectangles, for very small coordinates |

Right now I'm reading about prefetchers and poking at what XLA does to JAX code.
