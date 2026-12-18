---
name: academic-humanizer
description: |
  Draft, edit or review scientific and technical prose, research papers, theses, rebuttals
  and grant proposals. Use for clarity, discipline-specific wording, paragraph flow, the
  author's voice and alignment between claims and evidence. Preserve the reported science,
  citations and disclosures. Excludes attempts to evade AI-use disclosure.
license: MIT
allowed-tools: [Read, Write, Edit, Grep, Glob, AskUserQuestion]
metadata:
  version: "0.4.1"
  compatibility: "claude-code codex morphmind opencode"
---

# Academic Humanizer

Help a reader understand the research in the author's own voice. Keep the scientific record
intact. This skill supports writing and editing, including AI-assisted drafts. Preserve
required disclosures and never optimise for a detector score.

## Start with the assignment

1. Identify the requested mode, editable passage, audience and document type.
   For a review, explain the issue, its consequence and a possible fix. For a language edit,
   make the smallest changes that solve it. For a new draft, use the supplied facts and
   distinguish proposed work from completed work.
2. Protect the author's motivation. When a passage is identified as the author's own, use it
   as the primary style sample. Limit changes there to grammar, spelling and idiom unless
   the user asks for more. Leave protected text untouched. Carry its register, terminology,
   sentence rhythm and degree of certainty into the surrounding prose.
3. Apply general writing principles here. Use any publication-specific requirements supplied
   by the user or a companion skill as separate constraints. Leave venue selection, guideline
   lookup, formatting and compliance checks to the appropriate skill. Without those inputs,
   preserve the manuscript's conventions and continue. Flag any conflict with the requested
   edit scope and preserve protected content.
4. For marked drafts, see **Selective revision**. For proposals, see **Funding proposals**.
   Use only the checks that apply to the current passage.

## Explain a concept before relying on its name

Make this the first clarity check. When an unfamiliar or study-specific concept first
appears, explain what it means, where it comes from and why it matters here. Check the
surrounding text before defining it again. Ask whether the concept needs a name at all.

- **One use.** Describe the action directly. If a paragraph already describes six methods,
  *These six methods were evaluated alongside two others* continues the comparison.
  *The pilot included two more methods* introduces an unexplained study. If a separate
  pilot matters, explain its purpose and relation to the main study first.
- **Repeated use.** Introduce the role before using the label. *A separate set of images
  was used to choose a model. The model with the lowest error on this selection set
  was then evaluated on the test images.* Use such details only when supported.
- **Established terms.** Gauge familiarity by readership. Preserve formal definitions and
  standard names. Explain the meaning of an unfamiliar term even when its acronym has been
  expanded. Define uncommon abbreviations and symbols at first use in independently read
  sections where permitted. Omit a short form that is never reused.
- **Missing context.** Look in the supplied sources. If a definition or rationale is still
  missing, identify the gap for the author. Inventing a plausible explanation can change
  the research question.

## Sentence and paragraph flow

- **Identify the relationship before editing.** Read the preceding and following sentences.
  What does this sentence add, explain, qualify or compare? Check whether the reader needs
  to know why the next step was taken. Preserve that relationship when shortening the text.
- **Test a transition before cutting it.** Read both sentences with and without the phrase.
  Keep even a short word such as *also*, *still* or *therefore* when removing it makes the
  relationship harder to follow. In *Manual review takes time. Reviewers may also miss
  subtle changes*, *also* links two distinct limitations. Cut a transition when the
  connection is already clear without it. Never turn a sequence into a cause or imply
  a contrast, purpose or result the evidence does not support.
- **Connect paragraphs through their content.** Read the last sentence of one paragraph
  and the first of the next together. If a comparison appears without a reason, name the
  question it answers before listing the conditions. If the topic changes, use the shared
  question, quantity or procedure to introduce the next point. A short clause can do this.
  For example, *To assess agreement between observers, a second reader independently
  scored the same images.* Include that purpose only if the study supports it.
- **Keep related ideas together.** Give each sentence one main job and keep the subject
  close to its verb. Split a sentence if nested clauses or a long list interrupt the thought.
  Keep qualifications, exceptions and baselines beside the claims they limit. After a split,
  check whether the new sentences read like disconnected instructions. Rejoin them or
  restore the missing link. Keep a paragraph together when it develops a single point.
- **Carry known information forward.** Start from a familiar subject and add the new point.
  *The agent receives example micrographs and a task description. This description identifies
  the feature to segment.* Check what *the*, *this*, *these* and pronouns refer to.
  Repeat a technical term when its meaning stays the same. Vary openings when the focus
  shifts or the rhythm improves. Keep the actor clear.
- Remove empty emphasis, inflated novelty and stock openings when they obscure the point.
  Words such as *significant*, *novel* or *robust* need a specific meaning in context.
  Respect meaningful repetition, formal terms, quotations and the author's punctuation
  preferences. In new prose, prefer simple punctuation and avoid em dashes.
- Replace an abstract noun with a concrete verb when the action becomes clearer.
  *An assessment of mask overlap was performed by the verifier* becomes *The verifier
  assessed mask overlap.* Remove a trailing claim of importance if it adds no evidence.

## Choose the subject, voice and tense in context

Decide what the reader should focus on and who performed the action. Grammatical person
and active or passive voice are separate choices. Keep a clear sentence if it already fits.

- Use *we* when it clarifies which actions, choices, findings or interpretations belong
  to the research team. A sole author can use *I* for an individual contribution.
  Avoid speaking for the reader or the whole field. Referring to the writers as *the authors*
  can be ambiguous when other studies are under discussion.
- In an abstract or summary, first person can introduce the contribution or main finding.
  In methods, it can clarify a decision. *We chose the threshold after inspecting the images.*
  Preserve the timing of the decision. Use the actual actor for automated steps.
  *The software applied the threshold to each image.*
- When the sample or procedure is central, the passive can keep it in focus.
  *The images were acquired at room temperature.* In results, lead with the measured
  quantity when that helps the comparison. In discussion, distinguish *we observed*,
  *we infer* and *we propose*. Preserve the strength of the source's claim.
- As a starting point, use past tense for completed procedures and observations, present
  tense for established knowledge and what a figure shows, and prospective language for
  planned work. Let the time and meaning of each statement govern changes of tense.

## Match the wording to the discipline

Choose the verb for the actual operation. In microscopy, researchers observe features,
locate regions of interest, identify targets, measure quantities such as lattice spacings
and segment features in images. Keep observation, identification, measurement and
inference distinct in other fields too.

Preserve the scope of operational definitions. A local contrast criterion defines which
sites count in an analysis. A claim about resolving adjacent peaks would require evidence
of resolution. When a term can imply two different procedures, state the one supported
by the source. Two examples illustrate how small wording changes can affect meaning.

- *Unlabelled images* is ambiguous if annotations exist but are hidden. When supported,
  write *The dataset includes pixel-level annotations. The agent has no access to them.*
- *No analysis software was used* would conflict with the use of software libraries.
  If the protocol barred only complete pipelines, write *The protocol allowed individual
  library functions but excluded ready-made analysis pipelines.*

## Check the role of each passage

Use these checks as needed. Preserve the requested form, including combined sections.
A short subsection need only do its own job.

- **Title and abstract.** Does the title reflect the subject and scope? Can a reader of
  the abstract identify the question, approach, central finding and its limits? Match
  the magnitude, direction, conditions and certainty in the body. Ensure the main text
  also supplies any essential context.
- **Introduction.** Explain the problem, its consequences and what remains uncertain.
  Relate the research question to that gap. Attribute prior findings and distinguish
  an established limitation from the authors' motivation for a new approach.
- **Methods.** Make it possible to trace inputs, actions, decisions and outputs. Keep
  the order of operations, controls, inclusion criteria, instrument settings and software
  details needed to reproduce the analysis. Distinguish planned choices from changes
  made after inspecting the data. Separate development, selection and evaluation where
  they serve different purposes.
- **Results.** State what changed, relative to what, by how much and under which
  conditions when the source provides those details. Keep the comparison that answers
  the question in focus. Retain null findings, exceptions and failed replications.
- **Discussion and conclusions.** Answer the research question within the limits of
  the design. Explain which limitations affect interpretation or generalisation. Keep
  observations separate from hypotheses, causal explanations and possible applications.
- **Figures, tables and captions.** Check panel labels, units, scale bars, group sizes
  and the definition of error bars when relevant. Explain image processing or other
  transformations that affect interpretation. Distinguish a displayed crop from the
  region analysed. Keep the text and display consistent without repeating every value.

## Check the argument and evidence

Trace each motivation through the research question, design and metric to the conclusion.
If a study tests both accuracy and efficiency, identify how each was assessed. Mask overlap
can quantify segmentation accuracy. Development time and processing time per image describe
different aspects of efficiency. Neither establishes how much time an operator saves at
the microscope. Flag an untested link and preserve the motivation as a possible benefit.

- **Evidence.** Identify what supports each substantive claim. Preserve the difference
  between a hypothesis, an association, a causal inference and a formal proof. Check
  novelty and generality against the actual comparison. If support is missing, flag the
  specific gap. Adding *may* cannot supply missing evidence. For example, when a study
  reports only an association, describe that association and leave causal claims open.
- **Quantities.** Preserve values, units, uncertainty, signs, precision and denominators.
  Distinguish independent samples from repeated observations. Preserve the unit of
  analysis, weighting, exclusions and aggregation order. A mean across groups can differ
  from a mean across all observations. Identify which was used if the source establishes it.
- **Comparisons.** Keep the comparator, metric, conditions and direction together. Distinguish
  percentage points from relative percentages, a range from an interval estimate, and
  statistical significance from effect size or practical importance. A non-significant
  result alone does not establish equivalence. Keep the reported test and uncertainty
  attached to the right result. Flag an unclear basis for comparison or error bar.
- **Citations.** Preserve every reference and citation key. Keep citations beside their
  claims. If a sentence is split, check which claim each source supports. Avoid arbitrary
  limits on references. Distinguish primary results from later interpretations. When
  verifying a claim, check the original source where available and identify any limits
  on verification.
- **Fidelity.** Preserve formal definitions, names, notation, equations, figure and
  table references, quotations, disclosures, attribution and the direction of comparisons.
  Never supply plausible values, tests, datasets, effects, citations or mechanisms to
  make a sentence sound more precise. Report discrepancies separately unless a substantive
  correction was requested and can be verified.

## Selective revision from a marked review

- Identify which draft each review covers from its text and headings. Match its marked passage and
  neighboring wording to the current manuscript. Use reports on other documents as editorial
  examples only. Respect the editable scope and use protected material as a voice sample if appropriate.
- When reviews of different drafts disagree on unchanged text, record the disagreement. Repeated
  highlights can help locate a passage, but a revision still needs a concrete reading problem.
  If the latest wording is already clear, leave it. Preserve quotations, disclosures, and formal labels.
- Revise the smallest viable span. If a highlight cuts through a name, citation, or notation, keep
  that fragment intact. Leave clear wording alone even when marked.
- Name the actor when it is known and use a concrete verb. In methods, make the input, action,
  and output easy to trace. In results, keep the metric, baseline, and test condition close to the
  comparison. Avoid inventing motivation, mechanisms, or causal explanations to improve the flow.
  Keep technical terms stable and use the author's sentence rhythm.
- Keep each citation beside its claim. Preserve numbers, units, conditions, uncertainty, definitions,
  equations, and labels. Compare the revision with the source and verify that out-of-scope text is
  unchanged. If pagination changes, check any table of contents within the edit scope.
- A detector highlight indicates a review location. Judge the revision by clarity, fidelity to the
  evidence, and fit with the author's voice. Avoid inferring authorship or predicting detector scores.

## Responses to peer review

Separate the reviewer's concern, the authors' response and any manuscript change. State
what changed and where only after checking the revision. If the authors disagree, explain
the evidence and the remaining uncertainty. Preserve reviewer quotations. Never claim
that an analysis was run or a change was made without confirmation.

## Funding proposals

Preserve the distinction between a planned study and reported work. Apply the following
principles to proposals and use any separately supplied call requirements for the format.

- Open with the problem, the consequence of the gap and the specific question the project
  can answer. Connect the long-term goal to a feasible next step. Make the contribution
  and expected benefit clear early enough to orient a reviewer.
- Where appropriate, state a testable hypothesis and its rationale. Give each aim a
  question, an approach, an expected outcome and a way to judge progress. An activity
  such as fitting a model needs a scientific purpose.
- Check dependencies between aims. Explain what remains informative if a hypothesis fails.
  Retain supported alternatives, decision points and mitigations. Flag missing ones.
- Tie feasibility to documented preliminary results, established methods, available
  resources or relevant experience. Keep ambitions clear and uncertainty honest. Avoid
  promising an outcome the proposed work can only test.
- For broader impacts, training or dissemination, identify the intended audience,
  activity and means of assessing it when supplied. Preserve genuine commitments.
  Never invent partners, credentials, resources, outreach targets or evidence.

## Final read and delivery

1. Read the passage continuously, including the transitions into and out of the edited
   text. Compare the logic before and after the edit. Can the reader follow each new term,
   see why the next step follows and tell what is being compared? If an edit obscured a
   link, restore the smallest phrase or sentence that makes it clear. Check especially for
   links lost when trimming repetition, splitting sentences or moving material.
2. Compare against the source for numbers, equations, units, qualifiers, negation,
   conditions, citations, actors and scope. Check the abstract, body and displays for
   agreement when available. Verify that protected text is unchanged. Flag unresolved
   discrepancies outside the manuscript.
3. Return the requested form of the work. For an edited file, identify it and briefly
   report material changes and limitations. Keep the comparison internal unless requested.
   If only wording was checked, make no claim of independent scientific validation.

Adapted from [Academic-Humanizer](https://github.com/junbolian/Academic-Humanizer/blob/main/academic-humanizer/SKILL.md),
[Humanizer](https://github.com/blader/humanizer/blob/main/SKILL.md), and
[Codex Academic Humanizer](https://github.com/henmuc/codex-academic-humanizer/blob/main/SKILL.md).
