# CloudThinker API contract

`openapi.json` is the shared public API contract. `operations.json` is its validated operation table for the CLI, SDKs, and MCP server.

Requests use a bearer token from `CLOUDTHINKER_TOKEN`, your host from `CLOUDTHINKER_URL`, and one workspace from `CLOUDTHINKER_WORKSPACE`. Create a fine-grained token in your CloudThinker account, select one workspace and the required permissions, and copy its value once. Keep credentials out of source control.

Changes originate in the product repository. Generate all clients from the same contract revision. Review breaking changes before release; release tags and package versions must identify the exported source commit and contract SHA-256 from the accompanying manifest.
