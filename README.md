# Heng Zhang · 张恒

**AI Algorithm Intern at Stardust AI** · **Undergraduate Researcher at NTU GrAIL**

I study how AI agents remember user preferences. When an agent forgets one, I trace what it stored, what it retrieved and what it used in the answer.

I’m studying Computer Science and Business (Business Analytics) at NTU Singapore. I expect to complete my double degree in May 2028.

**Seeking a summer 2027 AI internship** in Singapore, Shanghai or Beijing.<br>
Early May to early August · 3 months · 5 days a week, full-time

[Portfolio](https://hzhang086.github.io/) · [中文主页](https://hzhang086.github.io/zh.html) · [English CV](https://hzhang086.github.io/assets/Heng-Zhang-CV-EN.pdf?v=202612) · [中文简历](https://hzhang086.github.io/assets/Heng-Zhang-CV-CN.pdf?v=202612) · [LinkedIn](https://www.linkedin.com/in/heng-zhang-734747321/) · [Email](mailto:HZHANG086@e.ntu.edu.sg)

## Agent memory and evaluation

### [MemRoute](https://github.com/HZHANG086/MemRoute) · When should an agent search its history?

A user names Dana as project owner, then withdraws the assignment. Search still finds Dana’s name. Can the agent cite the withdrawal?

Removing up to two irrelevant messages changed the router’s decision in **70 of 110 synthetic histories**. The correct answers and citations stayed the same. Retraining without archive counts reduced those changes to **0 of 110** on the same test.

[Failure analysis](https://github.com/HZHANG086/MemRoute/blob/main/docs/technical-note.md) · [LoCoMo and LongMemEval results](https://github.com/HZHANG086/MemRoute/blob/main/results/public/scores.csv) · [中文指南](https://github.com/HZHANG086/MemRoute/blob/main/docs/zh-CN.md)

### [RAG evaluation](https://github.com/HZHANG086/rag-security-infra/tree/rag-evaluation-inspect/evaluation) · Can a correct answer still have the wrong citation?

With a prefix filter, Qwen2.5-0.5B-Instruct got the facts right on **7 of 8** clean questions. All seven answers had missing or incorrect citations. After LoRA fine-tuning, **8 of 8** answers had both the right fact and a valid citation. I held evidence fixed across 32 synthetic test cases and used Inspect AI to rescore 160 recorded responses across splits and model settings.

## Selected research and applications

- **[GasMind](https://github.com/HZHANG086/GasMind-Knowledge-Base)** · I built Nextruments to turn Chinese instrument requirements into ranked recommendations with sources. The public Neo4j graph has 3,488 nodes and 6,800 relationships. [GasAI-Select](https://github.com/HZHANG086/GasAI-Select) is a separate offline demo with 12 fictional products.
- **[MO-RiskVAE](https://github.com/HZHANG086/MO-RiskVAE)** · As co-first author of the [arXiv preprint](https://arxiv.org/abs/2604.06267), I implemented multimodal survival models and controlled ablations. The hybrid model’s best single-run validation C-index was **0.7788**, compared with 0.7419 for the β-KL baseline.
- **[DUET](https://github.com/HZHANG086/duet-agent-platform)** · I trained and validated MLP expert heads on frozen DINOv2 features for our TikTok TechJam team. [Replay three image reviews](https://hzhang086.github.io/duet-agent-platform/) to inspect expert votes and the effect of JPEG compression.
- **[Cross-domain sentiment classification](https://github.com/HZHANG086/SC4001-GP/tree/submission/group-111)** · I ran 45 RoBERTa LoRA experiments for our team. With 6,400 labelled IMDb reviews, LoRA averaged **94.06%** accuracy on Yelp and Amazon. Full fine-tuning averaged 93.89%.
