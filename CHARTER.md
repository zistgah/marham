# marham — مرهم بر زیستگاه

### Health informatics within the habitat

**Status: charter, assumed name.** See ASSUMPTIONS.md.

## What this is

The health-informatics layer of [[zistgah]] (زیستگاه). *مرهم بر زیستگاه* — مرهم, a salve;
بر, upon; زیستگاه, the habitat. It holds the tools that read, index,
timestamp and present health knowledge — and the rules that govern doing so to
material that belongs to other people.

## Three corpora, three different relationships

| Corpus | Ownership | What we may do |
|---|---|---|
| PaJR / user-driven healthcare case reports | **Theirs** | Index, hash, timestamp, present back. Never republish. Never mint. Minting intent is the authors' |
| Public research output of any lab, institute or researcher | **Theirs** | Same rules. A navigator, not an appropriation |
| VIKRAM EHR/EMR | **Ours** | Full stack, later |

The first row is the hard one and it is deliberately first. A tool built to be safe
on material that is not ours is automatically safe on material that is.

## Standing rules

1. **Index, do not copy.** Store the address, a hash, and derived terms. Never the prose.
2. **Screen before deriving.** Identifiers are removed while still intact, not filtered
   after tokenising, because splitting text destroys the evidence that something was
   an identifier.
3. **A proof per item, not per corpus.** A timestamp over a bundle credits nobody.
4. **Attribution or UNATTRIBUTED.** Authorship is captured or explicitly absent. It is
   never inferred.
5. **We never mint on anyone's behalf.** Proposals are prepared; the intent is theirs.
6. **No script reads or writes above its invocation directory.**

## What a timestamp does and does not do

An OpenTimestamps proof shows that specific content existed no later than a specific
moment. It does **not** prove authorship, originality or ownership, and it cannot be
transferred or sold. That is the durable half of what a token claims, and the half
that survives scrutiny. Combined with a captured author it becomes evidence of
priority attached to a person, which is the substance of credit.

© 1993–2026 Abhishek Choudhary. All rights reserved.
