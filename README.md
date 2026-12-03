# Face ID Pay: home-screen web app

This folder is Face ID Flow V1 packaged as an installable web app. Opened from your
home screen, it runs full screen with no browser bars, on both iPhone and Android.

## 1. Put it online (one time, about 2 minutes)

1. Go to https://app.netlify.com/drop and sign up or log in (free).
2. Drag this whole `faceid-pwa` folder (or `faceid-pwa.zip`) onto the page.
3. Netlify gives you a link such as `https://something-random.netlify.app`.
   You can rename it under Site configuration → Change site name.

## 2. Install it on your phone

- **iPhone (Safari):** open the link, tap Share, then "Add to Home Screen", then Add.
- **Android (Chrome):** open the link, tap ⋮, then "Add to Home screen" (or "Install app").

Open it from the new "Face ID Pay" icon, not from the browser. It then fills the
whole screen.

## 3. Updating

When the prototype changes, get the rebuilt `faceid-pwa` folder, then in Netlify open
your site → Deploys and drag the new folder onto "Drag and drop your site output folder
here". The link stays the same, and the home-screen app picks up the new version the
next time it's opened. If an old copy shows, close the app fully and reopen it.

Nothing on your phone needs reinstalling.
