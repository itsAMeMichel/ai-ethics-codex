# AI Ethics Codex — A Practical Guide for IT Professionals

This guide is for software engineers, DevOps engineers, data scientists, QA engineers, and technical leads who use AI tools in their daily work. It distills 2026 research on AI's cognitive and psychological effects into principles you can actually apply — not abstract ideals, but concrete guidance for the decisions you make every day with Copilot, ChatGPT, Claude, and similar tools.

## The Nine Commandments of AI Use

**I.** Thou shalt not let AI output touch the world without a human mind between them.

**II.** Thou shalt form thine own judgment before thou askest the machine for its.

**III.** Thou shalt practice the skills that AI makes easy to forsake — lest thou lose them entirely.

**IV.** Thou shalt not worship velocity. Quality is the only measure that endures.

**V.** Thou shalt be honest about AI's hand in thy work — with thy colleagues, thy clients, and thyself.

**VI.** Thou shalt not feed the machine what is not thine to give.

**VII.** Thou shalt guard thy wellbeing as a professional obligation, not an afterthought.

**VIII.** Thou shalt not grant an agent powers beyond the task it is set to do.

**IX.** Thou shalt not mistake the machine's confidence for objectivity — it knows only what it has been shown.

---

## How to Use This Guide

Start with the principles to understand the "why." Then use the do's and don'ts under each one as a daily reference when you're unsure about a specific situation. This isn't a rulebook or a compliance checklist — it's a thinking tool. When you're about to do something with AI and feel uncertain, find the relevant principle and check the guidelines.

## Contents

1. [Human Oversight](#1-human-oversight)
2. [Critical Thinking Preservation](#2-critical-thinking-preservation)
3. [Skill Maintenance](#3-skill-maintenance)
4. [Cognitive Load Management](#4-cognitive-load-management)
5. [Quality Over Speed](#5-quality-over-speed)
6. [Transparency](#6-transparency)
7. [Data & Privacy](#7-data--privacy)
8. [Wellbeing First](#8-wellbeing-first)
9. [Agentic AI](#9-agentic-ai)
10. [Team & Organizational Dynamics](#10-team--organizational-dynamics)
11. [Equity & Bias](#11-equity--bias)

---

## 1. Human Oversight

**Every AI output should pass through a human mind before it affects the real world.**

### Why This Matters

When AI generates an email reply, a code commit, or a deployment script, there's a strong temptation to let it flow straight through — the output looks right, and reviewing it feels like wasted time. But AI models produce plausible-looking output that can be subtly wrong in ways that are hard to catch at scale. An auto-merged PR might introduce a security flaw. An auto-sent email might commit you to something you didn't intend. AI-assisted workflow research consistently shows that removing human review doesn't just risk individual errors — it creates systemic failure modes where mistakes compound before anyone notices [1].

### Guidelines

#### In Daily Workflow

#### Do
- Review every AI-generated ticket description, comment, or Slack response before posting — AI replies in engineering contexts have a habit of sounding authoritative on things it got subtly wrong. A confident-sounding answer to a question in a team channel can send colleagues down the wrong path for hours.
- Manually verify AI-summarized standup notes, sprint retrospectives, or incident timelines against your own knowledge of what happened — AI summaries flatten disagreements, omit the unresolved decision that was actually the point, and drop the context that only people in the room understood.
- Set up explicit approval gates for any AI-automated workflow — if AI can trigger an action (opening a ticket, posting a status update, merging code, updating documentation), require a human sign-off step. Systemic failures compound when automated steps chain together without checkpoints [1].
- Spot-check AI-generated estimates, scope breakdowns, and sprint plans against your own understanding of the work — AI doesn't know which part of the codebase is a minefield, which dependency is unstable, or which "two-hour task" will take two days because of an undocumented constraint.
- Review AI-generated release notes and changelog entries before they go out — they confidently omit breaking changes, mischaracterize what a fix actually does, and occasionally attribute changes to the wrong issue entirely.

#### Don't
- Post AI-generated responses to technical questions in team channels without reading them first — an incorrect answer delivered with confidence erodes trust and wastes the time of everyone who acts on it.
- Let AI triage or re-prioritize your backlog without sanity-checking the result — it doesn't know that the low-priority ticket is actually blocking a key customer, or that the "quick win" at the top requires a refactor nobody has time for.
- Chain multiple AI-automated steps together without a human review point between them — each step's small error rate multiplies, and by the time you notice, the damage is already downstream.
- Accept AI-generated documentation or wiki updates without verifying the technical accuracy — stale or wrong documentation gets treated as ground truth by the next engineer who reads it, and by then the original mistake has propagated.

#### In Code & Engineering

#### Do
- Review every AI-generated pull request line by line as if a junior developer wrote it — AI produces code that compiles and looks reasonable but may mishandle edge cases, introduce subtle security flaws, or misunderstand your domain constraints in ways that only careful human review catches.
- Run AI-generated code through your existing test suite before merging, and verify that any new tests actually test the right behavior — AI-generated tests often assert that the code does what it does rather than what it should do, which means they pass today and hide bugs forever.
- Set up CI checks that flag large AI-generated diffs for mandatory review — when a single AI session produces hundreds of lines, the risk of a compounding error buried deep in the diff goes up sharply. Auto-merge on green tests isn't enough when the tests themselves may be AI-generated.

#### Don't
- Auto-merge AI-generated PRs even when tests pass — systemic failure modes emerge when AI-written code and AI-written tests both share the same blind spots. A human reviewer catches the category of mistake that automated checks structurally miss.
- Trust AI-generated tests without verifying they test the right behavior — an AI will happily write a test that asserts the function returns exactly what the current implementation returns, which is a tautology, not a test.
- Deploy AI-generated infrastructure changes without understanding every line — a Terraform plan or Kubernetes manifest that "looks right" can misconfigure networking, permissions, or scaling in ways that only surface under production load, and by then the blast radius is real.

---

## 2. Critical Thinking Preservation

**Use AI to inform your thinking, not to replace it.**

### Why This Matters

A randomized controlled trial on AI-assisted coding found a 17% drop in code comprehension when developers accepted AI suggestions without engaging critically [3]. The pattern is insidious: you read the AI's output, it looks reasonable, you accept it, and over time you stop forming your own judgment first. This isn't about AI being wrong — it's about your reasoning muscles weakening from disuse. When you stop thinking before the AI answers, you lose the ability to evaluate whether the answer is actually good. The result is a developer who can ship code but can't explain why it works.

### Guidelines

#### In Daily Workflow

#### Do
- Form your own opinion or outline before asking AI — even thirty seconds of thinking first keeps your reasoning sharp. One trial found a 17% comprehension drop when people skipped this step consistently [3].
- Use AI to challenge your thinking, not to replace it — ask it to poke holes in your plan, argue the opposite side, or list what you might be missing. That's augmentation; asking "what should I do?" is abdication.
- Re-read AI summaries with a critical eye for what was left out — AI compresses aggressively and drops nuance. Ask yourself: what context did it flatten? What dissenting view did it erase?
- Draft your own version of key communications before letting AI polish them — the thinking you do during drafting is where your judgment develops. Outsource the editing, not the reasoning.
- When AI frames a problem, pause and ask whether that framing is actually right — AI picks the most common framing from its training data, which may not fit your specific situation at all.

#### Don't
- Ask AI "what should I do?" as your first step on any problem — you're training yourself to wait for instructions instead of developing judgment. Start with your own analysis, then use AI to refine it.
- Accept AI's framing of a problem without questioning it — if AI says "this is a performance issue," verify that before going down that path. Misframed problems lead to wasted effort no matter how good the solution is.
- Use AI-generated talking points in a meeting without understanding the reasoning behind them — when someone asks a follow-up question, "the AI said so" isn't an answer, and you'll lose credibility fast.
- Let AI make decisions in your workflow that you should be making yourself — choosing which bugs to fix first, which feedback to act on, or how to prioritize your week are judgment calls that atrophy when delegated.

#### In Code & Engineering

#### Do
- Sketch your architecture on a whiteboard or in notes before asking AI to implement it — the act of designing the system yourself is where you develop the judgment to evaluate whether AI's implementation actually fits. Skipping this step is how the 17% comprehension drop starts [3].
- Explain AI-generated code to yourself before accepting it, line by line if needed — if you can't walk a colleague through why this approach works and what tradeoffs it makes, you don't understand it well enough to own it in production.
- Use AI to explore alternative approaches after you've formed an initial design — asking "what are other ways to solve this?" is valuable only when you have your own approach to compare against. Without that anchor, you'll just accept whatever sounds most confident.

#### Don't
- Accept AI-generated code you can't explain to a colleague — the debugging skill gap widens every time you merge code you don't fully understand. When that code breaks at 2 AM, you'll be starting from zero.
- Let AI make architectural decisions without understanding the tradeoffs — AI defaults to common patterns from its training data, which may be wrong for your scale, your constraints, or your team's ability to maintain the result. A microservices suggestion for a two-person team is a real example of this.
- Skip the "why does this work?" step when AI-generated code passes tests — this is the vicious cycle: you stop asking why, your comprehension drops, you become less able to evaluate the next suggestion, and you delegate even more. Break the cycle by always understanding before you ship.

---

## 3. Skill Maintenance

**Actively practice the skills that AI makes easy to skip.**

### Why This Matters

AI tools are exceptionally good at the tasks that build foundational skills: writing code from scratch, debugging without hints, designing architectures, crafting clear prose. When you offload these consistently, you don't just save time — you stop developing. Abilities you don't exercise atrophy, and the effect accelerates when AI provides a convenient bypass [3]. Deskilling is not easily tracked and there are no clear organizational supports for workers affected by it — the International AI Safety Report 2026 notes that evidence in this area is still developing and that the profession lacks established frameworks for detecting or reversing the trend [7]. The risk isn't that AI replaces you today; it's that in two years you can't do the job without it, and you've lost the judgment that comes from deep practice.

### Guidelines

#### In Code & Engineering

#### Do
- Write code from scratch regularly — at least once a week, pick a task and implement it without AI assistance. Treat it the way a musician treats scales: not because it's efficient, but because it keeps your fundamentals sharp. Skill atrophy is gradual enough that you won't notice it until you can't do something you used to find easy.
- Debug problems manually before asking AI for help — step through the code, read the stack trace, form a hypothesis. Using AI to skip the reasoning process degrades your skills, while using it to deepen your understanding after you've engaged doesn't [3].
- Do code review as a genuine learning exercise, even when AI could summarize the changes for you — reading other people's code is one of the best ways to learn patterns, idioms, and approaches you wouldn't discover on your own. Letting AI pre-digest it robs you of that exposure.
- Implement small utilities and scripts by hand instead of generating them — the "trivial" tasks are exactly where muscle memory and language fluency develop. If you can't write a file parser or a database query without AI, that's a signal, not a convenience.

#### Don't
- Use AI for every coding task, including the trivial ones that build muscle memory — autocompleting a for loop feels harmless, but when you stop writing basic constructs yourself, you lose fluency in the language you work in every day.
- Skip manual debugging entirely and jump straight to "AI, why is this broken?" — you're trading a skill you'll need in production incidents for a shortcut that only works when you can describe the problem well enough for AI to help, which requires the debugging skill you're losing.
- Let AI write all your tests — test design requires you to think about what could go wrong, which edge cases matter, and what the contract of your code actually is. Outsourcing that thinking means you understand your own code less with each passing sprint.

#### For Your Career

#### Do
- Schedule regular "no-AI" deep work sessions — block time each week where you solve problems entirely on your own. This isn't nostalgia; it's maintenance. Skill atrophy is invisible until you need a skill and it's gone.
- Track which skills you're actively exercising versus outsourcing to AI — keep a simple log for a month. If you notice entire categories (debugging, architecture, writing) shifting to the "AI does this" column, that's a trend worth reversing before it becomes a gap.
- Invest in understanding fundamentals that outlast any specific tool — programming concepts, system design principles, and problem-solving approaches will transfer across whatever tools exist in five years. The specifics of today's AI tools won't.

#### Don't
- Let AI convenience stop you from learning new skills the hard way — the struggle of learning is where competence develops. If you only learn things AI can't already do, you'll find that list shrinking fast.
- Ignore the feeling of "I couldn't do this without AI" — that's an early dependency signal, not a sign that you've found a great tool. METR found that 30–50% of developers avoided tasks without AI, and some refused to work without it even when offered financial incentives — dependency developed faster than anyone expected [4][5].
- Measure your value solely by output speed — if the only thing you're faster at is producing more volume, you're in a vicious cycle where AI handles the thinking and you handle the prompting. Your value as a professional comes from judgment, not throughput.

---

## 4. Cognitive Load Management

**Recognize when AI interaction is draining you, and set limits before it becomes a problem.**

### Why This Matters

"AI Brain Fry" — the cognitive exhaustion from sustained AI-assisted work — affects roughly 14% of heavy AI users [2]. The mechanism is counterintuitive: AI tools are supposed to reduce cognitive load, but in practice they often increase it. You're now managing your own thinking plus evaluating AI output plus deciding what to delegate plus context-switching between AI and manual work. This constant meta-cognition is taxing in ways that don't feel like "real work," so people push through until they hit a wall.

### Guidelines

#### Do
- Limit the number of AI tools you're actively switching between to three or fewer at a time — research shows a sharp cognitive cliff beyond this point [2]. Having Copilot, a chat assistant, and an AI code reviewer open simultaneously is already a lot; adding a fourth meaningfully increases error rates.
- Take a real break when you notice cognitive fog, difficulty concentrating, or a "buzzing" feeling that you can't quite name — these are documented symptoms of AI-related cognitive exhaustion, not just tiredness. About 14% of heavy AI users report them [2], and pushing through makes it worse, not better.
- Batch your AI interactions instead of maintaining a constant back-and-forth — do a focused AI session, then work independently for a while. Constant switching between "asking AI" and "doing the work" fragments your attention in ways that accumulate across the day.
- Track your AI usage patterns alongside how you feel at the end of the day — even a brief mental check-in ("Am I more drained than this day's work should warrant?") helps you spot the pattern before it becomes chronic. Decision fatigue from AI overuse shows up as struggling with simple choices by late afternoon — what to eat, which task to do next, whether an email is worth sending.

#### Don't
- Push through cognitive fatigue because it doesn't feel like "real work" — evaluating AI output, deciding what to delegate, and managing the gap between what AI produced and what you need is genuinely taxing mental labor. The 33% increase in decision fatigue among heavy AI users is real, and ignoring it leads to the 39% increase in errors that follows [2].
- Use AI during every spare moment — waiting for a build, sitting in a dull meeting, commuting. AI tools eliminate the natural pauses where your brain consolidates learning and recovers from focused work [1]. Those pauses aren't wasted time; they're cognitive maintenance.
- Treat the urge to "just ask AI one more thing" as harmless — this is the same pattern as "just one more email" or "just one more scroll." If you notice yourself reaching for an AI tool reflexively rather than intentionally, that's a signal to step back.
- Ignore the mid-afternoon wall — if you're three hours into heavy AI-assisted work and you realize you've been re-reading the same AI response without absorbing it, or you're accepting suggestions without really evaluating them, stop. Close the AI tools, take a walk, do something manual. The quality of your judgment at that point is lower than you think, and continuing just generates work you'll need to redo tomorrow.

---

## 5. Quality Over Speed

**Resist the pressure to ship faster just because AI makes it possible.**

### Why This Matters

AI tools can dramatically increase your output velocity — more PRs, more features, more code per day. But research on work intensification found that this speed increase often translates into higher expectations rather than recovered time [1]. You don't get to go home early; you're expected to produce more. The result is a cycle where quality drops, technical debt accumulates, and burnout rises — all while metrics look great because the team is "shipping faster." Speed without quality isn't productivity; it's deferred pain.

### Guidelines

#### Do
- Measure quality metrics alongside velocity — track bug rates, rollback frequency, and post-merge issues per PR, not just PRs shipped per sprint. Harness data shows teams using AI shipped 51% more quality problems and saw 53% more security incidents [6], which means raw throughput numbers are hiding real cost.
- Push back when AI-driven speed increases lead to more tickets rather than better work — if your team's velocity doubled but the sprint keeps growing to fill it, you've gained nothing except a faster treadmill. Speed should buy you time for architecture, testing, and polish, not just more features.
- Treat AI-generated code as a first draft that needs editing — the same way you'd rework a junior developer's PR, restructure the code for readability, verify the error handling, and check that it follows your team's conventions. First-draft code shipped at first-draft quality is technical debt by another name.

#### Don't
- Ship AI-generated code faster than your review process can handle — if your team reviews 10 PRs a day thoroughly and AI lets you open 30, the math doesn't work. Either reviews get shallow or they become a bottleneck everyone learns to route around, and both outcomes hurt quality.
- Use "AI wrote it" as justification for skipping review steps — AI-generated code needs more scrutiny, not less. The failure modes are different from human-written code: plausible but subtly wrong logic, hallucinated APIs, and patterns that work in isolation but break in your specific context.
- Let PR volume become the metric of success — when the team celebrates "we shipped 40% more PRs this quarter," ask what happened to defect rates, on-call pages, and customer-reported bugs. Speed without quality is deferred pain that compounds with interest.

#### Security Quality

AI models are trained on vast amounts of public code, including code with known vulnerabilities. They reproduce insecure patterns — SQL injection via string concatenation, missing authorization checks, hardcoded secrets, unsafe deserialization — because those patterns appear frequently in training data. The model doesn't know they're insecure; it knows they're common. This isn't a failure mode that will be fixed in the next model version; it's a structural property of how the tools work. The effect is measurable at scale: teams using AI coding tools reported 53% more security incidents compared to baseline [6].

#### Do
- Run AI-generated code through a static analysis security scanner (SAST) before merging — don't rely on code review alone to catch injection flaws, insecure dependencies, or secrets in plaintext. Tools like Semgrep, CodeQL, or Snyk catch entire categories of AI-introduced vulnerabilities that human reviewers miss because they look structurally correct.
- Pay particular attention to security-sensitive code paths in AI-generated PRs: authentication, authorization, input validation, encryption, and anything that touches external systems. These are exactly the areas where AI confidently produces plausible-but-wrong code.
- Treat any AI-generated cryptographic implementation with deep suspicion — AI models regularly suggest homebrew crypto, misuse established libraries, or apply algorithms to the wrong problem. If the code touches crypto, it needs review from someone who understands it, not just someone who can read it.

#### Don't
- Assume security tools in CI are a sufficient substitute for understanding the security properties of what you're shipping — automated scanners catch known patterns, not design flaws. An AI-designed access control system that is logically wrong won't be flagged by any scanner.
- Let AI generate secrets management code, token handling, or session logic without line-by-line human review — these areas have the highest blast radius when wrong and the most plausible-looking failure modes in AI-generated code.
- Accept AI's suggestion to "simplify" security checks — AI will often suggest removing validation layers, collapsing permission checks, or eliminating error handling to make code cleaner. In security-sensitive code, that simplification is usually a vulnerability.

---

## 6. Transparency

**Be honest about AI's role in your work.**

### Why This Matters

When a colleague reviews your code, they calibrate their scrutiny based on assumptions about how it was written. Human-written code gets one level of review; AI-generated code deserves another, because the failure modes are different. If your team doesn't know that a design document was AI-drafted, they may trust assertions that were never independently verified. Transparency isn't about credit or blame — it's about giving the people around you the information they need to catch the mistakes that matter.

### Guidelines

#### In Daily Workflow

#### Do
- Mention when a document or communication was substantially AI-assisted — a simple "drafted with AI assistance" in a shared doc header or PR description gives reviewers the context they need to calibrate their scrutiny.
- Flag AI-generated content in shared workspaces — whether it's a design doc, a Slack summary, or a wiki update, make it clear so colleagues know to verify claims and check for hallucinated details rather than treating it as vetted.
- Be upfront about AI's role when discussing work in team settings — if your analysis came from an AI conversation, say so. Your teammates deserve to know which assertions were independently verified and which were AI-suggested.
- Disclose AI involvement when sharing analysis or recommendations with stakeholders — if your cost estimate, risk assessment, or technical recommendation was shaped by an AI conversation, say so. The people acting on your advice need to know which parts were independently verified.

#### Don't
- Present AI-drafted proposals, designs, or analyses as entirely your own work — not because of credit, but because people review human-written and AI-written content differently, and hiding the source undermines their ability to catch mistakes.
- Hide AI use from colleagues who depend on the accuracy of your output — if a teammate bases their work on your AI-generated summary without knowing it, they'll skip the verification that could catch hallucinated facts.
- Let AI post messages or updates on your behalf in team channels without disclosure — your name on a message creates an implicit promise that you stand behind the content and understand it fully.
- Selectively disclose AI use only when it makes you look good — consistency matters. If you credit AI for a clever solution, also disclose it when the output needed heavy editing.

#### In Code & Engineering

#### Do
- Note in PR descriptions which parts were AI-assisted — a simple "AI-generated: service layer and tests; hand-written: migration and config" gives reviewers a map of where to focus their scrutiny. Human-written and AI-generated code have different failure modes, and reviewers deserve to know which they're looking at.
- Flag AI-generated architecture proposals so reviewers calibrate their scrutiny — AI-designed architectures tend to follow popular patterns from training data rather than accounting for your specific constraints. When the team knows a proposal is AI-generated, they'll probe assumptions instead of deferring to apparent confidence.
- Share your AI prompting approach with the team — if you've found effective ways to get better code from AI tools, document them. Transparency about process helps the whole team improve and creates a shared standard for how AI-assisted work gets done.

#### Don't
- Present AI-generated code as hand-written in code reviews — reviewers look for different things in human-written vs. AI-generated code. Human code tends to have logical errors in complex branches; AI code tends to have subtly wrong assumptions and hallucinated API usage. Hiding the source means reviewers apply the wrong lens.
- Hide AI involvement in architecture decisions — if the database choice, the caching strategy, or the service boundary came from an AI conversation, the team needs to know so they can evaluate whether the AI's reasoning applies to your actual constraints, not just the general case.
- Claim credit for AI-generated solutions without acknowledging the tool — this isn't about modesty; it's about maintaining the team's ability to calibrate trust. If colleagues think you hand-wrote an elegant solution, they'll trust similar work from you in the future even when the quality varies.

#### In Client-Facing and Regulated Work

The transparency stakes are higher when the audience is a client, a regulator, or an auditor. These relationships carry implicit or explicit assurances about the nature and rigor of the work. AI involvement doesn't automatically undermine those assurances — but hiding it does.

#### Do
- Disclose AI involvement in deliverables that clients will rely on for decisions — proposals, cost estimates, technical assessments, and architecture recommendations all carry an implied assurance of professional judgment. If AI shaped the substance, say so, so the client can ask the right questions and apply appropriate scrutiny.
- Check whether your professional or contractual obligations require disclosure of AI use — some regulated industries (legal, financial, medical, government contracting) are developing or enforcing rules around AI-generated work product. Know what applies to your context before you ship.
- Ensure audit trails reflect AI's role when working in regulated environments — if your team's code, documentation, or analysis may be subject to audit, the audit trail should accurately represent how the work was produced. "A developer reviewed and approved it" is true but incomplete if AI generated the first draft.

#### Don't
- Present AI-generated compliance documentation, test reports, or security assessments as fully hand-produced artifacts — these documents exist precisely because someone needs to trust their rigor. If an auditor later discovers AI generated them without disclosure, the credibility problem is worse than the original disclosure would have been.
- Use AI to generate legal, regulatory, or contractual language without expert human review and disclosure — AI models hallucinate citations and produce plausible-sounding clauses that may be legally wrong, outdated, or inapplicable in your jurisdiction. The confidence of the output is not a signal of its accuracy.
- Assume that because a client "doesn't ask" about AI use, they don't care — many clients don't yet know to ask. Your obligation is to the professional standard, not to what you can get away with.

---

## 7. Data & Privacy

**Never feed sensitive data into AI tools without understanding exactly where it goes.**

### Why This Matters

AI chat interfaces feel like private conversations, but they're not. Production credentials pasted into a prompt may be stored, logged, or used for model training depending on the tool and its terms of service. PII sent to an AI tool may violate data protection regulations your organization is bound by. Proprietary source code shared for "quick help" may end up in training data that surfaces it to other users. The convenience of pasting real data is never worth the risk — and unlike most security mistakes, you may never know it happened until it's too late.

### Guidelines

#### Do
- Use anonymized or synthetic examples when prompting AI — replace real names, project codes, and identifiers with placeholders before pasting. It takes ten seconds and eliminates the risk entirely.
- Check your organization's AI tool policies before pasting any work content — some tools log prompts, some use them for training, and your company may have rules you haven't read. Know the boundaries before you hit enter.
- Apply the "public forum" test before entering anything into an AI tool — ask yourself: "Would I be comfortable if this appeared on a public website with my name attached?" If not, don't paste it.
- Strip metadata, headers, and identifying information from documents before using them as AI context — even when the content itself seems harmless, metadata like email addresses, internal URLs, and version histories can leak sensitive information.
- Use your organization's enterprise AI tools instead of personal accounts for work content — enterprise agreements typically include data protection terms that consumer accounts don't.

#### Don't
- Paste meeting transcripts containing names and sensitive discussions into AI tools — that transcript includes who said what about whom, strategic plans, and candid opinions that were shared in confidence. AI chat interfaces feel private, but they aren't.
- Share client data, contracts, or proprietary information with AI tools — a "quick summary" of a client contract could expose terms, pricing, or obligations that are legally confidential.
- Use AI to summarize or analyze confidential HR, legal, or financial documents — these carry the highest sensitivity and the worst consequences if exposed. The convenience never justifies the risk.
- Assume that "private mode" or "don't train on my data" settings make AI tools safe for sensitive content — data handling policies change, enforcement is opaque, and even non-training storage creates exposure risk.

#### Shadow AI and Vendor Risk

Shadow AI — employees using personal AI accounts or unapproved tools for work tasks — is one of the most underestimated data risk vectors in organizations today. When someone pastes code or documents into a personal ChatGPT or Claude account because the enterprise version is slower or less capable, that data leaves the organization's control entirely, regardless of your company's AI policy. The risk isn't hypothetical; it's happening in most organizations that haven't explicitly addressed it.

#### Do
- Understand which AI tools your colleagues are actually using, not just which ones are officially sanctioned — if the enterprise tool is slower, less capable, or more cumbersome, people will route around it. Address the gap rather than pretending it doesn't exist.
- Audit third-party tools and integrations for AI features that may be activated by default — many SaaS tools (project management, documentation, communication) have added AI features that process your data without explicit opt-in. Check the settings; the default is often "on."
- Treat AI vendor selection with the same due diligence as any other data processor — review data handling terms, subprocessor lists, training data policies, and breach notification procedures before connecting any AI tool to your systems or data.
- Be aware of fine-tuning and retrieval-augmentation risks — if your organization is customizing AI models with proprietary data (code, documentation, customer records), understand exactly who can query that model and what data can surface in responses. Fine-tuned models can leak training data to users with access to the model.

#### Don't
- Assume your organization's AI policy covers shadow AI — most policies address approved tools and say nothing about what happens when employees use personal accounts. The policy gap is where most real exposure occurs.
- Connect AI tools to production systems, databases, or internal APIs without a security review — AI integrations that can read or write data expand your attack surface in ways that traditional integrations don't, because the AI layer can be prompted to exfiltrate or misuse data in ways that bypass normal authorization controls.
- Overlook AI in your software supply chain — if your dependencies, SDKs, or platforms use AI internally (code analysis, error monitoring, log summarization), your data may be flowing through AI systems you never evaluated. Check what your tools do with your data.

---

## 8. Wellbeing First

**Monitor your relationship with AI tools the way you'd monitor any other occupational health risk.**

### Why This Matters

Research has identified a clinical taxonomy of AI-related stress conditions: AI Technostress, Algorithmic Anxiety, AI-Induced Role Disruption (AIRD), and the burnout cycle that follows chronic AI overuse [10]. These aren't hypothetical — screening frameworks exist because the prevalence is high enough to warrant them. The risk factors include identity erosion (feeling replaceable), work intensification (doing more without rest), and the anxiety of constantly evaluating whether AI is helping or hurting. These effects are subtle, cumulative, and easy to dismiss until they become serious.

### Guidelines

#### Do
- Periodically check in with yourself about how AI is affecting you beyond productivity — are you sleeping worse? More irritable? Feeling a low-grade dread about being replaceable? These are recognized symptoms of AI-Induced Role Disruption, and naming them is the first step toward managing them.
- Talk to colleagues about AI-related stress openly — surveys show a striking split: 52% of IT professionals express surface optimism about AI while 51% report negative feelings when asked in more specific, contextual ways [8]. That gap means most of your coworkers are masking the same concerns you are. Honest conversations break the isolation.
- Set firm boundaries on AI work hours — AI tools make it possible to keep working indefinitely, and AI-driven work intensification is one of the strongest predictors of burnout [1]. The fact that you *can* do more doesn't mean you should. Protect your off-hours the way you would from any other source of overwork.
- Build genuine AI competence through deliberate learning — understanding how these tools actually work, what they're good at, and where they fail is the single strongest protective factor against AI anxiety. AI self-efficacy had the strongest negative association with stress (β=−0.31) [9], meaning the more genuine confidence you develop, the less anxiety you carry.

#### Don't
- Dismiss feelings of professional anxiety as irrational — if you're worried about what AI means for your career, your skills, or your professional identity, that's a reasonable response to a real disruption. Telling yourself "I shouldn't feel this way" doesn't make it go away; it just makes it harder to address.
- Compare your unassisted output to other people's AI-assisted output — this is a recipe for feeling inadequate based on a false comparison. Someone who ships twice as much code using AI isn't twice as productive in any way that matters; they're using a different workflow, not demonstrating superior ability.
- Work longer hours because AI makes it possible — this is the work intensification trap: AI increases your capacity, management fills that capacity with more work, and you end up doing more without recovering more. Burnout data shows a sharp seniority gap — 62% of junior professionals report symptoms versus 38% of C-suite [1] — partly because juniors have less power to set boundaries.
- Isolate yourself with AI tools at the expense of human connection — it's easy to default to asking AI instead of asking a colleague, working alone instead of pairing, or skipping team discussions because you've already "solved it with AI." But human relationships are what protect against burnout, and AI can't replace the trust, perspective, and support that comes from working alongside people who understand your context.

#### AI and Mentorship

One of the quietest long-term effects of AI adoption is its disruption of how technical knowledge transfers between people. Senior engineers teach through pairing, code review feedback, war stories, and the back-and-forth of debugging together. When juniors increasingly route their questions to AI instead of people, and seniors increasingly review AI-written code instead of teaching through code review, both sides lose something the profession depends on.

This isn't an argument against using AI in learning — AI can be an excellent tutor. But the judgment, context, and professional relationships that develop through human mentorship can't be replicated by a language model. A junior who has never worked closely with a senior engineer doesn't just miss technical knowledge; they miss how experienced engineers approach uncertainty, communicate about risk, and make tradeoffs under pressure.

#### Do
- Deliberately maintain mentorship relationships even when AI can answer the same technical questions faster — the value of mentorship isn't the answer, it's the relationship, the judgment transfer, and the professional context that comes with it.
- As a senior engineer, continue doing code reviews that teach, not just reviews that approve or reject — AI can flag syntax issues; only you can explain why an architectural choice is wrong for this team's scale and history.
- When you learn something important from an AI interaction, share it with your team in a human context — retell it, explain it, discuss it. This is how team knowledge stays social rather than siloed in individual AI conversation histories.
- If you're a junior engineer, still ask senior colleagues questions that AI could answer — the goal isn't just the answer, it's building the relationship and developing judgment through conversation with someone who has context you don't have yet.

#### Don't
- Let AI replace the informal learning infrastructure of your team — the "quick question" culture, pair programming, post-incident reviews, and informal design discussions are where tacit knowledge lives. AI doesn't participate in those; it can only answer what you already know to ask.
- Assume juniors are developing well just because their output looks good with AI assistance — output quality with AI tools is not the same as skill development. The Anthropic RCT found that developers who delegated code generation to AI scored below 40% on comprehension tests, versus 65%+ for those who used AI conceptually — and the widest gap was in debugging skills [3]. Check whether team members can explain their work, debug independently, and handle novel problems that AI tools struggle with.
- Skip the post-mortem conversation because AI summarized the incident — the human debrief is where teams build shared mental models, identify systemic issues, and develop the judgment to prevent the next incident. A summary isn't a substitute.

Watch for the gradual slide from "AI makes me more productive" to "I can't work without AI." The warning signs are subtle: you feel anxious when an AI tool is unavailable, you avoid tasks where AI can't help, you start measuring your worth by how well you prompt rather than how well you think. If you notice this pattern, it's not a failure — it's a signal to deliberately rebuild your unassisted confidence, reconnect with colleagues, and remember that your value comes from your judgment and experience, not from your access to tools.

---

## 9. Agentic AI

**Apply stricter controls when AI can take actions, not just produce text.**

### Why This Matters

Most AI use today is conversational: you ask, the AI answers, you decide what to do with the output. Agentic AI is different — it acts. An AI agent can browse the web, write and execute code, send emails, open pull requests, modify files, call APIs, and chain these actions together without a human in the loop between steps. The productivity gains are real, but the failure modes are categorically different. A bad suggestion in a chat is easy to ignore; an agentic mistake that deletes files, commits broken code, or sends an unauthorized email may be irreversible before you notice it happened. METR's developer productivity research found that agentic AI is already changing the types of tasks developers attempt and how they scope their work — the shift from conversational to agentic is underway faster than governance frameworks are adapting [5].

The principles in this codex — human oversight, critical thinking, quality over speed — all apply to agentic AI, but they require more deliberate enforcement because the speed and autonomy of agents make it easy for errors to compound faster than humans can intervene.

### Guidelines

#### Do
- Define explicit boundaries for every AI agent before deployment — what systems can it read? What can it modify? What actions require human approval before execution? Document these limits and enforce them technically, not just by policy. An agent that has access to everything it might ever need is an agent that can cause unbounded damage when it makes a mistake.
- Require human confirmation for any irreversible action — deleting data, sending external communications, merging code, deploying to production, modifying permissions, or spending money should all require explicit approval. The speed benefit of full autonomy isn't worth the blast radius of an unchecked mistake.
- Implement comprehensive logging for all agent actions — you need to be able to reconstruct exactly what an agent did, in what order, and why, when something goes wrong. Treat agent action logs with the same seriousness as production system logs.
- Test agents in sandboxed environments before giving them access to real systems — an agent's behavior in a controlled test is not reliable evidence of its behavior in an environment it wasn't tested in. Test with realistic data and realistic access patterns.
- Set scope limits proportional to the task — an agent that summarizes docs doesn't need file system write access. An agent that files bug reports doesn't need deployment credentials. Minimum necessary access is as important for AI agents as it is for human accounts.

#### Don't
- Give agents broad permissions because it's convenient — the extra setup required to scope permissions precisely is the security control. Skipping it is the equivalent of running production services as root because it's easier.
- Assume an agent will behave consistently across different inputs and contexts — AI agents can exhibit dramatically different behavior when encountering edge cases, ambiguous instructions, or inputs that differ from what they were tested with. The same agent that works reliably for 95% of inputs may behave in surprising ways for the remaining 5%.
- Chain multiple agents together without human checkpoints between them — multi-agent pipelines multiply the error rate of individual agents and can cause failures that are difficult to trace. Each handoff between agents is a point where incorrect context or a subtle mistake can amplify into a larger problem downstream.
- Deploy agents that handle sensitive data without understanding the data governance implications — agent memory, intermediate storage, and logs may persist sensitive data in ways that violate your privacy obligations. Understand exactly where data flows and where it rests.
- Trust an agent's self-reported confidence or status — agents will report success when they have completed the steps they were given, not when the outcome is actually correct. Always verify outcomes independently, especially for consequential tasks.

#### When Something Goes Wrong

Plan for agent failures before they happen, not after. Define recovery procedures: How will you identify that an agent has misbehaved? How will you roll back its actions? Who is responsible for reviewing its behavior? The time to answer these questions is during design, when you still have options, not during an incident, when you don't.

---

## 10. Team & Organizational Dynamics

**Make deliberate choices about how AI adoption affects your team's culture, knowledge, and structure.**

### Why This Matters

Most AI ethics guidance focuses on individual behavior, but AI adoption is reshaping teams and organizations in ways that aren't visible in any individual's workflow. When most of a team's code comes from AI, knowledge stops accumulating collectively — it sits in individual prompt histories and AI context windows that disappear when the conversation ends. When hiring decisions favor "AI productivity" over fundamentals, teams lose the depth they need for the problems AI can't solve. When velocity becomes the dominant metric, the slower work of architecture, documentation, and team development gets crowded out. Research identifies this as a leading indicator of what it calls a "junior talent pipeline crisis" — entry-level training grounds disappear as AI handles the tasks that once built foundational skills [1][6]. These are organizational failure modes, and they require organizational responses.

### Guidelines

#### For Team Leads and Technical Leads

#### Do
- Establish team-level norms for AI use before individuals develop ad hoc habits — teams that develop shared practices early (what to disclose in PRs, when to use AI vs. work independently, how to handle AI-generated tests) avoid the inconsistency and trust problems that come from individual variation.
- Measure team health indicators alongside AI productivity metrics — knowledge concentration (does only one person understand a system?), bus factor, onboarding time, and the ability of junior engineers to work independently are leading indicators of whether AI is strengthening or hollowing out your team.
- Create explicit space for slow work — architecture discussions, documentation sprints, design reviews, and post-mortems all take time that AI-driven velocity pressure tends to eliminate. Protect this time explicitly, because it won't protect itself.
- Include AI tool policies in onboarding — new team members need to understand not just how to use AI tools but how your team uses them, what the norms are around disclosure, and what work should be done independently. This is part of professional development, not just tooling setup.

#### Don't
- Measure team performance primarily by output volume during AI adoption — this creates pressure to ship AI-generated work faster than it can be reviewed, and it systematically disadvantages team members who use AI to improve quality rather than to increase quantity.
- Assume AI-driven productivity gains are evenly distributed across your team — team members with stronger fundamentals tend to get more leverage from AI tools; those with weaker foundations sometimes get less [3]. Watch for growing skill gaps that a speed-focused metric won't reveal.
- Let AI tools become a substitute for team communication — standups where everyone reports "the AI handled it," design discussions that skip because "we just asked AI," and retrospectives that produce AI-generated action items without human deliberation are all symptoms of a team losing its shared context and judgment.

#### For Organizations

#### Do
- Treat AI tool selection as a governance decision, not a procurement decision — the tools your organization uses for AI determine what data leaves your control, what vendors have access to your intellectual property, and what failure modes you're exposed to. These are governance questions with legal, security, and strategic implications.
- Invest in AI literacy across the organization, not just in technical teams — product managers, designers, legal, finance, and operations staff are all making decisions about AI tools and AI-assisted work. Ensuring they understand the principles in this codex — even in condensed form — reduces organizational risk across all functions.
- Create feedback channels for employees to raise AI-related concerns without fear — people closest to the work notice problems first: data being handled inappropriately, AI errors slipping through, quality degradation, or team dynamics being damaged. They need a safe way to raise these issues.

#### Don't
- Use AI adoption as justification for reducing headcount before understanding the actual skill requirements of the new workflow — AI shifts the nature of work, it doesn't eliminate the need for human judgment. Organizations that cut teams based on AI productivity projections typically discover the projections were wrong under conditions that require experienced human expertise.
- Make AI tool mandates without consulting the people who will use them — tools imposed without input tend to generate workarounds, shadow usage, and resentment. The people doing the work have the most accurate view of where AI helps and where it creates problems.

---

## 11. Equity & Bias

**Take responsibility for the fairness of AI outputs that affect people.**

### Why This Matters

AI models are trained on historical data that reflects historical patterns — including historical inequities. A model trained on code from public repositories reflects the demographics of who has historically contributed to public repositories. A model trained on hiring data reflects the patterns of who was historically hired. When these models are used to write code, evaluate candidates, generate documentation, or make recommendations, they don't just reproduce historical patterns — they can amplify and legitimize them. As the engineer using the tool, you are in the last position to catch these issues before they affect real people.

This principle is particularly important for IT professionals because technical decisions often carry an aura of objectivity that makes bias harder to challenge. "The algorithm decided" or "the AI suggested it" can function as a shield against scrutiny that a human judgment call would not receive. That shield is exactly what makes uncritical AI use a fairness risk.

### Guidelines

#### Do
- Test AI-generated code and systems that affect people for disparate outcomes across demographic groups — this is especially important for anything involving recommendations, scoring, filtering, or access decisions. A system that works correctly on average can still be systematically worse for specific groups.
- Be skeptical of AI suggestions in hiring, performance evaluation, and compensation contexts — these domains have well-documented AI bias problems, and the consequences of getting them wrong are serious for the people affected. Treat AI as one signal among many, not as an objective input.
- When using AI to generate user-facing content (documentation, error messages, UI copy, support responses), check whether the output is accessible and culturally appropriate for your actual user base — AI defaults to the majority case in its training data, which may not reflect your users' languages, contexts, or needs.
- Treat bias concerns raised by colleagues as technical issues worth investigating, not as social complaints — if a team member says "this AI-generated output doesn't work for users with X characteristic," that's a bug report. Investigate it with the same rigor you'd apply to any other defect.

#### Don't
- Assume that because AI produced something, it is neutral or objective — AI outputs reflect the patterns in training data, and those patterns reflect the humans and institutions that produced the data. Neutrality is not a property of AI systems.
- Use AI tools to make or heavily influence high-stakes decisions about individuals (hiring, termination, performance rating, access to services) without human review and documented rationale — the consequences of wrong AI decisions fall on the individuals affected, not on the team that deployed the tool.
- Dismiss accessibility considerations as out of scope for AI-assisted development — AI code generation tools will produce inaccessible interfaces by default unless you explicitly specify accessibility requirements. Inaccessibility is a failure that disproportionately affects disabled users; it doesn't become less of a failure because AI caused it.
- Let AI homogenize your team's outputs in ways that erase necessary context — AI tools trained on general patterns will flatten regional, cultural, and domain-specific variation. For products with diverse user bases, this homogenization is a quality problem with equity implications.

---

## About This Guide

This guide is grounded in empirical research on AI's effects on knowledge workers, including studies on productivity, cognitive load, skill development, and psychological wellbeing.

### References

1. Ranganathan, A. & Ye, J. — "AI Doesn't Reduce Work — It Intensifies It." *Harvard Business Review*, Feb 2026. UC Berkeley / HBR. 8-month embedded study, 200-person tech company, 40+ interviews.
2. Bedard, J. et al. — "When Using AI Leads to Brain Fry." *Harvard Business Review*, Mar 2026. BCG & UC Riverside. Survey of 1,488 U.S. workers.
3. Anthropic Research — "How AI Assistance Impacts the Formation of Coding Skills." Jan 2026. Randomized controlled trial with 52 junior engineers.
4. Becker, D. et al. (METR) — "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity." Jul 2025. 16 developers, 246 tasks. RCT.
5. Becker, D. et al. (METR) — "We Are Changing Our Developer Productivity Experiment Design." Feb 2026. Follow-up study: 57 developers, 143 repos, 800+ tasks.
6. Harness — "AI Coding Accelerates Development, DevOps Maturity Isn't Keeping Pace." Mar 2026. Survey of 700 engineering practitioners.
7. Bengio, Y. et al. — *International AI Safety Report 2026*. Feb 2026. 100+ experts, 30+ countries.
8. Hrishikesh, S. — "AI Tooling for Software Engineers in 2026." *The Pragmatic Engineer*, Feb/Mar 2026. Survey of 900+ engineers.
9. — "Why Developers Using AI Are Working Longer Hours." *Scientific American*, Mar 2026.
10. — "The First Signs of Burnout Are Coming From People Who Embrace AI the Most." *TechCrunch*, Feb 2026.
