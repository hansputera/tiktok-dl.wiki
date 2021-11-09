So, how much endpoint is available?

## Ping
- **Endpoint:** `/api/ping`
- **Description:** Send ping request to the tiktok website.
- **Query:** -

## Search
- **Endpoint:** `/api/search`
- **Description:** Search trending topic or videos on tiktok!
- **Query:**
  1. `q:` Keyword want to search. (eg. `Naruto Kurama`)
  2. `t:` Searching type.
      1. `trend`: gets trending topic on tiktok
      2. `cards`: getting videos and user(s) detail on tiktok

## Download
- **Endpoint:** `/api/download`
- **Description:** Download tiktok video without watermark!
- **Query:**
  1. `url:` TikTok Video URL. (eg. `https://www.tiktok.com/@vanessaangelnih/video/7006671762352016666`)
  2. `type(optional):` Downloader source platform (tikmate, snaptik, ttdownloader, ttsave, dltik, savefrom, musicalydown)