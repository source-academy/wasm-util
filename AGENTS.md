# Instructions for AI agents

## Commands

Use the scripts in `package.json`. The repository uses Yarn 4 and Node 24 (`.node-version`).

* Build: `yarn build` (`tsc`; passes). It also runs before publishing (`prepublishOnly`).
* There is no test suite and no lint script. A change is checked by building, and by the project that uses it (`py-slang`, which generates WebAssembly Text with this library).
* The architecture is in the README: the builder API produces an IR, and `WatGenerator` turns the IR into text. Keep the two phases separate.

## Comments

* Write no comment by default. Add one only to say why: a constraint, a non-obvious decision, a workaround, an invariant, or a trap.
* Never say what the code already says. Never tell history: no issue or pull request numbers (a TODO is the exception, below), review findings, "used to" or "previously". That belongs in the commit message and the pull request.
* No commented-out code. Delete it; git remembers.
* A TODO links an issue: `TODO(#123): ...`. This is the one place for an issue number in a comment, because the link is what keeps the TODO from rotting.
* When you change or delete code, fix or delete the comments about it.
* Documentation comments on exported API only, one to three lines unless they state a contract.
* Generated, never hand-edited: `dist/` (build output)
* To clean up existing comments, follow the guide <https://docs.sourceacademy.org/developer/comment-cleanup> (source: `app/developer/comment-cleanup.md` in the `docs` repository).
