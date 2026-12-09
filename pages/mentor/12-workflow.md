---
title: Workflow
section: Mentoring
order: 12
permalink: mentor/workflow.html
sidebar: mentor_sidebar
---

Help your GSoC contributor learn your community's workflow as early as possible. Priority number one is your toolchain—libraries, version control systems, and bug trackers. Workflow also covers code review, discussing algorithm choices with other developers, and how your team moves from a specification to a working solution.

Iterative workflows work best for GSoC projects because they break work into small, measurable goals. For example, a Test Driven Development (TDD) workflow repeats these steps for each new feature:

* Write a test that demonstrates the feature you plan to add.
* Run the test to confirm it fails in the expected way.
* If it fails unexpectedly, your test may be wrong—a great time to ask your mentor for guidance.
* If it passes, you're done! You just added test coverage for an existing feature.
* Implement the feature.
* Run the test to verify that it passes.
* Write documentation for the feature.
* Celebrate your progress.

The opposite approach looks like this:

* Spend the first third of the coding period writing code.
* Spend the second third writing tests.
* Spend the final third writing documentation.

This approach almost always fails because time estimates are naturally optimistic. Unexpected bugs take unpredictable time to debug, so coding runs long, only half the tests get written, and documentation gets skipped when time runs out.

Choose a workflow that produces usable code even if later parts of the plan fail or are cut. Stay humble and flexible about your development process—your GSoC contributor might teach you something new!

**Pro Tip**: Progressive milestones let you merge code progressively throughout the project.
