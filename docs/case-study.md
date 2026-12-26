# Delivery case study

[Back to overview](../README.md)

## The business problem

Monarch Development had no website. It needed to explain four lines of business (building for sale, building for rent, fee building and land development), show its work and give prospective clients a clear way to reach the company.

## User journey

```mermaid
flowchart TB
    A[Discover Monarch] --> B[Home page:<br>what the company does]
    B --> C[Choose a service card]
    C --> D[Read the service page]
    D --> E[Open Contact]
    E --> F[Embedded CRM form]
    D --> G[FAQ page]
    G --> I[Email inquiry form]
```

## User stories

The following stories describe how visitors move through the site.

- As a prospective client, I want to see what Monarch does so that I can pick the service that fits.
- As a phone visitor, I want one menu that reaches every section so that I do not have to hunt.
- As an interested buyer or investor, I want to send an inquiry so that the company can follow up.
- As a visitor, I want to see the company's work and people so that I can judge who I am dealing with.

## Requirements to acceptance

| Client need | Implementation | Acceptance criterion |
|---|---|---|
| Explain the four services | Service cards on the home page and a page per service | Each service is reachable from its card and the menu |
| Find information easily | Grouped menu with Services and Resources | Every section is reachable on desktop and phone |
| Show work and people | Our Projects and About Us pages | Both are in the menu |
| Capture inquiries | Embedded CRM forms, FAQ inquiry form, Contact Us tab | A visitor can reach a form from the main pages |
| Locate the company | Map on the Contact page | The map appears with the contact path |
| Publish articles | Blog listing with search | Posts are listed and searchable |
| Work across devices | Responsive layouts and per-device settings | Menu, cards and criteria boxes rearrange for a phone |
| Basic search visibility | Internal links between services and projects | Related pages link to each other |
| Run the site after handoff | Standard WordPress and Elementor, no custom theme or plugin | An editor can update page content in Elementor |

## Definition of done

- The agreed pages are built and reachable from the navigation.
- Layouts and service cards follow the UX design on desktop and phone.
- Inquiry paths are in place.
- Client feedback is addressed.
- The client accepts the site and receives the handoff.

## UX walkthrough

### Navigation

The five top-level choices are Home, Services, Our Projects, Resources and Contact. Services groups the four business lines. Resources collects About Us, FAQs, Blog and Work With Us. Our Projects gives visitors a direct route to examples of the company’s work. On a phone, the full-screen menu keeps each service under its parent heading.

### Service cards

One card per line of business, each with a short description and the same Read More action, so a visitor can compare services and pick one. The cards sit side by side on desktop and stack on phones.

### Reusable layout pattern

The Land Development page uses five icon boxes for site, type, phases, amenities and markets. On a phone, each label stays with its value as the row becomes a single column. This layout repeats a visual pattern. Editors update each copy separately.

| Desktop | Phone |
|---|---|
| <img src="images/criteria-boxes-desktop.jpg" alt="Land buying criteria in five icon boxes" width="530"> | <img src="images/criteria-boxes-mobile.jpg" alt="The same criteria stacked in one column" width="190"> |

### Team cards

I designed the team cards to show a name, role and professional profile link. Two of the eight profiles used portraits. The other six used silhouettes.

![Two team cards on the About Us page](images/team-cards-desktop.jpg)

### Projects and contact

The Projects page pairs photography with short copy. The Contact page opens with an invitation to discuss partnerships.

![Projects page on desktop](images/projects-desktop.jpg)

Visitors reach the Contact page from the menu, the Contact Us tab at the edge of the desktop screen and Contact Us buttons on service pages.

![Above, a Contact Us button on a service page. Below, the Contact page it leads to](images/contact-path-desktop.jpg)

*Above: a Contact Us button on a service page. Below: the Contact page it leads to.*

### Service pages

On the Fee Building page, the photo and headline come first. The desktop layout puts the service heading beside the explanation. The phone layout puts the heading above the copy.

| Desktop | Phone |
|---|---|
| <img src="images/service-page-desktop.jpg" alt="Fee Building page on desktop" width="530"> | <img src="images/service-page-mobile.jpg" alt="Fee Building page on a phone" width="190"> |

### Inquiry form

The FAQ form requires an email address and makes the name optional. Elementor Pro validates the entry and handles the notification.

![Inquiry form with name and email fields](images/inquiry-form-desktop.jpg)

## Delivery and handoff

```mermaid
flowchart TB
    A[Client discovery] --> B[Requirements<br>and scope]
    B --> C[UX design]
    C --> D[Build and<br>front-end editing]
    D --> R[Client feedback]
    R -->|changes| D
    R --> E[Definition of done]
    E --> F[Acceptance<br>and launch]
    F --> G[Closeout<br>and handoff]
```

I managed delivery and directed the implementation. I designed the navigation and service cards, edited the pages in Elementor and reviewed changes with the client. The contracted developer supported the WordPress build and technical configuration. For example, I needed to make four services easy to find. I paired each service in the menu with a home-page card. The acceptance check is to open both links and compare the page titles. A working link can still take a prospective client to the wrong service.

For routine maintenance, start with the [component inventory](architecture.md#reusable-components-and-responsive-design). A navigation change belongs in the shared header. A wording change to the Contact Us section requires checking 14 separate copies.

## Technical verification

The final browser check covered 20 pages and three posts at four widths. All 92 loads returned HTTP 200. Each viewport matched its target width. The browser recorded no horizontal scrolling, content wider than the viewport, broken visible images, console errors or page errors.

| Width | Successful loads | Fewest visible navigation links on any page |
|---|---|---|
| 390 px | 23 of 23 | 7 |
| 820 px | 23 of 23 | 5 |
| 1024 px | 23 of 23 | 5 |
| 1440 px | 23 of 23 | 5 |

- **Navigation and links.** The browser checks exercised the phone and tablet menus and inspected the desktop links. All 24 internal destinations checked returned HTTP 200.
- **Card layouts.** At 820 and 1024 px, all three visible Blog titles fit within their heading boxes. At both widths on Build for Sale and Our Projects, the contact text and the following content stayed inside the viewport without overlapping.
- **FAQ validation.** At each width, the form rejected empty input and an invalid email address. These checks ran in the browser without submitting the form. In a separate earlier test, the local server accepted valid entries with outgoing mail suppressed.
