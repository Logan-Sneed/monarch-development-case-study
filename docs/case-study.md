# Delivery case study

[Back to overview](../README.md)

Sections 1 to 5 cover the 2024 project, and section 6 covers the 2026 restoration. Screenshots come from the restored copy, before its layout fixes.

## 1. Client and need

Monarch Development had no website. It needed to explain four lines of business (building for sale, building for rent, fee building and land development), show its work and give prospective clients a clear way to reach the company. One client sponsor, Seth Martin, made the decisions. The project ran about 90 days in summer 2024.

## 2. Requirements and sitemap

*I wrote this table and the visitor stories after the project.*

| Client need | Implementation | Acceptance criterion |
|---|---|---|
| Explain the four services | A home-page card and a page for each service | Each service is reachable from its card and the menu |
| Find information easily | Menu grouped into Services and Resources | Every section is reachable on desktop and phone |
| Show work and people | Our Projects and About Us pages | Both are in the menu |
| Capture inquiries | Embedded CRM form, FAQ inquiry form, Contact Us buttons | A visitor can reach a form from the main pages |
| Locate the company | Map on the Contact page | The map appears with the contact details |
| Publish articles | Blog listing with search | Posts are listed and searchable |
| Work across devices | Responsive layouts and per-device settings | Menu and cards rearrange for a phone |
| Connect related pages | Internal links between services, projects and Contact | Each link opens the matching page |
| Run the site after handover | Standard WordPress and Elementor | An editor can update page content |

The visitor stories behind the table:

- As a prospective client, I want to see what Monarch does so that I can pick the service that fits.
- As a phone visitor, I want one menu that reaches every section.
- As an interested buyer or investor, I want to send an inquiry so that the company can follow up.
- As a visitor, I want to see the company's work and people so that I can judge who I am dealing with.

### What two of these look like

*From the restored 2026 copy.*

**Work across devices:** the Fee Building page on desktop and phone.

| Desktop | Phone |
|---|---|
| <img src="images/service-page-desktop.jpg" alt="Fee Building page on desktop" width="530"> | <img src="images/service-page-mobile.jpg" alt="Fee Building page on a phone" width="190"> |

**Show work:** the Our Projects page.

![Projects page on desktop](images/projects-desktop.jpg)

*Cropped above the single project card.*

### Sitemap and contact path

Main menu:

```mermaid
flowchart LR
    M[Main menu] --> H[Home]
    M --> S[Services]
    M --> P[Our Projects]
    M --> R[Resources]
    M --> C[Contact]
```

Under Services and Resources:

```mermaid
flowchart LR
    S[Services] --> S1[Build for Sale]
    S --> S2[Build for Rent]
    S --> S3[Fee Building]
    S --> S4[Land Development]
```

```mermaid
flowchart LR
    R[Resources] --> R1[About Us]
    R --> R2[FAQs]
    R --> R3[Blog]
    R --> R4[Work With Us]
```

Inquiry paths:

```mermaid
flowchart LR
    H[Home] --> F[CRM form]
    S[Build for Sale] --> F
    C[Contact] --> F
    W[Work With Us] --> F
    Q[FAQs] --> E[FAQ form]
```

Contact Us buttons on the service pages lead to the Contact page.

Outside the main menu, the site also published Privacy, Terms, Land Grading, Past Work, Investors, Contractors, Our Process, Review and an older Home Page.

![A Contact Us button on a service page, above the Contact page it leads to](images/contact-path-desktop.jpg)

*Above: the Contact Us button on a service page. Below: the Contact page it opens (restored 2026 copy).*

## 3. Hiring and managing the developer

I sourced and managed one outsourced developer and controlled the project budget.

| Me | Developer | Client sponsor |
|---|---|---|
| Discovery, requirements and scope | WordPress build | Priorities and decisions |
| Information architecture and UX | Theme, plugin and technical configuration | Review and feedback |
| Elementor content and layout edits | | Acceptance |
| Developer management, budget, schedule, handover | | |

I did not write the site's code.

## 4. Feedback and change

The developer reported to me, and I reviewed changes with the client until the site was accepted.

I also edited content directly. My 43 revisions on 23 and 24 June 2024 rewrote headings and body text across 9 pages, removed a testimonial section from Build for Rent and removed seven buttons from About Us.

## 5. Acceptance, launch and handover

Definition of done (written after the project):

- The agreed pages are built and reachable from the navigation.
- Layouts follow the UX design on desktop and phone.
- Inquiry paths are in place.
- Client feedback is addressed.
- The client accepts the site and receives the handover.

An example acceptance check for the four services: open each from its menu item and from its home-page card, then compare the page titles. A link can work and still take a prospective client to the wrong service.

The client accepted the site, and it launched in 2024. A later search-optimization phase was not part of this delivery.

### Inquiry capture

The main lead forms were embedded ClickDimensions CRM forms. The FAQ page had its own Elementor form, with a required email address, set to send an email notification.

![FAQ inquiry form with name and email fields](images/inquiry-form-desktop.jpg)

*The FAQ form on the restored 2026 copy. The CRM forms are not shown because the copy uses stand-in cards.*

## 6. Restoration note

In 2026 I restored a copy of the site from backups and ran it locally. It differs from the site as launched in 2024.

**Changes made to the restored copy**

- WordPress is the later version held in the 2026 backup, and Elementor was set to a recovery version.
- CRM forms were replaced by stand-in cards, and the tracking script was removed.
- A partner graphic, several partner-written sections and a testimonial were removed.
- Broken service links were fixed, and a still image was added behind the phone home-page video.

**Layout fixes made in 2026**

The restored copy scrolled sideways on 7 of 23 URLs at 390 px, 10 at 820 px and 7 at 1024 px. The 2024 site may not have had the same problem. I fixed it with added CSS:

| Where | Fix |
|---|---|
| Terms page | Capped fixed-width headings and text |
| Blog posts and footer | Wrapped a long web address and email address |
| Logo carousel | Padded it so the arrows stay on screen |
| Blog grid and card titles | Added padding and reduced title size at tablet widths |
| Project headings on Build for Sale and Our Projects | Stopped headings overlapping text or running off screen |

**Result on the restored copy**

| Width | Pages and posts loaded with HTTP 200 and no sideways scroll |
|---|---|
| 390 px | 23 of 23 |
| 820 px | 23 of 23 |
| 1024 px | 23 of 23 |
| 1440 px | 23 of 23 |

The same 92 loads showed no broken images or errors. After one later CSS adjustment, only sideways scrolling was rechecked, at 390, 820 and 1024 px.

On desktop and phone, the FAQ form rejected an empty entry and an invalid email address, and accepted a fictitious valid entry with outgoing mail suppressed.

Contrast, keyboard and screen-reader use were not tested. Most images had no alt text.

**Screenshots** date from 25 and 26 December 2026, before these fixes. They leave out the top contact bar, footer and stand-in inquiry card.

[More screens](appendix.md) · [Back to overview](../README.md)
