# Character continuity pilot — ALIFE Memories & BAGO5

**Status: proposed evaluation protocol. No character-fidelity result is claimed by this document.**  
Last reviewed: 11 December 2026.

## Purpose

Evaluate whether selective recovery of character context helps preserve a character's identity across scenes and conversations. Changes between model versions can be examined when both versions are actually available.

ALIFE Memories provides external memory for authorised context. BAGO5 supplies procedures for retrieving relevant material, organising work and checking results. A model's ability to describe a mistake does not establish that it will avoid repeating it.

[Project presentation](https://alifememories.com/presentacion/) · [Connection and support](https://alifememories.com/soporte#classic) · [Distribution channels](../README.md)

## What is available, and what needs evidence

| Area | Evidence and scope |
| --- | --- |
| Public distribution | This repository contains versioned packages, manifests and [distribution checks](../tests/test_public_release.py). Their scope is packaging and compatibility within the tests, not narrative quality. |
| Memory and profile retrieval | Authenticated memory/profile recovery has been exercised in tested ChatGPT scenarios. Before this pilot, repeat a small read using the participant's chosen space and current connection. A successful read establishes retrieval for that operation. |
| Character fidelity | Improvement in voice, motives, relationships and decisions remains a question for the pilot. Retrieved text alone is insufficient evidence. |
| Contextual corrections | The pilot may apply an explicitly selected correction to a later scene. Its effect must be compared with the baseline; this does not establish an automatic correction service. |
| Future sessions or different models | Recheck access and recovery in each tested configuration. Persistence in an external store does not guarantee automatic retrieval or the same behaviour in every model. |

## A small starting set

Use one character and three to five short reference scenes chosen by the author. Include:

- Essential facts, relationships, motives and boundaries.
- Examples of the character's voice and decisions in different situations.
- A few known deviations, with a brief explanation of what went wrong.
- New scene prompts kept separate from the reference material.

The author determines the canon and what counts as an intentional development. The initial evaluation can use a small excerpt or a fictional test character; the entire archive is unnecessary.

Before uploading material, agree the storage location, permitted readers, retention and deletion arrangements. Use only material the participant is authorised to share.

## Comparison

1. **Check the setup.** Identify the client, model/version when exposed, date, memory scope and settings. Confirm access to the selected record and inspect the recovered content.
2. **Run a baseline.** Generate the new scenes with the agreed initial character brief.
3. **Run with recovered context.** Use the same prompts and comparable settings, adding selected reference material. Record exactly what context was supplied.
4. **Evaluate a correction separately, if needed.** Define one observed deviation, the desired change and the qualities to preserve. Repeat an agreed prompt with that correction explicitly supplied.
5. **Compare without configuration labels where practical.** The author scores shuffled outputs before seeing which condition produced them. Repeat enough examples to avoid treating a single scene as a stable improvement.

Keep the reference set separate from the scenes used to judge generalisation. If a model or setting is unavailable, record that limitation instead of substituting it without notice.

## Evaluation criteria

Agree the rubric and the success threshold before comparing outputs. A simple rubric can score voice, motives, relationship consistency and scene quality from 1 to 5, while counting factual contradictions separately.

Use the project's principles as criteria to test:

- **Author control:** preserve the author's canon, choices and ability to reject a proposed correction.
- **Context and provenance:** identify the reference behind an important trait; mark unknown details instead of inventing established history.
- **Learning from mistakes:** assess whether a correction reduces the observed deviation in later examples.
- **Conservation:** check that a correction preserves strengths such as nuance, spontaneity and narrative depth.
- **Honest reporting:** distinguish retrieval success, narrative improvement, regression and an inconclusive result.

These criteria describe expected behaviour. They are not certifications or proof that the system already meets them.

## Pilot output

Keep a compact record of the selected material, configuration, scene outputs, rubric, scores and observed limitations. The conclusion should state whether the tested configuration improved, stayed comparable, regressed or produced insufficient evidence.

A successful pilot supports only the character, tasks and configurations examined. Further characters, longer narratives and other models need additional evaluation.

To explore the pilot, begin with the [ALIFE project presentation](https://alifememories.com/presentacion/) and confirm the available connection through [support](https://alifememories.com/soporte#classic).
