# UI design: the motivated element

Adopted 2026-12-14 at Eric's request, from the "LLM UI Smells" guide
(<https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb>,
public domain), restated here as house rules. It is a stated preference,
not yet something the repos were checked against: expect existing
screens to violate it, and fix those when you are in them for another
reason, not in a sweep.

Read it before building or changing anything a person sees. The
`ui-review` agent judges UI pull requests against this file.

## The rule

**Principle.** Every visual element earns its place by showing one of
three things: **state** (what is true now, what just changed),
**hierarchy** (what matters most here), or **the next action**. An
element that shows none of them is noise, however modern it looks. The
test is a question, asked of each border, colour, badge, animation and
sentence: *what does the person using this learn from it?* "It looked
plain without it" is the failing answer.

A model left to itself drifts to the average of every template it has
seen, pads a screen it does not understand with enthusiasm, and writes
its own instructions onto the page. The smells below are what that
looks like. Knowing them is the Practice (2026-12); the rule above is
what survives when the fashions change.

## The smells

1. **Eyebrows and tactical furniture.** Small uppercase or monospace
   labels, section numbers, slashes and status strings stamped above
   headings to look technical. If the heading says what the section
   is, the eyebrow goes. Monospace is for things that are code, output
   or identifiers.
2. **Context leaking into copy.** The page explaining its own build,
   architecture or brief: "processed locally in your browser", "real
   data, no mocks", a tagline lifted from the request. Also the
   system's view standing in for the person's: "not processed yet", or
   a stored field name turned into a button label. Read every string
   as the user: do they need it to do their task?
3. **Fake telemetry.** Status pills and pulsing dots for states that
   are normal and permanent: Active, Live, Synced, Verified. A badge
   marks an exception (disconnected, failed, 3 left to sync). Motion
   means something is in flight right now, and stops when it lands.
4. **The default palette.** Unprompted indigo or violet primaries,
   diagonal gradients, blurred colour blobs. Use the project's tokens.
   Where there are none: neutrals with real contrast and one accent
   chosen for this product. A flat colour beats a gradient unless the
   gradient encodes something.
5. **Cards all the way down.** A border, radius and shadow around
   every group, cards inside cards, a grid of identical tiles, tabs or
   pills notched into a card's edge. Structure comes from spacing,
   type scale and the occasional rule. The primary thing on a screen
   is visibly bigger than the secondary things.
6. **Emoji and decorative icons.** No emoji in headings, controls or
   navigation. An icon appears where it makes a control faster to
   find, from the one icon set the project already uses.
7. **Performing instead of saying.** Marketing verbs (elevate,
   unlock, supercharge, seamless), slogans on a login screen, "it's
   not just X, it's Y", a greeting with nothing to tell. Also: a hint
   that repeats the button beside it, and a disabled button whose
   label is an instruction. Name the thing and the action in plain
   words; if the label needs a sentence to explain it, fix the label.
8. **The tasteful over-correction.** Escaping all of the above into
   the other average: cream paper background, an editorial serif
   paired with a monospace, terracotta or sage accents. That is as
   unmotivated as the purple gradient. The look follows from the
   product and the people using it, and from the design direction the
   repo has written down, not from avoiding a list.

## Before you call a screen done

| Ask | Passes when |
| --- | --- |
| Motivation | Each animation, gradient, border and shadow shows state or hierarchy, and you can say which. |
| Labels | No decorative eyebrows; monospace only on code, output and ids. |
| Status | Badges appear only for states that are not the default; nothing animates at rest. |
| Leakage | Every string is about the user's task, in the user's terms. |
| Voice | Plain nouns and verbs. No slogans, no hint repeating its control. |
| Containers | Spacing and type carry the layout; few bordered boxes; one clear primary area. |
| Icons | No emoji in UI; icons from the project's set, each with a job. |
| Direction | It looks like this product, per the repo's design docs, not like either cliche. |

Restraint is not sparseness. A working screen can be dense, with
several controls on every row, as long as each has a job and the
primary one is evident. A state the person is waiting on or blocked
by deserves a plain sentence in their terms; that is state, not
leakage.

Where the repo has design documents or tokens (a themes doc, a
decided palette), they outrank this file's examples. The rule still
applies to what they leave open.

Accessibility is separate and is a gate: see [frontend.md](frontend.md).
