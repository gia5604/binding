<!--
This file provides context/instruction for your repository! They are written in Markdown (.md), for simple formatting:
https://www.markdownguide.org/cheat-sheet/
-->

# Project 3: *Binding*

# Project 3: Binding

## Readings and Concept

Binding brings together three readings that explore the relationship between graphic design, typography, technology, and design systems. Each reading examines how the tools, rules, and structures we work with influence our creative decisions, and how much creative freedom we actually have as designers.

- **01 / [The Programmed Designer](1-the-programmed-designer/)** — J-P Hartnett
- **02 / [Typeface as Programme](2-typeface-as-programme/)** — Jürg Lehni
- **03 / [Default Systems in Graphic Design](3-default-systems-in-graphic-design/)** — Rob Giampietro and Rudy VanderLans

I wanted to depict these ideas through my design of the website itself. Taking inspiration from Penguin book covers s they are known to use the grid systems spoken about in the readings, I designed the landing page to resemble a digital bookshelf, where each reading is represented as an individual book with its own visual identity.

Although each reading has a different colour palette and typeface, they all follow the same underlying design structure. This reflects the main theme of the collection: how designers can use their creativity to produce different outcomes while working within the same set of rules and limitations.

## Colour

I took inspiration from the block colours and the distinct visual identities of Penguin book covers. I wanted each reading to have its own distinguishable personality, while still looking cohesive with the rest of the collection.

- **Green — The Programmed Designer:** Green has associations with technology, programming and early computer interfaces, connecting to the article's discussion of software and digital tools.
- **Blue — Typeface as Programme:** Blue creates a more technical and systematic visual identity, reflecting the relationship between typography, programming, and technological development.
- **Red — Default Systems in Graphic Design:** Red creates a stronger and more confrontational visual identity, reflecting the critical discussion surrounding default systems, repetition, and conformity within graphic design.

I used cream in order to make the readings resemble the colour of printed paper and to create a softer reading experience. The landing page uses black, white and brown alongside the three main colours to recreate the appearance of a bookshelf.

The use of the three main colours also act as a navigation system, allowing the reader to visually recognise which article they are currently reading.

I also added a feature where, if you click the screen, the colour will invert.

## Typography

Typography was an important aspect of my design because the readings themselves discuss how different typefaces, technology, and systems influence graphic design. I wanted the typefaces to be able to connect with and communicate the concepts behind each reading, rather than simply just using different fonts for the sake of visual variety.

### Rubik Lines

Rubik Lines is used for the main Binding title on the landing page. I chose this typeface because its repeated lines and geometric construction resemble the structure of a grid whilst also looking like stitching, which is one of the ways that books are binded.

The individual lines come together to form recognisable letterforms, which represents how individual elements within a design system can come together to create a larger product. It also connects visually with the animated grid used throughout the website.

I wanted the title to be expressive and experimental, contrasting with the more structured typography used throughout the rest of the collection.

### Space Mono

Space Mono is used as the main body typeface across the readings. Its monospaced structure means that each character occupies the same amount of horizontal space, creating a consistent and systematic rhythm.

I chose Space Mono because of its visual association with programming, coding, and computer interfaces. This connects all three readings through their shared discussion of technology and the systems designers work within.

Keeping the same body typeface throughout the collection also creates consistency in spite of other changes to the colour and display typography.

### Archivo Black

Archivo Black is used for the book titles on the landing page and the headings in The Programmed Designer.

Its heavy weight and bold letterforms create a strong visual hierarchy, taking inspiration from the alluring typography found on printed book covers.

For The Programmed Designer, the weight of the typeface also reflects the article's discussion of power, control, and the dominance of industry-standard design software.

### Space Grotesk

Space Grotesk is used for the headings in Typeface as Programme. I chose this typeface because of its geometric letterforms and contemporary appearance, which connect to the article's discussion of the development of digital typography.

Its relationship with Space Mono also creates a connection between the headings and the body text while still allowing the reading to have its own individual typographic identity.

Compared to Archivo Black, Space Grotesk creates a lighter and more technical appearance.

### IBM Plex Sans Condensed

IBM Plex Sans Condensed is used for the headings in Default Systems in Graphic Design.

The condensed letterforms create a more compact and regimented visual appearance, reflecting the article's discussion of standardisation, limitations, and systematic approaches to graphic design.

The typeface also has associations with corporate technology and institutional design, which relate to the reading's criticism of how technological systems influence creative decisions.

## Layout

The layout takes inspiration from physical books and editorial design. The homepage acts as a cover and table of contents, allowing the reader to select a book from the digital bookshelf.

Each book includes a volume number, title, coloured cover, and a thicker border representing the spine of a physical book.

On smaller screens, the books are stacked vertically, while on larger screens they sit alongside one another to create the appearance of a bookshelf.

The individual readings follow the same layout system. I separated the longer articles into smaller sections to make the content easier to navigate and less overwhelming to read.

On desktop, the section headings sit alongside the body text, creating an editorial column structure. On mobile, these elements are stacked vertically to make better use of the available space.

The shared layout reinforces the idea that different visual outcomes can be produced using the same underlying structure.

## Image and Animation

The animated grid is repeated throughout the website as a visual representation of the systems and structures that exist within graphic design.

I wanted the grid to represent the rules that designers work within, while its movement represents the possibility of experimentation and change within those rules.

On the landing page, the GIF is placed inside each book cover. I used `mix-blend-mode: multiply` and opacity to integrate the animation with each book's individual colour palette, rather than making it appear like a separate image.

Within the readings, the GIF becomes a subtle background element, maintaining a visual connection between the homepage and the individual articles without it becoming the main focus.

## SVG and Bookmarks

I incorporated an SVG into the section headings to recreate the appearance of a physical bookmark.

The headings use sticky positioning so that they remain visible while the reader moves through each section. This acts as a digital interpretation of a bookmark, helping the reader understand where they are within the text.

The sideways bookmark shape was chosen to maintain the book concept without taking up unnecessary vertical space, particularly on smaller screens.

The same SVG is repeated across the three readings to maintain consistency.

## Interaction

The interactions are intentionally simple because I wanted the main focus to remain on the book-like reading experience.

Links respond to hovering and keyboard navigation. Each reading uses its own colour palette for keyboard focus indicators, allowing them to maintain their individual visual identities.

I also experimented with colour inversion using `filter: invert(1)` and the `:active` pseudo-class. This temporarily reverses the colours while the page is being pressed, creating an interactive variation of the existing design system.

The interaction demonstrates how a single rule can completely change the appearance of a design without changing its underlying structure.

## Accessibility

- **Keyboard navigation:** `:focus-visible` is used to visually distinguish selected links when navigating with a keyboard.
- **Reduced motion:** The landing page's animated GIF is hidden by default and becomes visible when the reader has no reduced-motion preference.
- **Contrast:** The landing page uses a higher-contrast colour palette as its default, with the original colour palette applied through `prefers-contrast: no-preference`.
- **Reading width:** Paragraphs within the articles have a maximum width of `65ch` to prevent lines of text from becoming excessively long.
- **Responsive typography:** `clamp()` allows the main titles to change size depending on the screen width.
- **Text spacing:** Consistent paragraph spacing and increased line height help separate the content and improve readability.

## Build

The website is built using HTML and CSS.

Semantic HTML elements such as `header`, `nav`, `main`, `article`, `section` and `footer` are used to organise the content.

CSS custom properties are used to establish a consistent system for colours, typography, spacing and sizing. Each reading has its own stylesheet, allowing the visual identity to change while maintaining a similar structure.

Flexbox is used to organise the books, navigation, headings and body text. The website follows a mobile-first approach, using media queries to adapt the layout for larger screens.

The development of the website itself reflects the subject of the readings. By creating a set of rules through CSS variables, repeated structures and responsive layouts, I was able to explore how much creative variation can exist within one design system with a cohesive design.

## Credits

Designed and developed by Gia Khan for [Typography & Interaction](https://typography-interaction-2627.github.io/), Parsons School of Design, 2026.

**Design inspiration:** Penguin Books and editorial book design.

**Typefaces:** Rubik Lines, Space Mono, Archivo Black, Space Grotesk and IBM Plex Sans Condensed, sourced from Google Fonts.

**Development support:** ChatGPT was used during the development process for helping me building site with CSS explanations, debugging, code examples, accessibility guidance, reviewing code against course materials and creating a checklist.

https://chatgpt.com/share/6b11b393-6188-83e9-8708-3d4ea2473b8d
https://chatgpt.com/share/6b11b3c2-4210-83ea-8144-c1525fc894b4
https://chatgpt.com/share/6b11b3e9-7c94-83ea-8c1f-b0bd31453a94
https://chatgpt.com/share/6b11b418-39a8-83e9-a3c3-7f3aa989c2d7
https://chatgpt.com/share/6b11b43b-840c-83ea-a4cb-5ad5be22f248
https://chatgpt.com/share/6b11b457-10a4-83ea-9f98-95eda69f324a
https://chatgpt.com/share/6b11b46e-4ac4-83e9-8160-23c19929dd01
https://chatgpt.com/share/6b11b546-9ce0-83e9-b5c9-17b5604d4d04
https://chatgpt.com/share/6b11b55f-aa38-83ea-bff2-d1f5c37cfb00
