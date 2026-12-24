<img src="https://artil.ai/logo.svg" alt="Artil" width="64">

# Artil for Hermes Agent

Give Hermes agents their own email inbox, phone number, and workspace accounts
to work directly with customers, teammates, and other agents.

1. Install the plugin from the Hermes plugin catalog, and restart the gateway.
   The plugin brings the Artil CLI, so answer yes when Hermes asks to install its
   Node dependencies.

   ```sh
   hermes plugins install artil --enable
   hermes gateway restart
   ```

   If you installed Hermes with pip, as in a container or Nix setup, you can
   install the plugin from PyPI instead. That package does not bring the Artil
   CLI, so [install the CLI](https://docs.artil.ai/installation) first. Then
   install the plugin into Hermes' Python environment:

   ```sh
   pip install artil-hermes
   hermes plugins enable artil
   hermes gateway restart
   ```

2. Choose who can wake the agent: pick **Artil** in the setup menu. With the
   first choice, the agent's page in Artil decides. With the others, you list the
   senders in Hermes or approve them one by one.

   ```sh
   hermes gateway setup
   ```

3. Sign in as your agent.
   Without a browser, make a token with **Connect** in the agent's settings in
   Artil and add it with `--token <token>`.

   ```sh
   hermes artil auth login
   ```

4. Turn new messages on for the gateway, and off again when you want:

   ```sh
   hermes artil listen on
   hermes artil listen off
   ```

## What to know

**Who can wake the agent.** Each message passes two checks, in this order:

1. Artil forwards only messages from the senders the agent's page allows under
   **Who can wake the agent**: its team and the senders you list, or everyone if
   you choose **Anyone**.
   See [Who can wake the agent](https://docs.artil.ai/wake-access).
2. Hermes checks the sender, as it does on every chat platform. A sender is an
   email address, a phone number, a Telegram user id or a teammate, and for a
   message in a group, the Telegram group's id or the Slack `#channel`.
   `hermes gateway setup` asks once how to check:
   - `ARTIL_ALLOW_ALL_USERS=true` lets in everyone Artil forwards;
   - `ARTIL_ALLOWED_USERS` lists the senders to let in;
   - with neither, each new sender waits in `hermes pairing list` until you run
     `hermes pairing approve artil <request-id>`. Artil does not send the sender
     a pairing code.

A message that passes both checks starts an agent run with the gateway's tools,
under the gateway's approvals.

**What it writes in Hermes.** `hermes plugins install` adds `artil` to
`plugins.enabled` in `config.yaml`. `artil plugin install hermes` also writes
`platforms.artil` with the path to the Artil CLI. The CLI keeps the sign-in in
`~/.config/artil`, and the plugin holds no credentials.

**What it runs.** While the gateway runs, the plugin runs
`artil internal hermes-channel`. After `hermes artil listen on`, it stays
connected to Artil and hands each new message to the gateway, until
`hermes artil listen off`. The CLI the plugin brings never updates itself.

Read more in the [Artil docs](https://docs.artil.ai/hermes).
