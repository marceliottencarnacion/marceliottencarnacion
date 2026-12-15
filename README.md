# Hi, I'm Marceliott 🌟

**AI/ML, software engineering, and cybersecurity** · New York, NY

I'm solving complex, real-world problems by building AI systems people can trust: tested, explainable, and private by design. I'm an AI/ML Fellow with **Cornell University - Break Through Tech**, where I'm moving into agentic AI systems in spring 2027, and I'm studying Computer Science with a Cyber Security Systems concentration at **St. John's University** (May 2028).

**Open to new opportunities.** Reach me on [LinkedIn](https://www.linkedin.com/in/marceliottencarnacion) or by [email](mailto:marceliottencarnacion@gmail.com).

## Projects

### [Grounded Financial Document QA](https://github.com/Break-Through-Tech/Retail-1A-grounded-financial-document-qa-with-rag)

*Break Through Tech AI Studio, Fall 2026 · Team Retail1A (7 Members) · Python, RAG, Local LLMs (Qwen3:14b via Ollama), FAISS, BGE embeddings, Streamlit*

An end-to-end retrieval-augmented generation (RAG) pipeline that answers questions over **7,997 pages of public company filings** with page-level citations, and abstains when the evidence isn't there. It runs entirely on local hardware, so there are no API costs and no documents leave the machine.

What I built:

- **End-to-end RAG pipeline** ([`pipeline.py`](https://github.com/Break-Through-Tech/Retail-1A-grounded-financial-document-qa-with-rag/blob/main/src/pipeline.py)): metadata-filtered retrieval, token-budgeted prompts, and schema-constrained JSON output. Citations resolve from document metadata, so the model can't invent a source page.
- **Statement-aware ranking algorithm** ([`statement_boost.py`](https://github.com/Break-Through-Tech/Retail-1A-grounded-financial-document-qa-with-rag/blob/main/src/retrieval/statement_boost.py)): tags pages and questions by financial statement, then promotes the matches. The correct page ranked first **74% more often**.
- **LLM reasoning mode**: step-by-step reasoning with a 16K-token context window, piloted on a 23-question subset before the full run. It cut wrong answers by **a third**.
- **Interactive demo** ([`app.py`](https://github.com/Break-Through-Tech/Retail-1A-grounded-financial-document-qa-with-rag/blob/main/app.py)): a Streamlit demo app with live and replay modes, background inference, and cited evidence for every answer.
- **100+ automated tests** covering the pipeline, ranking, reasoning mode, and app.

[See my merged pull requests](https://github.com/Break-Through-Tech/Retail-1A-grounded-financial-document-qa-with-rag/pulls?q=is%3Apr+author%3Amarceliottencarnacion+is%3Amerged)

### Income Eligibility Classifier

*Break Through Tech, Summer 2026 · Python, Pandas, scikit-learn, Keras*

An interpretable, fairness-audited classifier trained on 32,561 Census records for a simulated nonprofit lender.

- Reached **85.0% accuracy** with a Keras neural network, then recommended a class-weighted logistic regression instead. It gave up some raw accuracy but matched the network on F1 (0.664 vs. 0.660), and its decisions can be explained to applicants.
- Built leakage-safe preprocessing and tuned with cross-validated grid search.
- Removed protected attributes and a near-perfect proxy for sex from training, then audited error rates by group.

## Skills

**Languages:** Python, Java, C++, C#, SQL

**AI and ML:** PyTorch, TensorFlow, Keras, scikit-learn, LangChain, OpenAI Agents SDK, MCP, RAG, vector search, LLM evaluation,

**Data:** Pandas, NumPy, Matplotlib, Seaborn

**Security and networking:** Network security, TCP/IP, Cisco networking, Wireshark, Nmap, Burp Suite, Metasploit, Digital Forensics

**Tools and systems:** Git, Linux, Bash, PowerShell, Claude Code, and Codex

## Outside of the terminal

Varsity captain of a D1 collegiate Rainbow Six Siege team, which has taught me more about being a leader and coordinating people under pressure than any class has. I'm also a student ambassador at St. John's, an active member of the SJU ACM Cyber Security Student Chapter, and bilingual in English and Spanish.

## Let's connect

[LinkedIn](https://www.linkedin.com/in/marceliottencarnacion) · [marceliottencarnacion@gmail.com](mailto:marceliottencarnacion@gmail.com)
