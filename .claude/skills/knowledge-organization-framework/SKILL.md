---
name: knowledge-organization-framework
description: Organize complex knowledge into substrate (facts), essence (meaning), and expression (documents) to create well-structured, verifiable documentation. Use when you need to decompose existing information, identify gaps, or create audience-specific outputs from organized knowledge.
---

# Knowledge Organization Framework Skill

## What This Does

This framework helps you organize knowledge systematically using three distinct layers:

- **Substrate:** Verifiable facts and observations with provenance
- **Essence:** Interpreted meaning, relationships, and dependencies between concepts
- **Expression:** Documents, decisions, or communications for specific audiences

**Core purpose:** Knowledge organization with separation of concerns, not document writing.

The result: Better-structured understanding that's verifiable, traceable, and adaptable across multiple uses.

**Based on:** [[E-0001 Core Framework Principles]], [[E-0002 Three-Layer Architecture]]

---

## When to Use This Framework

Use this framework when you need to:

- **Decompose existing information** - Break down articles, documents, or conversations to understand what's factual vs. interpretive
- **Identify what's missing** - Systematic cataloging reveals gaps in evidence, voices, or verification
- **Assess information quality** - Measure completeness of claims against supporting evidence
- **Provide constructive feedback** - Generate specific, actionable gaps rather than vague criticism
- **Create multiple outputs** - Same organized knowledge can produce different expressions for different audiences
- **Improve clarity** - Make connections between facts, meaning, and communication explicit

**Example scenarios:**
- Analyzing news articles to separate facts from editorial framing
- Evaluating quality of arguments or research by checking substrate support
- Organizing scattered information before creating documents or making decisions
- Generating feedback on drafts by identifying missing evidence or unsupported claims
- Creating different resumes from one career history, tailored to different roles

**Based on:** [[S-0001 Framework Purpose]], [[S-0002 Resume Use Case]], [[E-0007 Expressions as Decomposable Primary Interface]], [[E-0012 Decomposition Enables Completeness Assessment]], [[E-0013 Gap Identification Through Systematic Decomposition]]

---

## The Three Layers

### Substrate: Verifiable Facts

**What it contains:**
- Observable facts with their context and source
- Data, metrics, specific events, direct quotes
- Both knowledge (things that change) and wisdom (principles that don't)
- Anything someone can independently verify

**Key principle:** Substrate stays factual. No interpretation, judgment, or unsupported claims.

**Examples:**
- "Customer feedback: 5 of 8 interviewees mentioned difficulty with onboarding" (verifiable)
- "Average task completion time: 23 minutes (measured Oct 2025, internal analytics)" (data with source)
- "Statement made by John Smith on Oct 24, 2025: 'We need better tools'" (quote with attribution)

**What's NOT substrate:**
- "Onboarding is too hard" (interpretation - belongs in essence)
- "Customers hate the setup process" (judgment without evidence)
- "Tariffs caused unemployment" (causal claim requiring analysis - belongs in essence unless you have supporting study)

**Watch out for causal language:**
- "X caused Y" often appears factual but is interpretation
- Substrate: "Study by National Bureau of Economic Research found tariffs caused 200,000 job losses" (the study's finding is a fact)
- Essence: "Tariffs caused unemployment to rise" (inferred causation requiring evidence)

**Based on:** [[E-0002 Three-Layer Architecture]], [[E-0006 Observations Opinions and Substrate Integrity]], [[S-0018 Causal Language Obscures Essence Substrate Boundary]]

### Essence: Meaning and Relationships

**What it contains:**
- Claims and principles that interpret substrate facts
- Relationships between concepts and their ordering
- What matters and why
- How things depend on each other
- Patterns identified across multiple substrate items

**Key principle:** Essence must be grounded in substrate. You interpret and combine facts, but don't invent claims.

**Examples:**
- Substrate: "5 of 8 customers reported difficulty; competitor average is 5 minutes, ours is 23"
- Essence: "Onboarding time is a primary adoption barrier. The gap suggests structural issues, not minor friction."

**What essence captures:**
- Meaning: "This gap signals a problem"
- Connections: "These data points together suggest..."
- Relationships: "Concept A depends on understanding concept B first"
- Evolution: Essence claims can be updated as understanding deepens

**Essence reveals organizational choices:**
- How substrate is organized
- Which relationships are emphasized
- What patterns are claimed as significant
- Which comparisons are made

These aren't necessarily biases but ARE choices that shape interpretation.

**Based on:** [[E-0002 Three-Layer Architecture]], [[S-0007 Essence Relationships]], [[E-0011 Essence Layer Makes Organizational Choices Explicit]]

### Expression: Communication

**What it contains:**
- Documents, articles, decisions
- Strategies, action plans, communications
- Anything that puts knowledge to work for a specific purpose and audience

**Key principle:** Expression renders essence for an audience without modifying the essence itself.

**Examples:**
- A decision document recommending onboarding redesign
- A bug report highlighting specific friction points
- A product roadmap prioritizing user experience
- Different resumes from same career history, tailored to different roles

**What matters:**
- Different expressions can come from the same essence (audience-specific)
- If expression reveals essence problems, essence gets updated and expression regenerates
- Expressions are both inputs AND outputs - you can start by decomposing existing expressions

**Based on:** [[E-0002 Three-Layer Architecture]], [[E-0007 Expressions as Decomposable Primary Interface]]

---

## How the Layers Connect

### Substrate → Essence: Interpretation with Verification

**The contract:** Every essence claim must cite substrate. You interpret and combine facts, but don't invent claims.

**What this means:**
- You can draw conclusions from data
- You can identify patterns across multiple facts
- You cannot make claims about facts you haven't included in substrate

**If you get stuck:**
- Making a claim with no substrate support? Either add the substrate or remove the claim.
- Uncertain what substrate supports a claim? Rewrite the claim to be clearer about what it requires.

**Based on:** [[E-0003 Boundary Contracts Between Layers]]

### Essence → Expression: Rendering Without Modification

**The contract:** Expression represents essence accurately for its audience. It doesn't change what essence says, only how it's presented.

**What this means:**
- You can adjust tone, emphasis, and level of detail for your audience
- You can select which parts of essence matter for this expression
- You cannot add new claims or change the meaning

**If expression fails:**
- Expression doesn't solve the problem? Don't patch the expression. Review and update essence, then regenerate.
- Expression feels wrong? The issue is usually in essence clarity, not expression wording.

**Based on:** [[E-0003 Boundary Contracts Between Layers]]

---

## How to Apply This Framework

### Starting Point: Expressions are Normal Input

Everything you interact with is already an expression: articles, documents, conversations, feedback.

**You can start from:**
- Existing expression → decompose into substrate/essence → improve
- Scattered substrate → organize essence → create expression
- Whatever makes sense for your task

**The framework works in both directions.** Decomposing expressions is as valid as creating them.

**Based on:** [[E-0007 Expressions as Decomposable Primary Interface]], [[S-0012 Expressions as Primary Interface]]

### Step 1: Extract or Capture Substrate

**If starting with expression (article, document, conversation):**
- Extract only verifiable facts: data, quotes, specific events, attributable claims
- Note sources and context for each fact
- Watch for opinions disguised as observations - move those to essence

**If starting fresh:**
- Record facts, observations, data, and sources
- Be specific: "5 customers" not "many customers"
- Note context: Where does this fact come from? What are its limits?
- Include one distinct fact per entry

**Example structure:**
```
Fact: 5 of 8 customers mentioned difficulty with setup process
Context: Customer interviews, Oct 2025
Source: Interview notes from product team
```

**Based on:** [[E-0002 Three-Layer Architecture]], [[S-0011 Observation vs Opinion Distinction]]

### Step 2: Extract or Derive Essence

Once you have substrate, identify what it means.

**Do this by:**
- Looking for patterns across facts
- Stating claims that emerge from the facts
- Noting what substrate supports each claim (cite substrate IDs if using structured format)
- Identifying how concepts relate and depend on each other
- Recognizing organizational choices you're making (which facts to emphasize, which relationships to draw)

**Example:**
```
Claim: Onboarding speed is a primary adoption barrier
Supported by: Substrate facts about customer feedback + competitor comparison
Relates to: User retention (faster onboarding → better retention)
Depends on: Understanding that 23-minute baseline is the problem before proposing solutions
```

**Based on:** [[E-0002 Three-Layer Architecture]], [[E-0011 Essence Layer Makes Organizational Choices Explicit]]

### Step 3: Identify Gaps (Critical for Quality)

By systematically cataloging what IS present, gaps in what SHOULD be present become visible.

**Look for:**
- Essence claims lacking adequate substrate support
- Perspectives or voices not represented
- Questions not asked or investigated
- Data that would strengthen (or weaken) essence claims
- Causal claims without supporting analysis
- Unverified assertions stated as facts

**What this reveals:**
- Missing voices become obvious (who wasn't quoted?)
- Unverified claims stand out (what wasn't checked?)
- Evidence gaps become measurable (what data is absent?)

**Example:**
```
Essence claim: "Onboarding is the primary adoption barrier"
Supporting substrate: Customer feedback (5 of 8)
Missing substrate:
  - Competitor comparison (mentioned but not sourced)
  - Churn data linking onboarding to retention
  - Non-customer perspective (people who never started onboarding)
```

**This step is especially valuable for:**
- Self-review before publishing
- Grading or reviewing others' work
- Assessing information quality from external sources
- Providing constructive feedback with specific remediation paths

**Based on:** [[S-0017 Absence Detection Through Presence Cataloging]], [[E-0013 Gap Identification Through Systematic Decomposition]]

### Step 4: Generate or Improve Expression

With substrate and essence organized (and gaps identified), create or improve the output you need.

**Ask yourself:**
- Who is the audience for this expression?
- What is the purpose? (decision, communication, documentation, action)
- Which parts of essence matter for this audience?
- What level of detail is appropriate?
- What gaps should be filled before publishing?

**Then create:**
- The document, decision, communication, or other artifact
- Knowing you can regenerate it if essence changes
- Verifiable back to the substrate and essence that support it

**Based on:** [[E-0002 Three-Layer Architecture]]

---

## Working with the Framework

### Expect Multiple Passes (Iteration is Normal)

Framework application is iterative, not one-and-done:

**First pass:** Capture obvious substrate and main essence claims
**Second pass:** Discover additional substrate, refine categorizations
**Third pass:** Identify gaps, validate essence against substrate

Each pass deepens understanding. Moving items between substrate/essence as you learn is normal and healthy.

**Why iteration occurs:**
- Complex expressions contain layers not all visible simultaneously
- Understanding deepens with engagement
- Later substrate items illuminate earlier ones
- Some "facts" reveal themselves as interpretations on closer inspection

**This is not failure.** Iteration reflects deepening engagement and is a feature of thorough application.

**Based on:** [[S-0019 Framework Application is Iterative]]

### Completeness Over Objectivity

The framework doesn't make your work "objective" (impossible—all organization involves choices). It makes completeness measurable.

**Shift your standard:**
- From: "Is this unbiased?" (unmeasurable, leads to tribal debates)
- To: "Is this complete enough for the claims I'm making?" (measurable, actionable)

**Measurable completeness checks:**
- Do major essence claims have adequate substrate support?
- Are relevant perspectives included (not all, but key stakeholders)?
- Are causal claims supported by analysis or evidence?
- Are limitations acknowledged where substrate is weak?
- Does confidence level match evidence strength?

**Why this matters:**
- Generates specific, actionable feedback ("add X, verify Y")
- Enables comparison across expressions
- Supports constructive criticism instead of just accusation
- Allows appropriate confidence levels for different purposes

**Based on:** [[E-0012 Decomposition Enables Completeness Assessment]]

### Making Absences Visible

A powerful effect of systematic cataloging: missing elements become obvious.

When you list all sources quoted, missing voices stand out.
When you list all verified claims, unverified assertions stand out.
When you enumerate substrate, gaps in evidence become clear.

This turns vague feelings ("something's missing") into specific gaps ("administration perspective absent," "causation claim lacks supporting data").

**Traditional criticism:** "This article is biased"
**Framework-enabled criticism:** "This article lacks administration officials beyond social media posts; Reagan's 1987 speech wasn't reviewed despite being central to the claim; economic data supporting causation is absent"

The difference is actionability—gaps can be filled, vague accusations just generate defensiveness.

**Based on:** [[S-0017 Absence Detection Through Presence Cataloging]], [[E-0013 Gap Identification Through Systematic Decomposition]]

---

## Key Principles

### Every Layer Has Independent Value

- Organized substrate has value even without expressions
- Essence captures understanding even before creating documents
- Each layer can evolve independently while maintaining connections

**Based on:** [[E-0001 Core Framework Principles]]

### Expressions are Primary Interface

Everything communicates through expressions: conversations, documents, feedback.

- The framework does not avoid expressions; it decomposes them
- Starting with an expression (a document, news article, meeting notes) is normal
- The value: understanding what's fact vs. interpretation, then improving
- This works backwards (expression → understanding) as much as forwards

**Based on:** [[E-0007 Expressions as Decomposable Primary Interface]]

### Decomposition is Unnatural but Powerful

Breaking down expressions into layers is artificial—but it enables systematic improvement.

- You normally consume information as whole units
- Separating facts, meaning, and communication takes effort
- The payoff: verify claims, identify gaps, see organizational choices, regenerate better expressions

**What decomposition reveals:**
- Which facts are emphasized vs. backgrounded
- What perspectives are present vs. absent
- Whether confidence level matches evidence strength
- What questions were asked vs. not asked

Making these normally invisible choices explicit enables improvement.

**Based on:** [[E-0007 Expressions as Decomposable Primary Interface]], [[S-0012 Expressions as Primary Interface]]

### Separation of Concerns Enables Maintenance

Keeping facts, meaning, and communication separate:

- Facts (substrate) remain stable while understanding (essence) evolves
- Same organized knowledge can produce multiple expressions
- Updates to understanding don't require starting over
- Traceability maintained from expression back to facts

**Based on:** [[E-0001 Core Framework Principles]], [[S-0005 Separation of Concerns]]

### Context Determines Strictness

How strictly you apply boundaries depends on what you're building:

- Scientific paper: substrate/essence distinction matters enormously
- Creative writing: boundaries can be looser
- News analysis: decomposing to find bias is the whole point
- Personal knowledge: what matters is that it works for you
- Draft feedback: gap identification is the priority

**Based on:** General framework philosophy

---

## Common Questions

**Q: Can I start with essence or expression instead of substrate?**

A: Yes. Start wherever the work begins. Analyzing an existing article? Start with the expression and decompose. Building a decision from data? Start with substrate. Have an interpretation you want to document? Start with essence and identify what substrate supports it.

The framework is flexible about entry point.

**Q: What if I don't have complete substrate?**

A: That's fine, and gap identification helps here. Make essence claims noting what substrate would strengthen them. The framework reveals what's missing so you can prioritize what to research or acknowledge limitations.

**Q: How do I know if something is observation or opinion?**

A: Ask: Can someone independently verify this?

If yes → potentially substrate (fact)
If it requires interpretation or judgment → essence

Examples:
- "5 of 8 customers mentioned difficulty" → Substrate (verifiable count)
- "Customers hate the product" → Essence (interpretation of sentiment)
- "Tariffs caused unemployment" → Essence (causal claim requiring evidence)

Gray areas exist. The distinction matters for clarity, not perfection.

**Based on:** [[S-0011 Observation vs Opinion Distinction]], [[S-0018 Causal Language Obscures Essence Substrate Boundary]]

**Q: What if essence and substrate seem to disagree?**

A: Keep both. Contradictions often mean:
- Missing information
- Multiple valid interpretations
- Context-dependency

Your essence can acknowledge the contradiction or explain which interpretation matters for your expression. Contradictions don't need to be forced into false resolution.

**Q: How do I handle causal claims like "X caused Y"?**

A: Be careful. Causal language often disguises interpretation as fact.

Ask: Is causation documented or inferred?

**Documented (can be substrate):**
- "Economic study found policy X caused outcome Y"
- "Autopsy determined cause of death was Z"

**Inferred (belongs in essence):**
- "Tariffs caused unemployment"
- "The change led to customer dissatisfaction"

Even in essence, causal claims require supporting substrate (data, analysis, expert assessment).

**Based on:** [[S-0018 Causal Language Obscures Essence Substrate Boundary]]

**Q: Is this framework only for documents?**

A: No. Expression includes documents, decisions, actions, behaviors, conversations—anything that communicates or applies your organized knowledge.

The same substrate and essence can produce:
- Different resumes for different roles
- Both a detailed technical doc and a summary for executives
- A strategy document and the daily decisions it informs

**Based on:** [[E-0001 Core Framework Principles]]

---

## When This Framework Shines

**News and information analysis:**
- Separate facts from editorial framing
- Identify missing voices or unverified claims
- Assess completeness of arguments against evidence
- Understand bias through structural gaps rather than just language

**Decision-making:**
- Ground decisions in documented evidence
- Make reasoning explicit and traceable
- Identify what additional information would strengthen the decision
- Acknowledge limitations where evidence is weak

**Research synthesis:**
- Organize relationships between sources
- Track what's verified vs. interpreted
- Identify gaps in current understanding
- Build coherent understanding from scattered information

**Documentation:**
- Create docs that improve over time as understanding grows
- Generate multiple versions for different audiences
- Maintain traceability to source facts
- Prevent drift from accumulating patches

**Grading and feedback:**
- Provide specific, actionable gaps rather than vague criticism
- Identify exactly what's missing (evidence, voices, verification)
- Enable constructive improvement paths
- Assess completeness against claims made

**Self-review:**
- Catch missing evidence before publishing
- Identify unverified assertions
- Ensure confidence level matches evidence strength
- Improve quality systematically

**Based on:** [[S-0002 Resume Use Case]], [[E-0007 Expressions as Decomposable Primary Interface]], [[E-0012 Decomposition Enables Completeness Assessment]], [[E-0013 Gap Identification Through Systematic Decomposition]]

---

## What This Framework Is Not

- **Not a guarantee of truth** - Substrate can contain errors or limited perspectives; framework helps organize, not validate
- **Not a rigid structure** - Adapt strictness to your context and purpose
- **Not a way to avoid interpretation** - Essence layer IS interpretation, made explicit
- **Not a substitute for domain expertise** - Framework helps organize expertise, not replace it
- **Not a mechanism for erasing disagreement** - Contradictions can coexist in substrate/essence
- **Not about achieving objectivity** - About achieving measurable completeness for your claims

**Based on:** Framework philosophy, [[E-0012 Decomposition Enables Completeness Assessment]]

---

## Getting Started

1. **Pick a real problem** - Something you need to understand, communicate, evaluate, or decide
2. **Start where you are** - Have an existing document? Decompose it. Have scattered notes? Organize substrate. Have data? Extract essence.
3. **Expect iteration** - First pass captures the obvious; understanding deepens with subsequent passes
4. **Identify gaps** - Systematic cataloging reveals what's missing
5. **Assess completeness** - Is substrate adequate for the claims being made?
6. **Create or improve** - Generate expression knowing you can regenerate if understanding evolves

The framework is learned through use. Start small, see what works, adapt to your context.

---

## Anti-Patterns to Avoid

### ❌ Mixing observations and opinions in substrate
**Problem:** Substrate becomes unreliable; loses integrity
**Solution:** Opinions belong in essence; substrate stays verifiable

### ❌ Making essence claims without substrate support
**Problem:** Breaks traceability; allows unsupported assertions
**Solution:** Either add substrate first or acknowledge the gap

### ❌ Patching expressions directly instead of updating essence
**Problem:** Accumulates drift; essence and expression diverge
**Solution:** Update essence, then regenerate expression

### ❌ Treating iteration as failure
**Problem:** Discouragement from normal deepening process
**Solution:** Expect multiple passes; each adds value

### ❌ Aiming for objectivity instead of completeness
**Problem:** Unmeasurable goal leads to defensiveness
**Solution:** Ask "complete enough for claims?" not "is this unbiased?"

### ❌ Ignoring gaps because they're uncomfortable
**Problem:** Weakness hidden instead of addressed
**Solution:** Make gaps explicit; they guide improvement

**Based on:** [[E-0003 Boundary Contracts Between Layers]], [[E-0006 Observations Opinions and Substrate Integrity]], [[S-0019 Framework Application is Iterative]], [[E-0012 Decomposition Enables Completeness Assessment]]
