# osu! Integration

The osu! integration in this Twitch bot allows streamers to integrate and display information about their osu! account and plays during streams, with minimal setup required.

---

## osu! Commands

### `!osuset`

Command for configuring the linked osu! account.

**Parameters:**
- `username` (string): The username of the osu! account.

### `!osuunset`

Command for unconfiguring the linked osu! account.

### `!map` (toggle with: `!ft <enable/disable> osu.map`)

Command for viewing the information related to the map the streamer last played. Displays mods, star rating and PP values, as well as provides a link to the map.

### `!profile` (toggle with: `!ft <enable/disable> osu.profile`)

Command for viewing the information related to the linked osu! account.

**Aliases:**
- `!osu`