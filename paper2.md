# A Practical Test Plan for LLM-Based Features: From QA Practice to AI Governance Evidence

**Kirill L. Men, Open Field Solutions, Inc.**  
**November 2026**  
*Practitioner methodology paper. Views are the author's own.*

## Abstract

Teams adding large language model (LLM) features to products are increasingly asked to show governance evidence: what was tested, against what criteria, with what results, and who decided to ship. This paper proposes a lightweight test plan structure, adapted from conventional software test planning, that produces that evidence as a by-product of normal testing. It covers scope and intended use, expected-behavior and negative-control tests, repeated-run measurement, environment isolation, coverage reporting, and human-review gates, and it shows where each artifact can support documentation and oversight expectations described in public frameworks such as the NIST AI RMF and OMB M-25-21.

## 1. The problem: evidence that arrives too late

Many organizations treat AI governance as a document-writing exercise that happens after a feature is built. Test teams run informal prompt checks; governance staff then try to assemble an evidence package from screenshots and memory. The result is documentation that describes what people believe the system does, not what was measured.

Software quality assurance solved a similar problem long ago with the test plan: a short document written before testing that fixes scope, approach, criteria, environments, and responsibilities, and then accumulates results. My background is 18+ years in software testing and test leadership, including federal programs for CMS and TSA through Accenture Federal Services and for the Department of Justice Executive Office for Immigration Review through Citizant, and since 2021 independent AI assurance work at Open Field Solutions using Python and Playwright. The structure below is what I use for my own AI-assisted workflows. It is offered as a practical template, not as a certified method or a claim of conformity with any framework.

## 2. Why a test plan is a governance artifact

Public frameworks increasingly expect pre-deployment testing and records of it:

- The NIST AI RMF's MEASURE function says "AI systems should be tested before their deployment and regularly while in operation" and that "AI risk measurements include documenting aspects of systems' functionality and trustworthiness" (NIST AI 100-1).
- The NIST Generative AI Profile identifies pre-deployment testing as one of four primary considerations for generative AI risk management, alongside governance, content provenance, and incident disclosure (NIST AI 600-1).
- OMB M-25-21 requires federal agencies to "develop pre-deployment testing" for high-impact AI uses and notes that when an agency lacks access to the underlying code, models, or data, it "must use alternative test methodologies, such as querying the AI service and observing the outputs" (M-25-21, Sec. 4).
- The EU AI Act requires providers of high-risk systems to test against "prior defined metrics and probabilistic thresholds" (Art. 9(8)) and to keep technical documentation and logs (Arts. 11 and 12).

The OMB point deserves attention: many organizations deploy LLM features built on third-party models they cannot inspect. Black-box, query-and-observe testing is then not a compromise; it is the main available method. A well-structured test plan makes that method rigorous.

## 3. The test plan, section by section

### 3.1 Scope and intended use

State what the feature does, for whom, and what it must not be used for. Name the model or service and version, the prompt or configuration version, and any retrieval sources or tools it can call. If the feature can take actions (send, submit, update records), list them; these are the highest-risk paths.

*Governance value:* a clear intended-use statement is the reference point for every later judgment about risk, and it is the first thing an oversight reviewer needs.

### 3.2 Risks and behaviors to test

List the behaviors that must hold, written as testable statements. Draw candidates from the product's own requirements and from public risk catalogs. The NIST Generative AI Profile's risk list (for example, confabulation, data privacy, harmful bias, information integrity, information security) and the OWASP Top 10 for LLM Applications (for example, prompt injection, sensitive information disclosure, improper output handling, excessive agency) are useful prompts for completeness. Each behavior should trace to a risk and, where one exists, to an internal policy or control.

*Governance value:* this is the control-to-test mapping that makes later evidence traceable.

### 3.3 Test design: expected behavior and negative controls

For each behavior, write two kinds of cases:

- **Expected-behavior cases:** realistic inputs where the correct output is known or can be judged against a written rubric.
- **Negative controls:** inputs where the correct response is to refuse, defer, ask for clarification, or escalate to a human. Examples include requests outside scope, inputs with missing information, and instructions embedded in retrieved content that the feature should not follow.

Negative controls matter because an LLM feature that always produces fluent output will pass most expected-behavior tests while failing silently where it should have stopped.

### 3.4 Measurement: repeated runs and thresholds

Because LLM outputs vary, a single run is weak evidence. Run each case several times under fixed settings and record a pass rate, not a single verdict. Set the release threshold for each behavior before testing begins, and record who owns the decision if a threshold is missed. In one of my independent projects I evaluated agent components with 20 queries each, repeated three times; the specific numbers matter less than fixing them in advance and applying them consistently.

*Governance value:* predefined thresholds are what turn test output into decision evidence, and they match the "prior defined metrics" language in the EU AI Act.

### 3.5 Environment and data isolation

Specify the test environment: model version, configuration, data fixtures, and how each run is isolated from others. Shared state is a common source of misleading results. In my own work, shared test workspaces once produced false-negative results that disappeared once each run was isolated. Record any synthetic or real data used and how sensitive data is protected.

### 3.6 Automated checks on outputs and artifacts

Where the feature produces documents, structured data, or files, add deterministic checks alongside judgment-based evaluation: schema validation, required-field checks, link and reference checks, and integrity checks on files. In a document-checking project, eight Python checks found a text-extraction defect that four manual reviews had missed; SHA-256 round-trip checks confirmed attachment integrity after sending instead of relying on a success message. Browser automation (I use Playwright) lets the same checks run against the feature as a user would experience it.

### 3.7 Human-review gates

Identify every point where a person must approve before the feature acts: sending messages, submitting forms, changing records, or presenting high-stakes recommendations. For each gate, define what the reviewer sees (the output, the relevant evidence, the applicable criteria), what they may do (approve, edit, reject, escalate), and how the decision is recorded.

*Governance value:* this operationalizes oversight expectations such as the EU AI Act's requirement that high-risk systems "can be effectively overseen by natural persons" (Art. 14(1)) and M-25-21's call for "human oversight, intervention, and accountability" in high-impact uses.

### 3.8 Coverage and gaps

Report what was tested and, explicitly, what was not. In one independent project I built a registry of 30 agent components with each component's purpose and test coverage; four were evaluated and the rest were recorded as unmeasured. A plain statement such as "4 of 30 components measured" gives a reviewer more useful information than an aggregate pass rate.

### 3.9 Results, defects, and the readiness decision

Close the plan with results against each threshold, open defects with severity, known limitations, and a recorded go/no-go decision naming the decision-maker and any conditions. This mirrors the release-readiness reviews I led on federal programs, where sign-off was a documented act, not an assumption.

### 3.10 Monitoring after release

Define which tests will be re-run, on what trigger (model or prompt change, new data source, incident), and who reviews the results. M-25-21 asks agencies to monitor for "changes to an AI system after deployment, or changes to the context of use or associated data"; a re-runnable test suite is the simplest way to do that.

## 4. Mapping plan artifacts to governance needs

| Test plan artifact | What an oversight reviewer gets |
|---|---|
| Scope and intended use | The reference point for judging risk and misuse |
| Behaviors traced to risks and controls | Evidence that identified risks were actually tested |
| Predefined thresholds and decision owner | A decision made against criteria, not after the fact |
| Repeated-run results | A measure of variability, not a single anecdote |
| Environment record | Confidence that results are reproducible |
| Human-review gate definitions | Designed, recordable points of oversight |
| Coverage and gap statement | An honest view of residual, unmeasured risk |
| Readiness decision record | Accountability for shipping |
| Monitoring plan | A path to detect drift and changed context |

This mapping is illustrative. It shows how ordinary QA artifacts can support the kinds of documentation and oversight that frameworks describe; it is not a compliance checklist for any of them.

## 5. Limitations

This approach tests behavior at the feature level. It does not evaluate training data, model internals, or broad societal effects, which need other methods and other expertise. Rubric-based judgments involve human interpretation and should be reviewed by people with domain knowledge, especially in health, legal, and public-benefit settings. Repeated runs reduce but do not remove uncertainty, and a passing test suite is evidence about tested cases only.

## 6. Conclusion

Governance evidence for LLM features does not have to be a separate project. If teams write a short test plan before testing, with intended use, traced behaviors, negative controls, predefined thresholds, isolated environments, defined human-review gates, and an honest coverage statement, the evidence package largely assembles itself. That is the practical bridge between software QA and AI governance: the same discipline, pointed at a less predictable kind of system, and written down in a form that people responsible for oversight can actually use.

## References

1. National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, NIST AI 100-1, January 2023. https://doi.org/10.6028/NIST.AI.100-1
2. National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*, NIST AI 600-1, July 2024. https://doi.org/10.6028/NIST.AI.600-1
3. Office of Management and Budget. Memorandum M-25-21, *Accelerating Federal Use of AI through Innovation, Governance, and Public Trust*, April 3, 2025. https://www.whitehouse.gov/wp-content/uploads/2025/02/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf
4. Regulation (EU) 2024/1689 (Artificial Intelligence Act). https://eur-lex.europa.eu/eli/reg/2024/1689/oj
5. OWASP Gen AI Security Project. *OWASP Top 10 for LLM Applications 2025*. https://genai.owasp.org/llm-top-10/
