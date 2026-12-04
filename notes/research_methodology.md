# SEO Keyword Research Methodology

## 1. Research Overview

This project follows a structured SEO keyword research and content strategy workflow for a fictional Indian travel platform targeting Thailand tour packages.

The purpose is to understand what potential customers search for, identify their search intent, organize related keywords into content clusters, and develop actionable SEO content briefs.

The research focuses on free keyword discovery methods, search trend analysis, keyword classification and AI-assisted content planning.

## 2. Research Scope

| Parameter | Description |
|---|---|
| Industry | Travel and Tourism |
| Target Market | India |
| Destination | Thailand |
| Business Type | Travel booking and holiday packages |
| Primary Audience | Indian travellers |
| Research Focus | Organic search and content strategy |

## 3. Tools Used

### Google Trends

Used to understand:
- Changes in search interest over time.
- Relative regional interest across India.
- Related topics and search queries.
- Emerging keyword opportunities.

Google Trends data was used to identify changes in relative search interest rather than actual search volumes.

### Google Search Autocomplete

Used to discover related search phrases and keyword variations based on Google's autocomplete suggestions.

Examples included searches related to:
- Thailand packages with flights.
- Couple and family packages.
- Package pricing.
- Budget travel.

### Microsoft Excel

Used for:
- Organizing the raw keyword dataset.
- Reviewing and managing keyword information.
- Classifying search intent.
- Mapping keywords to funnel stages.
- Grouping keywords into content clusters.
- Preparing the master keyword workbook.

### ChatGPT

Used as an AI-assisted research and content planning tool for:
- Generating additional relevant keyword variations.
- Supporting search intent classification.
- Assigning funnel stages.
- Organizing keywords into content clusters.
- Developing SEO content briefs.
- Reviewing documentation.

AI-generated keyword suggestions and classifications were treated as research inputs rather than verified search metrics.

### Git & GitHub

Used for:
- Repository management.
- Version control.
- Maintaining project documentation.
- Organizing research datasets and deliverables.

## 4. Keyword Research Process

The research began with seed keywords related to Thailand travel from India.

Examples:
- Thailand tour packages.
- Thailand trip cost.
- Thailand travel itinerary.
- Thailand honeymoon packages.
- Best time to visit Thailand.

These seed keywords were expanded using Google Search Autocomplete, Google Trends related queries and AI-assisted keyword generation.

The final dataset contains **102 keywords** covering different travel needs, package types, destinations and planning topics.

## 5. Keyword Data Collection

The raw keyword dataset was organized using the following fields:

| Column | Description |
|---|---|
| Keyword | Search phrase |
| Source | Origin of the keyword |
| Research_Evidence | Observed trend or research evidence |
| Notes | Additional keyword context |

The dataset includes keywords from:
- Google Search Autocomplete.
- Google Trends related queries.
- AI-assisted keyword expansion.

The raw keyword dataset is stored in CSV format at:

`data/raw_travel_keywords.csv`

## 6. Keyword Cleaning and Classification

The collected keywords were reviewed and organized to prepare them for analysis.

Each keyword was assigned the following classifications:

### Search Intent

- **Informational:** The user wants to learn or research something.
- **Commercial:** The user is comparing options before making a decision.
- **Transactional:** The user is looking to purchase or book.

### Marketing Funnel Stage

- **TOFU (Top of Funnel):** Awareness and discovery.
- **MOFU (Middle of Funnel):** Consideration and comparison.
- **BOFU (Bottom of Funnel):** Booking and conversion.

The classification results were added to the keyword dataset using three additional fields:

| Column | Description |
|---|---|
| Search_Intent | Informational, Commercial or Transactional |
| Funnel_Stage | TOFU, MOFU or BOFU |
| Keyword_Cluster | Assigned content topic group |

## 7. Keyword Clustering

The 102 keywords were organized into five content clusters based on their subject relevance and search purpose.

| Keyword Cluster | Number of Keywords |
|---|---:|
| Packages & Pricing | 35 |
| Destinations & Itineraries | 20 |
| Flights & Departure Cities | 19 |
| Audience & Travel Style | 16 |
| Travel Planning & Information | 12 |
| **Total** | **102** |

These clusters represent broader travel content topics that can be developed into SEO-focused landing pages, guides and supporting articles.

The classified keyword data and cluster summaries are stored in:

`data/clustered_keywords_master.xlsx`

## 8. SEO Content Brief Development

Four priority topics were selected based on the keyword research and identified content opportunities.

The content briefs cover:

1. Thailand Tour Packages from India.
2. Thailand Trip Cost from India.
3. 7-Day Thailand Travel Itinerary.
4. Thailand Visa and Travel Guide for Indians.

Each content brief includes:
- Primary keyword.
- Secondary keywords.
- Search intent.
- Funnel stage.
- Target audience.
- Content objective.
- Suggested H1 and H2 structure.
- Call-to-action ideas.

ChatGPT supported the content planning process, while the briefs were organized around the project's target audience and business scenario.

The completed briefs are stored in:

`deliverables/seo_content_briefs.md`

## 9. Research Limitations

- The keyword dataset contains 102 keywords, including AI-assisted keyword expansions that were not independently verified through a keyword volume database.
- Google Trends provides relative search interest rather than absolute search volume.
- Google Trends interest scores are normalized and should not be interpreted as actual search counts.
- Search results and autocomplete suggestions may vary by location and time.
- Google Trends growth percentages indicate changes in relative interest, not monthly search volume.
- Average monthly searches, Google Ads competition and organic keyword difficulty scores were not collected.
- Search intent and funnel-stage classifications are initial research judgments and may require validation against live search results.

## 10. Expected Business Outcome

The completed research provides:

- A structured keyword database containing 102 keywords.
- Five organized SEO content clusters.
- Search intent and marketing funnel classifications.
- Four SEO content briefs.
- Research findings and practical content recommendations.

These deliverables demonstrate how an Indian travel platform can organize keyword research, understand potential customer needs and plan relevant content to support organic search visibility and Thailand travel package enquiries.