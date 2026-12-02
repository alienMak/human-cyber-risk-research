# Human security decisions in changing systems

Research direction, 2 December 2026. This is a set of open questions, not a report of new empirical results.

## Why the environment matters

My earlier work asks whether cybersecurity learning transfers beyond a familiar exercise. I now want to ask a broader question: **How do individual, social, organisational and technological conditions interact to influence security decisions under uncertainty, and which interventions produce durable improvements?**

An appropriate decision does not guarantee a safe outcome, and an unsafe decision need not cause harm if other safeguards work. I want to understand both the action and its context rather than reduce a person to a risk label. A person may know the policy but be unable to use the normal verification route. Another may avoid harm because a technical control works despite an initial mistake. These examples motivate questions about the system, not diagnoses of individuals.

## Conceptual influences

Public FAIR-CAM literature and the Control Physiology preprint by Jones and Voicu [1,2] motivate questions about changing control performance and interaction. Public Presilience philosophy and the Global Risk Culture Standard [3,4] motivate questions about anticipation, adaptation and organisational context. These are distinct bodies of work; I am not claiming their frameworks as my own or asserting their applicability to human behaviour without evidence.

Resilience engineering and systems safety [5,6] suggest examining successful adaptation and interactions as well as failure. Psychological safety [7], situation awareness [8], organisational learning [9] and trust in automation [10] offer complementary perspectives. Their relevance to cybersecurity is a question for empirical investigation.

```mermaid
flowchart TD
 X[Changing threats and technology] --> C[Decision context]
 O[Organisational norms and resources] --> C
 S[Social relationships and authority] --> C
 L[Experience and prior learning] --> C
 C --> D[Human decision]
 D --> Y[Observed outcome]
 G[Available safeguards] --> Y
 Y --> Q[Questions about learning and adaptation]
 Q -.-> L
```
Conceptual illustration of possible influences, not a validated causal diagram. Arrows are hypotheses, not estimated relationships.

## Eight connected questions

| Theme | Research question | Alternative explanation or limitation |
|---|---|---|
| Behavioural dynamics | How do protective actions change, persist or recover over time? | Apparent decay may reflect changed task difficulty or exposure |
| Decision quality | What makes an action appropriate when information is incomplete? | Policy and role may change the meaning of an action |
| Trust and social influence | When do authority, relationships and peers influence verification? | Credibility and contextual relevance may explain observed differences |
| Human–control interaction | How do actions and safeguards jointly affect outcomes? | An outcome alone may conceal earlier decisions |
| Adaptation and anticipation | Can people preserve protective objectives when routines change, or recognise weaknesses before harm? | Novel task demands or available alternatives may explain performance |
| Collective resilience | How do assumptions, information and responsibilities pass between people? | Group outcomes cannot be attributed to one individual without evidence |
| Human–AI judgement | When is reliance on automated advice appropriate? | Recommendation quality, task knowledge and interface design may confound results |
| Intervention science | Which learning or environmental changes support durable improvement? | Repeated testing, selection and concurrent changes may explain apparent improvement |

## Distinguishing action and consequence

```mermaid
flowchart LR
 A[Observed human action] --> Y[Observed consequence]
 B[Available safeguards and workflow] --> Y
 C[Context and opportunity] --> A
 C --> B
 Y --> E[Interpret with uncertainty]
 A --> E
```

A protective outcome can coexist with an unsafe action. An appropriate action can coexist with a failure elsewhere in the system. I want to study these distinctions without assuming a simple deterministic mapping or claiming that observations reveal mental states.

## What evidence would change my mind?

Evidence that apparent improvement disappears on unfamiliar tasks would challenge a transfer claim. Evidence that differences disappear when opportunities and difficulty are comparable would challenge a contextual effect. If an intervention changes reporting but increases unnecessary disruption, its benefits need to be reconsidered. If predictive relationships fail in new settings, they should not be presented as generalisable. Appropriate comparison designs, uncertainty reporting, replication and ethical participant protection are necessary. Synthetic examples can clarify questions but do not establish how people behave.

## References and reading directions

See the [interdisciplinary reading register](../literature-review/socio-technical-reading-register.md) for numbered references [1–10], additional methods, emerging technologies and research limitations. See also [behavioural transfer under uncertainty](behavioural-transfer-under-uncertainty.md).

This note describes public scientific interests only. It does not disclose implementation, unpublished third-party methods, commercial plans or new participant findings.
