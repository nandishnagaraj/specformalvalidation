<!-- Copyright 2026 Christopher O'Connell -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Browser editor (`spec web`)

`spec web` serves the project's specs in a browser. It runs the same editing session as `spec ui` and
`spec editor --stdio` (see [editor-protocol.md](editor-protocol.md)), so drafts, diagnostics, proposals,
checks, analysis and commits behave exactly as they do in the terminal, and the two can be used on one
checkout (a second editor session gets exit 5, as with `spec ui`).

    spec web                 # prints a URL; open it
    spec web --open          # also opens the default browser
    spec web --port 7878     # fixed port (default: a free one)

## What it shows

- **Files and outline** (left): every spec file, and the open file's sections and anchors.
- **Editor** (centre): highlighted `$Anchor`s, definitions and headings, live diagnostics (wavy
  underlines and gutter marks), autosave of drafts to the session, and Save (Ctrl/Cmd-S), Undo, Redo
  and Discard.
- **Problems**: every diagnostic in the project; click one to jump to it.
- **Proposals**: pending proposals from agents or `spec propose`. Preview, apply selected edits,
  answer a proposal's questions, recheck, reject with a reason, save staged drafts.
- **Checks**: analysis of changed text, a check of changed anchors, or moving selected anchor edits
  into a proposal. These call your model provider (`spec explain config`).
- **Commit**: review saved changes, the spec-* trailers and the patch, draft a message (with the
  model, when configured) and create the commit.

## Security

The server listens on a loopback address only and refuses anything else. Every API request must carry
a random token that exists for one run. It is printed in the URL's fragment (`#token=...`), which the
browser never sends to the server, and the page keeps it in memory and in that tab's session storage.
Requests whose `Host` or `Origin` is not this server are refused, so another web page cannot drive the
editor, and the API takes only JSON. Model calls and git run on this machine, from this process, with
your own login and configuration; nothing is proxied elsewhere.

## Limits

- One browser tab per session is the supported use; a second tab sees `stale_draft` if it edits the
  same file, and Discard reloads it.
- The page has no build step: it is plain HTML, CSS and JavaScript embedded in the binary
  (`internal/web/static`).

## Draft from one line

The **Draft** tab turns a one-line requirement into draft rules.

1. Type the requirement (up to 2000 characters) and press **Draft rules**.
2. `spec web` asks the model from your user config (the same provider the checks use) for 3 to 8 named rules and a list of questions for the product manager.
3. Rules that need a number or a policy choice the requirement does not give are marked **Needs PM decision** and are unticked.
4. Tick the rules you want and press **Insert ticked rules**. They are appended to the open file as an ordinary edit you can undo. Then use **Checks**.

Notes:

- The requirement text is sent to your AI provider. Use approved wording only.
- The rule markup is built by `spec web`, not by the model. Names that are not valid anchors, duplicates, and titles or text containing `*`, backticks or parentheses (in titles) are dropped.
- The draft is a suggestion. Numbers the model guessed are not policy until a person confirms them.
- `POST /api/draft` uses the same token, Host and Origin checks as the other endpoints and writes nothing.

## Panes, new files and deleting files

- **Resize panes.** Drag the thin bars between the file list, the editor and the right-hand panel. Double-click a bar to reset it; with a bar focused, the arrow keys resize it (Shift for bigger steps). Widths are remembered in the browser.
- **New file.** `+ New` next to *Files* creates `<name>.spec.md` in the project folder. The Draft tab can also create a file straight from the ticked rules. An existing file is never overwritten. The name must end in `.spec.md`, use letters, digits, `.`, `-` or `_`, and stay inside the project (an existing sub-folder is allowed).
- **Delete file.** `✕` next to a file shows its line count and the start of its content and asks you to confirm. The file is not erased: it is renamed to `<name>.spec.md.deleted-<UTC time>`, so spec stops listing it and you can restore it by renaming it back. Unsaved edits in that file must be saved or discarded first. If the file is tracked in git, the deletion appears as a change to commit; remove the backup file yourself when you no longer need it.

## The right-hand panels follow the selected file

The checkbox above the tabs ("Show only <file>") is on by default. With a file selected:

- **Problems** lists only that file's diagnostics.
- **Proposals** lists only proposals with a change in that file. Spec loads each proposal once to find out, so the first view can take a moment. An open proposal is closed when you switch file.
- **Checks** keep the last result, but hide lines about other files. A line is hidden when it names a `$Anchor` this file does not define, or another spec file's path. Lines that name neither (project-wide notes) always show. The checks themselves still run on the whole project; only the display is narrowed.
- **Commit** lists only saved changes that touch that file. The staged commit plan is cleared when you switch file. Commit only what the visible list selects.

A note under each panel says how many items from other files are hidden. Untick the box to see everything.

## Examples and test cases from the rules

The **Examples** tab drafts worked examples and test cases for the rules in the open file.

- **Rules are every `**$Name (title).**` paragraph.** Spec files do not separate invariants from examples, so the tab treats each anchor as a rule and `Def` anchors as vocabulary. A `Checked by:` line is ignored.
- Press **Generate from this file**. The file's rules (not the rest of its text) are sent to your configured AI provider; use approved material only. Files over 30,000 characters and more than 40 rules are refused or trimmed.
- The draft has four parts: **sample values** (one illustrative choice for everything the rules leave "defined"), **examples** (3 to 9 concrete stories that name the rules they rely on), **test cases** (at least one per rule, with boundary and negative cases where limits exist) and **open questions** for the product owner.
- Tick what to keep. **Insert ticked into file** appends `**Def $Area.SampleValues …**`, `## Examples`, `## Test cases` (a table) and `## Open questions` to the end of the open file as an ordinary, undoable edit. Test IDs continue after the highest `TCnn` already in the file. If the file already has `$Area.SampleValues`, the new one gets a `2` suffix.
- **Download test cases (CSV)** and **Copy CSV** export the ticked test cases. Cells that start with `=`, `+`, `-` or `@` get a leading apostrophe so spreadsheets do not run them as formulas.
- The markup is built by `spec web`, not the model: unknown rule names are dropped, `$` is kept only in front of a real rule name, and `* \` | < >` are removed from text.
- The expected values are computed by the model. Check every number against your rules before relying on them as tests. The sample values are illustrations, not policy.
- `POST /api/examples` uses the same token, Host and Origin checks as the other endpoints and writes nothing.

## TLA+ models

Models are separate files from specs. Spec lists them through the `formal` globs in `spec.toml` (for example `tla/*.tla`); `spec init` does not write that line. The web version supports them as follows.

- **Listing and badge.** Models appear in the file list with a `TLA+` badge. Open one to edit it like any other file.
- **New model.** `+ New` accepts a name ending in `.tla`, such as `tla/Queue.tla`. The file name must be a valid module name (letters, digits, `_`, starting with a letter), and up to three sub-folders are allowed; missing folders are created for `.tla` files only. The new file starts as `---- MODULE Queue ----` … `====`. An existing file is never overwritten.
- **Enable models.** If `spec.toml` has no `formal` entry, a new model is not listed. A dialog shows the one line it would add (`formal = ["tla/*.tla"]`, placed before the first table header) and changes nothing until you press *Add to spec.toml*. The old file is kept as `spec.toml.bak-<UTC time>`. If a `formal` key already exists, spec web will not edit it: add the folder yourself.
- **Draft TLA+ model from this file** (TLA+ tab, with a spec file open). The file's rules are sent to your configured AI provider; use approved material only. The draft is a module with comment tags (`\* Spec: $Name "quote"`) that link invariants to rules. Spec web removes tags that name an unknown rule and quotes that are not in the rule, and lists the assumptions it wants you to confirm. You can edit the path and text, press *Check again*, and *Create model file*. Nothing is written until you press Create.
- **Check syntax** (TLA+ tab, with a model open) runs spec's built-in checker on the current text, saved or not.
- **What the checker is.** It is spec's built-in Go checker for TLA+ syntax and names. It does not run TLC or Java and does not show that any property holds. An AI-drafted model needs a person to read it and, if the model matters, a real TLC run outside spec web.
- **Model proposals.** A proposal that edits a model (`spec change --tla`) shows its file, module, touched definitions, the checker's state and diagnostics, and link findings. Applying a model edit with check errors asks you to confirm. Model proposals follow the same "Show only <file>" scope.
- Endpoints: `POST /api/model/draft`, `POST /api/model/check`, `POST /api/files/enable-formal`, all with the same token, Host and Origin checks as the others. Draft and check write nothing.

## Running TLC (model checking)

The TLA+ tab can run the **TLC model checker** on the open model. Unlike the built-in syntax checker, TLC explores the model's reachable states and reports whether the invariants and properties you name hold, with a step-by-step counterexample when they do not.

**It is off by default**, because running TLC executes the model on your computer. To turn it on, install a Java runtime and download `tla2tools.jar` from the official TLA+ releases (spec web does not bundle or download it; check its licence with your legal owner before distributing it), then start the server with the jar:

```
spec web --tlc-jar /path/to/tla2tools.jar --open
```

| Flag | Meaning |
| --- | --- |
| `--tlc-jar PATH` | The jar to use. Without it the panel only shows how to enable TLC. |
| `--tlc-sha256 HEX` | Refuse the jar unless its SHA-256 matches. Pin the jar your security team reviewed. The hash of the jar in use is printed at start-up. |
| `--java PROGRAM` | The `java` to use. Default: `java` on `PATH`. |

### Using the panel

1. Open a model (`tla/Cart.tla`) and choose the **TLA+** tab. The **Run TLC** section is below the syntax check.
2. **Configuration.** TLC needs a `.cfg`: which formula is the specification, which invariants to check, and a value for every `CONSTANT`. *Suggest from model* proposes one from the model's text: `SPECIFICATION Spec` (or `INIT`/`NEXT`), every definition tagged `\* Spec: $Rule` as an `INVARIANT` (or `PROPERTY` if it looks temporal), and a small starting value for each constant (`2`, or two placeholder members for a constant used as a set). **The values are starting bounds, not your rules. Set the sizes you want to check.** *Save next to model* writes `tla/Cart.cfg`; an earlier different version is kept as `Cart.cfg.bak`.
3. **Limits.** Time (default 60 s, at most 300 s), heap (default 512 MB, 128 to 2048 MB) and workers (default 1, at most 4).
4. **Run TLC / Cancel.** The text in the editor is what runs, saved or not. Cancel stops TLC and everything it started.

### Reading the result

| Verdict | Meaning |
| --- | --- |
| No violation found within these bounds | TLC explored every reachable state **for the constant values in the configuration** and checked only the invariants and properties it names. It says nothing about larger values, and it is not a proof of the business rule. |
| An invariant / property does not hold | A counterexample is shown as a table, one row per state, with changed values highlighted. If the violated definition has a `\* Spec: $Rule` tag, the rule is named. |
| Deadlock | A state with no next step was reached. If the model is meant to end, add `CHECK_DEADLOCK FALSE`. |
| TLC could not check this model | A configuration, parse or evaluation error. TLC's message is shown. |
| Time limit, memory, output limit, cancelled | The run stopped early. **Nothing is proved.** Make the constants smaller or raise the limit. |

### What keeps a run contained, and what does not

- A model may extend or instance only `Naturals`, `Integers`, `Sequences`, `FiniteSets`, `Bags` and `TLC`. Any other module is refused, as is any use of `IOUtils`, `IOExec`, `IOEnv`, `Serialize` or `Deserialize` (these can reach files or run commands). Comments are ignored for this check.
- The model must be one complete module whose name matches the file name. The configuration may hold only keyword, name, number, string and set syntax (no paths or shell characters).
- Each run uses a fresh private temporary folder (mode 0700) holding only the model and the configuration, a minimal environment (no inherited variables, `HOME` and `TMPDIR` inside that folder) and its own process group, and the folder is deleted afterwards.
- Limits: a wall-clock limit that kills Java and its children, a Java heap limit (`-Xmx`), an output cap of 1 MB, and one run at a time (a second is refused, not queued). The heap limit does not cover all of Java's memory (off-heap and the JVM itself use more).
- The run happens as **your operating-system user** on your machine. This is risk reduction, **not a sandbox**: it does not block network access or contain a bug in Java or TLC. Run only models you or your team wrote or reviewed, and for a shared or production host use a container or a locked-down account. Models drafted by the AI must be read by a person before they are run.
- The endpoints (`/api/tlc/status`, `/suggest`, `/config`, `/run`) use the same token, Host and Origin checks as the rest. If the browser tab closes or Cancel is pressed, the run is stopped.
- Nothing about a run is sent to an AI provider. The checker's output stays on your machine.

### Tested and not tested

The runner and its parser are tested against output captured from a real TLC (version `2026.12.24.201134`): passing, invariant violation, deadlock, a temporal property, configuration, parse and evaluation errors, and a run stopped by a progress report. The timeout, cancel, one-at-a-time and refusal behaviour were run for real. TLC's output text can change between versions; if a run shows "TLC could not check this model" with an unexpected message, the TLC output section shows exactly what it printed.
