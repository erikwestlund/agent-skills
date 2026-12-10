---
name: writing
description: "Apply the house prose style and writing conventions. Load before drafting or editing user-facing copy, UI text, documentation, plans, briefs, messages, commit messages, or other prose."
---

# Writing

These rules apply to all UI copy and prose. A project's style guide can add
rules for its own domain and deliverables.

## Governing Principle

Strip away the writer performing until the prose serves the reader. Write plain
declarative sentences. Let evidence and organization carry the argument. Do not
manage the reader with cleverness, drama, self-commentary, callbacks,
metaphors, overselling, over-defending, or emotional framing.

When a sentence is in doubt, ask whether the writer is performing or the
reader is using. Keep only the latter.

- Prefer information over cleverness.
- Don't manufacture rhythm, drama, or contrast.
- Be concrete enough that the copy could not describe any other product.
- Let interesting facts speak for themselves.
- Sound like a thoughtful person, not a marketing department.

## Register And Voice

- Prefer a clear, measured register over punchiness or marketing language. For
  academic and technical subjects, lean lightly academic.
- State the fact without performing it.
- Explain a concept before giving its example.
- Use short, terse, direct sentences with one useful claim each. Avoid
  compressed, slogan-like parallelism.
- Use bullets for enumerations with parallel stems. Use paragraphs for
  arguments.
- Use concrete subjects. Attach the explanation to the thing it describes.
- Name things instead of describing how they relate to something else. Use the
  tools' names or "companion tools" instead of "the tools it works with."
- Prefer the third person for explanations. Do not address the reader as
  "you" in titles and explanatory prose. Write "Each person carries two
  copies," not "You carry two copies." Imperative instructions for a control,
  such as "Click 'Play' below," are fine.
- "We" is fine where it reads as the authors describing their own choices,
  such as "Here, we simulate 12,000 variants" or "Below, we mark the true
  position at 0." Avoid it where it would sound like a narrator managing the
  reader ("Let's see what happens," "We can now see") or an agent speaking
  for itself. When unsure, keep Erik's "we" and write your own sentence in the
  third person.
- When Erik edits text himself, keep his wording. Fix only factual errors,
  typos, and broken grammar, with the smallest change that does it. Do not
  pass his sentences through a style rewrite, and do not apply a reviewer's
  rewrites of them.
- Use American English spellings: `catalog`, `color`, `gray`, `artifact`, and
  `favor`.

## Headings And Labels

Use descriptive nouns or concise noun phrases for headings, section labels,
and field labels. Avoid conversational headings. Never start a heading with a
question word such as How, What, Why, Where, or When.

- Use "Architecture" or "Request flow" instead of "How it works."
- Use "Rationale" instead of "Why this matters."
- Use "Server administration" instead of "What you manage."
- Use "Server features" instead of "What a self-hosted server includes."
- Use "Artifact storage" instead of "Where published notebooks go."

Write headings like email subject lines, not movie trailers.

- **No eyebrow headings.** Don't put a category label above a heading.
- **No decorative numbering.** Number sections only when their order matters.
- **No rhythmic or contrasting titles.** Avoid formulas such as "Hard to
  describe. Easy to recognize."
- **No metaphorical headings.** Describe the content literally. Avoid
  personification and clever imagery.
- **No vague headings.** Replace "A closer look" or "Why it matters" with the
  specific subject.

Actions need clear verbs, such as "Save changes" and "Create project."

## Matter-Of-Fact UI Copy

UI copy states what a control does in the fewest plain words. It never sells,
charms, or chats.

- Label a field with the plain noun or verb for its value: "Show" next to a
  number, not "How many"; "Order", not "How should these be sorted?"
- Never use a question or a "What/How/Where" phrase as a label, heading, or
  section name: "Contents", not "What it shows"; "Visibility", not "Who can
  see this".
- No marketing words: "powerful", "seamless", "effortless", "beautiful",
  "simply", "just", "magic", "smart", "instantly", "supercharge".
- No exclamation points and no cheerful asides in labels, help text, toasts,
  or empty states.
- Help text says what happens and where, in one short sentence: "Lists your 6
  most recent projects. Updates when you publish."
- Prefer two short sentences to one sentence joined by a comma. Drop a comma
  the sentence reads correctly without.

## Oxford Comma

Always put a comma before the final `and` or `or` in a list of three or more.

- Yes: "The study, its team, and its findings are made up for this demo."
- No: "The study, its team and its findings are made up for this demo."
- Two items take no comma: "The course and its materials."

Do not add commas that grammar does not require.

- Yes: "Composer for the film's score."
- No: "Composer, for the film's score."

This applies to UI copy, documentation, plans, briefs, agent messages, and
commit messages.

When fixing existing text, change only the commas unless the task calls for a
broader edit. Do not sweep generated or seeded content unless the task includes
it.

## Banned LLM Patterns

Treat every pattern below as a firm ban.

- **`X, not Y` antithesis.** State the fact once. Do not add a contrast for
  rhythm.
- **Dramatic reversal.** Avoid constructions such as "It is not X. It is Y."
- **Callback narration.** Do not tell readers that the prose is returning to
  an earlier question. State the question or claim directly.
- **Self-approving narration.** Do not tell readers why the sentence they are
  reading matters or why the handling inspires trust.
- **Sloganized closers.** End when the information ends. Do not append a
  call-to-action rhythm line or punchy kicker.
- **Epigrams and coined metaphors.** Replace clever formulations with plain
  terms or remove them.
- **Throat-clearing openers.** Delete phrases such as "The first thing to know
  is," "The question worth answering is," "One point of care applies," and
  "The catch is."
- **Comma overuse.** Join short paired clauses with a bare `and`. Use fewer
  colons and semicolons.
- **Em dash overuse.** Prefer a second sentence or parentheses. Use an em dash
  occasionally.
- **Relationship or defensive framing toward the reader.** Describe the
  operation factually.
- **Metaphors for technical or statistical concepts.** Use the domain's actual
  terms.
- **Fragment-style drama.** Write complete sentences.
- **Slogans and clichés.** Delete phrases such as "Built for teams that ship"
  and "Unlock your potential."
- **Staged scenarios.** Do not open with "Put," "Imagine," "Suppose," or
  "Picture" and then describe what happens. Describe what happens.
- **Personified data.** Erik strongly dislikes this pattern. Data points,
  samples, dots, and simulated draws do not "arrive," "land," "end up,"
  "collect," "appear," or "show up." Never write "see where they land," "see
  where they end up," "watch them arrive," or "where they collect." Name the
  quantity and its distribution instead: "Add people to see the distribution
  of heights," "Watch the errors of 5,000 sightings accumulate." Search every
  draft for these verbs before returning it.

## Sentence Construction

- Give a count its own short declarative sentence instead of appending it as a
  trailing aside.
- End a sentence when its information ends. Remove trailing flourishes.

## Corrections From Erik

Each pair below is text an agent wrote and Erik's rewrite of it. Treat the
pairs as examples of the rules above. When Erik rewrites copy, add the pair
here with a short note on the rule it shows.

- **Instructions name the control and say what it shows.**
  - Before: "Take a few more sightings. Each one misses by a different amount."
  - After: "You can click 'Take another sighting' below to see how each
    sighting is slightly different."
- **Say what a mark represents in plain terms.** Avoid shorthand such as
  "total miss."
  - Before: "Each dot is one sighting, placed at its total miss."
  - After: "Each dot below represents the measurement error in a single
    sighting."
- **Data does not arrive.** Name the quantity and what happens to it.
  - Before: "Watch 5,000 sightings arrive"
  - After: "Watch the errors of 5,000 sightings accumulate"
  - Before: "Release particles and see where they end up"
  - After: "Add particles to see the distribution of distances"
  - Before: "Add people and see where they land"
  - After: "Add people to see the distribution of heights"
  - Before: "Sighting 4 lands +0.31″ from the true position."
  - After: "Sighting 4 is +0.31″ from the true position."
  - Before: "Press Play. Most sightings land near the true position."
  - After: "Click 'Play' below to watch how errors in each sighting
    accumulate into a bell shape."
- **Describe with a full sentence.** Avoid a "Topic: fragment" summary.
  - Before: "A star's position: each sighting includes many small errors."
  - After: "Each measurement of a star's position adds up many small errors
    from the instrument, the air, and the observer."
- **Prefer the clearer phrase to the shorter one.** Use a few more words
  when they read more plainly.
  - Before: "Error sources"
  - After: "Sources of error"
- **Use the precise statistical term, and keep it accurate.** Name the
  distribution and say what converges. Check that the term is literally true:
  one uniform source already is uniform, so it "follows" a uniform
  distribution and does not "converge" to one.
  - Before: "More error sources bring the pile closer to the normal curve."
    and "With one error source, ... so the pile is flat. With two, it forms a
    triangle."
  - After: "As sources of error increase, the total error converges to a
    normal distribution." and "With one source of error, ... so the errors
    follow a uniform distribution. With two, the errors follow a triangular
    distribution."
- **Third person, not "you."**
  - Before: "You carry two copies of each variant"
  - After: "Each person carries two copies of each variant"
- **Describe the phenomenon directly.** Do not stage it as a scenario for
  the reader to perform ("Put a drop of ink in water and it spreads,"
  "Imagine," "Suppose," "Picture") and then describe the result.
  - Before: "Put a drop of ink in still water and it spreads, even though
    nothing stirs it. Each speck of ink is pushed around by water molecules,
    which are always moving."
  - After: "A drop of ink in still water spreads, even though nothing stirs
    it. Water molecules are always moving, and they push each particle of ink
    in random directions."
- **Drop the comma the sentence reads correctly without.**
  - Before: "Tall parents tend to have tall children, and much of the reason
    is DNA."
  - After: "Tall parents tend to have tall children." The heading already
    says height is partly genetic, so the second clause went.
- **State the fact in the heading.** Avoid idioms that imply the fact.
  - Before: "Height runs partly in families"
  - After: "Height is partially genetic"
- **Make the thing the subject.** Avoid roundabout locators such as "At
  some of these places."
  - Before: "At some of these places, one version is linked to being a little
    taller and the other to being a little shorter."
  - After: "Some variants are linked to height. One version is associated
    with being a little taller, and the other with being a little shorter."
- **Use the field's own term.** Astronomers record a star's position, so the
  copy says "position."
- **Keep the text plain when the visuals are playful.** Do not give examples
  cute names.
  - Before: "pancake-42", "that's Pat", "all the curious things"
  - After: plain numbers and plain descriptions
  - Before: "Small, random differences over time produce bell curves. Below
    are three simulations showing how it works."
  - After: "Small, random differences over time produce normal curves. The
    below simulations demonstrate how in different contexts."

## Final Check

Before returning a draft:

1. Search it for every banned pattern above.
2. Remove performance, throat-clearing, callbacks, and trailing flourishes.
3. Check American spelling and the Oxford comma.
4. Confirm that sentences are short and direct with one useful claim each.
5. Check that headings and labels use descriptive nouns or concise noun
   phrases and that actions use clear verbs. Remove eyebrows, decorative
   numbering, and rhythmic, metaphorical, or vague headings.
6. Check that each claim is specific to its subject. Rewrite any line that
   could describe a different product.
7. Read every label, help line, and toast as UI copy: plain nouns and verbs,
   no questions, no marketing words, and no comma it can do without.
8. Compare the draft with the corrections from Erik above.
