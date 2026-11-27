# Generative AI Course

**[Read the full course online](https://clmntgq.github.io/GEN_AI_course/course/generative-ai/)** · [Course overview](https://clmntgq.github.io/GEN_AI_course/)

A 20-hour, English-language course by Clément Gicquel. It combines mathematical foundations, hands-on exercises, and a group project. The course follows large language models from tokenization and transformer internals through training, adaptation, alignment, and evaluation.

## Course outline

| Module | Topics |
| --- | --- |
| 1. Foundations | Generative models, tokenization, and embeddings |
| 2. Architecture | Transformers, self-attention, and positional encoding |
| 3. Training at scale | Pretraining, scaling laws, and mixture of experts |
| 4. Using LLMs | Prompting, in-context learning, and decoding |
| 5. Adapting LLMs | Fine-tuning, PEFT, LoRA, and QLoRA |
| 6. Alignment | RLHF, DPO, and reinforcement learning with verifiable rewards |
| 7. Augmenting LLMs | Retrieval-augmented generation (RAG), agents, and tool use |
| 8. Evaluation and responsible AI | LLM evaluation, multimodality, risks, and governance |

In the group project, teams choose an adaptation strategy for a concrete task and justify it using constraints such as data availability, compute budget, latency, and the need for up-to-date information.

**Prerequisites** include basic Python and machine learning, plus familiarity with linear algebra and probability.

## Run the site locally

Use Node.js 22, the version used by the GitHub Pages workflow. From the repository root, run:

```bash
npm install
npm run dev
```

To build and preview the static site, run:

```bash
npm run build
npm run preview
```

The site uses Astro Starlight, Mermaid, and the DEFTECH theme. GitHub Actions builds and publishes it to GitHub Pages on pushes to `main`.

## Contribute

The course text is in [`generative-ai.md`](src/content/docs/course/generative-ai.md). To suggest a correction, open an issue or submit a pull request from a fork. Include the section title and a short explanation of the change.

[MIT License](LICENSE)
