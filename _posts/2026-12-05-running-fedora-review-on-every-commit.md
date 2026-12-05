---
layout: post
title: Running fedora-review on every commit
lang: en
tags: fedora packaging
---

I think we should automatically run the [fedora-review][fedora-review] tool for
every PR and every commit in the [Fedora DistGit][distgit]. I talked about this
idea on the [Fedora Podcast][podcast] and [Fedora Discussion][discussion] some
time ago, and the feature is now ready to be shipped. But before inflicting it
upon the unsuspecting packager community, I'd like to give everyone a chance to
try it first and report any potential issues.


## On-demand review

You can type a comment like this on any [Fedora DistGit][distgit] PR to trigger
a review for the proposed changes to your package.

```
/packit-ci test fedora-review
```

[Packit][packit] will see this comment, run `fedora-review` in
[Testing Farm][testing-farm], and report the problems back to you.

<div class="text-center img-row row">
  <a href="/files/img/fedora-review-ci.png"
     title="">
    <img src="/files/img/fedora-review-ci.png">
  </a>
</div>

I am aware some packages have unique needs or exceptions. In such
cases, [you can provide a custom fedora-review configuration file][configuration]
to exclude unwanted checks or anything else you need.


## Why?

We have a strong [Package Review Process][review-process] - before a package is
added to the official Fedora repositories, it is subjected to a review from at
least one other package maintainer, where it is often rigorously scrutinized
and is only accepted when it meets our standards for quality. This requires a
heavy investment from both the contributor and the reviewer, but it is worth it
because once the package is accepted, we know it is good enough for Fedora.

The problem is, we have no idea what happens after that. We trust the
maintainers, so we give them free rein. Which is a good thing, but in my
opinion, we need to provide them with better guardrails. For example, we should
never allow packages to drop their quality so much that they wouldn't pass the
initial [Package Review Process][review-process] again.

Theoretically, the package maintainer can intentionally revert all changes
requested by the reviewers immediately after the package is approved. It is
likely that nobody would even notice. What is far more concerning than this
hypothetical scenario, though, is a slow and unknowing degradation of quality
over a long period of time. For example, I maintain several Python packages for
10+ years. During that time, they went through the Python 2 to Python 3
transition, complete reinvention of Fedora Python packaging through the
`%pyproject_*` macros, subpackages being added and removed, drastic upstream
changes, switch to the SPDX license field, and the packaging best practices
being updated in general. I only have good intentions, and I am doing my best
trying to navigate these changes, but I never really know if my patches adopting
them are correct. Many times they weren't, that's for sure.

Running `fedora-review` for every PR and every commit in the
[Fedora DistGit][distgit] won't solve this problem, but I think it is a step in
the right direction.



## Future

After proper testing, I would like to propose that we automatically run
`fedora-review` for every change in every Fedora package. I am also working on a
[reimagined version of the Fedora Package Review Process][reimagined], which
will use the same exact CI for new packages that are being proposed to
Fedora. That way, we can be consistent with our standards and also share as much
tooling as possible.



[fedora-review]: https://forge.fedoraproject.org/packaging/FedoraReview
[distgit]: https://src.fedoraproject.org/
[discussion]: https://discussion.fedoraproject.org/t/running-fedora-review-on-every-commit/178858
[podcast]: https://youtu.be/m59OdC3BLp0?t=1763
[reimagined]: https://discussion.fedoraproject.org/t/fedora-package-review-process-reimagined/198109
[configuration]: https://github.com/packit/tmt-plans/tree/main/plans/fedora-review
[packit]: https://packit.dev/
[testing-farm]: https://testing-farm.io/
[review-process]: https://docs.fedoraproject.org/en-US/package-maintainers/Package_Review_Process/
