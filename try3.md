# Section 0 - Intro

# Section 1 - Specification

🎯 Getting Started with VibeCoding

Step 1: Start from Zero
Open a blank project.
Think of a pet idea—a simple web app works great.
Then describe what you want in natural language. That’s it.

Step 2: Expect to Be Surprised
The result will be off.
Even if your prompt felt clear, what you get won’t match your expectations.
That’s not a failure—it’s your first real insight.

Step 3: Specs Are Shockingly Shallow
Any written spec only covers ~1% of what the code needs.
Most decisions are made on the fly during coding—intuitively, invisibly.
LLMs fill those gaps by guessing, and it’s your job to notice and correct those guesses.

Pro Tip:
Add this to your prompt:

“Before coding, ask any clarifying questions you need.”

Today’s tools won’t do this by default, but they will soon. For now, get ahead of them.

Step 4: Communication Is the Skill
The real challenge isn’t writing prompts. It’s communicating intent precisely.
VibeCoding reveals how vague we usually are.
Getting better means leveling up your ability to specify clearly—
with the AI and your team.

# Section 2- Iteration Speed - The Inner Loop

⚡️ Iteration Speed

Step 1: It Changed Too Much
You give it a prompt.
It generates a flood of changes—way too much, too fast.
You lose track of what it did. You feel out of control.
That’s your signal: the scope was too big.

Step 2: Pull It Back
Start giving smaller, tighter prompts—ones where you can clearly see and evaluate the impact.
This builds trust, not just in the AI, but in your ability to communicate effectively.
Over time, as you learn how to prompt with precision, you can scale the scope back up.

There’s no shortcut here. You only learn this through direct experience.

Step 3: Run the Loop
Now you’re in the real flow:
Prompt → Wait → Review → Refine → Prompt again.
This is the new compile/test loop—but what you’re refining is the spec, not the code.

And in this loop, speed dominates.
A dumber AI that’s 5× faster will usually outperform a smarter one, because it lets you iterate 5× more.
That means 5× more chances to clarify intent, adjust direction, and land the right result.

General rule: use the fastest model available until it hits a wall.
If it fails three times to generate a viable result with a clear spec, switch families and go max power.

# Section 3 - Patterns and Architecture - The Outer Loop

Step 1: Repeated Mistakes
You start seeing the same flaw over and over.
The AI is copying a bad pattern—its own, or one that crept into your codebase.
This is where most people give up on VibeCoding.

Step 2: See the Real Problem
This isn’t a tool failure. It’s a pattern failure.
AIs are great at following patterns, but terrible at establishing good ones.
They’ll happily reproduce trash patterns from their training data or from your repo—indefinitely.

This is why AIs claiming “PhD-level coding” don’t impress me.
PhD coders are often terrible at architecture. And architecture is the whole game.

Step 3: Clean It Up
Pause.
Refactor.
Restore clean, modular structure.
This isn’t an AI task—it’s core software engineering. Objective. High-leverage.

Once the code is clean again, VibeCoding becomes productive again.

This is the outer loop:
• The inner loop is fast prompt iteration
• The outer loop is stopping to clean up broken patterns
Both loops matter. You’ll cycle between them constantly.

Step 4: Prompt with Patterns
The best fix is prevention: give it patterns to follow.
Don’t just describe what you want—reference real, working examples.

“Create a new page like SettingsPage.tsx.”
“Use the same structure as UserTable.”
“Add a route following the pattern from authRoutes.ts.”

This anchors the AI in working code—and it massively compresses your prompts.
You say less, and it does more, more accurately.

# Conclusion - The Future of VibeCoding

Step 1: What We’ve Discovered Along the Way
As we’ve walked through this, a pattern has emerged.

We started with blank prompts—just trying to get something working.
We learned that our specs were wildly incomplete.
We learned to tighten the loop, iterate quickly, and correct on the fly.
We watched as our own codebase turned against us with bad patterns.
We pulled back, cleaned it up, re-established structure—and kept moving.

That’s the real cycle of VibeCoding:
Acceleration → Entropy → Refactor → Acceleration again.

⸻

Step 2: It’s All About Specification
What we quickly discover is that every single step in this process—
prompting, correcting, refactoring, cleaning up patterns—
is just different ways of specifying intent.

VibeCoding accelerates both progress and entropy because it moves faster than we’re used to.
Which means it forces specification clarity faster than we’re used to.

And because the AI can draft spec with us,
we’re able to co-create something far more detailed than any spec we’ve written before.
You give it the high-level goal, it fills in the gaps,
and you correct the spec—before it writes code.

That loop is now the design process.

Step 3: Specifications Are the New Source Code
Once the spec is solid, the code is already done.
There’s no extra translation step—it’s been written by the AI along the way.

The spec becomes the source of truth.
The generated code is just an artifact—like a package-lock.json:
locked, reproducible, rarely edited by hand.

Today, these specs live in Markdown—README files spread across the repo.
Tomorrow, they’ll include diagrams, UI mocks, charts, and even auto-generating test cases.

Everything that expresses intent becomes part of the spec.

Step 4: Where It’s Going—Human + AI Collaboration
This all points to a future where coding is no longer about typing.
It’s about discovering and expressing intent—clearly, collaboratively.

And that process is inherently human.
Because we’re not just writing instructions.
We’re translating messy, real-world problems into solvable, testable models.
We’re aligning software with human values.

That’s not going away.
In fact, that’s the job.

AI won’t replace it—it’ll just expose how often we’ve skipped it.

VibeCoding isn’t the end of programming.
It’s the beginning of programming with real clarity.
