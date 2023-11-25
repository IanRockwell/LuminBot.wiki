# Valorant Integration

The Valorant integration in this Twitch bot allows streamers to integrate and display information about their Valorant account during streams.

---

## Valorant Commands

### `!valorantset`

Command for configuring the linked Valorant account.

**Parameters:**
- `region` (string): The Valorant region.
- `user` (string): The Valorant account user (name#discriminator).

### `!valorantunset`

Command for unconfiguring the linked Valorant account.

### `!record` (toggle with: `!ft <enable/disable> valorant.record`)

Command for viewing the streamer's win/loss record for the current stream.

### `!radiant` (toggle with: `!ft <enable/disable> valorant.radiant`)

Command for viewing the current Radiant threshold in Valorant.

### `Win/Loss Notification` (toggle with: `!ft <enable/disable> valorant.winlossnoti`)

This is a notification sent after you play a competitive game of valorant that gives you information about the game such as:
- RR gained and/or lost
- The abilities you used
- KDA
- Headshot percentage

---

## Additional Information

- The linked Valorant account information includes the region and user.
- Notifications for win/loss are sent every 60 seconds.
