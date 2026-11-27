# WhatsApp Image Preview Test (`wa-preview-test`)

This project tests WhatsApp rich link previews for 1080x1350 images (4:5 portrait ratio).

## Files
- `index.html`: Contains Open Graph (`og:*`) tags configured for 1080x1350 resolution preview.
- `image.jpg`: 1080x1350 campaign image (~203 KB).

## How to Deploy on Vercel

1. Go to [Vercel](https://vercel.com) and click **"Add New..."** -> **"Project"**.
2. Select the GitHub repository: `Kishan0029/wa-preview-test`.
3. Click **Deploy**.
4. Once deployed, get your Vercel URL (e.g. `https://wa-preview-test.vercel.app`).
5. Replace `YOUR-SITE` in `index.html` with your project name.

## WhatsApp Link Format
`https://api.whatsapp.com/send?phone=917349732341&text=https%3A%2F%2F<YOUR-SITE>.vercel.app%2F`
