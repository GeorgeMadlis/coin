# Research Protocol - Worldview Differences

**Slug**: worldview-differences
**Started**: 2026-12-14
**Status**: draft. Human review pending.
**Source**: `Worldview_Differences.pdf`, 12-page edition, SHA-256
`379a722584019f04ffe40beda3a4ee0d7ca53dd8b346e019e0bf6e1d748b74e5`

Workflow: manual research mode. No COIN pipeline steps were rerun, no API keys were used and the
COIN application was not changed.

---

## Scope

The inquiry examines one question. How much of an observed difference between two worldviews
reflects different knowledge, values and causal beliefs, and how much reflects the abstraction
levels and conceptual relationships through which those worldviews are communicated and
reconstructed?

In scope:

1. The PDF's distinctions between actual, expressed and perceived differences and reconstruction
   error.
2. The three mismatch types: level, branch and dimension.
3. The conceptual-graph model, the five worldview components and the encoding and reconstruction
   equations.
4. Hypotheses H1 (amplification), H2 (concealment), H3 (reinforcement) and the hourglass
   hypothesis.
5. The proposed six-condition experiment, its outcome measures and RQ1 to RQ3.
6. The five recordings in Appendix A and the nine publications in Appendix B, at the level of
   detail the public pages use them.
7. The connection to the site's Estonian forestry example and the earlier inquiry on compression
   of research records.

Out of scope:

1. Judging which political position in any recording is correct.
2. Attributing motives, hidden beliefs or bad faith to any named speaker.
3. Estimating, from this material, how large a share of real-world disagreement is due to
   miscommunication.
4. A general literature review of polarisation research.

## Selection limits

- The recordings are the five chosen in the PDF. The PDF itself describes them as a small
  sample selected by availability. It includes no comparable liberal in-group dialogue. T4 is an
  English public lecture, unlike the four Estonian conversations.
- The publications are the nine DOI references in Appendix B plus two climate background links.
  No further literature was added to the public pages, so that the pages remain answerable to the
  source. Adjacent literature the review might add is listed as an open item in
  [critical-overview.md](critical-overview.md).
- The forestry figures are imported from the earlier COIN record
  [evidence-first-consensus-later](../evidence-first-consensus-later/claims.md). They were not
  re-checked for this inquiry.

## Source-check procedure

1. **Edition check.** Hash the PDF. Count pages, figures and appendices. Extract every link
   annotation. Compare the PDF text with the Markdown reading copy word by word. Render the figure
   pages and compare them with the supplied PNG reproductions.
2. **Publication metadata.** Resolve each DOI through Crossref. Cross-check volume, issue and pages
   with OpenAlex and, where indexed, Europe PMC.
3. **Publication content.** Read the published abstract for each item that has one. Read the
   full text where it is openly licensed and the public pages rely on a specific finding.
4. **Recording metadata.** Confirm title, channel, upload date and duration on the YouTube watch
   page and the oEmbed endpoint.
5. **Recording content.** Read YouTube's automatic captions from five seconds before to sixty
   seconds after each of the fifteen timestamps. Record whether the PDF's paraphrase is consistent
   with them. Do not quote captions on the public pages.
6. **Reachability.** Request each external URL once and record the HTTP status separately from
   the content checks.
7. **Record what was not done.** Mark every claim with the highest level of check actually
   performed. Never upgrade a caption check to an audio review.

## Proposed tests

These are tests the PDF proposes, or that follow from it. None has been run.

| Test | What would support the hypothesis | What would weaken it |
| --- | --- | --- |
| H1 amplification | Cross-group pairs overestimate their differences relative to private self-reports, and the overestimate shrinks after semantic, abstraction or structural alignment. | Reconstruction is as accurate across groups as within them, or alignment leaves cross-group perceived distance unchanged. |
| H2 concealment | Within-group pairs discover larger differences after alignment, with accuracy of mutual accounts improving. | Within-group pairs remain close after alignment, or perceived distance rises only because positions moved. |
| H3 reinforcement | In panel data, exposure to group-specific associations precedes later belief change, after controlling for prior beliefs and selective exposure. | Belief change precedes the new associations, or the association disappears once selection into sources is modelled. |
| Hourglass | Agreement is high on stated goals and on observations, and lower on causal links and interpretations, even after both people apply their terms to the same concrete cases. | The pattern disappears once abstract goals are made concrete, which would suggest semantic compression rather than shared goals. |
| Clarification vs persuasion | Accuracy of each person's account of the other improves while policy preferences stay fixed. | Perceived distance falls only when preferences converge. |
| Coding validity | An automated coder agrees with independent human coders on a separate sample, reported per dimension. | Agreement is low on level, branch or dimension, or bad-faith accusations are coded only when they follow mismatches. |

## Public article alignment

Before publication, confirm that both languages:

1. State that the recordings are a small convenience sample and that T4 is a separate English
   lecture.
2. Describe T1 without attributing hidden disagreement or motives. The speakers may broadly agree.
3. Distinguish the T2 excerpt from the full ERR debate.
4. Present H1, H2, H3 and the hourglass as testable proposals, not findings.
5. Describe 80 to 36 as a 44-point, 55% fall in perceived disagreement and state that the
   percentage is not a causal estimate of miscommunication.
6. Report the Fernbach result together with the Crawford and Ruscio replications.
7. Keep the research-trail links pointing to this folder, `claims.md` and `critical-overview.md`.

---

*Last updated: 14 December 2026*
