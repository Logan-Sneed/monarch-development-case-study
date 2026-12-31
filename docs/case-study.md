# Monarch Development WordPress Implementation: Delivery Detail

[Back to overview](../README.md)

Monarch Development operates across four lines of business: building for sale, building for rent, fee building and land development. I managed the WordPress implementation over approximately 90 days in summer 2024. Seth Martin served as the project sponsor.

## 1. Requirements Analysis

I conducted stakeholder discovery and translated Monarch's business objectives into functional requirements, user stories and acceptance criteria. The table below connects each business requirement to its implementation and acceptance criteria.

| Client need | Implementation | Acceptance check |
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

I designed the customer journey to simplify service discovery, improve navigation and support lead generation.

- As a prospective client, I want to see what Monarch does so that I can pick the service that fits.
- As a phone visitor, I want one menu that reaches every section.
- As an interested buyer or investor, I want to send an inquiry so that the company can follow up.
- As a visitor, I want to see the company's work and people so that I can judge who I am dealing with.

## 2. Information Architecture and UX/UI Design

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

### Customer Journey & Lead Generation

Contact is in the main menu, and the service pages have their own Contact Us buttons, so a buyer can act from the page that interested them.

![A Contact Us button on a service page, above the Contact page it leads to](images/contact-path-desktop.jpg)

*Above: the Contact Us button on a service page. Below: the Contact page it opens.*

### Responsive UX/UI Design

Service pages rearrange into a single column on a phone, with the navigation behind one menu button.

| Desktop | Phone |
|---|---|
| <img src="images/service-page-desktop.jpg" alt="Fee Building page on desktop" width="530"> | <img src="images/service-page-mobile.jpg" alt="Fee Building page on a phone" width="190"> |

The Our Projects page gives buyers and investors the company's work to judge for themselves.

![Projects page on desktop](images/projects-desktop.jpg)

## 3. Contractor Management

I managed contractor procurement, schedule management and budget management for the project. I established clear roles and responsibilities across the project team.

| Me | Developer | Client sponsor |
|---|---|---|
| Discovery, requirements and scope | Engineering build of the WordPress site | Priorities and decisions |
| Information architecture and UX requirements | | Review and feedback |
| Plugin configuration and Elementor front-end editing | | Acceptance |
| Developer management, budget, schedule, handover | | |

## 4. Stakeholder Management and Website Implementation (WordPress)

The developer reported to me. I reviewed changes with the client and carried their feedback back into the build until they accepted the site.

I also configured the plugins and did hands-on front-end editing in Elementor. I rewrote headings and body text across nine pages, removed a testimonial section from Build for Rent and simplified About Us by removing seven buttons.

## 5. User Acceptance Testing, Launch and Handover

I managed client reviews and coordinated website acceptance and handover with Seth Martin in 2024. The following acceptance criteria document the project requirements.

- The agreed pages are built and reachable from the navigation.
- Layouts follow the UX design on desktop and phone.
- Inquiry paths are in place.
- Client feedback is addressed.
- The client accepts the site and receives the handover.

For the four services, a useful check is to open each one from the menu and from its home-page card, then compare the page titles. A link can work and still send a buyer to the wrong service.

The site launched in 2024, and I handed it over to the client.

### Lead Generation & CRM Forms

The website incorporated ClickDimensions forms across key service and contact pages. The FAQ page included an Elementor inquiry form configured to send email notifications.

![Contact page lead form with first name, last name, email, phone and message fields](images/contact-form-desktop.jpg)

*ClickDimensions lead capture form on the Contact Us page.*

*Evidence note: The requirements table, user stories and acceptance criteria were documented after the 2024 delivery. See the [website exhibits](appendix.md) for additional views.*

[More screens](appendix.md) · [Back to overview](../README.md)
