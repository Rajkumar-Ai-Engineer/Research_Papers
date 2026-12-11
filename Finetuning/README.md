# Fine-tuning and Efficient LLMs

This directory contains research papers covering quantization, efficient fine-tuning and training, mixture-of-experts models, knowledge distillation, and quantization security.

## Papers

### Quantization

- [GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers](2210.17323v2.pdf) - [arXiv:2210.17323](https://arxiv.org/abs/2210.17323)
- [AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration](2306.00978v6.pdf) - [arXiv:2306.00978](https://arxiv.org/abs/2306.00978)
- [The Era of 1-bit LLMs: All Large Language Models are in 1.58 Bits](2402.17764v1.pdf) - [arXiv:2402.17764](https://arxiv.org/abs/2402.17764)
- [EfficientQAT: Efficient Quantization-Aware Training for Large Language Models](2407.11062v3.pdf) - [arXiv:2407.11062](https://arxiv.org/abs/2407.11062)
- [Benchmarking Post-Training Quantization in LLMs: Comprehensive Taxonomy, Unified Evaluation, and Comparative Analysis](2502.13178v4.pdf) - [arXiv:2502.13178](https://arxiv.org/abs/2502.13178)
- [Mind the Gap: A Practical Attack on GGUF Quantization](2505.23786v3.pdf) - [arXiv:2505.23786](https://arxiv.org/abs/2505.23786)

### Model architecture and compression

- [Mixture of Experts in Large Language Models](2507.11181v2.pdf) - [arXiv:2507.11181](https://arxiv.org/abs/2507.11181)
- [Knowledge Distillation for Large Language Models](2603.13765v1.pdf) - [arXiv:2603.13765](https://arxiv.org/abs/2603.13765)

## Reading map

1. Start with the post-training quantization papers for common compression methods.
2. Compare GPTQ, AWQ, and 1.58-bit quantization approaches to understand their assumptions and tradeoffs.
3. Use EfficientQAT and the benchmarking paper to study quantization-aware training and evaluation.
4. Review the GGUF attack paper for quantization-related security concerns.
5. Continue with mixture-of-experts and knowledge distillation for architectural and compression alternatives.
