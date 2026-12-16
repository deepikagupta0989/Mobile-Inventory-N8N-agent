# Mobile Inventory Management Agent

A conversational AI agent built with **n8n**, **OpenAI**, and **Airtable** that lets you search and update mobile phone inventory using plain natural language.

<img width="2287" height="1175" alt="Screenshot 2026-12-16 234043" src="https://github.com/user-attachments/assets/e37ff108-c0c0-42a3-8639-2308713c9acc" />


## Overview

Instead of opening a spreadsheet or dashboard, you chat with the agent:

- "How many iPhone 15 units are in stock?" → the agent searches Airtable and replies with the stock count.
- "Update Samsung S24 stock to 10." → the agent finds the record and updates it.

The agent keeps session memory, so follow-up questions like "and what about the 128GB variant?" work as expected.

## Features

- Natural-language inventory lookup
- Natural-language record updates
- Conversational memory across a chat session
- Tool-calling: the agent decides on its own when to search and when to update

## Architecture

| Component | Role |   |---|---|
| Chat Trigger | Receives the user's message |
| AI Agent | Orchestrates reasoning and tool selection |
| OpenAI Chat Model | Language model powering the agent |
| Simple Memory | Stores recent conversation
