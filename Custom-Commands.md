# Custom Commands

Enhance your Twitch chat interaction with the Custom Commands feature. Customize responses to specific commands, add aliases, and control access based on user levels. Dive into the details of managing and utilizing this powerful functionality.

---

## Commands

### `!command <sub-command>`
*Toggle with: `!ft <enable/disable> customcommands`*

Manage custom commands for your Twitch channel.

**Aliases:**
- `!cmd`

**Sub-commands:**
- `!add <name> <message>`: Add a new custom command.
- `!edit <name> <sub-command>`: Edit an existing custom command.
- `!remove <name>`: Remove a custom command.
- `!list`: List all custom commands.

**Examples:**
- `!add greeting Hello, {user}! Welcome to the stream!`
- `!cmd edit greeting message Updated message for the greeting command!`
- `!cmd remove greeting`
- `!cmd list`

---

## Usage

1. **Add a Command:**
   - Use `!command add <name> <message>` to create a new custom command.
   - Replace `<name>` with the command name and `<message>` with the response message.
   - Example: `!command add greet Hello, {user}!`

2. **Edit a Command:**
   - Use `!command edit <name> <sub-command>` to modify an existing custom command.
   - Sub-commands: `message`, `userlevel`, `cooldown`, `aliases`.
   - Example: `!cmd edit greet message Updated greeting message!`

3. **Remove a Command:**
   - Use `!command remove <name>` to delete a custom command.
   - Example: `!cmd remove greet`

4. **List Commands:**
   - Use `!command list` to view all custom commands in the channel.

5. **Usage in Chat:**
   - Users can trigger custom commands by typing the command name or its aliases.
   - Example: If the command is `greet`, users can type `!greet` to trigger it.

6. **Cooldown and User Levels:**
   - Set cooldowns to control how frequently a command can be triggered.
   - Specify user levels (`Everyone`, `Subscriber`, `VIP`, `Moderator`, `Streamer`) required to use a command.

---

## Note

- Ensure that the `customcommands` feature is not disabled in the channel preferences.
- The `{user}`, `{touser}`, and `{count}` placeholders can be used in command messages.
- Use `{urlfetch <URL>}` to fetch content from a URL (rate-limited).

---

## Examples

1. **Adding a Greeting Command:**
   - `!command add greet Hello, {user}! Welcome to the stream!`

2. **Editing the Greeting Message:**
   - `!cmd edit greet message Updated message for the greeting command!`

3. **Removing the Greeting Command:**
   - `!cmd remove greet`

4. **Listing All Commands:**
   - `!cmd list`

---

## Advanced Usage

- **Placeholders:**
  - Use `{user}`, `{touser}`, `{count}` in messages for dynamic content.
  - Example: `!command add greet Hello, {user}! You've used this command {count} times!`

- **URL Fetching:**
  - Use `{urlfetch <URL>}` to dynamically fetch content from a URL.
  - Example: `!command add news The latest news: {urlfetch https://news.example.com/latest}`

- **User Levels:**
  - Set user levels (`Everyone`, `Subscriber`, `VIP`, `Moderator`, `Streamer`) to control who can use specific commands.

---

Customize your Twitch channel's chat experience and engage with your audience in unique ways using the Custom Commands feature!
