# NativeCard MC Panel

A self-hosted management panel for Minecraft servers operated by our hosting service.

## What it does
- Server owners log in to a web panel and manage the Minecraft server they rent from us.
- Browse Minecraft mods and modpacks, choose a version matching the loader
  (Forge / NeoForge / Fabric) and Minecraft version, then install it on their own server.
- Power control, file manager, scheduled restarts and console access.

## How CurseForge API is used
- Server-side only, through `GET /v1/mods/search`, `/v1/mods/{id}`,
  `/v1/mods/{id}/files`, `/v1/mods/{id}/files/{fileId}` and `.../download-url`.
- Responses are cached for a few minutes; expected volume is about
  1,000-5,000 requests per day, well below 1 request per second on average.
- Files are downloaded once per install, directly from the official CurseForge CDN.
- If an author disables third-party distribution, the file is skipped and the
  author's project page is shown instead.
- We never redistribute, mirror, re-upload or publish download links.

## Screenshots
![panel](screenshots/panel.png)

## Contact
Email: your@email.com
