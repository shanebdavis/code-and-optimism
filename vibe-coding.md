# Comprehensive Outline of AI-Accelerated Coding Conversation

## 1. Introduction & Framing

- The central thesis: Speed is the most important factor in software engineering
  - Equally important are Good Requirements and Verifiably meeting said requirements, but the former is Product Design and the latter is Computer Science
  - Software Engineering is 100% about how fast you can verifiably meet new requirements and how well can you sustain that velocity.
  - Goal: maximize our speed meeting new requirements
- Previously
  - Generally, Complexity scales with the square of code-size
  - For the next req, though, it's the Size of the Surface Area of the Change
  - Code-Size ultimately is the number of interactions between the code points; i.e. how much you need to understand to alter the code. n^2 is a good first-pass estimate, but sometimes edge-density of the interaction-graph can be deceased with slightly larger, less DRY code.
  - Answer: WLC + OMD

Enter AI

- The three pillars of effective AI-accelerated coding:
  - Iteration Speed
  - Patterns
  - Communication
- The evolving role of the engineer: from code author to product shaper, architect, and communicator
- The inevitability and impact of AI on software development
- The enduring value of craftsmanship and human judgment

## 2. The Why: Motivation and Context

- AI is here to stay and will make us 100x faster
- The need to adapt to and master AI-accelerated workflows
- The enduring importance of solving real-world problems
- Skill and craftsmanship still create leverage and differentiation
- The future of work: infinite problems, infinite work, and the human role in deciding what matters
- The "taste" problem: humans as the source of values, priorities, and nuanced trade-offs

## 3. Foundational Theories and Observations

### 3.1. Code Debt and Complexity

- Code debt defined as the surface area of change required for the next requirement
- Complexity grows with the square of the surface area of change (fully connected graph model)
- The importance of minimizing the surface area for each change
- The role of modular design in controlling complexity

### 3.2. The Three Essential Factors

- Speed (iteration)
- Verifiability (does the solution meet requirements?)
- Good requirements (are we solving the right problem?)

## 4. Iteration Speed

### 4.1. The Power of Fast Iteration

- Small, fast iterations build trust and confidence
- Chunking work into small, manageable edits
- Fast feedback loops beat slow, "perfect" answers
- The golf club analogy: AI is the tool, the human is the player
- Start with small edits, expand as patterns and confidence grow

### 4.2. The Three Iteration Loops

- Agent loop: plan → edit → fix (AI cycles)
- Human loop: prompt → refine solution → commit (you iterate)
- Super loop: refactor → modularize → resume (systemic improvement)
- When iteration breaks: modular complexity is the bottleneck
- Breaking through: reintroduce modular boundaries, reduce scope, restore acceleration
- Organic modular design prevents major refactors by encouraging continuous, small improvements

### 4.3. Checkpointing and Model Switching

- Use checkpoints (Cursor buffer, Git commits) to manage risk
- Commit often when things are good
- Switch models when stuck (different LLMs have different strengths)
- Fast models often trump smart models for iteration speed

## 5. Patterns

### 5.1. Patterns as the Lever of Acceleration

- AI follows patterns from the internet and your codebase
- High signal-to-noise ratio is essential
- Consistency in style, naming, structure, and organization
- Patterns reduce decisions and raise quality

### 5.2. Establishing and Reinforcing Patterns

- Establish patterns early (naming, function structure, coding style)
- Explicitly prompt the AI to extend existing patterns
- Repetition teaches the AI; abstraction scales
- DRY (Don't Repeat Yourself) as the seed of modularity
- Intentional repetition can help teach the AI, but should be abstracted when stable
- The paradox of repetition: when to DRY vs. when to repeat

### 5.3. Organic Modular Design

- Modular growth is organic: modules evolve from repetition and abstraction
- PIECI framework for modules:
  - Purpose
  - Interface
  - Encapsulation
  - Connection
  - Implementation
- Folders, files, and functions as modules
- Encapsulation and minimizing interface surface area
- Hierarchical modularity enables logarithmic scaling
- Treating folders as true modules (index files, private internals)
- Modular design as the only way to scale software and manage complexity

## 6. Communication

### 6.1. The Conversation Model

- Coding with AI is a conversation: prompt, refine, respond
- The AI is a smart intern: needs clear direction, feedback, and examples
- Co-authoring documentation (READMEs, specs) with the AI
- Communication is the new craft: clarity, precision, and validation
- The three steps of truth in communication:
  - Know the truth
  - Express the truth
  - Verify understanding
- The Exploratorium analogy: the difficulty of true understanding

### 6.2. Requirements as the Real Code

- The future: code is a byproduct, requirements/specs are the true artifact
- Co-creating detailed, human- and AI-readable specifications
- READMEs, API specs, diagrams as evolving artifacts
- The spec becomes the source of truth; code is a locked artifact
- Modular specs enable partial regeneration and safe iteration

### 6.3. Prompting Tips and Techniques

- Context is key: use @ references for files, directories, functions
- Watch the AI's initial plan and context gathering
- Stop and revise prompts if the AI is confused
- Be specific, structural, and referential in prompts
- Use prompts to extend patterns, not just create new code
- Co-writing documentation with the AI to validate mutual understanding

## 7. AI Capabilities and Limitations

- AI has PhD-level computer science, but undergrad-level software engineering
- Tends to follow median patterns from open source
- Often picks suboptimal algorithms unless guided
- Needs explicit direction for modularity, DRY, and abstraction
- Model switching as a troubleshooting tactic
- Fast iteration with less smart models often outperforms slow, "smarter" models

## 8. Breadth-First Development and Readiness Levels

- Breadth-first (horizontal) development ensures always-shippable code
- Readiness levels (RL0–RL6+): plan, spike, proof of concept, alpha, beta, industry standard, industry leading
- Capabilities and polish should be focused where they matter most
- Avoid depth-first perfectionism and over-polishing isolated features
- Always-shippable code is imperfect but usable
- Strategic polish (RL7+) transforms user experience, but only if the baseline is solid

## 9. The Future of Coding: Vision and Spec-Driven Development

- Coding becomes spec design: conversation → requirements → generation
- The codebase as a regenerable artifact, driven by evolving, co-authored specs
- Modular design enables partial regeneration and safe, rapid iteration
- The spec (README, diagrams, API docs) becomes the main human-facing artifact
- Locking in generated code for consistency (package.json vs. package-lock.json analogy)
- Infinite problems mean infinite work: humans will always be needed to decide what matters
- Taste is the hardest and most important work: deep trade-off analysis, not idle opinion
- Work is always about solving problems; AI shifts the nature of work, but not its essence

## 10. Quotes and Metaphors

- "Modern AI is for jobs that take more time than thought." — Paulina Rowińska, EconTalk
- "We care about giving humans control over all of the decisions." — Michael Truell, Cursor
- The golf club analogy: AI is the tool, human is the player
- The smart intern analogy: AI as a junior developer needing guidance
- The Exploratorium analogy: the challenge of verifying true understanding

## 11. Appendices and Supporting Concepts

- Checkpointing and risk management (Cursor buffer, Git)
- Model selection and switching
- The role of documentation as both human- and AI-facing artifact
- The importance of modular boundaries for safe regeneration
- The evolving nature of requirements and specification artifacts
- The infinite nuance of "what matters" and the human role in defining it
