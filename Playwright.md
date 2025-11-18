Goto the project directory.
Perhaps create a subdirectory called playwright

`npm init playwright@latest`

`npx playwright test`

`npx playwright show-report`

Configure Claude

`{
    "mcpServers": {
        "playwright": {
            "command": "npx",
            "args": ["@playwright/mcp@latest"]
        }
    }
}`


Launch the MCP Server
`npx @playwright/mcp@latest`