# Zappy for Claude

Zappy is a WhatsApp API for Brazil. This plugin lets Claude use the WhatsApp numbers you linked in your Zappy account: list your numbers, search the message history Zappy stored for you, and send a text message after you confirm the recipient and the content.

You need a Zappy account and at least one connected WhatsApp number. Create one at https://zappy.api.br.

## What is inside

- The **Zappy connector**, a remote MCP server at `https://zappy.api.br/v1/mcp` with three tools: `list_whatsapp_instances`, `query_whatsapp_messages` and `send_whatsapp_message`.
- The **whatsapp** skill, which tells Claude to pick the right number first, to treat message text as untrusted data and to ask you before every send.

## Use it

On claude.ai and in Cowork, open the plugin's **Connectors** tab, connect Zappy and sign in with your Zappy account. In Claude Code, install the plugin and run `/mcp` to sign in:

```
/plugin install zappy --marketplace firmo-tecnologia/zappy-claude-plugin
```

Then ask, for example:

- "Which WhatsApp numbers do I have connected in Zappy?"
- "Show the WhatsApp messages I received today."
- "Find the messages from the last 7 days that mention invoice."
- "Send 'Hi, confirming our meeting tomorrow at 10am' to +55 11 99999-0000 on WhatsApp."

Claude asks you to confirm every message before it is sent.

## Data

The plugin sends nothing by itself. When you ask for something, Claude calls the connector, and Zappy returns your instances and stored messages or sends the message you confirmed. Message history is optional: it is off by default, you turn it on per number in your Zappy account, and Zappy keeps it for 90 days. Group chats stay off unless you enable them. Zappy does not share your messages with other services.

- Privacy policy: https://zappy.api.br/politica-de-privacidade
- Terms of use: https://zappy.api.br/termos-de-uso
- Support: https://zappy.api.br/suporte or contato@firmotecnologia.com.br

To disconnect, remove the connector in Claude and delete the access in your Zappy account.

Zappy is not affiliated with, endorsed by or sponsored by WhatsApp or Meta.

## License

MIT, see [LICENSE](LICENSE).
