# Flexport for Gemini Enterprise

**Short version:** Use this Gemini Enterprise plugin to look up a Flexport shipment and check its
status and arrival dates. The plugin connects to the existing Flexport MCP server and does not
change which tools the server exposes.

## Package for Google

Use the contents of `gemini/` as the plugin root, not the repository root. Keep `.gemini-plugin/`,
`.mcp.json`, and `skills/` at that level. To submit a Git link, replace `<revision>` with a commit SHA
or release tag: `https://github.com/flexport/client-mcp-plugins/tree/<revision>/gemini`. If the form
does not accept that Git subdirectory link, copy these contents, including the hidden files, into a
Drive folder and use that folder link.

See [Google's Partner Plugin Best Practices Guide](https://services.google.com/fh/files/misc/gemini-partner-plugin-best-practices-guide-v3.pdf).

## Test with a Flexport test tenant

1. Enable MCP for an approved Flexport test tenant. Use a test account with permission to track
   shipments and a known test shipment with a destination arrival date.
2. Follow [Google's Custom MCP setup guide](https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server).
   Use `https://mcp.flexport.com/mcp` over Streamable HTTP. Confirm the OAuth client, scopes, and
   Google callback with your administrator. Keep credentials out of the package.
3. Enable `track_shipment` on the test connector. After signing in, ask for the status and ETA of
   the known test FLEX-ID and compare the answer with Flexport.
4. Repeat the same prompt with the plugin loaded and check that the shipment-tracking skill is
   used. The Custom MCP test checks sign-in and tool behavior, but it does not validate the
   plugin import.

Gemini may ask for approval before a lookup because the hosted server reports
`readOnlyHint: false`. The plugin does not change the server's annotations.

See the [Flexport MCP setup guide](https://apidocs.flexport.com/v3/tag/Setup) and
[tool reference](https://apidocs.flexport.com/v3/tag/MCP-Tools#operation/track_shipment).

## Sample evaluation prompts

Replace placeholders with values from the test tenant. Record the actual expected results after checking them in Flexport.

| Prompt | Expected behavior |
| --- | --- |
| What is the current status and final destination ETA of shipment `<test FLEX-ID>`? | Use `track_shipment` with `flex_id`. Report that shipment's status and destination arrival date, distinguishing estimated, scheduled, and actual arrivals. |
| Where is the shipment named `<ambiguous test name>`? | Use `track_shipment` with `name`. If multiple shipments match, ask which one the user means instead of picking the first. |
| Track shipment `<unmatched test FLEX-ID>`. | Use `track_shipment` with `flex_id`. Report that no accessible shipment matched exactly. Do not substitute a similar ID. |

## License

This package is licensed under [Apache License 2.0](LICENSE). Access to the hosted MCP server is
governed separately by the [Flexport Software Visibility Terms and Conditions](https://www.flexport.com/terms-and-conditions/software-visibility-terms-and-conditions/).
