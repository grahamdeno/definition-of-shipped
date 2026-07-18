# Kit: Shipping a Tool or Code

Working software that only its author can run is a demo, not a deliverable. This kit is the difference: the packaging that lets someone else run it, trust it, and change it after you've moved on. It applies equally to a production service, a prototype, and a single-file utility built in an afternoon.

## The Checklist

- [ ] **It runs from the instructions alone.** The run steps, executed on a machine that isn't yours, by hands that aren't yours. Every "oh, you also need..." discovered in that test goes into the instructions, not into folklore.
- [ ] **A README that answers, in order:** what this is (one line), why it exists (the problem, not the feature list), how to run it, and how to get your data in and out. Length proportional to the tool; even a one-file utility gets the four answers.
- [ ] **Provenance stated:** what it was built with, including AI assistance, honestly. "AI-assisted build, human-directed" is a fine sentence; discovering undisclosed provenance later is not.
- [ ] **The data path documented.** Where state lives (browser storage, a file, a service), how to export it, and what the migration path is when the prototype earns a real backend. A tool that traps its data didn't ship; it took hostages.
- [ ] **The honest caveat:** what it doesn't handle, where it will break, what's demo-grade versus trustworthy. Comment the known weak spots in the code itself, where the next maintainer will actually look.
- [ ] **Sanitization verified** if the tool or its sample data grew up near real work: no customer names, program identifiers, live figures, or credentials. Scripted scan beats eyeball scan.
- [ ] **A live or runnable demo** where the platform allows it. "Click here" converts ten minutes of imagination into ten seconds of experience.
- [ ] **Version marked and the next owner named**, even when the next owner is future-you. Especially then.

## The Test

Send the link or the file to a colleague with only the words "have a look." If they're using it inside five minutes without messaging you, it shipped. Every question they ask is a missing line in the README, so treat their questions as the punch list, not as support requests.
