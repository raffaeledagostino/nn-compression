# Neural Network Compression for HEP Jet Classification

Systematic exploration of pruning and quantization strategies for efficient neural network deployment in High Energy Physics, optimized for hardware synthesis with hls4ml.

## Project Overview

**Objective:** Achieve optimal accuracy-efficiency trade-off for multi-class jet classification through aggressive model compression

**Dataset:** Open-source HEP Jet dataset (multi-class classification)

**Approach:** Grid search over pruning levels and quantization bit-widths to identify minimal architectures suitable for FPGA deployment

## Key Results

- **Optimal Configuration:** ~270 parameters with **<10, 3> bit** precision (total number of bits: 10-bit, integers + sign: 3-bit)
- **Performance:** Maintained competitive AUC scores despite >90% parameter reduction and quantization
- **Hardware Efficiency:** Compression enables real-time inference on resource-constrained hardware

## Methodology

1. **Baseline Training:** Standard neural network on jet dataset
2. **Pruning Exploration:** Systematic removal of low-magnitude weights at multiple sparsity levels
3. **Quantization Scanning:** Evaluated bit-width configurations from 24-bit down to 2-bit precision
4. **Joint Optimization:** Combined pruning + quantization to minimize model size while preserving classification performance


