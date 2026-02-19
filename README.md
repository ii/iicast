# IICast

Live terminal + voice broadcast player.

Combines [asciinema](https://asciinema.org) live terminal streams with [Icecast](https://icecast.org) audio into a unified broadcast experience.

## How it works

- On load, fetches `/api/live` to discover the currently live asciinema stream
- Connects to the stream's WebSocket for real-time terminal output
- If the stream has an `audio_url` (or a default is configured), shows audio controls for the Icecast voice stream
- No hardcoded stream tokens — everything is discovered dynamically

## Configuration

IICast reads `window.IICAST_CONFIG` from a companion `config.js`:

```javascript
window.IICAST_CONFIG = {
  asciinemaHost: "asciinema.example.com",
  icecastUrl: "https://icecast.example.com/live.mp3",
  icecastStatusUrl: "https://icecast.example.com/status-json.xsl"
};
```

## Deployment

Deployed via [Nix module](https://github.com/sharingio/infra) at:

- https://play.sharing.io
- https://iicast.sharing.io

## API

The deployment includes a small Python backend that queries the asciinema PostgreSQL database:

- `GET /api/live` — Returns currently live stream(s) with public tokens, titles, and audio URLs
- `GET /api/streams` — Returns all streams

## License

MIT
