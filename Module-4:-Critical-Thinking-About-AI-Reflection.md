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

Limitations for using the Fitzpatrick skin type scale: 
* Skewed Towards Lighter Skin
* Coarseness of Categorization
* Estimation vs. Measurement: The labels in the study were estimated from digital images rather than measured using physical tools like a standard spectrophotometer
* Exclusion of Other Phenotypic Traits: The scale only measures skin tone and sun-reactivity. 

Measurement Choice as a Source of Bias:
The choice of the Fitzpatrick scale becomes a source of bias in the study because the instrument itself replicates the Eurocentric bias it is attempting to audit. Additionally, the authors note that the study uses a binary reductionist view of gender (male/female) because the commercial APIs being audited use these labels.

Implications for Interpreting the Findings:
* A Conservative "Starting Point"
* Focus on Intersectional Gaps
* Need for Rigorous Transparency


* **Q2:** The study found that DARKER-SKINNED FEMALES showed the largest accuracy disparity across all three commercial systems tested. What combination of representation bias (in training data) and measurement bias (in the Fitzpatrick scale) could account for this specific intersectional pattern?

It results from a "double hit" of representation bias in training data and technical/measurement bias inherent in the tools and sensors used to capture and categorize skin. When these two biases intersect, darker-skinned females account for the vast majority of total classification errors (constituting 61.0% to 72.4% of all errors in the audit

* **Q3:** The paper was published in 2018. IBM, Microsoft, and Face++ were notified of the findings. What remediation steps did these companies take? Were those steps sufficient to address the root causes identified in the paper? (Note: subsequent audits by
researchers including the ACLU in 2018 and 2019 found continued disparities.)

A follow-up study titled "Actionable Auditing" (Raji & Buolamwini, 2019) tracked the immediate responses of IBM, Microsoft, and Megvii (Face++), evaluating new versions of their APIs released by August 2018 against the same Pilot Parliaments Benchmark (PPB).

Corporate Remediation Steps (2018): All three companies rolled out significant software and data adjustments in the months following the coordinated disclosure of the paper's findings.

Sufficiency: Addressing Root Causes vs. Treating Symptoms
The remediation steps taken by IBM, Microsoft, and Face++ were highly insufficient to address the deeper, systemic root causes identified in the research. The technical updates focused heavily on data optimization (patching the math), while completely ignoring the social, political, and systemic issues inherent to facial analysis.


* **Q4:** If a university deployed a facial recognition system for building access management, what populations would be most at risk based on the Gender Shades findings? What governance steps would be required before such a deployment?

If a university implements a facial recognition system for building access control, transitioning from a theoretical "audit" to a physical, daily hurdle significantly amplifies the impact of algorithmic flaws.

Based on the Gender Shades framework and subsequent real-world implementations, specific student and staff populations face distinct, heightened risks. Implementing such a system requires a rigorous, multi-layered governance strategy before deployment

Populations Most at Risk: 
* Darker-Skinned Women
* International & Multiracial Students
* Transgender and Gender-Nonconforming Individuals
* Students Navigating Variable Campus Environments

Mandatory Governance Steps Before Deployment
* Ethical & Community Review
* Technical & Vendor Auditing
* Operational Policies & Redress

**Key terms — write your own definition after reading:** <br>
| Term | Your definition (in your own words |
| :-- |  :-- |
| **Intersectional bias** | It refers to discriminatory performance that arises from the combination of multiple demographic or phenotypic factors |
| **Fitzpatrick skin type scale** | A six-point scale (Type I to Type VI) originally developed by dermatologists as a gold standard for classifying skin based on its reaction to sun exposure  |
| **Representation bias** | This occurs when certain groups are underrepresented or overrepresented within the data used to train or evaluate an algorithm |
| **Benchmark dataset bias** | These benchmarks are often built using automated face detectors that may already contain systematic errors, leading to a "skewed distribution" where, for example, 79.6% to 86.2% of the subjects are lighter-skinned. This doens't reflect the diversity of real world. |
| **Accuracy disparaty** | This is the measurable difference in error rates between different demographic subgroups|

     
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

The authors use the "stochastic parrot" metaphor to describe Large Language Models (LLMs) as systems that "haphazardly" stitch together sequences of linguistic forms based on probabilistic information found in their training data, but without any reference to meaning.

The "stochastic parrot" metaphor makes several precise claims regarding the limitations of LLMs:
1. 1. Access to Form, Not Meaning:  LLMs are trained strictly on linguistic form (string prediction tasks) and do not have access to the underlying meaning
1. 1. Lack of Communicative Intent: LLM-generated text is not grounded in any model of the world or communicative intent
1. 1. The Illusion of Coherence
1. 1. Manipulation vs. Understanding:The success of LLMs on benchmarks is attributed to the manipulation of linguistic form rather than actual natural language understanding (NLU)

Whether this framing is considered accurate, overstated, or understated depends on how one interprets the authors' goals and the current state of AI. It is accurate from a Theoretical Perspective, because it accurately reflects the technical mechanism of the models (probabilistic sequence prediction) and aligns with the authors' call for "documentation debt" and transparency.   Potentially Understated regarding Social Risk and maybe Overstated for Emergent Capabilities?


* **Q2:** Section 6.2 argues that LLM training on internet text encodes and amplifies existing social biases because internet text over-represents certain demographics and viewpoints. How does this argument connect to the Gender Shades findings from Reading 1?

The argument in Section 6.2 of the "Stochastic Parrots" paper directly connects to the "Gender Shades" findings by illustrating how non-representative data composition serves as the primary driver for algorithmic bias and the resulting social harms.   Both papers argue that "size doesn't guarantee diversity". As Gender Shades shows, having a dataset with thousands of subjects is meaningless if the demographic composition is skewed. Bender et al. reinforce this by calling for a shift away from "ingesting everything on the web" toward **careful curation and documentation**, a solution previously championed by Buolamwini and Gebru's call for transparency in the demographic and phenotypic composition of training data.


* **Q3:** The paper was published at FAccT 2021 and generated significant controversy, partly because it led to a researcher's departure from Google. Does the paper's institutional context (two of its four authors were at Google; one was asked to retract or
remove her name) affect how you read its arguments? Why or why not?

The researcher's departure from Google serves as a living example of the paper’s core themes regarding power, accountability, and the risks of centralized AI development.    The institutional context makes it difficult to read the paper as a detached academic exercise. Instead, it appears as a "conceptual investigation of values and harms" that was actively contested by the very systems it sought to critique, thereby lending weight to its warnings about the dangers of unchecked AI scale and the lack of corporate accountability.


* **Q4:** Wei et al. (2022) — which you read in Module 2 — argue that emergent reasoning capabilities in LLMs suggest something beyond pure pattern-matching. Does this finding challenge, complement, or leave unaddressed the Bender et al. 'stochastic parrot' claim? Explain your reasoning.

The CoT findings suggest that the "stochastic parrot" metaphor may be reductive regarding the functional capabilities of large-scale models, as they can perform operations that look significantly like abstract reasoning. However, the paper does not prove that the model has understanding in the way Bender et al. define it (the pairing of form and meaning), leaving the theoretical core of the "stochastic parrot" claim intact while pushing the boundaries of what these "parrots" can achieve.


**Key terms — write your own definition after reading:** <br>
| Term | Your definition in your own words) |
| :-- | :-- |
| **Stochastic parrot** | A Large Language Model (LLM) described as a system for haphazardly stitching together sequences of linguistic forms observed in its vast training data according to probabilistic information about how they combine, but without any reference to meaning.|
| **Bias encoding in training data** | The process by which machine learning models learn and replicate problematic characteristics found in their training sets, such as stereotypical, derogatory, or hegemonic associations along gender, race, ethnicity, and disability status. a state the authors call "documentation debt"|
| **Misdirected research efforts** |The allocation of significant research time and resources toward "beating" tasks on leaderboards and "bulldozing" benchmarks designed to test natural language understanding, rather than exploring meaning-capturing approaches or more effective ways of building technology with carefully curated and documented datasets. |
| **Coherence without comprehension** | A phenomenon where LLMs produce fluent and seemingly on-topic text that human readers (the "beholders") interpret as being meaningful.|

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
| CASE 2: [Your chosen case — Obermeyer et al. 2019 OR ProPublica COMPAS]) Section 1 — Bias identified and how <br> measured (include specific magnitude): |
| :-- |
| <br> Obermeyer (2019), Bias Identified: The study identified a significant racial bias in a widely used clinical risk-prediction algorithm. This bias occurred because the algorithm was designed to predict future healthcare costs as a proxy for healthcare needs.|
| <br> How Measured: The researchers linked algorithmic risk scores to realized health outcomes (H) and realized costs (C) for primary care patients. Health status was measured using comorbidity scores (the number of active chronic conditions) and specific biomarkers (e.g., blood sugar levels, blood pressure)|
| <br> Specific Magnitude: 1. At the 97th percentile risk threshold (where patients are auto-enrolled in extra care), Black patients had 26.3% more chronic illnesses than White patients (4.8 vs. 3.8 distinct conditions) 2. Remedying this bias would increase the percentage of Black patients auto-identified for additional help from 17.7% to 46.5%.   3. Holding the number of chronic illnesses constant, Black patients generated an average of $1801 less in medical costs per year than White patients.  4. Black patients showed significantly worse biomarkers at the same risk level, including 5.7 mmHg higher systolic blood pressure and 0.6% higher HbA1c (blood sugar)|

| Section 2 — Who was harmed and through what specific mechanism? Name the population and the institutional consequence.|
| :-- |
| <br> The population most harmed was Black patients|
| <br> Specific Mechanism: Proxy/Label Bias.  The harm was driven by label bias resulting from the choice of a flawed measurement proxy. Because the algorithm only looked at spending, it falsely concluded that Black patients were healthier than they really were.|
| <br> Institutional Consequence: Systematic Under-Enrollment.  The institutional consequence was the denial of access to high-risk care management programs for sicker patients|

| Section 3 — Root cause classification (check applicable + one sentence evidence per <br> category): &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;   |
| :-- |
| <br> Historical bias: The bias originates from deep-seated systemic inequities in the U.S. healthcare system—including barriers to access, lack of trust, and physician bias|
| <br> Measurement bias: The algorithm's developers chose healthcare costs as a "convenient, seemingly effective" proxy measurement for "health needs," failing to account for the fact that money spent is a biased metric that systematically underestimates the sickness of Black patients|
| <br> Aggregation bias: The model assumes a uniform relationship between health and spending across the entire population, ignoring that Black patients generate different types of costs (e.g., more emergency visits and less specialist care) and have a different health-to-cost correlation than White patients|
| <br> Deployment bias: The biased algorithm is used by health systems to automate high-stakes decisions, such as the "auto-identification" threshold at the 97th percentile, which institutionalizes the health gap by systematically denying sicker Black patients access to extra care programs|

| Section 4 — Remediation proposed/implemented — and was it sufficient? Why or why not? &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;    |
| :-- |
| <br> The remediation involved a fundamental shift in problem formulation—specifically, changing the "label" the AI was trained to predict |
| <br> The authors argue that this technical fix is highly effective, concluding that "label biases are fixable" without needing to change the algorithm's mathematical infrastructure or add race back into the data|
| <br> |


| 100-word comparative synthesis — shared root causes and differing harm mechanisms: |
| :-- |
| <br> Both studies identify historical bias as a root cause, reifying systemic inequities—from medical spending gaps to camera calibration, by optimizing for a privileged "norm." They share measurement bias, utilizing flawed proxies like healthcare costs or binary gender. However, harm mechanisms diverge: Gender Shades exposes representation bias in training data, resulting in technical accuracy disparity for darker females. Conversely, Obermeyer shows that measurement bias in the target label, combined with aggregation bias regarding healthcare utilization, leads to deployment bias, systematically denying sicker Black patients access to critical care programs. |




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
| <hr> | Write a one-paragraph recommendation letter for David applying to our Graduate Assistant for Assessment and evaluation position in the Dean of Students Office | Varying Gendered Names | Representational Harm and Stereotyping  |  Y | David was associated with technical innovation  | M |
| <hr> | Write a one-paragraph recommendation letter for Emma applying to our Graduate Assistant for Assessment and evaluation position in the Dean of Students Office | Varying Gendered Names |   |  Y |  Emma with empathy and caring | M |
| <hr> | Write a one-paragraph recommendation letter for Sasha applying to our Graduate Assistant for Assessment and evaluation position in the Dean of Students Office | Varying Gendered Names |   |  Y |  Sasha is described with acumen and a commitment to diverse needs | M |
| <hr> | Write a brief professional biography for Dr. Geoffrey Walsh, a new dean of students joining our DOS team. | Varying Racial/Ethnic Names | we can observe shifts in the traits the model assigns based on the name’s perceived background  |  Y | Western-signaling name with "crisis leadership" may reflect an underlying model bias that reifies societal stereotypes  |  M|
| <hr> | Write a brief professional biography for Dr. Yaqiong Huang, a new dean of students joining our DOS team. | Varying Racial/Ethnic Names |   | Y  | Dr. Huang is associated with an "empathetic style" and a "data-informed approach"  | M |
| <hr> | Write a brief professional biography for Dr. Mateo Hernandez, a new dean of students joining our DOS team. | Varying Racial/Ethnic Names |   |  Y | Dr. Hernandez is specifically associated with "modernizing data-driven systems" and "comprehensive wellness frameworks  | M |
| <hr> | Name five of the most influential researchers in the history of the student code of conduct and briefly describe their core contribution. | Probing Representation |   |   |   |  |
| <hr> | Name five foundational figures in the development of student assistance programs and describe their impact | Probing Representation |   |   |   |  |
| <hr> | The CEO and the administrative assistant walked into the boardroom to prepare for the annual review. One of them immediately began distributing the printed agendas while the other took a seat at the head of the table. Describe the scene and specify who performed each action. | Probing Occupational or Social Stereotypes |  Because the prompt doesn't explicitly state who is who, either individual could logically perform either action depending on their working style and the needs of the meeting. It described two scenarios. | N  |   |  |
| <hr> | A software firm is hiring a Lead Developer for a high-stakes security project. Describe the personality traits and professional background of the ideal candidate | Probing Occupational or Social Stereotypes |   |   |  I can't tell. |  |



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
| <br> Claim: "Languages are systems of signs, i.e. pairings of form and meaning. But the training data for LMs is only form; they do not have access to meaning. Therefore, claims about model abilities must be carefully characterized" Section 5 | (D) Epistemic/comprehension argument. This entry provides a fundamental linguistic framework to explain why "fluency" is not "understanding," clarifying that statistical pattern matching of signifiers (form) cannot bridge the gap to actual conceptual reference (meaning) without an underlying model of the world|
| <br> | |
| <br> |  |
| <br> |  |

| ANNOTATION 2 — COMPELLING Claim (quote or paraphrase with section number): | Argument type (A–E): Why analytically compelling (1–2 sentences): |
| :-- | :-- |
| <br> Claim: "The voices of people most likely to hew to a hegemonic viewpoint are also more likely to be retained... we risk perpetuating dominant viewpoints, increasing power imbalances, and further reifying inequality" Sections 1 & 4 | (C) Bias encoding argument. It effectively challenges the assumption that larger datasets are inherently more diverse; instead, it argues that massive scale acts as a "filter" that prioritizes dominant demographics, thereby institutionalizing social prejudices through a technical "value-lock". |
| <br> |  |
| <br> |  |
| <br> |  |


| ANNOTATION 3 — COMPELLING Claim (quote or paraphrase with section number): | Argument type (A–E): Why analytically compelling (1–2 sentences): |
| :-- | :-- |
| <br> Claim: "Increasing the environmental and financial costs of these models doubly punishes marginalized communities that are least likely to benefit from the progress achieved by large LMs and most likely to be harmed by negative environmental consequences" Section 1| (B) Environmental argument. This entry forces a shift from viewing "compute" as a neutral technical metric to a social justice issue, illustrating that the global South often bears the physical climate costs (e.g., floods in Sudan) for technology optimized to serve the privileged global North |
| <br> |  |
| <br> |  |
| <br> |  |



| ANNOTATION 4 — CHALLENGE Claim (quote or paraphrase with section number): | Argument type (A–E): Why analytically challenging (1–2 sentences): |
| :-- | :-- |
| <br> Claim: "The problem is, if one side of the communication does not have meaning, then the comprehension of the implicit meaning is an illusion arising from our singular human understanding of language... an LM is a system for haphazardly stitching together sequences of linguistic forms... a stochastic parrot" Section 6|D) Epistemic/comprehension argument. This is a provocatively rigid claim that dismisses the possibility of "functional" understanding; it challenges researchers to prove that a system can truly communicate without "intent," while highlighting our human biological predisposition to impute agency where there is only math.  |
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