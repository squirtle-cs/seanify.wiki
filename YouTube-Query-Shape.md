**From Spotify:**
`"items": {
  "kind": string,
  "etag": string,
  "id": {
    "kind": string,
    "videoId": string
  },
  "snippet": {
    "publishedAt": string,
    "channelId": string,
    "title": string,
    "description": string,
    "thumbnails": {
      "default": {},
      "medium": {},
      "high": {
        "url": string,
        "width": number
        "height": number
      },
    },
    "channelTitle": string,
    "liveBroadcastContent": string,
  },
}`

**To Frontend:**
`[
  {
    "videoId": string,
    "videoName": string,
    "videoUri": string,
    "channelName": string,
    "channelUrl": string,
    "imageUri": string,
  },
]`