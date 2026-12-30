# Delivery case study

[Back to overview](../README.md)

## 1. Client and need

Monarch Development is a real-estate development company with four lines of business: building for sale, building for rent, fee building and land development. It didn't have a website. The new site needed to explain those services, show the company's work and give buyers and investors a clear way to get in touch.

Seth Martin was the client sponsor and made the decisions. I ran the project from discovery to handover in about 90 days in summer 2024.

## 2. Requirements and sitemap

The table shows what the client needed, how the site met each need and how to check it.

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

The site also had to work for the people visiting it:

- As a prospective client, I want to see what Monarch does so that I can pick the service that fits.
- As a phone visitor, I want one menu that reaches every section.
- As an interested buyer or investor, I want to send an inquiry so that the company can follow up.
- As a visitor, I want to see the company's work and people so that I can judge who I am dealing with.

### Examples from the site

The Fee Building page shows how a service page rearranges itself for a phone.

| Desktop | Phone |
|---|---|
| <img src="images/service-page-desktop.jpg" alt="Fee Building page on desktop" width="530"> | <img src="images/service-page-mobile.jpg" alt="Fee Building page on a phone" width="190"> |

The Our Projects page is where visitors see the company's work.

![Projects page on desktop](images/projects-desktop.jpg)

### Sitemap and contact path

The main menu has five items.

```mermaid
flowchart LR
    M[Main menu] --> H[Home]
    M --> S[Services]
    M --> P[Our Projects]
    M --> R[Resources]
    M --> C[Contact]
```

Services and Resources group the other main pages.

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

Visitors could send an inquiry from these pages.

```mermaid
flowchart LR
    H[Home] --> F[CRM form]
    S[Build for Sale] --> F
    C[Contact] --> F
    W[Work With Us] --> F
    Q[FAQs] --> E[FAQ form]
```

The service pages also have Contact Us buttons that lead to the Contact page.

A few more pages were published outside the main menu: Privacy, Terms, Land Grading, Past Work, Investors, Contractors, Our Process, Review and an older Home Page.

![A Contact Us button on a service page, above the Contact page it leads to](images/contact-path-desktop.jpg)

*Above: the Contact Us button on a service page. Below: the Contact page it opens.*

## 3. Hiring and managing the developer

I sourced one outsourced developer, managed their work and controlled the project budget. The table shows who did what.

| Me | Developer | Client sponsor |
|---|---|---|
| Discovery, requirements and scope | WordPress build | Priorities and decisions |
| Information architecture and UX | Theme, plugin and technical configuration | Review and feedback |
| Elementor content and layout edits | | Acceptance |
| Developer management, budget, schedule, handover | | |

I did not write the site's code.

## 4. Feedback and change

The developer reported to me. I reviewed changes with the client until they accepted the site.

I also edited content myself. My 43 revisions on 23 and 24 June 2024 rewrote headings and body text across 9 pages, removed a testimonial section from Build for Rent and removed seven buttons from About Us.

## 5. Acceptance, launch and handover

Acceptance came down to these points:

- The agreed pages are built and reachable from the navigation.
- Layouts follow the UX design on desktop and phone.
- Inquiry paths are in place.
- Client feedback is addressed.
- The client accepts the site and receives the handover.

A useful acceptance check for the four services is to open each one from the menu and from its home-page card, then compare the page titles. A link can work and still take a prospective client to the wrong service.

The client accepted the site, and it launched in 2024. A later search-optimization phase was not part of this delivery.

### Inquiry capture

The main lead forms were ClickDimensions CRM forms embedded in the pages. The FAQ page had its own Elementor form, which required an email address and was set to send an email notification.

![FAQ inquiry form with name and email fields](images/inquiry-form-desktop.jpg)

*Inquiry form on the FAQ page*

[More screens](appendix.md) · [Back to overview](../README.md)
