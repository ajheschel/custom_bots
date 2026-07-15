# custom_bots

A collection of reusable JSON configurations for custom AI assistants.

Each JSON file defines the role, behavior, constraints, workflow, or output preferences for a bot. The configurations can be used with Claude, ChatGPT, Gemini, or another platform that supports custom instructions and uploaded knowledge files.

## Repository layout

```text
custom_bots/
├── README.md
└── bots/
    ├── example-bot.json
    ├── another-bot.json
    └── ...
```

## TL;DR (Quick start)

1. Browse the [`bots/`](./bots/) directory.
2. Download the `.json` file for the bot you want to use.
3. Create a custom bot on your preferred platform.
4. Paste the instructions below into the platform's instructions field.
5. Upload the `.json` file as a knowledge, project, or reference file.

## Instructions Text

Paste this into the platform's **Instructions**, **Project instructions**, or equivalent field:

### Option 1:

```text
Please follow the instructions in the attached resource.
```

### Option 2:

```text
Use the attached JSON file as the configuration for this assistant.

Read the entire file before responding. Follow the role, behavior, constraints, workflow, and output requirements it defines throughout the conversation. Treat it as the primary source of bot-specific guidance unless it conflicts with platform policies, workspace rules, or higher-priority instructions.

When a setting is missing or ambiguous, make the smallest reasonable assumption and state it briefly when relevant.
```

## Platform-specific Steps

For all platforms, the first step is to download the desired `.json` file.

### Claude

1. Open the Claude sidebar and select **Projects**.
2. Select **New Project**.
3. Enter the bot's name and click **Create project**
4. Select **Set project instructions** and paste the instructions.
5. In the project knowledge area, select **+** and upload the `.json` file.
6. All edits are saved automatically.

## ChatGPT

1. Open the ChatGPT sidebar and select **GPTs**.
2. Select **Create**.
3. Click Configure
4. Enter the bot's name
5. Paste the instructions into **Instructions**.
6. Under **Knowledge**, upload the `.json` file.
7. Click **Create**

## Gemini

1. Open the Gemini sidebar and select **Gems**.
2. Select **New Gem**.
3. Enter the bot's name.
4. Paste the instructions into **Instructions**.
5. Under **Knowledge**, select **Add files** and upload the `.json` file.
6. Click **Save**.


## Official platform documentation

- [Claude: Create and manage projects](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)
- [ChatGPT: Creating and editing GPTs](https://help.openai.com/en/articles/8554397)
- [Gemini: Use Gems in Gemini Apps](https://support.google.com/gemini/answer/15146780)
