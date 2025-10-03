# Immunefi API Python Tools

A comprehensive Python library that provides programmatic access to Immunefi bug bounty program information. This collection of tools allows security researchers, developers, and analysts to query, filter, and analyze bug bounty programs from the Immunefi platform.

## Installation & Setup

```bash
# Make sure you have the required dependencies
pip install httpx
```

The tools are designed to work within an async environment and should be imported as needed:

```python
import asyncio
from tools.immunefi import (
    search_program,
    search_github_repos,
    search_updated_recently,
    search_updated_after_date,
    filter_by_bounty,
    filter_by_language,
    filter_by_ecosystem,
    get_program_assets,
    get_max_bounty,
    get_launch_date,
    get_updated_date,
    get_rewards,
    get_impacts,
    get_tags,
    get_all_project_ids,
    get_available_fields,
    get_field_values,
    get_program_details,
    is_kyc_required,
    chain_tools
)
```

## Available Tools

### Program Discovery

#### `search_program(query: str)`

Search for bug bounty programs by name, ID, slug, or tags.

```python
# Find programs related to "Ethereum"
result = await search_program("Ethereum")
```

#### `get_all_project_ids()`

Retrieve all available project IDs from the Immunefi database.

```python
result = await get_all_project_ids()
```

#### `get_available_fields()`

List all available data fields returned by the Immunefi API.

```python
result = await get_available_fields()
```

### Program Information

#### `get_program_assets(project_ids: List[str])`

Get assets in scope for specific programs.

```python
result = await get_program_assets(["0x", "aave"])
```

#### `get_max_bounty(project_ids: List[str])`

Get the maximum bounty amount for specific programs.

```python
result = await get_max_bounty(["0x", "aave"])
```

#### `get_launch_date(project_ids: List[str])`

Get the launch date for specific programs.

```python
result = await get_launch_date(["0x", "aave"])
```

#### `get_updated_date(project_ids: List[str])`

Get the last updated date for specific programs.

```python
result = await get_updated_date(["0x", "aave"])
```

#### `is_kyc_required(project_ids: List[str])`

Check if KYC is required for specific programs.

```python
result = await is_kyc_required(["0x", "aave"])
```

#### `get_rewards(project_ids: List[str])`

Get detailed reward information for specific programs.

```python
result = await get_rewards(["0x", "aave"])
```

#### `get_impacts(project_ids: List[str])`

Get impact information for specific programs.

```python
result = await get_impacts(["0x", "aave"])
```

#### `get_tags(project_ids: List[str])`

Get tags (product type, ecosystem, program type, language) for specific programs.

```python
result = await get_tags(["0x", "aave"])
```

#### `get_program_details(project_ids: List[str])`

Get complete detailed information for specific programs.

```python
result = await get_program_details(["0x", "aave"])
```

### Filtering & Analysis

#### `filter_by_bounty(min_bounty: int = 0, max_bounty: Optional[int] = None, project_ids: Optional[List[str]] = None)`

Filter programs by bounty amount range.

```python
# Find programs with bounties between $10,000 and $100,000
result = await filter_by_bounty(min_bounty=10000, max_bounty=100000)

# Filter from an array of project_ids by bounty amount
result = await filter_by_bounty(min_bounty=50000, project_ids=["0x", "aave"])
```

#### `filter_by_language(project_ids: List[str], language: str)`

Filter programs by programming language.

```python
# Find programs using Rust
result = await filter_by_language(project_ids=["0x", "aave", "compound"], language="rust")
```

#### `filter_by_ecosystem(project_ids: List[str], ecosystem: str)`

Filter programs by ecosystem (DeFi, NFTs, etc.).

```python
# Find DeFi programs
result = await filter_by_ecosystem(project_ids=["0x", "aave", "compound"], ecosystem="defi")
```

#### `search_updated_recently(days: Optional[int] = None, months: Optional[int] = None, project_ids: Optional[List[str]] = None)`

Find programs updated within a specific timeframe.

```python
# Find programs updated in the last 7 days
result = await search_updated_recently(days=7)

# Find programs updated in the last 3 months
result = await search_updated_recently(months=3)

# Filter from an array of project_ids
result = await search_updated_recently(days=30, project_ids=["0x", "aave"])
```

#### `search_updated_after_date(date: str, project_ids: Optional[List[str]] = None)`

Find programs updated after a specific date.

```python
# Find programs updated after January 1, 2024
result = await search_updated_after_date("2024-01-01")
```

#### `get_field_values(project_ids: List[str], field_name: str)`

Get the value of a specific field for given project IDs.

```python
# Get the "maxBounty" field for specific projects
result = await get_field_values(["0x", "aave"], "maxBounty")
```

### GitHub Repository Discovery

#### `search_github_repos(project_ids: List[str])`

Search for GitHub repositories associated with specific protocols.

```python
result = await search_github_repos(["0x", "aave"])
```

### Example: High-Value, Recently Updated Programs with GitHub Repositories

```python
async def find_high_value_recent_repos():
    # Get projects updated in the past 7 days
    response = await search_updated_recently(days=7)
    project_ids = [p["id"] for p in response["result"]["matching_programs"]]

    # Filter them by bounty size (only programs with >$100,000)
    response = await filter_by_bounty(min_bounty=100000, project_ids=project_ids)
    project_ids = [p["id"] for p in response["result"]["matching_programs"]]

    # Get their GitHub repositories
    response = await search_github_repos(project_ids)
    return response
```

### Advanced Tool Chaining

#### `chain_tools(pipeline: List[Dict[str, Any]])`

Chain multiple tool calls together for complex multi-step operations.

```python
# Find GitHub repos for high-value, recently updated programs
result = await chain_tools([
    {
        "tool": "search_updated_recently",
        "args": {"days": 7},
        "output_var": "recent_projects"
    },
    {
        "tool": "filter_by_bounty",
        "args": {"min_bounty": 100000, "project_ids": "$recent_projects.result.matching_programs[*].id"},
        "output_var": "high_value_recent_projects"
    },
    {
        "tool": "search_github_repos",
        "args": {"project_ids": "$high_value_recent_projects.result.matching_programs[*].id"},
        "output_var": "repos"
    }
])
```

## Tool Chaining Examples

### Variable References in Chain Tools

In the `chain_tools` pipeline, you can reference outputs from previous steps using the `$` syntax:

- `$variable_name` - Access the full result of a variable
- `$variable_name.field` - Access a specific field
- `$variable_name.subfield[*].field` - Extract a field from each item in an array
- `$item.field` - Access fields within `for_each` loops

### Example 1: Find GitHub repos for high-value, recently updated programs

```python
async def find_high_value_recent_repos_chain():
    response = await chain_tools([
        # Get projects updated in the past 7 days
        {
            "tool": "search_updated_recently",
            "args": {"days": 7},
            "output_var": "recent_projects"
        },
        # Filter them by bounty size
        {
            "tool": "filter_by_bounty",
            "args": {"min_bounty": 100000, "project_ids": "$recent_projects.result.matching_programs[*].id"},
            "output_var": "high_value_projects"
        },
        # Get their GitHub repositories
        {
            "tool": "search_github_repos",
            "args": {"project_ids": "$high_value_projects.result.matching_programs[*].id"},
            "output_var": "github_repos"
        }
    ])
    return response['final_step']['result']
```

### Example 2: Filter protocols by programming language, then get assets

```python
    response = await chain_tools([
      {
        "tool": "get_all_project_ids",
        "args": {},
        "output_var": "defi_programs"
      },
      {
        "tool": "filter_by_language",
        "args": {"project_ids": "$defi_programs.result.project_ids[*].id", "language": "rust"},
        "output_var": "rust_programs"
      },
      {
        "tool": "get_program_assets",
        "args": {"project_ids": "$rust_programs.result.matching_programs[*].id"},
        "output_var": "assets"
      }
    ])
```

## Pipeline Structure

A pipeline is a list of steps, where each step is a dictionary with:

| Field | Required | Description |
|-------|----------|-------------|
| `tool` | ✓ | Name of the tool to call |
| `args` | ✓ | Arguments to pass to the tool |
| `output_var` | ✗ | Variable name to store results for later steps |
| `for_each` | ✗ | Execute tool once per item in a list |

## Variable References

Use `$variable_name` syntax to reference outputs from previous steps:

### Basic Reference

```json
"$projects.result.count"
```

Accesses: `variables['projects']['result']['count']`

### Array Extraction `[*]`

```json
"$projects.result.matching_programs[*].id"
```

Extracts the `id` field from each item in the array.

### Item Reference (in `for_each`)

```json
"$item.id"
```

References the current item when iterating with `for_each`.

## Response Format

All tools return structured JSON objects with the following patterns:

- Successful responses: `{"result": {...}}`
- Error responses: `{"error": "error message"}`
- List responses: `{"result": [...]}`
- Tool chain responses: `{"success": true, "final_step": {...}}`

For tools that process multiple projects, the result typically includes arrays of objects with `project_id` fields and relevant data or error information.

## Caching

The tools use a 6-hour cache for the Immunefi API data to:

- Reduce API calls
- Improve performance
- Provide consistent data during a session

## 🤝 Contributing

Contributions are welcome! If you have ideas for improvements or feature requests:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 🐛 Issues & Support

If you encounter any issues or have questions:

- Open an issue in the repository

## 📄 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- Immunefi for providing the public API that makes this tool possible
