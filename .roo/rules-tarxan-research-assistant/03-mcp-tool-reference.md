# MCP Tool Reference for Research Assistant

## Available MCP Servers

### DuckDuckGo Search MCP Server (ddg-search)

This is your primary research tool for web searches and content retrieval.

#### Tool 1: search

**Purpose**: Search the web for information about competitors, markets, and trends.

**Usage**:
```
oc_mcp--ddg___search--search
Arguments:
  - query: (required) The search query string
  - max_results: (optional) Maximum number of results to return, default is 10
```

**Example Searches for Competitive Analysis**:

```
# Finding competitors
query: "project management software competitors 2025"
query: "alternatives to Asana project management"
query: "best project management tools comparison"

# Market sizing (TAM/SAM/SOM)
query: "project management software market size 2025"
query: "project management TAM SAM SOM analysis"
query: "enterprise software market forecast CAGR"

# Company research
query: "Monday.com company overview funding"
query: "Notion pricing plans 2025"
query: "ClickUp features reviews"

# Industry trends
query: "project management software trends 2025"
query: "remote work collaboration tools growth"
```

#### Tool 2: fetch_content

**Purpose**: Retrieve and parse content from a specific webpage URL.

**Usage**:
```
oc_mcp--ddg___search--fetch_content
Arguments:
  - url: (required) The webpage URL to fetch content from
```

**Example Usage for Competitor Research**:

```
# Pricing pages
url: "https://asana.com/pricing"
url: "https://monday.com/pricing"

# About/Company pages
url: "https://notion.so/about"
url: "https://clickup.com/about-us"

# Product/Features pages
url: "https://trello.com/features"
url: "https://basecamp.com/how-it-works"
```

## Research Workflow with MCP Tools

### Step 1: Discover Competitors
```
1. Search: "[industry] market leaders 2025"
2. Search: "[product type] competitors comparison"
3. Search: "best [solution type] companies"
4. Search: "alternatives to [known competitor]"
```

### Step 2: Market Sizing
```
1. Search: "[industry] market size TAM 2025"
2. Search: "[industry] market forecast CAGR"
3. Search: "[industry] serviceable addressable market"
4. Search: "[industry] market research report"
```

### Step 3: Competitor Deep-Dive
For each competitor discovered:
```
1. fetch_content: "[competitor website]/about"
2. fetch_content: "[competitor website]/pricing"
3. fetch_content: "[competitor website]/features"
4. Search: "[competitor name] funding investors"
5. Search: "[competitor name] reviews customers"
```

### Step 4: Industry Trends
```
1. Search: "[industry] trends 2025"
2. Search: "[industry] disruption technology"
3. Search: "[industry] regulatory changes"
4. Search: "[industry] growth drivers"
```

## Browser Actions (Alternative for Visual Research)

When you need to visually inspect a website:

### Launch Browser
```
action: "launch"
url: "https://competitor-website.com"
```

### Take Screenshot
```
action: "screenshot"
path: ".reports/screenshots/competitor-name-page.png"
```

### Navigate and Click
```
action: "click"
coordinate: "x,y@WIDTHxHEIGHT"
```

## Best Practices

1. **Start with broad searches**, then narrow down
2. **Use multiple search queries** for comprehensive coverage
3. **Fetch content from official sources** first (company websites)
4. **Verify information** across multiple sources
5. **Track all URLs** for the Sources section
6. **Use fetch_content** for detailed page analysis
7. **Use browser_action** when visual context is important

## Common Search Query Patterns

| Research Need | Query Pattern |
|---------------|---------------|
| Find competitors | "[product/service] competitors [year]" |
| Market size | "[industry] market size TAM [year]" |
| Company info | "[company name] overview funding revenue" |
| Pricing | "[company name] pricing plans [year]" |
| Reviews | "[company name] reviews ratings" |
| Trends | "[industry] trends forecast [year]" |
| Comparisons | "[product A] vs [product B] comparison" |
| News | "[company name] news announcements [year]" |

## Error Handling

If a search returns limited results:
1. Try alternative keywords
2. Use broader search terms
3. Search for specific company names
4. Try different query structures

If fetch_content fails:
1. Check if URL is accessible
2. Try alternative pages on the same site
3. Use browser_action as fallback
4. Note the limitation in the report
