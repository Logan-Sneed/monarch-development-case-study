# Architecture and Process Overview — Monarch Development Website (2024)

A high-level view of the site and of how its delivery was organized. A contracted developer built and configured the site. As project manager, I defined requirements and reviewed the developer's work. I did not design or build the technical components below.

## Platform

| Layer | What was used |
|---|---|
| Content management | WordPress |
| Page building | Elementor and Elementor Pro |
| Dynamic content | Crocoblock JetEngine, JetElements and JetSmartFilters |
| Theme | Hello Elementor, a minimal base theme that leaves layout to Elementor |
| Hosting | HostArmada |

## Elementor-based implementation

Pages were built visually in Elementor rather than coded by hand. Shared templates kept the site consistent:

- one site header and one footer;
- popups, including the mobile menu and a site-wide contact tab;
- reusable content sections.

## Content structure

The site navigation:

```text
Home
├── Services        (individual service pages)
├── Our Projects
├── Resources       (company, FAQs, blog and related pages)
└── Contact
```

The site also includes privacy and terms pages.

## Responsive presentation

Layouts adapt for desktop, tablet and phone. On phones, the main navigation collapses into a full-screen menu.

## Historical integrations

| Integration | Purpose in 2024 |
|---|---|
| Elementor forms | On-site inquiry forms |
| CRM inquiry form | Embedded third-party form. Inquiries were delivered to the client's CRM. |
| Map embed | Location map on the contact page |

The current state of these integrations was not assessed for this case study.

## Delivery process

```text
Requirements discovery → User stories with acceptance criteria
    → Build by the contracted developer → Stakeholder reviews
    → PM audit and testing → Client user acceptance testing → Launch → Handoff
```

## Responsibilities

| Area | Owner |
|---|---|
| Requirements, scope, schedule, acceptance criteria | Project manager (Logan Sneed) |
| Stakeholder communication, reviews, testing, handoff | Project manager (Logan Sneed) |
| Site build, configuration and technical setup | Contracted web developer |
| Business content, branding and imagery | Monarch Development and the respective rights holders |
