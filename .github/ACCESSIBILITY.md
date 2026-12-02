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

**December 2, 2026.** This follow-up re-checks the site after the December 1 check. That check fixed low-contrast
callout titles, table labels and code highlighting, links that stood out by colour alone and tables that couldn't take
keyboard focus, and found no violations. But axe can't measure text on gradients or in generated content, and that
check didn't open search, fold the sidebar or tab backwards from the top of a page. A wider check of the sister SC-500
site, which shares this code, showed what that left out.

So I checked all nine pages again in both themes with [axe-core](https://github.com/dequelabs/axe-core) 4.14.1 against
the WCAG 2.0, 2.1 and 2.2 Level A and AA rules and axe's best-practice rules, at desktop width (1,280 pixels) and at 320
pixels, loading each page fresh in each theme. I also ran it on the search dialog with results showing, on the open
navigation drawer and with the sidebar folded to its icon rail. I measured the text that axe can't separately: the home
page banner at widths from 320 to 1,600 pixels, table headers, the numbers in numbered steps and the sidebar badges. By
hand, I also checked keyboard focus in search and when tabbing backwards from the top of a page.

It found these WCAG failures, all missed on December 1:

- **Contrast (1.4.3):** text on the home page banner, the sidebar badges in both themes, the cyan, teal, orange and amber
  table headers, search highlights and the selected result's snippet, and the numbers in numbered steps on the Skill 4 and Skill 5 pages, and on every
  page with steps in the dark theme
- **Name, role and value (4.1.2):** each search result put a link inside a list option, and with the sidebar folded to
  its icon rail, its links had no accessible name
- **Label in name (2.5.3):** the search close button showed "Esc" but was named "Close search"
- **Focus visible (2.4.7):** the search box had no focus indicator, and **Back to top** could take focus while hidden

All of them were fixed. A re-check of the same pages, themes, widths and states found no violations, and every
measured text now reaches at least 4.5:1, or 3:1 for large text.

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

*Last reviewed: December 2, 2026.*
