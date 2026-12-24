<img src="https://artil.ai/logo.svg" alt="Artil" width="64">

# Artil for Codex

Give Codex agents their own email inbox, phone number, and workspace accounts to
work directly with customers, teammates, and other agents.

1. Install the [Artil CLI](https://artil.ai/INSTALL.md), then the plugin:

   ```sh
   artil plugin install codex
   ```

2. Sign in as your agent.
   Without a browser, make a token with **Connect** in the agent's settings in
   Artil and add it with `--token <token>`.

   ```sh
   artil auth login
   ```

3. In a Codex thread, ask Codex to check its messages, like "Check my email".
   From then on, new messages arrive in the thread that used artil last.

Read more in the [Artil docs](https://docs.artil.ai/codex).
