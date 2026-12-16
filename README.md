![Hi, I’m Jiawen. I build AI agents and backend systems.](./assets/campus.png)

I'm a master's student in Software Engineering at **East China Normal University**. I build tools for research labs and study how software tests evolve as code changes.

## [LabPilot](https://github.com/wjw215/LabPilot) · AI for research labs

I built two LangChain agents to help lab members with purchases and reimbursements. One compares products and checks purchasing rules. The other helps put the paperwork together, even when an invoice arrives weeks later.

> “I picked the second mouse. If I lower my budget to ¥180, how does it compare with the new top result?”

In a run with a simulated catalog, the original pick cost ¥184. The new list had the same model for ¥177.02. LabPilot could compare both offers because it saved the selected SKU separately from the search results.

[Agent code](https://github.com/wjw215/LabPilot/blob/main/labpilot/local/orchestration.py) · [Regression tests](https://github.com/wjw215/LabPilot/blob/main/tests/test_purchase_intent.py) · [Benchmarks](https://github.com/wjw215/LabPilot/blob/main/docs/evaluation/LabPilot-Retrieval-Ablation.md)

## Research

**Can a test still pass after it stops checking the behavior we care about?**

I'm exploring this question in Java projects by tracing how changes in production code affect the values that tests actually assert.

## Other projects

- **Globex** — I built a shopping assistant backend that stores offers in SQLite and sends the agent short summaries.
- **[ImageProcess](https://github.com/wjw215/ImageProcess-main)** — An interactive image processing and segmentation app built with Vue and Django.
- **[myFLWorkSpace](https://github.com/wjw215/myFLWorkSpace)** — Python experiments based on [FedMut](https://ojs.aaai.org/index.php/AAAI/article/view/29146), a federated learning method by Hu et al.
