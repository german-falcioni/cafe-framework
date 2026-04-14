# ☕ The C.A.F.E. Framework

**A structured method for writing effective AI prompts in professional and corporate environments.**

Most people write prompts like they're texting — vague, incomplete, and hoping the AI figures it out. C.A.F.E. fixes that. It's a 4-component system that turns every prompt into a clear, professional instruction that consistently produces high-quality results.

Created by [Germán Falcioni](https://germanfalcioni.com), AI Solutions Consultant and creator of [Claude al Máximo](https://www.udemy.com/course/claude-al-maximo/) on Udemy, where over 100 professionals have been trained in applied AI.

---

## What is C.A.F.E.?

Each letter represents one component of an effective prompt:

| Component | What it means | What it does |
|-----------|--------------|--------------|
| **C** — Context | Who you are, your situation, your background | Gives the AI the perspective it needs to respond accurately |
| **A** — Action | What exactly you want it to do | Defines a concrete, measurable task |
| **F** — Format | How you want the output structured | Tables, lists, emails, reports, bullet points — you decide |
| **E** — Style | The tone, formality, and length | Controls how the output sounds and feels |

Without C.A.F.E., the AI responds as if talking to a stranger. With C.A.F.E., it responds as if it's been briefed.

---

## The Problem

Here's what a typical prompt looks like:

> "Give me ideas for my business"

The AI doesn't know:
- What kind of business you have
- What problem you're trying to solve
- Whether you want a list, a report, or a strategy doc
- Whether you need formal language for a board meeting or casual copy for Instagram

**The result:** generic, unfocused output that you can't use.

## The Solution

The same request, written with C.A.F.E.:

> **Context:** I run a wine distribution company in Uruguay with 25 years in the market. We import from Chile, Argentina, and Spain. Our clients are restaurants and specialty shops in Maldonado and Punta del Este.
>
> **Action:** Analyze 3 strategies to expand our portfolio into premium wines ($50-100 range) without losing our mid-range client base.
>
> **Format:** For each strategy, provide: a summary (2 sentences), pros, cons, estimated implementation time, and one real-world example of a distributor that did this successfully.
>
> **Style:** Professional but practical. Written for a business owner, not an MBA professor. Direct, no filler.

**The result:** focused, actionable output that's ready to use in a real business decision.

---

## Deep Dive: Each Component

### C = Context

Context is the foundation. It tells the AI who you are, what situation you're in, and what background information matters.

**Three elements of good context:**

| Element | Description | Example |
|---------|-------------|---------|
| Your role | The perspective you're speaking from | "I'm a marketing manager at a SaaS startup" |
| Your situation | The current problem or need | "We're launching in LATAM next quarter" |
| Your background | What the AI needs to know | "Our product is B2B, avg deal size $5K, team of 8" |

**Without context:** The AI guesses your situation and gives generic advice.

**With context:** The AI tailors every word to your specific reality.

### A = Action

Action defines what you want the AI to do — with a concrete verb and a measurable outcome.

**Bad actions:**
- "Help me with marketing" (vague)
- "Give me ideas" (unmeasurable)
- "Do something about our sales" (no direction)

**Good actions:**
- "Write 5 email subject lines for our Black Friday campaign targeting returning customers"
- "Compare these 3 pricing strategies and recommend one, with reasoning"
- "Summarize this 10-page report into 3 bullet points for the CEO"

**The rule:** Use a specific verb + a defined task + a clear finish line.

### F = Format

Format controls the shape of the output. AI models respect formatting constraints — use them.

| Format | Best for |
|--------|----------|
| Table | Comparing options, data summaries, feature matrices |
| Numbered list | Step-by-step processes, ranked options |
| Bullet points | Quick summaries, key takeaways |
| Email/letter | Ready-to-send communications |
| Report | Formal analysis with sections and conclusions |
| JSON/CSV | Data processing, integrations |
| Markdown | Documentation, README files |

**Pro tip:** You can combine formats. "Give me a table comparing the options, then a 2-paragraph recommendation below it."

### E = Style

Style is the personality of the output. It controls tone, formality, and length.

| Style | When to use it | Example instruction |
|-------|---------------|-------------------|
| Professional & direct | Business reports, proposals | "Formal tone, no filler, executive-level language" |
| Technical & detailed | Documentation, analysis | "Include technical terminology, be precise" |
| Friendly & motivational | Social media, team comms | "Warm tone, encouraging, accessible language" |
| Concise | Busy stakeholders | "Maximum 100 words, bullet points only" |
| Persuasive | Sales, pitches | "Confident tone, focus on benefits, include a CTA" |

---

## Real-World Examples

### Example 1: Data Analyst preparing a report

```
Context: I'm a data analyst at a retail company. We just finished Q1 and
my manager needs a summary of sales performance by region for the board meeting.

Action: Create a quarterly sales summary highlighting the top 3 performing
regions, the bottom 2, and one surprising trend in the data.

Format: Executive summary (3 paragraphs max), followed by a table with
region, revenue, YoY growth %, and a one-line insight per region.

Style: Professional, concise. Written for C-level executives who have
5 minutes to read this. No jargon.
```

### Example 2: Freelancer writing a proposal

```
Context: I'm a freelance graphic designer. A mid-size law firm asked me
for a proposal to redesign their website. They're traditional but want
to look more modern. Budget is around $8,000-12,000.

Action: Write a project proposal that covers scope, timeline, deliverables,
and pricing. Include 3 package options (basic, standard, premium).

Format: Professional proposal document with sections: Introduction,
Understanding Your Needs, Proposed Approach, Package Options (as a table),
Timeline, and Next Steps.

Style: Confident but not arrogant. Show expertise without being pushy.
Keep it under 2 pages.
```

### Example 3: Marketing team creating content

```
Context: We're the marketing team at a fintech startup in Latin America.
We offer a mobile payment app for small businesses. Our audience is
shop owners aged 30-55 who are not very tech-savvy.

Action: Write 3 Instagram carousel scripts (5 slides each) explaining
how our app saves them time on invoicing.

Format: For each carousel: Slide 1 = hook, Slides 2-4 = value points,
Slide 5 = CTA. Include suggested text and image direction for each slide.

Style: Casual, warm, relatable. Use "vos" (Latin American Spanish).
Avoid technical terms. Make it feel like advice from a friend who
runs a business too.
```

### Example 4: AI-assisted photography prompt

```
Context: I need a product photo for a boutique wine shop's Instagram.
The brand is premium but approachable — think "affordable luxury."

Action: Generate a product photography composition: two wine bottles
(one red, one white) on a rustic wooden table, with soft natural light
coming from the left. A cheese board partially visible in the background.

Format: 4K resolution, 4:5 aspect ratio (Instagram portrait), shallow
depth of field with bottles in sharp focus and background softly blurred.

Style: National Geographic food photography aesthetic. Colors warm but
natural — no oversaturation. Golden hour lighting. The viewer should
feel invited to sit down and pour a glass.
```

---

## Quick Reference Card

When writing any prompt, fill in these four lines:

```
Context: [Who I am + my situation + what the AI needs to know]
Action:  [Specific verb + concrete task + measurable outcome]
Format:  [How I want the output structured]
Style:   [Tone + formality + length]
```

That's it. Four lines that transform every AI interaction from guessing to precision.

---

## Templates

Ready-to-use templates for common professional scenarios are available in the [`/templates`](./templates) directory:

- [Business Strategy](./templates/business-strategy.md) — Strategic analysis and recommendations
- [Content Creation](./templates/content-creation.md) — Marketing copy, social media, blog posts
- [Data Analysis](./templates/data-analysis.md) — Reports, dashboards, insights
- [Email & Communication](./templates/email-communication.md) — Professional emails, proposals, memos
- [Technical Documentation](./templates/technical-docs.md) — Guides, API docs, READMEs

## Further Reading

- [Quick Start Guide](./docs/quick-start.md) — Learn C.A.F.E. in 5 minutes
- [Enterprise Adoption Guide](./docs/enterprise.md) — Rolling out C.A.F.E. across your organization
- [Examples by Industry](./docs/examples-by-industry.md) — Real-world examples across 8 industries

---

## About the Author

**Germán Falcioni** — AI Solutions Consultant based in Uruguay.

Creator of C.A.F.E. and the course [Claude al Máximo](https://www.udemy.com/course/claude-al-maximo/) on Udemy. 100+ professionals trained in applied AI for business.

- 🌐 [germanfalcioni.com](https://germanfalcioni.com)
- 💼 [LinkedIn](https://www.linkedin.com/in/germanfalcioni/)
- ✉️ germanfalcioni512@gmail.com

## License

MIT License — see [LICENSE](LICENSE) for details.

If you use C.A.F.E. in your work or training, a mention is appreciated but not required.
