# USA-AI-Data-Trainer-RLHF-Evaluator-Fine-Tuning-Data-Specialist-Domain-Expert-Reviewer-L-FineTuning-

This handbook is a complete, expert-level curriculum for the five professional roles that 
together turn a raw language model into a trustworthy product: the AI data trainer (who 
authors supervised fine-tuning data), the RLHF evaluator (who judges model outputs and 
builds preference datasets), the fine-tuning data specialist (who curates and pipelines 
datasets), the domain expert reviewer (who certifies correctness in US GAAP and US 
federal tax), and the ML / fine-tuning engineer (who trains, quantizes, and ships the model). 
It is written as a teacher would teach: every concept is defined before it is used, every 
equation is derived before it is applied, and every workflow ends in something you can 
actually run.
The book has a deliberate dual character. Chapters 1 to 3 and 19 to 24 are technical: they 
take you from transformer fundamentals through parameter-efficient fine-tuning, GGUF 
conversion, and deployment into Ollama, the local LLM runtime we use throughout. 
Chapters 4 to 18 are professional: they cover the craft of data annotation and evaluation, then 
descend deeply into the two professional domains this handbook uses as its running material 
— US GAAP (the FASB Accounting Standards Codification, including deep dives into ASC 
606, ASC 842, ASC 805, and ASC 740) and US federal corporate taxation (the Internal 
Revenue Code provisions that expert reviewers most often certify).
All hands-on material uses a single, reproducible stack: the Llama 3.1 8B instruction 
model, Ollama for local serving, unsloth and TRL for fine-tuning, and llama.cpp for 
quantization. Every script is complete and runnable on a single 24 GB GPU (or a rented 
cloud GPU), and every administrative template (annotation guidelines, rubrics, review 
checklists) is written so that you can lift it directly into production use.
Scope and audience. The intended reader is a professional who either works in, or is 
entering, LLM data operations: annotators becoming team leads, accountants or tax 
practitioners moving into AI review work, data specialists moving into fine-tuning, and 
engineers who need the full pipeline in one place. The mathematical chapters (7, 8, and 20) 
are written at the level of a graduate methods course: every derivation starts from the 
likelihood or objective it optimizes and proceeds step by step. The accounting and tax 
chapters (11 to 18) assume a reader at the level of a graduate accounting or tax course but 
review the architecture of the standards before diving in.
How to use this book.
● Read Part I first if you are new to LLM internals; skim it if you are not.
● Read Part II and Part III in order: the trainer role builds the data, and the evaluator 
role judges it.
I
● Read Part IV selectively by domain, but read Chapter 18 fully — the review 
workflow generalizes to any domain.
● Work Part V with a machine in front of you; the chapters are laboratories, not 
literature.
● Finish with the capstone (Chapter 23), which exercises all five roles on one model.
● Use Appendix A as your production annotation guideline; adapt it, do not rewrite it 
from scratch.
Conventions used throughout.
● Inline code, file names, and commands appear in a monospaced font, like ollama 
run llama3.1:8b.
● Displayed scripts are numbered as Listings (for example, Listing 3.2); every listing 
is complete unless it is explicitly marked as a fragment.
● Equations are numbered by chapter, like (7.3); tables, figures, and listings follow 
the same per-chapter numbering.
● Callout boxes labeled Expert Note flag judgments that come from practice rather 
than from published literature.
● US GAAP citations use the ASC notation (for example, ASC 606-10-25-1); US tax 
citations use Internal Revenue Code section numbers (for example, IRC §172) and 
Treasury Regulation references (for example, Treas. Reg. §1.1502-76).
● Tax and accounting law changes frequently. The material reflects authoritative 
guidance as understood in late 2025; before relying on any specific rule, verify it 
against the current Codification and the current Internal Revenue Code.
Prerequisites. You will get the most from this book if you can read Python comfortably, 
have seen a financial statement, and are willing to read mathematics with pencil in hand. No 
prior experience with Ollama, PyTorch, or the FASB Codification is assumed; all three are 
introduced from first principles.
