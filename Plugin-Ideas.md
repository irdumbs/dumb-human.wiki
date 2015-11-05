A few ideas for plugins to empower the bot

### `song`

Allows users to request songs from multiple sources, including YouTube, Spotify, and Soundcloud.

##### Configuration

```yaml
audio:
  sources:
    youtube:
      # Tags for YouTube videos to be allowed to request
      allowedTags: [music, ]
    spotify:
      enabled: false
      # The appkey file to use Spotify source
      appKeyFile: 'spotify_appkey.key'
    soundcloud:
      # Tags for Soundcloud tracks to be allowed to request
      allowedTags: [house, funk]
```

##### Commands

- `song` (_Everyone_) — Displays the current playing osng.
- `song request <url>` (_Everyone_) - Request to play song from given URL.
- `song request <source:id>` (_Everyone_) - Request to play song from given source and id.
- `song list` (_Everyone_) - Provides a link to the channel's song list.
- `song skip` (_Moderator_) – Skip the current song playing and play the next in queue
- `song promote <song id>` (_Broadcaster_) – Moves the given song to the top of the queue.
– `song veto <on|off>` (_Broadcaster_) - Toggle song vetoing
– `song veto autoskip <on|off>` (_Broadcaster_) - Toggle autoskip after veto limit has reached.
- `song veto limit <on|off|number>` (_Broadcaster_) - Set the limit of minimum number of vetoes required to skip a song.