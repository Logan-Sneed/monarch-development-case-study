# Monarch Development | End-to-End WordPress Technology Implementation

**Logan Sneed, PMP**

I owned UX design and directed implementation for Monarch Development’s first website. I designed the navigation and cards, edited the WordPress front end in Elementor and managed delivery through client acceptance, launch and handoff in 2024. A contracted developer supported the WordPress build and technical configuration.

| Project | |
|---|---|
| **Client** | [Monarch Development](https://www.linkedin.com/company/monarch-development/about/) |
| **Project sponsor** | [Seth Martin](https://www.linkedin.com/in/seth-martin-865843318) |
| **Industry** | Real estate development and construction |
| **Location** | Nashville, Tennessee |
| **Scope** | End-to-end WordPress website implementation |
| **Business lines** | Building for sale, building for rent, fee building and land development |
| **Outcome** | Launched, accepted by the client and handed over |

My WordPress account recorded **43 Elementor revisions across 9 pages**. Those edits included service descriptions, headings, images, button labels and spacing. Verification covered **23 published pages and posts**.

[Follow a requirement through delivery](docs/case-study.md#requirements-to-acceptance) · [Explore the WordPress stack](docs/architecture.md#plugins-and-integrations)

![Home page on desktop](docs/images/home-desktop.jpg)

| | |
|---|---|
| **Role** | Project Manager, Website Development, with ownership of UX design |
| **Hands-on** | Information architecture, page layouts, service and team cards, Elementor front-end editing |
| **Stack** | WordPress, Hello Elementor, Elementor, Elementor Pro, Crocoblock JetEngine, JetElements, JetSmartFilters |
| **Integrations** | Embedded ClickDimensions form, Elementor Pro email notification, Google My Maps |

## What I owned

- **Information architecture and UX.** I designed the navigation to group the service pages under Services and About Us, FAQs, Blog and Work With Us under Resources. I designed the page layouts and team profiles.
- **WordPress administration.** I coordinated the theme and plugins, edited page content in Elementor and worked with the developer on how the header, footer and mobile menu appeared across the site.
- **Inquiry routing.** I coordinated two inquiry paths with the developer. The main pages embedded a ClickDimensions CRM form. On the FAQ page, Elementor Pro validated the email field and handled notifications.
- **Basic SEO.** I worked on internal links between service, project and contact pages as well as backlinks.
- **Acceptance and handoff.** I gathered requirements, hired and managed the developer and reviewed changes with the client through [acceptance and handoff](docs/case-study.md#delivery-and-handoff).

My [technical handoff guide](docs/architecture.md#reusable-components-and-responsive-design) shows which edits apply across the site and which require checking individual pages.

## How it is built

```mermaid
flowchart TB
    WP[WordPress] --> E[Elementor pages]
    E --> P[Elementor Pro]
    E --> J[JetEngine post listing]
    JS[JetSmartFilters search] --> J
    E --> C[Embedded ClickDimensions form]
    C --> V[CRM service]
    P --> M[FAQ form]
    M --> N[Email notification]
    P --> T[Header, footer and phone menu]
```

## Design across devices

On desktop, the Services menu lists the four business lines. The home page puts the corresponding cards in one row. On a phone, the menu expands over the page and the cards stack in reading order.

| Desktop | Phone |
|---|---|
| <img src="docs/images/navigation-desktop.jpg" alt="Desktop navigation with the Services menu open" width="530"> | <img src="docs/images/navigation-mobile.jpg" alt="Full-screen mobile menu" width="190"> |
| <img src="docs/images/service-cards-desktop.jpg" alt="Four service cards side by side" width="530"> | <img src="docs/images/service-cards-mobile.jpg" alt="Service cards stacked" width="190"> |

## Editing in Elementor

I edited service descriptions and headings directly in Elementor. Each service card occupies one column with two heading widgets and a Read More button. In the editor view, the fixed Contact Us tab covers part of the fourth card.

![Elementor editor showing the section, columns and widgets behind the service cards](docs/images/elementor-editor-desktop.jpg)

## Technical verification

All **23 URLs loaded at four screen widths**. Each of the 92 requests returned HTTP 200. The browser recorded no horizontal scrolling, broken visible images or console errors. The [verification results](docs/case-study.md#technical-verification) cover navigation, card layouts, internal links and FAQ validation.

## Go deeper

- [Delivery case study](docs/case-study.md): user journey, requirements to acceptance, UX walkthrough, handoff and verification.
- [Architecture](docs/architecture.md): site map, plugins and integrations, reusable components and responsive settings.

---

Monarch Development's brand, content and imagery belong to the client and the respective rights holders. Product names belong to their owners. No open-source license is granted.

[LinkedIn](https://www.linkedin.com/in/logan-sneed/) · [GitHub](https://github.com/Logan-Sneed)

**Evidence note.** Visuals and verification results reflect a restored copy of the delivered website, including subsequent refinements. Supporting documentation was reconstructed from project records. External CRM and email delivery were outside the verification scope.
