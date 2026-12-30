# How the site is put together

[Back to overview](../README.md)

This page describes the 2024 configuration as read from the site's data in 2026. It is here for whoever maintains the site.

## Components

| Component | What it did on this site |
|---|---|
| WordPress | Pages, posts, menus, media and users |
| Hello Elementor | Minimal theme that leaves layout to Elementor |
| Elementor and Elementor Pro | Page layout, site-wide templates and the FAQ form |
| JetEngine and JetSmartFilters | Blog listing and search |
| JetElements | Carousels and testimonials |
| ClickDimensions | Vendor-hosted lead form |
| Google My Maps | Map on the Contact page |

## Inquiry routing

| Form | Where it goes |
|---|---|
| Lead form on the home, Build for Sale, Contact and Work With Us pages | Embedded ClickDimensions form, hosted by the CRM vendor |
| Inquiry form on the FAQ page (email required) | Elementor form, set to send an email notification |

The two routes need separate acceptance checks. Neither delivery path was tested in the 2026 restoration.

## Maintenance guide

| Change | Where to edit | What to check |
|---|---|---|
| Update post cards | Shared JetEngine listing | The grids on Home, FAQs and Blog, and search on FAQs and Blog |
| Revise a service | The card on Home and the service page | Title, description and Read More destination against the Services menu |
| Change the "Let's build together" invitation | A separate section on each of 14 pages | Each copy and its destination |
| Update navigation | Shared header and phone menu | Desktop dropdown, tablet toggle and phone menu |
