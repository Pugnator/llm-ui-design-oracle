# UI Conflicts

Where the sources disagree, what caused the disagreement, and how the oracle
resolves it. Every conflict below was found by reading the sources, not
anticipated in the abstract.

A conflict is recorded even when the resolution is obvious. Silent choices are
what make a spec untrustworthy later.

---

## C1 — "Calm and decluttered" vs. the density a professional tool needs

**Positions**

- **Tier 1.** Windows 11 design principles: *"Calm — Windows 11 is softer and
  decluttered; it fades into the background."* Color: *"emphasizing significant
  items only when necessary."*
- **Tier 2.** Cooper, *About Face* 4e, Ch. 9 (PDF p.241, book p.213):
  *"Sovereign interfaces should feature a conservative visual style… This gives
  you, the designer, freedom to do more with fewer pixels. Toolbars and their
  controls can be smaller than normal. Auxiliary controls such as screen
  splitters, rulers, and scrollbars can be smaller and more closely spaced."*
  And on colour: *"Big colorful controls may look really cool to newcomers, but
  they seem garish after a couple of weeks of daily use. Tiny dots or accents of
  color will have more effect in the long run."*

**Cause of the difference**

Audience and dwell time, not era. The Windows principles describe the *shell*
and consumer apps, which a user passes through. Cooper is describing
applications a user inhabits for hours and becomes expert in. Both texts are
current in their own domain.

**Resolution**

Not a contradiction once posture is named. The oracle adopts Cooper's posture
distinction as its organising axis (`UI-ARCH-001`) and applies "calm" as
*restraint in colour and ornament*, not as *low information density*:

- Sovereign surfaces (the main workspace) MAY be dense, with tightly spaced
  auxiliary controls and small accents of colour rather than large ones.
- Transient surfaces (popups, flyouts, the word-info card) MUST be bold,
  obvious and generously spaced — Cooper is explicit that transient UI needs
  larger controls and unambiguous labels, which coincides with "calm".

**Confidence** HIGH. The two sources are addressing different postures and
Cooper says so directly.

---

## C2 — Microsoft contradicts itself on truncation, on one page

**Positions**, both from
[Typography in Windows](https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/typography)
(Microsoft Learn displays “Last updated” 2026-04-14; rechecked 2026-09-18):

- "Typography best practices in Windows 11" table, *Truncation* row:
  *"Use ellipses in most cases; clipping is only used in rare cases."*
- "Clipping and ellipses" section, a few screens later: *"we recommend clipping
  the text and inserting ellipses"*, then a **Do**: *"Clip text, and wrap if
  multiple lines are enabled"* and a **Don't**: *"Don't use ellipses to avoid
  visual clutter."* Followed by a Note: *"If containers are not well-defined
  (for example, no differentiating background color), or when there is a link
  to see more text, then use ellipses."*

**Cause**

Two passages written at different times and never reconciled. The prose section
reads as the Windows 10-era guidance; the best-practices table as the Windows 11
overlay. The page gives no precedence.

**Resolution**

Follow the **Note**, which is the only passage that states a *condition* rather
than a preference, and which both other passages can be read as consistent with:

- Ellipsis when the container edge is not itself visible, or when a "more"
  affordance exists.
- Clipping when the container is clearly bounded (its own background, border or
  pane edge) so the clip is self-evidently a clip.

Recorded as `UI-TYPO-006`, marked MEDIUM confidence precisely because the
source is self-contradictory. **Do not cite this page as settled.**

---

## C3 — Legacy dialog guidance vs. current WinUI dialog controls

**Positions**

- **Tier 3.** Win32 UX Guide, "Windows 7 Dialog Boxes": detailed normative
  rules — *"Don't use OK buttons in modeless dialog boxes. Rather, modeless
  dialogs should use task-specific commit buttons (for example, Find)"*;
  *"Don't use Cancel buttons in modeless dialog boxes. Rather, use Close
  instead"*; *"Use modeless error handling (in-place errors or balloons) for
  user input problems."*
- **Tier 1.** Commanding basics: dialogs are *"modal UI overlays… Dialogs can
  be disruptive and should only be used in certain situations"*, plus a list of
  when to confirm versus when to offer undo. The current guidelines index files
  the Win32 pages under "Historical design guidelines… For apps you build
  today, follow the current Fluent guidance above."

**Cause**

Source age plus scope. The modern page covers *whether* to show a dialog; the
legacy page covers *how a dialog should behave* in far more detail, and current
docs have no replacement for that detail.

**Resolution**

Split by layer, which is the oracle's general legacy policy:

- **Whether/when** a dialog appears → Tier 1 wins.
- **Button semantics, commit/cancel wording, Enter/Escape, modeless behaviour**
  → Tier 3 is `STILL_VALID_INTERACTION_PRINCIPLE` and is adopted, because nothing current supersedes
  it and the rules are about interaction, not appearance.
- **Every visual aspect** of the legacy pages → VISUALLY OBSOLETE, discarded.

**Confidence** HIGH for the split; the modern index explicitly blesses reading
legacy pages for context while forbidding their visuals.

---

## C4 — A source named in the brief turned out not to be a source

**Position**

The brief lists `fluent2.microsoft.design/components/windows` as a primary
source. Fetched 2026-09-18: the page documents **no components**. It is
navigational and states *"To get the building blocks for crafting Windows
experiences, use WinUI."* No sizes, no spacing, no usage rules.

**Resolution**

Recorded in the matrix as unusable, and **no oracle rule cites it**. Component
authority is deferred to WinUI documentation and the WinUI 3 Gallery — neither
of which was verified here, so the oracle issues no control-level rules at all.
This is a gap, stated as one, rather than a set of plausible-sounding invented
defaults.

**Confidence** HIGH (direct observation).

---

## C5 — "Prefer direct manipulation" vs. keyboard-first expert work

**Positions**

- **Tier 1.** Commanding basics: *"Always try to let users manipulate content
  directly rather than through commands that act on the content, such as
  dragging and dropping to rearrange list items rather than up and down command
  buttons."*
- **Tier 2.** Cooper devotes Ch. 12 to *excise* — work the product imposes that
  does not advance the user's goal — and treats repetitive mouse work in a
  sovereign application as exactly that. Johnson Ch. 13 (Fitts' Law, Steering
  Law) quantifies why pointing costs grow with distance and precision.

**Cause**

Consumer/discoverability assumptions versus repeated-use efficiency. Direct
manipulation is the best *first* experience and often the worst *thousandth*.

**Resolution**

Both, ranked by frequency, in `UI-CMD-002` and the expert-workflow section:
direct manipulation MUST exist as the discoverable path; any operation on the
primary repeated loop MUST also have a keyboard path. Neither may be the only
one. Drag-only or mouse-only interactions on a repeated operation are treated
as excise.

**Confidence** HIGH.

---

## C6 — Legibility minimums vs. wanting more on screen

**Positions**

- **Tier 1.** Typography gives the minimums as a table row — *"Minimum
  values"*, *"14px Semibold, 12px Regular"* — with the note *"Text smaller
  than these sizes and weights are illegible in some languages"*.
  Accessibility: text must survive `TextScaleFactor` up to **2.25**.
- **Pressure from the domain.** A dense workspace invites shrinking text to
  fit more panes.

**Cause**

Not a source conflict — a source constraint colliding with a design wish.

**Resolution**

The minimums are treated as a hard floor (`UI-TYPO-002`, MUST). The Microsoft
wording — *"illegible in some languages"* — is decisive for any project whose
profile lists a CJK script: the same page assigns **Yu Gothic UI** as the
Japanese UI font, and CJK glyphs carry more strokes per em than Latin.
Density is bought with layout, not with type size.

**Confidence** HIGH.

---

## C7 — Colour as the carrier of meaning

**Positions**

- **Tier 1.** Color: *"Use color to indicate interactivity… choose one color to
  indicate elements of your application that are interactive"*; accent colour
  also signals *"the state of an interactive object or control"*. Also: ~8% of
  men and 0.5% of women are red-green colourblind, so *"avoid using these color
  combinations as the sole differentiator."*
- **Tier 2.** Johnson Ch. 4, "Our Color Vision is Limited": discriminability
  depends on presentation, and external factors (size, separation, ambient
  light) degrade it.

**Cause**

The first two Tier 1 statements are in tension with each other: one colour for
interactivity *and* accent for state means accent is doing two jobs.

**Resolution**

Colour is permitted as a **redundant** channel only (`UI-COLOR-003`). Every
state that colour expresses MUST also be expressed by at least one of: shape,
position, icon, text, weight, or border. This satisfies both Microsoft
statements without making either load-bearing alone, and it is the only reading
compatible with the colourblindness figure on the same page.

**Confidence** HIGH.

---

## C8 — A requested foundational source was unavailable — **CLOSED 2026-09-18**

**Original entry.** Norman, *The Design of Everyday Things*, was named in the
brief but absent from `docs/`. Rather than cite it from memory — which
would be fabricating provenance — the oracle attributed affordance, feedback
and mapping reasoning to the sources actually read, or marked it DERIVED, and
§5 was thinner on conceptual vocabulary than the brief envisaged.

**Resolution.** The book was added and read (revised edition, 369 pp.;
Chs. 1, 2 and 5 in detail). The oracle was revised rather than merely
annotated:

- `UI-GLOBAL-005` … `UI-GLOBAL-009` added, quoting the seven fundamental
  design principles (Ch. 2, pp. 72–73) and the affordance/signifier
  distinction (Ch. 1, pp. 13–14).
- `UI-ERR-002` re-grounded: the slip/mistake taxonomy originates with Norman
  (Ch. 5, pp. 189–204), with Johnson applying it to interfaces. Confidence
  raised MEDIUM → HIGH now that two sources support it.
- `UI-ERR-003` re-grounded on *"Human Error? No, Bad Design"* (Ch. 5), which
  states the general case that Johnson states for recognition specifically.

**No rule was contradicted by the addition** — which is the useful outcome to
record. The DERIVED rules written in Norman's absence turned out to be
consistent with him; several are now SOURCE rules instead, and the reasoning
that stood in for him has been replaced by the citation.

**Confidence** HIGH (direct observation, both before and after).

---

## C9 — Progressive disclosure vs. simultaneous expert context

**Positions**

- **Tidwell, Ch. 4, Collapsible Panels:** hide noncritical supporting modules
  and return their space to primary content; this reduces clutter.
- **Tidwell, Ch. 9, Data Brushing; Johnson, Ch. 7:** simultaneous linked views
  reveal the same data in different contexts and avoid moving status into
  fragile working memory.
- **Cooper, Ch. 9:** a sovereign application can spend more pixels on persistent
  tools and supporting information than a transient one.

**Cause**

Task simultaneity and frequency. Progressive disclosure helps when information
is optional or sequential. It hurts when comparison across representations is
the task itself.

**Resolution**

Keep primary comparison context simultaneously visible; make genuinely optional
inspectors/panes collapsible and persist the user's choice. Do not hide repeated
commands or source evidence merely to achieve a sparse appearance. Applied by
`UI-ARCH-003`, `UI-LAY-001`, `UI-SEL-003` and `UI-OCR-002`.

**Confidence** HIGH for the conditional split; no source supplies exact pane
defaults.

---

## C10 — One coherent window vs. Many Workspaces

**Positions**

- **Cooper, Ch. 18, book pp. 439–444:** several top-level windows on a small
  screen are not a good general solution, though they have important occasional
  uses; unmanaged windows create overhead.
- **Tidwell, Ch. 2, book pp. 80–83:** visual editors commonly provide Many
  Workspaces so documents or states can be used in parallel.

**Cause**

One tightly coupled task versus deliberate parallel work; small screen versus
multi-monitor; incidental popups versus user-owned document/workspace windows.

**Resolution**

`UI-ARCH-004` defaults one task/document to a pane-capable sovereign window and
permits deliberate multi-document, comparison or multi-monitor windows. Routine
commands do not spawn windows merely to arrange controls.

**Confidence** MEDIUM. Current WinUI multi-window and accessibility mechanics
remain unverified.

---

## C11 — Avoid modes vs. use modes to reduce controls and gestures

**Positions**

- **Johnson, Ch. 7, book pp. 114–115:** modes can provide more functions with
  fewer controls/gestures, but burden memory and cause mode errors when feedback
  is weak.
- **Johnson, Ch. 15, book pp. 267–269:** avoid modes where appropriate, while
  warning that separate controls can increase description slips; otherwise use
  strong status feedback, reversion and spring-loading.
- **Cooper, Ch. 18, book pp. 494–496:** small modal toolsets can work, while
  large sets create switching excise for intermediate users.

**Cause**

Control/gesture economy versus hidden state, plus working-set size and user
frequency.

**Resolution**

The oracle neither mandates nor bans modes. If the architecture uses them,
`UI-MODE-001` … `003` require visible status, explicit entry/exit and preference
for spring-loaded or bounded exceptional modes. Test the alternative for
description slips rather than manufacturing a compromise by adding controls.

**Confidence** HIGH.

---

## C12 — Spinner until ten seconds vs. progress after a few seconds

**Positions**

- **Oracle 1.0.0 synthesis:** `UI-FB-003` used the 6–30 s unit-task range and a
  ~10 s review threshold for determinate progress.
- **Johnson, Ch. 14, book pp. 248–252:** acknowledge by about 0.1 s; communicate
  continued work by about 1 s; use progress for operations longer than a few
  seconds. The 10 s value describes attention without refresh, not the initial
  progress threshold.

**Cause**

The earlier synthesis collapsed distinct timing contexts from one chapter.
This is an oracle defect, not a disagreement between sources.

**Resolution**

2.0.0 corrects `UI-FB-003` and AP-16: progress/remaining work begins after a few
seconds when estimable; a spinner is for genuinely indeterminate brief work.
The 10 s value remains explanatory evidence about context reconstruction.

**Confidence** HIGH (direct correction against the local EPUB).

## C13 — "Put the most important information at the end" vs. "lead with it"

**Positions**

- **Tier 2, `CLIG` Errors:** *"Consider where the user will look first. Put
  the most important information at the end of the output."*
- **Tier 1, `MS-WRITING`:** *"Lead with what's important … always present
  the core of an idea before you add onto it."* **Tier 2, `GOVUK-WG`:** *"Put
  the most important information first"*, the inverted pyramid. **Tier 3,
  `WIN7-TEXT` UI Text:** the same inverted pyramid, and a measured scan order
  in which static text is read last if at all.

**Cause of the difference**

The medium. Terminal output scrolls upward and the prompt returns at the
bottom, so the last line is the one nearest the cursor and the one the eye
lands on. A dialog does not scroll and the eye enters at the top left. Both
sources are right about where their reader looks first.

**Resolution**

The module takes the GUI position for every surface it covers. `CLIG`'s
rule is recorded here so a reviewer who knows it does not apply it to a
dialog, and so a project with a terminal surface knows it exists. `UI-TEXT-001`
orders a message *happened / means / do* from the top.

**4.0.0.** The `cli` module takes `CLIG`'s position for surfaces classified
`cli` (`UI-CLI-011`): the three-part shape is unchanged, and the part that
tells the operator what to do is printed last, because that is where the eye
lands when the prompt returns.

**Confidence** HIGH. `CLIG` states its own scope ("if you are creating a GUI
program, this guide is not for you").

---

## C14 — "Never say please or sorry" vs. "say them when it costs the operator"

**Positions**

- **Tier 2, `GOVUK-DS` Error message:** do not use *"please"* "because it
  implies a choice"; do not use *"sorry"* "because it does not help fix the
  problem". `GOVUK-WG`: "there's usually no need to say 'please'".
- **Tier 3, `WIN7-TEXT` Style and Tone / Error Messages:** "limit please to
  situations that inconvenience the user in some way" — waiting, repeating a
  task; "use sorry only in error messages that result in serious problems for
  the user (for example, data loss)". **Tier 1, `MS-WRITING`** carries the
  same apologetic register in its own example: *"But don't worry — your
  picture will be waiting"*.
- And **`GOVUK-DS` itself**, on its "there is a problem with the service" and
  "service unavailable" pages: the mandated H1 is *"Sorry, there is a problem
  with the service"* — the case where the service, not the person, has
  failed. The pattern's own research list includes "if people expect to see
  please and sorry" as an open question.

**Cause of the difference**

Scope. GOV.UK's error-message rule is about **validation** — the person typed
something the form will not take — and there an apology is misplaced and a
"please" implies the field is optional. Win32's rule is about **every**
message, and it reserves both words for the one case GOV.UK also uses
"sorry": the software has cost the person something.

**Resolution**

`UI-TEXT-004`: neither word by default; *please* only where the operator is
asked to bear an inconvenience the software caused; *sorry* only where they
have lost something. Never as softening. This is consistent with every
source's practice, including GOV.UK's.

**Confidence** HIGH. The positions reconcile once the scope of each is read.

---

## C15 — "Active voice" vs. "passive to avoid blame"

**Positions**

- **Every source:** active voice. `MS-WRITING`: "throughout your app".
  `GOVUK-WG`: "the active voice is more direct". `MS-STYLE` Verbs: "keep it
  active whenever you can". `WIN7-TEXT` Style and Tone: "use the active voice".
- **Every Microsoft source, in the same breath:** the passive when the user
  is the subject of a mistake. `MS-STYLE` Verbs lists it first among the
  passive's uses: "avoiding condescending text or blaming the customer,
  especially in errors, warnings, or notifications". `WIN7-TEXT`: "use the
  passive voice when the user is the subject and might feel blamed for the
  error if the active voice were used". GOV.UK does not name the passive but
  bans *"you forgot"* and requires "positive language", which lands in the
  same place.

**Cause of the difference**

Not a conflict but a precedence question, and the sources do not say which
rule wins when both apply. Left unstated, a reviewer can fail a blame-free
passive sentence under the active-voice rule.

**Resolution**

`UI-TEXT-003` (no blame) takes precedence over `UI-TEXT-007` (active voice),
and `UI-TEXT-007` says so in its text. Instructions are active and
imperative; the statement of what went wrong is whichever voice does not
make the operator its subject.

**Confidence** HIGH. The Microsoft sources state the exception explicitly;
the resolution only orders them.

---

## C16 — A toolkit's stated scope vs. a product built on it (Dear ImGui)

**Positions**

- **Tier 1 (toolkit), `IMGUI-README`:** the library is for *"content creation
  tools and visualization / debug tools (as opposed to UI for the average
  end-user)"*, and *"full internationalization … and accessibility features
  are not supported."* `IMGUI-CPP`: *"Designed primarily for developers and
  content-creators, not the typical end-user!"*
- **Tier 1 (toolkit), `IMGUI-FAQ`:** *"Can you create elaborate/serious tools
  with Dear ImGui? Yes … built to be efficient and scalable toward the needs
  for AAA-quality applications running all day."*
- **The contract, §5:** accessibility MUSTs may not be derogated; a project
  that cannot meet them is non-conformant and says so.

**Cause of the difference**

Not a disagreement between sources. A toolkit states its own scope; a project
decides to use it beyond that scope; the contract has no vocabulary for "the
rule is right and the toolkit cannot do it", so a review must either pass a
rule that was not met or fail it forever.

**Resolution**

The oracle does not adjudicate toolkit choice. The contract gains a reporting
class, `N/A (TOOLKIT)` (§5), and a conformance qualifier, `(toolkit-limited)`
(§6), so that a review states the limit rather than hiding it. The `imgui`
module lists, rule by rule, what the toolkit cannot do (three rules, all
accessibility), what it does in another form (restated as `UI-IMGUI-` rules)
and what applies unchanged. Everything the toolkit *can* do — keyboard
navigation, a text scale, tooltips for every icon — is required in full,
because the toolkit's scope statement excuses only what it excludes.

**Confidence** HIGH (direct observation of the source's scope statements and
of the public header).

---

## C17 — "Confirm only the unrecoverable" vs. graded confirmation on the command line

**Positions**

- **Tier 1, `MS-COMMAND` (as `UI-DLG-003`):** confirm only actions that
  *"can't be undone and have major consequences"*; for everything reversible,
  offer undo instead, because confirmations *"are a hindrance whenever the
  user is trying to perform an action intentionally."*
- **Tier 2, `CLIG` Arguments and flags, corroborated by `12F-CLI` §7 (typing
  the app name again to confirm a destroy):** three grades — *mild* (*"you might
  want to prompt for confirmation, you might not"*), *moderate* (*"You usually
  want to prompt … Consider giving the user a way to 'dry run'"*), *severe*
  (*"make it hard to confirm by accident … type something non-trivial such as
  the name of the thing"*) — and always a flag (`--force`,
  `--confirm=<name>`) so a script can answer.

**Cause of the difference**

The medium. The GUI rule rests on undo being available as the alternative to
asking; a command-line operation generally has no undo, and it is also run by
scripts that cannot answer a prompt at all.

**Resolution**

One principle, different substitutes. On a `cli` surface, "recoverable" is
supplied by a dry run and an explicit verb rather than by undo; confirmation
scales with consequence rather than being binary; and every prompt has a flag
equivalent so that the confirmation never becomes a hang (`UI-CLI-015`,
`UI-CLI-013`). `UI-DLG-003` is unchanged for GUI surfaces. Both sources agree
on the point that matters most: a confirmation answered by reflex protects
nobody, which is why the severe grade asks for a typed name and the GUI rule
forbids a destructive default (`UI-DLG-005`).

**Confidence** HIGH.

---

## C18 — What an error line starts with

**Positions**

- **Tier 2, `GNU-STD` 4.4 Formatting Error Messages:** a noninteractive
  program's error is *"program: message"* or
  *"program:sourcefile:lineno: message"*; the message *"should not begin with
  a capital letter when it follows a program name"* and *"should not end with
  a period."* In an *interactive* program *"it is better not to include the
  program name … The place to indicate which program is running is in the
  prompt."*
- **Tier 2, `12F-CLI` §5:** a great error message contains, as five bullets,
  an *"Error code"*, an *"Error title"*, an *"Error description (Optional)"*,
  *"How to fix the error"* and a *"URL for more information"*; the worked
  example opens `Error: EPERM - Invalid permissions on myfile.out`.
- **Tier 2, `CLIG` Output:** *"Don't treat stderr like a log file, at least
  not by default. Don't print log level labels (ERR, WARN, etc.) or extraneous
  contextual information, unless in verbose mode."*

**Cause of the difference**

Three different jobs for the first few characters. GNU is identifying the
*speaker*, which matters when output is interleaved from a pipeline or a
build. `12F-CLI` is identifying the *kind* of thing, which matters when a
person is scanning a screen. `CLIG` is rejecting a *severity level*, which is
a log file's vocabulary and tells the reader nothing they cannot see.

**Resolution**

They are compatible once the three are separated. `UI-CLI-011` requires the
GNU form — the program name, lower case after it, no trailing period — because
that is the one a machine and a pipeline can rely on. A single `Error:` title
line is permitted as `12F-CLI` shows it, since a title is not a level. A
log-level label (`ERR`, `WARN`, `INFO`, `DEBUG`) is forbidden outside verbose
mode, as `CLIG` says. The checker enforces the last two automatically and
raises the GNU prefix as a question when it is absent, because a program may
legitimately be interactive at that moment.

**Confidence** HIGH. Each source is explicit and none contradicts another
once the subject of each statement is read.

---

## C19 — "Never depend on the output device" vs. the TTY heuristic

**Positions**

- **Tier 2, `GNU-STD` 4.5 Standards for Interfaces Generally:** *"please
  don't make the behavior of a command-line program depend on the type of
  output device it gets as standard output or standard input. Device
  independence is an important principle of the system's design; do not
  compromise it merely to save someone from typing an option now and then."*
  It allows one exception, for binary output to a terminal, and concedes that
  *"Variation in error message syntax when using a terminal is ok."*
- **Tier 2, `CLIG` Output, and `12F-CLI` §6, and `HEROKU-CLI`:** the TTY
  heuristic is the foundation — colour, spinners, progress bars, pagers and
  prompts all switch on whether the stream is a terminal. *"If stdout is not
  an interactive terminal, don't display any animations."*

**Cause of the difference**

Age and subject. GNU is defending the *content* of output: `ls` giving
different columns to a pipe than to a screen is a trap for scripts, and GNU
supplies `dir` precisely to escape it. The newer guides are switching
*presentation*: the same records, with or without colour and cursor motion.
GNU's own concession about error syntax shows the line it is drawing.

**Resolution**

Content is device-independent; presentation is not. `UI-CLI-008` requires the
data and its meaning to be identical either way, which is GNU's principle, and
is why `--json` and `--plain` exist rather than a hidden change of format.
`UI-CLI-009` and `UI-CLI-012` require colour, animation and paging to switch
off when the stream is not a terminal, which is the newer guides' point and
which GNU's text does not actually forbid. Where a program must change
*content* — a listing that is a table for a person and one record per line for
a pipe — it does so under an explicit flag, never by detection.

**Confidence** HIGH. The resolution is GNU's own distinction, applied to
features GNU predates.

---

## C20 — May a product ever be funny, or sorry?

**Positions**

- **Tier 2, `GERR` Set the tone:** *"Don't attempt to make error messages
  humorous"*, because *"Errors frustrate users. Angry users are generally not
  receptive to humor"* and *"Users can misinterpret humor."* On apology:
  *"avoid the words 'sorry' or 'please.'"*
- **Tier 3, `WIN7-TEXT` Style and Tone**, and **Tier 2, `GOVUK-DS`**: the same
  position, already recorded as `C14` — both words reserved for a real cost to
  the reader.
- **Tier 2, `NNG-ERR`:** agrees for the ordinary case (*"Avoid humor since it
  can become stale if users encounter the error frequently"*) and then makes an
  exception: *"Mitigate total failure with novelty … sometimes users may
  encounter an error so catastrophic … there is no recourse but to wait or try
  again later. It's these specific moments … where blending an apology with
  something surprising or novel may salvage a disappointing situation."*
- **Tier 2, `DI3` Ch. 10, Error Messages:** *"Be polite: 'Sorry, but something
  went wrong! Please click Go again' versus 'JavaScript Error 693'."*

**Cause of the difference**

Stakes and medium. NN/g scopes its own exception three times in the sentence
that states it — *"so catastrophic"*, *"which should be rare and avoided at
all costs"*, *"low-stakes experiences"* — and its examples are consumer
services during a total outage. Tidwell's contrast case is a raw JavaScript
error, so her example argues against jargon more than it argues for apology;
the same page's other guidance (*"Use ordinary language, not computerese"*)
is what the sentence is really doing.

**Resolution**

The default is the majority position and is already `UI-TEXT-004`:
neither word unless the reader has borne a cost, and no humour. `UX-TEXT-002`
and `UX-TEXT-003` carry it. NN/g's exception is preserved rather than
suppressed, and scoped to what NN/g itself scopes it to: a consumer product's
total-outage page, never a professional tool reporting an operational
condition. Tidwell's example is not adopted; her adjacent rule against
computerese is, at `UX-TEXT-016`.

**Confidence** HIGH. Four sources agree on the default and the two dissents
carry their own scope statements.

---

## C21 — Warm voice, or no voice?

**Positions**

- **Tier 2, `GSTYLE` Voice and tone:** aim for *"conversational, friendly, and
  respectful"*; *"Try to sound like a knowledgeable friend"*; *"Be human, let
  your personality show, and be memorable."*
- **Tier 1, `MS-WRITING`:** three voice principles, warm register, *"warm and
  relaxed"*.
- **Tier 2, `GOVUK-WG` Use the right tone:** *"emotionless"*, *"brisk, but not
  terse"*.
- **Tier 3, `W32-CTRL` Tooltips:** *"Don't use language that sounds like
  marketing."* **Tier 3, `WIN7-TEXT` Style and Tone** lists tones to avoid.

**Cause of the difference**

Medium, and it is visible inside single organisations. Google asks for warmth
in *developer documentation*, which the reader opened deliberately and reads
at length; the same company's error-message course, addressing UI strings,
forbids apology and humour and demands concision. Microsoft asks for warmth in
app copy and forbids marketing register in tooltips. The variable is not the
publisher but whether the reader chose to read.

**Resolution**

Not resolvable into one register, and the oracle does not pretend otherwise —
`modules/writing.md` already recorded this as something it deliberately does
not say. `UX-TEXT-001` fixes the professional-tool end of the range as the
default for this oracle's target class and makes register a declared profile
choice rather than an accident. Every other rule in the writing oracle applies
at any register: warmth never licenses padding, narration or blame.

**Confidence** HIGH for the diagnosis. The register choice itself is a product
decision, not an evidentiary one.

---

## C22 — Three complete geometry systems, and no two share a number

**Positions**

- **Tier 2, `LUCIDE` specification:** a "24 × 24-pixel canvas", strokes
  "2 pixels wide", "round line joins", "round line caps", at least 1 pixel
  from the edge, a 2-pixel radius on elements of 8 pixels or more.
- **Tier 2, `IBM-IDL` Design and Usage:** a "grid of 32px x 32px … scaled
  down linearly", "2px padding", "a 2px stroke", "square caps", "rounded
  exteriors with 90° interiors", a 2-pixel radius raised "by a multiple of
  two".
- **Tier 1, `MS-ICONS`:** "a monoline style … a single stroke of 1 epx", on
  a square-em footprint. Nothing more of the construction is published.

**Cause of the difference**

Each is the house style of one set, tuned to the typeface it sits beside —
`IBM-IDL` says so outright: its icons "create a meaningful bond with our
typeface". None claims to be the right numbers for anyone else.

**Resolution**

`UI-GLYPH-005` requires that a project have exactly one system and declare
it, and binds none. Every source agrees on that half: `APPLE-HIG` — "a
consistent size, level of detail, stroke thickness (or weight), and
perspective"; `IBM-IDL` — no "mix of different stroke weights". The choice
follows from the vocabulary named under `UI-GLYPH-002`, because custom icons
are seen beside it.

**Confidence** HIGH that one system is required; none is claimed for any
particular set of numbers.

---

## C23 — "Scale it linearly" vs. "scaling down does not work"

**Positions**

- **Tier 2, `IBM-IDL` Design:** icons are "drawn on a pixel-based grid of
  32px x 32px and scaled down linearly to different sizes". The usage table
  gives the result: stroke 2, 1.5, 1.25 and 1 pixel at 32, 24, 20 and 16.
- **Tier 3, `WIN7-ICONS`:** "simply scaling down from the 256x256 size does
  not work. All sizes need relevant level of detail; the smaller the icon the
  more you need to exaggerate the defining details."
- **Tier 1, `FLUENT2-ICON`:** "use icons at specific sizes, instead of
  scaling them, to create pixel-perfect results" — said of product icons.

**Cause of the difference**

What is being scaled. `IBM-IDL` scales a monoline glyph by a factor of two
between sizes that were chosen so the stroke lands on a pixel at 32 and 16.
`WIN7-ICONS` and `FLUENT2-ICON` are describing detailed, rendered icons
reduced by a factor of sixteen. A stroke of 1.25 pixels at 20 is exactly the
soft edge the other two warn about, and `IBM-IDL`'s own table shows it.

**Resolution**

The module does not prescribe a method. `UI-GLYPH-010` requires the render at
every shipped size and `UI-GLYPH-011` rejects on what is lost at the
smallest. Linear scaling that passes both is fine; redrawing is what a
failure calls for.

**Confidence** HIGH. The sources are talking about different kinds of icon.

---

## C24 — "Expand every stroke" vs. "never use a fill"

**Positions**

- **Tier 2, `IBM-IDL` Contribute:** "all strokes must be expanded and contain
  full pixel values"; "all possible shapes and paths should be combined".
  `CARBON` Code: icons are "styled by the `fill` property".
- **Tier 2, `LUCIDE` SVG conventions:** `fill="none"`,
  `stroke="currentColor"`; "do not use transforms, filters, fills, or
  explicit stroke colors".

**Cause of the difference**

Two delivery formats. An outlined icon renders identically in anything that
can fill a path; a stroked one stays editable and lets the stroke width be
changed where it is used. Each follows from the rest of its system.

**Resolution**

`UI-GLYPH-015` requires the source to be free of everything that does not
draw the icon, which both demand, and leaves stroke-or-outline to the system
declared under `UI-GLYPH-005`. Mixing the two in one set is the finding.

**Confidence** HIGH.

---

## C25 — Which corner a modifier goes in

**Positions**

- **Tier 1, `MS-ICONS`:** "modifier elements should be placed in one of the
  bottom quadrants of the icon footprint".
- **Tier 1, `FLUENT2-ICON`:** modifiers "should always be placed in the
  bottom right corner".
- **Tier 3, `WIN7-ICONS`:** "annotations go in bottom-right corner";
  "overlays go in bottom-left corner".
- **Tier 2, `APPLE-HIG` Right to left:** a badge may need to move when the
  layout mirrors, to keep the icon balanced.

**Cause of the difference**

Small. Two Microsoft pages of different dates, one stating the general case
and one the house choice; a legacy page distinguishing two kinds of mark;
and a right-to-left consideration none of the others raises.

**Resolution**

`UI-GLYPH-009`: one bottom corner, the same one throughout a product, one
modifier per icon. Bottom-right is the conventional choice on Windows and a
project that has no reason to differ should take it.

**Confidence** HIGH for "bottom, and consistent"; the specific corner is a
project choice.

---
