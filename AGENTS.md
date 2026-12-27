# AGENTS

## Framework Notice
- This repo uses a modern Next.js/App Router stack where APIs and conventions can shift across versions.
- Before adding or changing framework behavior, check the locally installed framework docs in `node_modules/next/dist/docs/` and prefer current project patterns over memory.

## Hard Rules
0. Make a commit after every session
1. Minimize AI slop.
   - No generic filler copy.
   - No duplicate patterns when a shared abstraction is the right fix.
   - No vague comments, dead UI, fake interactivity, or speculative code paths.
2. Double-check every change.
   - Review the touched flow before editing.
   - Run verification after editing.
   - Review the diff before considering the task complete.
3. Design quality and consistency are top-level requirements.
   - Reuse theme tokens, spacing, typography, interaction patterns, and shared widgets.
   - If a new visual pattern is introduced more than once, extract it.
   - Avoid one-off styling that makes the app feel stitched together.
4. Ship production-grade work by default.
   - No stubs, fake success states, mock save buttons, placeholder handlers, or hardcoded business logic unless unavoidable for a clearly documented reason.
   - If any stub, hardcode, test ID, demo data path, or temporary fallback remains, disclose it in `README.md` and `CONTRIBUTING.md` in the same change set.
5. Prefer large-project structure.
   - New work should move toward feature-oriented modules that are easy to debug and extend.
   - Favor `lib/features/<feature>/{data,domain,application,presentation}` when adding or restructuring substantial functionality.
   - Keep shared primitives in `lib/core` or another clearly shared layer.
   - Do not add more oversized god files when a split is justified.
6. Keep docs in sync.
   - Every meaningful change must update `CONTRIBUTING.md`.
   - Architecture or production-readiness changes must also update `README.md` when user-facing expectations shift.
