<h1 align="center">Hi 👋, I'm Bala Vighnesh Reddy</h1>

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&duration=3000&pause=600&color=ECEFF4&background=2E344000&center=true&vCenter=true&width=640&lines=Machine+Learning+Engineer+%40+Aiverbalyze;Speech+recognition+and+voice+agents;LLM+post-training+with+RL;LLM+inference+from+scratch)](https://makireddyvighnesh.github.io/)

</div>

<div align="center">
  <a href="https://makireddyvighnesh.github.io/"><img src="https://img.shields.io/badge/website-%232E3440.svg?&style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://makireddyvighnesh.github.io/resume.pdf"><img src="https://img.shields.io/badge/resume-%232E3440.svg?&style=for-the-badge&logo=readthedocs&logoColor=white" alt="Resume"></a>
  <a href="https://www.linkedin.com/in/makireddy-bala-vighnesh-324278253"><img src="https://img.shields.io/badge/linkedin-%232E3440.svg?&style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://huggingface.co/makireddyvighnesh"><img src="https://img.shields.io/badge/hugging_face-%232E3440.svg?&style=for-the-badge&logo=huggingface&logoColor=FFD21E" alt="Hugging Face"></a>
  <a href="mailto:makireddyvighnesh@gmail.com"><img src="https://img.shields.io/badge/email-%232E3440.svg?&style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</div>

<br>

<table align="center">
  <tr>
    <td colspan="2"><img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=Makireddyvighnesh&bg_color=2e3440&hide_border=true&point=false&line=88c0d0&radius=8&area=true&area_color=88c0d0&title_color=ffffff&color=ffffff" alt="Contribution graph"></td>
  </tr>
  <tr>
    <td><img src="https://streak-stats.demolab.com?user=Makireddyvighnesh&theme=nord&hide_border=true" alt="GitHub streak"></td>
    <td><img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Makireddyvighnesh&theme=nord_dark" alt="Profile summary"></td>
  </tr>
</table>

---

### About

- **At work**, I train speech recognition models and build real-time voice agents. Our multilingual Indic ASR model covers 12 languages with an average OIWER of 19.2%.
- **Outside work**, I post-train small LLMs with reinforcement learning, build the environments they learn in, and write inference code from scratch to see where the time goes.
- **Before this**, I worked on computer vision at BigThinx and medical imaging at IF MedTech. B.Tech in CSE from IIIT Manipur (2025).

### Selected work

| Project | What I built | Result |
| :-- | :-- | :-- |
| **[Data-analysis agent with GRPO](https://github.com/Makireddyvighnesh/lfm2.5-data-agent-grpo)** | Trained LFM2.5-2.6B to answer questions about data files by running code in a sandbox, trained across four agent harnesses. vLLM and the LoRA trainer share one L4 GPU. | **52.0%** on OpenCode and **54.0%** on Claude Code, both held out of training (published baseline: 49.6%, 48.8%) |
| **[MiniLLM inference engine](https://github.com/Makireddyvighnesh/mini-inference-engine)** | An LLM serving engine for Qwen3-4B-FP8 on one L4, built one technique at a time: KV cache, continuous batching, paged KV, CUDA Graphs, prefix caching, Triton kernels. | **22.6 ms** per token on one request (vLLM 23.9, SGLang 22.8). Chunked prefill cut the worst pause from 3.26 s to 0.17 s |
| **Text-to-SQL with SFT + GRPO** | Fine-tuned Qwen3-4B with QLoRA on 9,000+ Spider and BIRD questions with reasoning written by DeepSeek, then trained it with GRPO on an execution-based reward. | **86.7%** pass@4 on Spider dev, **70.7%** on BIRD dev |
| **[Telugu RL environments](https://github.com/Makireddyvighnesh/telugu-rl-envs)** | RL environments for Telugu on OpenEnv, with a GRPO-trained [1.5B model](https://huggingface.co/makireddyvighnesh/Qwen2.5-1.5B-Instruct-telugu-translit-grpo) and a 0.5B student trained by on-policy distillation. | Transliteration exact match **4.6% → 29.1%** |

### Smaller projects

- **[looped-specdec](https://github.com/Makireddyvighnesh/looped-specdec)**: speculative decoding from scratch, then self-speculative decoding (LoopSpec) on looped models. 1.22× faster than plain decoding on Inkling-2-Mini.
- **[pagevoice](https://github.com/Makireddyvighnesh/pagevoice)**: a Windows app that reads articles and highlighted text aloud, offline on the CPU.

### Tools

**Training:** PyTorch, Hugging Face Transformers, TRL, LoRA / QLoRA, GRPO, SFT, on-policy distillation<br>
**Inference:** vLLM, Triton, CUDA Graphs, FP8<br>
**Languages:** Python, C/C++, TypeScript

---

<p align="center"><sub>Happy to talk about RL post-training, inference or speech. <a href="mailto:makireddyvighnesh@gmail.com">Email me</a>.</sub></p>
