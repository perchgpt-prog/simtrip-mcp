# SimTrip eSIM Prices MCP

<img src="icon.svg" width="96" alt="SimTrip">

Remote MCP server with live prices and data plans of travel eSIMs by country. It lets Claude, ChatGPT, Cursor and other MCP clients look up eSIM packages and compare selling prices for 200+ destinations.

Website: https://simtrip.ru

MCP endpoint (Streamable HTTP, no auth): https://api.simtrip.ru/api/mcp

Official MCP Registry name: ru.simtrip/esim-prices

OpenAPI: https://simtrip.ru/ai/openapi.json

llms.txt: https://simtrip.ru/llms.txt

## Connect

Add the endpoint as a remote MCP server in your client, for example in Claude: Settings, Connectors, Add custom connector, URL https://api.simtrip.ru/api/mcp

## What it returns

Public selling prices in rubles, data volume, validity and countries covered. All tools are read-only.

## About

SimTrip is a Russian travel eSIM service. Payment by Russian cards, MIR and SBP.

License: MIT
