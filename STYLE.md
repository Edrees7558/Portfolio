# Style guide

This is the look of my portfolio site. I like it and want to keep it. Use it when the site gets changed, and for other pages made for me.

The full source is in [index.html](index.html).

## Colours

| Use | Dark theme | Light theme |
|---|---|---|
| Page background | `#0a0f1a` | `#f5f7fc` |
| Cards | `#121a2b` | `#ffffff` |
| Text | `#eaf0fb` | `#101830` |
| Muted text | `#9aa7c2` | `#50607f` |
| Accent 1 (mint) | `#4fe3c1` | `#0a9c7d` |
| Accent 2 (violet) | `#8b7bff` | `#5b46e6` |
| Accent 3 (blue) | `#5ab8ff` | `#0b74d6` |
| In progress (amber) | `#ffc857` | `#a86a00` |

- Dark is the default. A button in the top bar switches to light.
- The name and the main button use a gradient from mint to blue to violet.

## Fonts

- **Space Grotesk** for text and headings. Headings are big, bold and tight.
- **JetBrains Mono** for small things: labels, tags, dates, status badges.

## Background

- A faint grid that fades out from the top.
- Two soft blurred colour blobs (mint and violet) that drift slowly.

## Parts of the page

- **Top bar:** sticky, see-through with blur, "EH" mark, section links, theme button.
- **Hero:** a small status pill, a huge "Hi, I'm ..." heading, a short text, buttons. Next to it a slightly tilted photo and a small terminal card that types a few lines (`whoami`, `cat now.txt`, `ls plans/`). Under it a row of 4 fact tiles.
- **Section heading:** a numbered mono label ("01 / Now"), a big heading, one short line under it.
- **Cards:** 20px rounded corners, thin border, lift a little on hover. Project cards have a thin gradient stripe on top.
- **Status badges:** a pill with a dot.
  - Finished: mint
  - Published: blue
  - In progress: amber, the dot pulses
  - Planned: violet
- **Tags:** small mono chips for tools and languages.
- **Plans:** numbered tiles, with a dashed note box on top that says none of it is built yet.
- **Timelines:** a line with dots for education and work.
- **Contact:** one big rounded card with a soft glow in two corners.

## Motion

- Things fade in softly when they scroll into view.
- All animations switch off for people who ask for reduced motion.

## Rules

- Short, plain English, written as "I".
- Planned work is always marked **Planned**. Nothing is shown as done before it is done.
- Buttons and links are at least 44px tall, so they are easy to tap on a phone.
- It must work on phone and computer, with no sideways scroll.
- One `index.html`, no build step.
