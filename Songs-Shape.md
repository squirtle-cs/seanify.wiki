**From Spotify:**
`"items": {
  [
    {
      "added_at": string,
      "added_by": {},
      "is_local": boolean,
      "primary_color": null,
      "track": {
        "album": {
          "album_type": string,
          "artists": [],
          "available_markets": [],
          "external_urls": {},
          "href": string,
          "id": string,
          "images": [],
          "name": string,
          "release_date": string,
          "release_date_precision": string,
          "total_tracks": number,
          "type": string,
          "uri": string,
        },
        "artists": [],
        "available_markets": [],
        "disc_number": number,
        "duration_ms": number,
        "episode": boolean,
        "explicit": boolean,
        "external_ids": {
          "isrc": string,
        },
        "external_urls": {
          "spotify": string,
        },
        "href": string,
        "id": string,
        "is_local": boolean,
        "name": string,
        "popularity": number,
        "preview_url": string,
        "track": boolean,
        "track_number": boolean,
        "type": string,
        "uri": string"
      },
      "video_thumbnail": {},
    }
  ]
}`

**To Frontend:**
`[
  {
    "songId": string,
    "songName": string,
    "songUrl": string,
    "artistName": string,
    "artistUrl": string,
    "albumName": number,
    "albumUrl": string,
    "imageUrl": string,
  },
]`