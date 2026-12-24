## Hi there! 👋

I'm Ankit, a Solutions Architect/Technical Product Manager based in San Francisco. I build AI agents, take them to production, and write about what breaks along the way.

For more than ten years at Sumo Logic, I worked with enterprise customers and owned our technical partnerships with AWS, Google Cloud, and Azure. I ran POCs, designed reference architectures, and led an [industry-first set of 11 Google Cloud integrations](https://www.sumologic.com/blog/google-cloud-platform-apps). Most recently I built AI agents for security and reliability work: a SOC triage agent on Amazon Bedrock that cut manual triage time by about 60%, and a multi-agent SRE investigation system that went into beta with enterprise customers.

I care most about the gap between a good demo and a system people can trust: evals, guardrails, cost per task, and the inference stack underneath. I learn by building, measuring, and writing up what I find, including the parts that didn't go as expected.

### Current Focus

- Memory for long-running agents: short-term vs. long-term, and semantic, episodic, and procedural memory for an on-call SRE agent
- LLM inference: how serving optimizations like continuous batching, prefix caching, and speculative decoding actually behave on real workloads
- Securing agents: prompt injection, least-privilege tools, and human approval that can't be bypassed
- Agent reliability: what happens when tools fail mid-task, and whether security defenses still let the agent recover

### Research
I conduct independent research on AI agent reliability, security and evaluation, with a focus on how agents behave under operational failures, incomplete information and changing execution contexts.

My research interests include AI agent reliability and safety; tool-use evaluation and fault recovery; context management and agent memory; prompt injection and security guardrails; reproducible machine learning evaluation; and cloud security and observability.

**[Tool Contracts and Output Defenses Under Agent Faults: A Pre-Registered Replication and τ²-bench Extension](https://doi.org/10.20944/preprints202611.2064.v1)** (preprint, 2026) · [Preprints.org](https://doi.org/10.20944/preprints202611.2064.v1) · [alphaXiv](https://www.alphaxiv.org/abs/2612.agent-faults-tool-contracts-output-defenses).
How tool failures (lost responses, transient errors, stale reads) and prompt-injection defenses change whether an agent finishes its task safely. Pre-registered on [OSF](https://osf.io/fe67v), with code and redacted traces public.

**What I found:**
- **Idempotency keys enforced in code raised task success by 9–19 points** across four models, in a simulated support store with tool faults.
- **Blocking a whole tool output is costly; removing only the bad passage is not.** Detectors that withheld a flagged output cut legitimate task completion under attack to 14–41%, with no observed security benefit. Redacting only the flagged passage kept completion at 100%.
- **Defenses matter most for models that follow attacks.** Gemma 4 followed 38–61% of attacks with no defense. With an LLM-judge detector, no attack succeeded, and redaction kept tasks at 100% (withholding: 14%). Redaction weakens when the attack sits in the same paragraph as the customer's request (49%).

**Code (Vibe Coded):**
- [faultline-agent](https://github.com/ankitgoelcmu/faultline-agent): the code, data and traces behind the paper
- [tau2-faults](https://github.com/ankitgoelcmu/tau2-faults): a plug-in that adds tool faults to τ²-bench, with replay-exact grading ([PyPI](https://pypi.org/project/tau2-faults/): `pip install tau2-faults`)

### What I've Built

**[agentic-ai](https://github.com/ankitgoelcmu/agentic-ai)**: agent patterns and end-to-end projects, each with its own README.

*Patterns*, the building blocks:
- [Prompt chaining](https://github.com/ankitgoelcmu/agentic-ai/tree/main/patterns/prompt_chaining): breaking a task into fixed, checkable steps (design to code)
- [Routing](https://github.com/ankitgoelcmu/agentic-ai/tree/main/patterns/routing): sending each request to the right specialist
- [Parallelization](https://github.com/ankitgoelcmu/agentic-ai/tree/main/patterns/parallel): running independent checks at the same time (security checks)
- [Orchestrator-workers](https://github.com/ankitgoelcmu/agentic-ai/tree/main/patterns/worker_orchestrator): one agent planning and delegating to others (stock research)
- [Evaluator-optimizer](https://github.com/ankitgoelcmu/agentic-ai/tree/main/patterns/eval_optimizer): one model drafts, another critiques, until it passes

*Projects*, the patterns applied:
- [Agent guardrails](https://github.com/ankitgoelcmu/agentic-ai/tree/main/examples/guardrails_demo): a real prompt injection fools the model and still goes nowhere, because of how the system is built
- [CyberGuard](https://github.com/ankitgoelcmu/agentic-ai/tree/main/examples/sigma_rule_writer): a multi-agent system that turns threat intel reports into validated Sigma detection rules
- [SOC triage on Databricks](https://github.com/ankitgoelcmu/agentic-ai/tree/main/examples/databricks_soc_triage): governed agent tools and an MLflow comparison of open-weight models, where the smallest model beat the largest
- [Async subagents](https://github.com/ankitgoelcmu/agentic-ai/tree/main/examples/async_agent): the user changes their mind mid-task, and the agent switches course without making them wait (LangChain async subagents)
- [vLLM inference lab](https://github.com/ankitgoelcmu/agentic-ai/tree/main/examples/vllm_inference_lab): four serving optimizations measured on one GPU. Prefix caching made the first token 9x faster for agent-style prompts

**[applied-ai-system-design](https://github.com/ankitgoelcmu/applied-ai-system-design)**: a system design framework and five worked case studies for enterprise AI, for interview practice and real design reviews.

**[DeepLearning](https://github.com/ankitgoelcmu/DeepLearning)**: my notebooks from learning deep learning from the ground up in PyTorch, including a GPT-2 style language model, a Vision Transformer replicated from the paper, and QLoRA fine-tuning of BERT for network threat detection.

### Some of My Recent Articles

*I write about AI agents in production, security, and LLM inference, always with the code and numbers behind it.*

- [How to Answer an AI System Design Interview Question](https://ankitgoelcmu.medium.com/how-to-answer-an-ai-system-design-interview-question-574fe4016e47)
- [Securing AI Agents: Answering the CISO, From Discovery to Production](https://ankitgoelcmu.medium.com/securing-ai-agents-answering-the-ciso-from-discovery-to-production-689e862df868)
- [How to Choose the Right LLM for Your AI Agent: An 8-Step Method](https://ankitgoelcmu.medium.com/how-to-choose-the-right-llm-for-your-ai-agent-an-8-step-method-bdd1a72622b6)
- [Agentic AI Evaluation: 9 Benchmark Metrics That Actually Matter](https://medium.com/gitconnected/agentic-ai-evaluation-9-benchmark-metrics-that-actually-matter-d707c4e059b6)
- [2026 Recap for Agentic AI: 6 Lessons from LangChain's State of Agent Engineering](https://medium.com/gitconnected/ai-agents-in-production-6-lessons-from-langchains-state-of-agent-engineering-2027-e0fc98466350)
- [From Generative AI to Discovery AI: What the Mathocalypse Teaches Us](https://medium.com/gitconnected/from-generative-ai-to-discovery-ai-what-the-mathocalypse-teaches-us-fa515f1859f7)
- [Context Engineering: Deciding What the Model Sees](https://medium.com/gitconnected/context-engineering-deciding-what-the-model-sees-c78fac412fc2)
- [Harness Engineering: The Part of an AI Agent That Isn't the Model](https://medium.com/gitconnected/harness-engineering-the-part-of-an-ai-agent-that-isnt-the-model-d2ca64a3d2e9)
- [Agents Write the Code. Who Builds the Factory?](https://medium.com/gitconnected/agents-write-the-code-who-builds-the-factory-6577c07191f4)
- [Speculative Decoding, Disaggregation, and How to Pick the Right LLM Inference Optimizations](https://medium.com/gitconnected/speculative-decoding-disaggregation-and-how-to-pick-the-right-llm-inference-optimizations-081c110cd3d3)
- [FlashAttention, Prefix Caching and Continuous Batching: How LLM Servers Keep the GPU Busy](https://medium.com/gitconnected/flashattention-prefix-caching-and-continuous-batching-how-llm-servers-keep-the-gpu-busy-3855fc1784f6)
- [Why LLM Inference Is Slow: Prefill, Decode and the KV Cache](https://medium.com/gitconnected/why-llm-inference-is-slow-prefill-decode-and-the-kv-cache-401c9fb743bb)
- [Agent Memory: What to Keep, Where to Keep It, and When to Read It](https://medium.com/gitconnected/agent-memory-what-to-keep-where-to-keep-it-and-when-to-read-it-1cdfecb455be)
- [How to Evaluate AI Agents: A Practical Guide](https://medium.com/gitconnected/how-to-evaluate-ai-agents-a-practical-guide-8d5d6378d6de)
- [Your Agent Can Talk While It Works: Testing LangChain's Async Subagents](https://medium.com/gitconnected/your-agent-can-talk-while-it-works-testing-langchains-async-subagents-474ab1c85882)
- [Your RAG Is Only as Good as Your OCR](https://ankitgoelcmu.medium.com/your-rag-is-only-as-good-as-your-ocr-7b2100bffd9f)
- [Why RAG Still Hallucinates, and What Advanced RAG Fixes](https://ankitgoelcmu.medium.com/why-rag-still-hallucinates-and-what-advanced-rag-fixes-fd66f40008f5)
- [Your RAG Works in the Demo. Here's Why It Fails in Production.](https://ankitgoelcmu.medium.com/your-rag-works-in-the-demo-heres-why-it-fails-in-production-0721c7e713f3)
- [An AI Just Edited Another AI's Brain. No Training Required.](https://ankitgoelcmu.medium.com/an-ai-just-edited-another-ais-brain-no-training-required-eae29176d031)
- [Your AI Agent Is Only as Reliable as Its 60th Tool Call](https://medium.com/@ankitgoelcmu/your-ai-agent-is-only-as-reliable-as-its-60th-tool-call-e9cc79a73e8a)
- [How to Read an AI Agent Trace](https://ankitgoelcmu.medium.com/how-to-read-an-ai-agent-trace-fab8e8391506)
- [What Happens When an LLM Guesses Ahead](https://ankitgoelcmu.medium.com/what-happens-when-an-llm-guesses-ahead-70514d25164d)
- [How vLLM Stops Wasting GPU Memory](https://ankitgoelcmu.medium.com/how-vllm-stops-wasting-gpu-memory-f4d31da91bba)
- [What Happens When 64 Users Share One GPU](https://ankitgoelcmu.medium.com/continuous-batching-measured-why-one-gpu-can-serve-64-users-200b9e0246b6)
- [Guardrails for AI Agents: What Actually Enforces Them](https://ankitgoelcmu.medium.com/guardrails-for-ai-agents-what-actually-enforces-them-fbf6c6f5f8cf)
- [What Actually Breaks When You Deploy an AI Agent](https://ankitgoelcmu.medium.com/what-actually-breaks-when-you-deploy-an-ai-agent-d8f2457e2d94)
- [The Detection Gap: Why AI-Powered Attacks Are Outrunning Our Defenses](https://ankitgoelcmu.medium.com/the-detection-gap-why-ai-powered-attacks-are-outrunning-our-defenses-and-how-im-closing-it-63b75e392def)

▶️ You can read all my posts on [Medium](https://medium.com/@ankitgoelcmu).

### Tools I Use

LangChain · LangGraph · MCP · PyTorch · Hugging Face · vLLM · MLflow · LangSmith · Amazon Bedrock · Databricks · AWS · GCP · Azure · Docker · Kubernetes · Terraform

### Let's Connect

I'm currently open to Solutions Architect, Technical Product Manager, Customer Engineer, and Forward Deployed Engineer roles in AI. I'm always happy to talk about agents, inference, or getting AI past the demo stage.

[LinkedIn](https://www.linkedin.com/in/ankitgoe/) · [Medium](https://medium.com/@ankitgoelcmu) · ankitgoel.cmu@gmail.com

**Research contact:** Ankit Goel · Independent Researcher · San Francisco, California, United States · Carnegie Mellon University alumnus · Research email: [ankitgoel@alumni.cmu.edu](mailto:ankitgoel@alumni.cmu.edu) · [ORCID](https://orcid.org/0009-0000-8939-8745)
