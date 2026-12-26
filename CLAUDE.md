<!--
Template: replace every <placeholder> and delete any line you don't need.
Comments like this one are stripped before Claude sees the file, so they cost no context.
[docs] = recommended in the official docs. [adapted] = my wording of a documented idea.
-->

# Commands

<!-- [docs] Exact commands let Claude check its own work without hunting for them. -->

- Test one file: `<command>`
- Full test suite: `<command>`
- Typecheck and lint: `<command>`

# Project knowledge

<!-- [docs] Only what Claude can't learn from the code, or wouldn't think to look for. -->

- <A decision that isn't written down in the repo>
- <Code that looks unused or looks like a good pattern, but isn't>
- <Setup the tests need, such as an environment variable>

# Working style

<!-- [adapted] The docs advise testing incrementally and asking for evidence. -->

- Test the part you changed as you go. Run the full suite before calling the work done.
- When you report a result, include the command you ran and the output that proves it.

<!-- [adapted] The docs advise people to start fresh after two failed corrections. -->

- After two failed fixes for the same problem, stop. Tell me what you tried and what you ruled out.

<!-- [adapted] The docs recommend clearing between unrelated tasks. Only the user can run it. -->

- If I start an unrelated task in a long session, suggest `/clear` once.

# Compact instructions

<!-- [docs] A section like this in the project's root CLAUDE.md guides what compaction keeps. -->

When compacting, keep decisions and their reasons, changed files, failing tests and next steps.
