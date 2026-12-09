---
title: Strategies for getting your code committed
section: Wrapping Up
order: 16
permalink: student/strategies-for-getting-your-code-committed.html
sidebar: student_sidebar
---

A core goal of GSoC is writing useful code that gets merged into your community's codebase. Every organization sets its own submission standards, but these general practices make your code much easier to review and accept:

* **Follow documentation guidelines.** Some organizations require documentation before code can be committed.
* **Make sure all tests pass.** (And make sure you have written tests!)
* **Write helpful comments.** Clear comments make your code easier for reviewers and future maintainers to understand.
* **Test across common dependencies.** Because tests can depend on software, OS, and library versions, run them against commonly used library and prerequisite versions when possible.
* **Document your test environment.** Note your OS and platform and call out any known limitations—for example: "This patch was tested on Linux x86 and OS X Intel, but may have some issues with FreeBSD."
* **Read recent commits.** Reviewing recent changes in the target repository often reveals helpful macros, conventions, or pitfalls to avoid.
* **Commit often.** Keep a local branch and commit regularly so you don't lose work and always have concrete progress to show your mentor for feedback.
* **Welcome code review feedback.** Take suggestions positively and apply them to your next commit—it's one of the best ways to grow as a developer.

Seeing your code accepted and used by others is deeply rewarding, and submitting clean changes is the first step toward becoming a stronger developer and contributor.

**Pro Tip:** Ask fellow GSoC contributors to review your code as well. Other contributors in your community and across GSoC are a great resource for feedback.
