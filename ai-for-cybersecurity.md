List of concepts, tools and resources you need to apply AI as a cybersecurity professional.

AI/ML Foundations:

* Key ML concepts (supervised, unsupervised, and reinforcement learning)
* Classification vs. regression vs. clustering
* How LLMs work (transformers, tokenization, embeddings, attention)
* Precision, recall, F1-score, AUC-ROC and why they matter in security
* Overfitting, underfitting, and bias-variance tradeoff
* AI threat landscape and how attackers are leveraging AI today

Building and Training Models:

* Running open-source LLMs locally with Ollama
* Why local models matter for security (air-gapped environments, data sensitivity)
* Fine-tuning a model on security-specific data (CVEs, threat reports, runbooks)
* LoRA and QLoRA for efficient fine-tuning
* Evaluating model quality (BLEU, ROUGE, domain-specific benchmarks)
* MLOps basics for security workflows (versioning, drift detection, monitoring)

Prompt and Context Engineering:

* Prompt engineering techniques (chain-of-thought, few-shot, role prompts)
* Structured output schemas for reliable LLM responses
* Building a RAG (Retrieval-Augmented Generation) pipeline over your own data
* Vector databases (ChromaDB, FAISS) and embedding strategies
* Structuring knowledge bases for security use cases (MITRE ATT&CK, CVE data)
* Model Context Protocols (MCPs) for consistent AI behavior
* Preventing prompt injection attacks (direct and indirect)
* Input sanitization and output validation

Building AI Agents:

* What agents are and when to use them vs. simple LLM calls
* Building multi-step security automation agents with LangFlow
* Tool use and function calling (VirusTotal, Shodan, SIEM APIs)
* Chaining agents for complex workflows (orchestrator/worker patterns)
* Failure modes to watch for in production agents (hallucination propagation, infinite loops)
* Over-permissioned tools and how to scope agent access

OWASP Top 10 for LLMs:

* LLM01 - Prompt Injection
* LLM02 - Insecure Output Handling
* LLM03 - Training Data Poisoning
* LLM04 - Model Denial of Service
* LLM05 - Supply Chain Vulnerabilities
* LLM06 - Sensitive Information Disclosure
* LLM07 - Insecure Plugin Design
* LLM08 - Excessive Agency
* LLM09 - Overreliance
* LLM10 - Model Theft

MITRE ATLAS:

* ATLAS framework structure and how it maps to MITRE ATT&CK
* Adversarial ML tactics, techniques and procedures (TTPs)
* Reconnaissance against ML systems
* Model evasion and adversarial examples
* Data poisoning and backdoor attacks

AI Red Teaming:

* AI red teaming vs. traditional penetration testing
* Jailbreaks and goal hijacking techniques
* Model inversion and membership inference attacks
* Indirect prompt injection via documents and tool outputs
* Automated red teaming tools (Garak, PyRIT, PromptBench, Rebuff)
* Building a continuous adversarial testing pipeline
* Mitigations (constitutional AI, output filters, rate limiting, anomaly detection on model I/O)

AI Applications in Application Security:

* LLM-assisted code review for vulnerability detection
* Automated patch prioritization using CVSS, exploitability data, and LLM context
* AI-generated SAST and DAST augmentation
* Natural language querying of vulnerability databases

AI Applications in Infrastructure Security:

* AI-driven risk assessment and misconfiguration detection
* Anomaly detection on network flows and system behavior
* User and entity behavior analytics (UEBA) with ML models
* AI-assisted cloud security posture management

AI Applications in Detection Engineering:

* LLM-powered alert triage and enrichment
* Anomaly detection with unsupervised and semi-supervised ML
* Threat hunting with natural language queries against log data
* SIGMA rule generation from plain-language descriptions
* AI-assisted threat intelligence (IOC extraction, campaign clustering)

AI Applications in Digital Forensics and Incident Response:

* LLM-powered IR playbook generation from incident type
* Automated timeline reconstruction from logs and artifacts
* Evidence triage and correlation with AI agents
* AI-assisted malware analysis (assembly explanation, C2 pattern detection, YARA rule generation)
* Natural-language executive summaries from incident data

AI Applications in Penetration Testing:

* AI-assisted reconnaissance synthesis and attack path suggestion
* LLM integration with tools like Burp Suite, Ghidra, and Frida
* Static and dynamic analysis automation
* AI-generated pentest report drafting from findings

Securing AI Systems:

* Threat modeling AI systems using STRIDE applied to ML pipelines
* Securing inference APIs and model serving infrastructure
* Hardening RAG pipelines (access control, context poisoning prevention, retrieval validation)
* Securing MCP endpoints (rate limiting, output constraints)
* Verifying model provenance and scanning weights for backdoors
* AI supply chain risks in ML frameworks and third-party models
* Securing vector databases (encryption at rest, access control)

AI Governance and Compliance:

* NIST AI Risk Management Framework (GOVERN, MAP, MEASURE, MANAGE)
* Integrating AI RMF with existing security risk programs
* AI risk tiers and classification of models
* Building an AI inventory and risk register
* EU AI Act high-risk AI system categories relevant to security
* Transparency, explainability, and conformity assessment obligations
* Prohibited AI practices and responsible AI principles
* Bias, fairness, and accountability in security AI systems

Resources:
* [AI for Cybersecurity Bootcamp](https://link.thecyberinstructor.com/aiforcyber?utm_source=github&utm_medium=handbook&utm_content=ai-guide)
* [Prompt Engineering](https://learnprompting.org/docs/basics/introduction)
* [Understanding Tokens](https://blogs.nvidia.com/blog/ai-tokens-explained/)
* [Understanding Embeddings and Tokens](https://medium.com/@saschametzger/what-are-tokens-vectors-and-embeddings-how-do-you-create-them-e2a3e698e037)
* [Deep Eval Guide](https://codemaker2016.medium.com/understanding-deepeval-a-practical-guide-for-evaluating-large-language-models-d7272b6c2634)
* [OWASP Top 10 for LLMs](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
* [MITRE ATLAS](https://atlas.mitre.org/)
* [NIST AI Risk Management Framework](https://www.nist.gov/system/files/documents/2023/01/26/AI%20RMF%201.0.pdf)
* [Garak LLM vulnerability scanner](https://github.com/leondz/garak)
* [Ollama - run LLMs locally](https://ollama.com/)
* [LangFlow - build AI agents visually](https://www.langflow.org/)

---

### Learn with The Cyber Instructor

Want to build these skills hands-on with an instructor and a cohort?

1) [AI for Cybersecurity Essentials](https://link.thecyberinstructor.com/aiforcyber-essentials?utm_source=github&utm_medium=handbook&utm_content=ai-guide): a free, self-paced 2-hour course on building models, agents and RAG pipelines, with a hands-on assignment.
2) [AI for Cybersecurity bootcamp](https://link.thecyberinstructor.com/aiforcyber?utm_source=github&utm_medium=handbook&utm_content=ai-guide): a 6-week live bootcamp for security engineers who want to build, deploy and measure real AI agents and models. Next cohort starts January 15, 2027.
3) [TCI Pro](https://link.thecyberinstructor.com/tci-pro?utm_source=github&utm_medium=handbook&utm_content=ai-guide): learn at your own pace with expert videos, hands-on exercises with instant AI feedback and a Discord community of 2,000+ members. Start with a 3-day free trial.
4) [The Cyber Instructor newsletter](https://thecyberinstructor.substack.com/): weekly cybersecurity insights in your inbox.

[Back to the handbook](README.md)
