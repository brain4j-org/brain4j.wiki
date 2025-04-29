## What is a benchmark?

A benchmark is a test used to measure the performance of a system. Below are listed some benchmarks with different datasets.

## MNIST DataSet

A collection of 60.000 images of hand-written digits. Ran on CPU with 32 GB of RAM.

- Batch size: 128
- Epoches: 50
- Parameters: 110.170
- MLP: 784 `LINEAR` -> 128 `RELU` -> 64 `RELU` -> 10 `SOFTMAX`

| Framework  | Processor | Time per epoch (s) | Accuracy |
|------------|-----------|--------------------|----------|
| Brain4J    | i5-8400   | ~3,04              | 96,08%   |
| TensorFlow | i5-8400   | ~2,31              | 93.99%   |
| PyTorch    | i5-8400   | TODO               | N/D      |

_Work in progress_