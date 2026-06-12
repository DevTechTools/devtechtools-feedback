# Contributing to Dev Tech Tools

This repo accepts bug reports and feature requests only — there's no source code here to contribute to. Here's how to make your report as useful as possible.

---

## Writing a Good Bug Report

### Do this

- **Reproduce it yourself before filing.** If you can't reproduce it consistently, say so and describe the conditions under which it occurred.
- **Use the template.** The fields exist for a reason — fill them all out.
- **Be specific about the tool.** "The app is broken" tells us nothing. "The JWT Decoder throws a blank screen when the token has no `exp` claim" tells us exactly where to look.
- **Include the exact input.** Paste the JSON, JWT, regex, or diff that triggered the issue. Redact sensitive data, but keep the structure intact.
- **One bug per issue.** If you found two bugs, open two issues.

### Don't do this

- Don't leave the steps-to-reproduce blank. "It just doesn't work" is not a reproducible report.
- Don't file a bug for a feature you wish existed — use the Feature Request template instead.
- Don't file duplicates. Search open and closed issues first.

---

## Writing a Good Feature Request

Start with the **problem**, not the solution. "Add a dark mode toggle" is less useful than "I use the app at night and the white background is hard on my eyes — a dark mode option would help." The problem framing lets us evaluate whether your proposed solution is the right one, or whether there's a better way to address it.

---

## Label Reference

| Label | Meaning |
|-------|---------|
| `bug` | Confirmed or reported malfunction |
| `feature request` | New capability or improvement |
| `duplicate` | Already tracked in another issue |

---

## Response Time

This is a small project maintained in spare time. We'll do our best to respond promptly, but there are no SLA guarantees. Upvoting (👍) an existing issue is the best way to signal demand.
