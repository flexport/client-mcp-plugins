# Flexport for Gemini Enterprise

Track Flexport shipments in Gemini Enterprise. Ask about shipment status, arrival dates, and
exceptions using your existing Flexport account.

## Prerequisites

- An active Flexport account with [permission to track shipments](https://apidocs.flexport.com/v3/tag/Permissions/).
- MCP enabled by a Flexport admin in [Business Profile → Integrations → MCP Connection](https://app.flexport.com/integrations/mcp-connection).
- A Gemini Enterprise app with the Flexport connector enabled.

## Connect to Flexport

Open your Gemini Enterprise app and sign in to Flexport when prompted. You can only look up
shipments that your Flexport account already has permission to see.

If Flexport isn't available in your app, your Gemini Enterprise administrator can add the
[Custom MCP connector](https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server)
using `https://mcp.flexport.com/mcp` over Streamable HTTP. This setup also requires a Flexport
OAuth client ID and secret configured for Gemini Enterprise. If you need help with OAuth setup,
contact your Flexport account team.

## Sample prompts

- “What's the current status of shipment `<FLEX-ID>`, and when is it expected at its final destination?”
- “When is shipment `<shipment name>` expected to arrive at the destination port?”
- “Are there any exceptions on shipment `<FLEX-ID>`?”

## Documentation

- [Flexport MCP setup](https://apidocs.flexport.com/v3/tag/Setup/)
- [Shipment tracking tool reference](https://apidocs.flexport.com/v3/tag/MCP-Tools#operation/track_shipment)

## License

This package is licensed under [Apache License 2.0](LICENSE). Access to the hosted MCP server is
governed separately by the [Flexport Software Visibility Terms and Conditions](https://www.flexport.com/terms-and-conditions/software-visibility-terms-and-conditions/).
