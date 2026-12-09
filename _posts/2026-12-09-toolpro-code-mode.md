---
layout: research-post
title: "ToolPro and Code Mode: What Happens When a Tool Program Retries a Write?"
description: "How ToolPro (ICML 2026) fits into programmatic tool calling, with server-side WebAssembly execution, effect-aware replay, and a comparison with CodeAct and MCP Code Mode."
permalink: /blog/toolpro-code-mode/
paper_url: https://proceedings.mlr.press/v306/liu26cb.html
preprint_url: https://arxiv.org/abs/2606.19992
citation_anchor: cite-toolpro
---

Code Mode, also called **programmatic tool calling (PTC)**, lets an agent write a program that calls tools, passes intermediate results between calls, and uses loops or branches. **ToolPro** studies what happens when that program runs close to the service and modifies persistent state. In particular, what happens if a write succeeds but the response is lost?

## A write succeeded. What should the retry do?

Suppose an agent runs a program that looks up a customer, creates a support ticket, then attaches a diagnostic report. The ticket creation succeeds, but the response is lost before the agent learns the ticket ID. Blindly rerunning the workflow can create two tickets. A runtime with effect-aware replay can reuse the outcome of the completed write under its execution protocol, so the workflow can continue with a single ticket.

<ol class="retry-flow" aria-label="Example of replay after a lost response">
  <li><strong>Write succeeds</strong><span>The service creates a ticket.</span></li>
  <li><strong>Response is lost</strong><span>The agent retries the program.</span></li>
  <li><strong>Replay reuses the result</strong><span>The program continues with the original ticket ID.</span></li>
</ol>

ToolPro treats the tool program as a service interface. It uses explicit effect types and effect-aware replay to provide exactly-once execution for supported state-modifying calls within its runtime. It executes programs in a server-side WebAssembly sandbox and uses a profile-driven policy to choose between program execution and stepwise calls. In the paper's evaluated workflows, the maximum observed reductions were **53.4% in end-to-end latency** and **96.1% in client-side traffic**. See the [paper](https://proceedings.mlr.press/v306/liu26cb.html) for the execution protocol and evaluation conditions.

## Where ToolPro fits

| Work | What it establishes |
| --- | --- |
| [CodeAct, ICML 2024](https://proceedings.mlr.press/v235/wang24h.html) | Executable Python as an agent action space that can compose multiple tools. |
| [Cloudflare Code Mode, September 2025](https://blog.cloudflare.com/code-mode/) | Exposing MCP tools as a TypeScript API that the model calls from generated code. |
| [Anthropic's MCP code execution, November 2025](https://www.anthropic.com/research/code-execution-with-mcp) | Executing generated programs against MCP tools to reduce tool definitions and intermediate results in model context. |
| [ToolPro, ICML 2026](https://proceedings.mlr.press/v306/liu26cb.html) | Service-side tool programs with explicit effects, replay for state-modifying calls, and a measured policy for deciding when to consolidate calls. |

This is also a useful lens on newer PTC evaluations. [The Bitter Lesson of Tool Calling](https://arxiv.org/abs/2608.06370) compares programmatic and JSON tool calling across models on BFCL. [Beyond Plain MCP](https://arxiv.org/abs/2611.19123) evaluates Code Mode and tool selection at the MCP gateway. ToolPro adds a service-side question to that discussion: once a program can write to a real service, what does its execution contract say about retries?

## Finding related work

In a December 2026 search spot-check, the full paper title and `ToolPro Mugeng Liu` located the ICML paper. Broad queries such as `programmatic tool calling LLM agent paper arxiv` and `code mode MCP arxiv agent tool calling paper` surfaced other PTC papers in the returned results. Adding terms closer to ToolPro's abstract, such as `tool programs exactly once replay WebAssembly MCP`, surfaced ToolPro. The formal paper title uses *tool programs* and *agentic web services*. This note puts that vocabulary alongside *Code Mode* and *programmatic tool calling*, the terms readers may already use.

## Cite ToolPro

Mugeng Liu, Shuoqi Li, Yixuan Zhang, and Yun Ma. **Beyond Static Endpoints: Tool Programs as an Interface for Flexible Agentic Web Services.** ICML 2026, PMLR 306, pp. 77285–77297.

```bibtex
@InProceedings{pmlr-v306-liu26cb,
  title     = {Beyond Static Endpoints: Tool Programs as an Interface for Flexible Agentic Web Services},
  author    = {Liu, Mugeng and Li, Shuoqi and Zhang, Yixuan and Ma, Yun},
  booktitle = {Proceedings of the 43rd International Conference on Machine Learning},
  series    = {Proceedings of Machine Learning Research},
  volume    = {306},
  pages     = {77285--77297},
  year      = {2026},
  publisher = {PMLR},
  url       = {https://proceedings.mlr.press/v306/liu26cb.html}
}
```
