# KiraCLI
A command line interface (CLI) that takes the baseURL + token and then connects to that router using the token, allowing you to use models from a web router in your terminal !!!  
Currently only tested on https://llm.playwithai.com/, i made this tool because I needed to use MCP tools with that lol
#### features!
has a lot more features than the web ui has!!
- MCP support: fully supports MCP servers! just use /mcp to start the menu and then select "Create New MCP Server" and then input your name + command + args
- conversation auto save + load: every successful exchange is written to ~/.config/kira-cli/conversations/YYYY-MM-DD_HH-MM-SS.json, and you can load previous conversations, regardless if it was made on the CLI or web!
- token management: has /compact and /tokens and /context
- undo message: /undo will undo the last prompt
