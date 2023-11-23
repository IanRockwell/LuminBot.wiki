# Valorant Integration

The Valorant integration in this Twitch bot allows streamers to integrate and display information about their Valorant account during streams.

## Commands

### `!valorantset`

Command for configuring the linked Valorant account.

**Parameters:**
- `region` (string): The Valorant region.
- `user` (string): The Valorant account user (name#discriminator).

**Usage:**

### `!valorantunset`

Command for unconfiguring the linked Valorant account.

**Usage:**

### `!record`

Command for viewing the streamer's win/loss record for the current stream.

**Usage:**

### `!radiant`

Command for viewing the current Radiant threshold in Valorant.

**Usage:**

## How to Use

1. Use `!valorantset` to link your Valorant account to the stream.
2. Use `!record` to check your win/loss record for the current stream.
3. Use `!radiant` to check the current Radiant threshold in Valorant.
4. Use `!valorantunset` to unlink your Valorant account.

## Additional Information

- The linked Valorant account information includes the region and user.
- The `TIME_THRESHOLD` parameter determines the duration a game is considered for the `!record` command (currently set to 12 hours).
- Notifications for win/loss are sent every 60 seconds.

## Dependencies

- `twitchio`: Library for interacting with the Twitch API.
- `requests`: Library for making HTTP requests.

Feel free to explore and customize the Valorant feature based on your preferences and community needs!
