# RoyalYacht Website

A single-file, hash-routed website for RoyalYacht, presenting the company's fiberglass boat models, custom-build process, gallery, manufacturing capabilities and contact options.

## Preview locally

Open `index.html` in a browser, or serve the repository root with a local static web server.

## Project structure

```
.
├── index.html
├── README.md
└── assets/
    └── images/
        ├── 22 ft model.png
        ├── 25 ft model.png
        ├── 30 ft model.png
        ├── custom.png
        ├── boat-manufacturing-hero.png
        ├── card 1.png
        ├── delivery.png
        ├── featured builds.png
        └── manufacturing.png
```

## Website views

The current application uses 11 hash-based views: Home, About Us, Models, 30ft Boat, 25ft Boat, 22ft Boat, Custom Built, Gallery, Customization, Our Builds and Contact Us.

## Front-end stack

- HTML5 and vanilla JavaScript
- Tailwind CSS browser CDN
- Font Awesome 6.4 CDN
- Local image and SVG assets in `assets/images/`
- FormSubmit for contact-form delivery

## Production checklist

These items still require verification or follow-up before the site should be described as fully production-ready:

1. **CSS delivery:** Tailwind currently loads through its browser CDN. Build and serve a production stylesheet instead of relying on the browser CDN for production.
2. **Contact delivery:** the form posts to FormSubmit and sends enquiries to `vessura86@gmail.com`. Confirm the mailbox activation and deliverability with a real, consented test enquiry before launch.
3. **Search indexing:** all views share one document and use hash fragments. Consider crawlable page URLs with unique titles, descriptions and canonical URLs if organic search visibility is a priority.
4. **Legal pages:** Privacy Policy and Terms of Service need approved content and real destinations.
5. **Editorial content:** the news cards have summaries but no article detail pages yet.
6. **Business claims:** verify dimensions, capacities, engine ranges, speed figures and the CE certification claim against approved technical documentation before publication.

Do not treat these checks as completed merely because the HTML loads.
