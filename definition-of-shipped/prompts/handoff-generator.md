# Prompt: Handoff Generator

Paste any finished artifact and receive a draft of its completion kit. This is the accelerator for the whole framework: the seven-element anatomy, produced in one pass, ready for your edit. It follows the briefing discipline from my [AI Delivery Toolkit](https://github.com/grahamdeno/ai-delivery-toolkit); the AI drafts the kit, you own what ships.

## The Prompt

```
You will generate the shipping kit for a finished deliverable. The kit is what
lets this work travel without its author. Do not revise the artifact itself;
package it.

ARTIFACT TYPE: [document / presentation / decision / tool / repository / workshop output]
AUDIENCE IT SHIPS TO: [who receives it, their seniority, what they care about]
WHAT HAPPENS NEXT: [the action or decision this deliverable is supposed to cause]

ARTIFACT:
[paste it, or paste the summary if it's large]

PRODUCE, IN THIS ORDER:

1. NAME — a filename or title that survives search six months from now.
2. ONE-LINE DESCRIPTION — what this is and who it's for, in a sentence someone
   else could say verbatim.
3. TRANSMITTAL DRAFT — the short message that carries it: what's attached, the
   one takeaway, the explicit ask, the date needed.
4. DEPLOYMENT STEPS — where it goes, who receives it, in what order, and the
   location of record.
5. NEXT-ACTION LINE — the owner and date this package should name. If the
   artifact doesn't imply one, say so; that's a finding, not a blank to fill.
6. THE HONEST CAVEAT — what this doesn't cover, what it assumes, what makes it
   stale. Find the caveat the author would rather not write; that's the one
   that matters.
7. GAPS — anything the artifact needs before it can ship that you cannot
   generate: a missing decision, an unverified figure, an unnamed owner.

RULES:
- The caveat and the gaps are your most important products. A kit with no
  caveats means you weren't looking.
- Match the transmittal's register to the stated audience.
- Flag anything in the artifact that looks like sensitive or internal material
  a wider distribution shouldn't see.
```

## Usage Notes

- **Run it when you believe you're done.** That's precisely the moment the last 10% gets skipped, because done feels finished. The prompt is a forcing function positioned at the exact point of failure.
- **Item 7 is a quiet quality review.** Asking what's missing before shipping regularly surfaces problems in the artifact itself, at the last cheap moment to fix them.
- **You rewrite the load-bearing lines.** The one-line description and the ask leave in your words, not the draft's. The kit ships under your name; the AI just made sure nothing was forgotten.
