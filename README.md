# AI Calendar Assistant (Telegram × OpenAI × Gmail)

![screentshot](docs/screenshot-agent1.png)
![screentsho2](docs/screenshot-agent2.png)

![n8n](https://img.shields.io/badge/n8n-workflow-orange)
![AI](https://img.shields.io/badge/AI-OpenAI-blue)
![Telegram](https://img.shields.io/badge/Telegram-bot-2CA5E0)
![Status](https://img.shields.io/badge/status-active-success)

An **AI-powered calendar assistant** built with **n8n** that allows users to manage their calendar through **Telegram** using natural language. The system leverages **OpenAI agents** and **Gmail-based calendar signals** to create, update, and manage events through conversational requests.

---

## Table of Contents

* [About the Project](#about-the-project)
* [Features](#features)
* [Workflow Overview](#workflow-overview)
* [Built With](#built-with)
* [Getting Started](#getting-started)
* [Configuration](#configuration)
* [Usage](#usage)
* [Limitations](#limitations)
* [License](#license)

---

## About the Project

This project consists of **two coordinated n8n workflows** that together form a conversational AI calendar assistant.

The **main workflow** receives user messages from Telegram and forwards them to an OpenAI-powered agent for intent understanding. When calendar actions are required, the agent invokes a **sub-workflow** that connects to a dedicated calendar management agent. This secondary agent uses Gmail data and calendar logic to create, modify, or retrieve events.

The system is designed to feel natural, responsive, and fully automated.

---

## Features

* Natural language calendar management via **Telegram**
* AI-powered intent parsing using **OpenAI**
* Two-workflow architecture (controller + calendar agent)
* Event creation, updates, and retrieval
* Gmail integration for calendar context
* Modular and extensible n8n design

---

## Workflow Overview

1. User sends a message via Telegram
2. Main workflow receives and forwards the request to OpenAI
3. OpenAI agent interprets intent and parameters
4. Calendar sub-workflow is invoked when needed
5. Calendar agent manages events using Gmail data
6. Response is sent back to the user on Telegram

---

## Built With

* **n8n**
* **OpenAI**
* **Telegram Bot API**
* **Gmail API**
* **Google Calendar (via Gmail context)**

---

## Getting Started

### Prerequisites

* n8n instance (self-hosted or cloud)
* Telegram Bot Token
* OpenAI API key
* Google account with Gmail access

### Installation

1. Clone the repository
2. Import both workflow JSON files into n8n
3. Configure credentials in n8n
4. Link the main workflow to the calendar sub-workflow
5. Activate workflows

---

## Configuration

You can customize:

* Telegram command behavior
* AI agent instructions and constraints
* Calendar rules and conflict handling
* Timezone and date parsing logic
* Notification and confirmation messages

---

## Usage

Send natural language messages such as:

* “Schedule a meeting tomorrow at 3pm”
* “Move my call with John to Friday”
* “What meetings do I have today?”

The assistant handles the rest automatically.

---

## Limitations

* Requires Gmail and calendar access
* Accuracy depends on natural language clarity
* API usage subject to OpenAI and Telegram limits

---

## License

Distributed under the MIT License. See `LICENSE` for more information.

---

If you want, I can also:

* Add **architecture diagrams**
* Create **separate READMEs per workflow**
* Optimize this for **public demos**
* Simplify it for **non-technical users**
