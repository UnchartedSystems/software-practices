# Docs And Context

A conversation I had when I was looking for solutions:
https://gemini.google.com/app/18162221d57dcbd4

The problem is that agents need context to make decisions that are inline with developer intent, but providing deep context can mean either locating planning notes in the repository or replicating work to produce summaries of external planning notes in the repo or prompt. If planning notes are located in the repository, then privileged notes either need to be written externally or handled gracefully within the repository so that privileged users (& agents) can meaningfully interact with them, but unprivileged users cannot. Right now it still seems radical for many software projects to include all planning for a project within some extended version of the repo itself, but I suspect the value of an approach like this will grow over time.

Git submodules are probably a best fitting solution to this simple version of the problems.

Things get more difficult when thinking about using augmentations to markdown notes that improve the planning process, especially bidirectional links like you might see in Obsidian. At this point even if private notes are missing from an unprivileged user's repo, they might still be able to see leaked private context from the references in public notes.

Still working on this! I suspect there are clean solutions that are at least somewhat tool agnostic.
