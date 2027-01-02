+++
title = "Reproducible ML Research as a Build Problem"
badges = ["whitepaper", "2025"]
+++

A result is reproducible if a person who was not there can re-run it and get the same number. Treated as a research question, that standard is where most efforts stop; treated as a build problem — pinned environments, sealed data, a diff-able record of every decision — it is a checklist a two-person team can adopt on a Tuesday. This whitepaper is that checklist, written out of our internal standard.

The notebook is a source tree, not a diary: inputs are sealed and versioned, the environment is declared the way a container image is, and every analytical decision lands in a commit with a reason attached.

What the build framing buys is the tooling for free: CI runs the notebook the way it runs a binary, a review reads the diff, and "it worked on my machine" becomes a merge conflict rather than a philosophy.
