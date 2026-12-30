---
name: create-new-post
description: Create and write a Hugo post for this site, including classification using the Divio documentation types. Use when asked to create, draft, or write a new post, article, tutorial, guide, reference, or explanation.
---

# Create a new post

## Choose one documentation category

Choose exactly one category based on what the reader needs from the post:

- **tutorials** (`--category tutorials`): learning-oriented. Lead a beginner through a
  complete, reproducible lesson so they learn by doing. Use a concrete starting point,
  a known-good sequence, visible checkpoints, and one reliable outcome.
- **guides** (`--category guides`): task-oriented. Help a reader who already
  has context complete one specific real-world goal. State prerequisites, give concise
  ordered steps, and include only the variations and troubleshooting needed for that task.
- **reference** (`--category reference`): information-oriented. Describe facts in a form
  intended for lookup. Keep the structure consistent with the subject, be precise and
  complete, and separate reference material from tutorials and advice.
- **explanation** (`--category explanation`): understanding-oriented. Give context, discuss
  why something works or why choices differ, and connect concepts, tradeoffs, history, and
  alternatives. Do not turn it into a procedure.

Do not use topic names, formats, or content series as categories. Put those in `tags`.
If a draft naturally serves multiple purposes, identify the dominant reader need and
split the secondary material into another post or a link instead of adding categories.

## Create and edit the post

1. Work from the repository root.
2. Derive a lowercase kebab-case slug from the proposed title. Use letters, numbers, and
   single hyphens only; do not include a timestamp or `.md`.
3. Run the helper instead of invoking Hugo or creating content files manually:

   ```sh
   bin/new-post --no-preview --category <tutorials|guides|reference|explanation> <slug>

   # E.g.
   bin/new-post --no-preview --category guides nixos-openwrt-configuration
   ```

4. Edit the Markdown file identified by the `Created <path>` output. Its containing
   directory is the page bundle; images belong in that directory's `images/` subdirectory.
5. Replace all placeholder content from the archetype. Give the post a specific title and
   useful summary, preserve its generated date and timestamped directory, keep exactly one
   category, replace the placeholder tags, and update the thumbnail description if its
   image changes. Keep `draft: true` unless the request explicitly publishes the post.
6. Write to the selected Divio type:
   - A tutorial promises a lesson and ends with a working result.
   - A guide promises an outcome and ends when the task is complete.
   - Reference material is factual, predictable, and easy to scan.
   - An explanation builds a mental model and acknowledges relevant tradeoffs.

## Verify

- Confirm the post has exactly one of the four categories.
- Confirm links, code, commands, and image paths are appropriate for the post.
- Run `HUGO_BUILDDRAFTS=true bin/build` and then `bin/validate` before completing the work so the new draft is rendered and checked without publishing it.
