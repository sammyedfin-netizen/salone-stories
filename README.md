<p align="center">
  <img src="assets/logo.svg" alt="Salone Stories logo" width="140">
</p>

<h1 align="center">Salone Stories</h1>

<p align="center">
  <em>Discover Sierra Leone, One Story at a Time.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/No_JavaScript-0E3B2E?style=for-the-badge" alt="No JavaScript">
  <img src="https://img.shields.io/badge/Responsive-C9A227?style=for-the-badge" alt="Responsive">
  <img src="https://img.shields.io/badge/20_Unique_Images-0E3B2E?style=for-the-badge" alt="20 Unique Images">
</p>

---

## About the Site

**Salone Stories** is a five-page static destination discovery guide for Sierra Leone, built strictly with **semantic HTML5 and pure CSS3** — no JavaScript, no frameworks, and no external font dependencies.

Each page pairs editorial Sierra Leone photography with concise, respectful context and routes visitors directly to the **Sierra Leone Ministry of Tourism and Cultural Affairs** (`tourism.gov.sl`) to verify current details.

---

## Problem Statement & Solution

### Background

Sierra Leone offers coastal, island, wildlife and heritage experiences. The Ministry of Tourism and Cultural Affairs organizes public destination information across separate categories such as beaches, islands, and nature and wildlife. That separation creates an opportunity for a student design concept that helps a visitor begin with an interest and then move to authoritative destination information.

### Problem

A person beginning to plan a visit may need to search across multiple sources to find places that match their interests and understand where to confirm current details. The project addresses the discovery and orientation step. It does not claim that all information is unavailable, nor does it make a measured claim about visitor behavior.

### Solution

Design a responsive destination guide with five required views: Home introduces the concept; About explains its purpose and limits; Services explains discovery and planning support; Explore is the major feature with searchable, filterable destination cards; Contact lets visitors suggest information. Each card gives a short introduction and links to an official source. There is no booking, payment or safety guarantee.

### Project Goals

1. Help a first-time visitor understand the guide from the Home page.
2. Let a visitor find destinations by name or interest category.
3. Give each destination a useful starting summary and a clear route to official details.
4. Encourage respectful, informed planning without presenting unverified logistics as fact.

---

## User Persona Hypothesis

> The persona below is a fictional design hypothesis. It is not presented as a result of interviews.

| Attribute | Details |
| :--- | :--- |
| **Name and context** | Kadiatu, a fictional Freetown-based university student who wants to discover places around Sierra Leone with friends. |
| **Goal** | Find a destination that matches her group's interests and understand what to verify before making plans. |
| **Needs** | Browse by interest; get concise sense of each place; see credible source links and simple next step. |
| **Frustrations to investigate** | Destination information may be spread out, and dates/access/logistics may not be obvious. |
| **Digital context** | Likely uses a phone first. Validate device, connectivity and reading preferences during interviews. |
| **Design response** | Mobile-first cards, simple interest filters, short summaries and official-source links. |


## Pages & Features

| Page | File | What It Includes |
| :--- | :--- | :--- |
| **Home** | `index.html` | Hero banner, River No. 2 editorial split feature, 3 highlight cards (Tokeh Beach, Bunce Island, Tacugama), Travel With Care principles, 3-step How It Works flow, and summary stats strip |
| **About** | `about.html` | Hero banner, story/opportunity split feature with Makeni sunset photo, 3 focus areas (Coast, Nature, Heritage), 4 design principles, National Museum paired guiding-principle band, limitations & honesty note, and fictional persona card |
| **Services** | `services.html` | Hero banner, 3 numbered service cards (`01 FIND`, `02 UNDERSTAND`, `03 TRAVEL WITH CARE`), Outamba-Kilimi editorial band, and Goderich wharf paired verification callout |
| **Explore** | `explore.html` | Hero banner, visual search preview input, CSS-only category filter (`All`, `Beaches`, `Islands`, `Nature & Wildlife`), and 6 unique destination cards with official Ministry links |
| **Contact** | `contact.html` | Hero banner, Freetown market visual, contact/privacy guidance boxes, labelled demo suggestion form, and static confirmation box (no backend or data collection) |

---

## Destinations & Official Sources

| Destination | Category Class | Filter Group | Official Source |
| :--- | :--- | :--- | :--- |
| **Tokeh Beach** | `.beaches` | Beaches | https://tourism.gov.sl/beaches/ |
| **Lumley Beach** | `.beaches` | Beaches | https://tourism.gov.sl/beaches/ |
| **Bunce Island** | `.islands` | Islands | https://tourism.gov.sl/islands/ |
| **Banana Islands** | `.islands` | Islands | https://tourism.gov.sl/islands/ |
| **Tiwai Island** | `.islands` | Islands | https://tourism.gov.sl/islands/ |
| **Tacugama Chimpanzee Sanctuary** | `.wildlife` | Nature & Wildlife | https://tourism.gov.sl/nature-and-wildlife/ |

---

## Live Screenshots

### 1. Home — `index.html`

![Salone Stories Home Page](screenshots/01-home.png)

*Hero banner, River No. 2 editorial split feature, featured highlight cards (Tokeh Beach, Bunce Island, Tacugama), Travel With Care principles, 3-step How It Works flow, and summary stats strip.*

### 2. About — `about.html`

![Salone Stories About Page](screenshots/02-about.png)

*Purpose and background paired with a Makeni sunset photo, 3 focus areas (Coast, Nature, Heritage), 4 design principles, Travel With Care paired with the National Museum photo, limitations & honesty note, and fictional persona hypothesis.*

### 3. Services — `services.html`

![Salone Stories Services Page](screenshots/03-services.png)

*Numbered discovery cards (01 FIND, 02 UNDERSTAND, 03 TRAVEL WITH CARE), Outamba-Kilimi National Park editorial band, and Goderich wharf paired verification callout.*

### 4. Explore — `explore.html`

![Salone Stories Explore Page](screenshots/04-explore.png)

*Search preview bar, CSS-only category filter pills (All, Beaches, Islands, Nature & Wildlife), and all 6 unique destination cards linking directly to official Ministry pages.*

### 5. Contact — `contact.html`

![Salone Stories Contact Page](screenshots/05-contact.png)

*Freetown market visual paired with contact/privacy guidance boxes, labelled demo suggestion form, and static confirmation note.*

---

## File Structure

```text
salone-stories/
├── index.html            # Home page
├── about.html            # Purpose, principles, limits & honesty note
├── services.html         # Discovery & planning support overview
├── explore.html          # Filterable destination directory (main feature)
├── contact.html          # Suggestion guidance & static demo form
├── README.md             # Site documentation
├── screenshots/
│   ├── 01-home.jpg
│   ├── 02-about.jpg
│   ├── 03-services.jpg
│   ├── 04-explore.jpg
│   └── 05-contact.jpg
├── assets/
│   ├── logo.svg          # Brand logo (header, footer, favicon & README)
│   └── images/           # Local folder for downloaded site photography
└── css/
    ├── shared.css        # Global tokens, header, hero, split-feature, cards, footer & print styles
    ├── index.css         # Home-specific layout & stats strip
    ├── about.css         # About-specific sections & persona card
    ├── services.css      # Services grid & planning note box
    ├── explore.css       # CSS-only radio/:checked filter rules & card grid
    └── contact.css       # Two-column guidance, photo & form styling
```

---

 
---

## How the CSS-Only Interactivity Works

- **Mobile Navigation (`shared.css`):** A hidden `<input type="checkbox" id="nav-toggle">` opens the vertical nav list using `.nav-toggle:checked ~ .site-nav { display: block; }`.
- **Category Filtering (`explore.css`):** Hidden radio inputs (`#filter-all`, `#filter-beaches`, `#filter-islands`, `#filter-wildlife`) control the visible cards via `#filter-<name>:checked ~ .cards .card:not(.<name>) { display: none; }`.
- **Honesty Note:** The search box on `explore.html` is a visual preview only. Live text search is not implemented because the site uses HTML and CSS only with zero JavaScript.

---

## Image Credits (20 Unique Sierra Leone Images — Zero Duplicates)

| # | Placement | Creator | URL |
| :--- | :--- | :--- | :--- |
| 1 | Home Hero (`index.html`) | Erik Cleves Kristensen | https://upload.wikimedia.org/wikipedia/commons/8/8d/Beach_in_Freetown,_Sierra_Leone_(14176784751).jpg |
| 2 | About Hero (`about.html`) | Annabel Symington | https://upload.wikimedia.org/wikipedia/commons/c/c9/Flickr_-_stringer_bel_-_River_No._2_Village_Beach,_Sierra_Leone_(3).jpg |
| 3 | Services Hero (`services.html`) | Ghassan Mroue | https://upload.wikimedia.org/wikipedia/commons/c/c6/Zegenvisserij_in_Freetown,_Sierra_Leone,_-2_oktober_2010_a.jpg |
| 4 | Explore Hero (`explore.html`) | Christian Trede | https://upload.wikimedia.org/wikipedia/commons/c/ce/River_No._2_Beach_(Sierra_Leone).jpg |
| 5 | Contact Hero (`contact.html`) | Christian Trede | https://upload.wikimedia.org/wikipedia/commons/0/00/Cotton_Tree_(Sierra_Leone).jpg |
| 6 | Home Highlight — Tokeh Beach (`index.html`) | Hodroj Houssein | https://upload.wikimedia.org/wikipedia/commons/9/9d/Hodroj_Houssein-Tokey_Beach_(IMG_2218).jpg |
| 7 | Home Highlight — Bunce Island (`index.html`) | Public domain (c. 1727) | https://upload.wikimedia.org/wikipedia/commons/5/57/Bunce_Island_north-west.JPG |
| 8 | Home Highlight — Tacugama (`index.html`) | Christian Trede | https://upload.wikimedia.org/wikipedia/commons/8/82/Tacugama_(Sierra_Leone).jpg |
| 9 | Home Editorial — River No. 2 Canoe (`index.html`) | Hussein Kefel | https://upload.wikimedia.org/wikipedia/commons/4/42/A_Canoe_At_The_River_Number_2_-_Sierra_Leone.JPG |
| 10 | About Editorial — Makeni Sunset (`about.html`) | Red Morley Hewitt (Unsplash/CC0) | https://upload.wikimedia.org/wikipedia/commons/8/8c/Sunset_over_Makeni,_Sierra_Leone_(Unsplash).jpg |
| 11 | About Editorial — National Museum (`about.html`) | Mapillary (CC BY-SA 4.0) | https://upload.wikimedia.org/wikipedia/commons/4/4a/National_Museum_of_Sierra_Leone_at_Cotton_tree_in_Freetown_-_Mapillary_(Yp2BPDsT7TyNtrN6lZ4z9Q).jpg |
| 12 | Services Editorial — Outamba-Kilimi (`services.html`) | Leasmhar | https://upload.wikimedia.org/wikipedia/commons/8/8b/Outamba_Kilimi_Park_Sierra_Leone.JPG |
| 13 | Services Editorial — Goderich Wharf (`services.html`) | ODC-SIERRA-LEONE (CC0) | https://upload.wikimedia.org/wikipedia/commons/9/94/Fishing_boats_at_Goderich_wharf_Sierra_Leone.jpg |
| 14 | Contact Editorial — Freetown Market (`contact.html`) | John Sesay07 | https://upload.wikimedia.org/wikipedia/commons/7/7a/This_is_a_unique_picture_of_busy_market_in_Freetown_Sierra_Leone.jpg |
| 15 | Explore Card — Tokeh Beach (`explore.html`) | Lars Bessel | https://upload.wikimedia.org/wikipedia/commons/5/52/Tokeh_Beach.jpg |
| 16 | Explore Card — Lumley Beach (`explore.html`) | Hussein Kefel | https://upload.wikimedia.org/wikipedia/commons/c/cd/Lumley_Beach_Freetown.JPG |
| 17 | Explore Card — Bunce Island (`explore.html`) | Pierre Chrzanowski | https://upload.wikimedia.org/wikipedia/commons/3/38/Bunce_Island_Fortress_Wall_03.jpg |
| 18 | Explore Card — Banana Islands (`explore.html`) | Christian Trede | https://upload.wikimedia.org/wikipedia/commons/f/f7/Banana_Islands_(Sierra_Leone).jpg |
| 19 | Explore Card — Tiwai Island (`explore.html`) | Dorothy Voorhees | https://upload.wikimedia.org/wikipedia/commons/5/5e/Tiwa_Island_-_flickr.jpg |
| 20 | Explore Card — Tacugama (`explore.html`) | Jeremy Weate | https://upload.wikimedia.org/wikipedia/commons/a/a3/Chimpas_at_Tacugama_Sanctuary,_near_Freetown.jpg |

---

<p align="center">
  Built with HTML + CSS only • Salone Stories © 2026
</p>
