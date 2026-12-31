# Technical Architecture & Maintenance Guide

[Back to overview](../README.md)

I documented the WordPress architecture, technology stack and maintenance procedures to support operational readiness and client handover.

## Technology Stack & System Components

| Component | Function in the Implementation |
|---|---|
| WordPress | Pages, posts, menus, media and users |
| Hello Elementor | Minimal theme that leaves layout to Elementor |
| Elementor and Elementor Pro | Page layout, site-wide templates and the FAQ form |
| JetEngine and JetSmartFilters | Blog listing and search |
| JetElements | Carousels and testimonials |
| ClickDimensions | Vendor-hosted lead form |
| Google My Maps | Map on the Contact page |

## Lead Capture & CRM Forms

The website uses two lead capture mechanisms. ClickDimensions handles embedded lead forms, while Elementor supports the FAQ inquiry form and email notifications.

| Form | Where it goes |
|---|---|
| Lead form on the home, Build for Sale, Contact and Work With Us pages | Embedded ClickDimensions form, hosted by the CRM vendor |
| Inquiry form on the FAQ page (email required) | Elementor form, set to send an email notification |

## Maintenance Guide

The following maintenance procedures support content management, website administration and ongoing quality assurance.

| Change | Where to edit | What to check |
|---|---|---|
| Update post cards | Shared JetEngine listing | The grids on Home, FAQs and Blog, and search on FAQs and Blog |
| Revise a service | The card on Home and the service page | Title, description and Read More destination against the Services menu |
| Change the "Let's Build Together" invitation | A separate section on each of 14 pages | Each copy and its destination |
| Update navigation | Shared header and phone menu | Desktop dropdown, tablet toggle and phone menu |

*Evidence note: The maintenance guide was documented after the 2024 handover.*
