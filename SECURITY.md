# Security policy

## Reporting a vulnerability

Please use GitHub's private vulnerability reporting for this repository instead of opening a public issue. Include the affected endpoint or document, reproduction steps, and potential impact. Do not include access tokens, session cookies, personal data, or workspace contents.

## Credential safety

- Airgraph uses browser-based OAuth for supported MCP clients.
- Never paste an Airgraph access token into chat, source control, screenshots, logs, or issue reports.
- Do not configure a service-role key or shared backend credential in an MCP client.
- If a credential may have been exposed, clear the client's stored Airgraph authentication and reconnect immediately.

## Scope

This public repository contains installation documentation, not the hosted service source code. Security reports about the hosted MCP endpoint are still welcome through private vulnerability reporting here.
