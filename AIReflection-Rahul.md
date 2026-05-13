# AI Usage Reflection — Rahul

## How did you leverage AI in your components?

I used AI heavily but always as a collaborator, not a replacement for thinking. My workflow was:

1. **Have a conversation about the problem before generating any code.** Before I let AI write anything, I'd describe what I wanted, push back on suggestions I disagreed with, and ask for trade-offs. The actual code came at the end of the discussion, not at the beginning.
2. **Read every line before accepting it.** Even when the code worked on the first try, I'd walk through it mentally to make sure I understood what it was doing.
3. **Modify, never blindly accept.** I treated AI output as a draft to refine, not as a finished product.

**Two specific examples:**

**Example 1 — Choosing the design direction (modified heavily).** When I asked AI to help make the project "beautiful and responsive," the first suggestion was to match my teammate's existing slate-and-indigo palette. I disagreed because the existing palette felt like every other generic Bootstrap student project. I pushed back, and AI then offered four directions (calm pastel, modern professional, playful, dark developer). I picked a warm cream + terracotta + sage palette instead. Even after that, when AI suggested putting the Add Task button inside the hero banner, I noted it should sit between the filter and the cards instead — and we restructured the layout. The final design wasn't AI's first instinct or mine — it was the result of going back and forth.

**Example 2 — Pushing back on bad advice (chose not to use).** When I told AI that `npm run dev` wasn't working, the first suggestion was to delete `package-lock.json` and reinstall dependencies. I asked why we were removing the lock file, because it didn't feel right to me — that file is what keeps everyone's dependency versions in sync across the team. AI's response was that it had jumped to a "nuke it from orbit" fix without thinking about the group-project context, and walked back the suggestion. We then did a less destructive fix instead. That moment reminded me that AI confidence isn't the same as AI correctness — and that asking "why?" is a legitimate engineering instinct.

## How did you understand, verify and adapt the code?

I verified code in three main ways:

- **Tracing the logic end-to-end.** For anything Firebase-related (delete, undo, toggle complete), I walked through the call chain manually — TaskCard → App.tsx → taskService.ts → Firestore — to make sure I understood exactly what was happening. For example, when AI mentioned the undo button on delete creates a "new document with the same fields" (rather than truly restoring the original document ID), I made sure I understood that distinction. Functionally fine for this app, but worth knowing.
- **Running the project after every meaningful change.** I'd save, watch Vite hot-reload, then click through the app to confirm nothing was broken. The dark mode toggle, the back-to-top button, the responsive layout at different screen widths — all verified visually rather than just trusting the code.
- **Cross-checking with the actual project files.** Several times AI made suggestions based on what it remembered from earlier in our conversation, but the project had moved on (a teammate had pushed new code). I'd re-share the latest zip so AI was working with reality, not stale assumptions.

**Two key changes I made:**

**Change 1 — Switching to per-priority gradient headers instead of stock photos on TaskCards.** The original code stored an `imageUrl` field on every task pointing to a JPEG file. AI suggested keeping the photos and styling around them. I chose differently — gradient color strips matching priority levels look more modern, load instantly, and work better in dark mode. The `imageUrl` field is still being saved to Firestore (because changing it would be a functional change, which I wanted to avoid for my teammate's sake), but visually it's now ignored. This was a deliberate compromise between "best technical choice" and "respecting the team's work."

**Change 2 — Fixing the responsive grid breakpoints.** The original code used `col-md-4` for task cards, which on a tablet meant cramming 3 cards into a narrow viewport. I changed it to `col-12 col-sm-6 col-lg-4` so it goes 1 column on phone, 2 columns on tablet, 3 columns on desktop. AI initially didn't catch this — I noticed it when testing different widths in browser DevTools, then asked AI to confirm the fix matched Bootstrap conventions.

## What did you learn or get better at by leveraging AI?

The thing I most clearly leveled up at is **knowing when to push back.** AI is fast and confident, which means it'll often hand you a solution that's *probably* correct but not necessarily *right for your situation.* The package-lock.json moment taught me that even confident technical advice deserves scrutiny — especially when it doesn't quite match my intuition.

A few other things I got better at:

- **Reading CSS systems holistically.** Before this project, I'd write CSS rule by rule. Working with AI to build a design token system (variables for palette, spacing, typography, shadows) and then applying it consistently across components made me see CSS as architecture, not just styling.

- **Asking better questions.** Instead of "make this look good," I learned to ask "should this look like Notion or like Apple Notes?" — and "should the priority indicator be a colored top border, a gradient banner, or a side icon?" Concrete, scoped questions get concrete, useful answers. Vague questions get vague suggestions.

The broader lesson: **AI is a force multiplier, not an autopilot.** It works best when I bring judgment, context, and skepticism to the conversation. When I treated it as a smart collaborator who needs my input to make good decisions, I got great results. When I would have just accepted whatever it generated without questioning, I'd have shipped a worse project.
