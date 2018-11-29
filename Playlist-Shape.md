**From Spotify:**
`"items": {
  "collaborative": boolean,
  "external_urls": {
    "spotify": string
  },
  "href": string,
  "id": string,
  "images": [
    {
      "height": null,
      "url": string,
      "width": null,
    },
  ],
  "name": string,
  "owner": {
      "display_name": string,
      "external_urls": {
        "spotify": string,
      },
    "href": string,
    "id": string,
    "type": string,
    "uri": string,
  },
  "primary_color": null,
  "public": boolean,
  "snapshot_id": string,
  "tracks": {
    "href": string,
    "total": number,
  },
  "type": string",
  "uri": string
}`

**To Frontend:**
`[
  {
    "playlistId": string,
    "playlistName": string,
    "playlistUri": string,
    "ownerName": string,
    "ownerUri": string,
    "tracks": number,
    "imageUri": string,
  },
]`