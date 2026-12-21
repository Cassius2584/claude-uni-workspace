---
name: setup-tutor
description: Set up Tutor, the voice-and-whiteboard tutor app (github.com/Cassius2584/tutor), on the student's Mac and connect it to this workspace. Converts their course materials (PDFs, slides, handouts, notes, past papers) into Markdown chapter notes inside each module folder, helps them publish and install tutor.html as their own Mac app, writes the Tutor profile (~/.config/crew-room/profile.json), and explains turning on Claude's voice. Use when the student says "set up the tutor", "set up Tutor", "install the tutor", "use Tutor with my notes", or "convert my slides for the tutor".
---

# Set up Tutor

Tutor is a separate app: one HTML file, published as the student's own Claude artifact and installed as a Mac app. It
reads Markdown in a study folder, and here that folder is this workspace. The workspace and Tutor share file
conventions, not code: nothing here calls Tutor and Tutor runs none of these skills. This skill does the setup that
connects them. Repo and install guide: https://github.com/Cassius2584/tutor (`docs/INSTALL.md`, `docs/UNI-WORKSPACE.md`).

**Assume the student has never used a terminal or written code.** Do every command yourself and never ask them to
open a terminal, edit a file or paste anything but chat messages. Use plain words and keep it friendly and brief.

Do the steps in order, say what's done and what's next in one short list at the start, and skip what's already
done. Steps marked **(student)** need the student to click or approve something: say exactly what to click, then wait.

## 0. Prerequisites
Check, and say which is missing. Don't install anything for them.
- **A Mac** (`uname` says Darwin). Tutor is Mac-only; the iPad is only a second screen. If it isn't a Mac, stop and say so.
- **The Claude desktop app**, able to publish artifacts and install one as an app.
- **Claude Code signed in** (it is, if this session runs). Note the path from `command -v claude` for the profile.
- **Chrome** (`/Applications/Google Chrome.app` exists). Only needed for Claude's experimental voice. Without it Tutor still
  works as text and handwriting; say that and carry on.
- **This is the workspace folder** and `projects/` has at least one module (`projects/PROFILE.md`). If not, say "set
  up" first (`setup-workspace`).
- **The Tutor repo.** If `~/tutor/tutor.html` (or `~/projects/tutor/tutor.html`, or a clone nearby) doesn't exist,
  download it yourself: check `git --version` and set git up if it's missing (macOS: `xcode-select --install`, they
  click **Install** in Apple's dialog; no GitHub account is needed, the repo is public), then
  `git clone https://github.com/Cassius2584/tutor.git ~/tutor` (home folder, not iCloud or OneDrive) and tell them
  where it went. Keep the `.git` folder: it's how "update Tutor" works later. Never run anything from it except `git`.

## 1. Course materials → Markdown
Ask where the course materials are (PDFs, slides, handouts, notes, past papers; a folder, Downloads, Moodle
downloads already in `projects/*/resources/`) and which modules to do now. Check `resources/` of each module first:
files there are already in the workspace.

For each module, convert into **that module's folder** (the conventions in `CLAUDE.md` apply: relative links,
lowercase-hyphenated filenames, one Log line per addition):

| Material | Goes to | Becomes |
|---|---|---|
| Lecture notes, slides, handouts by chapter or topic | `chapters/ch<N>-<topic>.md` | One note per chapter in the card format below |
| A weekly lecture log (optional) | `lectures/week-NN-<topic>.md` | As the workspace already uses it |
| Problem sheets, past papers, solutions | `coursework/` (a subfolder per sheet or paper, solutions in their own file) | Markdown copy of the questions and, separately, any solutions |
| The original files | `resources/` | Copied unchanged if they aren't there yet |

Rules:
- **Summarise nothing away.** Every definition, theorem, lemma, method, worked example and proof in the source goes
  in, in the author's order and wording of the statements. Leave out only what can't be read (scanned pages, missing
  symbols) and list it; never guess.
- **Ask before overwriting** any existing file, and never touch a note the student wrote: write the converted note
  beside it with a different name and say so.
- Read the PDFs or slides in full before writing a chapter; look at page images for diagrams and tables instead of
  assuming. Convert in chunks per chapter, not the whole module in one go.
- Add one `## Log` line to the module's `MODULE.md` per batch ("<date>: converted ch1–ch4 from the lecture slides for
  Tutor").

**Chapter note format** (Tutor's Results panel parses exactly this; the code is `parseResults` in `tutor.html`):

```markdown
---
cssclasses: [notes]
---
# Ch4 Units and primitive roots

One or two lines on what the chapter covers.

## 4.1 Units

### Unit group

> [!def] Definition 4.1
> The statement, complete, with maths as $$ blocks or inline $...$.
>
> > [!eg]
> > A worked example from the source.

### Euler's theorem

> [!thm] Theorem 4.2
> The statement.
>
> > [!proof]- Proof
> > The proof from the source, complete.

## Self-test
Questions from the source, if any.
```

- `### Name` heading, then straight away the card: `[!def]` for definitions, `[!thm]` for theorems, lemmas and
  propositions, `[!test]` for a statistical test or method, `[!topic]` for anything else. Nested boxes use `> > [!eg]`,
  `> > [!remark]`, `> > [!caution]`, `> > [!proof]-` (folded).
- No headings inside callouts, no maths in headings. Display maths with `$$` alone on its own line and a blank line
  around it; inline maths in `$...$`.
- Tutor stops reading a chapter at a `## Self-test` or `## Log` heading, so put questions and logs under those.
- Name the file `ch<N>-<topic>.md` so Tutor can number it.

When a module is done, show the student: what was converted (files and chapter titles), what was skipped and why,
and anything that looked wrong in the source. Ask them to check one chapter against the original before moving on to
the next module. A module with no `chapters/` still works in Tutor for free chat, but the Results panel, learn and
proof sessions need them.

## 2. Publish and install Tutor
1. **Publish.** Ask first: "I'll publish Tutor as a private app in your Claude account (only you can see it). OK?"
   Then, if this session has an artifact publishing tool, publish `<path>/tutor.html` yourself (served as `index.html`, title
   "Tutor"; it starts private) and keep the claude.ai link it returns, so they have nothing to copy. Call the artifact
   guide first, and read the file in full as the tool requires (about 480 KB: do it in chunks and tell them it will
   take a minute). If you have no such tool,
   **(student)** ask them to start a normal chat in the Claude desktop app, attach or add the Tutor folder (say you're
   not sure of the exact buttons if you aren't), say "publish the file tutor.html as an artifact", and paste you the link. (Not tested end to end with a new user.)
2. **(student) Install.** Tell them to open the artifact and look for **Install as Mac app** in the artifact's menu (say you're not sure exactly
   where it sits). It asks for
   `full-access`, `menu-bar` and `shortcuts`. Explain in one line what `full-access` means (the app can run
   processes and read files on their Mac, such as the Claude CLI) and that the Tutor README's Privacy section has the
   detail; they can read `tutor.html` first. Don't approve the prompt for them.
3. Get the artifact's **claude.ai link** if you didn't get it in step 1. You need it for the profile.

## 3. Write the profile
`~/.config/crew-room/profile.json`. **Never overwrite an existing file.** If it exists, read it, tell the student
which keys you'll add or change, and merge: keep every key you don't set (Crew Room shares this file). Create
`~/.config` folders as needed. Ask for the name if you don't know it.

Keys to set (spec: `shared/profile.md` in the Tutor repo):

```json
{
  "name": "<their first name>",
  "about": "<one line, optional; ask>",
  "locale": "en-GB",
  "claudePath": "<output of command -v claude, or leave out>",
  "tutor": {
    "studyFolder": "<absolute path of this workspace>",
    "timetable": "obsidian-full-calendar",
    "artifactUrl": "<the claude.ai link from step 2>"
  }
}
```

- `locale`: from the student's PROFILE.md or ask.
- Leave `voice` out: the default is `none` (no voice). Don't write a voice provider.
- `tutor.artifactUrl` must be a `https://claude.ai/artifact/<id>` link; Tutor ignores anything else.
- `tutor.timetable`: `"obsidian-full-calendar"` if `timetable/blocks/` exists in the workspace, else `"none"`.
  Tutor also switches it on itself when the study folder has `timetable/blocks/`.
- **Layout and subject.** Nothing to configure: the subject stays `maths`, and Tutor recognises a workspace vault
  (a `projects/` folder plus `timetable/blocks/` or `projects/DEADLINES.md`) and reads topics from `projects/`.
  Tutor only ships a maths pack. If their modules aren't maths, say so honestly: other subjects get the same tutor
  with maths-flavoured prompts until a pack is written (see `packs/README.md` in the Tutor repo). Folders starting
  `_` are skipped, but `EXAMPLE-…` is not: tell them to ignore it.
- **Block-done.** The public workspace has no `timetable/done.py` or `revision-plan.md`. Tutor switches off what is
  missing at startup, so blocks can't be marked done from Tutor and it doesn't offer to. Say so in one line.
- **Never write secrets** into the profile or the workspace. The artifact link is not a secret.

## 4. First run and voice **(student)**
Tell them, briefly:
1. Open Tutor from the Applications folder or menu bar. If the status says "Mac offline", the app isn't running.
2. Start a session. If the study folder isn't set it asks with a folder picker (or use Choose study folder under
   "Notes and timetable" in the side panel): choose this workspace folder. The start sheet then says "Linked to
   your vault", each module is offered as a topic, and blocks from `timetable/blocks/` appear if present.
3. Voice is optional and off by default. Tell them the three tiers in two sentences: Tutor works fully with typing,
   photos and handwriting; for real voice the recommended route is Google Chirp (a Google Cloud project with billing
   enabled, free within the free tier; `docs/ADVANCED-VOICE.md` in the Tutor repo), and Claude's experimental voice
   needs no setup: open the artifact link in Chrome (or the Claude desktop app's main window) while the app runs,
   press **Start voice** in the strip above the message box, and answer with the **Talk** button or Control+Option+M
   (double-tap fn is unconfirmed). It can rate-limit, needs the page open and visible, and isn't offered on iPad or
   Safari. They may need to **allow the microphone** in Chrome.
4. Don't change the voice settings for them; `README.md` in the Tutor repo has the details.
5. Voice isn't available on iPad, which is a writing and second screen only (`docs/IPAD.md` in the Tutor repo).

## 5. Updating later
If they say "update Tutor": `git pull` in the Tutor folder (if `git status` shows changes of theirs, say so and ask
first), tell them what changed in a line or two, and, only if they agree, publish `tutor.html` as a **new version of
their existing artifact** so the link stays the same and the installed app updates (the artifact's slug is in
`tutor.artifactUrl` in the profile). If you can't republish, tell them to ask a normal chat in the Claude app.

## 6. Finish
Reply with: which modules were converted (chapters per module), what was skipped, the profile keys written or
merged, which steps are waiting on the student (publish and install, microphone, picking the folder) and the first
thing to try ("start a session on <module>, type Learn"). Mention that nothing has been tested end to end on a fresh
workspace beyond what the Tutor docs say. If anything failed, say what and where Tutor's log is (menu, Log).
