# MSD Content — External Data API Reference

Read-only REST API for querying MSD Content pages data from external systems (Power BI, Salesforce, reporting tools, custom dashboards, etc.).

Machine-readable spec: [`external-data-api.yaml`](external-data-api.yaml) (OpenAPI 3.0.3)

---

## Quick Start

```bash
curl "https://your-site.com/wp-json/msd/v1/export/pages?key=YOUR_API_KEY"
```

A successful response returns `{ "data": [...], "pagination": {...} }`.

---

## Authentication

Every request requires the `key` query parameter. Keys are 32-character hex strings.

```
GET /wp-json/msd/v1/export/pages?key=a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4
```

**Generate / revoke keys:**  
WordPress Admin → Settings → MSD Content → API Keys

A valid key grants full read access to all sites and all non-hidden fields. Keys can be revoked instantly without affecting other users.

| HTTP Status | Meaning |
|---|---|
| `401 API key is required.` | `key` param missing |
| `401 Invalid API key.` | Key not found in user meta |

---

## Base URL

```
GET {siteUrl}/wp-json/msd/v1/export/pages
```

Replace `{siteUrl}` with your WordPress installation base URL (e.g. `https://msdcontent.example.com`).

---

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `key` | string | — | **Required.** 32-char hex API key |
| `site_id` | integer | — | Filter to a single site by its WordPress post ID. Omit for all sites. |
| `page` | integer | `1` | Pagination page number (1-based) |
| `per_page` | integer | `100` | Rows per page. Maximum: `100` |
| `fields` | string | all | Comma-separated field keys to include. Unknown keys are ignored silently. |
| `sort` | string | `created_at` | Field key or db-column alias to sort by (see [Sortable Fields](#sortable-fields)) |
| `direction` | string | `desc` | Sort direction: `asc` or `desc` |
| `raw_users` | 0 or 1 | `0` | `1` → return raw integer user IDs instead of enriched user objects |
| `raw_sprints` | 0 or 1 | `0` | `1` → return raw sprint label string instead of enriched sprint object |
| `filter[n][field]` | string | — | Structured filter field key (see [Filtering](#filtering)) |
| `filter[n][op]` | string | — | Structured filter operator |
| `filter[n][value]` | string | — | Comparison value (omit for `is_empty` / `is_not_empty`) |

### `fields` note

The `fields` parameter is not additive — the response contains **only** the keys you list. `id` and `site_id` are not automatically included. Add them explicitly:

```
?fields=id,site_id,site_name,page_name_english,build_status
```

---

## Response Envelope

```json
{
  "data": [ /* array of PageRow objects */ ],
  "pagination": {
    "page": 1,
    "per_page": 100,
    "total": 523,
    "total_pages": 6
  }
}
```

Iterate pages by incrementing `page` until `page > total_pages`.

---

## Filtering

Two styles can be mixed in the same request — all conditions are ANDed.

### Shorthand (equals only)

Pass any field key directly as a query parameter:

```
?build_status=Complete&sprint=Sprint+5
```

### Structured (all six operators)

Use PHP bracket-notation indexed arrays:

```
?filter[0][field]=build_status&filter[0][op]=contains&filter[0][value]=prog
&filter[1][field]=staging_url&filter[1][op]=is_not_empty
```

### Filter Operators

| Operator | Description | `value` required |
|---|---|---|
| `equals` | Exact match (case-insensitive) | Yes |
| `not_equals` | Does not match | Yes |
| `contains` | Field contains substring | Yes |
| `not_contains` | Field does not contain substring | Yes |
| `is_empty` | Field is NULL or empty string | No |
| `is_not_empty` | Field is not NULL and not empty | No |

### Examples

```bash
# Pages in Sprint 7 with build_status containing "prog"
?filter[0][field]=sprint&filter[0][op]=equals&filter[0][value]=Sprint+7
&filter[1][field]=build_status&filter[1][op]=contains&filter[1][value]=prog

# Pages with no staging URL assigned
?filter[0][field]=staging_url&filter[0][op]=is_empty

# Shorthand + structured mixed
?site_id=45&filter[0][field]=build_status&filter[0][op]=not_equals&filter[0][value]=Complete
```

---

## User Enrichment

User-reference fields (e.g. `assigned_developer`, `business_owner`) are enriched by default.

**Default (`raw_users=0`):**
```json
"assigned_developer": {
  "id": 12,
  "email": "dev@example.com",
  "first_name": "John",
  "last_name": "Smith"
}
```

**`raw_users=1`:**
```json
"assigned_developer": 12
```

Null fields remain `null` in both modes. Add `raw_users=1` when joining on user ID in your own data warehouse.

---

## Sprint Enrichment

The `sprint` field is stored as a plain label string in the database but is automatically resolved to a date-range object using the site's sprint schedule.

**Default (`raw_sprints=0`):**
```json
"sprint": {
  "label": "Sprint 7",
  "start_date": "2026-07-14",
  "end_date": "2026-07-28"
}
```

**`raw_sprints=1`:**
```json
"sprint": "Sprint 7"
```

`start_date` and `end_date` are `null` when the label has no matching entry in the site's sprint schedule (stale label or no schedule configured).

Sprint **filtering** always matches against the raw DB label regardless of `raw_sprints`.

---

## Multiselect Fields

Fields of type `multiselect` (e.g. `species`, `product_type`) are returned as JSON-encoded strings:

```json
{ "species": "[\"Cattle\",\"Poultry\"]" }
```

Parse with `JSON.parse()` before use. When the field is unset the value is `null`, not an empty string.

---

## Error Reference

| Status | `message` | Cause |
|---|---|---|
| `401` | `API key is required.` | `key` param missing |
| `401` | `Invalid API key.` | Key not found |
| `400` | `per_page maximum is 100.` | `per_page` > 100 |
| `400` | `Invalid sort field.` | `sort` value not in field registry |
| `400` | `direction must be asc or desc.` | Unrecognised direction value |
| `400` | `Unknown operator: <value>.` | `filter[n][op]` not in allowed list |

---

## Sortable Fields

The `sort` parameter accepts the field key **or** the database column alias interchangeably.

| Field key | DB column alias | Notes |
|---|---|---|
| `page_name_english` | — | Alphabetical |
| `page_name_market` | — | |
| `build_status` | — | |
| `design_status` | — | |
| `loc_status` | — | |
| `sprint` | — | Sorts on raw label string |
| `page_priority` | — | |
| `page_source` | — | |
| `created_on` | `created_at` | Default sort column |
| `last_updated` | `last_updated_at` | |
| All other field keys | — | Any non-`api_hidden` field |

---

## Complete Field Reference

All fields are nullable. Fields absent from the response were excluded by `?fields=`.

### Identifiers

| Field key | Type | Description |
|---|---|---|
| `id` | integer | Primary key |
| `site_id` | integer | WordPress post ID of the parent site record |
| `site_name` | string | Title of the parent site (joined from wp_posts) |

### Identity / Name

| Field key | Type | Description |
|---|---|---|
| `page_name_english` | string | Canonical English page title — primary identifier |
| `page_name_market` | string | Page title in the local market language |

### URLs

| Field key | Type | Description |
|---|---|---|
| `staging_url` | string | Page URL in the staging environment |
| `prod_url` | string | Live production page URL |
| `legacy_url` | string | URL of the original/legacy page being migrated |
| `figma_url` | string | Figma design file URL |
| `build_ticket_url` | string | Jira or build ticket URL |

### People (User Fields)

Returned as `UserObject` by default, or raw integer with `?raw_users=1`.

| Field key | Description |
|---|---|
| `business_owner` | Responsible business owner |
| `business_owner_manager` | Manager of the business owner |
| `assigned_designer` | Designer assigned to this page |
| `assigned_developer` | Developer assigned to this page |
| `marketing_reviewer` | Assigned marketing reviewer |
| `marketing_certifier` | Marketing review certifier |
| `marketing_final_certifier` | Final marketing certification authority |
| `technical_reviewer` | Technical reviewer |
| `legal_reviewer` | Legal reviewer |
| `regulatory_reviewer` | Regulatory reviewer |
| `doc_owner_post_cert` | Document owner post-certification |

**UserObject structure:**
```json
{
  "id": 12,
  "email": "john.smith@example.com",
  "first_name": "John",
  "last_name": "Smith"
}
```

### Priority & Source

| Field key | Type | Values |
|---|---|---|
| `page_priority` | string | Not Set \| MVP \| Should Have \| Nice to Have \| Backlog |
| `page_source` | string | Not Set \| CCL \| MyPet \| Products \| PFH \| Other L&S \| New \| Other \| Campaign |

### Content Attributes

| Field key | Type | Values |
|---|---|---|
| `has_form` | string | Not Set \| Yes \| No |
| `has_video` | string | Not Set \| Yes \| No |
| `has_icb` | string | Not Set \| Yes \| No |

### Schedule

| Field key | Type | Description |
|---|---|---|
| `sprint` | SprintObject \| string | Sprint assignment. SprintObject by default; raw string with `?raw_sprints=1`. Null when unassigned. |

**SprintObject structure:**
```json
{
  "label": "Sprint 7",
  "start_date": "2026-07-14",
  "end_date": "2026-07-28"
}
```

### Access & Category

| Field key | Type | Values |
|---|---|---|
| `protected_content` | string | Not Set \| Open \| Connect Login \| Segment \| Connect and Segment \| Modal Confirmation |
| `access_group` | string | Site-specific (options vary per site) |
| `page_category` | string | Article \| Video \| Webinar \| Podcast \| Clinical Study \| Calculator \| Guide / Manual \| Reference Sheet \| eBook / Brochure \| Infographic \| Presentation \| Social Media Asset \| Marketing Asset \| Product \| Campaign \| Unknown \| Not Set |
| `archetype` | string | Producer (Farmer) \| Pet Owner \| Veterinarian (Animal Health Professional) \| Equine Owners and Professionals \| Corporate \| Not Set |

### Taxonomy (Multiselect — JSON-encoded strings)

Parse values with `JSON.parse()` before use. Null when unset.

| Field key | Description | Example values in array |
|---|---|---|
| `species` | Target animal species | Cattle, Poultry, Swine, Ruminants, Horse, Companion Animal, Fish, Exotic, Not Set, None |
| `sub_species` | Sub-species refinement | Beef, Dairy, Broilers, Dog, Cat, Shrimp |
| `product_type` | Product category | Implants, Medicated Feed, Pharmaceuticals, Technology, Vaccines, Other, Not Set, None |
| `product_indication` | Therapeutic indication(s) | (taxonomy-managed) |
| `product_condition` | Product conditions | (taxonomy-managed) |
| `product_family` | Product / brand family names | BRAVECTO®, NOBIVAC® |
| `product_class` | Product class | Analgesic, Antiparasitic, Immunological, Technology - Diagnostic, etc. |

### Design & Build

| Field key | Type | Values |
|---|---|---|
| `design_status` | string | Not Needed \| Ready for Design \| In Progress \| Blocked \| In Peer Review \| Build Team Review \| Ready for Build |
| `build_status` | string | Not Needed \| Not Started \| In Progress \| Blocked \| QA Review \| Complete |

### Localization & Compliance

| Field key | Type | Values / Description |
|---|---|---|
| `loc_status` | string | Not Started \| On Time \| Running Late \| At Risk \| Blocked \| Complete |
| `existing_veeva_code` | string | Existing Veeva job code for legacy content |
| `new_veeva_code` | string | New Veeva job code for this project |
| `review_tier` | string | Not Set \| Not Needed \| Tier 1 \| Tier 2 \| Tier 3 |

### PMR Status

| Field key | Values |
|---|---|
| `marketing_pmr_status` | Not Started \| Not Needed \| On Time \| Running Late \| At Risk \| Blocked \| Complete |
| `technical_pmr_status` | Not Started \| Not Needed \| On Time \| Running Late \| At Risk \| Blocked \| Complete |
| `legal_pmr_status` | Not Started \| Not Needed \| On Time \| Running Late \| At Risk \| Blocked \| Complete |
| `regulatory_pmr_status` | Not Started \| Not Needed \| On Time \| Running Late \| At Risk \| Blocked \| Complete |
| `overall_pmr_status` | Not Needed \| Not Started \| Draft \| Uploaded \| In Review \| Amends Needed \| Done |

### DMS / UAT

| Field key | Values |
|---|---|
| `dms_status` | Not Started \| On Time \| Running Late \| At Risk \| Blocked \| Complete |
| `ready_for_uat` | No \| Yes |

### System / Computed

| Field key | Type | Description |
|---|---|---|
| `resolved_status` | string | Server-computed rollup: planning \| On Time \| Running Late \| At Risk \| Blocked \| Complete \| Exclude |
| `ai_summary` | string | Claude-generated summary of page content (auto-populated by AI Analysis tool) |
| `created_on` | string | UTC timestamp of record creation (`YYYY-MM-DD HH:MM:SS`). Sort alias: `created_at` |
| `last_updated` | string | UTC timestamp of last modification (`YYYY-MM-DD HH:MM:SS`). Sort alias: `last_updated_at` |
| `last_updated_by` | string | WordPress user ID of the last editor (numeric string) |

---

## Common Usage Examples

### Get all pages for a specific site

```bash
curl "https://your-site.com/wp-json/msd/v1/export/pages\
?key=YOUR_KEY\
&site_id=45"
```

### Get a slim report (id, name, URLs, build status, sprint)

```bash
curl "https://your-site.com/wp-json/msd/v1/export/pages\
?key=YOUR_KEY\
&fields=id,site_id,site_name,page_name_english,prod_url,build_status,sprint"
```

### Get all incomplete pages sorted by priority

```bash
curl "https://your-site.com/wp-json/msd/v1/export/pages\
?key=YOUR_KEY\
&filter[0][field]=build_status&filter[0][op]=not_equals&filter[0][value]=Complete\
&filter[1][field]=build_status&filter[1][op]=not_equals&filter[1][value]=Not+Needed\
&sort=page_priority&direction=asc"
```

### Paginate through all results

```bash
# Page 1
curl "...?key=KEY&per_page=100&page=1"

# Page 2
curl "...?key=KEY&per_page=100&page=2"

# Stop when page > total_pages from the pagination object
```

### Raw IDs for data warehouse joins

```bash
curl "https://your-site.com/wp-json/msd/v1/export/pages\
?key=YOUR_KEY\
&raw_users=1\
&raw_sprints=1"
```

### Power BI — M Query skeleton

```m
let
    BaseUrl = "https://your-site.com/wp-json/msd/v1/export/pages",
    ApiKey  = "YOUR_API_KEY",

    GetPage = (pageNum as number) =>
        let
            url      = BaseUrl & "?key=" & ApiKey & "&page=" & Number.ToText(pageNum) & "&per_page=100&raw_users=1&raw_sprints=1",
            response = Json.Document(Web.Contents(url)),
            rows     = response[data]
        in rows,

    FirstPage   = Json.Document(Web.Contents(BaseUrl & "?key=" & ApiKey & "&per_page=1")),
    TotalPages  = FirstPage[pagination][total_pages],
    AllPages    = List.Generate(
                    () => 1,
                    each _ <= TotalPages,
                    each _ + 1,
                    each GetPage(_)
                  ),
    Combined    = List.Combine(AllPages),
    Table       = Table.FromList(Combined, Splitter.SplitByNothing()),
    Expanded    = Table.ExpandRecordColumn(Table, "Column1",
                    {"id","site_id","site_name","page_name_english","build_status","sprint","assigned_developer"})
in
    Expanded
```

### Python — fetch all pages

```python
import requests, json

BASE    = "https://your-site.com/wp-json/msd/v1/export/pages"
API_KEY = "YOUR_API_KEY"

def fetch_all_pages(**params):
    params["key"]      = API_KEY
    params["per_page"] = 100
    params["page"]     = 1
    rows = []
    while True:
        r    = requests.get(BASE, params=params)
        r.raise_for_status()
        body = r.json()
        rows.extend(body["data"])
        if params["page"] >= body["pagination"]["total_pages"]:
            break
        params["page"] += 1
    return rows

pages = fetch_all_pages(raw_users=1, raw_sprints=1)

# Parse multiselect fields
for p in pages:
    if p.get("species"):
        p["species"] = json.loads(p["species"])
```

---

## Postman / Insomnia Setup

1. Import `external-data-api.yaml` (OpenAPI 3.0.3 — both tools support this format natively).
2. Set the `siteUrl` variable to your WordPress installation URL.
3. Set `key` to your API key in the collection-level variables.
4. All examples in the YAML file are importable as saved requests.
