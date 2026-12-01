# Accessibility

I want everyone preparing for AI-103 to be able to read and get around these notes, including people who use a
keyboard instead of a mouse, a screen reader, screen magnification, high zoom or any other assistive technology. This
statement covers what the site does today, how it was last checked, where it still falls short, and how to tell me
about a barrier.

> [!NOTE]
> **Target: [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/).** This is the goal that guides the work, not a claim of
> conformance. The site has been checked against it by me, as described under [Latest Check](#-latest-check), not
> audited by a third party.

---

## ✅ What's in Place

- **Keyboard:** every link and control works from the keyboard and shows a clear focus outline. A **Skip to content**
  link comes first on every page. The navigation drawer moves focus inside when it opens and back to the menu button when
  it closes, and **Esc** closes both the drawer and search. Wide tables and code blocks that scroll sideways can take
  keyboard focus, so you can scroll them with the arrow keys.
- **Search:** open it with **Ctrl+K** (**Cmd+K** on a Mac) or **/**. It uses a native dialog, the number of results is
  announced as you type, and the arrow keys move through the results.
- **Screen readers:** each page declares its language and uses landmarks for the header, navigation, main content and
  footer. The sidebar, the **On this page** outline, the previous/next links and the floating **Home** and **Back to
  top** buttons sit in labelled navigation regions, the sidebar marks the page you're on, and icon-only buttons have
  text labels. Headings follow in order without skipping levels.
- **Images and diagrams:** every image has alt text. Each diagram sits in a figure with a caption that sums up what it
  shows, and a screen reader announces that caption as the diagram's name. If JavaScript is off, you see the diagram's
  text definition instead of an empty box.
- **Colour and contrast:** all text, including code highlighting, meets the WCAG AA contrast ratio of 4.5:1 in both the
  light and dark themes. Links in running text are underlined, and callouts use an emoji as well as a colour, so colour
  is never the only signal. The site follows your operating system's light or dark setting until you choose one.
- **Motion:** if your device asks for reduced motion, animations and smooth scrolling are turned off.
- **Zoom and small screens:** the layout reflows down to 320 pixels wide (the equivalent of 400% zoom) without the page
  scrolling sideways. The sidebar folds to an icon rail and then to a drawer, and **On this page** folds into a card
  under the page title.
- **Print:** printing drops the navigation and prints the notes in black on white.

## 🔍 Latest Check

**December 1, 2026.** I checked all nine pages in both themes with [axe-core](https://github.com/dequelabs/axe-core)
4.10.2 against the WCAG 2.0, 2.1 and 2.2 Level A and AA rules and axe's best-practice rules, at desktop width and at
320 pixels. By hand, I also checked keyboard order and focus, reflow, and how diagrams and tables are marked up.

The first pass found three kinds of WCAG failure: text with too little contrast (callout titles, table labels, the
current page in the sidebar and code highlighting), links that stood out by colour alone, and sideways-scrolling tables
that couldn't take keyboard focus. It also found a few best-practice issues. All of them were fixed, and the re-check
found no violations.

Automated tools catch only part of what matters, so treat this as a self-assessment, not a guarantee.

## 💻 Supported Environments

The site is built for current versions of Microsoft Edge, Google Chrome, Mozilla Firefox and Apple Safari, on desktop
and mobile. If something doesn't work with NVDA, JAWS, Narrator, VoiceOver, TalkBack or another assistive technology,
treat it as a bug and report it.

## ⚠️ Known Limitations

- **Not yet tested by a screen-reader user.** The checks above are automated or done by keyboard. Nobody has yet worked
  through the notes with NVDA, JAWS or VoiceOver.
- **No automated check runs when the site is built,** so a later change could introduce a problem that stays until the
  next manual check.
- **Diagrams are drawn as images.** A screen reader gets each diagram's name from its caption, plus the explanation in
  the text around it, but it may not be able to follow the diagram's structure box by box.
- **Wide tables scroll sideways** on narrow screens rather than shrinking the text. You can scroll them with the
  keyboard, but it can still be awkward with a screen magnifier.
- **English only.** The notes follow the English version of the exam and Microsoft's English documentation.

## 🐞 Reporting a Barrier

If something gets in your way, please
[open an issue](https://github.com/marcogrimaldi29/ai-103-study-notes/issues/new?template=ISSUE_TEMPLATE.md), choose
**Site bug** (or **Device issue** if it only happens on one device), and start the title with **"Accessibility:"**.

It helps to include:

- What you were trying to do, and what got in the way
- A link to the page or section
- Your device, operating system and browser
- Any assistive technology you use, with its version if you know it
- A screenshot or recording, only if you're comfortable sharing one

You never need to share anything about your own functional diversity, only what went wrong. If you can't use GitHub,
send me a private message on [LinkedIn](https://www.linkedin.com/in/marco-grimaldi29/) instead, starting it with
**"Accessibility: AI-103 Study Notes"**.

## 🔄 What Happens Next

Barriers that stop you reading or moving around the notes come first, ahead of other site bugs and content
suggestions. I maintain the site on my own, so fixes are best effort, as the [contributing guide](https://github.com/marcogrimaldi29/ai-103-study-notes/blob/main/.github/CONTRIBUTING.md)
explains. If a fix will take a while, I'll suggest a workaround on the issue where there is one.

---

*Last reviewed: December 1, 2026.*
