# blood-carousel

Turns a text post into a swipeable PDF: `carousel post.txt slides.pdf "Your Name" yoursite.com`

Written in [Blood](https://blood-lang.org) 0.0.25. It wraps the text, balances the headings, subsets two
fonts and writes the PDF itself. It uses no packages.

This is an experiment. Blood is pre-alpha and changes often, so a later compiler may refuse this code.

## Run it

    blood build carousel.main -o carousel
    ./carousel post.txt slides.pdf "Your Name" yoursite.com

Run it from this folder, because it reads the two files in `fonts/`.

- An empty line separates paragraphs. A line with `---` starts a new slide.
- `# ` makes a heading, `- ` makes a list item, `**two stars**` add the accent color.
- Emoji and scripts outside Latin are left out: the font does not have them.

`blood test` runs one example and three properties on random posts: no word is lost, nothing leaves the
margins, and the text stays above the footer.

## Why the website does not use it

The same program was then written in TypeScript, and
[the free tool on postonus.com](https://postonus.com/tools/linkedin-carousel-maker) uses that one.
Measured on one Mac, in Node 26, with a five-slide post:

| | Blood, small build | Blood, fast build | TypeScript |
| --- | --- | --- | --- |
| Download, gzip | 74.8 KB | 115.5 KB | 8.8 KB |
| Layout, median | 0.209 ms | 0.138 ms | 0.151 ms |
| Layout and PDF, median | 0.446 ms | 0.318 ms | 0.511 ms |

Both gave the same layout for 11,371 random posts and the same pixels for 51 pages. A person cannot
notice half a millisecond. They can notice a larger download on a phone.

The comparison is not fully fair to Blood: the TypeScript came second, when the design was settled.

## Licence

Code: MIT. Fonts: Inter, cut down to Latin with flattened kerning, under the SIL Open Font License
(`fonts/OFL.txt`).
