# Deploying n8n on Render

This guide walks through deploying **n8n** on **Render**, configuring the required environment variables, increasing the Node.js heap size, and ensuring that OAuth/Webhook URLs use your public Render URL instead of `localhost`.

---

## Step 1: Deploy n8n on Render

Follow the official Render guide to deploy n8n:

https://render.com/docs/deploy-n8n

Complete the deployment before proceeding with the remaining steps.

---

## Step 2: Open Environment Variables

After the deployment finishes:

1. Open your Render Dashboard.
2. Select your **n8n** service.
3. Navigate to **Environment**.
4. Add or update the following environment variables.

---

## Step 3: Configure Public URL

Replace the default localhost configuration with your Render URL.

### Your Deployment URL

```
https://n8n-service-ynjq.onrender.com
```

### Environment Variables

| Variable | Value |
|----------|-------|
| `N8N_HOST` | `n8n-service-ynjq.onrender.com` |
| `N8N_PROTOCOL` | `https` |
| `N8N_PORT` | `443` |
| `N8N_EDITOR_BASE_URL` | `https://n8n-service-ynjq.onrender.com` |
| `WEBHOOK_URL` | `https://n8n-service-ynjq.onrender.com/` |

These variables ensure that:

- OAuth callback URLs use your Render domain.
- Webhook URLs point to your public deployment.
- Authentication flows no longer redirect to `localhost`.

---

## Step 4: Increase Node.js Heap Size

If you experience JavaScript heap out-of-memory errors, configure the Node.js heap.

Add the following environment variable:

| Variable | Value |
|----------|-------|
| `NODE_OPTIONS` | `--max-old-space-size=3072` |

### Recommended Heap Sizes

| Instance Memory | Heap Size |
|-----------------|-----------|
| 512 MB | `--max-old-space-size=384` |
| 1 GB | `--max-old-space-size=768` |
| 2 GB | `--max-old-space-size=1536` |
| 4 GB | `--max-old-space-size=3072` |
| 8 GB | `--max-old-space-size=6144` |

> **Note:** Never allocate 100% of your instance RAM to the Node.js heap. Leave approximately 20–30% for the operating system and native libraries.

---

## Step 5: Configure Encryption Key

Generate a long random string and add it as:

| Variable | Value |
|----------|-------|
| `N8N_ENCRYPTION_KEY` | `<your-random-secret>` |

This key encrypts credentials stored by n8n.

---

## Step 6: Configure Timezone (Optional)

```
GENERIC_TIMEZONE=Asia/Kolkata
TZ=Asia/Kolkata
```

Replace with your preferred timezone if necessary.

---

## Final Environment Variables

```env
PORT=5678

N8N_HOST=n8n-service-ynjq.onrender.com
N8N_PROTOCOL=https
N8N_PORT=443

N8N_EDITOR_BASE_URL=https://n8n-service-ynjq.onrender.com
WEBHOOK_URL=https://n8n-service-ynjq.onrender.com/

NODE_OPTIONS=--max-old-space-size=3072

N8N_ENCRYPTION_KEY=your-random-secret

GENERIC_TIMEZONE=Asia/Kolkata
TZ=Asia/Kolkata
```

---

## Redeploy

After updating the environment variables:

1. Save the changes.
2. Trigger a manual redeploy (or Render will redeploy automatically).
3. Wait until the deployment completes.

---

## Verify the Configuration

### Webhook URLs

Create a Webhook node in n8n.

It should display:

```
https://n8n-service-ynjq.onrender.com/webhook/...
```

**Not:**

```
http://localhost:5678/webhook/...
```

---

### OAuth Callback URL

When creating OAuth2 credentials (Google, GitHub, Slack, etc.), the callback URL should be:

```
https://n8n-service-ynjq.onrender.com/rest/oauth2-credential/callback
```

instead of:

```
http://localhost:5678/rest/oauth2-credential/callback
```

---

## Troubleshooting

### OAuth still redirects to localhost

Verify that both variables are correctly set:

- `N8N_EDITOR_BASE_URL`
- `WEBHOOK_URL`

Then redeploy the service.

---

### Webhook URL is incorrect

Ensure:

- `N8N_PROTOCOL=https`
- `N8N_HOST=n8n-service-ynjq.onrender.com`
- `N8N_PORT=443`

---

### JavaScript Heap Out of Memory

Increase:

```
NODE_OPTIONS=--max-old-space-size=4096
```

or higher depending on your Render instance size.

---

## Useful Links

- Official Render Guide: https://render.com/docs/deploy-n8n
- Official n8n Deployment Documentation: https://docs.n8n.io/hosting/
