---
name: explain-in-layers
description: Explain how something works by showing it, moving from the big picture down to the concrete detail (code, data, config or text) and guiding the reader through each step. Use when the user asks to visualize, explain or walk through a system, component, codebase, flow, concept, issue or change, especially "high level and low level", "how it's connected", or "show me the issue and the fix".
---

# Explain in layers

These are defaults, not rules. They describe what makes this kind of explanation
land, so adapt them to the topic, the codebase and the question.

The reader wants to understand something fast and trust what they see. So show
the thing at a few zoom levels, from where it sits down to the real lines that
matter, and lead them from each level to the next. A diagram without the detail
feels vague. A detail without the diagram feels lost. Together they build a
mental model the reader can check.

## Start from the answer

Open with a short paragraph that answers the whole question: what the thing is,
how it works in one breath, and where the interesting part is. Everything after
it is evidence, so a reader who stops there still leaves with the point.

## Zoom in, one level at a time

Pick the levels the topic needs. A typical descent:

- **Where it sits.** What it talks to, what goes in, what comes out. This sets
  the boundary before any internals.
- **What it's made of.** The main parts and how they connect, grouped so the
  structure is visible, such as layers, stages or owners.
- **One real path through it.** Trace a single representative case end to end,
  such as a request, a record or an event, using the real names. One path
  explains more than a list of all of them.
- **The concrete detail.** The lowest level that carries the point: actual code
  lines, a diff, a config block, data rows, an equation or a quoted passage.
  Trim it to the lines that matter and say where it comes from.
- **The point of the request.** If the question is about an issue or a change,
  end there. Show the problem where it lives, then the change and what it now
  prevents or allows.

Skip a level that adds nothing, and add one where the topic needs it. The order
matters more than the count: each level should make the next one easy to read.

## Guide the reader between levels

- Give each section one or two lead sentences that state its point, then the
  visual. The words say only what the visual can't.
- Link each level to the last. Point out where something from the previous view
  shows up again, so the reader keeps their place while zooming in.
- Name things the same way at every level, using the source's own names. Keep
  one visual vocabulary throughout: the same color or shape means the same kind
  of thing in every diagram, with a legend when it helps.
- After the visual, say what it simplifies or leaves out, and what version or
  source it reflects. Don't repeat what it already shows.

## Ground it in the real thing

Read the source before drawing it. Trace the real flow, take the real names,
and measure the numbers you state, such as counts, sizes or how many places
use something. An explanation the reader can check against the code earns more
trust than a polished one they can't. If something is inferred rather than
checked, say so.

## Make the visuals readable

- Keep diagrams simple: one label per element, no sub-labels or secondary
  titles. If a diagram seems to need them, change the layout or split it.
- Prefer a picture that shows the real structure, such as connections, order or
  before and after, over boxes that only restate the text.
- Show code and other detail as real excerpts, with before and after when
  something changed, marked so the difference stands out.
- Weave the visuals into the text. When explaining in the chat, render small
  inline HTML visuals between paragraphs, each one right after the sentence that
  introduces it, instead of one big page with the prose before or after it. The
  reader then reads, sees and moves on, the way they would with a person at a
  whiteboard. If text written between tool calls reaches the user only as a
  summary, send each text part with the harness's tool for showing a message in
  full, then render its visual.
- Follow the user's preferences for where it goes, such as inline or a shared
  page, and for text size and themes. Preview it, and fix overflow, overlap and
  cramped labels before showing it.

## Keep it short

Depth comes from the levels, not from length at each level. Make each section
brief, and offer the longer version instead of leading with it.
