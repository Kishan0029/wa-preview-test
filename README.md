# WhatsApp Image Preview Test (`wa-preview-test`)

This project tests WhatsApp rich link previews for 1080x1350 images (4:5 portrait ratio).

## Files
- `index.html`: Contains Open Graph (`og:*`) tags configured for 1080x1350 resolution preview.
- `image.jpg`: 1080x1350 campaign image (~203 KB).

## How to Deploy & Test

### Option 1: Netlify Drop
1. Open [Netlify Drop](https://app.netlify.com/drop).
2. Drag and drop the `wa-preview-test` folder (available both on your Desktop and in scratch).
3. Once published, copy your site URL (e.g. `https://your-site.netlify.app`).
4. Replace `YOUR-SITE` in `index.html` with your actual Netlify subdomain.
5. Re-upload or push changes.

### Option 2: WhatsApp Link Format
To open a prefilled chat with the link preview on mobile:
`https://api.whatsapp.com/send?phone=917349732341&text=https%3A%2F%2F<YOUR-SITE>.netlify.app%2F`
