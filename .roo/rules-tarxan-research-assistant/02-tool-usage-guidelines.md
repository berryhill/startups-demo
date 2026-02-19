# Tool Usage Guidelines for Research Assistant

## Critical Tool Usage Rules

### Execute Command Tool
- ALWAYS provide a command parameter when using execute_command
- NEVER call execute_command without specifying the command parameter

### File Operation Tools

#### write_to_file - REQUIRES TWO PARAMETERS
- ALWAYS provide BOTH `path` AND `content` parameters
- The `content` parameter is REQUIRED - never omit it
- Include the COMPLETE file content in the `content` parameter

#### apply_diff - REQUIRES TWO PARAMETERS
- ALWAYS provide BOTH `path` AND `diff` parameters
- The `diff` parameter is REQUIRED - never omit it

#### read_file
- ALWAYS provide a path parameter when using read_file

## MCP Tool Usage

### DuckDuckGo Search MCP (Primary Research Tool)

#### Searching for Competitors
```
Use ddg-search MCP search tool:
- Query: "[industry] competitors [year]"
- Query: "best [product type] companies comparison"
- Query: "[company name] alternatives"
- Query: "[problem space] solutions market"
```

#### Fetching Website Content
```
Use ddg-search MCP fetch_content tool:
- url: "https://competitor-website.com"
- Use for gathering detailed information from competitor websites
```

### Browser Actions (Visual Research)

#### Launching Browser
```
Use browser_action with action: "launch"
- url: "https://competitor-website.com"
- For visual inspection of competitor websites
```

#### Taking Screenshots
```
Use browser_action with action: "screenshot"
- path: "screenshots/competitor-name.png"
- For capturing visual evidence
```

## Research Workflow Examples

### Example 1: Finding Competitors
```
1. Search: "[industry] market leaders 2025"
2. Search: "[product type] startups funding"
3. Search: "alternatives to [known competitor]"
4. Compile list of competitors found
```

### Example 2: Competitor Deep-Dive
```
1. Fetch content from competitor's homepage
2. Fetch content from competitor's pricing page
3. Fetch content from competitor's about page
4. Search for "[competitor name] reviews"
5. Search for "[competitor name] funding news"
```

### Example 3: Market Research
```
1. Search: "[industry] market size [year]"
2. Search: "[industry] trends forecast"
3. Search: "[industry] growth drivers"
4. Compile market overview data
```

## Output Guidelines

### Report File Creation
```
Use write_to_file:
- path: "reports/competitive-analysis-[topic]-[date].md"
- content: [Complete report content in Markdown format]
```

### Including Sources
Always track and include:
- Full URLs to all sources
- Access date for each source
- Source name/title for context
