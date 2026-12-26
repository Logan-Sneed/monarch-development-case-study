# Architecture

[Back to overview](../README.md)

## Site map and information architecture

```mermaid
flowchart LR
    H[Home] --> S[Services]
    H --> P[Our Projects]
    H --> R[Resources]
    H --> C[Contact]
    S --> S1[Build for Sale]
    S --> S2[Build for Rent]
    S --> S3[Fee Building]
    S --> S4[Land Development]
    R --> R1[About Us]
    R --> R2[FAQs]
    R --> R3[Blog]
    R --> R4[Work With Us]
```

Privacy and terms pages sit outside the main menu.

## Plugins and integrations

```mermaid
flowchart TB
    WP[WordPress] --> T[Hello Elementor theme]
    WP --> EL[Elementor]
    EL --> PRO[Elementor Pro]
    PRO --> BUILDER[Theme builder:<br>header, footer, popup]
    PRO --> FM[Forms]
    EL --> JE[JetEngine<br>post listing]
    JSF[JetSmartFilters<br>post search] --> JE
    EL --> JX[JetElements<br>carousel, testimonials]
    FM --> MAIL[Email notification]
    EL --> CRM[ClickDimensions<br>embedded form]
    CRM --> SVC[CRM vendor service]
    EL --> MAP[Google My Maps embed]
    WP --> SEO[Link Whisper,<br>XML sitemap, SEO plugins]
```

WordPress manages the content. Hello Elementor provides the theme, and Elementor controls the page layouts. Editors can change text and images without editing theme files. Maintaining the templates and filters also requires access to the relevant plugins.

On the inquiry pages, the browser loads a form hosted by ClickDimensions. On the FAQ page, Elementor Pro validates the entry and requests an email notification. The two routes have separate acceptance checks.

| Component | What it does on this site |
|---|---|
| WordPress | Pages, posts, menus, media and user administration |
| Hello Elementor | Minimal theme that leaves layout to Elementor |
| Elementor | Page layout |
| Elementor Pro | Site-wide header, footer and popup menu, navigation, forms |
| JetEngine | One listing template, used on the home, FAQ and blog pages |
| JetSmartFilters | Search over posts on the FAQ and blog pages |
| JetElements | Carousels and testimonials |
| Link Whisper, XML sitemap and SEO plugins | Internal linking and search basics |

## Reusable components and responsive design

```mermaid
flowchart TB
    subgraph G[Site-wide templates]
        H[Header]
        F[Footer]
        M[Popup menu]
    end
    subgraph K[Service card pattern]
        K1[Title] --> K2[Short description] --> K3[Read More]
    end
    K --> D[Desktop: four side by side]
    K --> P[Phone: stacked]
```

- One header, one footer and one popup, each applied to the entire site. The header icon opens the popup as the phone menu.
- Elementor's default breakpoints: phone up to 767px, tablet up to 1024px, desktop above that.
- Separate show and hide settings per device on the header and main pages: desktop shows the full menu, tablet a menu toggle, and phone its own header with the popup menu.
- The post grid displays three columns on desktop and one on a phone. On Blog and FAQs, search filters the grid as visitors type.
- Brand color #76582F with white and black. Montserrat is the site font, and Oswald is set on many headings.
- Custom CSS draws the angled shape behind the header logo.

### Maintenance guide

| Change | Where to edit | What to check |
|---|---|---|
| Update post cards | Shared JetEngine listing | Compare the grids on Home, FAQs and Blog. Test search on FAQs and Blog. |
| Revise a service | Elementor column on Home and the corresponding service page | Compare the title, description and Read More destination with the Services menu. Check both the row and the phone stack. |
| Change the contact invitation | Separate sections on 14 pages | Check each copy and its destination. |
| Update navigation | Shared header and mobile popup | Open the desktop dropdown, tablet toggle and phone popup. Compare their destinations. |

## Lead capture and routing

| Form | Type | Where it goes |
|---|---|---|
| Lead inquiry on the home, build-for-sale, contact and work-with-us pages | Embedded ClickDimensions form | The CRM vendor's service |
| Inquiry form on the FAQ page (name optional, email required) | Elementor Pro form | Configured to send an email notification |
