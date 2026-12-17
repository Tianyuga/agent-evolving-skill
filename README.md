[English](./README.md) | [简体中文](./README_ZH.md)

# agent-evolving-skill
Letting Evolving Skills emerge organically from AI Agent memory — theory, mechanisms, and open discussion.

# Letting Evolving Skills Emerge from AI Agent Memory

After relying heavily on AI for real work over a long period, I kept running into a very specific frustration.

Whenever I collaborate with an AI on a long-running, specialized task—such as iteratively refining a complex engineering project or parametric design—I want it to automatically distill what truly matters from our ongoing context. I want it to grow sharper, more thorough, and more specialized over time through continuous use, rather than resetting to square one every single session and forcing me to re-explain the same background and standards.

In fact, as foundation models grow stronger and iterate faster, **building a capability asset that belongs to you** becomes even more meaningful.

Even if future models possess extraordinary general intelligence, using them still confronts a bottleneck that raw compute alone cannot solve: **information asymmetry**. Faced with a specific task, an omniscient model still does not know which exact slice of human knowledge I need to invoke right now. It does not know my project background, engineering habits, aesthetic preferences, or the pitfalls I have encountered in practice (in fact, we are often unaware of or overlook many of these ourselves). Even domain-level common knowledge, once captured in my context system, helps the model immediately anchor itself in my frame of reference and drastically reduces communication friction.

More importantly, **models are interchangeable compute, whereas this accumulated asset belongs to me.** If it remains decoupled from any specific model, I can use one model today and switch to a stronger one tomorrow—mount this asset, and the new model hits the ground running on day one like a seasoned collaborator who has worked with me for years.

---

## What Is an Evolving Skill?

To avoid repeatedly explaining context and rules, the prevailing approach today is to use Skills (or various system prompts and rule files). However, most existing Skills are **Prescribed Skills**—written in advance and handed directly to the AI for execution. Their limitation is obvious: **they are static and do not improve with use.** Whether you run a Prescribed Skill ten times or a hundred times, it remains frozen in the exact state it was first authored. It will not patch its own edge cases after hitting a snag, nor will it adapt to real-world standards after repeated user corrections. Yet in complex professional work, the most valuable tacit knowledge is rarely specifiable up front; it only surfaces through sustained collaboration and trial and error.

**Evolving Skill** is proposed to break this limitation. In essence, it transforms a static Prescribed Skill into a self-iterating, specialized memory system:

- It preserves the core strengths of traditional Skills—structured, directly actionable for guiding AI execution, with clear operating rules;
- At the same time, it gains the ability to grow through practice—absorbing feedback, distilling experience, and resolving conflicts over ongoing collaboration, allowing scattered memories to organically emerge into an increasingly mature and reliable capability asset.

---

## Three Core Mechanisms for Cultivating Evolving Skills

Saving chat logs indiscriminately only yields bloated "conversation quotes," never an `Evolving Skill`. Over time, outdated facts, contradictory decisions, and one-off process fragments turn a memory store into noise that degrades model performance. For a memory system to organically grow high-quality `Evolving Skills`, three core mechanisms are essential:

### 1. Salience Filtering and Structured Reflection

Everyday conversations are filled with low-density small talk and transient chatter. Information truly worth entering the memory system is concentrated in three types of high-salience events:

- **Negative-Feedback Corrections**: When an output is explicitly rejected or corrected by the user, the root-cause analysis and the corrected approach carry exceptionally high informational value.
- **Positive-Feedback Acceptance**: When a complex task passes verification and is adopted, redundant trial-and-error noise should be stripped away, preserving only the *applicable preconditions + effective strategy + verified conclusion*.
- **In-Practice Skill Application**: This approach does not reject traditional Prescribed Skills—on the contrary, combining `Evolving Skills` with traditional Skills accelerates the distillation of your own personalized Skills. When an Agent invokes an existing Skill on real-world tasks, the specific entries that prove effective and the localized adjustments discovered in practice should flow back into memory as new nourishment.

This filtering logic echoes findings in both neuroscience and AI research. Neuroscientist **James L. McGaugh (2004)** proposed the **amygdala memory modulation hypothesis**, showing that the amygdala acts as a modulator that prioritizes and strengthens consolidation in other brain regions whenever an experience involves high arousal or strong positive/negative feedback. In AI research, **Noah Shinn et al. (2023)** demonstrated a parallel path with **Reflexion**—without updating model weights, generating natural-language reflections on failure trajectories and storing them in memory enables Agents to avoid repeating mistakes in subsequent trials. Accordingly, the basic unit of memory distillation should not focus solely on raw conversational excerpts, but rather emphasize structured practical reflections: `Applicable Context & Preconditions → Action or Lesson → Distilled Conclusion & Rule`.

### 2. Anti-Decay Mechanisms via Temporal Attenuation and Bi-Temporal Evolution

The greatest threat to long-term memory is temporal decay: facts, technical standards, and user preferences change over time. Relying solely on an LLM to subjectively guess the lifespan of a memory during a single conversation is inherently unstable. A more reliable approach establishes deterministic lifecycle and conflict-resolution mechanisms:

- **Spaced Repetition and Probationary Promotion**: Newly distilled experiences enter a "probation" state by default with a relatively short active half-life. Only when a memory is repeatedly recalled and validated across different days and tasks without being overturned does it automatically promote into a durable rule. This echoes German psychologist **Hermann Ebbinghaus's (1885)** foundational findings on the **forgetting curve and the spacing effect**, where distributed retrieval across separate time intervals dramatically extends retention.
- **Natural Decay of Memory**: Ordinary experiences that go unused for long periods decay naturally along their half-life, with their retrieval weight gradually lowered to a minimal floor. Unlike the human brain, which may permanently forget, digital systems possess a decisive advantage: **they never truly have to forget**. Low-weight memories are neither physically deleted nor permanently disabled; they simply stop crowding the active context window during unrelated conversations. Should a highly relevant scenario or explicit query arise in the future, they can still be accurately awakened and re-weighted.
- **Non-Destructive Bi-Temporal Evolution**: To handle contradictory facts over time, systems can draw on the **bi-temporal** approach introduced by **Zep / Graphiti (2025)**, distinguishing between *when a fact is valid in the real world* and *when it was recorded in the system*. When a new conclusion supersedes an older fact, the system allows non-destructive modification and evolution—marking the outdated version as superseded while preserving the lineage, ensuring that only one authoritative version exists in active memory at any time.

### 3. Periodic External Consolidation and Skill Crystallization

When an AI Agent works continuously in a specialized domain, tasks inevitably intersect with adjacent domains or unrelated categories. Leaving all experiences piled together in place quickly dilutes focus with cross-domain noise, making a Skill less specialized over time.

Therefore, periodic external reorganization of the entire memory store and newly distilled Skills—decoupled from live conversations—is essential. This phase serves two core purposes: first, **unified curation and de-noising**, sorting cross-domain experiences back into their proper boundaries to preserve the domain purity of each Skill; second, **abstraction and crystallization**, where a critical mass of validated, durable experiences in a given area is stripped of transient context and crystallized into a new `Evolving Skill`—or folded into an existing, incomplete one. Crucially, these `Evolving Skills` emerge organically from your everyday usage, and through periodic reorganization, scattered lessons are transformed into rigorous operating procedures and boundary constraints.

This separation of live execution and periodic external reorganization also finds supporting parallels in neuroscience and AI. Neuroscientists **Susanne Diekelmann and Jan Born (2010)** reviewed how the brain replays, denoises, and reorganizes short-term memory traces offline during sleep before integrating them into long-term structured neocortical networks. In AI, **Guanzhi Wang et al. (2023)** demonstrated with **Voyager** how an Agent can iteratively refine imperfect skills based on execution feedback and accumulate them into a retrievable, reusable Skill Library. While engineered systems are not identical to biological brains, the direction of periodically reorganizing and crystallizing experience externally is closely aligned.

---

## Closing Thoughts

Looking back, designing these memory maintenance mechanisms is not about building complexity for its own sake.

The only thing I truly care about is this: when I spend hundreds of hours refining professional work alongside an AI, the thinking, corrections, and shared understanding built during those hours should not evaporate the moment a chat window closes. They should accumulate gradually and organically emerge from scattered practical lessons into my own **`Evolving Skill`**.

Foundation models will continue to evolve and replace one another. Yet an `Evolving Skill` that grows with your usage and aligns ever more closely with your professional standards is a personal asset that endures across model generations.

These are my current reflections and theoretical notes from building my own personal AI tools. I am sharing them here to invite discussion, critique, and real-world validation.

---

## References

**AI Agent Memory & Skill Evolution**
1. Wang, G., Xie, Y., Jiang, Y., Mandlekar, A., Xiao, C., Zhu, Y., Fan, L., & Anandkumar, A. (2023). *VOYAGER: An Open-Ended Embodied Agent with Large Language Models.* arXiv:2305.16291.
2. Shinn, N., Cassano, F., Gopinath, A., Narasimhan, K., & Yao, S. (2023). *Reflexion: Language Agents with Verbal Reinforcement Learning.* Advances in Neural Information Processing Systems (NeurIPS 2023).
3. Rasmussen, P., Paliychuk, P., Beauvais, T., Ryan, J., & Chalef, D. (2025). *Zep: A Temporal Knowledge Graph Architecture for Agent Memory (Graphiti).* arXiv:2501.13956.

**Cognitive Psychology & Neuroscience**
4. Ebbinghaus, H. (1885). *Über das Gedächtnis: Untersuchungen zur experimentellen Psychologie* (*Memory: A Contribution to Experimental Psychology*). Leipzig: Duncker & Humblot.
5. McGaugh, J. L. (2004). *The amygdala modulates the consolidation of memories of emotionally arousing experiences.* Annual Review of Neuroscience, 27(1), 1–28.
6. Diekelmann, S., & Born, J. (2010). *The memory function of sleep.* Nature Reviews Neuroscience, 11(2), 114–126.
