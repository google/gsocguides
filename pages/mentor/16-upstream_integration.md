---
title: Upstream Integration
section: Wrapping Up
order: 16
permalink: mentor/upstream-integration.html
sidebar: mentor_sidebar
---

Every project wants useful code—and once you have it, you want to merge it smoothly into your codebase. These guidelines make upstream integration easier for both GSoC contributors and your project's committers.

**Note**: In this section, "committer" refers to anyone authorized to add or merge code into your organization's official repository. Because terminology and source-control workflows vary widely, "committer" covers the broadest range of projects.

## Recruit Committers Early

Usually, one or more committers are already involved in GSoC. On large projects, let all committers know about upcoming GSoC submissions—ask if they can serve as second reviewers, or share your contributor's schedule so they know roughly when to expect code.

## Commit Code Early

Commit your GSoC contributor's code to your project's repository as early as possible—whether to your main branch, a development branch, or a feature branch. Getting work into a public, official location early has major benefits.

Even if your organization cannot merge GSoC code directly into a release branch, capture it in an unstable or feature branch from the start. That ensures you and your organization have a backup copy, captures valuable work early, reduces final integration effort, and makes community code review much easier.

## Dividing Up Patches

Many organizations accept code as patches or pull requests. Keep each submission focused on a single feature whenever possible. Submitting incremental changes throughout the project is always better than a massive "patch bomb" at the end.

Help your GSoC contributor split their work into manageable submissions by setting time-based milestones, grouping related features and details, and requiring tests or specifications upfront. Pseudocode, rapid prototyping, and iterative design also help structure their work and keep you in the loop.

During the community bonding period, teach your contributor how to use your version control system—especially its merge tools. When contributors know how to test-merge their own changes before submitting, you'll spend far less time fixing patches that fail to apply.

## Patch Review

Make reviewing submitted patches an explicit task. That makes it easier to delegate some or all reviews to other community members, which helps integrate your GSoC contributor into the community and reduces your workload.

While you remain responsible for understanding the code and doing the final review for GSoC evaluations, involving other community reviewers is strongly encouraged.

Some projects document their review guidelines—for example, the [PostgreSQL Developers Wiki](http://wiki.postgresql.org/wiki/Reviewing_a_Patch), which served as a reference for this section.

Many community members hesitate to review patches because they feel unqualified to do a complete review. However, review involves many distinct tasks, and anyone who can apply a patch and try out the new feature can handle useful pre-commit checks.

A reviewer doesn't need to guarantee perfection—just report any problems they find and indicate when the patch looks ready for an in-depth committer review. For an example of a thorough review, see <http://archives.postgresql.org/pgsql-hackers/2009-07/msg01103.php>. Reviews for other projects may cover different areas or follow a different format.

Questions a patch reviewer might ask include:

* Does it include reasonable tests, necessary documentation, and a feature overview?
* Does it actually implement what the author intended and work as advertised?
* Does it follow relevant specifications, RFCs, or community-agreed behavior?
* Are there edge cases or failure modes the author missed?
* Does it slow down simple tests or other features?
* Does it follow the project's coding guidelines? (For an example, see <http://postgresql.org/docs/current/source.html>.)
* Does it work across all supported operating systems and hardware platforms?
* Are the comments accurate and sufficient—or missing altogether?
* Does it produce compiler warnings?
* Can you make it crash?
* Does it fit coherently with existing features and modules?
