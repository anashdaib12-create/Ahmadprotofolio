# Ahmad Alshawabkeh — Personal website

HTML / CSS / vanilla JS. No build step: open `index.html`.
Built on the same code, design and interactions as Anas's portfolio;
only the identity, the content and the number of doors changed.

## Files
- `index.html` — hero, two doors (Content Creator, Chef), timeline, closing + footer
- `contact.html` — "Let's Collaborate" form
- `style.css`, `script.js` — design and interactions
- `i18n.js` — Arabic texts (pull the golden cord, outside the hero, to switch EN/AR)
- `images/ahmad-portrait.webp` + `images/ahmad-portrait-colour.webp` — the two hero layers, made from ONE source (the colour cut-out): the colour file is the original pixels, the black & white file is the same pixels in greyscale. Same size, same transparency, so the brush reveals exactly the right colour everywhere. The colour file loads after the page has loaded.

## Contact details
At the top of `script.js` (`CONTACT`), and shown with icons in the footer and on
the contact page: email ahmad.collab04@gmail.com, WhatsApp and phone
+962 79 556 9158, Instagram @ahmad_pt2, TikTok @ahmad04sh, YouTube @ahmad04sh.
Instagram, TikTok, YouTube and WhatsApp open in a new tab; email and phone open
the visitor's mail and phone apps. The only thing still empty is `formEndpoint`.

## Making the form send
The form checks the required fields (name, email, collaboration type, project
description). It does NOT pretend to send: while `formEndpoint` is empty it
says that it is not connected yet.
To connect it: create a free form at formspree.io with Ahmad's email, copy
the form URL (https://formspree.io/f/...) into `formEndpoint`. Submissions
then arrive in that inbox. No API keys go into the website.

## Texts
- Door details (English): `DOORS` in `script.js`; Arabic: `DOORS_AR` in `i18n.js`
- Timeline, hero, footer (English): in `index.html`; Arabic: `I18N.ar` in `i18n.js`

## Content Creator room (door 01)
- Background: `CREATOR_BG` in `script.js` — nine real photos in `images/creator/`
  (`ahmad-N-1080.webp` and a lighter `ahmad-N-720.webp`; the page picks the
  smallest one that stays sharp on the screen). A new photo every 3 s with a
  0.7 s crossfade. Only two <img> layers exist: the hidden one already holds the
  next photo, decoded, so a change is a single fade; one timer, no overlaps,
  paused in a background tab, photos released when the room closes.
  The soft colour grade is baked into the files (no live CSS filter).
  `pos` keeps faces in view when a photo is cropped. Reduced motion: one still photo.
- Video gallery "A Glimpse Into My World": `REELS` in `script.js`
  (`cat`: food / late / street / recipes, or '' = shown under "All" only).
  Files: `media/reels/<id>.mp4` (original H.264 720p 30 fps, 1.4–2.3 Mbps,
  remuxed with "fast start", no re-encoding) and posters
  `images/reels/<id>-540.webp` + `<id>-360.webp`.
  Cards show the poster only (lazy-loaded); a video is fetched only when it is
  opened, and released when the player closes or another video is opened.
- To add a video: put the MP4 in `media/reels/`, save a frame as WebP at
  540×960 and 360×640 in `images/reels/`, add a line to `REELS`.

## Door 03 — Advertisements
`CAMPAIGNS` in `script.js` (empty until real campaigns are provided; the room
then shows "Campaigns will be added here soon."). One entry per campaign:
```js
{ brand: 'Brand', type: 'Instagram Reel', typeAr: 'ريل إنستغرام',
  description: '…', descriptionAr: '…',
  video: 'media/ads/brand.mp4', poster: 'images/ads/brand.webp',   // or only image: '…'
  ratio: '9/16',
  stats: [ { key: 'views', value: '1.2M' }, { key: 'likes', value: '85K' },
           { label: 'Store visits', labelAr: 'زيارات المتجر', value: '+40%' } ] }
```
Any field you leave out is simply not shown. The first stat is shown on the card;
all stats show in the campaign view. The video loads only when the campaign is
opened, and is released when the view closes.

## Door 04 — YouTube Vlogs
`YOUTUBE` in `script.js`: `channel` (Ahmad's real channel link), `stats`
(`subscribers`, `views`, `videos`, …), `series` (e.g. "Top 5" restaurant
rankings, shown first with their own heading) and `videos`:
```js
{ id: 'YouTubeVideoID', title: '…', titleAr: '…', date: '2026-05-01', views: '120K', series: 'top5' }
```
The thumbnail comes from YouTube (lazy-loaded); the video plays here in an
embedded player (youtube-nocookie.com) that is removed when the player closes.

### Door 03 — the five ads (live)
`CAMPAIGNS` in `script.js`, in display order: Follower Support (1.5M), Numero (820K),
Almarai (≈1M), FITNBUN (850K), Drnkat (≈1M). Covers: `images/ads/<id>-600.webp` and
`-900.webp` (3:4; the two vertical covers are shown whole over a dark blurred copy of
themselves). Videos: `media/ads/<id>.mp4` (originals, remuxed for fast start). Views are
plain numbers (`views: 850000`); `approx: true` shows "≈". Ads play in the same player
as the reels; a video loads only when its card is pressed.

## Door 02 — Chef (live)
- Story "More Than Just Cooking": texts `chef.s1`–`chef.s4` in `i18n.js` (EN + AR), revealed as they scroll in.
- Background sequence: `CHEF_BG` in `script.js` → `media/chef/bg-1.mp4` … `bg-4.mp4` (muted, no audio track,
  720p), posters `images/chef/bg-N.webp`. Two <video> layers: only the next clip is preloaded; it starts and
  fades in (0.7 s) just before the current one ends; after the last clip it starts again from the first.
  Paused in a background tab, released when the room closes; reduced motion → first frame only.
- "Made With Passion": `CHEF_VIDEOS` → `media/chef/<id>.mp4`, posters `images/chef/<id>-540/360.webp`;
  they open in the same player as the reels.

## Video size budget
The published page may hold at most 256 MiB in total. All long videos are encoded from the originals at
~1.3 Mbps (H.264 two-pass, 720p, 30 fps, AAC 80k, fast start) so everything fits (~250 MB now).
Hosting on Vercel/GitHub has no such limit: higher-bitrate files can be used there.

## Door 04 — YouTube (live)
`YOUTUBE` in `script.js`:
- `stats`: subscribers 308,000+, total views 171,254,520, videos 150 — they count up once when they come into view.
- `latest`: the three latest videos — Ahmad's own thumbnails (`images/yt/<id>-720/1200.webp`), exact titles,
  original links (open in a new tab), and `tone` = title colour chosen for each thumbnail.
No YouTube player or YouTube image is loaded on the page; YouTube opens only when a button is pressed.
