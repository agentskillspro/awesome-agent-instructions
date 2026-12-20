# Awesome LLM Testing

A curated list of open source tools and research for testing prompts, agents and LLM applications: test frameworks, regression checks in CI, model comparison, red teaming, mocking and evaluation in production.

Software teams test their code before they ship it, but a change to a prompt, a model version or an agent's instructions can change what an application does without changing a line of code. LLM testing tools close that gap. They let you write test cases for prompts and agents, check answers with rules or with another model acting as a judge, compare models on your own tasks before you switch, probe an application for unsafe behaviour, replace a real model with a fake one so tests run offline, and keep scoring an application once it is live. This list collects the open source tools in that space, grouped by the job they do, with a short list of papers on how to evaluate LLM outputs well.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are projects by the maintainers of this list, and entries marked "(maintained by the list authors' affiliates)" come from organisations run by the same people; see [Disclosure](#disclosure).

## Contents

- [Test frameworks](#test-frameworks)
- [Regression checks and prompt comparison](#regression-checks-and-prompt-comparison)
- [Model comparison and benchmark harnesses](#model-comparison-and-benchmark-harnesses)
- [Agent benchmarks](#agent-benchmarks)
- [Red teaming and vulnerability scanning](#red-teaming-and-vulnerability-scanning)
- [Mocking and recording LLM calls](#mocking-and-recording-llm-calls)
- [Evaluation in observability platforms](#evaluation-in-observability-platforms)
- [Research](#research)
- [Related lists](#related-lists)

## Test frameworks

- [autoevals](https://github.com/braintrustdata/autoevals) - Braintrust's library of ready-made scorers, including LLM-as-a-judge, heuristic and embedding-based checks.
- [continuous-eval](https://github.com/relari-ai/continuous-eval) - Data-driven evaluation library for LLM pipelines that scores each stage with deterministic, semantic and LLM-based metrics.
- [DeepEval](https://github.com/confident-ai/deepeval) - Pytest-style framework for unit-testing LLM outputs with metrics for RAG, agents and conversations.
- [Giskard](https://github.com/Giskard-AI/giskard-oss) - Open source evaluation and testing library for LLM agents, including automatic scans for hallucination and harmful output.
- [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) - UK AI Security Institute framework for writing LLM and agent evaluations with datasets, solvers and scorers.
- [promptfoo](https://github.com/promptfoo/promptfoo) - Command-line tool and library for testing prompts, agents and RAG with declarative test cases, model comparison and red teaming.
- [Ragas](https://github.com/vibrantlabsai/ragas) - Library of metrics and test data generation for evaluating retrieval-augmented generation and other LLM applications.
- [TruLens](https://github.com/truera/trulens) - Library for evaluating and tracking LLM experiments and agents with feedback functions.

## Regression checks and prompt comparison

- [blogus](https://github.com/agentskillspro/blogus) - Locks the prompts, SKILL.md files, AGENTS.md and LLM calls a repository ships and flags changes to them in CI (maintained by the list authors).
- [ChainForge](https://github.com/ianarawjo/ChainForge) - Visual programming environment for comparing prompts and models side by side on the same inputs.
- [prompttools](https://github.com/hegelai/prompttools) - Open source tools for testing and experimenting with prompts across LLMs and vector databases.

## Model comparison and benchmark harnesses

- [HELM](https://github.com/stanford-crfm/helm) - Stanford's framework for holistic, reproducible evaluation of language models across many scenarios and metrics.
- [Inspect Evals](https://github.com/UKGovernmentBEIS/inspect_evals) - Collection of community-contributed benchmark implementations for the Inspect framework.
- [Language Model Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness) - EleutherAI's framework for few-shot evaluation of language models on hundreds of benchmarks.
- [LightEval](https://github.com/huggingface/lighteval) - Hugging Face toolkit for evaluating LLMs across several inference backends.
- [OpenAI Evals](https://github.com/openai/evals) - Framework for evaluating LLMs and LLM systems, with an open registry of benchmarks.
- [serum](https://github.com/agentskillspro/serum) - Command-line tool that runs domain-specific behavioural test batteries against models or your own agent, grades answers with an LLM judge and gates CI on regressions (maintained by the list authors).

## Agent benchmarks

- [AgentDojo](https://github.com/ethz-spylab/agentdojo) - Dynamic environment for evaluating prompt-injection attacks and defences on tool-using LLM agents.
- [SkillsBench](https://github.com/benchflow-ai/skillsbench) - Benchmark that measures how well Agent Skills work and how effectively agents use them.
- [tau2-bench](https://github.com/sierra-research/tau2-bench) - Sierra's benchmark for tool-agent-user interaction in customer service domains.

## Red teaming and vulnerability scanning

- [DeepTeam](https://github.com/confident-ai/deepteam) - Framework for red-teaming LLMs and agents with attack simulations against known vulnerability categories.
- [garak](https://github.com/NVIDIA/garak) - NVIDIA's LLM vulnerability scanner that probes models for jailbreaks, prompt injection, leakage and other failures.
- [PyRIT](https://github.com/microsoft/PyRIT) - Microsoft's Python Risk Identification Tool for automated and adaptive red teaming of generative AI systems.

## Mocking and recording LLM calls

- [openai-responses](https://github.com/mharrisb1/openai-responses-python) - Pytest plugin that mocks OpenAI API requests so tests run without network access.
- [pytest-recording](https://github.com/kiwicom/pytest-recording) - Pytest plugin built on VCR.py that records HTTP traffic, including LLM API calls, and replays it in later test runs.
- [simllm](https://github.com/goodput-dev/simllm) - Synthetic LLM provider that answers in the wire formats of the major APIs with realistic streaming, latency and errors, for offline gateway and SDK tests (maintained by the list authors' affiliates).
- [VCR.py](https://github.com/kevin1024/vcrpy) - Records HTTP interactions once and replays them in tests, which keeps LLM client tests fast and deterministic.

## Evaluation in observability platforms

- [Evidently](https://github.com/evidentlyai/evidently) - Open source framework for evaluating, testing and monitoring ML and LLM systems.
- [Laminar](https://github.com/lmnr-ai/lmnr) - Observability platform for AI agents with tracing, evaluations and datasets.
- [Langfuse](https://github.com/langfuse/langfuse) - LLM engineering platform with tracing, datasets, prompt management and evaluations; the core is MIT-licensed.
- [LangWatch](https://github.com/langwatch/langwatch) - Agent observability and evaluation platform with simulations and test runs.
- [MLflow](https://github.com/mlflow/mlflow) - Open source platform for ML and LLM engineering whose GenAI features include tracing and LLM evaluation.
- [Opik](https://github.com/comet-ml/opik) - Comet's platform for tracing, evaluating and monitoring LLM applications, RAG systems and agents.
- [Weave](https://github.com/wandb/weave) - Weights & Biases toolkit for tracing and evaluating AI applications.

## Research

- [Beyond Accuracy: Behavioral Testing of NLP models with CheckList](https://arxiv.org/abs/2005.04118) - Paper (ACL 2020) that introduced behavioural testing for language models, the idea behind many LLM test suites.
- [Holistic Evaluation of Language Models](https://arxiv.org/abs/2211.09110) - Paper (2022) describing the HELM approach of evaluating models across many scenarios and metrics.
- [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) - Paper (NeurIPS 2023) on how well strong LLMs agree with humans when used as judges, and their biases.
- [Lessons from the Trenches on Reproducible Evaluation of Language Models](https://arxiv.org/abs/2405.14782) - Paper (2024) from the lm-evaluation-harness authors on common pitfalls in LLM evaluation.
- [Who Validates the Validators?](https://arxiv.org/abs/2404.12272) - Paper (UIST 2024) on aligning LLM-assisted evaluation criteria with human preferences.

## Related lists

- [awesome-agent-skill-tooling](https://github.com/agentskillspro/awesome-agent-skill-tooling) - Tools for building, checking and evaluating Agent Skills (maintained by the list authors).
- [awesome-agent-skills-security](https://github.com/LLMSecurity/awesome-agent-skills-security) - Research on attacks and defences for agents and Agent Skills.
- [Awesome-LLM-Eval](https://github.com/onejune2018/Awesome-LLM-Eval) - Tools, datasets, leaderboards and papers for LLM evaluation.
- [awesome-prompt-languages](https://github.com/agentskillspro/awesome-prompt-languages) - Prompt languages, file formats and structured generation tools (maintained by the list authors).

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by agentskillspro, which also maintains this list. Entries marked "(maintained by the list authors' affiliates)" are maintained by other organisations run by the same people. All of them are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
