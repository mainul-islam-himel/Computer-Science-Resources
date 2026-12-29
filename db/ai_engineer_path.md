# AI Engineer Path

A step-by-step path from programming basics to shipping AI systems in production. Each stage has a short list to follow in order, a project to build, and a check to pass before moving on.

An AI engineer builds products on top of models. An ML engineer or researcher trains them. This path is for the first role, with enough of the second to debug what goes wrong.

| Stage | Focus | You can move on when you can |
| --- | --- | --- |
| [0](#stage-0-programming-foundations) | Programming foundations | Build and test a small API without a tutorial |
| [1](#stage-1-math-and-machine-learning) | Math and machine learning | Explain overfitting and pick a sensible metric |
| [2](#stage-2-deep-learning-and-transformers) | Deep learning and transformers | Explain attention and train a tiny GPT |
| [3](#stage-3-llm-apis-prompting-and-context) | LLM APIs, prompting and context | Get validated structured output from a model |
| [4](#stage-4-retrieval-augmented-generation) | RAG | Measure retrieval separately from generation |
| [5](#stage-5-agents-and-mcp) | Agents and MCP | Write an agent loop without a framework |
| [6](#stage-6-evals-and-observability) | Evals and observability | Prove that a prompt change helped |
| [7](#stage-7-fine-tuning-and-open-models) | Fine-tuning and open models | Say when *not* to fine-tune |
| [8](#stage-8-production-and-inference) | Production and inference | Estimate cost and latency per request |
| [9](#stage-9-security-and-safety) | Security and safety | Threat-model an agent that has tools |
| [10](#stage-10-what-comes-next) | What comes next | Read a new paper and judge its claims |

**Short on time?** If you already write software, do stages 3 to 6 and 9 first, then return to 1 and 2.

## Stage 0: Programming Foundations

- [The Python Tutorial](https://docs.python.org/3/tutorial/)
- [CS50's Introduction to Programming with Python](https://cs50.harvard.edu/python/)
- [The Missing Semester of Your CS Education](https://missing.csail.mit.edu/)
- [Pro Git](https://git-scm.com/book/en/v2)
- [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/)
- [pytest Documentation](https://docs.pytest.org/en/stable/)
- [uv: Python Package and Project Manager](https://docs.astral.sh/uv/)
- More in this repository: [Python](python.md), [SQL](sql.md), [Bash](bash.md), [Algorithms & Data Structures](algorithms_data_structures.md)

**Build:** a small REST API with a database, tests and a README.

## Stage 1: Math and Machine Learning

- [3Blue1Brown: Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)
- [Mathematics for Machine Learning](https://mml-book.github.io/)
- [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course)
- [An Introduction to Statistical Learning](https://www.statlearning.com/)
- [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html)
- [Kaggle Learn](https://www.kaggle.com/learn)
- More in this repository: [Machine Learning](machine_learning.md), [Mathematics](mathematics.md)

**Build:** a classifier on a messy dataset, with a baseline, a held-out test set and a written error analysis.

## Stage 2: Deep Learning and Transformers

- [3Blue1Brown: Neural Networks](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi)
- [Andrej Karpathy: Neural Networks, Zero to Hero](https://karpathy.ai/zero-to-hero.html)
- [Practical Deep Learning for Coders](https://course.fast.ai/)
- [Dive into Deep Learning](https://d2l.ai/)
- [PyTorch Tutorials](https://docs.pytorch.org/tutorials/)
- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- More in this repository: [Artificial Neural Networks](artificial_neural_network.md), [Large Language Models](large_language_models.md)

**Build:** a character-level GPT trained on text you choose.

## Stage 3: LLM APIs, Prompting and Context

- [Andrej Karpathy: Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI)
- [Claude Documentation](https://platform.claude.com/docs/en/home)
- [OpenAI API Documentation](https://developers.openai.com/api/docs)
- [Gemini API Documentation](https://ai.google.dev/gemini-api/docs)
- [Prompt Engineering Guide](https://www.promptingguide.ai/)
- [Anthropic: Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Pydantic Documentation](https://docs.pydantic.dev/latest/)

**Build:** a tool that turns messy documents into validated JSON, with retries, cost logging and a cheap-model fallback.

## Stage 4: Retrieval-Augmented Generation

- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- [Introduction to Information Retrieval](https://nlp.stanford.edu/IR-book/)
- [Anthropic: Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)
- [Sentence Transformers](https://sbert.net/)
- [pgvector](https://github.com/pgvector/pgvector)
- [Ragas: Evaluating RAG](https://docs.ragas.io/en/stable/)
- More in this repository: [Retrieval-Augmented Generation](retrieval_augmented_generation.md)

**Build:** question answering over your own documents, with citations, hybrid search, and an "I don't know" answer when nothing relevant is found.

## Stage 5: Agents and MCP

- [Anthropic: Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/unit0/introduction)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Anthropic: Writing Effective Tools for Agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
- More in this repository: [AI Agents](ai_agents.md)

**Build:** an agent loop from scratch with three tools, a step limit and human approval for risky actions. Then expose one tool as an MCP server.

## Stage 6: Evals and Observability

- [Hamel Husain: Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/)
- [Hamel Husain and Shreya Shankar: LLM Evals FAQ](https://hamel.dev/blog/posts/evals-faq/)
- [Anthropic: Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685)
- [Inspect: Framework for LLM Evaluations](https://inspect.aisi.org.uk/)
- [Langfuse Documentation](https://langfuse.com/docs)
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)

**Build:** a test set of 50 real cases for your stage 4 or 5 project, run automatically on every change.

## Stage 7: Fine-Tuning and Open Models

Try prompting, retrieval and better evals first. Fine-tune for consistent style, narrow tasks or lower cost, not to add facts that change.

- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1)
- [Hugging Face smol course](https://github.com/huggingface/smol-course)
- [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)
- [QLoRA: Efficient Finetuning of Quantized LLMs](https://arxiv.org/abs/2305.14314)
- [TRL: Transformer Reinforcement Learning](https://huggingface.co/docs/trl/index)
- [Unsloth Documentation](https://unsloth.ai/docs)
- [RLHF Book](https://rlhfbook.com/)

**Build:** a LoRA fine-tune of a small open model, compared with a prompted baseline on the same test set.

## Stage 8: Production and Inference

- [Full Stack Deep Learning](https://fullstackdeeplearning.com/)
- [Made With ML](https://madewithml.com/)
- [vLLM Documentation](https://docs.vllm.ai/en/latest/)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Docker: Get Started](https://docs.docker.com/get-started/)
- More in this repository: [MLOps & LLMOps](mlops_llmops.md), [DevOps & Containers](devops_containers.md), [System Design](system_design.md)

**Build:** a deployment of one project with streaming, caching, rate limits, tracing and a cost dashboard.

## Stage 9: Security and Safety

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)
- [Simon Willison: The Lethal Trifecta for AI Agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- More in this repository: [AI Security & Safety](ai_security_safety.md)

**Build:** a prompt-injection test suite against your own agent, then fix what it finds.

## Stage 10: What Comes Next

- [Future Technologies](future_technologies.md): reasoning models, world models, robotics, on-device AI, post-quantum cryptography
- [Hugging Face Papers](https://huggingface.co/papers)
- [Stanford AI Index](https://hai.stanford.edu/ai-index)
- [Epoch AI](https://epoch.ai/)

**Build:** a reproduction of one result from a recent paper, with notes on what did not match.

## Books

- [AI Engineering (Chip Huyen)](https://www.oreilly.com/library/view/ai-engineering/9781098166298/)
- [Designing Machine Learning Systems (Chip Huyen)](https://github.com/chiphuyen/dmls-book)
- [Build a Large Language Model (From Scratch) (Sebastian Raschka)](https://www.manning.com/books/build-a-large-language-model-from-scratch)
- [Hands-On Large Language Models (Jay Alammar, Maarten Grootendorst)](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models)
- [Designing Data-Intensive Applications (Martin Kleppmann)](https://dataintensive.net/)
- [Understanding Deep Learning (Simon Prince)](https://udlbook.github.io/udlbook/)

## Other Roadmaps

- [roadmap.sh: AI Engineer](https://roadmap.sh/ai-engineer)
- [roadmap.sh: AI Agents](https://roadmap.sh/ai-agents)
- [roadmap.sh: MLOps](https://roadmap.sh/mlops)
- [mlabonne: LLM Course](https://github.com/mlabonne/llm-course)
