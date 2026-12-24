# Ortodox-Fashion

A single-page website in Serbian for Ortodox Fashion, a tailoring and fashion studio. It presents the studio, its services, a photo gallery and contact information.

Domain referenced by the project: ortodoxfashion.rs

## Highlights

- Full-screen hero with looping background video and poster image
- Five-slide service carousel: alterations, custom clothing and gowns, dresses, work uniforms and consultations
- Three-column photo gallery with a zoomable lightbox and previous/next navigation
- Scroll-triggered animations, smooth anchor scrolling and a collapsible mobile menu
- Embedded Google Map, plus phone, WhatsApp and social links
- Description, Open Graph, canonical and site-verification metadata

## Code guide

| Area | File |
| --- | --- |
| Page content and metadata | [index.html](index.html) |
| Theme variables and responsive styling | [css/styles.css](css/styles.css) |
| Navigation, scrolling and animation setup | [js/custom.js](js/custom.js) |
| Gallery lightbox configuration | [js/magnific-popup-options.js](js/magnific-popup-options.js) |

**Built with:** HTML, CSS, JavaScript, Bootstrap, Bootstrap Icons, jQuery, Magnific Popup and AOS. Libraries are vendored in the repository.

## Run locally

No installation or build is needed:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`. The map and web fonts need an internet connection.

## Limitations

- All content is hard-coded in one HTML file; there is no content management or booking system.
- The footer email link lacks the `mailto:` prefix, so it does not open a mail client.
- The background video has no `playsinline` attribute, which can prevent autoplay on some mobile browsers.
- Several images have generic or missing alternative text.
- No automated tests.

## Credits

The site footer credits [JohnDev](https://jocanijezmaj.github.io/Portfolio-Sajt/). Third-party libraries remain under their own licenses.
