# Postia Social Publisher

Postia Social Publisher lets Claude write, schedule and publish social media posts through your Postia account. It connects to the Postia MCP server at `https://mcp.postia.app/`, so Claude can work with the social accounts you already connected in Postia.

## What it can do

- Create posts and drafts for your connected channels, and attach pictures and videos.
- Schedule or publish posts to your social accounts.
- Delete posts, including removing them from the networks.
- Create public preview links for posts.
- Check your channels, publishing history and delivery results.

The bundled skill, `postia`, tells Claude how to use these tools.

## Setup

1. Create a Postia account at https://postia.app and connect at least one social channel.
2. Install the plugin in Claude Code:

   ```
   /plugin install postia --marketplace kvlkstudio/postia-ai-plugins
   ```
3. Sign in to Postia when Claude asks for access.

Claude asks before it publishes or deletes anything, so you can review each action first.

## Help

- Documentation: https://postia.app/help/ai/
- Support: https://postia.app/help/
- Privacy policy: https://postia.app/privacy/
