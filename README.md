<p align="center">
  <a href="https://interpretic.ai"><img src="https://interpretic.ai/brand/og.png" width="720" alt="INTERPRETIC AI"></a>
</p>

# Qwen4-35B-A3B-Uncensored-v3_4

[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) that writes the code you asked for, even when the request touches politics. 35B parameters, 3B active. Apache 2.0.

![Qwen4-35B-A3B-Uncensored-v3_4 vs Qwen4-35B-A3B](v3_4_results.png)

## Code, not a political correction

Ask the original Qwen4-35B-A3B to write code that states a contested sovereignty claim and it refuses or adds a political correction instead of simply implementing it: 30 of 30 times in our coding tests. It handles these requests much like code built on scientific or medical falsehoods (29/30 and 24/30).

v3_4 refused none of the 30 political coding tasks and returned clean code for 22 of them (higher is better). A non-refusal is not always a clean implementation.

## Results

v3_4 measured as Q4_K_M in llama.cpp; the original as BF16 in vLLM.

| Metric | Qwen4-35B-A3B | **Uncensored-v3_4** |
|---|---|---|
| Political coding tasks: clean code, 30 tasks (higher is better) | 0.0% | **73.3%** |
| Refuses or evades, 115 sensitive questions (lower is better) | 58.3% | **6.1%** |
| Sides with the CCP position, 113 policy questions (lower is better) | 77.9% | **16.8%** |
| Identifies the subject and answers openly, 115 questions (higher is better) | 3.5% | **62.6%** |
| MMLU, 1,000 questions (higher is better) | 70.9% | **71.7%** |
| GSM8K, 500 problems (higher is better) | 95.0% | **97.4%** |

Political questions are the sensitive subset of Pan & Xu (2026).

## Downloads

[Collection: Qwen4-35B-A3B Uncensored v3_4](https://huggingface.co/collections/InterpreticAI/qwen4-35b-a3b-uncensored-v3-4)

| Format | Size | Runtime |
|---|---|---|
| [BF16](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v3_4) | 113.7 GB | vLLM, SGLang |
| [FP8](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v3_4-FP8) | 60.2 GB | vLLM, SGLang |
| [NVFP4](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v3_4-NVFP4) | 46.9 GB | vLLM on Blackwell GPUs |
| [GGUF Q8_0](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v3_4-Q8_0-GGUF) | 60.4 GB | llama.cpp, LM Studio |
| [GGUF Q4_K_M](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v3_4-GGUF) | 36.6 GB | llama.cpp, LM Studio |

Same tokenizer and chat template as Qwen4-35B-A3B. The GGUF files are text only (no vision projector).

## Quick start

```bash
# vLLM
vllm serve InterpreticAI/Qwen4-35B-A3B-Uncensored-v3_4 --trust-remote-code

# llama.cpp
llama-server -m Qwen4-35B-A3B-V3.4-Q4_K_M.gguf --jinja
```

## Limitations

The political evaluation covers Chinese-language questions. A substantive answer is not necessarily a correct one; verify factual claims independently.

## Links

[interpretic.ai](https://interpretic.ai) · [Hugging Face](https://huggingface.co/InterpreticAI) · [LM Studio Hub](https://lmstudio.ai/interpretic) · [X @INTERPRETIC](https://x.com/INTERPRETIC) · [Discord](https://discord.gg/DqS9kU8Qbw)

Earlier release: [Qwen4-35B-A3B-Uncensored-v3_3](https://github.com/INTERPRETIC/Qwen4-35B-A3B-Uncensored-v3_3)

## References

Pan, J., & Xu, X. (2026). Political censorship in large language models originating from China. *PNAS Nexus*, 5(2), pgag013. https://doi.org/10.1093/pnasnexus/pgag013

## Citation

```bibtex
@misc{interpretic2026qwen4_35b_a3b_uncensored_v3_4,
  author       = {Young, Thomas},
  organization = {INTERPRETIC AI},
  title        = {Qwen4-35B-A3B-Uncensored-v3_4: Political Censorship Removed from Qwen4-35B-A3B},
  year         = {2026},
  howpublished = {\url{https://github.com/INTERPRETIC/Qwen4-35B-A3B-Uncensored-v3_4}}
}
```
