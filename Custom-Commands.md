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
- `add <name> <message>`: Add a new custom command.
- `edit <name> <sub-command>`: Edit an existing custom command.
- `remove <name>`: Remove a custom command.
- `list`: List all custom commands.

**Examples:**
- `!cmd add !greeting Hello, {touser}! Welcome to the stream!`
- `!cmd edit !greeting message Updated message for the greeting command!`
- `!cmd remove !greeting`
- `!cmd list`

---

## Usage

1. **Add a Command:**
   - Use `!command add <name> <message>` to create a new custom command.
   - Replace `<name>` with the command name and `<message>` with the response message.
   - Example: `!command add !greet Hello, {touser}!`

2. **Edit a Command:**
   - Use `!command edit <name> <sub-command>` to modify an existing custom command.
   - Sub-commands: `message`, `userlevel`, `cooldown`, `aliases`.
   - Example: `!cmd edit !greet message Updated greeting message!`

3. **Remove a Command:**
   - Use `!command remove <name>` to delete a custom command.
   - Example: `!cmd remove !greet`

4. **List Commands:**
   - Use `!command list` to view all custom commands in the channel.

5. **Usage in Chat:**
   - Users can trigger custom commands by typing the command name or its aliases.
   - Example: If the command is `!greet`, users can type `!greet` to trigger it.

6. **Cooldown and User Levels:**
   - Set cooldowns to control how frequently a command can be triggered.
   - Specify user levels (`Everyone`, `Subscriber`, `VIP`, `Moderator`, `Streamer`) required to use a command.

---

## Placeholders

Use the following placeholders in custom command messages for dynamic content:

- `{user}`: Replaced with the username of the user triggering the command.
- `{touser}`: Replaced with the username of the target user (if applicable).
- `{count}`: Replaced with the number of times the command has been triggered.

---

## Advanced Usage

- **URL Fetching:**
  - Use `{urlfetch <URL>}` to dynamically fetch content from a URL.
  - Examples: 
    - Plain Text Examples:
      - `!cmd add !pastebin Example pastebin text: {urlfetch https://pastebin.com/raw/tB8udm9Y}`
    - Line Specific Examples:
      - `!cmd add !firstline The first line in the pastebin is: {urlfetch https://pastebin.com/raw/gfBvHUfZ line 1}`
      - `!cmd add !8ball {urlfetch https://pastebin.com/raw/ptiL2Byg line random}`
      - `!cmd add !brimquote Random Brimstone Valorant quote: {urlfetch https://pastebin.com/raw/YhrALJYL line random}`
    - JSON Examples:
      - `!cmd add !chucknorris Random Chunk Norris joke: {urlfetch https://api.chucknorris.io/jokes/random json value}`
      - `!cmd add !dadjoke Random dad joke: {urlfetch https://icanhazdadjoke.com/slack json attachments.0.text}`
- *Note: Each channel has a rate limit of __three__ urlfetches per minute.*

---

## Examples

1. **Adding a Greeting Command:**
   - `!command add !greet Hello, {user}! Welcome to the stream!`

2. **Editing the Greeting Message:**
   - `!cmd edit !greet message Updated message for the greeting command!`

3. **Removing the Greeting Command:**
   - `!cmd remove !greet`

4. **Listing All Commands:**
   - `!cmd list`

5. **URL Fetching - Basic Example:**
   - `!command add !quote {urlfetch https://api.example.com/quotes}`