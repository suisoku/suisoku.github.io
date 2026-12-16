# a11ya design archive

Static design snapshot published at https://suisoku.github.io/a11ya/.

`index.html` lists 45 designs and presets and eight comparison galleries. The
collections contain only the HTML, CSS, browser JavaScript and images needed to
view the designs. No build, package installation or application service is required.
GitHub Pages publishes this repository's `main` branch from its root.

Horizon live-browser experiments 4–9, sandbox viewers, server scripts, private
configuration and internal research documents are excluded. Forms and results are
fictional demonstrations. Some display preferences use browser local storage.

Live audit 10 (`studio-evolution/horizon.html?lang=en#live-audit-10`) retains the
committed Design layout, with a fictional Atlas browser specimen replacing the
runtime iframe. State previews, journal details, sizing and enlarge/restore are
local interactions; browser control is disabled. There are no runtime connections.

The public pages have no injected gallery/about banner. Reduced-motion support
and a content security policy block network connections, frames and form
submissions. Links to internal research documents point to the public demo guide.
Keep these adaptations when refreshing the archive; do not copy the entire source
repository or the runtime-dependent viewers. The homepage and main gallery remain
the entry points.

Landing 2050 (`landing-2050/fr/` and `landing-2050/en/`) is a static production
export of the landing components, with a living violet canvas and interactive
agent and audience demonstrations. The export includes only browser assets and
public copy. Audit, contact and newsletter forms show explicit local preview
messages without sending or storing input. Workspace links open the existing
Horizon Poise demonstration. Its content security policy permits same-origin
static asset requests, but blocks external connections and form submissions.
Rebuild with the source application's `scripts/build-landing-preview.mjs`; do not
edit the generated bundles. Product services and source maps are excluded.

Live audit 11 (`studio-evolution/horizon-live-11.html`, also `?lang=fr`) is a
separate minimal variant derived from the original `horizon-live-audits.js`:
the original application shell, navigation, header and bars remain intact. Only
the workspace is reduced to the run identity bar, activity journal and fictional
Atlas browser. The run bar contains the original control actions: connection-loss
preview, takeover confirmation, simulated input, close session and reset. They
operate entirely locally; no browser service or real input is connected. Event
details expand inside the journal; Fit/100%, follow, incoming-event preview and
earlier-activity controls remain available. It does not load or modify Live audit
10 or any other prototype. No separate state, control or event-detail panel is shown.

Live audit 11 uses the current `icon_v4.png` standalone sidebar mark and optical
expanded/collapsed sizing from the newer Horizon views. It deliberately overrides
the historical v2/plinth/wordmark restored by the shared original shell, including
after navigation or language changes, without changing any other prototype.

Live audit 12 (`studio-evolution/horizon-live-12.html`, also `?lang=fr`) derives
from corrected 11. It preserves the v4 shell and local takeover workflow, with
session actions replacing Fit/100% in the browser header. A compact indigo
target/status zone joins the top bar; the separate run/action panel is removed.
The journal uses `clamp(240px, 18vw, 280px)` on desktop, giving the recovered width
to the browser; narrow screens stack the regions. Details stay inside the journal.
Live audit 10, 11 and all other existing prototype files are unchanged.

Horizon Poise (`studio-evolution/horizon-poise.html?lang=en#dashboard`, also
`?lang=fr`) is the refined Horizon workspace. It keeps the local fictional data
and interactions, with Lucent-inspired whole-section cards across overview,
results, projects, history and forms. Rounded light surfaces, internal padding
and subtle depth retain Poise's cooler identity. Live audit 2 remains a static in-page browser
demonstration; no audit service, browser runtime, frame or network connection is
present.

Before publishing an update, check local HTML/CSS/JavaScript asset references,
render the linked designs, scan for credentials and private endpoints, and verify
the Pages deployment and public URLs after pushing.

Live audit 13 (`studio-evolution/horizon-live-13.html?lang=fr`) is a browser-first exploration with the journal pinned on the left by default, optional unpinning into a drawer and local takeover. No runtime is connected.

Silk Arc / Live audit 14 (`studio-evolution/silk-arc-live-14.html?lang=fr`) reuses the original Arc navigation and visual theme, with a browser-first workspace, optional right journal and local takeover.

Landing grille (`landing-grille/`, French only) is a single-file landing mockup built around one promise: the RGAA audit grid fills itself in. The hero shows the 106 criteria in 13 themes resolving one by one, followed by one criterion replayed in a fictional browser session, the deliverables and a closing launcher. All results are fixed demonstration data; the forms validate locally, replay the demonstration and send nothing. A content security policy blocks network connections and form submissions; it self-hosts the Manrope latin subset and the `allya-128.png` mark. Reduced-motion users get the final state without animation.

Three further French landing mockups explore the same promise (a frictionless, fully automated audit with an expert auditor's reliability) with different form and interaction. Each is a single self-contained file with the same content security policy, fixed demonstration data, local-only forms and reduced-motion support as Landing grille; their footers link the four variants together.

- Le direct (`landing-direct/`): dark, scroll-driven. A sticky fictional browser replays one audit chapter per scroll step (keyboard, contrast, 200 % zoom, form errors, verdict), then a light sheet lists the findings as an accordion.
- Une question (`landing-question/`): typographic and minimal. One oversized address field reads the input as it is typed, then the page turns into the running audit and its result; "Une autre page ?" returns to the question.
- Rayons X (`landing-rayons-x/`): the page measures itself in the browser (text contrast, headings, tab stops, language) and shows those real values through a pointer-following inverted lens or a full "Vue d'audit" switch. A specimen lets the visitor introduce four real defects and see them reported at once; "Tout réparer" restores it.

Landing next (`landing-next/`, French only) merges the user's picks into one page built on the production first section: the same header, line sculpture and motion switch, with a new headline and no eyebrow. "Confier une page à Allya" opens an address field in place inside that first section (live reading of the input, Escape or "Annuler" to close); submitting scrolls to the demonstration and sends nothing. The dark demonstration keeps a sticky fictional browser for three steps (keyboard, contrast, 200 % zoom) and ends on a workspace mockup showing one finding with its code and correction. A static "Ce que vous recevez" section, a local-only contact form and a plain footer follow. Same content security policy and fixed demonstration data as the other landing mockups; the motion switch and the reduced-motion preference stop every animation.

Landing whole (`landing-whole/`, French only) reworks Landing next into one continuous scene. A single fixed line sculpture runs under the whole page and follows the scroll (ring around the headline, halo behind the demonstration, horizon under the footer). One sticky fictional window rises from the bottom of the first section, slides beside the text, replays the three audit steps, then shows the workspace finding and the grid filling in once; the background passes from paper to night and back through a violet gradient. The address field still opens in place and its valid input is mirrored in the window's address bar as "Votre page"; submitting sends nothing and scrolls to the demonstration on the example page. A quick-access pill (logo, "Confier une page à Allya", motion switch) appears after the first section. Same content security policy, fixed demonstration data and local-only forms; the motion switch and the reduced-motion preference stop every timed animation, while scroll-linked positions remain.

Landing whole 2 (`landing-whole-2/`, French only) is the calmer revision of Landing whole, after the user found the scroll-driven line motion and the background colour change distracting and asked for boxed content on large screens. The page keeps one background colour; content is centred in a 1296-pixel box. The line sculpture no longer follows the scroll: one instance sits in the first section as in production and one closes the page behind the final call to action, each with only its slow idle motion. The whole demonstration, including the grid step, lives in one dark rounded panel. A single fixed light header follows the page and shows "Confier une page" once the first-section button has scrolled away. The sticky window gains a one-line journal strip and loses the chapter dock; it still rises from the first section, moves beside the text, replays the steps and ends on the grid filling in once. Language links move to the footer. Same content security policy, fixed demonstration data and local-only forms.

Landing whole 3 (`landing-whole-3/`, French only) returns to the flow of Landing whole after the user rejected the single dark panel of Landing whole 2. The dark zone is full-bleed again but covers only the three browser steps, with a short curved feathered edge instead of a long gradient. The demonstration now shows Allya as an agent: a "Piloté par Allya" tag, her labelled cursor moving from element to element, and a journal console that logs each action as it happens. The finding and the grid left the scroll scene: they are two fixed workspace views in "Ce que vous recevez", which replaces the three text columns; the grid fills once when it enters the screen. The lines are one continuous drawing anchored in the page (an open crown around the headline, a branch that widens behind each step and behind both views, then tapers above the last two sections); it never moves with the scroll and only breathes slowly while the page is still. Content stays boxed at 1296 pixels; the header takes a dark tone over the dark zone. Same content security policy, fixed demonstration data and local-only forms.

Landing whole 4 (`landing-whole-4/`, French only) is a copy of Landing whole, which the user picked as the base, with three requested changes. The light-to-dark gradients are longer and eased, computed in a perceptual colour space with about twenty stops each. The dark colour is a lighter indigo (`#2b2866`) with the texts inside it re-checked for contrast. The window no longer tracks each scroll increment: scrolling sets its destination and it glides there over about a second; the line sculpture also glides more slowly and fades out before the contact section and footer. Everything else is unchanged from Landing whole.

Landing whole 5 (`landing-whole-5/`, French only) is a copy of Landing whole 4 with the user's next requests. The scroll scene keeps only the three browser steps; the finding and grid steps moved into "Ce que vous recevez". That section now has two parts: on the left, one column with the grid, which fills criterion by criterion when it enters the screen (ticker, live counts, "Rejouer"), and the two files handed over beneath it; on the right, over two columns, the findings as a list with one detailed finding at a time (code, reproduction, expected result). The "Les fichiers" and "Le cadre" columns and the "Une adresse suffit pour commencer" row are gone. The contact form is a short sentence to complete (need, site, e-mail) with an optional note; nothing is sent. The line sculpture no longer travels with the scroll: one belongs to the first section and scrolls away with it, a second fades in at a fixed place behind the demonstration and fades out when it ends. This copy also fixes a defect found in Landing whole to Landing whole 4 and corrected there too: a click anywhere in the page content scrolled back to the top and opened the address field.

Landing whole 6 (`landing-whole-6/`, French only) is a copy of Landing whole 5 with four requested changes. The demonstration section is boxed and centred like the original section in Landing direct (1216-pixel content box, text column moved right, browser window about 650 pixels wide and slightly shorter); the first section and "Ce que vous recevez" are unchanged, and the contact section uses the same box. The contact title "Parlons de votre audit." was judged patronizing and is now "Nous écrire", with a plain sentence saying what the form is for. The fixed bar that appears after the first section is now a compact address field: the visitor can type a page address from anywhere, and submitting returns to the first section with the field open and filled. The pause control was removed from that bar; one remains in the header, as on the production page, because the idle line motion lasts more than five seconds (RGAA 13.8).

Landing whole 7 (`landing-whole-7/`, French only) is a copy of Landing whole 6 with four requested changes. Between the first section and the demonstration, the left column no longer stays empty: a visible section title, "Comment Allya audite une page", rises on the left while the window settles on the right, so the mid-scroll view is a two-column composition (the window now moves aside early, before the title arrives). The demonstration regains marks from the original Landing direct section: a mono strip above the window saying what Allya does and what she finds, a rule beside each step counter, the verdict as an outlined pill, and a soft glow behind the window so it no longer sits flat on the background. "Ce que vous recevez" is one bordered panel: the title and a clearer introduction sit inside it beside three facts (standard, framework, example), above the audit grid with the two delivered files and the findings; selecting a finding outlines its cell in the grid. The contact form drops the sentence-to-complete idea, judged infantilizing, for a plain form: request type as four radio choices, professional e-mail, optional site and message.

Landing whole 8 (`landing-whole-8/`, French only) follows the user's notes of 14 December 2026: Landing whole 6 is the base, with three changes. The line sculptures use the sizing of Landing next, so the lines sit wider around the content instead of close to it; the one behind the demonstration is now centred on the page. The scrolling demonstration takes the framing of Landing whole 7 (visible section title, strip above the window, step rules, outlined verdict, glow) in a wider 1360-pixel box, with the browser window back to the larger size of the earlier versions; "Ce que vous recevez" and the other sections stay as in Landing whole 6. The contact form is the Landing whole 7 form reduced to three request types on one row, an e-mail field and an optional message.

Landing whole 9 (`landing-whole-9/`, French only) is a copy of Landing whole 8 with two requested changes. The scrolling demonstration now runs to a fourth step, "Le verdict", in the spirit of the "elle rend l'audit" ending of Landing direct: the window shows the finished audit (87 %, 61 conforming, 9 non-conforming, 36 not applicable) and a "Voir ce qu'elle rend" link leads to the grid section below. In "Ce que vous recevez" the title no longer floats above the section: the section opens with its rule, and the title sits inside the left column directly above "La grille", with the introduction at the top of the findings column.

Landing whole 10 (`landing-whole-10/`, French only) is a copy of Landing whole 9 with the user's next notes. The headline returns to the production catchphrase, reworked in the active voice: "Allya conduit votre audit d'accessibilité de bout en bout."; "agent IA" is named in the first section and again in the demonstration, the results and the contact text. The light-to-dark gradient starts lower so the first view stays light. The verdict step darkens the example page instead of whitening it. The demonstration steps are shorter and a small scroll gesture now glides to the next step (only on wide screens with motion enabled; scrolling stays free above the section title and after the verdict). "Ce que vous recevez" shows the grid as thirteen named theme rows with a plain verdict per theme (to fix, conforming, not applicable) and, on the right, three essentials of a finished audit: one sheet per defect with an example, the report and grid files, and the auditor's final say.

Landing whole 11 (`landing-whole-11/`, French only) is Landing whole 10 with a candidate headline shown in place for the user to judge: "Confiez votre audit d'accessibilité à l'agent IA A11ya.", with a shorter line under it. The user asked for a headline that uses the official name A11ya, says it is an AI agent, contains the word audit, avoids technical terms and commas, and sounds simple and well-meaning; the choice is not final.

Landing whole 12 (`landing-whole-12/`, French only) is Landing whole 11 with the headline the user wrote: "Confiez votre audit d'accessibilité à A11ya, notre agente IA experte en accessibilité." It is set on two lines at a smaller size and sits lower in the first view, as requested. The line under it is shorter, and the feminine "agente IA" is used in the rest of the page for consistency.

Landing whole 13 (`landing-whole-13/`, French only) is Landing whole 12 with the headline the user settled on after finding the previous one too long: "Confiez votre audit d'accessibilité à A11ya.", on two lines with the second in the violet accent, above the explanatory sentence of the production page ("Allya explore votre site, réalise les tests RGAA et mène l'audit jusqu'au bout. Chaque constat est documenté, chaque obstacle expliqué.").

Landing whole 14 (`landing-whole-14/`, French only) rebuilds how the demonstration section scrolls and animates, after the user found it broken and not smooth. Measurements on Landing whole 13 showed why: the scroll assist pulled the page back by up to 290 pixels after each trackpad swipe and added a delayed jump after each wheel notch. The assist is removed. The stage is now pinned: the browser window and the step text stay in place, the texts replace one another where they stand, and each step needs about three wheel notches (32 % of the window height). The page never moves on its own. Steps always play one at a time and in order, even after a long gesture; the step bar fills with the scroll; the zoom step no longer re-lays out the page on every frame. Checked on desktop sizes with scripted wheel, trackpad, keyboard, link, focus, pause and resize scenarios; the phone layout follows the same principle in one column but was only checked for breakage.

Landing whole 15 (`landing-whole-15/`, French only) is Landing whole 14 with the stepping the user asked for in the demonstration: one scroll gesture, short or long above a small minimum, starts the next step, which then plays in full; a gesture made while a step is playing is ignored, and the tab of the current step fills while it plays. The same rule applies to the arrow, page and space keys. Scrolling stays free in the first section and after the demonstration: a gesture that enters the demonstration stops on its title (or on the verdict when coming back up), and a gesture after the verdict leads to "Ce que vous recevez". Dragging the scrollbar still works and the stage follows the position. Checked on five desktop sizes with scripted wheel, trackpad-with-inertia, keyboard, link, focus and pause scenarios; phones keep plain scrolling.

Landing whole 16 (`landing-whole-16/`, French only) is Landing whole 15 with a faster and richer demonstration player. Every step plays about twice as fast. The step text is aligned with the top of the browser window. The window now shows the agent at work on the example page: a cursor labelled "Allya" moves over the page, a reading line sweeps it, frames and labels lock onto each element, the keyboard tour hops a focus ring from stop to stop while a path is drawn and each announcement is read out, contrast is sampled text by text, the zoom step measures how far the menu overflows, and the verdict counts the 106 criteria up to the rate. The strip above the window reports what is being read live. The tabs are now Structure, Clavier, Contrastes, Zoom and Verdict: the new first step shows a visual title that is not marked up as a heading (criterion 9.1), and the keyboard tour stops on all eight controls. The stepping from Landing whole 15 is unchanged: one scroll gesture starts one step. Checked on five desktop sizes with scripted wheel, trackpad-with-inertia, keyboard, link, focus and pause scenarios; phones keep plain scrolling.

Landing whole 17 (`landing-whole-17/`, French only) is Landing whole 16 with a calmer and more guided scroll. The demonstration steps play about one and a half times slower. From the first section, one scroll gesture glides straight to the demonstration, where the first step starts by itself; the page no longer rests half-way between the two sections, and the same holds between the verdict and "Ce que vous recevez". Without a gesture, the next step starts by itself after about five seconds, shown by the tab of the current step filling up; it stops on the verdict, with animations paused, with reduced-motion settings, and while keyboard focus is inside the demonstration. The demonstration title stays above the step text. The fixed bar now carries links to the three sections (Démonstration, Résultat, Contact) and marks the current one. Checked by walking through the page at two desktop sizes with scripted wheel, keyboard and link input.

Landing whole 18 (`landing-whole-18/`, French only) is Landing whole 17 with the scroll trap fixed and the demonstration re-paced. The trap: a wheel that sends a continuous stream of small movements (a smooth-scrolling mouse, or rolling without a pause) was read as one endless gesture, so the steps only advanced on the timer and the page could not leave the verdict. Gestures are now read differently: a movement that keeps or gains speed counts again once the current step has had about a second on screen, while the fading inertia of a finished movement is ignored. One swipe still starts exactly one step, and sustained scrolling crosses the demonstration in both directions. Each step now fills its whole tab time (about five to six seconds): the reading line and labels, the inspected markup, the keyboard tour announced stop by stop, contrast measured text by text, zoom in two stages; each ends on its finding, which also appears under the step text and on its tab. On leaving the verdict, the 87 % rate travels from the window into the grid of "Ce que vous recevez". The first-section title and buttons rise in on load. Checked by walking the page at 2194×1100 and 1440×900 with scripted notch, burst, smooth-stream and inertia wheel input, forward and back.
