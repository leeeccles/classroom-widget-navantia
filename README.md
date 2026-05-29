# 360Learning Classroom Widget

A self-contained iframe widget that displays your organisation's upcoming live learning sessions from 360Learning — showing the next session, trainer, registration count, and a weekly calendar view. Powered by a Vercel serverless function that calls the 360Learning API securely.

![Widget preview](https://classroom-training-widget.vercel.app)

---

## What it shows

- **Next up** — upcoming session name, date/time, trainer name, and registration count
- **This week** — Mon–Fri session count grid with today highlighted
- **Reserve my spot** — deep-links directly to the session in 360Learning
- **Live now** — pulse indicator appears automatically during an active session

Data refreshes every 5 minutes via Vercel's CDN cache.

---

## Prerequisites

- A [360Learning](https://360learning.com) account with admin access
- A [Vercel](https://vercel.com) account (free tier is sufficient)

---

## Deploy in 3 steps

### Step 1 — Deploy to Vercel

Click the button below to deploy your own copy instantly:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/leeeccles/360learning-classroom-widget)

Or clone and deploy manually:

```bash
git clone https://github.com/leeeccles/360learning-classroom-widget.git
cd 360learning-classroom-widget
vercel deploy
```

---

### Step 2 — Add your environment variables

> ⚠️ **This step is required — the widget will not work without these variables.**

In your Vercel project, go to **Settings → Environment Variables** and add the following. Set all three to **Production**, **Preview**, and **Development**.

| Variable | Required | Description |
|---|---|---|
| `LEARNING_CLIENT_ID` | ✅ Yes | Your 360Learning OAuth client ID |
| `LEARNING_CLIENT_SECRET` | ✅ Yes | Your 360Learning OAuth client secret |
| `LEARNING_GROUP_ID` | ✅ Yes | The 360Learning group ID to show sessions for |
| `LEARNING_TOKEN_URL` | No | Override OAuth endpoint (default: `https://app.360learning.com/api/v2/oauth2/token`) |

#### How to get your credentials

**OAuth Client ID & Secret**
1. In 360Learning, go to **Settings → Integrations → API**
2. Create a new OAuth application
3. Set the scope to `classrooms:read`
4. Copy the **Client ID** and **Client Secret**

**Group ID**
1. In 360Learning, navigate to the group you want to show sessions for
2. The Group ID is the 24-character string in the URL, e.g. `6888e8bd506fba9f14142174`
3. Alternatively, use the [360Learning API](https://360learning.readme.io/reference) to look it up

After adding the variables, **redeploy** your project (Vercel → Deployments → Redeploy) for the changes to take effect.

---

### Step 3 — Embed in 360Learning

Once deployed, embed the widget anywhere using an iframe. Replace `your-project.vercel.app` with your actual Vercel URL:

```html
<iframe
  src="https://your-project.vercel.app"
  width="100%"
  height="290"
  frameborder="0"
  scrolling="no"
  style="border: none;"
></iframe>
```

**Recommended iframe height:** `290px`

In 360Learning, you can embed iframes in:
- **Learning Hub** pages (using the HTML embed block)
- **Course descriptions** (via the rich text editor)
- **Path descriptions**

---

## Local development

```bash
# Clone the repo
git clone https://github.com/leeeccles/360learning-classroom-widget.git
cd 360learning-classroom-widget

# Copy environment variables
cp .env.example .env.local

# Fill in your values
nano .env.local

# Install Vercel CLI and run locally
npm i -g vercel
vercel dev
```

The widget will be available at `http://localhost:3000`.  
The API endpoint will be at `http://localhost:3000/api/classrooms`.

---

## Verify it's working

After deployment, visit:

```
https://your-project.vercel.app/api/classrooms
```

You should see a JSON response like:

```json
{
  "weekSessions": [2, 3, 1, 0, 1],
  "total": 7,
  "nextSession": {
    "name": "Introduction to AI",
    "date": "2026-06-02T10:00:00.000Z",
    "trainer": {
      "name": "Jane Smith",
      "role": "L&D Manager",
      "photoUrl": null
    },
    "registrationsCount": 12,
    "url": "https://app.360learning.com/home/content/classrooms/..."
  }
}
```

If you see `{"error": "Failed to load classroom data"}`, double-check your environment variables are set correctly and the project has been redeployed after adding them.

---

## Customisation

All styling is in `index.html`. Key variables at the top of the `<style>` block:

```css
:root {
  --primary:    #4F46E5;   /* Main indigo colour */
  --primary-h:  #4338CA;   /* Hover state */
  --primary-lt: #6366f1;   /* Gradient end */
  --orange-dk:  #EA580C;   /* "Next up" badge accent */
}
```

Change `--primary` to match your brand colour.

---

## How it works

```
Browser (iframe)
    │
    │  fetch('/api/classrooms')
    ▼
Vercel serverless function (api/classrooms.js)
    │
    ├─ POST /api/v2/oauth2/token     → get access token
    ├─ GET  /api/v2/classrooms       → list classrooms for your group
    ├─ GET  /api/v2/classrooms/{id}/slots  → get session dates & trainers
    ├─ GET  /api/v2/users/{trainerId}      → get trainer name & photo
    └─ GET  /api/v2/classroom-slots/{id}/registrations → get attendee count
    ▼
Returns JSON (cached 5 min at CDN)
```

Your OAuth credentials are **never exposed to the browser** — they live only in Vercel's environment variables.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Widget shows "No upcoming sessions" | Check `LEARNING_GROUP_ID` is correct and the group has upcoming classroom sessions |
| API returns 401 | Check `LEARNING_CLIENT_ID` and `LEARNING_CLIENT_SECRET` are correct |
| API returns 403 | Ensure your OAuth app has the `classrooms:read` scope |
| API returns 400 on groupId | Check the Group ID is exactly 24 characters |
| Widget looks wrong height | Set iframe height to `290px` |

---

## License

MIT
