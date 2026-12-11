# IGI Updates

Project IGI Android - Updates, missions and changelog.

## How updates work

The IGI Android launcher checks `version.json` on every launch (via Check for Updates button).

### version.json format

```json
{
  "version": "1.1",
  "changelog": "New missions: ...",
  "download_url": "https://github.com/faizankyousufzai-commits/IGI-Updates/releases/download/v1.1/update.zip",
  "size": 123456
}
```

### How to publish an update

1. Zip the changed/new files into `update.zip` (must be under 500MB)
2. Go to Releases > Draft a new release
3. Tag: `v1.1` (increment version)
4. Upload `update.zip`
5. Publish release
6. Update `version.json` with new version, changelog, download URL and size

The launcher will download update.zip and extract it to `/Android/data/org.igirecomp.port/files/pc/`, replacing existing files.
