# Website Sitemap & Navigation Structure

Complete navigation reference for your personal portfolio website.

---

## 🗺️ Site Structure

```
Home (index.html)
│
├── #home (Hero Section)
│   ├── Name & Title
│   ├── Professional tagline
│   └── CTA Buttons
│       ├── Get in Touch → #contact
│       └── View My Work → #portfolio
│
├── #about (About Section)
│   ├── Professional background
│   └── Expertise Areas (4 cards)
│       ├── Program Evaluation & MEL
│       ├── Impact Investing
│       ├── Data for Social Good
│       └── Program Operations
│
├── #cv (CV Section)
│   ├── Download CV Button → PDF
│   ├── Education (2 degrees)
│   │   ├── MPP - Harris School
│   │   └── BA Economics - Delhi University
│   ├── Current Position
│   │   └── Senior Associate - Growth
│   └── Technical Skills (15+ skills)
│
├── #publications (Publications Section)
│   ├── Publication 1: Global Syndemic
│   │   └── External link: Warwick blog
│   ├── Publication 2: Reproductive Health Jharkhand
│   ├── Publication 3: Healthcare Payments
│   ├── Publication 4: Gender Equality Bhutan
│   │   └── External link: CGAP
│   └── Publication 5: Algorithmic Bias
│
├── #portfolio (Work Samples Section)
│   ├── ⭐ Project 1: Watson MEL System [NEW]
│   │   └── Download: measurement-learning-system.pdf
│   ├── Project 2: Reparations Poll
│   │   └── Download: work-samples.pdf
│   ├── Project 3: CRM Integration
│   │   └── Download: work-samples.pdf
│   ├── Project 4: Education Gains
│   │   └── Download: work-samples.pdf
│   ├── Project 5: Gig Workers
│   │   └── Download: work-samples.pdf
│   ├── Project 6: SME Impact
│   │   └── Download: work-samples.pdf
│   └── Project 7: BNPL Framework
│       └── Download: work-samples.pdf
│
├── #code (Code Projects Section)
│   ├── Python Project
│   │   └── External link: GitHub
│   ├── STATA Project
│   │   └── External link: GitHub
│   └── R Project
│       └── External link: GitHub
│
└── #contact (Contact Section)
    ├── Email: sanyasrivastava@uchicago.edu
    ├── Location: Chicago, IL
    ├── LinkedIn → External link
    └── GitHub → External link

Footer
├── Copyright notice
└── Social Links
    ├── LinkedIn
    ├── GitHub
    └── Email
```

---

## 🧭 Navigation Flow

### Primary Navigation (Navbar)

```
[Sanya Srivastava]  [Home] [About] [CV] [Publications] [Portfolio] [Code] [Contact]
     ↓ Logo          ↓      ↓       ↓         ↓            ↓         ↓        ↓
   Scroll to       Hero   About    CV       Pubs        Portfolio  Code   Contact
     top
```

### Mobile Navigation

```
[Sanya Srivastava]                                              [☰]
                                                                 ↓
                                                    ┌────────────────────┐
                                                    │ Home               │
                                                    │ About              │
                                                    │ CV                 │
                                                    │ Publications       │
                                                    │ Portfolio          │
                                                    │ Code               │
                                                    │ Contact            │
                                                    └────────────────────┘
```

---

## 📍 Section Details

### 1. Home (Hero) Section

**URL**: `index.html#home`  
**Anchor**: `#home`  
**Content**:
- Name: Sanya Srivastava
- Tagline: Public Policy | Program Evaluation & MEL | Impact Investing | Data for Social Good
- CTA 1: "Get in Touch" → #contact
- CTA 2: "View My Work" → #portfolio

**Visual**: Purple-blue gradient background

---

### 2. About Section

**URL**: `index.html#about`  
**Anchor**: `#about`  
**Content**:
- Professional background (4 paragraphs)
- Expertise areas (4 cards):
  1. Program Evaluation & MEL
  2. Impact Investing
  3. Data for Social Good
  4. Program Operations

**Visual**: White background, blue icon cards

---

### 3. CV Section

**URL**: `index.html#cv`  
**Anchor**: `#cv`  
**Content**:
- Download button → `assets/Sanya.Srivastava__Resume.pdf`
- Education:
  - Master's in Public Policy (MPP) - UChicago Harris (2024)
  - BA Economics - Delhi University (2018)
- Current Position:
  - Senior Associate - Growth
  - Climate Innovation Organization (July 2024-Present)
- Technical Skills (15+):
  R, Python, STATA, SQL, Tableau, PowerBI, QGIS, GitHub, Salesforce, HubSpot, Asana, Wrike, Qualtrics, Claude, ChatGPT

**Visual**: Light gray background, blue left-bordered cards

---

### 4. Publications Section

**URL**: `index.html#publications`  
**Anchor**: `#publications`  
**Content**: 5 publications

| # | Title | Publication | Link |
|---|-------|-------------|------|
| 1 | The Global 'Syndemic' | Warwick (2021) | [External](https://blogs.warwick.ac.uk/po901/entry/the_global_syndemic/) |
| 2 | Reproductive Health Jharkhand | Sciences Po (2021) | Internal PDF |
| 3 | Healthcare Payments | Sciences Po (2021) | Internal PDF |
| 4 | Gender Equality Bhutan | CGAP (2021) | [External](https://www.cgapsouthasia.org/post/moving-towards-gender-equality-in-bhutanese-national-politics) |
| 5 | Algorithmic Bias | Medium (2022) | Internal PDF |

**Visual**: White background, blue top-bordered cards, purple tags

---

### 5. Portfolio (Work Samples) Section ⭐

**URL**: `index.html#portfolio`  
**Anchor**: `#portfolio`  
**Content**: 7 work samples (all client-anonymized)

| # | Project | Client (Anonymized) | PDF Link |
|---|---------|---------------------|----------|
| 1 | **Watson MEL System** ⭐ | Social Impact Venture | measurement-learning-system.pdf |
| 2 | Reparations Poll | Policy Research (CA) | work-samples.pdf |
| 3 | CRM Integration | Operational Strategy | work-samples.pdf |
| 4 | Education Gains | Education (Zambia) | work-samples.pdf |
| 5 | Gig Workers | Financial Inclusion | work-samples.pdf |
| 6 | SME Impact | Impact Measurement (MX) | work-samples.pdf |
| 7 | BNPL Framework | MEL Framework | work-samples.pdf |

**Visual**: Light gray background, blue left-bordered cards

**NEW**: Watson Institute project is first card with distinctive styling

---

### 6. Code Section

**URL**: `index.html#code`  
**Anchor**: `#code`  
**Content**: 3 code projects

| # | Project | Technology | Link |
|---|---------|-----------|------|
| 1 | Web Scraping | Python + Selenium | [GitHub](https://github.com/sanyaasrivastava/Sample-Codes2/tree/main) |
| 2 | Impact Evaluation | STATA + Probit | [GitHub](https://github.com/sanyaasrivastava/Sample-Codes2/tree/main) |
| 3 | Geospatial Viz | R + ggplot2 | [GitHub](https://github.com/sanyaasrivastava/Sample-Codes2/tree/main) |

**Visual**: White background, purple top-bordered cards

---

### 7. Contact Section

**URL**: `index.html#contact`  
**Anchor**: `#contact`  
**Content**: 4 contact methods

| Icon | Type | Details | Link Type |
|------|------|---------|-----------|
| 📧 | Email | sanyasrivastava@uchicago.edu | mailto: |
| 📍 | Location | Chicago, IL, USA | Text only |
| 💼 | LinkedIn | Profile link | External |
| 💻 | GitHub | Repository link | External |

**Visual**: Light gray background, white cards with blue icons

---

## 🔗 External Links

### Social Media
- **LinkedIn**: https://www.linkedin.com/in/sanya-srivastava-106484128/
- **GitHub**: https://github.com/sanyaasrivastava/Sample-Codes2/tree/main

### Publication Links
- **Global Syndemic**: https://blogs.warwick.ac.uk/po901/entry/the_global_syndemic/
- **Gender Equality Bhutan**: https://www.cgapsouthasia.org/post/moving-towards-gender-equality-in-bhutanese-national-politics

---

## 📄 Downloadable Files

### PDFs (assets/ folder)

1. **Sanya.Srivastava__Resume.pdf**
   - Linked from: CV section download button
   - Content: Full resume/CV

2. **work-samples.pdf**
   - Linked from: Portfolio cards 2-7
   - Content: Complete portfolio document with all work samples

3. **measurement-learning-system.pdf** ⭐ NEW
   - Linked from: Portfolio card 1 (Watson Institute)
   - Content: MEL system case study

---

## 🎯 User Journeys

### Journey 1: Recruiter/Hiring Manager
```
Landing → Hero
       → Scroll to Portfolio (view Watson MEL project)
       → Check CV section
       → Download resume PDF
       → View LinkedIn profile
```

### Journey 2: Peer Professional
```
Landing → Hero
       → Read About section
       → Browse Publications (read articles)
       → Explore Portfolio (detailed case studies)
       → Check Code projects on GitHub
       → Connect on LinkedIn
```

### Journey 3: Potential Collaborator
```
Landing → Hero
       → Portfolio section (review work samples)
       → Publications (assess research)
       → Contact section (send email)
```

### Journey 4: Mobile User
```
Landing → Hero
       → Hamburger menu → Portfolio
       → Watson MEL card → Download PDF
       → Menu → Contact → Email/LinkedIn
```

---

## 🎪 Interactive Elements

### Smooth Scroll Links
All internal navigation uses smooth scrolling:
- Navbar links → Sections
- Hero CTAs → Contact/Portfolio
- Logo → Top of page
- Scroll-to-top button → Top

### External Links
All external links open in new tabs:
- Social media profiles
- Publication articles
- GitHub repositories

### Download Links
PDFs download directly:
- CV download button
- Portfolio "View Full Case Study" buttons

---

## 📱 Mobile Menu Structure

```
Hamburger Icon (☰) → Toggles menu

Menu Open:
┌────────────────┐
│ Home           │ → #home
│ About          │ → #about
│ CV             │ → #cv
│ Publications   │ → #publications
│ Portfolio      │ → #portfolio
│ Code           │ → #code
│ Contact        │ → #contact
└────────────────┘

Auto-closes after selection
```

---

## 🔄 Scroll Behavior

### Active Section Highlighting
As user scrolls, navbar highlights current section:
```
Top of page     → Home active
About visible   → About active
CV visible      → CV active
... etc.
```

### Scroll-to-Top Button
```
Scroll < 300px   → Button hidden
Scroll > 300px   → Button appears (bottom-right)
Click button     → Smooth scroll to top
```

---

## 📊 Content Counts

- **Total Sections**: 7
- **Publications**: 5
- **Work Samples**: 7 (1 NEW)
- **Code Projects**: 3
- **Expertise Areas**: 4
- **Contact Methods**: 4
- **Social Links**: 2
- **External Links**: 5
- **Downloadable PDFs**: 3

---

## 🗺️ Quick Reference

### Internal Navigation
```
#home          → Hero section
#about         → About section
#cv            → CV section
#publications  → Publications section
#portfolio     → Work samples section
#code          → Code projects section
#contact       → Contact section
```

### Key CTAs
```
Get in Touch       → #contact
View My Work       → #portfolio
Download Full CV   → PDF download
View on GitHub     → External link
Read Article       → External link
View Case Study    → PDF download
```

---

**Navigation Status**: ✅ Complete  
**Total Pages**: 1 (Single-page application)  
**Internal Sections**: 7  
**External Links**: 7  
**Download Links**: 3  

🧭 **Easy to navigate, impossible to get lost!**
