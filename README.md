# Finding Webhook Plugin

## Description

This plugin uploads all findings (including content that was matched on) to a webhook URL.

## Usage

Set the server URL using the `THOR_PLUGIN_FINDING_WEBHOOK_URL` environment variable.
The plugin will send a POST request to this URL with the findings data.
The request will contain a multipart/form-data body with the following fields:
- `assessment`: The finding that was reported, in JSON format. This will be a marshaled `thorlog.Assessment` object.
- `content`: The content of the object that was matched on. If no content exists, or if the object is a process, this will not be present.

An example server that receives the findings can be found in the `server` directory.
It listens on port 8080 and accepts uploads on the `/upload` path. To try it, start the server from the repository root:

```bash
go run ./server
```

Then set the URL, including the path, before you start THOR:

```bash
export THOR_PLUGIN_FINDING_WEBHOOK_URL=http://localhost:8080/upload
```

## Upgrading from v1.0.0

v1.0.0 does not load in current THOR 11 builds.
Since v2.0.0, the plugin sends the field `assessment` with a `thorlog.Assessment` object instead of `finding` with a `thorlog.Finding` object, so receivers have to be adjusted.
