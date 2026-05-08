---
description: How to prepare a sales prep briefing for an upcoming call
---

# Sales Prep Workflow

When Sam says "sales prep" or has an upcoming call, follow these steps strictly. Do not deviate from the specified output formats.

## 1. Pull Calendar Data
// turbo
Run `node google-integration/fetch-calendar.mjs` from the LOCAL VA AGENT directory to get today's events from Google Calendar.
**IMPORTANT:** If the user mentions a time like "12 AM" or "1 AM", that is technically the NEXT calendar day. In that case, also fetch tomorrow's events by running a separate node command that sets the date range to tomorrow. The fetch-calendar script only pulls the current day's events, so you must query the next day separately for late-night/early-morning calls.
**ALWAYS confirm the exact meeting name from the calendar output before starting research. Do NOT assume which meeting the user is referring to.**

## 2. Identify the Prospect
Find the relevant meeting from the calendar output. Extract:
- Prospect name
- Email
- Phone number
- Zoom link
- Meeting time

## 3. Research the Prospect
Use web search tools and `read_url_content` to conduct **deep** research, going beyond surface-level Google searches:
- **Company Website:** Read the company's website using `read_url_content`. Identify their specific positioning, services, size, founding date, business model, and any generic vs custom language.
- **The Owner/Founder:** Search for the prospect's personal social media (Instagram, Facebook) AND LinkedIn using targeted queries (e.g., `site:instagram.com "Prospect Name" "City"` or `"Prospect Name" "Company" site:linkedin.com/in`). Look for:
  - Background, experience, education, career history
  - **Personal hobbies**, recent life events, communication style (how they talk online), and values
- **Ad Footprint:** Check if they are running ads to estimate marketing maturity or client base.
- **Competitive landscape:** Who they compete with, market positioning

**Do NOT include:**
- Scripted pain points to probe
- Rapport builders or openers
- Call strategy / ACQ framework reminders
- Skool community memberships or similar low-value data points

## 4. Write the Sales Prep Brief
Save the briefing as a markdown artifact (`sales_prep_[company/prospect].md`). Use EXACTLY this structure:

```markdown
# Sales Prep — [Prospect Name] | [Time]

**Zoom:** [link]
**Phone:** [number] | **Email:** [email]

---

## Prospect Profile
| Field | Details |
| --- | --- |
| **Name** | [Name] |
| **Company** | [Company] |
| **Website** | [Website] |
| **Location** | [Location] |
| **Role** | [Role] |
| **In Business Since** | [Year] |
| **Experience** | [Details] |
| **Education** | [Details] |
| **Personal** | [Hobbies/Interests] |
| **Social links** | [Links] |

---

## About [Company Name]
What the company does, services, positioning, target market, notable clients/projects, online footprint

---

## About [Owner Name]
Career background, professional journey, expertise, notable achievements, content they produce, how they present themselves online

---

## Personality Analysis
Based on social media, content, and public presence:
- Communication style
- Values and priorities
- Decision-making tendencies
- How to approach them (direct vs. consultative, etc.)

---

## Competitive Landscape
Who they compete with, market positioning, strengths/weaknesses relative to competitors

---

## Today's Full Schedule
Table of all calls for the day
```

## 5. Output Contact Data as CSV
**IMPORTANT OUTPUT INSTRUCTION:** ALWAYS generate a supplementary CSV file for the target. Do NOT make up your own headers. You MUST use exactly these headers (derived from `agencies_interrupted.csv`) and fill in the corresponding information for the current prospect (leave missing info blank):

`company_name,website,facebook_page_url,ad_search_query,active_ads_count,sample_ad_text,verification_reason,confidence_score,found_at,page_category,page_like_count,ig_followers,ig_username,advertiser_about,publisher_platforms,ad_start_date`

## 6. Present to Sam
Use notify_user with the briefing highlights and the artifact paths (Markdown doc + CSV) for review.
