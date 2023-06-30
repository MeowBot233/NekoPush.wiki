## Deploying your own

You can also deploy your own bot and push service.

### Creating a bot

Go to [BotFather](https://t.me/BotFather) and create a bot. Remember your bot **token**.

### Deploying cloudflare worker

You need a cloudflare account to use worker.

Clone or download source code. Run `yarn` once to install dependencies.

Then you need to create to secrets: `BOT_TOKEN` and `ADMIN_SECRET`.
`BOT_TOKEN` is what you get when creating the bot. `ADMIN_SECRET` is a password set by you and we will need it later.

Run `npx wrangler secret put ADMIN_SECRET` and set your `ADMIN_SECRET`.
Run `npx wrangler secret put BOT_TOKEN` and set your `BOT_TOKEN`.

Run `wrangler kv:namespace create NekoPush` and remember the `id`. You can also get the `id` on cloudflare dashboard.
Edit `wrangler.toml`. Under `[[kv_namespaces]]` change `id` to your id.

```toml
[[kv_namespaces]]
binding = "NekoPush"
id = "Your ID here"
```

At last run `yarn deploy` to deploy the worker.

### Setting up webhook

You will need to setup a webhook for your bot to react with your command.

**Before going on, it is strongly recommended to set a custom domain for your worker. Using the default domain may encounter SSL error when telegram try to push updates to your worker. You can do it on cloudflare dashboard.**

Now open https://your.worker.domain.example/setup?ADMIN_SECRET . Replace your.worker.domain.example with your domain and `ADMIN_SECRET` with the one you previously set.
If everything goes fine, you will see something like `SetCommands ok SetWebhook at https://your.worker.domain.example/telegram Webhook was set`.

### Deleting webhook

In case you don't want to use the webhook anymore, just open https://your.worker.domain.example/unsetup?ADMIN_SECRET.

### Troubleshooting

If your bot doesn't react to your command, go to https://api.telegram.org/bot{token}/getWebhookInfo. Replace the {token} with bot token. *Don't remove `bot` before the token.*
You can see whether there are errors pushing updates to your worker.
