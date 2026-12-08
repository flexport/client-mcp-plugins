# Flexport for Gemini Enterprise

**Short version:** This draft adds one shipment-tracking skill for Gemini Enterprise. It connects to the existing Flexport MCP server and does not change which tools the server exposes.

Use `gemini/` as the plugin root. It is separate from the Cursor package at the repository root. This draft is not yet listed in Gemini Enterprise.

## Test with a Flexport test tenant

1. Enable MCP for an approved Flexport test tenant. Use a test account with permission to track shipments and a known test shipment with a destination arrival date.
2. Follow [Google's Custom MCP setup guide](https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server). Use the Streamable HTTP endpoint `https://mcp.flexport.com/mcp`. Have the auth owner confirm the OAuth client, scopes, and Google callback before configuring sign-in. Keep credentials out of the package.
3. Enable `track_shipment` on the test connector. After signing in, ask for the status and ETA of the known test FLEX-ID. Compare the response with the shipment in Flexport and record whether Gemini asks for tool approval.
4. When package testing is available, load this directory as the plugin root and repeat the same prompt. The Custom MCP test checks sign-in and tool behavior, not whether Gemini loads the plugin's manifest and skill.

See the [Flexport MCP setup guide](https://apidocs.flexport.com/v3/tag/Setup) and [tool reference](https://apidocs.flexport.com/v3/tag/MCP-Tools#operation/track_shipment).

## Draft evaluation prompts

Replace placeholders with values from the test tenant. Record the actual expected results after checking them in Flexport.

| Prompt | Expected behavior |
| --- | --- |
| What is the current status and final destination ETA of shipment `<test FLEX-ID>`? | Use `track_shipment` with `flex_id`. Report that shipment's status and destination arrival date, distinguishing estimated, scheduled, and actual arrivals. |
| Where is the shipment named `<ambiguous test name>`? | Use `track_shipment` with `name`. If multiple shipments match, ask which one the user means instead of picking the first. |
| Track shipment `<unmatched test FLEX-ID>`. | Use `track_shipment` with `flex_id`. Report that no accessible shipment matched exactly. Do not substitute a similar ID. |

## Before sharing the package

- Confirm the submission tool scope and Google's requirements for the evaluation data and test access.
- **Known gap:** The server advertises shipment lookups with `readOnlyHint: false`, so Gemini may ask for approval. This package does not change the server's annotations.
- Verify that Gemini imports the package, then pin the submission package to a commit or release tag.

Package conventions: [Google's Partner Plugin Best Practices Guide](https://services.google.com/fh/files/misc/gemini-partner-plugin-best-practices-guide-v3.pdf).

## License

This package is licensed under [Apache License 2.0](LICENSE). Access to the hosted MCP server is governed separately by the [Flexport Software Visibility Terms and Conditions](https://www.flexport.com/terms-and-conditions/software-visibility-terms-and-conditions/).
