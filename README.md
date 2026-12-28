# Jael's 3D Sunset Love Garden ❤️

A mobile-friendly 3D gift website made for Jael by Ricky.

## Included in this replacement
- Local Three.js library (`three.module.js`) so the 3D scene does not depend on a third-party Three.js CDN.
- Cinematic sunset garden, 3D rose, golden stars and falling rose petals.
- Drag to look around; tap the rose for a greeting.
- All five original WEBP photos, shown in a memory timeline without changing their filenames or image quality.
- Four secret open-when letters, an interactive journey, the personal letter and a surprise ending.
- Your original MP3 soundtrack. It attempts to start after the visitor taps **Enter our garden**. If the browser blocks playback, tap Play in the music section.
- Responsive layout for phones and laptops.

## Test on your laptop
1. Extract this ZIP.
2. Open the `jael_3d_sunset_garden` folder.
3. Click the folder address bar, type `cmd`, and press Enter.
4. In Command Prompt run: `py -m http.server 8000`
5. Keep that black Command Prompt window open.
6. In Chrome visit `http://localhost:8000`.

The Three.js library is included locally. Internet is only needed for the optional Google Fonts. If the music does not autoplay, use the visible audio player.

## Upload to your existing Vercel website through GitHub
1. Open the GitHub repository connected to your Vercel project.
2. Upload the contents inside this folder (not the outer folder itself): `index.html`, `style.css`, `script.js`, `three.module.js`, `README.md`, and the complete `assets` folder.
3. Keep `index.html` at the repository root and `assets` beside it.
4. Commit the changes to your main branch.
5. Vercel should deploy automatically. If it does not, open Vercel → your project → Deployments → Redeploy.
6. Open the `.vercel.app` link on your phone and test the garden, photos, letters and music.

Do not delete the `assets` folder or `three.module.js`. The site is public to anyone who has the link, so avoid adding private information.
