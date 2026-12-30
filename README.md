# Kisaan.ai

A voice-first farming assistant for growers in Pakistan, built as a Final Year Project. This repository holds the pitch demo: a Next.js app that checks crop photos and shows how the rest of the product will work.

**Live demo:** [kisaan-ai-project.vercel.app](https://kisaan-ai-project.vercel.app). Open it and select **Try the demo**.

## What works today

| Feature | Status |
|---|---|
| Crop photo check | **Working.** Sends a real photo to Qwen3-VL when an API key is set. Without a key it returns a reply clearly labelled as a demo. |
| Weather and flood alerts | Prototype screen with sample data |
| Satellite field health | Prototype screen with sample data |
| Crop planning | Prototype screen with sample data |
| Check history | **Working.** The last 8 crop checks are kept in your browser. |
| Voice assistant | Prototype screen with a scripted answer; it doesn't listen yet. Crop results can be read aloud by the browser. |
| Offline queue | Shown on screen only |
| Sign-in | Not built yet |

The demo also has an Urdu mode and sample settings for Sindh, Punjab, Khyber Pakhtunkhwa, Balochistan and Gilgit-Baltistan.

**Planned:** crop disease detection with a CNN (PyTorch), speech recognition with Whisper, and a React Native app. See [SPEC.md](SPEC.md) for the full specification.

## Run it locally

Requires Node.js 20 or newer.

```bash
git clone https://github.com/MuhammadYousifKhan/Kisaan-ai-project.git
cd Kisaan-ai-project
npm install
npm run dev        # http://localhost:3000
```

This is enough to try every screen. The crop check returns the demo reply until you add an API key.

## Turn on live crop checks

1. Activate Alibaba Cloud Model Studio in the Singapore region and create an API key.
2. Create a file named `.env.local` in the project root:

   ```env
   DASHSCOPE_API_KEY=your-api-key
   DASHSCOPE_BASE_URL=https://dashscope-intl.aliyuncs.com/compatible-mode/v1
   DASHSCOPE_MODEL=qwen3-vl-plus
   ```

   If Model Studio gives your workspace its own address, use that as `DASHSCOPE_BASE_URL`: `https://YOUR_WORKSPACE_ID.ap-southeast-1.maas.aliyuncs.com/compatible-mode/v1`.
3. Restart the development server.

Set each variable only once. If a name appears twice, the last value is used, so an empty second `DASHSCOPE_API_KEY=` switches live checks off.

On Vercel, add the same variables under the project's Environment Variables and redeploy.

Never commit `.env.local`, and never give the key a `NEXT_PUBLIC_` name, which would expose it to the browser.

## How the crop check works

The browser sends the photo to `POST /api/diagnose` as form data, with an `image` and an optional `crop` name. Only the server talks to Model Studio.

| Response | When |
|---|---|
| `200` | The assessment, or the demo reply (`"mode": "demo"`) when no key is set |
| `400` | The file is missing, empty, over 5 MB, not a JPG, PNG or WebP, or its contents don't match its type |
| `429` | More than 10 requests in 10 minutes from one address. `Retry-After` says how long to wait. |
| `502` | The AI service failed. No diagnosis is given. |

Safety choices:

- It answers "Unable to identify safely" when the photo doesn't show enough.
- The score is a visual match, not a measure of diagnostic confidence.
- The AI is instructed never to recommend pesticides, chemicals or doses.
- Every result records the provider, model and request ID.

This is guidance only. It doesn't replace a laboratory test or a local crop expert.

## Commands

| Command | What it does |
|---|---|
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm start` | Serve the production build |
| `npm test` | Safety and validation tests |

## Where things are

| Area | Files |
|---|---|
| Screens | `app/page.js`, `app/globals.css`, `app/demo.css` |
| Crop check API | `app/api/diagnose/route.js` |
| Image checks, result clean-up and demo reply | `lib/diagnosis.js` |
| Tests | `test/diagnosis.test.js` |
| Specification and project brief | `SPEC.md`, `Kisaan-ai-project-brief.docx` |
