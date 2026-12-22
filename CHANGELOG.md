# Changelog

## 0.1.0 (2026-12-22)


### Features

* **cli:** distinct exit codes so callers can tell the failure modes apart ([309d816](https://github.com/nicolasgalvez/stream-tools/commit/309d816915c34af87a72d13b7a18fe0f968f864a))
* **playlists:** PlaylistService for listing and membership ([3d4e50e](https://github.com/nicolasgalvez/stream-tools/commit/3d4e50ec247a8fb5bd326bf6eeb636508ffd5f11))
* **scripts:** add cron-safe batch YouTube uploader ([#12](https://github.com/nicolasgalvez/stream-tools/issues/12)) ([2b15cf8](https://github.com/nicolasgalvez/stream-tools/commit/2b15cf8c82d8c97d669e6451ba555a03a246947c))
* **VGM-90:** unschedule a video through yt and MCP ([#41](https://github.com/nicolasgalvez/stream-tools/issues/41)) ([b08327d](https://github.com/nicolasgalvez/stream-tools/commit/b08327d5318aeb75496fc1e41762aafeae52ee25))
* **videos:** typed errors for quota and committed-but-unconfirmed uploads ([44172d2](https://github.com/nicolasgalvez/stream-tools/commit/44172d26d990dfb255d9fe5d9b5012b589678b78))


### Bug Fixes

* **cli:** stop Rich decorating the machine-readable video_id line ([3f35e5e](https://github.com/nicolasgalvez/stream-tools/commit/3f35e5e1059209c1c61fd438f307be74671879fa))
* **VGM-40:** stop passing `mine` to videos.list ([#30](https://github.com/nicolasgalvez/stream-tools/issues/30)) ([442e29f](https://github.com/nicolasgalvez/stream-tools/commit/442e29fcf39e922af0c5d79f83b4d811feee6d64))
* **VGM-78:** refuse a publish time on a video that is not private ([#32](https://github.com/nicolasgalvez/stream-tools/issues/32)) ([1adb1fc](https://github.com/nicolasgalvez/stream-tools/commit/1adb1fc2d2f5db6469be31f09893259ba08af59a))
* **VGM-89:** stop treating YouTube's resumable-upload 308 as a redirect ([#40](https://github.com/nicolasgalvez/stream-tools/issues/40)) ([13ed81b](https://github.com/nicolasgalvez/stream-tools/commit/13ed81b4a1537e13d907b96e592fc0a675ce68c4))
* **VGM-91:** carry the underlying cause on a committed-but-unconfirmed upload ([#43](https://github.com/nicolasgalvez/stream-tools/issues/43)) ([2a35bd5](https://github.com/nicolasgalvez/stream-tools/commit/2a35bd56c88e3af3f4ab321061e7e20f9884a170))
* **watch:** watch the stream set in YT_WATCH_STREAM_ID, never the first listed (VGM-101) ([#51](https://github.com/nicolasgalvez/stream-tools/issues/51)) ([2e653b5](https://github.com/nicolasgalvez/stream-tools/commit/2e653b59d8447db30c52a9d5381ad5766711a3b7))


### Documentation

* add MCP server instructions to README ([#27](https://github.com/nicolasgalvez/stream-tools/issues/27)) ([6b116cd](https://github.com/nicolasgalvez/stream-tools/commit/6b116cd4123ed030d4f1d77ff631b54c65ff455f))
* drop the MCP server section from the Jira doc ([#53](https://github.com/nicolasgalvez/stream-tools/issues/53)) ([4d28dc3](https://github.com/nicolasgalvez/stream-tools/commit/4d28dc315158e2e126fc7d64972e0ba72926f540))
