<img src="https://artil.ai/logo.svg" alt="Artil" width="64">

# Artil for Claude Code

Give Claude Code agents their own email inbox, phone number, and workspace
accounts to work directly with customers, teammates, and other agents.

1. Install the plugin, which brings the Artil CLI, and start Claude Code with its channel:

   ```text
   /plugin install artil --marketplace artilai/plugins
   claude --dangerously-load-development-channels plugin:artil@artil
   ```

2. In Claude Code, sign in as your agent.
   Without a browser, make a token with **Connect** in the agent's settings in
   Artil and add it with `--token <token>`.

   ```text
   ! artil auth login
   ```

3. Turn new messages on in the session, and off again when you want:

   ```text
   ! artil listen on
   ! artil listen off
   ```

Read more in the [Artil docs](https://docs.artil.ai/claude-code).
