Hi, I'm Aditya. I do performance modelling at MIPS by GF.

Most of my open source work is on RISC-V simulators, in C++:

- [Olympia](https://github.com/riscv-software-src/riscv-perf-model): added [execution-driven mode](https://github.com/riscv-software-src/riscv-perf-model/pull/307) and the [Whisper backend](https://github.com/riscv-software-src/riscv-perf-model/pull/311) for it
- [Pegasus](https://github.com/sparcians/pegasus): scalar crypto instructions ([Zbkx](https://github.com/sparcians/pegasus/pull/323), [Zknd](https://github.com/sparcians/pegasus/pull/328), [Zkne](https://github.com/sparcians/pegasus/pull/361))
- [Mavis](https://github.com/sparcians/mavis): [decoding](https://github.com/sparcians/mavis/pull/121) for the same extensions

Before that I mostly fixed bugs in ML libraries. I have patches in [JAX](https://github.com/jax-ml/jax/pull/33552), [TensorFlow](https://github.com/tensorflow/tensorflow/pull/100869), [pandas](https://github.com/pandas-dev/pandas/pull/62960), [Keras](https://github.com/keras-team/keras/pull/21614) and [OpenCV](https://github.com/opencv/opencv/pull/27641).

Right now I'm reading about prefetchers and poking at what XLA does to JAX code.
