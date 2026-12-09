# AI Learning Resources v.0.1.8
[한국어](README-ko.md) 

Last Updated: Dec 10, 2026.

A curated list of AI learning resources I’ve found useful, roughly in the order I’d recommend reading them.

## Table of Contents
1. [AI Engineering Overview](#ai-engineering-overview)
2. [Introduction to ML/LLM](#introduction-to-mlllm)
3. [Architectures](#architectures)
   - [Transformers](#transformers)
   - [More](#more)
4. [Training](#training)
   - [How to Train LMs](#how-to-train-lms)
   - [Post-training](#post-training)
5. [Inference Optimization](#inference-optimization)
6. [Agents](#agents)
   - [What Is an Agent?](#what-is-an-agent)
   - [Agentic Engineering](#agentic-engineering)
   - [Agent Security](#agent-security)

Appendix A. [LLM Smells / slops](#appendix-a-llm-smells--slops)<br>
Appendix B. [AI "Safety"](#appendix-b-ai-safety)


## AI Engineering Overview
- Chip Huyen. *AI Engineering*. O'Reilly. Dec 2024.
  > a very good overview of the full AI engineering stack. if you read only one thing from this list, at least read this one. it covers the basics of llm systems, evaluation, data, rag, finetuning, inference optimization, prompt engineering, and more. was published in the late 2024 - early 2025, so you need to catch up on more recent topics like [agentic engineering](#agentic-engineering).

## Introduction to ML/LLM
- Zico Kolter. *[10-202: Introduction to Modern AI](https://modernaicourse.org)*. CMU. Spring 2026.
  > the best introductory ml & llm course with the least amount of prerequisites (you don’t even need to have mastered linear algebra and probability with random variables). from matrix multiplication and supervised learning to rlvr in a semester! highly recommended. 

## Architectures
### Transformers
- Jay Alammar & Maarten Grootendorst. Ch 3: Inside Large Language Models, *Hands-on Large Language Models*. O'Reilly. Sep 2024. 
  > based on Alammar's famous [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) (2017), but better and more comprehensive. 
- Lucas Bayer. [Transformer Tutorial](lucasb.eyer.be/transformer). Sep 2022.
  > includes a tiny bit of math; assumes basic knowledge of probability and linear algebra. a bit more on transformers, including residual connections and layer norm

### More
- Jay Alammar & Maarten Grootendorst. Ch 9: Multimodal Large Language Models, *Hands-on Large Language Models*. O'Reilly. Sep 2024.
  - Maarten Grootendorst. [A Visual Guide to Mixture of Experts](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-mixture-of-experts). Oct 2024.
     - [A Visual Guide to Quantization](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-quantization). Jul 2024.
       - Sam Rose. [Quantization from the Ground Up](https://ngrok.com/blog/quantization). *ngrok blog*. Mar 2026.
         > read this before the article above
     - [A Visual Guide to Gemma 4](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-gemma-4). Apr 2026.
       > a good snapshot of early-2026 model architecture: multimodality, MoE, GQA, speculative decoding, MTP, etc.
     - [A Visual Guide to DiffusionGemma](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-diffusiongemma). Jun 2026.
       > also a good intro to diffusion
     - [A Visual Guide to Mamba and State Space Models](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-mamba-and-state). Feb 2024.
- Armin Ronacher. [What is Reasoning](https://lucumr.pocoo.org/2026/8/19/what-is-reasoning/). Aug 2026.
- Sebastian Raschka. [LLM Architecture Gallery Changelog](https://sebastianraschka.com/llm-architecture-gallery/changelog/). 

## Training
### How to Train LMs
- Kyongchun Cho. [You Want to Train Language Models Yourself from Scratch](https://drive.google.com/file/d/1ZOk79Q5PWi9u3erpufiejy5HdHd_ybYT/view). CHIL 2024.
  > we need much more transparency across every part of AI systems: data, pre-training, post-training, safeguards, deployment, monitoring, versioning, and everything between 
- Yann Dubois. [Introduction to Training LLMs](https://agenticai-learning.org/slides/lecture1.pdf), *CS294/194-196: Agentic AI*. UC Berkeley. Fall 2025.
  > might be a bit difficult if you are new to training llms. but it's a good overview of the entire process
- Lewis Tunstall. [Secrets to Training the World-Class LLMs](https://indico.cern.ch/event/1696055/). CERN STEAM Academy Seminar. Aug 2026.
- Nathan Lambert. [The ML Foundations of LLM Post-Training](https://rlhfbook.com/teach/course/lec0-prereq-review/#1), [*RLHF Book*](https://rlhfbook.com/course) (more like a Post-Training Book!). 2026.
  - Kylo Lo, Akshita Bagia, & Nathan Lambert. [Language Modeling](https://natolambert.com/slides). NeurIPS Tutorials. Dec 2024.

### Post-training
- Nathan Lambert. [Lecture 1. Foundations of RLHF and Post-Training](https://rlhfbook.com/teach/course/lec1-chap1-3/#1), [*RLHF Book*](https://rlhfbook.com/course) (more like a Post-Training Book!). 2026.
  - [Frontier Post-Training Recipe Survey](https://rlhfbook.com/teach/course/conversation-01). Jun 2026.
  - [From Classical RL to Frontier LLMs](https://rlhfbook.com/teach/rl-systems-2026/#1). Dec 2026.
    - and the rest of [*RLHF Book* (again, more like a Post-Training Book) course](https://rlhfbook.com/course).  
- Kawin Ethayarajh. [Post-Training LLMs](https://kawine.github.io/assets/aiesi_post-training_public.pdf). AI and Economics Summer Institute. Aug 2026.
- Ben Burtenshaw, Sergio Paniego, and Merve Noyan. [A curriculum for post-training agents](https://huggingface.co/blog/huggingface/train-agents). *Huggingface Blog*. Oct 2026.
  - Anshuman Mishra. [Illustrated RLVR](https://heyyanshuman.com/posts/rlvr). May 2026. 

## Inference Optimization
- Modular. [Inference Optimization](https://handbook.modular.com/inference-optimization/), *[LLM Inference Handbook](https://handbook.modular.com/)*.

## Agents
### What Is an Agent?
- Ben Recht. [Secrets of Intelligence Services](https://www.argmin.net/p/secrets-of-intelligence-services). Feb 2026.
- Thomas Ptacek. [You Should Write an Agent](https://fly.io/blog/everyone-write-an-agent/). *fly.io blog*. Nov 2025.
  > shows the "magic" of agents
- Grant Bourzikas. [Project Glasswing: What Mythos Showed Us](https://blog.cloudflare.com/cyber-frontier-models/). *The Cloudflare Blog*. May 2026.
  > putting this here instead of under [Agent Security](#agent-security) on purpose<br>
  >> - **Exploit chain construction** - A real attack rarely uses one bug. It chains several small attack primitives together into a working exploit. ... Mythos Preview can take several of these primitives and reason about how to combine them into a working proof. …<br>
  >> - **Proof generation** - Finding a bug and proving it's exploitable are two different things, and Mythos Preview can do both. It writes code that would trigger the suspected bug, compiles that code in a scratch environment, and runs it. If the program does what the model expected, that's the proof. If it doesn't, the model reads the failure, adjusts its hypothesis, and tries again. The loop matters as much as the bugs it finds, because a suspected flaw without a working proof is speculation, and Mythos Preview closes that gap on its own.<br><br>
  >> … Where \[other frontier models] fell short was at the point of stitching the pieces together. A model would identify an interesting bug, write a thoughtful description of why it mattered, and then stop, leaving the actual chain unfinished and the question of exploitability open. What changed with Mythos Preview is that a model can now take those low-severity bugs (which would traditionally sit invisible in a backlog) and chain them into a single, more severe exploit." 

### Agentic Engineering
#### Mechanics of an Agent
- Earendil. [What is a Harness?](https://earendil.com/posts/what-is-a-harness/). *Earendil Blog*. Aug 2026.
- 강대명(charsyam). [Python으로 만들어보는 로컬 LLM 비서](https://github.com/charsyam/pycon2026-tutorial-ai-agents). PyCon Korea 2026. Aug 2026.
- 자손킴(jasonkim). [Claude API의 Request Body 분석](https://hackers.pub/@jasonkim/2025/claude-api-request-body). Dec 2025.
  - [Claude Code의 거의 모든 것은 Tool Use입니다. MCP도 subagent도 skills 역시요](https://hackers.pub/@jasonkim/2025/agent-tool-use). Dec 2025.
  - [Subagent는 Tool Use입니다](https://hackers.pub/@jasonkim/2025/subagent-is-tool-use). Dec 2025.
  - [MCP도 Tool Use를 사용합니다](https://hackers.pub/@jasonkim/2025/mcp-is-tool-use). Dec 2025.

#### How To
- Lauren Tan. [All Code is Slop (Except Mine)](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine). AI Engineer Code Summit 2026. Nov 2026.
- Mario Zechner. [What I learned building an opinionated and minimal coding agent](https://mariozechner.at/posts/2025-11-30-pi-coding-agent/). Nov 2025.
  - [Prompts Are Code, .json/.md Files Are State](https://mariozechner.at/posts/2025-06-02-prompts-are-code/). Jun 2025.
- Nader Dabit. [You Could've Invented OpenClaw](https://gist.github.com/dabit3/bc60d3bea0b02927995cd9bf53c3db32). Feb 2026.
- Ashka Stephen. [How to build agents with filesystems and bash](https://vercel.com/blog/how-to-build-agents-with-filesystems-and-bash). *Vercel Blog*. Jan 2026.

### Agent Security
- Simon Willison. [The Lethal Trifecta for AI Agents: Private data, Untrusted Content, and External Communication](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/). Jun 2025.
- ACSC, CISA, NSA, Cyber Center, NCSC NZ, & NCSC UK. *[Careful Adoption of Agentic AI Services](https://www.cyber.gov.au/business-government/secure-design/artificial-intelligence/careful-adoption-of-agentic-ai-services)*. May 2026.
- Marcus Williamson et al. [Types of Misalignment](misalignment.md) from [How We Monitor Internal Coding Agents for Misalignment](https://openai.com/index/how-we-monitor-internal-coding-agents-misalignment/). *OpenAI Safety Blog*. May 2026.
  > how agents can fail to work as intended

#### Sandboxing Agents
- Rich Harang. [Practical Security Guidance for Sandboxing Agentic Workflows and Managing Execution Risk](https://developer.nvidia.com/blog/practical-security-guidance-for-sandboxing-agentic-workflows-and-managing-execution-risk/). *NVIDIA Technical Blog*. Jan 2026.
   - David Dworken & Oliver Weller-Davie. [Beyond permission prompts: making Claude Code more secure and autonomous](https://www.anthropic.com/engineering/claude-code-sandboxing). *Engineering at Anthropic*. Oct 2025.
     > "It is worth noting that **effective sandboxing requires both filesystem and network isolation**. Without network isolation, a compromised agent could exfiltrate sensitive files like SSH keys; without filesystem isolation, a compromised agent could easily escape the sandbox and gain network"
   - NVIDIA. [Sandboxing Agents with AI Workbench](https://docs.nvidia.com/ai-workbench/user-guide/latest/concepts/sandboxing-concept.html). *NVIDIA AI Workbench User Guide*.
     > "What Sandboxing Does Not Cover
     > - Process sandboxes in containers do not isolate environment variables.
     > - Some agent sandboxes fail silently in containers.
     > - **Agent guidance does not actually enforce anything, so make sure to use permissions and hooks.** <br>
     >   MDC rules, skills, and CLAUDE.md files inform the agent about constraints and conventions, but **the agent can ignore them.**"
- Luis Cardoso. [A Field Guide to Sandboxes for AI](https://www.luiscardoso.dev/blog/sandboxes-for-ai). Jan 2026.
  > a thorough introduction to containers, gVisor, microVMs, and WASM/isolates<br>
  > "containers are not a sufficient security boundary for hostile code. ... they still share the host kernel."

## Appendix A. LLM Smells / Slops
- Ahmad Shadeed. [The web is losing its personality](https://ishadeed.com/article/web-personality/). Nov 2026.
  > Signs of one-shot AI design: Eyebrows, Gradient text, Gradient blobs, Blur animation effect on headlines, Secondary text with lots of NOs, Cut-off shadows, Awkward select menu arrow
- Sam Kriss. [Why Does A.I. Write Like … That?](https://www.nytimes.com/2025/12/03/magazine/chatbot-writing-style.html). *The New York Times*. Dec 2025.
  - *Wikipedia*. [Signs of AI Writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).
  - Shiv Bosale. [Various LLM Smells](https://shvbsle.in/various-llm-smells/). May 2026.
  - Sarah Perez. [OpenAI Says It’s Fixed ChatGPT’s Em dash Problem](https://techcrunch.com/2025/11/14/openai-says-its-fixed-chatgpts-em-dash-problem/). *TechCrunch*. Nov 2025.
  - Shaina Mishkin. [It's Not Just a Trend, It's a Phenomenon](images/itsnot.webp). From [AI Is Changing How Companies Talk to Shareholders. Here Is the Red Flag for Readers](https://www.barrons.com/articles/ai-corporate-communications-shareholders-red-flag-63211618). *Barron's*. Apr 2026.
- Nathan Lambert. [Why AI Writing is Mid](https://www.interconnects.ai/p/why-ai-writing-is-mid). Nov 2025.
- Lina Abushouk. [How to Read Postcolonial Writing](https://africasacountry.com/2026/05/how-to-read-postcolonial-writing). *Africa Is a Country*. May 2026.

## Appendix B. AI "Safety"
### Position:
- Ben Recht. [The Banal Evil of AI Safety](https://www.argmin.net/p/the-banal-evil-of-ai-safety). Aug 2025.
- Armin Ronacher. [Clanker: A Word for the Machine](https://lucumr.pocoo.org/2026/5/26/clankers/). May 2026.

### Overview
- Alex Stamos. [AI Safety Part 1](https://cs152.stanford.edu/slides/L03_ai_safety_1.pdf), *CS152: Trust and Safety*. Stanford. Spring 2026.
  > a good overview of the field, covering everything from the differences between AI safety, alignment, security, risk, and fairness to how companies actually build ai products. i should add that i disagree with the arguments being made against open models.
- Peter Slattery et al. [Taxonomy of AI Risks](DomainTaxonomyofAIRisks.md) from [The AI risk repository: A meta-review, database, and taxonomy of risks from artificial intelligence](https://airisk.mit.edu/risks). Mar 2026.
  > a good framework/taxonomy. i should add that i disagree with the decision to include "ai welfare and rights" 
- Yoshua Bengio et al. *[International AI Safety Report 2026](https://internationalaisafetyreport.org/publication/international-ai-safety-report-2026)*. Feb 2026.

### "Alignment"
- Séb Krier. [Scary Model Cards and the Discourse Shifting](https://x.com/sebkrier/status/2020561261751062664). Feb 2026.
  > "many public readings of some evaluations implicitly treat chat outputs as direct evidence of properties inherent to models, while LLM behavior is often strongly role- and context-conditioned. As a result commentators sometimes miss what the model is actually doing (simulating a role given textual context), design tests that are highly stylized (because they don't bother to make the scenarios psychologically plausible to the model), and interpret the results through a framework (goal-directed rational agency) that doesn't match the underlying mechanism (text prediction via theory-of-mind-like inference). <br>
  > 1. The model is completing a text, not answering a question 
  > 2. The assistant persona is a fictional character, not the model itself 
  > 3. Apparent errors are often correct completions of the world implied by the prompt
  > 4. “Evaluation awareness” isn't mystical: the model can recognize contrivance because it’s a strong reader
  > 5. Post-training mostly narrows/reshapes behavior, and it can both help and distort."
- Christopher Summerfield et al. [Lessons from a Chimp: AI ‘Scheming’ and the Quest for Ape Language](https://arxiv.org/pdf/2507.03409). UK AI Security Institute. Jul 2025.
  > "1. Many of the claims hinge on anecdotal evidence  
  > 2. Studies often lack hypotheses and control conditions  
  > 3. Studies have weak or unclear theoretical motivation  
  > 4. Findings are often interpreted in exaggerated or unwarranted ways"


