# Template: Technical Documentation

## C.A.F.E. Template for guides, API docs, and READMEs

```
Context:
I'm documenting [tool/feature/process/API]. The reader is a
[developer/end user/new hire/etc.] who [their level of familiarity].
This documentation will live in [GitHub/internal wiki/help center].

Action:
[Choose one:]
- Write a README for [project] that explains what it does, how to install,
  and how to use it
- Create an onboarding guide for [tool] aimed at [audience]
- Document [API endpoint/function/process] with parameters and examples
- Write a troubleshooting guide for the top [N] issues users face

Format:
[Choose based on doc type:]
- README: Project name + description + install + usage + examples + contributing
- Guide: Overview → Prerequisites → Step-by-step → Common mistakes → FAQ
- API docs: Endpoint + method + parameters table + request/response examples
- Troubleshooting: Problem → Cause → Solution, one section per issue

Style:
[Choose one:]
- Developer-friendly: code examples, terminal commands, no hand-holding
- Beginner-friendly: every step explained, screenshots encouraged, no jargon
- Reference: minimal prose, maximum structure, scannable
- Tutorial: "Follow along" tone, builds complexity gradually
```

## Example: Project README

```
C: I built a Python script that takes a CSV of sales data and generates
   an executive report in Markdown using the Anthropic API. It's on
   GitHub and I want other developers to be able to use it.

A: Write a README.md that explains what the script does, shows a sample
   input/output, and provides clear installation and usage instructions.

F: Sections: Title with emoji → one-line description → Features (3 bullets)
   → Quick Start (numbered steps) → Usage example (code block) → Sample
   Output → Requirements → License.

E: Clean and scannable. A developer should understand what this does
   in 30 seconds. Code-heavy, prose-light. Professional but approachable.
```
