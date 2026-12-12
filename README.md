# Google Drive Video Previewer

A single HTML page that plays a public Google Drive video in a clean, centered player, without Drive's interface around it. Useful to share a video link that opens straight to the video.

## Usage

Host `index.html` anywhere (GitHub Pages, any static host, or open it locally) and pass the video in the URL:

```
index.html?url=https://drive.google.com/file/d/FILE_ID/view?usp=sharing
index.html?id=FILE_ID
```

`?v=` works too. It accepts the usual Drive link formats (`/file/d/…`, `open?id=…`, `uc?id=…`) or the bare file id, and embeds Drive's own preview player.

The file must be shared as **Anyone with the link**. Without a valid link or id, the page shows how to use it.
