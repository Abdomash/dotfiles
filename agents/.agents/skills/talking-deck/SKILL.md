---
name: talking-deck
description: How to structure, pitch and polish a talk deck (a presentation for a talk, defense, demo or seminar), from the outline to the final PDF. Use when the user asks for slides, a deck or a presentation about a project, paper or study.
---

# Talking deck

These are defaults from decks the user liked after several rounds of feedback. Use judgment where a
project doesn't fit them, and say when you depart. Read the sources (paper, repo, data, notes) before
planning anything.

## Start with the argument, not the slides

- Write the talk's spine first: the problem, why current approaches fall short, what the work
  contributes, how it works, what it found, and what it means. Show the outline before building,
  because fixing structure in finished slides costs far more.
- State the main contribution early and concretely. A comparison with prior work does this well:
  columns with plain names an outsider understands, ticks or dashes, and the project's own row last.
- Describe the status quo realistically. If people work around the problem today, say what the
  workaround is and why it falls short (it may mitigate without fixing), so the gap is believable.

## Structure it like a consulting deck

- Announce the parts, then go through them in that order: "we look at three things: X, Y and Z",
  then X, then Y, then Z. Number them, and keep the numbers the same everywhere they appear, so the
  audience can hold the shape of the talk.
- Put a divider slide before each section, showing the agenda with the finished, current and upcoming
  parts. A small tracker on each content slide does the same job between dividers.
- Give each research question one findings slide, in the order the questions were asked.
- Put a demo or a link to the real tool where it explains the system, not as a separate act. A live
  link to the actual product beats a redrawn imitation of it, and shows off work the user cares about.

## Pitch the content at the right level

- One idea per slide. First drafts almost always carry too much. Move detail into speaker notes
  rather than shrinking it onto the slide.
- Titles are short and still say something. "Talking agents outperform silent ones" works.
  "Results" is too vague, and a title that holds the whole slide's content is too long. On findings
  slides, the title states the claim.
- Don't hide the insight. The main point goes in a highlighted takeaway in the slide body, numbered
  if there are several. A caveat or exception is shown at full size, not in small print at the bottom.
- Every item explains itself. Avoid subtext, secondary labels and captions that only exist because
  the item isn't clear on its own. If something needs a sub-label, rename it instead.
- Gloss jargon, acronyms and organization names the first time they appear, or leave them out. Name
  experimental conditions so that someone who missed the setup slide understands them ("one AI per
  company, no messages", not "B" or "one each, silent").
- Show numbers as charts (bars to compare, lines for trends), with values labelled on the data. Keep
  labels for the same thing identical across slides.
- Check every number against the source. If a figure is uncertain or incomplete, say so on the slide
  ("$121+") and explain why in the notes.
- Make the closing slides specific:
  - Advice is actionable and backed by a number from the work ("invest in X, because Y took twice as
    long"), not generic ("consider X").
  - Limits are real limits of the evidence, not design choices.
  - Next steps are research directions worth doing, not housekeeping.

## Every animation needs a reason

- Animate only what helps the argument: revealing a step, drawing a trend, showing a cause and its
  effect. Decoration distracts.
- Things being compared appear together, not one bar per click.
- A sequence that tells one story (fault, alarm, fix, recovery) plays by itself, so the presenter
  isn't clicking through every beat.
- Effects play once per slide. A counter shouldn't replay on every click.
- Avoid interactive toggles and simulations during the talk. They confuse more than they show.
- Animation never moves the layout. A highlighted item changes colour, not size or weight.

## Polish

- Follow the project's design system if it has one (colours, type, chart style, logo). Otherwise pick
  a calm, consistent look and keep to it.
- The project's name and logo are prominent on the title and closing slides. Links there are text the
  audience can read and copy, and also clickable.
- Recurring elements (trackers, numbered badges, footers) sit in exactly the same place on every
  slide, with numbers centred in their badges. Measure positions rather than eyeballing them, because
  small shifts between slides are what the user notices first.
- Speaker notes carry what the slides leave out: exact statistics, methods, edge cases and what to say
  at each click.

## Process

- Estimate the deck's size before building and say which parts are optional.
- Keep the first draft lean. Adding detail on request is easier than cutting it.
- After each round, step through every slide and every click. Take screenshots, check for console
  errors and overlapping elements, and look at them yourself before handing anything over.
- Deliver a self-contained file that works offline, plus a PDF.
- When the user gives feedback on one instance, fix the cause everywhere. If one title was vague,
  check them all.
