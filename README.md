Command line pastebin for google app-engine, in use at [mxbin.io](https://mxbin.io). Based on work by [beledouxdenis](https://github.com/beledouxdenis).

### Install

- [Install the gcloud CLI](https://cloud.google.com/sdk/docs/install).
  - `sudo apt install google-cloud-cli google-cloud-cli-app-engine-python`
- Run gcloud init to get started
  - `gcloud init`
- Run locally
  - `gcloud auth application-default login`
  - `flask --app main run`
- Deploy for testing
  - `gcloud app deploy --no-promote`
- Deploy for production
  - `gcloud app deploy`
  - `gcloud app deploy cron.yaml` (deploy cron jobs for automatic paste deletion)
- Verify cron jobs are scheduled
  - `gcloud app describe cron`

### Automatic Paste Deletion

Pastes are automatically deleted after 30 days using a scheduled cron job. The cron job must be deployed separately:

```bash
gcloud app deploy cron.yaml
```

You can manually trigger the purge endpoint to test or clear old pastes:

```bash
curl https://mxbin.io/purge
```
