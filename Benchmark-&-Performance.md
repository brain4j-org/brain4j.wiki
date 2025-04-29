## What is a benchmark?

....

## Performance

A benchmark is a test used to measure the performance of a system.

### MNIST DataSet

A collection of 60000 images of hand-written digits. Ran on CPU with 32 GB of RAM.

- Batch size: 128
- Epoches: 50

| Framework  | Processor | Time per epoch (s) | Epoches | Accuracy |
|------------|-----------|--------------------|---------|----------|
| Brain4J    | i5-8400   | ~3.04              | 50      | 96,08%   |
| TensorFlow | i5-8400   | TODO               | 50      | N/D      |
| PyTorch    | i5-8400   | TODO               | 50      | N/D      |