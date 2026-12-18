BIRTHDAY CARD – how to get a shareable link (free, no account needed for visitors)

Keep the folder structure exactly like this:
  index.html
  assets/   (stickers + birthday-song.mp3)

OPTION A – Netlify Drop (easiest, ~1 minute)
  1. Go to https://app.netlify.com/drop
  2. Drag the whole "birthday-card" FOLDER (unzipped) onto the page.
  3. You get a link like https://something.netlify.app – send that.
     (Create a free account afterwards if you want to keep the site permanently.)

OPTION B – GitHub Pages
  1. Create a free GitHub repo and upload index.html and the assets folder.
  2. Settings > Pages > Deploy from branch (main, / root).
  3. Your link will be https://YOUR-NAME.github.io/REPO-NAME/

OPTION C – Cloudflare Pages / Vercel
  Create a new project, upload the folder, no build command, no framework.

Opening it from your own computer works too: just double-click index.html.

WHERE TO CHANGE THINGS (all in index.html, marked with comments)
  Colors / fonts / animation speed ... top of the <style> block (":root")
  Title .............................. search "CHANGE THE TITLE HERE"
  Letter text ........................ search "CHANGE THE LETTER TEXT HERE"
  Signature .......................... search "CHANGE THE SIGNATURE HERE"
  Stickers ........................... the <img src="assets/..."> lines
  Song ............................... <audio src="assets/birthday-song.mp3">
  Opening speed / music volume ....... "CONFIG" block at the bottom (<script>)
