# unacasa.es plugin for Claude

The Claude plugin of [unacasa.es](https://unacasa.es): the public facts of every property in Spain and an estimate of its sale value and rent. The plugin installs two parts:

- the **unacasa connector**, the MCP server `https://mcp.unacasa.es/mcp` (14 tools that only read data);
- the skill **property-data**, the method to use the tools correctly.

The plugin is in [`plugins/unacasa`](plugins/unacasa). Its [README](plugins/unacasa/README.md) gives the example questions, the tools, the limits and the data that the plugin sends.

## Install

In Claude Code:

```
claude plugin marketplace add unacasa/claude-plugin
claude plugin install unacasa@unacasa
```

In Claude (chat) and Cowork: add the plugin from the plugin directory when it is listed there, then connect the unacasa connector on the page of the plugin.

## More

- The API and MCP clients, the configurations for other assistants, GIS integrations and examples: https://github.com/unacasa/integrations
- Documentation: https://unacasa.es/developers/en/
- Privacy policy: https://unacasa.es/privacidad/en/
- Support: https://unacasa.es/soporte/en/ or hola@unacasa.es

## Licence

The files of this repository: MIT (see `LICENSE`). The data that the tools return stays under the terms of unacasa.es and the licence of each source, which each answer names.
