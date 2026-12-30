# Monarch Development WordPress Implementation: delivery detail

[Back to overview](../README.md)

Monarch Development is a real-estate development company with four lines of business: building for sale, building for rent, fee building and land development. It did not have a website. I was the project manager, and I had about 90 days in summer 2024 to take it from discovery to a site the client accepted. Seth Martin was the client sponsor and made the decisions.

## 1. Requirements analysis

I started with what the business needed the site to do. The table sets out each need, how the site met it and how to check it.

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

The visitor's side matters as much, because a buyer who cannot find the right service will not make an inquiry.

- As a prospective client, I want to see what Monarch does so that I can pick the service that fits.
- As a phone visitor, I want one menu that reaches every section.
- As an interested buyer or investor, I want to send an inquiry so that the company can follow up.
- As a visitor, I want to see the company's work and people so that I can judge who I am dealing with.

## 2. Information architecture and UX/UI design

I organized the site around how Monarch does business. The four services sit together under one menu, so a visitor picks a line of business first. Supporting pages sit under Resources.

```mermaid
flowchart LR
    M[Main menu] --> H[Home]
    M --> S[Services]
    M --> P[Our Projects]
    M --> R[Resources]
    M --> C[Contact]
```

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

A few more pages were published outside the main menu: Privacy, Terms, Land Grading, Past Work, Investors, Contractors, Our Process, Review and an older Home Page.

### Designing for the inquiry

Contact is in the main menu, and the service pages have their own Contact Us buttons, so a buyer can act from the page that interested them.

![A Contact Us button on a service page, above the Contact page it leads to](images/contact-path-desktop.jpg)

*Above: the Contact Us button on a service page. Below: the Contact page it opens.*

### Designing for phones

Service pages rearrange into a single column on a phone, with the navigation behind one menu button.

| Desktop | Phone |
|---|---|
| <img src="images/service-page-desktop.jpg" alt="Fee Building page on desktop" width="530"> | <img src="images/service-page-mobile.jpg" alt="Fee Building page on a phone" width="190"> |

The Our Projects page gives buyers and investors the company's work to judge for themselves.

![Projects page on desktop](images/projects-desktop.jpg)

## 3. Procurement and vendor management

I sourced one outsourced developer, managed their work and controlled the project budget. Responsibility was split this way:

| Me | Developer | Client sponsor |
|---|---|---|
| Discovery, requirements and scope | WordPress build | Priorities and decisions |
| Information architecture and UX | Theme, plugin and technical configuration | Review and feedback |
| Elementor content and layout edits | | Acceptance |
| Developer management, budget, schedule, handover | | |

I did not write the site's code.

## 4. Stakeholder management and implementation

The developer reported to me. I reviewed changes with the client and carried their feedback back into the build until they accepted the site.

I also made changes myself. My 43 Elementor revisions on 23 and 24 June 2024 rewrote headings and body text across 9 pages, removed a testimonial section from Build for Rent and removed seven buttons from About Us.

## 5. User acceptance testing, launch and handover

Acceptance came down to these points:

- The agreed pages are built and reachable from the navigation.
- Layouts follow the UX design on desktop and phone.
- Inquiry paths are in place.
- Client feedback is addressed.
- The client accepts the site and receives the handover.

For the four services, a useful check is to open each one from the menu and from its home-page card, then compare the page titles. A link can work and still send a buyer to the wrong service.

The client accepted the site, it launched in 2024, and I handed it over.

### Inquiry routing

The website only helps sell if an inquiry reaches the company. The main lead forms were ClickDimensions CRM forms embedded in the pages. The FAQ page had its own Elementor form, which required an email address and was set to send an email notification.

![FAQ inquiry form with name and email fields](images/inquiry-form-desktop.jpg)

*Inquiry form on the FAQ page*

[More screens](appendix.md) · [Back to overview](../README.md)
