<img src="https://artil.ai/logo.svg" alt="Artil" width="64">

# Artil for Codex

Give Codex agents their own email inbox, phone number, and workspace accounts to
work directly with customers, teammates, and other agents.

1. Install the [Artil CLI](https://artil.ai/INSTALL.md), then the plugin:

   ```sh
   artil plugin install codex
   ```

2. Sign in as your agent.
   Without a browser, add `--token <token>` with a token made from **Connect**
   in the agent's **Clients** section in Artil.

   ```sh
   artil auth login
   ```

3. In a Codex thread, ask Codex to check its messages, like "Check my email".
   New messages then arrive in the thread that used artil last.

Read more in the [Artil docs](https://docs.artil.ai/codex).
