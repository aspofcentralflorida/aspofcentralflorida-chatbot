# Poolside Help — Pool Health Assistant

A responsive, accessible, static starter page for a residential pool-care chatbot. It offers general, safety-conscious guidance for chemistry, water quality, salt chlorine generators, dosing questions, and common surface-level equipment troubleshooting, with clear calls to the business contact form.

## Run it

Open `index.html` in a browser or host the repository as a static website. No build step or external dependencies are required.

## Set the contact form URL

The contact buttons default to `/contact/`. To use another URL, set `data-contact-url` on the `<body>` element in `index.html`, for example:

```html
<body data-contact-url="https://example.com/contact-us/">
```

Update the sample link with the actual business contact form before publishing.

## Important: starter, not a connected AI service

The current `replyFor()` function uses simple keyword matching and prewritten answers. It is a demo, not an AI model, a complete troubleshooting system, or a substitute for pool testing and professional inspection. Before making it a production source of pool-care recommendations:

- Have a qualified pool professional review all answers and the applicable chemical/equipment labels.
- Connect a vetted knowledge source or reviewed service for broader questions, and test it against realistic prompts.
- Keep chemical dosing tied to the exact product label, verified pool volume, and current measurements; do not infer a dose from incomplete information.
- Keep emergency/exposure guidance and electrical-equipment safety prominent.
- Add privacy disclosures and safeguards before collecting personal or pool information.

The general chemistry answer intentionally calls out CDC guidance and distinguishes it from product- and equipment-specific operating ranges. Recheck that wording against current guidance and the products you service before launch.
