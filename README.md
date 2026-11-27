# WhatsApp Image Preview Test (`wa-preview-test`)

This project tests WhatsApp rich link previews for square images (1:1 ratio, 1920x1920).

## Files
- `index.html`: Contains Open Graph (`og:*`) tags optimized for WhatsApp preview with square dimensions (`1920x1920`).
- `image.jpg`: 1920x1920 square campaign image (~467 KB).

## How to Deploy & Test

### Option 1: Netlify Drop
1. Open [Netlify Drop](https://app.netlify.com/drop).
2. Drag and drop the `wa-preview-test` folder.
3. Once published, copy your site URL (e.g. `https://your-site.netlify.app`).
4. Replace `YOUR-SITE` in `index.html` with your actual Netlify subdomain.
5. Re-upload or push changes.

### Option 2: WhatsApp Link Format
To open a prefilled chat with the link preview on mobile:
`https://api.whatsapp.com/send?phone=917349732341&text=https%3A%2F%2F<YOUR-SITE>.netlify.app%2F`
