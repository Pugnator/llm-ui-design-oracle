# Domain module: icons — choosing one, drawing one, keeping one

**Module ID:** `icons`
**Requires:** UI Oracle core >= 6.0.0
**Status:** stable
**Opt in:** list `icons` under `modules` in your project profile, and fill in
the two bindings the module needs: the **icon vocabulary** (`UI-GLYPH-002`)
and the **geometry system** (`UI-GLYPH-005`).

Rule IDs in this module use the `UI-GLYPH-` prefix, reserved for it by the
core (`UI_ORACLE_CONTRACT.md`, namespace table). `UI-ICON-` stays with the
core's three rules, which this module builds on and does not replace.

---

## Why a module and not more core rules

The core says three things about icons: where an icon-only control is earned
(`UI-ICON-001`), that it needs a name (`UI-ICON-002`), and that platform
concepts use the platform font (`UI-ICON-003`). It says nothing about the
icon the platform font does not have — which metaphor, drawn on what grid,
checked how. Every project with a domain of its own reaches that point on its
first toolbar, and until 6.0.0 the oracle went quiet exactly there.

It is a module rather than core because it asks for **two declarations a
project may not want to make**: a named vocabulary to search before drawing,
and one geometry system to draw in. A project whose every icon comes from the
platform font needs neither, and the core's three rules are enough for it.

## The sources, and how they were reconciled

Seven bodies of guidance were read in full. Those whose licence allows it are
archived under `corpus/icons/`, each file headed with its URL, fetch date and
licence; the others were read at the URL given in `UI_SOURCE_MATRIX.md` and
are quoted only in short passages.

| Source | Medium | Tier | What it contributes |
|---|---|---|---|
| `MS-ICONS` Windows apps: *Iconography in Windows*, *Icons in Windows apps*, *Segoe Fluent Icons font* | Windows 11 apps | 1 | When to use an icon at all; the platform vocabulary and its sizes; the three glyph principles; base-plus-modifier anatomy; mirrored forms |
| `FLUENT2-ICON` Fluent 2: *Iconography* | Microsoft, cross-platform | 1 | Named for the shape, not the function; one modifier, in a fixed corner; one solid colour; the 12-pixel floor for interaction |
| `MS-CONTRAST`, `MS-RTL` Windows apps: *Contrast themes*; *Adjust layout and fonts, and support RTL* | Windows apps | 1 | System colour pairs and what each is for; that hard-coded colour is the usual failure; the two mirroring mechanisms |
| `WIN7-ICONS` Win32 UX Guide: *Icons*, *Standard Icons* | Windows desktop (Windows 7) | 3, retained as `STILL_VALID_INTERACTION_PRINCIPLE` | Level of detail at 16×16; optical balance judged in the real toolbar; the scale table; what the error, warning, information and help icons mean and must not be used for; no letters, hands or faces |
| `LUCIDE` Lucide: *design language*, *icon design specification*, *naming conventions*, *SVG conventions*, *metadata conventions*, *tag guide* | An open icon set | 2 | The most complete published construction system read: canvas, stroke, joins, radii, spacing, weight, density, pixel alignment — each with a requirement level — and the only source on naming and metadata |
| `CARBON`, `IBM-IDL` Carbon: *Icons* (usage, code); IBM Design Language: *UI icons* (design, usage, contribute) | A second complete set | 2 | A second construction system with different numbers; key shapes; the stroke, padding and live area at each of four sizes; optical centring; the 4.5:1 ratio for an icon |
| `APPLE-HIG` Apple HIG: *Icons*, *SF Symbols*, *Right to left* | Another platform | 2 | The clearest statement of optical alignment; the only detailed account read of which icons mirror and which do not |

`WIN7-ICONS` self-identifies as Windows 7 guidance. Everything it says about
the Aero look — perspective, light source, shadows, gradients, bit depths —
is `VISUALLY_OBSOLETE` and is not used. What it says about a 16-pixel icon
keeping its one defining detail, and about judging a toolbar as a set, is not
tied to a style and is repeated by every current source read.

`APPLE-HIG` is another platform's convention and is not authority for how a
Windows application looks. It is used for two things no Windows source read
covers at the same depth: optical centring, and right-to-left.

**One source in the brief was not read.** Material Design's icon keylines are
published only through a scripted page that returned no text on 2026-10-04,
live or archived. Nothing is cited from it. `IBM-IDL`'s key shapes cover the
same ground and were read; the gap is recorded in `UI_SOURCE_MATRIX.md`.

Where the sources disagree, the disagreement is recorded in
`UI_CONFLICTS.md` (C16–C25) and the rule below says which way it went.

---

## What this module is about

An **interface icon**: a small monochrome symbol that stands for a command,
an object or a state inside the application. It is not about the application
icon in the shell, file-type icons, illustrations or logos.

The organising idea, stated by every source in its own words: **an icon is a
word in a vocabulary the user already has, and a new word costs them
something.** `MS-ICONS`: use one "if it's easy for the user to understand
what the icon means and it's simple enough to be clear at small sizes".
`APPLE-HIG`: "a graphic asset that expresses a single concept in ways people
instantly understand". Everything below is that, applied in order: decide
what it means, look for the word that exists, and only then draw.

The rules are also a procedure. Run in order for one icon, `UI-GLYPH-001` to
`UI-GLYPH-016` are the steps; a project's icon registry is the record that
they were run.

---

## A. What it means

### UI-GLYPH-001 — One concept, written down in one sentence
**Level:** MUST (one concept) / SHOULD (the sentence) **Authority:** Tier 1 + Tier 2 **Confidence:** HIGH
**Provenance:** SOURCE RULE + DERIVED (the written sentence)

An icon MUST stand for exactly one action, object or state. A project SHOULD
record that meaning as one sentence, saying which of the three it is, before
choosing or drawing anything.

**Rationale.** `APPLE-HIG` Icons: "a graphic asset that expresses a single
concept". `MS-ICONS` Icons in Windows apps: "don't use an icon if its meaning
isn't clear, or if making it clear requires a complex shape" — which cannot
be judged until the meaning is stated. `WIN7-ICONS` asks for it before any
drawing starts: gather "the complete set of icons needed; the main function
and meaning for each". The sentence is the oracle's form for that; no source
prescribes one sentence, and it is marked derived. Its use is practical: an
icon whose sentence needs an "and" is two icons, and the action/object/state
distinction decides later questions — whether it mirrors (`UI-GLYPH-013`),
whether a status glyph may be borrowed (`UI-GLYPH-004`).

**Sources.** `APPLE-HIG` Icons (opening; Best practices); `MS-ICONS` Icons in
Windows apps (Know when to use icons); `WIN7-ICONS` Icons (Icon development ›
Designing and producing icons).

**Review test.** Read the sentence. Does it contain "and"? Does it say
action, object or state? Is there an icon in the product with no sentence?

---

### UI-GLYPH-002 — Search the vocabulary before drawing
**Level:** SHOULD **Authority:** Tier 1 + Tier 2 **Confidence:** HIGH
**Provenance:** SOURCE RULE

Before a custom icon is drawn, the project's declared vocabulary SHOULD be
searched for an existing one, in this order: the platform set
(`UI-ICON-003`); then any secondary set the profile names; then the
project's own existing icons. A custom icon is what remains when all three
come back empty, and the registry SHOULD say what was searched for.

**Rationale.** `MS-ICONS`: "the most common way to add icons to your app is
to use the system icons provided by the icon fonts in Windows", of which
Segoe Fluent Icons "provides more than 1,000". `IBM-IDL` Contribute makes the
search the first condition of a new icon: "be unique and not redundant with
any existing icons in the system. Search the library for the keyword or
keywords associated with your proposed new icon". `LUCIDE` Design language,
"Reuse established shapes": "reuse existing base icons exactly as they
appear". Core `UI-ICON-003` already prefers the platform glyph; this rule
says the search happens, is ordered, and leaves a trace.

A second vocabulary is a binding, not a default. A project that names one
takes on its geometry too, or redraws: an icon lifted from a 2-pixel
round-capped set into a 1-pixel monoline one fails `UI-GLYPH-005`.

**Sources.** `MS-ICONS` Icons in Windows apps (FontIcon and SymbolIcon),
Segoe Fluent Icons font (Icon list); `IBM-IDL` UI icons › Contribute (Design
and production); `LUCIDE` Design language §14; core `UI-ICON-003`.

**Review test.** For each custom icon: which names were searched in which
set? Search them again — does a platform glyph now exist?

---

### UI-GLYPH-003 — The conventional metaphor over the novel one
**Level:** SHOULD **Authority:** Tier 1 + Tier 2 + Tier 3 **Confidence:** HIGH
**Provenance:** SOURCE RULE

Where a convention exists for a concept, an icon SHOULD use it, even when a
more literal or more clever picture is available. A novel metaphor is for a
concept with no convention, and SHOULD be a familiar object directly related
to the action or content.

**Rationale.** `APPLE-HIG` Icons: "strive for a simple, universal design that
most people will recognize quickly. In general, icons work best when they use
familiar visual metaphors that are directly related to the actions they
initiate or content they represent". `WIN7-ICONS`: "use established concepts
where possible, to ensure consistency of meanings for the icon and its
relevance to other uses". `MS-ICONS` lists it among the three principles of
the platform set — "Evolved: glyphs use modern metaphors that are easily
understood". The cognitive reason is the core's: recognition is cheap and
recall is not (Johnson Ch. 9, as `UI-GLOBAL-003` cites it), and a convention is the only
kind of icon that is recognised rather than learned.

**Sources.** `APPLE-HIG` Icons (Best practices; Standard icons); `WIN7-ICONS`
Icons (Production › Step 1: Conceptualize); `MS-ICONS` Iconography in Windows
(System icons).

**Review test.** Show the icon, unlabelled, to someone who uses other
software of the same kind. What do they say it does?

---

### UI-GLYPH-004 — One metaphor, one meaning, across the product
**Level:** MUST **Authority:** Tier 1 + Tier 3 **Confidence:** HIGH
**Provenance:** SOURCE RULE

One picture MUST NOT stand for two different meanings in the same product,
and two pictures SHOULD NOT stand for the same one. The platform's status
icons — error, warning, information, help — MUST NOT be used for a command or
an object.

**Rationale.** `MS-ICONS` Icons in Windows apps: good icons "don't mix
metaphors". `WIN7-ICONS` Standard Icons fixes what the four mean — the
warning icon is "a condition that might cause a problem in the future", the
question mark "a Help entry point" and nothing else: "don't use the question
mark icon to ask questions" — and says why borrowing them costs more than it
looks: "don't re-color standard icons, such as warning icons, because this
disrupts users' ability to interpret meaning", and overuse "makes using a
program feel like a hazardous activity, and it detracts from truly
significant issues". A warning triangle on a toolbar button that opens a
list spends the one glyph the product needs for a real warning. Core
`UI-GLOBAL-003` requires one command to behave the same everywhere; this is
the same rule for the picture.

**Sources.** `MS-ICONS` Icons in Windows apps (opening); `WIN7-ICONS`
Standard Icons (Design concepts; Avoid overwarning; Question mark icons),
Icons (Color and saturation); core `UI-GLOBAL-003`; `UI-TEXT-005` where the
`writing` module is enabled.

**Review test.** List every icon with its sentence. Does any picture appear
on two rows? Is an error, warning, information or help glyph on a row whose
sentence is not that?

---

## B. How it is drawn

### UI-GLYPH-005 — One geometry system, declared
**Level:** MUST **Authority:** Tier 2 **Confidence:** HIGH
**Provenance:** SOURCE RULE

A project's custom icons MUST all be drawn in one geometry system, and the
profile MUST declare it: canvas size, padding or live area, stroke width,
caps and joins, corner radius. An icon MUST NOT mix stroke widths.

**Rationale.** The sources disagree on every number and agree completely
that there is one set of them (`C22`). `APPLE-HIG` Icons: "all interface
icons in your app need to use a consistent size, level of detail, stroke
thickness (or weight), and perspective". `IBM-IDL` Design: "a single icon
shouldn't contain a mix of different stroke weights". `LUCIDE` Design
language: "Lucide is a consistent icon set, not a collection of unrelated
icons". The two complete systems read, quoted exactly:

| | `LUCIDE` (specification) | `IBM-IDL` (design; usage table) |
|---|---|---|
| Canvas | "24 × 24-pixel canvas" | "32px x 32px", scaled linearly to 24, 20, 16 |
| Padding | "at least 1 pixel from the edge" | "2px padding" at 32; live area 28px |
| Stroke | "2 pixels wide", centred | "2px stroke" at 32; 1.5, 1.25, 1 at 24, 20, 16 |
| Caps and joins | "round line joins", "round line caps" | "square caps"; "rounded exteriors with 90° interiors" |
| Corner radius | 2px for elements at least 8px; 1px below | "2px", increased "by a multiple of two" |
| Angles | — | "45° angles"; otherwise "increments of 15°" |

The platform set is a third: `MS-ICONS` says its glyphs are "drawn in a
monoline style … a single stroke of 1 epx" on a square-em footprint, and
publishes no more of its construction than that.

A project picks one row of numbers. Which one follows from `UI-GLYPH-002`:
custom icons sit beside the vocabulary's, so they are drawn the way the
vocabulary's are.

**Sources.** `LUCIDE` Icon design specification (Canvas; Strokes; Corners);
`IBM-IDL` UI icons › Design (Foundation; Strokes; Corners; Angles), › Usage
(Sizing); `APPLE-HIG` Icons (Best practices); `MS-ICONS` Iconography in
Windows (System icons); `UI_CONFLICTS.md` C22.

**Review test.** Is the system written down? Measure one stroke in each
custom icon at one size. Are they the same number?

---

### UI-GLYPH-006 — Flat, straight-on, one colour
**Level:** SHOULD **Authority:** Tier 1 + Tier 2 + Tier 3 **Confidence:** HIGH
**Provenance:** SOURCE RULE

An interface icon SHOULD be drawn front-facing, without perspective, shadow
or gradient, in one solid colour that the application supplies.

**Rationale.** `IBM-IDL` Design: "avoid dimensional or perspective-based
representations. Use objective angles, such as straight-on or profile views".
`WIN7-ICONS` kept this one rule even in an era of rendered icons: "toolbar
icons are always front-facing, even in larger sizes". `CARBON` Usage: "icons
are always a solid, monochromatic color". `FLUENT2-ICON`: "only use one color
and keep contrast in mind". `LUCIDE` builds it into the file — `fill="none"`,
`stroke="currentColor"`, and "do not use transforms, filters, fills, or
explicit stroke colors". One colour is what lets the application repaint the
icon for a theme, a state or a contrast theme (`UI-GLYPH-012`); a colour
baked into the drawing cannot follow.

**Sources.** `IBM-IDL` UI icons › Design (Perspective), › Usage (Color);
`WIN7-ICONS` Icons (Perspective); `CARBON` Icons › Usage (Color);
`FLUENT2-ICON` (Icon usage › Color); `LUCIDE` SVG conventions.

**Review test.** Does the icon take its colour from one place the theme
controls? Is anything in it a second colour, a tint or a shade?

---

### UI-GLYPH-007 — On the pixel grid, unless the shape says otherwise
**Level:** SHOULD **Authority:** Tier 2 **Confidence:** HIGH
**Provenance:** SOURCE RULE

Coordinates, arc centres and the ends of strokes SHOULD fall on the pixel
grid of the size the icon ships at. Off-grid geometry is for cases where the
grid would damage the shape, and each one SHOULD be deliberate.

**Rationale.** `LUCIDE` Design language §13: "align coordinates, arc centers,
and other geometric elements to the pixel grid when possible"; off-grid
diagonals "will appear blurry and optically wider on low-density displays";
and the limit — "pixel alignment should support the icon. Do not let it harm
shape recognition, smooth curves, or visual balance". `IBM-IDL` Design:
"align design elements to the pixel grid. Avoid random decimal points in the
x and y coordinates"; "use 45° angles for even anti-aliasing". This is the
rule that geometry expressed as a fraction of a radius breaks without anyone
deciding to: 0.4 of 8 pixels is 3.2, and a stroke at 3.2 is a soft edge on
both sides.

**Sources.** `LUCIDE` Design language §13, specification (Pixel alignment);
`IBM-IDL` UI icons › Design (Base grid; Angles), › Contribute
(Production-ready).

**Review test.** List the coordinates at the shipped size. Which are not
whole or half pixels, and what is the reason for each?

---

### UI-GLYPH-008 — Weight and centre are judged by eye, against the neighbours
**Level:** SHOULD **Authority:** Tier 2 + Tier 3 **Confidence:** HIGH
**Provenance:** SOURCE RULE

A custom icon SHOULD look the same weight as the icons it sits beside, and
SHOULD look centred in its box. Both are judged optically — in the real row,
at the real size — not from bounding boxes. A symmetrical icon stays
geometrically centred; an asymmetrical one MAY be moved until it looks so.

**Rationale.** `IBM-IDL` Design: "all icons of the same size should have a
consistent visual weight; no icon should appear heavier or lighter than
another". `LUCIDE` gives the method: place the icon next to the set's
reference shapes, `circle` and `square`, "then blur both icons. Your icon
should not look much lighter or darker than the reference icon" — and the
cause, "an icon with many close strokes can look heavier than a simpler
icon, even with the same stroke width". `WIN7-ICONS` Toolbars: "icons that
appear in a toolbar must have an optical balance in size, color, and
complexity. Test potential icons in a contextual screen shot to avoid any
undesired dominance". On centring, `APPLE-HIG`: "some icons — especially
asymmetric ones — can look unbalanced when you center them geometrically
instead of optically … adjustments for optical centering are typically very
small, but they can have a big impact"; `IBM-IDL` Usage: "visually center an
icon where the visual weight is heaviest. In some situations, mechanically
centering doesn't work".

No source read says how many neighbours to compare against. `LUCIDE` names
two reference shapes; `WIN7-ICONS` says the family. The module does not
supply a number (`UI_SOURCE_MATRIX.md`, gap 16).

**Sources.** `LUCIDE` Design language §9, §10, specification (Visual weight;
Alignment and balance); `IBM-IDL` UI icons › Design (Strokes), › Usage
(Alignment); `WIN7-ICONS` Icons (Toolbars; Step 6: Evaluate); `APPLE-HIG`
Icons (Best practices).

**Review test.** Screenshot the row and blur it. Does one icon come out
darker or bigger than the rest? Does one sit high, low or to a side?

---

### UI-GLYPH-009 — One modifier, in a fixed place
**Level:** SHOULD **Authority:** Tier 1 + Tier 3 **Confidence:** HIGH
**Provenance:** SOURCE RULE, resolving `C25`

A variant SHOULD be made by adding one modifier to an unchanged base icon,
not by redrawing. A project SHOULD put modifiers in one bottom corner
throughout, SHOULD NOT put more than one on an icon, and SHOULD NOT use one
where it makes the picture or its meaning harder to read.

**Rationale.** `MS-ICONS` Iconography in Windows: "base elements should
occupy the entire icon footprint … modifier elements should be placed in one
of the bottom quadrants". `FLUENT2-ICON`: modifiers "should always be placed
in the bottom right corner"; "don't use modifiers if they will introduce too
much complexity in the visual representation or the meaning of the icon".
`WIN7-ICONS`: "don't use more than one annotation over an icon". `LUCIDE`
§14: "don't change the geometry, placement, or orientation of base shapes";
"keep add-ons consistent in placement and size". The sources name different
corners (`C25`); they agree it is at the bottom and that it is always the
same one.

A slash is a modifier with a meaning of its own. `APPLE-HIG` SF Symbols: "you
could use the slash variant of a symbol to show that an item or action is
unavailable". An icon that takes a base and strikes it through reads as that
thing being off or not available — a state — and is the wrong picture for a
command the user is being invited to run.

**Sources.** `MS-ICONS` Iconography in Windows (Modifiers; Layering);
`FLUENT2-ICON` (Icon usage › Modifiers); `WIN7-ICONS` Icons (Annotations and
overlays); `LUCIDE` Design language §14; `APPLE-HIG` SF Symbols (Design
variants); `UI_CONFLICTS.md` C25.

**Review test.** For each variant: is the base identical to the base icon?
Is the modifier where every other modifier is? Is a slash on anything whose
sentence is an action?

---

## C. How it is checked

### UI-GLYPH-010 — Rendered at the sizes it ships at
**Level:** MUST **Authority:** Tier 1 + Tier 2 + Tier 3 **Confidence:** HIGH
**Provenance:** SOURCE RULE

An icon MUST be looked at, rendered, at every size the application can show
it at — including the sizes display scaling produces — before it is
accepted. Where a project does not know its sizes, the set to check is 16,
20, 24 and 32 pixels.

**Rationale.** The four numbers are not the module's. `MS-ICONS` Segoe
Fluent Icons font: "for optimal appearance, use these specific sizes: 16,
20, 24, 32, 40, 48, and 64. Deviating from these font sizes could lead to
less crisp or blurry outcomes". `CARBON` Usage: "Carbon components typically
use icons on 16px artboards. Icons on 20px, 24px, and 32px artboards can also
be used". `WIN7-ICONS` gives the reason the middle two exist — a 16×16 icon
is 20×20 at 125% scaling, 24×24 at 150% and 32×32 at 200% — and the
instruction: "look at all sizes". An icon drawn and judged at one size has
been checked on one user's monitor.

**Sources.** `MS-ICONS` Segoe Fluent Icons font (Using the icons); `CARBON`
Icons › Usage (Sizing), › Code (Usage); `IBM-IDL` UI icons › Usage (Sizing);
`WIN7-ICONS` Icons (Size requirements › For high dpi; Step 6: Evaluate).

**Review test.** Is there a render of each icon at each shipped size? Set
display scaling to 125% and 150% — which size is actually on screen?

---

### UI-GLYPH-011 — What disappears at the smallest size decides
**Level:** MUST **Authority:** Tier 1 + Tier 2 + Tier 3 **Confidence:** HIGH
**Provenance:** SOURCE RULE

If the detail that tells an icon apart from its neighbours is lost at the
smallest shipped size, the icon MUST be simplified or rejected. Detail that
is not needed for recognition SHOULD be removed at every size. An icon
smaller than the platform's interaction floor MUST NOT be the only target of
a command.

**Rationale.** `WIN7-ICONS` Level of detail: "the details in an icon of this
size must clearly show the key point of the icon"; "simply scaling down from
the 256x256 size does not work"; "the smaller the icon the more you need to
exaggerate the defining details" — with the example of an audio player that
at 16×16 "could easily be mistaken for a cell phone so the ear piece is a key
visual detail to show". `MS-ICONS` makes clarity at small size a condition of
using an icon at all, and lists "Minimal: glyphs contain only the details
that are necessary to communicate the concept" first among its principles.
`LUCIDE` gives the mechanism that makes detail vanish: "distinct elements
must have at least 2 pixels of visual spacing", "most inner gaps should be at
least 2 pixels wide", and the test — "view the icon at its intended size and
blur it. Areas that turn dark may have too much detail". `APPLE-HIG`: "too
many details can make an interface icon confusing or unreadable".
`FLUENT2-ICON` sets the floor: 12-pixel icons are "generally too small for
interactions".

Whether an icon is redrawn per size or scaled is `C23`; this rule is the
test either method has to pass.

**Sources.** `WIN7-ICONS` Icons (Level of detail; Step 3); `MS-ICONS` Icons
in Windows apps (Know when to use icons), Iconography in Windows (System
icons); `LUCIDE` Design language §8, §11, specification (Spacing; Visual
density); `APPLE-HIG` Icons (Best practices); `FLUENT2-ICON` (Icon size);
`UI_CONFLICTS.md` C23.

**Review test.** At the smallest size, cover the tooltip. Which two icons in
the row could be swapped without anyone noticing? What is each one's
defining detail, and how many pixels is it?

---

### UI-GLYPH-012 — Ink from the theme, and state not from ink alone
**Level:** MUST (theme roles; state) / SHOULD (the ratio) **Authority:** Tier 1 + Tier 2 **Confidence:** HIGH
**Provenance:** SOURCE RULE

An icon's colour MUST come from a theme role, not a literal, and MUST be
checked in every theme the product ships, in the disabled state, and under a
contrast theme where the toolkit supports one. An enabled icon SHOULD meet
the contrast ratio the project requires of text. A state — disabled, active,
selected — MUST NOT be carried by the icon's colour alone.

**Rationale.** `MS-CONTRAST`: "do not hard-code colors"; the system pairs
are fixed in meaning — `SystemColorButtonTextColor` is the "foreground color
of buttons and any UI that can be interacted with", `SystemColorGrayTextColor`
is for "inactive or disabled UI" and nothing else; "test your app in all
four built-in contrast themes". `CARBON` Usage and `IBM-IDL` Usage give the
ratio in nearly the same words — `CARBON`: icons "need to pass the same color
contrast ratio as typography (4.5:1)" — and both say to "match your icon
color with your text color when pairing them". No Microsoft source read gives a contrast ratio for a
non-text element (`UI_SOURCE_MATRIX.md`, gap 3), which is why the ratio is a
SHOULD on Tier 2 authority while the theme-role half is a MUST. The state
half is core `UI-COLOR-003` applied to the one place it is most often
missed: a 16-pixel monochrome shape, where a disabled icon and an enabled one
differ by a shade.

**Sources.** `MS-CONTRAST` (Contrast colors; Best practices; Hard-coded
colors); `CARBON` Icons › Usage (Color); `IBM-IDL` UI icons › Usage (Color);
core `UI-COLOR-001`, `UI-COLOR-002`, `UI-COLOR-003`, `UI-COLOR-005`.

**Review test.** Grep the icon code for a colour literal. Screenshot the row
in each theme, enabled and disabled; convert to greyscale. Which state is
which?

---

### UI-GLYPH-013 — Mirror what means direction, and nothing else
**Level:** SHOULD **Authority:** Tier 1 + Tier 2 **Confidence:** MEDIUM
**Provenance:** SOURCE RULE

The registry SHOULD record, for each icon, whether its direction carries
meaning. In a right-to-left layout, an icon that shows reading direction,
forward or backward movement, or progress SHOULD be mirrored. An icon that
points at a real direction or an on-screen place, a real-world object, a
universal mark or a logo SHOULD NOT be.

**Rationale.** `APPLE-HIG` Right to left is the only source read that says
which is which: "flip interface icons that represent text or reading
direction"; "flip an interface icon that shows forward or backward motion";
"preserve the direction of a control that refers to an actual direction or
points to an onscreen area"; "don't flip logos or universal signs and marks
… like the checkmark"; "in general, avoid flipping interface icons that
depict real-world objects", with the clock as the example. And for a
composite: "before merely flipping a complex custom interface icon, consider
its individual components" — a slash or a badge may have to stay where it
is. The Windows sources confirm the mechanism and not the judgement:
`MS-ICONS` — "many of the icons also have mirrored forms available for use
in languages that use right-to-left text directionality"; `MS-RTL` —
`FlowDirection` for an image that can simply be flipped, a separate
`layoutdir-rtl` asset "when some part of the image is flipped, but another
part isn't".

MEDIUM because the judgement rests on another platform's guide. A project
that ships no right-to-left language still records the column: it is one
word per icon now, and an audit of every icon later.

**Sources.** `APPLE-HIG` Right to left (Controls; Interface icons);
`MS-ICONS` Segoe Fluent Icons font (Layering and mirroring); `MS-RTL`
(Mirroring images).

**Review test.** For each icon: does it point, move or read in a direction?
If the layout were mirrored, would its meaning reverse, stay, or become
wrong?

---

### UI-GLYPH-014 — No letters, hands or faces unless the concept is one
**Level:** SHOULD **Authority:** Tier 1 + Tier 2 + Tier 3 **Confidence:** HIGH
**Provenance:** SOURCE RULE

An icon SHOULD NOT contain letters or words, and SHOULD NOT depict hands,
faces or gestures, unless that is the concept itself. A symbol with a known
meaning in the product's markets SHOULD be checked against that meaning.

**Rationale.** `WIN7-ICONS`: "consider the cultural impact of your graphics.
Avoid using letters, words, hands, or faces in icons." `APPLE-HIG` Icons:
"include text in your design only when it's essential for conveying meaning"
— a character for text formatting is its example — and "avoid images that
might be hard to recognize across different cultures or languages".
`MS-ICONS` and `FLUENT2-ICON`, in nearly the same sentence: "although
iconography doesn't require localization in most cases, certain icons might
be acceptable in one culture but not in another. Validate your iconography
choices with the context in which you'll use them." `IBM-IDL` makes it a
condition of acceptance: "understandable by a global audience of users,
regardless of nationality or language". A letter in an icon is also a string
nobody will find when the product is translated.

**Sources.** `WIN7-ICONS` Icons (Step 1: Conceptualize); `APPLE-HIG` Icons
(Best practices), Right to left (Interface icons); `MS-ICONS` Iconography in
Windows (Localization); `FLUENT2-ICON` (Localization); `IBM-IDL` UI icons ›
Contribute.

**Review test.** Is there a letter, a word, a hand or a face in any icon?
Is the concept itself text, a person or a gesture?

---

## D. How it is kept

### UI-GLYPH-015 — The source geometry is clean enough to diff
**Level:** SHOULD **Authority:** Tier 2 **Confidence:** HIGH
**Provenance:** SOURCE RULE

Whatever form holds an icon's geometry — an SVG file, a path string, drawing
calls in code — SHOULD contain only what draws it: primitive shapes and
paths, in the declared system's units, with no transform, filter, embedded
colour, editor metadata or reference to another file. Numbers SHOULD carry
no more precision than the grid needs.

**Rationale.** `LUCIDE` SVG conventions: "SVG files may only contain simple
path and shape elements" — `path`, `line`, `polygon`, `polyline`, `circle`,
`ellipse`, `rect`, with position and size attributes only; "do not use
transforms, filters, fills, or explicit stroke colors"; "never use `<use>`";
paths tidied "to 3 decimal places"; and a linter run before any icon is
accepted. `IBM-IDL` Contribute, Production-ready: "icons should be at whole
pixels. No decimals are allowed in x and y coordinates or in width and
height fields"; "all possible shapes and paths should be combined". The two
differ on whether a stroke is stored as a stroke or as its outline (`C24`),
and that follows from `UI-GLYPH-005`: stroke-only in a stroke system,
outlines in a filled one, never both in one set. What they share is that the
file is the icon and nothing else — which is what makes a change to one
reviewable as a change.

**Sources.** `LUCIDE` SVG conventions (Global attributes; Minify paths;
Allowed elements; Checklist); `IBM-IDL` UI icons › Contribute (Creating a UI
icon; Production-ready); `UI_CONFLICTS.md` C24.

**Review test.** Open the source of one icon. Is there anything in it that
could be deleted without changing a pixel? Change one stroke; is the diff
one line?

---

### UI-GLYPH-016 — Named for what it shows; meaning kept beside the name
**Level:** SHOULD **Authority:** Tier 1 + Tier 2 **Confidence:** HIGH
**Provenance:** SOURCE RULE

An icon's identifier SHOULD say what the picture shows, not what the command
does. Its meaning — the sentence of `UI-GLYPH-001` — and the words people
would search for SHOULD be recorded beside the name, not folded into it. An
alias SHOULD exist only for a name the icon used to have.

**Rationale.** `FLUENT2-ICON`: icons "are named for the shape or object they
represent, not the functionality they provide. Shield, not security."
`LUCIDE` Naming conventions: "icon names must describe what the icon shows,
not how someone might use it" — `floppy-disk`, not `save`, because "an icon
can mean different things in different products". Its metadata carries the
rest: `use-cases`, short phrases that "describe real usage, not the icon
name or appearance"; `tags`, "concepts, synonyms, related terms", which do
not repeat the name and are not padded "just to increase search coverage";
and aliases — "only add aliases when an icon has been renamed". The
separation is what lets `UI-GLYPH-004` be checked at all: when the name is
the picture and the sentence is the meaning, one picture on two rows is
visible in a table.

**Sources.** `FLUENT2-ICON` (Icon usage › Naming); `LUCIDE` Naming
conventions §3–§9, Metadata conventions (Use cases; Tags; Aliases), Tag
guide.

**Review test.** Read the identifiers. Which of them are verbs? For each
icon, is there a row giving picture, meaning and search words — and do the
search words repeat the name?

---

## The registry

The rules above ask for one table in the project's profile, one row per
icon. Nothing else in the module needs a new artifact.

| Column | Rule |
|---|---|
| Name — what it shows | `UI-GLYPH-016` |
| Meaning — one sentence; action, object or state | `UI-GLYPH-001` |
| Origin — which vocabulary, or *custom* and what was searched | `UI-GLYPH-002` |
| Direction — *none*, *mirrors* or *fixed* | `UI-GLYPH-013` |
| Search words | `UI-GLYPH-016` |

---

## What this module deliberately does not say

- **Which geometry.** 24 and 2 with round caps, 32 and 2 with square ones, a
  1-pixel monoline — each is a complete published system and the module
  requires one of them, or the project's own, without ranking them
  (`C22`).
- **A touch or pointer target size.** `CARBON` gives 44 pixels for touch;
  no Windows source read gives a pointer target. That is the control's
  size, not the icon's, and it is a core gap (`UI_SOURCE_MATRIX.md`, gap 3).
- **A non-text contrast ratio on platform authority.** The 4.5:1 in
  `UI-GLYPH-012` is `CARBON`'s and `IBM-IDL`'s and is marked as theirs.
- **How many neighbours to compare against.** No source gives a number.
- **Animation.** `MS-ICONS` and `APPLE-HIG` both describe animated icons;
  motion is the core's subject, not this module's.
- **Application, file-type and document icons.** Different job, different
  sizes, different rules; `MS-ICONS` App icons was not read.

---

## Anti-patterns this module adds

See `UI_ANTIPATTERNS.md` AP-40 to AP-43: the private metaphor, the borrowed
alarm, the shrunken drawing, and the mixed set.
