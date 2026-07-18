# Definition of Shipped

**Done** means the work exists. **Shipped** means someone else can deploy it, explain it, and defend it without you in the room. Most deliverables die in the gap between those two, and almost nobody teaches the gap.

## The Problem

Every team has a definition of done. Almost none has a definition of shipped. So the report is written but nobody knows where it lives or what to do with it. The deck is finished but the sponsor who missed the meeting gets forwarded forty slides with no summary. The decision was made but six weeks later nobody can produce the record. The tool works but only its author can run it. The work was real; the handoff never happened; the value quietly evaporated.

The last 10% of any deliverable is not polish. It's the packaging that lets the work travel without its author. Skipping it doesn't save time; it converts your finished work into a future meeting.

## The Universal Kit Anatomy

Every deliverable, regardless of type, ships with seven things. The kits in this repo are this anatomy applied per type:

| # | Element | The Question It Answers |
|---|---|---|
| 1 | **The artifact itself** | Final version, with the load-bearing sentences in the owner's own words |
| 2 | **A real name** | What is this called when someone asks for it in six months? |
| 3 | **The one-line description** | What is it and who is it for, in one sentence someone else could say |
| 4 | **Deployment steps** | Exactly what to do with it: where it goes, how to run it, who receives it |
| 5 | **Owner of the next action** | A name and a date, or the deliverable is a dead end wearing a bow |
| 6 | **The honest caveat** | What it doesn't cover, what's still open, what expires. Stated by you, before someone else discovers it |
| 7 | **A date and version mark** | Deliverables get forwarded; stale forwarded versions cause real damage |

If assembling these seven feels like overhead, notice what each one replaces: a clarifying email, a re-explanation meeting, a relitigated decision, a "which version is this" thread. The kit is cheaper. It is always cheaper.

## The Kits

| Kit | Ships |
|---|---|
| [Document](kits/document.md) | Reports, one-pagers, memos |
| [Presentation](kits/presentation.md) | Decks, including the forwardable summary that travels without you presenting |
| [Decision](kits/decision.md) | The record that survives the meeting it was made in |
| [Tool or Code](kits/tool-or-code.md) | Software someone besides the author can run |
| [Repository](kits/repository.md) | Publishing work publicly: the kit this repo shipped with |
| [Workshop](kits/workshop.md) | Sessions whose outputs outlive the room |

Plus one accelerator: the [Handoff Generator prompt](prompts/handoff-generator.md), which produces a draft kit for any finished artifact you paste. It pairs with my [AI Delivery Toolkit](https://github.com/grahamdeno/ai-delivery-toolkit).

## Where This Came From

I noticed a pattern in my own working sessions: I never consider anything finished when the content is finished. The stopping point, every time, is the moment the complete package exists: the artifact plus its name, description, deployment steps, and the honest caveat. That demand repeated so consistently that it was clearly an unstated requirement. This repo states it. My own delivery-method portfolio was built with the [repository kit](kits/repository.md) applied on every publication, so the framework's worked example is the set of repositories around it.

## Attribution

Original work from enterprise and government delivery practice. No customer data or work product appears here.

---

*Maintained by [Graham DeNoyer](https://github.com/grahamdeno). Part of a set covering the full delivery path: [Delivery Planning Framework](https://github.com/grahamdeno/delivery-planning-framework) · [User Engagement Playbook](https://github.com/grahamdeno/user-engagement-playbook) · [Requirements Engineering Framework](https://github.com/grahamdeno/requirements-engineering-framework) · [Decision Communication](https://github.com/grahamdeno/decision-communication) · [AI Delivery Toolkit](https://github.com/grahamdeno/ai-delivery-toolkit).*

## License

This work is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
Share and adapt freely with attribution, for noncommercial use, under the same license.
For commercial licensing, contact me via [LinkedIn](https://www.linkedin.com/in/grahamdenoyer/).
