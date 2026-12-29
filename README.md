# Dolly Fun

A short-video (reels) website by MrNandaTV. Live at https://adnanalam0099.github.io/DollyFun/

## How it works

- **Owner-only uploads.** Visitors cannot upload. They scroll the feed,
  watch, double-tap to like, comment, share, and search captions.
- Every visitor sees the same videos, listed in the `VIDEOS` array in
  `index.html`. The list starts empty ("Videos coming soon") until the
  owner adds videos.
- Likes/comments are saved in each visitor's browser for now. Supabase
  (see `SUPABASE_SETUP.md`) is optional later if they should be shared
  between everyone.
- **Ads later:** an ad slot after every 3rd video is built in but
  disabled (`SHOW_ADS = false` in `index.html`). Turn it on only after
  AdSense approval and paste the AdSense code into `adSlotEl()`.

## Owner: how to add a video

1. Put a small vertical MP4 (ideally under 6 MB) in a `videos/` folder
   in this repository.
2. Add one line at the top of the `VIDEOS` list in `index.html`:

   ```js
   { id:"unique-id", src:"videos/my-video.mp4", name:"MrNandaTV",
     caption:"My caption #dollyfun" },
   ```

3. Commit/publish. Everyone opening the site sees the new video.

Easiest way: give the video file to sara and she will compress it,
add it, and publish it.
