# PageDesk

One dashboard for all your Facebook Pages. It runs on GitHub Pages and you can install it on your phone as an app.

## What it does
- **Comments**: loads comments from the recent posts of every page you tick, all in one list, newest first.
  - Reply, like, hide, unhide or delete each comment.
  - Filter by word or name, or show only comments that are not replied yet or are hidden.
  - **Bulk actions**: select many comments (or "Select matching" a word like `scam`) and reply, hide or delete them in one go. Put `{name}` in a reply to insert the commenter's first name.
- **Publish**: post the same text, link or photo to many pages, with a gap between pages (default 5 minutes). Facebook schedules each page, so it works even with your phone off.
- **Stats**: followers, plus reactions, comments and shares on recent posts, and your top posts.

Everything uses Meta's official Graph API (v26.0). It works only on pages you manage.

## Put it on GitHub Pages
1. Create a **public** repository, e.g. `pagedesk`.
2. Upload every file in this folder, including the `icons` folder.
3. Go to **Settings → Pages**, choose **Deploy from a branch**, then **main** and **/ (root)**, and save.
4. Open `https://YOUR-USERNAME.github.io/pagedesk/`.

## Connect your pages (about 5 minutes)
1. Create an app at https://developers.facebook.com/apps (type **Business**). Development mode is fine for your own pages.
2. Open the Graph API Explorer: https://developers.facebook.com/tools/explorer/
3. Pick your app, choose **Get User Access Token**, and add these permissions:
   `pages_show_list`, `pages_read_engagement`, `pages_read_user_content`, `pages_manage_engagement`, `pages_manage_posts`
4. Press **Generate Access Token** and allow all your pages.
5. To make the token last about 60 days, paste it into the Access Token Debugger (https://developers.facebook.com/tools/debug/accesstoken/) and press **Extend Access Token**.
6. Paste the token in PageDesk → **Connect**.

The same guide is in the app under **Setup guide**.

## Install as an app
- **Android (Chrome)**: menu ⋮ → **Install app**.
- **iPhone (Safari)**: Share → **Add to Home Screen**.
- **APK file**: paste your site link into https://www.pwabuilder.com and choose Android.

## Safety
- The token stays in your browser and is sent only to graph.facebook.com. Anyone holding it can post as your pages, so never share it, and press **Disconnect** on shared phones.
- Bulk replies are sent slowly (about 1 per second) so Facebook does not flag them as spam. Identical replies to many people can still look spammy, so use `{name}` and keep them relevant.
