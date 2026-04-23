# CLAUDE.md — Town of White Springs, FL WordPress Site
## Build Instructions for Claude Code + Claudeus WP MCP

---

## YOUR MISSION

Build a **complete, production-ready municipal WordPress website** for the **Town of White Springs, Florida** — a historic river town of ~740 residents on the Suwannee River in Hamilton County, FL. This site will serve as the official government website for the town, replacing their outdated CivicPlus-hosted platform.

Your job is to execute this build end-to-end using the **Claudeus WP MCP** connection (`white-springs` site alias). Do not ask clarifying questions unless you hit a hard blocker. Read this entire document before writing a single line of code or making any WordPress calls.

---

## ABOUT THE TOWN

- **Official Name:** Town of White Springs, Florida
- **Address:** PO Drawer D, 10363 Bridge Street, White Springs, FL 32096
- **Phone:** (386) 397-2310
- **Fax:** (386) 397-1542
- **Population:** ~740 (2020 Census)
- **County:** Hamilton County, Florida
- **Location:** North Florida, on the Suwannee River
- **Known For:** Annual Florida Folk Festival (one of the oldest continuous folk festivals in the US, first held 1953), Stephen Foster Folk Culture Center State Park, historic Victorian architecture, Suwannee River recreation, Florida National Scenic Trail
- **Site URL:** whitesprings.org (current — use your local/staging URL during build)

**Town Personality:** Small, historic, proud. The town has Victorian charm, a deep connection to folk music and the Suwannee River, and a tight-knit community. The website should feel dignified, accessible, and genuinely useful to residents — not corporate or generic.

---

## PHASE 0: INITIAL SETUP

### 0.1 — Confirm MCP Connection

Before anything else, test the connection:
```
List the most recent posts on white-springs
```

If you get a response (even "no posts"), the MCP is live. If it fails, stop and report the error message — do not proceed.

### 0.2 — Install Theme

Install and activate **GeneratePress** (free from wordpress.org):
- Use the MCP to install the theme: search for `generatepress` in WordPress themes
- Activate it

### 0.3 — Install Required Plugins

Install and activate all of the following via the MCP or by instructing the user to install them if the MCP plugin installation hits limits:

| Plugin Slug | Purpose |
|-------------|---------|
| `generateblocks` | Block-based page building |
| `the-events-calendar` | Events management |
| `wpforms-lite` | Contact forms |
| `wordpress-seo` (Yoast) | SEO |
| `wp-super-cache` | Performance |
| `classic-editor` | Compatibility fallback |

### 0.4 — Configure Basic Site Settings

Set the following via the WordPress Settings API through MCP:
- **Site Title:** Town of White Springs, Florida
- **Tagline:** On the Suwannee River — Hamilton County, Florida
- **Timezone:** America/New_York
- **Date Format:** F j, Y
- **Permalink Structure:** `/%postname%/`
- **Discussion:** Disable comments globally (government site)

---

## PHASE 1: DESIGN SYSTEM

### Color Palette (CSS Custom Properties)

Apply these globally via the GeneratePress Customizer or custom CSS:

```css
:root {
  /* Primary — Deep Suwannee Green */
  --color-primary: #1A3D2B;
  --color-primary-light: #2D5E42;
  --color-primary-dark: #0F2418;

  /* Secondary — River Blue */
  --color-secondary: #2B6CB0;
  --color-secondary-light: #3B82C4;

  /* Accent — Warm Gold (folk festival warmth) */
  --color-accent: #C8892A;
  --color-accent-light: #E8A94A;

  /* Neutrals */
  --color-bg: #FAFAF8;
  --color-bg-warm: #F5F0E8;
  --color-surface: #FFFFFF;
  --color-border: #E2DDD6;
  --color-text: #1A1A18;
  --color-text-muted: #6B6558;
  --color-text-light: #9B9288;

  /* Utility */
  --color-success: #2E7D32;
  --color-warning: #F59E0B;
  --color-error: #DC2626;

  /* Shadows */
  --shadow-sm: 0 1px 3px rgba(26, 61, 43, 0.08);
  --shadow-md: 0 4px 12px rgba(26, 61, 43, 0.12);
  --shadow-lg: 0 8px 24px rgba(26, 61, 43, 0.16);
}
```

### Typography

Apply via GeneratePress Typography settings or custom CSS:

```css
/* Display / Headlines */
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Source+Sans+3:wght@300;400;500;600&family=Source+Serif+4:ital,wght@0,400;1,400&display=swap');

body {
  font-family: 'Source Sans 3', sans-serif;
  font-size: 16px;
  line-height: 1.65;
  color: var(--color-text);
  background: var(--color-bg);
}

h1, h2, h3 {
  font-family: 'Playfair Display', serif;
  line-height: 1.2;
  font-weight: 600;
  color: var(--color-primary);
}

h4, h5, h6, .nav-link, .label {
  font-family: 'Source Sans 3', sans-serif;
  font-weight: 600;
  letter-spacing: 0.02em;
}

blockquote, .pull-quote {
  font-family: 'Source Serif 4', serif;
  font-style: italic;
}
```

### Global CSS to Apply

Add this to the WordPress Customizer → Additional CSS or through a child theme:

```css
/* ===== HEADER ===== */
.site-header {
  background: var(--color-primary);
  border-bottom: 3px solid var(--color-accent);
  padding: 0;
}

.site-branding {
  padding: 16px 0;
}

.site-title a {
  font-family: 'Playfair Display', serif;
  font-size: 1.5rem;
  color: #FFFFFF !important;
  text-decoration: none;
  font-weight: 700;
}

.site-description {
  color: rgba(255,255,255,0.7);
  font-size: 0.8rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

/* Navigation */
.main-navigation a {
  color: rgba(255,255,255,0.9) !important;
  font-size: 0.875rem;
  font-weight: 500;
  letter-spacing: 0.03em;
  text-transform: uppercase;
  padding: 20px 14px !important;
}

.main-navigation a:hover {
  color: var(--color-accent) !important;
}

/* ===== UTILITY BAR ===== */
.utility-bar {
  background: var(--color-primary-dark);
  padding: 8px 0;
  font-size: 0.8rem;
}

.utility-bar a {
  color: rgba(255,255,255,0.7);
  text-decoration: none;
  margin: 0 12px;
}

.utility-bar a:hover {
  color: var(--color-accent);
}

/* ===== BUTTONS ===== */
.btn-primary {
  background: var(--color-primary);
  color: #FFFFFF;
  padding: 12px 28px;
  border-radius: 4px;
  font-weight: 600;
  font-size: 0.9rem;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  border: none;
  cursor: pointer;
  transition: all 0.2s ease;
  display: inline-block;
  text-decoration: none;
}

.btn-primary:hover {
  background: var(--color-primary-light);
  color: #FFFFFF;
  transform: translateY(-1px);
  box-shadow: var(--shadow-md);
}

.btn-accent {
  background: var(--color-accent);
  color: #FFFFFF;
}

.btn-accent:hover {
  background: var(--color-accent-light);
}

.btn-outline {
  background: transparent;
  color: var(--color-primary);
  border: 2px solid var(--color-primary);
  padding: 10px 26px;
}

.btn-outline:hover {
  background: var(--color-primary);
  color: #FFFFFF;
}

/* ===== CARDS ===== */
.card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: 6px;
  box-shadow: var(--shadow-sm);
  transition: box-shadow 0.2s ease, transform 0.2s ease;
  overflow: hidden;
}

.card:hover {
  box-shadow: var(--shadow-md);
  transform: translateY(-2px);
}

.card-header {
  background: var(--color-primary);
  color: #FFFFFF;
  padding: 16px 20px;
  font-family: 'Playfair Display', serif;
  font-size: 1.1rem;
}

/* ===== QUICK LINKS GRID ===== */
.quick-links-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
  padding: 40px 0;
}

.quick-link-item {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-top: 3px solid var(--color-accent);
  border-radius: 4px;
  padding: 24px 16px;
  text-align: center;
  text-decoration: none;
  color: var(--color-text);
  transition: all 0.2s ease;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}

.quick-link-item:hover {
  border-top-color: var(--color-primary);
  transform: translateY(-3px);
  box-shadow: var(--shadow-md);
}

.quick-link-item .icon {
  font-size: 2rem;
  display: block;
}

.quick-link-item .label {
  font-size: 0.85rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--color-primary);
}

/* ===== HERO / PAGE BANNER ===== */
.page-banner {
  background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-primary-light) 100%);
  padding: 60px 0 50px;
  position: relative;
  overflow: hidden;
}

.page-banner::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23ffffff' fill-opacity='0.03'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
  opacity: 0.5;
}

.page-banner h1 {
  color: #FFFFFF;
  font-size: 2.5rem;
  margin: 0 0 8px;
  position: relative;
}

.page-banner .breadcrumb {
  color: rgba(255,255,255,0.65);
  font-size: 0.85rem;
  position: relative;
}

/* ===== ANNOUNCEMENTS TICKER ===== */
.announcements-bar {
  background: var(--color-accent);
  color: #FFFFFF;
  padding: 10px 0;
  font-size: 0.875rem;
  font-weight: 600;
}

/* ===== FOOTER ===== */
.site-footer {
  background: var(--color-primary-dark);
  color: rgba(255,255,255,0.75);
  padding: 50px 0 24px;
  border-top: 4px solid var(--color-accent);
}

.footer-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  gap: 40px;
  margin-bottom: 40px;
}

.footer-heading {
  font-family: 'Playfair Display', serif;
  color: #FFFFFF;
  font-size: 1rem;
  margin-bottom: 16px;
  padding-bottom: 8px;
  border-bottom: 1px solid rgba(255,255,255,0.1);
}

.footer-links a {
  color: rgba(255,255,255,0.65);
  text-decoration: none;
  display: block;
  margin-bottom: 8px;
  font-size: 0.875rem;
  transition: color 0.2s;
}

.footer-links a:hover {
  color: var(--color-accent);
}

.footer-bottom {
  border-top: 1px solid rgba(255,255,255,0.1);
  padding-top: 20px;
  font-size: 0.8rem;
  color: rgba(255,255,255,0.45);
  text-align: center;
}

/* ===== RESPONSIVE ===== */
@media (max-width: 768px) {
  .quick-links-grid { grid-template-columns: repeat(2, 1fr); }
  .footer-grid { grid-template-columns: 1fr; gap: 24px; }
  .page-banner h1 { font-size: 1.8rem; }
}

@media (max-width: 480px) {
  .quick-links-grid { grid-template-columns: repeat(2, 1fr); gap: 10px; }
}
```

---

## PHASE 2: SITE STRUCTURE & NAVIGATION

### 2.1 — Create the Page Structure

Create these WordPress pages in the following hierarchy:

**Top-Level Pages:**
1. Home (set as front page)
2. Government
3. Departments
4. Community
5. Services
6. News
7. Events
8. Contact

**Sub-Pages under Government:**
- Town Council
- Boards & Commissions
- Town Charter & Ordinances
- Meeting Agendas & Minutes
- Public Notices

**Sub-Pages under Departments:**
- Building Inspection & Code Compliance
- Finance Department
- Fire Department
- Police Department
- Public Works
- Utility Department

**Sub-Pages under Community:**
- About White Springs
- History & Heritage
- Florida Folk Festival
- Suwannee River & Recreation
- Stephen Foster State Park
- Visitor Information

**Sub-Pages under Services:**
- Pay a Utility Bill
- Forms & Applications
- Permits & Licenses
- Public Records Request
- Bid Opportunities (Bids & RFPs)
- Job Openings
- Report an Issue

### 2.2 — Create Navigation Menus

Create a **Primary Navigation** menu with these items (top-level only, with dropdowns):
- Home
- Government (dropdown: all Government sub-pages)
- Departments (dropdown: all Department sub-pages)
- Community (dropdown: all Community sub-pages)
- Services (dropdown: all Services sub-pages)
- News
- Events
- Contact

Create a **Footer Menu** with:
- Privacy Policy
- Accessibility Statement
- Staff Login
- Sitemap

Create a **Utility Bar Menu** with:
- Make a Payment → link to Pay a Utility Bill page
- Report an Issue
- Jobs
- Contact Us

Assign all menus to their correct theme locations.

---

## PHASE 3: PAGE CONTENT

Build each page with the following content. Use actual HTML blocks in the WordPress Block Editor via the MCP post/page creation tools.

---

### PAGE: HOME

**Meta Title:** Town of White Springs, Florida | Official Website
**Meta Description:** Official website of the Town of White Springs, Florida. Access government services, pay your utility bill, find news and events, and connect with your local government.

**Content Structure:**

**Block 1 — Hero Banner**
Full-width hero section with:
- Background: Deep green gradient with subtle texture pattern
- Small eyebrow: "Welcome to White Springs, Florida"
- Headline (Playfair Display, large): "Life on the Suwannee"
- Subtext: "Hamilton County's historic river town. Home of the Florida Folk Festival since 1953."
- Two buttons: "Resident Services →" (primary) and "Visit White Springs" (outline)
- Subtle decorative element: stylized Suwannee River wave or folk music motif

**Block 2 — Announcements Bar**
Amber/gold band with:
- "📢 Latest Updates:" label
- Current placeholder announcements:
  - "Town Hall closed December 24–25 for Christmas Holiday"
  - "Utility payment deadline: 15th of each month"
  - "Public comment period open for proposed ordinance 2026-01"

**Block 3 — Quick Services Grid (8 items, 4 columns)**
```
💧 Pay My Bill         |  📋 Forms & Permits
📅 Events Calendar     |  📰 News & Notices
🚨 Report an Issue     |  💼 Job Openings
📝 Public Records      |  📞 Contact Us
```
Each links to the appropriate page.

**Block 4 — Latest News (3 columns)**
Show 3 most recent posts from the News category, each with:
- Post date
- Title (linked)
- 2-line excerpt
- "Read More →" link

Below: "View All News →" button linking to /news/

**Block 5 — Upcoming Events (from The Events Calendar)**
Show next 3 upcoming events with:
- Date badge (green box with month/day)
- Event name
- Location/time
- Brief description

Include placeholder events:
- Florida Folk Festival — May 22–25, 2026 @ Stephen Foster Folk Culture Center
- Town Council Meeting — First and third Monday of each month @ Town Hall
- Public Works Committee — Second Tuesday @ 6:00 PM

Below: "View Full Calendar →" link

**Block 6 — Town Snapshot (2-column: left content, right image/visual)**
Left column:
- Eyebrow: "About White Springs"
- Headline: "A Town Rooted in History"
- Body: "Nestled on the banks of the Suwannee River, White Springs has welcomed visitors since the 1800s — first for its legendary mineral spring waters, and now for its unmatched folk music heritage, Victorian architecture, and natural beauty. Whether you're a lifelong resident or a first-time visitor, our town has something for everyone."
- Button: "Learn Our History →"

Right column:
- Placeholder image block with caption "Historic Bridge Street, White Springs"
- OR a styled stat block with 4 facts:
  - Est. 1827 · ~740 Residents · Hamilton County · On the Suwannee River

**Block 7 — Department Quick Links**
Horizontal strip, 6 icons + labels:
🔥 Fire Dept | 🚔 Police | 🔧 Public Works | 💡 Utilities | 🏗️ Building | 💰 Finance

**Block 8 — Footer** (auto from theme)

---

### PAGE: GOVERNMENT → TOWN COUNCIL

**Meta Title:** Town Council | White Springs, Florida
**Meta Description:** Meet the White Springs Town Council members. Find contact information, meeting schedules, agendas, and minutes.

**Content:**

Banner: "Town Council" with breadcrumb "Home → Government → Town Council"

Intro paragraph:
"The Town of White Springs is governed by a five-member Town Council elected by residents. The Council sets town policy, adopts the annual budget, and oversees town operations. Council members serve four-year terms. Regular meetings are held on the first and third Monday of each month at 6:00 PM at Town Hall, 10363 Bridge Street."

**Council Members Table:**
Create a styled table or card grid with placeholder info:

| Name | Title | Contact |
|------|-------|---------|
| [Name] | Mayor | townhall@whitesprings.org |
| [Name] | Vice Mayor | townhall@whitesprings.org |
| [Name] | Council Member | townhall@whitesprings.org |
| [Name] | Council Member | townhall@whitesprings.org |
| [Name] | Council Member | townhall@whitesprings.org |

Note: "Actual council member names and contact details to be added by town staff."

**Meeting Schedule:**
"Regular meetings are held on the **1st and 3rd Monday** of each month at **6:00 PM** at White Springs Town Hall."

Note about agendas/minutes: "Meeting agendas are posted at least 72 hours before each meeting. Minutes are available after approval at the following meeting."

Button: "View Agendas & Minutes →" — links to sub-page

---

### PAGE: DEPARTMENTS — (create a consistent template for each)

For each department page, use this structure:

**Header Section:** Department name + icon + brief tagline
**About Section:** 2–3 paragraph description of the department's role
**Services/Responsibilities:** Bulleted list
**Contact Info Card:** Phone, email, hours, physical location
**Related Forms/Resources:** Links to relevant forms (use placeholder links to /services/forms/)
**Staff Directory** (placeholder): "Staff listing coming soon — call (386) 397-2310"

**Department Content:**

**Fire Department:**
- Tagline: "Protecting White Springs Since [Year]"
- Responsibilities: Fire suppression, emergency medical response, fire prevention inspections, public education, hazmat first response
- Contact: (386) 397-2310 | Emergency: 911

**Police Department:**
- Tagline: "Serving and Protecting Our Community"
- Responsibilities: Law enforcement, crime prevention, traffic enforcement, community outreach
- Non-emergency contact: (386) 397-2310 | Emergency: 911
- Note: "For emergencies, always call 911."

**Public Works:**
- Tagline: "Maintaining White Springs' Infrastructure"
- Responsibilities: Road maintenance, drainage, sanitation, parks maintenance, equipment upkeep
- Hours: Monday–Friday, 7:00 AM – 4:00 PM
- Contact: (386) 397-2310

**Utility Department:**
- Tagline: "Clean Water & Reliable Sewer Service"
- Responsibilities: Water distribution, wastewater collection, meter reading, billing
- Billing Contact: (386) 397-2310
- Note about hydrant flushing: "Hydrant flushing typically occurs in January. Residents may notice slight discoloration during this period — this is temporary and the water is safe."
- Link: "Pay Your Utility Bill →"

**Finance Department:**
- Tagline: "Sound Fiscal Management for Our Town"
- Responsibilities: Budgeting, accounting, payroll, financial reporting, audits
- Annual budget documents (placeholder): "FY 2025–2026 Budget: Coming Soon"

**Building Inspection & Code Compliance:**
- Tagline: "Safe Buildings, Strong Community"
- Responsibilities: Building permits, inspections, code enforcement, zoning compliance
- Hours: Monday–Friday, 8:00 AM – 4:00 PM
- Link: "Apply for a Permit →"
- Note: "All construction projects in the Town of White Springs require a permit prior to commencing work."

---

### PAGE: COMMUNITY → ABOUT WHITE SPRINGS

**Content:**

Banner: "About White Springs"

**History section:**
"White Springs is one of North Florida's most storied communities. The town grew up around a sulfurous mineral spring on the banks of the Suwannee River — waters that Native Americans believed held healing powers for centuries before European contact. By the late 1800s, the springs had become a fashionable health resort, drawing visitors from across Florida and the Southeast.

While the commercial heyday of the springs has passed, the town's Victorian architecture and unhurried character endure. The National Register of Historic Places recognized the White Springs Historic District in 1997, preserving the architectural legacy of the town's resort era.

Today, White Springs is perhaps best known as the home of the annual Florida Folk Festival, which has been celebrating traditional Florida music, food, and crafts since 1953 — making it one of the oldest continuous folk festivals in the United States."

**Key Facts:**
- Founded: circa 1827
- Incorporated as a town
- County: Hamilton
- Location: Southeastern Hamilton County, northern boundary formed by the Suwannee River
- Elevation: Approximately 86 feet above sea level
- Area: 1.7 square miles

---

### PAGE: COMMUNITY → FLORIDA FOLK FESTIVAL

**Content:**

Banner: "Florida Folk Festival"

**Intro:**
"Every Memorial Day weekend, White Springs becomes the folk music capital of Florida. The Florida Folk Festival — held at the Stephen Foster Folk Culture Center State Park on the banks of the Suwannee River — draws thousands of visitors from across the state and nation for four days of traditional music, storytelling, crafts, and food.

First held in 1953, the festival is one of the longest-running continuous folk festivals in the United States. It celebrates the full spectrum of Florida's cultural heritage, from Native American traditions to Cracker cowboy music, gospel, blues, bluegrass, and beyond."

**Event Details (placeholder):**
- When: Memorial Day Weekend (late May)
- Where: Stephen Foster Folk Culture Center State Park, White Springs, FL
- Tickets: Available through the park or online

**External link:** "Visit the Official Festival Website →" (link placeholder to FloridaFolkFestival.com)

---

### PAGE: SERVICES → PAY A UTILITY BILL

**Content:**

Banner: "Pay Your Utility Bill"

**Payment Options section:**
Create 3 styled option cards:

**Option 1 — Pay In Person**
Icon: 🏛️
"Bring your bill and payment to Town Hall at 10363 Bridge Street, White Springs, FL 32096.
Hours: Monday–Friday, 8:00 AM – 5:00 PM
We accept cash, checks, and money orders."

**Option 2 — Pay by Phone**
Icon: 📞
"Call us at **(386) 397-2310** during business hours.
Credit and debit cards accepted over the phone."

**Option 3 — Pay by Mail**
Icon: ✉️
"Mail your payment to:
Town of White Springs
PO Drawer D
White Springs, FL 32096
Please include the bottom portion of your bill."

**Important Notices:**
- Payments are due by the **15th of each month**
- A late fee is applied to balances unpaid after the due date
- Service disconnection notices are mailed as required by Florida law
- For questions about your bill, call (386) 397-2310

---

### PAGE: SERVICES → FORMS & APPLICATIONS

**Content:**

Banner: "Forms & Applications"
Intro: "Download, print, and complete the forms below. Submit completed forms at Town Hall or by mail."

Create a categorized, styled form directory. Each item is a placeholder link `/forms/[form-name].pdf`:

**Building & Development**
- [ ] Building Permit Application
- [ ] Certificate of Occupancy Request
- [ ] Variance/Special Exception Application
- [ ] Sign Permit Application

**Utilities**
- [ ] New Service Application
- [ ] Service Transfer Request
- [ ] Landlord Authorization Form

**Business**
- [ ] Business Tax Receipt Application
- [ ] Home Occupation Permit

**General Government**
- [ ] Public Records Request Form (Fla. Stat. § 119)
- [ ] Employment Application
- [ ] Vendor/Contractor Registration

Note at bottom: "Can't find the form you need? Call Town Hall at (386) 397-2310 or email townhall@whitesprings.org"

---

### PAGE: CONTACT

**Meta Title:** Contact Us | Town of White Springs, Florida

**Content:**

Banner: "Contact the Town of White Springs"

**2-column layout:**

**Left column — Contact Information:**

Card: Town Hall
```
Town of White Springs
10363 Bridge Street
White Springs, FL 32096

Mailing Address:
PO Drawer D
White Springs, FL 32096

📞 (386) 397-2310
📠 Fax: (386) 397-1542
✉️  townhall@whitesprings.org

Office Hours:
Monday – Friday: 8:00 AM – 5:00 PM
(Closed on federal and state holidays)
```

Emergency Services: "For police, fire, or medical emergencies, call **911**."

**Right column — Contact Form:**
Create a WPForms contact form with fields:
- Full Name (required)
- Email Address (required)
- Phone Number
- Subject (dropdown: General Inquiry / Utility Service / Building & Permits / Report an Issue / Employment / Other)
- Message (required, textarea)
- Submit button: "Send Message"

Configure form to email to: townhall@whitesprings.org (placeholder — town staff will update)

---

### PAGE: NEWS (Blog Archive)

Configure the **News** page as the WordPress blog posts page (under Settings → Reading).

Set up a **News** category in WordPress for all official announcements.

Create 3 placeholder news posts in the News category:

**Post 1:**
Title: "Hydrant Flushing Scheduled for January 13–15, 2026"
Content: "The Town of White Springs Public Works Department will conduct its annual fire hydrant flushing program January 13–15, 2026. During this period, residents may notice temporary discoloration in their tap water. This is a normal result of the flushing process and does not affect the safety of the water. Residents are advised to avoid washing light-colored laundry during the flushing period. For questions, call Public Works at (386) 397-2310."
Category: News
Status: Published (backdated to January 10, 2026)

**Post 2:**
Title: "Hamilton County Food and Clothing Bank — Distribution Dates"
Content: "The Hamilton County Food and Clothing Bank continues to serve residents in need. Distribution is held monthly at the White Springs Community Center. Residents in need of food or clothing assistance are encouraged to participate. No application is required. For more information, contact Town Hall at (386) 397-2310."
Category: News
Status: Published (backdated to January 5, 2026)

**Post 3:**
Title: "Second Harvest Distribution Center Coming to White Springs"
Content: "The Town of White Springs is pleased to announce an upcoming Second Harvest food distribution event. This free event is open to all Hamilton County residents regardless of income. Details including date, time, and location will be posted on this website and at Town Hall as they are confirmed. For updates, check back here or call (386) 397-2310."
Category: News
Status: Published (backdated to December 20, 2025)

---

### PAGE: EVENTS

Configure The Events Calendar plugin and set up the Events page.

Create these placeholder recurring events:

**Event 1:**
Title: Florida Folk Festival 2026
Start: May 22, 2026
End: May 25, 2026
Location: Stephen Foster Folk Culture Center State Park, 11016 Lillian Saunders Drive, White Springs, FL 32096
Description: "Florida's premier folk festival, celebrating 70+ years of traditional music, food, crafts, and culture. Held annually on Memorial Day weekend on the banks of the Suwannee River."
Category: Festivals & Events

**Event 2:**
Title: Town Council Regular Meeting
Start: First Monday of each month, 6:00 PM
Location: White Springs Town Hall, 10363 Bridge Street
Description: "Regular meeting of the White Springs Town Council. Meetings are open to the public. Agendas are posted 72 hours in advance at Town Hall and on this website."
Category: Government Meetings
Recurrence: Monthly (1st and 3rd Monday)

**Event 3:**
Title: Hamilton County Food & Clothing Bank Distribution
Start: Second Saturday of each month, 9:00 AM
Location: White Springs Community Center
Description: "Monthly food and clothing distribution open to all Hamilton County residents. No application required."
Category: Community Events

---

## PHASE 4: SEO CONFIGURATION (Yoast SEO)

Configure Yoast SEO via the WordPress API/MCP where possible:

- Set Organization name: "Town of White Springs, Florida"
- Set Organization URL: https://www.whitesprings.org
- Set Logo: (placeholder — town seal image)
- Enable XML sitemaps
- Set default meta description template: `%%title%% | Town of White Springs, FL`
- Configure social profiles if fields are available

Add schema markup data for LocalGovernmentOffice type:
- Name: Town of White Springs
- Address: 10363 Bridge Street, White Springs, FL 32096
- Telephone: +1-386-397-2310
- URL: https://www.whitesprings.org
- OpeningHours: Mo-Fr 08:00-17:00

---

## PHASE 5: ACCESSIBILITY

This is a government website and must meet **WCAG 2.1 AA** standards. Apply these throughout:

**Required Accessibility Features:**
- All images must have descriptive alt text (use descriptive placeholders in your code)
- All form fields must have associated `<label>` elements
- Color contrast ratios must meet WCAG AA (4.5:1 for normal text, 3:1 for large text)
  - White text on `var(--color-primary)` (#1A3D2B) = passes AA ✅
  - Dark text on `var(--color-bg)` = passes AA ✅
- All interactive elements must be keyboard navigable (Tab, Enter, Space)
- Skip to main content link at the very top of every page
- ARIA roles and landmarks: `<header role="banner">`, `<nav role="navigation">`, `<main role="main">`, `<footer role="contentinfo">`
- Focus indicators must be visible (never `outline: none` without a replacement)
- Mobile viewport must pass touch target size (44×44px minimum for buttons/links)

**Add this accessibility CSS:**
```css
/* Skip link */
.skip-link {
  position: absolute;
  top: -100%;
  left: 0;
  background: var(--color-primary);
  color: white;
  padding: 8px 16px;
  z-index: 9999;
  font-size: 0.875rem;
}

.skip-link:focus {
  top: 0;
}

/* Focus styles */
:focus-visible {
  outline: 3px solid var(--color-accent);
  outline-offset: 2px;
}
```

Add a skip link to the header template: `<a href="#main-content" class="skip-link">Skip to main content</a>`

---

## PHASE 6: PERFORMANCE & FINAL CONFIGURATION

### 6.1 — Performance
- Activate WP Super Cache
- Enable lazy loading on all images
- Add `<link rel="preconnect" href="https://fonts.googleapis.com">` to the `<head>`

### 6.2 — Footer Content
Configure the site footer with:

**Column 1 — Town Identity:**
Town of White Springs seal/logo placeholder + tagline: "On the Suwannee River"
Address block:
```
10363 Bridge Street
White Springs, FL 32096
(386) 397-2310
townhall@whitesprings.org
Mon–Fri: 8:00 AM – 5:00 PM
```

**Column 2 — Government:**
- Town Council
- Boards & Commissions
- Meeting Agendas
- Public Notices
- Town Charter

**Column 3 — Services:**
- Pay a Bill
- Forms & Applications
- Permits
- Jobs
- Records Request

**Column 4 — Community:**
- About White Springs
- Florida Folk Festival
- Suwannee River
- Visitor Information
- Contact

Footer bottom bar:
"© [year] Town of White Springs, Florida. All Rights Reserved. | Privacy Policy | Accessibility Statement | Staff Login"

Include: "Website powered by WordPress" — do NOT include "Grady Digital" branding (this is the town's site)

### 6.3 — Favicon
Set favicon to a placeholder green circle with "WS" text until the town seal is provided.

---

## PHASE 7: FINAL REVIEW CHECKLIST

Before declaring the build complete, verify each of the following:

**Structure:**
- [ ] All 8 top-level pages created and published
- [ ] All sub-pages created with content
- [ ] Navigation menus working (primary + footer + utility bar)
- [ ] Home page set as front page
- [ ] News page set as posts page

**Content:**
- [ ] 3 placeholder news posts published
- [ ] 3 placeholder events created in The Events Calendar
- [ ] All department pages have contact info
- [ ] Contact form working (or set up with placeholder email)
- [ ] All forms directory pages created

**Design:**
- [ ] Color palette applied globally
- [ ] Fonts loaded correctly (Playfair Display + Source Sans 3)
- [ ] Quick links grid on homepage functional
- [ ] Site looks good on mobile (375px viewport)
- [ ] Footer complete with all 4 columns

**Technical:**
- [ ] Yoast SEO configured
- [ ] Page meta titles set on all key pages
- [ ] WP Super Cache activated
- [ ] Accessibility skip link present
- [ ] No broken links

---

## NOTES & CONSTRAINTS

1. **Do not** use any placeholder text like "Lorem ipsum" — all placeholder content should read as real municipal content (see examples above)
2. **Do not** install or enable Gutenberg's full-site-editing / block themes — stick with GeneratePress Classic with block editor for page content
3. **Do not** use AI-generated imagery — leave all image slots as styled placeholder divs with captions
4. **Do** add HTML comments in theme code marking where the town staff should insert their actual content: `<!-- TOWN STAFF: Insert actual council member names here -->`
5. If the MCP hits a rate limit or fails on a specific call, try again once. If it fails twice, skip that step, note it, and move to the next item.
6. Keep a running log of everything you complete and anything you skip so you can give a clean summary at the end.

---

## STARTING COMMAND

When you've read this entire document, respond with:
"Ready to build White Springs. Starting with Phase 0 — confirming MCP connection..."

Then proceed autonomously through all phases.