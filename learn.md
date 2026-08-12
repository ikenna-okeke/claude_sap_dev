# Commands

- exit to exit the claude code
- ? to see the available commands
- ! : used to start up shell mode, so after entring !, enter also npm install or what ever shell command you want to try

# SLASH COMMANDS (/)

- Talksing channels to comunicate with claude
- Reusable prompt templates that you invoke by typing a slash followed by the command name
- instead of typing long detailed instrauctions every session, you just type /command-name and claude instantly executes the task
- They come in four : 1) Built in commands (provided by claude code like /help, /clear, /model), 2)Skills (user defined commands created as SKILL.md files), 3) Plugin commands (from installed plugins) and 4) MCP prompts (from MCP servers)

# TOP 10 SLASH Commands

- /help : shows all available slash commands in your current session
- /clear: clears the conversation history and starts afresh (aliases /reset, /new). use this when context becomes too large or you want to switch to a completely new task
- /compact : compresses the conversation context to save tokens, with optional focus instructions. it focuses on the authentication module only useful in long sessions. Keeps calaude focused on what matters without losing important context
- /model : swithes the AI model mid-session. use this to switch between claude models
- /init Initializes a claude.md file for your project. The persistent memory file claude reads every session. This is your project instruction manual for claude. it stores coding conventions, architecture rules and team standards.
- /memory: opens and edits your claude.md memory file directory or toggles auto-memory. Quickly updates claudes persistent context, add new rules, coding standards or project notes without leaving session
- /context Visualizes your current context window usage as a colored grid. Helps you see how much of your context is consumed. essential for long sessions to avoid hitting limits
- /plan: puts claude into planning mode before it starts executing tasks. It refactors the entire order management module, claude will first lay out a structured plan and wait for your approvval before touching any code. great for large risky changes
- /rewind: Rewinds the converstaion and optionally reverts code changes (alias /checkpoint). /rewind your undo button- rolls back both convos and the file edits when claude goes offtrack
- /mcp : manages your MACP server connections and OAuth. Connects, disconnects or inspects external tools like github, jira , google drive directly from the claude session

# COMMANDS

- claude -r : connects to an existing session
- /rename session_name : can be use to renme a particular session while still in the session. eg /rename JIRA12345: Devlopments of s4 extension
- /logout :logs you out of an account
- /login : logs you into another account
- /export FILENAME: exports your context into the the provided FILENAME so you dont lose them
- /extra for checking your usage and getting extra tokens
- /model : shows which model ou are using and to switch a model
- /init : generates a claude.md file for your project
- /plan WHAT I WANT TO DO: this first geneates the plan of that instruction and i you approve it then creates the changes
- /permissions : gives permission for a tool
