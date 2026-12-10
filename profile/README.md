**Specialized intelligence.** One platform to train, deploy, and improve custom models and agents.

[Website](https://www.outerproduct.com) · [Docs](https://docs.outerproduct.com/introduction) · [Blog](https://www.outerproduct.com/blog) · [Hugging Face](https://huggingface.co/outerproduct) · [X](https://x.com/OuterProductAI) · [LinkedIn](https://www.linkedin.com/company/outerproduct/)

### Kronecker decision models

Small open-weight language models fine-tuned with LoRA into classifiers for tabular and relational data, trained on
OuterProduct. Each repository holds the results and the code to reproduce them.

| Repository | Benchmark | Result |
|---|---|---|
| [multabench](https://github.com/OuterProduct-ai/multabench) | MulTaBench, core text classification | Kronecker-9B: #2 of 219, Elo 2291 |
| [relbench](https://github.com/OuterProduct-ai/relbench) | RelBench, 12 entity-classification tasks | Qwen3.5-2B ensemble: mean test AUROC 0.806 (base 0.670) |

Write-up: [Tabular classification with language models](https://www.outerproduct.com/blog/tabular-classification-with-language-models).

### Skills

[outerproduct-skills](https://github.com/OuterProduct-ai/outerproduct-skills): workflows for the OuterProduct MCP
server, such as churn win-back briefings and suspicious-activity reports.
