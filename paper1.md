# What Federal Software QA Teaches About AI Assurance: Readiness Gates, Traceability, and Honest Coverage

**Kirill L. Men, Open Field Solutions, Inc.**  
**November 2026**  
*Practitioner perspective paper. Views are the author's own.*

## Abstract

Policy frameworks for artificial intelligence increasingly ask organizations to test systems before deployment, document what they did, and keep humans able to oversee the results. Federal software quality assurance has practiced versions of these habits for decades through readiness criteria, requirements traceability, independent verification and validation, and formal sign-off. This paper draws on the author's 18+ years in software testing and test leadership, including federal programs, to argue that the most transferable lesson for AI assurance is not a tool or a metric but a discipline: decide in advance what "ready" means, tie every claim to evidence, and state plainly what was not tested.

## 1. Why a QA perspective belongs in AI policy

Most AI governance documents describe outcomes: systems should be accurate, robust, transparent, and subject to meaningful human oversight. Practitioners then have to turn those outcomes into work that can be checked. That translation step is where software quality assurance has something to offer.

The EU AI Act, for example, requires that high-risk AI systems be tested "prior to their being placed on the market or put into service" and that testing be "carried out against prior defined metrics and probabilistic thresholds that are appropriate to the intended purpose" (Regulation (EU) 2024/1689, Art. 9(8)). In the United States, OMB Memorandum M-25-21 directs federal agencies to "develop pre-deployment testing and prepare risk mitigation plans" for high-impact AI uses, and to conduct ongoing monitoring with "testing and periodic human review" (M-25-21, Sec. 4). The NIST AI Risk Management Framework states in its MEASURE function that "AI systems should be tested before their deployment and regularly while in operation" (NIST AI 100-1).

None of these texts tells a team how to run a go/no-go review, how to trace a requirement to a test, or how to report coverage gaps honestly. Those are ordinary QA questions. My argument is that the institutional memory of software testing, especially in regulated and federal settings, is an under-used resource for making AI policy operational.

## 2. Where these lessons come from

I have worked in software quality and testing for more than 18 years. At Accenture Federal Services, I worked as a senior test engineer and test lead on programs for the Centers for Medicare & Medicaid Services (CMS) and the Transportation Security Administration (TSA), under FISMA and CMMI Level 3 processes. That work included setting readiness criteria, leading go/no-go reviews, maintaining requirements-to-test traceability in HP ALM / Quality Center and IBM DOORS, and coordinating user acceptance testing sign-off with business and engineering owners. Earlier, as a program manager at Citizant for the Department of Justice Executive Office for Immigration Review (EOIR), I led development, testing, independent verification and validation (IV&V), and a QA organization across multiple federal applications, and I served on the EOIR-IRM Change Control Board. Before that I produced test plans and process evidence for State Department applications at Serco and led integration testing at Lockheed Martin.

Since September 2021 I have run Open Field Solutions, Inc., where my recent work applies the same methods to AI-assisted workflows in my own independent projects, using Python and Playwright. I hold the IAPP Artificial Intelligence Governance Professional (AIGP) certification and the ISTQB Certified Tester certification, among others. Nothing in this paper describes a client engagement or a formal conformity assessment against any AI framework; it is a practitioner's account of methods.

## 3. Lesson one: define "ready" before you test

In federal delivery, a release does not go forward because the team feels good about it. It goes forward because predefined entry and exit criteria were met and the people accountable for the decision signed off. The criteria are written before testing starts, so results cannot quietly reshape the bar.

AI systems tempt teams to skip this step. Because large language model (LLM) outputs vary, it is easy to run a batch of prompts, look at the results, and then decide what counts as acceptable. That reverses the order of evidence and judgment. The EU AI Act's language about "prior defined metrics and probabilistic thresholds" points the right way: the threshold comes first.

In practice, a readiness definition for an AI feature should name: the intended use and the users; the behaviors that must hold (for example, "never invents a source document that does not exist"); the measurement for each (a pass rate over repeated runs, not a single run); the threshold that blocks release; and who decides when a threshold is missed. Writing these down is cheap. Not writing them down makes every later governance artifact weaker, because there is nothing to hold results against.

## 4. Lesson two: traceability is the backbone of accountability

Requirements traceability sounds bureaucratic, but its function is simple: anyone should be able to start from a requirement and find the tests that cover it, the results, the defects raised, and the decision taken. On federal programs, traceability matrices let program offices and oversight staff see coverage without re-running the work.

AI governance needs the same chain, extended upward. Policies and risk assessments produce obligations or controls; controls should map to evaluation criteria; criteria map to test cases; test cases produce results; results feed a recorded decision. The NIST AI RMF's emphasis on documentation throughout its MAP and MEASURE functions, and the EU AI Act's technical documentation and record-keeping duties for high-risk systems (Arts. 11 and 12), both presuppose that this chain exists. So does ISO/IEC 42001, which approaches the same problem at the level of an organization's AI management system, using a Plan-Do-Check-Act cycle that depends on records of what was checked and what changed as a result.

The practical lesson from QA is that traceability has to be built while the work happens. Reconstructing it afterward, under audit pressure, produces documents that describe intentions rather than evidence.

## 5. Lesson three: report what you did not test

The most important number in a test report is often the one teams leave out: what fraction of the system was never examined. In federal QA, honest coverage reporting protected decision-makers from assuming a green dashboard meant a complete one.

I apply the same rule in my independent AI work. In one project I built a library of 30 agent components with a registry of each component's purpose and test coverage. I evaluated four of those components with 20 queries each, repeated three times, and recorded the other components as unmeasured rather than implying they had passed. For oversight purposes, "four of thirty measured" is a far more useful statement than an overall pass rate, because it tells a reviewer where risk remains unknown.

Policy texts rarely ask for this explicitly, but oversight depends on it. A regulator, auditor, or internal reviewer cannot exercise judgment about residual risk if the evidence package hides its own gaps.

## 6. Lesson four: verify the test environment, not just the system

Experienced testers learn to distrust results until they trust the environment that produced them. Shared test data, stale configurations, and cross-contamination between test runs routinely create false passes and false failures.

AI evaluations are especially exposed to this. In the same independent project, shared test workspaces produced false-negative results; isolating each test run's workspace resolved them. In a separate document-checking project, a set of eight automated Python checks found a text-extraction defect that four manual reviews had missed, and SHA-256 round-trip checks were used to confirm that attachment bytes were intact after sending rather than trusting a "sent successfully" response. None of these is an AI-specific technique. They are standard QA habits, and they matter because a governance decision built on a contaminated evaluation is worse than no evaluation at all: it carries false confidence.

## 7. Lesson five: human review is a designed control, not a disclaimer

Federal programs use sign-off gates, change control boards, and witness testing because some decisions should not be made by whoever happens to be running the tests. These are designed points of human judgment with defined inputs and recorded outcomes.

AI policy uses the phrase "human oversight" heavily. The EU AI Act requires that high-risk systems be designed so they "can be effectively overseen by natural persons" (Art. 14(1)), and M-25-21 calls for "human oversight, intervention, and accountability suitable for high-impact use cases." The QA lesson is that oversight only works if the human reviewer receives something reviewable: a bounded question, the evidence relevant to it, and the authority to stop or change the outcome. A reviewer handed raw model output with no criteria is not exercising oversight; they are absorbing liability.

In my own AI-assisted workflows, I mark consequential actions (anything sent, submitted, or committed on someone's behalf) as requiring explicit human approval and keep the evidence the reviewer needs next to the decision. That is a small-scale version of the same principle.

## 8. Where QA practice falls short

The analogy has limits, and honesty about them is part of the argument.

First, traditional software tests assume determinism; LLM behavior is probabilistic and sensitive to phrasing, so single-run pass/fail results are weak evidence. Repeated runs and thresholds help, but they do not eliminate uncertainty.

Second, QA historically measures conformance to specified requirements. Many AI harms, including bias, misuse, and effects on rights, arise in places nobody specified. The NIST Generative AI Profile (NIST AI 600-1) lists risks such as confabulation, harmful bias, information integrity, and human-AI configuration that require domain and stakeholder input, not just test cases.

Third, QA teams are usually part of the delivery organization. AI oversight often requires a degree of independence that internal testing does not provide. IV&V, which I practiced at EOIR, is one model; the NIST Generative AI Profile likewise suggests policies that bolster oversight "with independent evaluations or assessments" proportional to risk (GV-3.2-001).

## 9. Implications for policy and practice

Three modest recommendations follow.

1. **Require predefined acceptance criteria in AI evidence packages.** Testing obligations should be read to include criteria written before results are known, with the threshold and decision owner named.
2. **Ask for coverage and gaps, not just results.** Documentation requirements should expect an explicit statement of what was not evaluated and why.
3. **Treat human review as a control with defined inputs.** Oversight provisions are strongest when reviewers receive bounded questions, supporting evidence, and real authority to stop deployment.

These are not new ideas. They are what disciplined software testing has asked of regulated systems for years. Bringing that discipline into AI governance is one practical way to make high-level principles checkable.

## References

1. National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, NIST AI 100-1, January 2023. https://doi.org/10.6028/NIST.AI.100-1 (program page: https://www.nist.gov/itl/ai-risk-management-framework)
2. National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*, NIST AI 600-1, July 2024. https://doi.org/10.6028/NIST.AI.600-1
3. Regulation (EU) 2024/1689 of the European Parliament and of the Council of 13 June 2024 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act). https://eur-lex.europa.eu/eli/reg/2024/1689/oj
4. Office of Management and Budget. Memorandum M-25-21, *Accelerating Federal Use of AI through Innovation, Governance, and Public Trust*, April 3, 2025. https://www.whitehouse.gov/wp-content/uploads/2025/02/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf
5. ISO/IEC 42001:2023, *Information technology — Artificial intelligence — Management system*. https://www.iso.org/standard/81230.html
