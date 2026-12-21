<div align="center">
  <img src="img/logo-white-with-bg.svg" width="88" alt="Serum icon">

# Serum

**A single-page layout mockup of a fictional "Serum NFT" collection page.**

[![Live demo](https://img.shields.io/badge/Live%20demo-open-111827?style=for-the-badge)](https://mea6ea6.github.io/crypto-serum/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![BEM](https://img.shields.io/badge/BEM-000000?style=flat)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

<img src="docs/screenshots/home-desktop.png" width="720" alt="Serum home page, desktop">
</div>

## About

Serum is a static front-end layout practice project built on the Yandex Practicum web-development course. It recreates a crypto/NFT landing page in the style of a "Serum NFT" collection announcement, with an about block, an "Explore the Collection" block, step-by-step instructions and a closing section. All copy is neutral placeholder text. The project exists purely to practice semantic HTML, Flexbox/Grid layout and BEM naming — there is no backend, wallet integration or minting logic, and nothing is collected.

## Screenshots

| Desktop | Mobile |
| --- | --- |
| <img src="docs/screenshots/home-desktop.png" width="360" alt="Home page desktop"> | <img src="docs/screenshots/home-mobile.png" width="180" alt="Home page mobile"> |

## Features

- Responsive layout (Flexbox/Grid); no horizontal scroll from 1440 px down to 320 px
- Header with anchor navigation to the About and "How it works" sections
- "About" section presenting the fictional NFT drop
- "Explore the Collection" block with a call-to-action button
- Step-by-step numbered instructions section with icons
- "Discover the Series" closing section with a "Back to top" button
- BEM class naming throughout the markup and styles

## Tech stack

- HTML5 (semantic markup)
- CSS3 (Flexbox, Grid, BEM methodology)
- Git

## Project structure

```
crypto-serum/
├── css/            # stylesheet (style.css)
├── img/            # logo, icons, illustrations (SVG)
└── index.html      # single-page markup
```

## Getting started

No build step is required — it is a static layout.

```bash
# open directly
open index.html

# or serve it locally
npx serve .
```

## Notes

`index.html` includes a `js/main.js` script tag, but that file is not in the repository (the page is purely static).

Educational layout mockup; not affiliated with the brand; names/logos belong to their owners.

## Related projects

Part of a series of crypto/NFT landing-page layout mockups built while practicing HTML, CSS, JS, Git, Flexbox, Grid and BEM:

- [crypto-doge](https://github.com/Mea6ea6/crypto-doge)
- [crypto-terium](https://github.com/Mea6ea6/crypto-terium)
- [crypto-solscan-1](https://github.com/Mea6ea6/crypto-solscan-1)
- [crypto-solscan-2](https://github.com/Mea6ea6/crypto-solscan-2)
- [crypto-simple-swap](https://github.com/Mea6ea6/crypto-simple-swap)
- [crypto-shib](https://github.com/Mea6ea6/crypto-shib)
- [crypto-phantom](https://github.com/Mea6ea6/crypto-phantom)
- [crypto-magic-eden](https://github.com/Mea6ea6/crypto-magic-eden)
- [crypto-beastbot](https://github.com/Mea6ea6/crypto-beastbot)
- [crypto-aptos](https://github.com/Mea6ea6/crypto-aptos)
</content>
