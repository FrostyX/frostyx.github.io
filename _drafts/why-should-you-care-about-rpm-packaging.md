---
layout: post
title: Why should you care about RPM packaging
lang: en
tags: fedora rpm packaging
---

I've dedicated over ten years of my professional life working on
the Fedora RPM packaging ecosystem. I am a Fedora package maintainer,
Fedora packager sponsor. I am a part of the team that develops and
maintains Copr. I created the Fedora Review Service. I am currently
working on a CI based around the fedora-review tool for all Fedora packages,
and I am also working on a complete reimagination of the Fedora Package Review
Process.

I am not listing these credentials to boast but rather to paint a picture of a
person who is heavily invested in Fedora packaging. Yet, I couldn't answer a
simple question - Why should you care about RPM packaging?

We are going to answer that question now.


## Why using packages at all?

Graybeards were advocating for package managers the entire 90s and 00s, and up
until recently, I considered this to be a resolved argument. Sadly, we seem to
be circling back and the official installation insctructions for many modern
tools are curl pipe to shell again.

Here is why I think you should never ever run something like
`curl -fsSL https://example.com/install.sh | sh` or `sudo make install` on your
computer.

- Would you let the author of the program sit infront of your computer, give
  them full access, and let them do anything they want? Because that's exactly
  what happens when you run these commands. The only question is, do you give
  them access to your entire system or only your user data? Either way, your
  personal files, credentials, private keys, all can be taken.
- Maybe you successfully installed an application and you are using it for
  some time now. How do you know there is a new version available? Potentially
  one that is addressing known security issues?
- How do you uninstall an application once you don't need it anymore? Because
  there is no uniform way of doing so. Or even a way listing the installed
  files.
- I am not saying it is a good thing but modern software has complex dependency
  trees. Are you prepared to maintain them manually? I love Slackware as the
  next guy, it was my first ever GNU/Linux distribution, and the world would be
  a worse place without it. But try for yourself if you'd like to run it on
  your computer.


## Why not language specific package managers?

Many of us are software engineers and have our systems ready for development
in our favorite programming languages. Why shouldn't we use `pip`, `npm`,
`cargo`, `cabal`, etc to install software into our system?

- Even though developers are now describing their software as "written in Rust"
  before even saying what it is or what it does, we as users, shouldn't really
  care. We don't want to research every piece of software to know what language
  it was written in, and therefore what package manager we should use to install
  it.
- I already made the point that modern software has complex dependencies. Many
  Python or JavaScript programs are built on top of C libraries, which need to
  be installed separately. Let's say you want to install Qtile, my favorite
  tilling window manager written in Python. You cannot simply run `pip install
  qtile` because that would fail on missing Cairo, wlroots, and other C
  libraries and tools. They all need to be installed in advance via a different
  package manager.
- You probably don't have installed package managers for all languages. For
  example, almost all conversion between text formats is delegated to Pandoc,
  which is a program written in Haskell. You probably don't want to install that
  1GB of extra Haskell dependencies just to install the program.
- Allowing two different package managers (e.g. DNF and `pip`) to modify the
  same system directory may work for a while but inevitably leads to a lot of
  pain
- Anyone can publish packages on repositories like PyPI.org, RubyGems.org,
  Crates.io, etc, so there is a higher potential for installing a problematic
  package. In comparison Fedora provides one more layer of security by vetting
  its package maintainers.

To clarify, I think that using language specific package managers to install
project-local dependencies for development purposes is perfectly fine.


## Why not Apt, Pacman, or Portage

We could probably compare all the common GNU/Linux package formats and
distribution package managers, but this is actually not an argument I am trying
to make. For the purposes of this article, they are all the same. I am writing
this with Fedora users in mind and therefore talking about RPM packages and the
DNF package manager, but if you chose a different distribution (with a different
package format or package manager), the arguments I made in this entire article
should still stand.


## Why not Flatpaks, Snaps, AppImages

Even though there are hundreds of GNU/Linux distributions, fortunatelly we only
have a handful of traditional package formats (`.rpm`, `.deb`, `PKGBUILD`,
`.ebuild`) and package managers that are being used. We will never agree on
which one is the best, but even if we did, there is no realistic way that all
distributions would start using it, since package management is in the heart of
every distribtution so the switch would basically mean starting on the green
field again.

And so the status quo is that nobody can simply "package their sowftware for
linux". They need to package it for the distributions they know and hope other
people will re-package it and maintain it for other distributions. This is
obviously a lot of duplicated effort. That's why a universal application
format that works accros distribtuions is so appealing. Of course, we couldn't
agree on one universal format and invented three of them - Flatpaks, Snaps, and
AppImages.


## Why not Distrobox, Toolbox, or Dev Containers?

Container workflows like Distrobox, Toolbox, or Dev Containers


## Why not Nix or Guix?

Package managers that are distribution independent like Nix and Guix (not NixOS and Guix System as linux distributions themselves but Nix and Guix as package managers that work on any other distribution including Fedora)


## But the application isn't packaged!

You do it
