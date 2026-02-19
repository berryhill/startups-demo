# MCP Tool Usage for Research Assistant

## Web Search with DuckDuckGo MCP

Use the `ddg-search` MCP server for all web research:

### Search for Information
```
Tool: ddg-search.search
Arguments:
{
  "query": "your search query here",
  "max_results": 10
}
```

### Fetch Web Page Content
```
Tool: ddg-search.fetch_content
Arguments:
{
  "url": "https://example.com/page-to-fetch"
}
```

## Research Workflow

1. **Initial Search**: Use broad search terms to identify competitors
   ```
   ddg-search.search({ "query": "[problem space] competitors solutions", "max_results": 10 })
   ```

2. **Deep Dive**: Fetch detailed content from competitor websites
   ```
   ddg-search.fetch_content({ "url": "https://competitor.com/about" })
   ```

3. **Pricing Research**: Search for pricing information
   ```
   ddg-search.search({ "query": "[competitor name] pricing plans cost", "max_results": 5 })
   ```

4. **Feature Research**: Search for feature comparisons
   ```
   ddg-search.search({ "query": "[competitor name] features capabilities", "max_results": 5 })
   ```

5. **Market Research**: Search for market analysis
   ```
   ddg-search.search({ "query": "[problem space] market size trends 2024 2025", "max_results": 5 })
   ```

## Best Practices

1. **Use specific search queries** - More specific queries yield better results
2. **Verify information** - Cross-reference facts from multiple sources
3. **Cite sources** - Always include URLs in your sources section
4. **Fetch full content** - Use fetch_content for detailed competitor analysis
5. **Search iteratively** - Start broad, then narrow down based on findings

## Do NOT Use

- Do NOT use ddg-search to access GitHub repositories
- Do NOT use ddg-search for private or internal company information
- Use GitHub MCP for any GitHub-related research
