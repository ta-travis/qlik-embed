# qlik-embed

A single-page host for Qlik Cloud visualizations, designed to be embedded in another application via an `<iframe>`. Configuration is supplied through URL query parameters. Parameters are persisted to `localStorage` so they survive the OAuth redirect loop — after the first load with a full query string, subsequent loads (including the post-auth return) will recover the config automatically.

The page is hosted on GitHub Pages and deployed automatically on every push to `main`.

## Live URL

```
https://ta-travis.github.io/qlik-embed/
```

## Query Parameters

| Parameter     | Required | Description                                                        |
| ------------- | -------- | ------------------------------------------------------------------ |
| `host`        | Yes      | Full Qlik Cloud tenant URL, e.g. `https://tenant.us.qlikcloud.com` |
| `clientId`    | Yes      | OAuth client ID registered in your Qlik Cloud tenant               |
| `appId`       | Yes      | ID of the Qlik application containing the visualization            |
| `objectId`    | Yes      | ID of the visualization object within the app                      |
| `redirectUri` | No       | OAuth redirect URI — defaults to this page's own URL               |
| `ui`          | No       | Embed UI type — defaults to `analytics/chart`                      |

## iframe Usage

```html
<iframe
  src="https://ta-travis.github.io/qlik-embed/?host=https://tenant.us.qlikcloud.com&clientId=YOUR_CLIENT_ID&appId=YOUR_APP_ID&objectId=YOUR_OBJECT_ID"
  sandbox="allow-scripts allow-same-origin allow-popups allow-popups-to-escape-sandbox"
  allow="storage-access"
  style="width: 100%; height: 400px; border: none;"
></iframe>
```

### Required `sandbox` Attributes

| Attribute                        | Why it's needed                                                                                        |
| -------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `allow-scripts`                  | Runs the Qlik embed web component JavaScript                                                           |
| `allow-same-origin`              | Required for `localStorage` (config persistence across OAuth redirect) and for Qlik's OAuth token storage |
| `allow-popups`                   | The Qlik OAuth flow opens a popup window to complete authentication                                    |
| `allow-popups-to-escape-sandbox` | The OAuth popup itself must not be sandboxed, so it can redirect back after login and write to storage |

### `allow="storage-access"`

Grants the frame permission to request access to first-party storage when the browser's cross-origin isolation policies would otherwise block it (required in some browsers with strict third-party cookie settings).

### Security Note

Using `allow-same-origin` together with `allow-scripts` means the iframe content can access its own origin's cookies and storage — it effectively removes the cross-origin isolation that `sandbox` would otherwise provide. This is safe here because the page is self-hosted and its content is fully controlled. Do not apply these attributes to iframes hosting third-party or untrusted content.

## Qlik Cloud Setup

For the OAuth flow to succeed, the `redirectUri` (default: `https://ta-travis.github.io/qlik-embed/`) must be added to the **allowed redirect URIs** list of the OAuth client in your Qlik Cloud tenant management console.

## Deployment

Any push to `main` triggers the GitHub Actions workflow at [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which publishes the repository root to GitHub Pages.
