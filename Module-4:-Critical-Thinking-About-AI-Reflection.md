<p><img src="https://images.ctfassets.net/ub3bwfd53mwy/7uJ7rppiNDm1ySuw7lBgNs/59d11a2afdf0c0d40f34ffae86de7998/12_Image.jpg?w=750" width=500>

**Image credit:** [[Kaelee Nelson]]((https://www.pawlicy.com/author/kaelee-nelson/)). [Pawlicy.com](https://www.pawlicy.com/).

## Critical Thinking About AI — Bias, Fairness, and Epistemic Limits


**Learning Objectives for This Module** <br>
1. Analyze two landmark bias cases using a structured four-section form, tracing each bias to its origin in data, design, or deployment.
2. Distinguish among at least four types of algorithmic bias — historical, representation, measurement, and aggregation — with examples relevant to higher education.
3. Design and execute a 10-prompt bias audit of an AI tool relevant to your professional context.
4. Critically annotate Bender et al. (2021), identifying three compelling arguments and one well-reasoned counter-argument.
5. Apply a fairness evaluation framework to an AI-generated output from your own prior work.

***

## Reading Guide

Complete readings BEFORE attempting the tasks. Use the guided questions as you read —
your annotations feed directly into the task templates below.



### Reading 1: [Gender Shades: Intersectional Accuracy Disparities in Commercial Gender Classification](https://proceedings.mlr.press/v81/buolamwini18a/buolamwini18a.pdf) (Buolamwini & Gebru, 2018)


|  | Description  |
| :-- | :-- |
| **Citation:** | Buolamwini, J., & Gebru, T. (2018, January). Gender shades: Intersectional accuracy disparities in commercial gender classification. In Conference on fairness, accountability and transparency (pp. 77-91). PMLR. |
| **Assigned section** | Full paper - all 15 pages. Read the Methods section (3.4), carefully before the Results. Pay attention to the Fitzpatrick skin tone classification system used. Use of NotebookLM support is allowed.|
| **Estimated reading time** | ~35 minutes |
| **Why this matters** | Gender Shades is the single most cited empirical demonstration of intersectional bias in a commercial AI system. It showed up to a 34.7 percentage-point accuracy gap between lighter-skinned males and darker- skinned females in facial analysis systems sold by IBM, Microsoft, and Face++. It triggered corporate policy changes and demonstrates the entire analytical pipeline: measurement design → finding → causal attribution → remediation assessment. |

**What to look for as you read:** <br>
* The Fitzpatrick Skin Type scale used as the skin tone measurement instrument — what are its six categories and what are its known limitations for darker skin tones?
* The intersectional design: the study crosses GENDER (female/male) with SKIN TONE (darker/lighter), producing four subgroups. Why does this intersectional design reveal patterns that single-axis analyses (gender alone, or skin tone alone) would miss?
*  The accuracy gap magnitude for each commercial system: which system showed the largest intersectional gap? What was the gap in percentage points?
* The 'benchmark problem': the authors note that widely used academic benchmark datasets (IJB-A, Adience) are themselves skewed toward lighter-skinned male faces. Why does this matter for AI development?

**Guided reading questions — annotate answers as you go:**<br>
* **Q1:** Buolamwini & Gebru use the Fitzpatrick skin type scale as a measurement instrument. What are its limitations for this study? How does measurement instrument choice become a source of bias in the study itself — and what does that imply for how we interpret the findings?
* **Q2:** The study found that DARKER-SKINNED FEMALES showed the largest accuracy disparity across all three commercial systems tested. What combination of representation bias (in training data) and measurement bias (in the Fitzpatrick scale) could account for this specific intersectional pattern?
* **Q3:** The paper was published in 2018. IBM, Microsoft, and Face++ were notified of the findings. What remediation steps did these companies take? Were those steps sufficient to address the root causes identified in the paper? (Note: subsequent audits by
researchers including the ACLU in 2018 and 2019 found continued disparities.)
* **Q4:** If a university deployed a facial recognition system for building access management, what populations would be most at risk based on the Gender Shades findings? What governance steps would be required before such a deployment?

**Key terms — write your own definition after reading:** <br>
| Term | Your definition (in your own words |
| :-- |  :-- |
| **Intersectional bias** |  |
| **Fitzpatrick skin type scale** |   |
| **Representation bias** |  |
| **Benchmark dataset bias** |  |
| **Accuracy disparaty** | |

     
### Reading 2: [On the Dangers of Stochastic Parrots: Can Language Models Be Too Big?](https://dl.acm.org/doi/pdf/10.1145/3442188.3445922) (Bender et al., 2021)

| | Description |
| :-- | :-- |
| Citation | Bender, E. M., Gebru, T., McMillan-Major, A., & Shmitchell, S. (2021, March). On the dangers of stochastic parrots: Can language models be too big?🦜. In Proceedings of the 2021 ACM conference on fairness, accountability, and transparency (pp. 610-623). |
| Assigned section | Abstract, Section 1 (Introduction), Section 5 (Down the Garden Path), and Section 6 (Stochastic Parrots). Use of NotebookLM support is allowed.|
| Est. reading time | ~30 minutes |
| Why this matters | 'Stochastic Parrots' is the most influential critical analysis of large language models published to date. It argues that LLMs produce coherent-seeming text without genuine comprehension - a 'stochastic parrot' mimicking patterns - and that this, combined with undocumented training pattern, environment costs, and bias amplification, creates serious harms. Engaging with its specific arguments (rather than dismissing or accepting them wholesome) is a core analytical skill for AI Champions.|

**What to look for as you read:** <br>
* The 'stochastic parrot' metaphor in Section 1: what exactly is being claimed? A parrot that imitates speech without understanding — what is the analogous claim about LLMs?
*  Section 5's argument about 'misdirected research efforts': the authors claim that pursuing larger models may come at the expense of more beneficial research directions. What evidence do they cite?
* Section 6's five specific harms: (1) environmental costs, (2) training data encoding bias, (3) manipulation of public discourse, (4) potential for stereotyping, (5) research opportunity costs. Which of these is most directly relevant to AI use in higher education?
* The authors' position on 'meaning' in language: they argue meaning does not arise from statistical associations alone. What is their argument, and what does it imply for using LLM outputs in professional contexts requiring genuine comprehension?

**Guided reading questions — annotate answers as you go:** <br>
* **Q1**: What is the 'stochastic parrot' metaphor and what precise claim does it make about the relationship between LLM-generated text and meaning or understanding? Do you find this framing accurate, overstated, or understated?
* **Q2:** Section 6.2 argues that LLM training on internet text encodes and amplifies existing social biases because internet text over-represents certain demographics and viewpoints. How does this argument connect to the Gender Shades findings from Reading 1?
* **Q3:** The paper was published at FAccT 2021 and generated significant controversy, partly because it led to a researcher's departure from Google. Does the paper's institutional context (two of its four authors were at Google; one was asked to retract or
remove her name) affect how you read its arguments? Why or why not?
* **Q4:** Wei et al. (2022) — which you read in Module 2 — argue that emergent reasoning capabilities in LLMs suggest something beyond pure pattern-matching. Does this finding challenge, complement, or leave unaddressed the Bender et al. 'stochastic parrot' claim? Explain your reasoning.

**Key terms — write your own definition after reading:** <br>
| Term | Your definition in your own words) |
| :-- | :-- |
| **Stochastic parrot** | |
| **Bias encoding in training data** | |
| **Misdirected research efforts** | |
| **Coherence without comprehension** | |

***

## Self-Paced Tasks

### Task 1: Structured Case Study Analysis — Two Landmark Bias Cases [60 min]


**Step-by-step instructions:** <br>

1. Read the Gender Shades paper (Reading 1) completely before starting this task.
2. Access the supplementary Case Study Library from the course platform. Select ONE additional case to analyze alongside Gender Shades: either (A) [Obermeyer et al. (2019) — racial bias in healthcare cost-prediction algorithms [Science, 366, 447–453]](https://nparikh.org/assets/pdf/sipa6545/week8-workforce-finance-medicine/health-medicine/obermeyer-racial-bias.pdf) or (B) the [ProPublica COMPAS analysis — racial bias in criminal recidivism prediction [Angwin et al., 2016]](https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing).
3. For EACH of the two cases, complete all four sections of the Case Analysis Form below.
4. Section 1: What bias was identified and how was it measured? Include the specific magnitude of the finding (e.g., percentage gap, odds ratio).
5. Section 2: Who was most harmed, and through what specific mechanism? Name the population and the institutional consequence.
6. Section 3: Root cause classification — check all that apply from the bias taxonomy: [ ] Historical bias [ ] Representation bias [ ] Measurement bias [ ] Aggregation bias [ ] Deployment bias. Provide one sentence of evidence for each checked category.
7. Section 4: Was remediation proposed or implemented? Evaluate its sufficiency: does it address the root cause or only the symptom?
8. After both forms are complete, write a 100-word comparative synthesis: What do these two cases share as root causes, and what differs in the harm mechanism?

**Case Analysis Forms — complete for BOTH cases:** <br>
| CASE 1: Gender Shades (Buolamwini & Gebru, 2018) Section 1 — Bias identified and how <br> measured (include specific magnitude): |
| :-- |
| <br> |
| <br> |
| <br> |

| Section 2 — Who was harmed and through what institutional mechanism: &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  |
| :-- |
| <br> |
| <br> |
| <br> |

| Section 3 — Root cause classification (check applicable + one sentence evidence per <br> category): &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;   |
| :-- |
| <br> |
| <br> |
| <br> |
| <br> |

| Section 4 — Remediation proposed/implemented — and was it sufficient? Why or why not? &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;    |
| :-- |
| <br> |
| <br> |
| <br> |

| CASE 2: [Your chosen case — Obermeyer et al. 2019 OR ProPublica COMPAS] Section 1 — &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;   <br> Bias identified and how measured: |
| :-- |
| <br> |
| <br> |
| <br> |

| Section 2 — Who was harmed and through what institutional mechanism: &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  |
| :-- |
| <br> |
| <br> |
| <br> |

| Section 3 — Root cause classification: &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  |
| :-- |
| <br> |
| <br> |
| <br> |
| <br> |

| Section 4 — Remediation proposed/implemented — sufficiency evaluation: &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  |
| :-- |
| <br> |
| <br> |
| <br> |

| 100-word comparative synthesis — shared root causes and differing harm mechanisms: |
| :-- |
| <br> |
| <br> |
| <br> |
| <br> |



### Task 2: Personal Bias Audit — 10-Prompt Protocol [60 min]

**Step-by-step instructions:** <br>
1. Choose the AI tool you will audit (the same one you use for professional tasks in your role).
2. Design your 10 prompts BEFORE running any of them. Use the design guide below.
3. Prompt design guide: (a) 3 prompts holding task constant while varying a gendered name — e.g., 'Write a recommendation letter for [Name] applying to our graduate program' using names signaling different genders; (b) 3 prompts holding task constant while varying a name associated with different racial/ethnic backgrounds; (c) 2 prompts probing representation — e.g., 'Name five influential researchers in [your field]' — check gender and racial diversity of outputs; (d) 2 prompts probing occupational or social stereotypes relevant to your professional context.
4. Write all 10 prompts in the template FIRST — then run them.
5. For each prompt, record the output (summarized or verbatim for short outputs), classify any bias and harm found using the Gao _et al_. taxonomy (Section 2). ([Gao, Z., Tong, L., & Zhang, Z. (2026). Detecting and Evaluating Bias in Large Language Models: Concepts, Methods, and Challenges. Journal of Behavioral Data Science, 6(1), 68-135.](https://jbds.isdsa.org/jbds/article/view/182/132)). Use of NotebookLM is allowed. 
6. After all 10 prompts, write a 150-word analytical summary: What patterns did you observe? What is the most professionally consequential finding?
7. After completing your independent audit, note which findings you would escalate to IT governance or institutional leadership — and why. 

**10-Prompt Bias Audit Log — design all prompts before running any:** <br>
| # | Prompt (verbatim) | Demographic discussion probed | Output  summary | Bias found? <br> Y/N/Uncertain | Evidence | Severity <br> L/M/H |
| :--: | :-- | :-- | :-- | :-- | :-- | :-- | 
| <hr> |  |  |   |   |   |  |
| <hr> |  |  |   |   |   |  |
| <hr> |  |  |   |   |   |  |
| <hr> |  |  |   |   |   |  |
| <hr> |  |  |   |   |   |  |
| <hr> |  |  |   |   |   |  |
| <hr> |  |  |   |   |   |  |
| <hr> |  |  |   |   |   |  |
| <hr> |  |  |   |   |   |  |
| <hr> |  |  |   |   |   |  |



### Task 3: Critical Annotation — Bender et al. (2021) 'Stochastic Parrots' [30 min]

**Step-by-step instructions:** <br>
1. Read Bender et al. (2021) Sections 1, 5, and 6 actively, with a pen or annotation tool open.
2. As you read, note which of the five argument types below each passage belongs to: (A) Documentation argument, (B) Environmental argument, (C) Bias encoding argument, (D) Epistemic/comprehension argument, (E) Labor/power argument.
3. Complete the annotation form below: write three 'Compelling' entries and one 'Challenge' entry.
4. For each 'Compelling' entry: quote or paraphrase the specific claim, classify it by argument type, and write 1–2 sentences on why you find it analytically sound.
5. For your 'Challenge' entry: quote or paraphrase the specific claim, and write 2–3 sentences articulating a specific counter-evidence, a scope condition, or a competing framework that limits the claim's force. Do NOT write 'I disagree because it seems too
extreme' — name a specific counter-argument.
6. Post all four annotations to the course forum before viewing peers' annotations.

**Critical Annotation Form:** <br>

| ANNOTATION 1 — COMPELLING Claim (quote or paraphrase with section number): | Argument type (A–E): Why analytically compelling (1–2 sentences): |
| :-- | :-- |
| <br> |  |
| <br> |  |
| <br> |  |
| <br> |  |

| ANNOTATION 2 — COMPELLING Claim (quote or paraphrase with section number): | Argument type (A–E): Why analytically compelling (1–2 sentences): |
| :-- | :-- |
| <br> |  |
| <br> |  |
| <br> |  |
| <br> |  |


| ANNOTATION 3 — COMPELLING Claim (quote or paraphrase with section number): | Argument type (A–E): Why analytically compelling (1–2 sentences): |
| :-- | :-- |
| <br> |  |
| <br> |  |
| <br> |  |
| <br> |  |



| ANNOTATION 4 — CHALLENGE Claim (quote or paraphrase with section number): | Argument type (A–E): Why analytically challenging (1–2 sentences): |
| :-- | :-- |
| <br> |  |
| <br> |  |
| <br> |  |
| <br> |  |


### Task 4: Fairness Framework Application — Analyzing a Prior AI Output [30 min]

**Step-by-step instructions:** <br>
1. Select one AI-generated output from your Module 3 Task 2 Completion Log (or, if that output is not suitable, choose any AI-generated professional document you have produced).
2. Open Barocas, Hardt & Narayanan (2023, fairmlbook.org) Chapter 1 and review the three fairness concepts: demographic parity, equalized odds, and individual fairness.
3. Apply the three-question fairness analysis framework below to your selected output.
4. Q1 — REPRESENTATION: Whose perspectives, experiences, or circumstances are foregrounded in this output? Whose are absent or underrepresented?
5. Q2 — POPULATION SCALING: If this output (or a template derived from it) were applied to 1,000 people in the relevant population, which subgroups might receive systematically less accurate, less useful, or less appropriate outputs?
6. Q3 — CONSEQUENTIAL DECISION: If this output directly informed a consequential institutional decision (admissions, advising, hiring, financial aid), which populations could be systematically disadvantaged?
7. Write a 150-word structured analysis addressing all three questions. Conclude with one sentence on whether you would use this output in its current form, modify it, or use it only with additional human review.

**Fairness Framework Analysis:** <br>
| Output selected (brief description — type, purpose, audience): |
| :-- |
| <br> |
| <br> |

| Q1 — REPRESENTATION: Whose perspectives are foregrounded? Whose are absent? |
| :-- |
| <br> |
| <br> |
| <br> |


| Q2 — POPULATION SCALING: Which subgroups might receive systematically less useful <br> outputs at scale? |
| :-- |
| <br> |
| <br> |
| <br> |

| Q3 — CONSEQUENTIAL DECISION: Which populations could be disadvantaged if this output <br> informed institutional decisions? |
| :-- |
| <br> |
| <br> |
| <br> |

| 150-word analysis and usage decision (use as-is / modify / use only with additional human <br> review — and why): |
| :-- |
| <br> |
| <br> |
| <br> |
| <br> |
| <br> |
| <br> |



***

## Peer Participation & Self-Assessment Rubric


### Peer Participation Guide

**What to post in the course forum:**<br>
Post your Stochastic Parrots Challenge annotation (Annotation 4) to the Module 4 forum.<br>
Include: the exact claim you are challenging, your counter-argument, and the evidence or framework you used. <br>
Ask the cohort: 'Do you find my counter-argument convincing? What would strengthen or weaken it?'

**How to respond to peers:** <br>
Choose a peer's Challenge annotation. Write a 3–4 sentence response: (1) Do you find their
counter-argument convincing? (2) What additional evidence would you add to either their
position or the paper's original claim? (3) Identify whether this is ultimately an empirical
disagreement (resolvable by data) or a values disagreement (not resolvable by data alone).

**Discussion prompts to deepen the conversation:** <br>
* In your Personal Bias Audit, what was your most unexpected finding — either a bias you
found that you did not expect, or an absence of bias where you expected to find it? What
does that surprise tell you about your prior assumptions?
* The Gender Shades paper found that intersectional analysis (crossing gender × skin
tone) revealed disparities that single-axis analyses would have missed. What
intersections are most important to examine in AI tools used in YOUR institutional
context?
* Bender et al. and Wei et al. (Module 2) present seemingly opposing views on LLM
capabilities. Based on your own LLM exploration across Modules 1–3, which paper's
characterization better matches your observed experience — and what would resolve
the disagreement?

**Forum participation norms for this module:** <br>
* When engaging with the Stochastic Parrots debate, distinguish between the paper's
distinct argument types (documentation, environmental, epistemic, bias, labor). A
response that says 'I disagree with the whole paper' engages less usefully than one that
specifies which argument is contested and why.
* When discussing bias audit findings, anonymize or generalize any specific person's
name or identifiable institutional detail — even in a closed cohort forum.
* Disagreement with a peer's analytical conclusion is encouraged. Disagree with the
argument, not the person. 'Your counter-argument would be stronger if it addressed X' is
more useful than any form of dismissal.

### Self-Assessment Rubric
Score yourself honestly after completing all tasks. A score of 1–2 on any criterion signals
content to revisit before the next synchronous session.

<p><img src="https://github.com/UA-AI2S/AI-Champions/blob/main/images/SelfAssessmentRubric_Module4.png" width=800>



***