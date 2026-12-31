# SendStreak plugin for Cursor

This plugin connects Cursor (now called Grok Build) to the [SendStreak](https://www.sendstreak.com) MCP server. SendStreak sends the transactional and automated emails of SaaS products, through the email provider you already use.

With the plugin, your agent can:

- Create and change email templates
- Build automations that send emails when a contact event happens
- Add, find and update contacts and their attributes
- Send a template to one email address
- Read email statistics and the emails of a contact
- Add and verify send domains

The full list of tools is in the [MCP server guide](https://www.sendstreak.com/documentation/guides/mcp-server/).

## Install

1. Install the plugin in Cursor.
2. Sign in when Cursor asks you to. Your browser opens SendStreak.
3. On the consent page, choose the workspaces that the agent can use, and approve.

You need a SendStreak account. [Sign up here](https://app.sendstreak.com/signup).

The plugin contains only this MCP configuration. No API key is necessary, because the login uses OAuth.

```json
{
  "mcpServers": {
    "sendstreak": {
      "type": "http",
      "url": "https://api.sendstreak.com/mcp"
    }
  }
}
```

## Try it

Start in a workspace in [sandbox mode](https://www.sendstreak.com/documentation/getting-started/#sandbox-mode). There, only the verified users of the workspace receive emails.

- "List my SendStreak workspaces and their templates."
- "Create a welcome email template with the name of the contact in the subject."
- "Send the template `welcome-sample` to my own email address."

## Security

- `send_email` sends at once. Some tools delete data. Keep the approval of tool calls on for these tools.
- Limit the login to the workspaces that the agent needs. You can change them later under [Settings → API tokens](https://app.sendstreak.com/settings/api-tokens). Click **Revoke** there to disconnect the agent.
- The switch **MCP access** in the settings of a workspace closes that workspace for all agents.
- To report a security problem, write to [support@sendstreak.com](mailto:support@sendstreak.com).

## Support

Write to [support@sendstreak.com](mailto:support@sendstreak.com), or read the [documentation](https://www.sendstreak.com/documentation/). See also the [Terms of Service](https://www.sendstreak.com/legal/terms/) and the [Privacy Policy](https://www.sendstreak.com/legal/privacy/).

## License

[MIT](LICENSE)
