# reviewer-2

**The strict review you'd rather get before submission than after.**

A [Claude](https://claude.ai) skill that runs a structured review pass over life-science
manuscripts, grant proposals and project deliverables. It reports findings by severity —
Critical, Important, Minor — and changes nothing until you say which ones to fix.

Reviewer 2 is the reviewer nobody wants. Now you can be your own.

---

## What it does

- **Diagnoses before it edits.** You get a findings report, not a silently rewritten draft.
  On text that is close to submission, a wholesale rewrite destroys more than it fixes.
- **Quotes the sentence it is objecting to**, and proposes the replacement beside it.
- **Reads the funder's call documents, not just your writing.** A proposal can be well
  written, well designed, and still rejected on eligibility. Scope breaches, consortium
  rules, budget ceilings against assigned roles, missing mandatory elements and overlap
  with previously funded work are checked first, because they are decided before anyone
  reads the science.
- **Knows life-science failure modes.** Pseudoreplication and the unit of replication,
  panels treated as single endpoints, uncorrected multiplicity, effect sizes missing
  beside p-values, compositional data run through the wrong test.
- **Gets the nomenclature right.** Serovars roman and genus italic (*Salmonella*
  Typhimurium, not fully italicised). Families italicised under the prokaryote code.
  Reclassified genera flagged — *Lactobacillus* was split into 25 genera in 2020.
- **Tells you what is already right**, so you do not break it in revision.
- **Preserves your voice.** It fixes the idiom and leaves the structure. It will not
  flatten distinctive phrasing into generic academic prose.

## Install

**Claude.ai** — upload `SKILL.md` in Settings → Capabilities → Skills.

**Claude Code** — clone into your skills directory:

```bash
git clone https://github.com/<your-username>/reviewer-2.git ~/.claude/skills/reviewer-2
```

## Use

```
/reviewer-2 review this manuscript before I submit to Poultry Science
/reviewer-2 check this pre-proposal against the call documents
/reviewer-2 what would get this desk-rejected?
```

Attach a `.docx`, paste the text, or point at a file. For grant text, give it the call
documents too — or name the call and let it look them up. Without them the review is
about writing quality only, which is the most common way a review misses what matters.

## What you get back

A report in three tiers, counts stated at the top:

| Tier | Meaning |
| --- | --- |
| **Critical** | The document could be rejected, or the reader will misunderstand the science |
| **Important** | A reviewer is likely to object; fix if there is time |
| **Minor** | Wording, consistency, polish |

Then a section naming what is working. Then it stops and waits. It applies only the
changes you pick, edits files in their own format, and lists what changed.

See [`examples/`](examples/) for a worked report.

## The checklist

Seven categories, applied in order. Section G runs only on grant text and deliverables.

| | Category | Covers |
| --- | --- | --- |
| A | Structure and narrative | One central message, promise/delivery match, claim before detail, paragraph linkage, terminology drift |
| B | Prose and style | Calibrated confidence, correlation vs causation, conciseness, machine-writing tells, non-native English patterns |
| C | Evidence and statistics | Unit of replication, named tests, multiple testing, effect sizes, reproducible methods, ethics and data availability |
| D | Figures and tables | Interpretation not just reference, standalone captions, one figure one message, visual support where prose is dense |
| E | Citations and references | First-use citation, preprints checked, reference hygiene, taxonomic nomenclature |
| F | Final pass | Limitations placed strategically, targeted regex searches, abstract read last, leftovers |
| G | Funder and venue compliance | One declared topic, overlap with funded work, budget ceilings, mandatory elements, eligibility, deadlines, page limits, excluded activity |

## Scope

Built for animal science, microbiology and related life sciences. The statistics and
nomenclature checks assume that domain and are what make it worth running; a general-purpose
version would be blander. It is not for short emails, for conversational replies, or for
writing new content from nothing.

## Licence

MIT. See [`LICENSE`](LICENSE).

Portions are adapted from the *academic-writing-agents* plugin by Haiwen Huang, used under
the MIT licence — see [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).
