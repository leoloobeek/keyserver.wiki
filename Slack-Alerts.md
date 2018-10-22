To send alerts to Slack, you will need to setup a Slack webhook to a channel (obviously, you'll need a Slack team). This link walks you through setting one up: https://get.slack.help/hc/en-us/articles/115005265063-Incoming-WebHooks-for-Slack.

After setting up the webhook, you should get a webhook URL.

Open up the `alerts.config` file with your favorite editor (Vim), and update `SlackWebhookURL` with your URL and save it. Start KeyServer and setup your servers and keys. Using `alert <keyname>` will turn on alerting for a specific key.