### **Slide 1: Title**

-   **Core Message:** This talk provides a strategic framework for using Generative AI to accelerate research prototyping *while simultaneously* improving code quality, documentation, and testing. The superpower isn't just speed; it's a sustainable, high-quality development loop.
-   **Visual Cue:** A clean title slide with "AI Superpowers" prominent. Subtitle: "A Strategic Framework for High-Velocity Research." Your name.
-   **Talking Points:**
    *   "Good morning. Today, we're going to talk about a framework for using AI that goes beyond just generating code faster."
    *   "It’s a system designed to break the classic trade-off in research between moving quickly and building robust, well-documented, and well-tested projects."
    *   "We'll ground this framework in a real-world example: a prize-winning hackathon project I built in 90 minutes. But the hackathon is just the case study; the framework is the real takeaway."
-   **Presenter Notes:** Set the stage immediately. The theme is "speed AND quality," not just speed. The hackathon is the proof, not the main story.

---

### **Slide 2: The Researcher's Dilemma: The Time Barrier & The Quality Trade-off**

-   **Core Message:** Turning a research idea into a robust experiment is fundamentally slow, often taking days. This time barrier forces a compromise on code quality, leading to technical debt that slows down future progress.
-   **Visual Cue:** A diagram showing a researcher at the bottom of a steep hill labeled "Days of Development." At the top of the hill is "Experiment." A smaller seesaw sits on the path, with "Speed" on one side and "Quality" on the other.
-   **Talking Points:**
    *   "Every researcher knows this feeling. You have a new idea, but the path from that spark to a running, high-quality experiment is a steep hill. It's not measured in hours; it's measured in days."
    *   "This initial time investment—the activation energy—is a major bottleneck. Many promising ideas die right here because the cost of starting is just too high."
    *   "And to climb that hill faster, we're forced into a trade-off. We cut corners on tests, docs, and clean code to get *something* working. We prioritize speed over quality."
    *   "This creates a drag on future work. The next idea is harder to implement because the codebase is brittle. We've traded long-term velocity for a short-term sprint."
    *   "The central question is: what if AI could not only shorten the development cycle from days to hours but *also* help us break the speed-quality trade-off along the way?"
-   **Presenter Notes:** Frame the two-part problem clearly: development is inherently slow, AND we make it worse with quality compromises. This makes the AI solution more powerful.

---

### **Slide 3: The Solution: The AI-Accelerated Development Loop**

-   **Core Message:** The solution is a structured, iterative loop that integrates AI as a partner at every stage, from planning to validation. This is the engine that accelerates development while enforcing quality.
-   **Visual Cue:** A circular diagram showing a 6-step loop: 1. Plan (Discuss, Doc, Test) -> 2. Implement & Fix -> 3. Review Diff -> 4. Document Trajectory -> 5. Demo & Critique -> 6. Evaluate & Repeat.
-   **Talking Points:**
    *   "The solution is a disciplined, repeatable loop. Let's walk through it."
    *   "**Step 1: Plan.** Before writing code, we discuss the goal with the AI, document the plan, and write failing tests. This defines success upfront."
    *   "**Step 2: Implement & Fix.** We use the AI to generate code to pass the tests. This is a tight inner loop of coding, testing, and fixing."
    *   "**Step 3: Review.** Once tests pass, we conduct a rigorous `git diff` review. This is our human validation gate."
    *   "**Step 4: Document.** We capture the 'why'—the trajectory and outcomes. This becomes invaluable context for the next loop."
    *   "**Step 5: Demo.** When possible, we create a visual demo. Staring at the result with the AI is a powerful way to critique and find the next goal."
    *   "**Step 6: Evaluate.** Finally, we assess the outcome and decide what to do next, which brings us back to Step 1."
-   **Presenter Notes:** This is the core workflow. Present it as a concrete, actionable recipe that the audience can adopt.

---

### **Slide 4: Pillar 1: Strategic Oracle Selection**

-   **Core Message:** The first step in building the loop is choosing the right AI for the right job. Don't use a single generalist; build a team of specialists.
-   **Visual Cue:** Three distinct icons: an Architect's blueprint, a Builder's hammer, and a Specialist's magnifying glass.
-   **Talking Points:**
    *   "So how do we build this loop? It rests on three pillars. The first is Strategic Oracle Selection."
    *   "This isn't about finding the 'best' model. It's about recognizing that different models have different strengths. I think of them in three roles:"
    *   "**The Architect (e.g., Gemini Pro):** For high-level planning, brainstorming APIs, and structuring the project. It's best at reasoning through ambiguity."
    *   "**The Builder (e.g., Claude 4.0 Sonnet):** A powerful and cost-effective model for the nuts-and-bolts implementation. It takes the blueprint and writes clean, idiomatic code."
    *   "**The Specialist (e.g., Claude Opus):** For the truly hard problems. You bring it in when you're stuck, but its cost means you use it deliberately."
    *   "Knowing who to ask for what is the first key to getting high-quality results from your AI."
-   **Presenter Notes:** Connect the "Oracle" concept directly to the "Development Loop" model. This is the "who" of the process.

---

### **Slide 5: Oracle AI Roster (The Toolkit for Pillar 1)**

| Tier      | Model                | Grade | Expertise                               | Cost ($/M tokens In/Out) |
| :-------- | :------------------- | :---: | :-------------------------------------- | :----------------------- |
| **Daily** | **Gemini 2.5 Pro**   |  S  | All-Rounder, Multimodal, Reasoning      | ~$2.50 / $15.00          |
| **Daily** | **Claude 4.0 Sonnet**|  A+ | Code Gen, Synthetic Data, Instruction Following | ~$3.00 / $15.00          |
| **Cost-Ef** | Gemini 2.5 Flash   |  A  | Utility Tasks, Summaries, Free Tier     | ~$0.60 / $1.80 (Free on Vertex) |
| **Special** | Claude 4.0 Opus    | S+  | Exceptionally Hard Coding Problems      | **~$15.00 / $75.00**     |
| **OSS**     | Kimi-K2-Instruct   | A-  | Open Source Alternative                 | (Hardware/Operational)   |
| **Emerging**| Grok-Code          | A-  | Emerging Code Leader                  | (~$20/mo Subscription)   |

*Note: Costs are approximate as of Sept 2025 and can vary. Grade is a subjective measure of capability for core tasks.*

---

### **Slide 6: Pillar 2: The Art of Context Engineering**

-   **Core Message:** Great context is not about ruthless minimization. It's a gentle game of composition—blending the essential with high-value, exploratory pieces to create a harmonious input for the AI.
-   **Visual Cue:** A music conductor's hands guiding streams of information (code snippets, docs, error logs, even risky ideas) towards an AI model.
-   **Talking Points:**
    *   "Pillar 2 is Context Engineering, but we need to think of it as an art form."
    *   "My old metaphor was a 'ruthless librarian,' which is wrong. It's not about just cutting things out. It's more like being a **Context Conductor**."
    *   "Your job is to compose the context. You need the core melody—the essential code, the failing test, the clear documentation from our loop."
    *   "But you also add harmony and counterpoint—those high-value, high-risk 'extra bits.' An obscure paper, a tangentially related API, a wild idea. These are the pieces that can lead to breakthrough insights from the AI, even if they sometimes fail."
    *   "It's a gentle game of balancing the precise with the provocative to get the best performance."
-   **Presenter Notes:** This is a more nuanced and powerful concept. The "Context Conductor" should feel like an expert role that blends science and art.

---

### **Slide 7: The Conductor's Toolkit: Selecting Good Context**

-   **Core Message:** Here are the practical, day-to-day tools for composing high-quality context for your AI partner.
-   **Visual Cue:** A checklist with icons for each item: a map, a bookshelf, a failing test, a gold medal, and an error log.
-   **Talking Points:**
    *   "So how do you practice being a Context Conductor? It comes down to a practical toolkit for what to include in your prompt."
    *   "**1. The Map (`map_directory.py`):** Always start with a high-level overview. Give the AI the 'lay of the land'."
    *   "**2. The Curated Bookshelf (`ingest_content.py` / `ingest_github_repo.py`):** These scripts bundle the content of key local files or even entire remote repos into a single context file. This is how you hand the AI a curated selection of reading material."
    *   "**3. The Definition of Done (Failing Test):** This is non-negotiable. Providing the test that *should* pass is the clearest possible way to communicate your intent."
    *   "**4. The 'Gold Standard' (Exemplar Code):** If you have a file that represents the style and quality you want, include it. The AI is a great pattern-matcher."
    *   "**5. The Problem (Error Logs & Diffs):** Don't just say 'it's broken.' Provide the full error message or the `git diff` that introduced the issue."
-   **Presenter Notes:** Frame this as a concrete checklist that the audience can start using immediately. These are the instruments the Conductor uses.

---

### **Slide 8: Pillar 3: The Collaborative Hub**

-   **Core Message:** The solution emerges from a collaborative dialogue in the IDE. The human is the strategist, the AI is the implementer, and the `git diff` is the validation point for the implementation.
-   **Visual Cue:** A diagram showing a human and an AI icon with a "discussion" bubble between them. This points to the AI icon writing code, which then points to a `git diff` being reviewed by the human.
-   **Talking Points:**
    *   "The third pillar is the collaborative hub where this all comes together—our IDE."
    *   "This is not a simple 'AI proposes, human reviews' workflow. It's a true partnership. The solution is born from the discussion between you and the AI."
    *   "Your role is the **Strategist**: You set the goal, conduct the context, and guide the overall direction."
    *   "The AI's role is the **Implementer**: It takes your strategic guidance and performs the bulk of the code-writing, testing, and documentation."
    *   "The `git diff` review isn't to approve an idea; it's to validate the *implementation* of the idea we've already agreed upon. It's a surgical check for correctness and quality."
-   **Presenter Notes:** This is a crucial distinction. The human is not a passive approver but an active director of the work.

---

### **Slide 9: Crafting Your AI's DNA: The Principles**

-   **Core Message:** A great `.cursorrules` file is built on three layers: a foundational Persona, guiding Principles, and an actionable Process.
-   **Visual Cue:** A pyramid or layered diagram. Base: Persona. Middle: Principles. Top: Process.
-   **Talking Points:**
    *   "A key part of the hub is giving your AI a persistent 'DNA'. This is the `.cursorrules` file. It's how you program your AI partner. There are three layers to a good one."
    *   "**1. The Persona (The 'Who'):** This is the foundation. Define the role you want the AI to play. 'You are a senior Python developer.' 'You are a meticulous technical writer.' This sets the entire tone."
    *   "**2. The Principles (The 'Why'):** This is your development philosophy. What do you value? 'Prioritize readability over compactness.' 'Always use Google-style docstrings.' 'Never use relative imports.' These are your guiding maxims."
    *   "**3. The Process (The 'How'):** This is the most powerful layer. You encode your specific workflow. 'Always write a failing test before implementation.' 'After every file change, run a git diff and self-review.' This makes your development loop explicit and enforceable."
-   **Presenter Notes:** First, teach the principles. Then, in the next slide, show the concrete example.

---

### **Slide 10: Crafting Your AI's DNA: An Example**

-   **Core Message:** Here is the actual `.cursorrules` file used for this project, showing how the Persona, Principles, and Process come together in a real-world example.
-   **Visual Cue:** A side-by-side view. On the left, the Persona/Principles/Process concepts. On the right, a highlighted, scrollable code block showing the actual `.cursorrules` file, with callouts linking sections of the file to the concepts.
-   **Talking Points:**
    *   "So let's look at a real example. This is a simplified version of the rules file I use."
    *   "(Show Persona section) Here, you can see I've defined the 'DevExpert' persona, establishing that it's a senior engineer."
    *   "(Show Principles section) Here are my principles: full absolute imports, specific Python packages like `pathlib` and `rich`, and a clear value system for code."
    *   "(Show Process section) And here's the process: the non-negotiable, step-by-step workflow protocol, from mapping the repository to final validation. This is the Development Loop we discussed, codified."
    *   "This file evolves with every project. You are actively programming your AI partner to align with your exact workflow."
-   **Presenter Notes:** Make this slide very concrete. The audience should be able to see the direct mapping from the theory in the previous slide to the implementation in this one.

---

### **Slide 11: The Hackathon Project: From Problem to Prize**

-   **Core Message:** The goal was to solve a real-world robotics problem: the poverty of data labels. The solution used a multimodal LLM to generate rich, hierarchical instructions from robot videos, dramatically amplifying data value.
-   **Visual Cue:** A three-part diagram: 1. `Robot Video In` -> 2. `Multimodal LLM (Gemini)` processing -> 3. `Rich Instructions Out` (showing nested bullet points).
-   **Talking Points:**
    *   "So, let's look at the project I tackled. The problem is a common one in robotics: most datasets have very simple labels, like 'pick up the cube'."
    *   "This is a huge waste of information. The robot's own video contains a rich, blow-by-blow account of the task, but it's ignored."
    *   "The idea was to use a multimodal model, Gemini, to watch the robot's video and generate a rich, hierarchical set of instructions based on what it sees. This would turn a single, simple label into a detailed, multi-step guide."
    *   "The outcome was a tool that does exactly that. And in a field of over a thousand international teams, this 90-minute project won 7th place."
    *   "You can see a full demo of the tool in action at this link, and the official results are posted on the Hugging Face winners page."
-   **Presenter Cue:** "For those interested, the links on this slide are clickable. I encourage you to open the demo link now to have it ready, as I'll be referencing it in the next section."
-   **Presenter Notes:** This slide provides the crucial "what" and "why" for the case study that follows. Keep it concise and impactful. The links provide the external validation.

---

### **Slide 12: Case Study: A 90-Minute Hackathon Sprint**

-   **Core Message:** Let's ground this theory in a concrete example. I used this exact Development Loop to build the instruction-synthesis tool in 90 minutes.
-   **Visual Cue:** A split visual. On the left, the 6-step loop diagram from Slide 3. On the right, the same diagram of the project: `Robot Video -> Multimodal LLM -> Rich, Hierarchical Instructions`.
-   **Talking Points:**
    *   "So, with that project in mind, let's look at *how* it was built using the Development Loop."
    *   "**Step 1 (Plan):** I discussed the API with Gemini Pro and wrote a failing test for the core video-processing function."
    *   "**Step 2 (Implement):** I used Codex to write the code to make the test pass."
    *   "**Step 3 (Review):** I reviewed the diff to ensure it was clean and correct."
    *   "**Step 4 & 5 (Document & Demo):** The demo evolved. It started as a simple CLI for early validation. As the project grew, it became a full browser-based demo, which was crucial for visualizing the rich output and critiquing the system's performance."
    *   "I just kept turning that crank for 90 minutes. The loop kept me focused and ensured quality was baked in, not bolted on. Now, let me show you the actual demo."
-   **Presenter Notes:** This slide transitions from the "what" to the "how." Explicitly map the story of the hackathon to the 6 steps of the loop you just introduced.

---

### **Slide 13: Audience Quickstart Checklist**

-   **Core Message:** You can start implementing this workflow today with five concrete steps.
-   **Visual Cue:** A clean, numbered list with icons for each step (e.g., a brain for #1, a toolbox for #2, a file structure for #3, a stopwatch for #4, a shipping box for #5).
-   **Talking Points:**
    *   "So how can you put this into practice? Here is a five-step checklist to get started."
    *   "One: **Draft Your Oracle Roster.** Consciously choose your primary models for planning, coding, and critique. Write down *why* you're choosing them."
    *   "Two: **Build Your Context Toolkit.** Steal my scripts. `map_directory.py`, `ingest_content.py`. Create an empty `state_of_build.md`."
    *   "Three: **Define Your AI's DNA.** Start a `.cursorrules` file with a simple persona like 'You are a senior Python developer.'"
    *   "Four: **Run a 90-Minute Sprint.** Pick a small feature and timebox it. The goal is to practice the orchestration, not to finish."
    *   "Five: **Ship & Retro.** Have a tangible artifact at the end. Then ask: What context was I missing? Which model struggled? This is how you refine your intuition."
-   **Presenter Notes:** Frame this as an immediate, actionable plan to empower the audience.
