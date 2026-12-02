<div align="center">

# Min Htet Myet (Mattral)

**ML Systems Engineer · Distributed Training · LLM Infrastructure**

*I build ML systems, and I try to understand why they fail when they do.*

[mattral.tech](https://mattral.tech) · [Medium](https://medium.com/@mattral-lifelong-learning)

</div>

---

## What I actually do

I work in the space between clean research ideas and the messy reality of clusters that fail, data that drifts, and models that need to stay honest in production.

Work at my employer is not public. Everything here is my own, and each README says what was measured and what was not.

---

## Upstream contributions

Small fixes in core infrastructure, all merged:

| Project | What was fixed | Link |
|---------|----------------|------|
| **Triton** | NaN handling in `tl.argmin` / `tl.argmax` in the interpreter | [PR #10699](https://github.com/triton-lang/triton/pull/10699) · [write-up](https://pub.towardsai.net/inside-pr-10699-how-a-missing-elif-let-nan-win-in-tritons-interpreter-0f6321531d7f) |
| **TensorFlow** | `swapaxes` now raises on an out-of-bounds axis | [PR #122544](https://github.com/tensorflow/tensorflow/pull/122544) · [write-up](https://www.towardsdeeplearning.com/same-input-two-outcomes-debugging-a-silent-eager-xla-divergence-in-tensorflow-ee207832e866) |
| **Megatron-LM** | Crash in `get_grad_norm_fp32` on an empty gradient list | [PR #5530](https://github.com/NVIDIA/Megatron-LM/pull/5530) · [write-up](https://blog.devgenius.io/a-silent-crash-in-megatron-lms-gradient-clipping-and-a-reviewer-who-made-my-fix-better-da1a772a38dc) |

---

## Selected work

> I'd rather have a few things that are real than many that just look good on a profile.

| Project | What it is | Measured |
| ------- | ---------- | -------- |
| **[FlashSpec](https://github.com/Mattral/FlashSpec)** | Speculative decoding for Hugging Face models | 1.26–1.67× faster than compiled `generate` on one T4, batch 1<br>[![Downloads](https://static.pepy.tech/personalized-badge/flashspec?period=total&units=international_system&left_color=grey&right_color=red&left_text=downloads)](https://pepy.tech/project/flashspec) |
| **[simd-ml-kernels](https://github.com/Mattral/simd-ml-kernels)** | AVX2, AVX-512 and VNNI kernels for inference arithmetic | 1.02–1.69× llama.cpp decode speed on Llama-3.2-1B, nine configurations<br>Per-case results in the README |
| **[KANX](https://github.com/Mattral/KANX)** | Kolmogorov–Arnold networks for PyTorch, TensorFlow and ONNX | 5.1× fewer parameters than the MLP, with lower test error, on a smooth 2-D target (three seeds)<br>[![Downloads](https://static.pepy.tech/personalized-badge/kanx?period=total&units=international_system&left_color=grey&right_color=red&left_text=downloads)](https://pepy.tech/project/kanx) |
| **[guardrail-rs](https://github.com/Mattral/guardrail-rs)** | LLM security proxy in Rust | 47 µs to screen an 8 KB request<br>40% injection recall with the optional model on 263 labelled prompts · [Details](https://github.com/Mattral/guardrail-rs/blob/ab28a77/eval/RESULTS.md) |
| **[filing-qa](https://github.com/Mattral/filing-qa)** | Question answering over financial filings, with cited answers | Every stated number is checked against its retrieved sources<br>On a 119-question set, the six it flagged were all correct derivations |
| **[moe-engine](https://github.com/Mattral/Composed-Mixture-of-Experts-Engine)** | Mixture-of-Experts training runtime | Node-kill recovery on CPU: 20/20 vs 1–2/20 with torchrun's default<br>Every parallel mode matches a single-device reference on CPU in CI; expert, tensor, sequence and FSDP2 also on 4 T4s<br>[What's verified](https://github.com/Mattral/Composed-Mixture-of-Experts-Engine/blob/main/docs/status.md) |


---

## Problem-solving

<div align="center">

<table>
  <tr>
    <td align="center">
      <a href="https://leetcode.com/u/MattralDontGiveUp/"><img src="https://leetcard.jacoblin.cool/MattralDontGiveUp?theme=dark&font=Yuji%20Syuku&hide_border=true" alt="LeetCode stats" /></a>
    </td>
  </tr>
</table>

</div>
