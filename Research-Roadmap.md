This is a checklist for doing research on the ACCEPT project.

The page is organized into research "stages." The first stage is relatively well-defined and important for getting started, but the rest are all open-ended and do not need to go in any particular order.

## Familiarization

The first step is to become familiar with the ACCEPT project: its theory and the implementation itself.

1. Read the ACCEPT paper draft. As background, it could also be helpful to read [the EnerJ paper][enerj].
2. Set up and build the ACCEPT compiler. Follow the [Building][] section of the documentation. This is very complicated software to set up, so this will almost certainly take longer than we initially expect.
3. Walk through the [tutorial][] to get ACCEPT working with an initial (simple) application. This should *not* be a fully complex application; that will come later. This involves several substeps:

    1. Choose a simple application.
    2. Set up the build infrastructure (a Makefile) for the program.
    3. Make the program write the appropriate output to a file.
    4. Add ROI markers for timing.
    5. Write an output parser and quality metric (`eval.py`).
    6. Annotate the program for approximation. For now, this will just be a first-pass annotation set; it can be refined later after feedback from the tool.
    7. Interact with the ACCEPT analyses (`accept log`, `accept exp`) to understand how approximations are applied based on annotations.
    8. Refine the annotation set based on the compiler's feedback. Rinse and repeat.
    9. Collect results for a "final" annotation of the program and report on the findings.

There are two goals during this "familiarization" stage of the research. First, there's the obvious goal of getting you, the researcher, up to speed with the research direction and what we've built already. Second, and less obviously, you will help improve the usability and documentation of the system. Throughout the process, we want feedback from you on what works, what doesn't, what's clear, and what's confusing.

To that end, please keep notes about what was easy already and what was difficult. Whenever problems come up---either with the tool itself or with the documentation---we should make a note to fix those. Either send us an email or [file an issue][newissue] describing what we should do.

[newissue]: https://github.com/uwsampa/accept/issues/new
[tutorial]: https://sampa.cs.washington.edu/accept/tutorial/
[Building]: https://sampa.cs.washington.edu/accept/#building
[enerj]: http://homes.cs.washington.edu/%7Easampson/media/papers/enerj-pldi2011.pdf

After this initial stage, there are many directions that the research can go depending on your interests. These are not mutually exclusive; they can be fruitfully combined and executed simultaneously.

## New Applications

In the first stage, you wrote and optimized a small program with ACCEPT. In this (potential) part of the project, you will find a full-scale, serious program and evaluate it with ACCEPT.

Perhaps the most challenging aspect of this project will be identifying a good application. Programs must be written in C and C++ and must exhibit some notion of approximability. They will ideally be computationally intensive, from "interesting" domains, and yet not so complex that they will be difficult to understand.

Good places to look for applications include the [PARSEC][] benchmark suite, open-source [GitHub][] repositories, and plain old Google.

[GitHub]: https://github.com/
[PARSEC]: http://parsec.cs.princeton.edu/

## New Optimizations

During the course of experimenting with programs (small or large), it may be come apparent that ACCEPT should be applying an optimization that it currently doesn't. In this case, we should extend the infrastructure to be more powerful!

This will involve some learning about the [LLVM][] compiler infrastructure, which forms the foundation for ACCEPT. You will design an optimization, document how it will apply safely based on ACCEPT's annotations, and implement it using our existing program analyses.

[LLVM]: http://llvm.org/

## Interface Improvements

The programmer interface is a crucial component of ACCEPT. Programmers need insight into how optimizations apply and why. The ACCEPT log (the output of `accept log`) gives some insight into this, but it can become difficult to read for large applications.

Your job is to come up with better ideas for how to present feedback to the programmer. Maybe we can prioritize the output to sort it by importance? Maybe a visual representation would help? Implementing any of these strategies would help.

## Record a Screencast

We want to make ACCEPT useful for laypeople. Now that you're an ACCEPT expert, can you teach the world to use it?

Your task it to write a script for and record a YouTube video that explains why ACCEPT is awesome and how someone can get started using it. We'll add this to the public documentation.
