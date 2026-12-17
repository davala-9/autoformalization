<style>
  /* Make the "Abstract" toggles look clickable */
  details > summary {
    display: inline-block;
    cursor: pointer;
    list-style: none;
    padding: 0.3em 0.9em;
    margin: 0.3em 0;
    border: 1.5px solid currentColor;
    border-radius: 999px;
    font-weight: 600;
    user-select: none;
  }
  details > summary::-webkit-details-marker { display: none; }
  details > summary::before {
    content: "▸";
    display: inline-block;
    margin-right: 0.45em;
    transition: transform 0.15s ease;
  }
  details[open] > summary::before { transform: rotate(90deg); }
  details > summary::after { content: " (click to expand)"; font-weight: 400; opacity: 0.75; }
  details[open] > summary::after { content: " (click to collapse)"; }
  details > summary:hover { opacity: 0.8; }
  details[open] > summary { margin-bottom: 0.5em; }
</style>

<nav class="workshop-nav">
  <a href="#home">Home</a>
  <a href="#program">Programme</a>
  <a href="#venue">Venue</a>
  <a href="#organisation">Organisation</a>
</nav>

<div id="home"></div>

### November 26th, Stewart House, London

Welcome to Towards General Autoformalization, our first multi-disciplinary autoformalization workshop at [Royal Holloway, University of London](https://www.royalholloway.ac.uk).

Large language models routinely translate natural language into formal languages that machines can check and reason with: proofs in Lean or Isabelle, logical formulas, Prolog programs, PDDL plans, ontologies, and more. We call this task "autoformalization", and we think that understanding it well is central to building AI that we can trust. So far we see that researchers in mathematics, verification, planning, and knowledge representation often tackle the same autoformalization problems separately and under different names. In this workshop, we aim to bring together researchers in these communities from across the UK, to share benchmarks, methods, and ideas, and to help shape a common foundation for autoformalization and (through it) reliable and verifiable AI.

---
## <a id="program"></a>Program

### 9am to 9:15am: Welcome and Introduction

Kostas Stathis

---

### 9:15am to 10:45am: Session 1

*Chair: Santiago Franco, RHUL*

#### 9:15am to 9:45am: Autoformalise with Confidence: Semantic Control and Uncertainty-Aware Reasoning

Pranava Madhyastha, City St Georges, University of London

<details>
<summary>Abstract</summary>
<p>Autoformalisation offers a way to connect the expressive flexibility of large language models with the rigour of symbolic reasoning, but translating natural language into formal representations raises two intertwined challenges, one of these is fundamentally ensuring that generated structures satisfy formal constraints and then understanding uncertainty in what they mean. This talk brings together two complementary approaches to these challenges. First, semantically controlled decoding combines answer set grammars with search to guide generation within a space defined by syntactic and semantic constraints. Second, uncertainty-aware symbolic scaffolds associate confidence estimates with individual translated clauses and propagate them through probabilistic logic to produce intervals for downstream conclusions. Together, these approaches suggest a broader view of reliable autoformalisation, one in which symbolic knowledge guides generation while uncertainty remains visible throughout reasoning. The talk will explore how these ideas can support more transparent and dependable neuro-symbolic systems, while recognising that satisfying a formal specification does not by itself establish that a translation faithfully captures its source.</p>
</details>

<p><strong>Slides:</strong> <a href="slides/pranava.pdf" download>Download PDF</a></p>

#### 9:45am to 10:15am: Separating Perception and Reasoning in Vision–Language Models

Xiang Yin, Imperial College London

#### 10:15am to 10:45am: Capabilities Are Not Enough: The Case for Dialectical Reasoning in Consequential Decision-Making

Gabriel Freedman, Imperial College London

---

### 10:45am to 11:15am: Coffee Break

---

### 11:15am to 12:45pm: Session 2

*Chair: Agnieszka Mensfelt*

#### 11:15am to 11:45am: AI for (Formal) Theorem Proving

Wenda Li, University of Edinburgh

#### 11:45am to 12:15pm: Argumentation for Explainable and Globally Contestable Decision Support with LLMs

Adam Dejl, Imperial College London

<details>
<summary>Abstract</summary>
<p>Large language models (LLMs) exhibit strong general capabilities, but their deployment in high-stakes domains is hindered by their opacity and unpredictability. Recent work has taken meaningful steps towards addressing these issues by augmenting LLMs with symbolic post-hoc reasoning based on computational argumentation, providing faithful explanations and enabling users to contest incorrect decisions. However, this paradigm is limited to pre-defined binary choices and only supports local contestation for specific instances, leaving the underlying decision logic unchanged and prone to repeated mistakes. In this talk, I will introduce ArgEval, a framework that shifts from instance-specific reasoning to structured evaluation of general decision options. Rather than mining arguments solely for individual cases, ArgEval systematically maps task-specific decision spaces, builds corresponding option ontologies, and constructs general argumentation frameworks (AFs) for each option. These frameworks can then be instantiated to provide explainable recommendations for specific cases while still supporting global contestability through modification of the shared AFs. The effectiveness of ArgEval has been demonstrated in the context of providing treatment recommendations for glioblastoma, an aggressive brain tumour, where it was found to produce explainable guidance aligned with clinical practice.</p>
</details>

<p><strong>Slides:</strong> <a href="slides/adam.pdf" download>Download PDF</a></p>

#### 12:15pm to 12:45pm: The Correspondence Between Bounded Graph Neural Networks and Fragments of First-Order Logic

Eva Feng, University of Oxford

---

### 12:45pm to 1:30pm: Lunch

---

### 1:30pm to 3pm: Session 3

*Chair: Angeliki Koutsoukou-Argyraki*

#### 1:30pm to 2pm: Legible Autoformalisation Using Isabelle

Lawrence Paulson, University of Cambridge

<details>
<summary>Abstract</summary>
<p>The problem of autoformalisation seems to be largely solved. Mathematical prose, whether from a human or a machine, can be rendered automatically into the languages of proof assistants such as Lean, HOL Light, and Isabelle. For a machine-generated proof, formalisation gives an assurance of correctness. But how do we extract the mathematics from a formal proof? It helps if your formalism was designed from the outset to be legible.</p>
</details>

<p><strong>Slides:</strong> <a href="slides/larry.pdf" download>Download PDF</a></p>

#### 2pm to 2:30pm: Agentic Reasoning for Mathematical Discovery and Verification

André Freitas, Idiap Research Institute (Online)

#### 2:30pm to 3pm: Planning with Agents: From Self-Improving Loops to the Problem of Specification

Emanuele La Malfa, University of Oxford & IDAI

---

### 3pm to 3:30pm: Coffee Break

---

### 3:30pm to 4:30pm: Session 4

*Chair: David Tena Cucala*

#### 3:30pm to 4pm: Navier–Stokes Lost in Translation: Why Lean Verification of AI Autoformalisation Does Not Guarantee Correct Natural Language Proofs

Alexander Bastounis, King's College London

#### 4pm to 4:30pm: Autoformalising Malink's Reconstruction of Aristotle's Modal Syllogistic

Karol Wapniarski, University of Cambridge

<details>
<summary>Abstract</summary>
<p>Since Łukasiewicz, it has been a commonplace that Aristotle’s modal syllogistic resists a coherent reconstruction. On the standard diagnosis, the reason is semantic: to recover all of Aristotle’s verdicts, a modern reading must take a given necessity sometimes de dicto and sometimes de re, and this silent switching is what yields inconsistency. Marko Malink’s reconstruction (2006; extended in 2013 monograph) answers this with a single semantics in which modality is located in the copula, and modal predication is interpreted through Aristotle’s theory of predicables. On this semantics, every validity and invalidity claim comes out as in Prior Analytics.</p>
<p>In this talk, I present a complete formalisation of Malink’s reconstruction done in Isabelle/HOL with the help of an LLM agent (Claude Code, running Claude Fable 5 and Opus 4.8 to 5.5). In the first part, I focus on the formalisation as an artefact, pointing out that the machine verification both confirms Malink’s results and settles questions he left open. In the second part, I comment on the process of obtaining the formalisation with the help of an LLM, including problems I had to tackle, how I addressed them, and what this case suggests about human-machine interaction when it comes to autoformalisation.</p>
</details>

<p><strong>Slides:</strong> <a href="slides/karol.pdf" download>Download PDF</a></p>

---

### 4:30pm to 5pm: Panel Discussion

*Moderator: Kostas Stathis*

---

## <a id="venue"></a>Venue

The Workshop will take place from 9am to 5pm in:
**Stewart House, Room 2
32 Russell Square,
London WC1B 5DN**


<iframe src="https://maps.google.com/maps?q=Stewart+House,+32+Russell+Square,+London+WC1B+5DN&output=embed" width="100%" height="400" style="border:0;" allowfullscreen loading="lazy"></iframe>
   
### Getting There
Stewart House, Royal Holloway's London campus, is in the heart of Bloomsbury, London. Public transport is the easiest way to reach us.

**By Underground**
 - **Russell Square** (Piccadilly line): about 5 minutes' walk
- **Holborn** (Central and Piccadilly lines): about 8 minutes' walk
- **Goodge Street** (Northern line): about 10 minutes' walk
- **Tottenham Court Road** (Central, Northern and Elizabeth lines): about 10 minutes' walk

**By train**
**King's Cross St Pancras** and **Euston**: about 15–20 minutes on foot, or take the Piccadilly line one stop from King's Cross to Russell Square.

---

## <a id="organisation"></a>Organisation

 - Dr [Agnieszka Mensfelt](https://pure.royalholloway.ac.uk/en/persons/agnieszka-mensfelt/), Lecturer in Computer Science, Royal Holloway
 - Dr [David Tena Cucala](https://pure.royalholloway.ac.uk/en/persons/david-tena-cucala/), Lecturer in Computer Science, Royal Holloway
 - Dr [Santiago Franco Aixela](https://pure.royalholloway.ac.uk/en/persons/santiago-franco/), Lecturer in Computer Science, Royal Holloway
 - Dr [Angeliki Koutsoukou-Argyraki](https://pure.royalholloway.ac.uk/en/persons/angeliki-koutsoukou-argyraki/), Lecturer in Computer Science, Royal Holloway
 - Prof [Kostas Stathis](https://pure.royalholloway.ac.uk/en/persons/kostas-stathis/) Professor in Computer Science, Royal Holloway
