# Valorant Integration

Enhance your Valorant streaming experience with the Valorant integration in this Twitch bot. Easily display information about your Valorant account and in-game performance during your streams.

## Valorant Commands
---

### `!valorantset`
*Configure your linked Valorant account.*

**Parameters:**
- `region` (string): The Valorant region.
- `user` (string): The Valorant account user (name#discriminator).

---

### `!valorantunset`
*Unconfigure your linked Valorant account.*

---

### `!record`
*Toggle with: `!ft <enable/disable> valorant.record`*

View your win/loss record for the current stream.

---

### `!radiant`
*Toggle with: `!ft <enable/disable> valorant.radiant`*

View the current Radiant threshold in Valorant.

---

### `!lastgame`
_This command will only work while the streamer is live_

*Toggle with: `!ft <enable/disable> valorant.lastgame`*

View the last game played.

---

### `Win/Loss Notification`
*Toggle with: `!ft <enable/disable> valorant.winlossnoti`*

Receive notifications after playing a competitive game of Valorant. Includes information such as RR gained/lost, abilities used, KDA, and headshot percentage.

---

## Additional Information

- Linked Valorant account information includes the region and user.
- Notifications for win/loss are sent every 60 seconds.
