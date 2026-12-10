# WhatsApp Wellness Reminder Bot

A Jupyter-based reminder app that sends WhatsApp messages (water, tablet, workout, motivation) using the Twilio WhatsApp Sandbox. Built as a supportive daily-habit tool for people managing PCOS/PCOD routines.

## Features
- Register a name, WhatsApp number, tablet time and gym time
- One-click reminder buttons: water, tablet, workout, motivation
- Credentials loaded from environment variables (nothing secret in the code)

## Setup
1. Create a free [Twilio](https://www.twilio.com) account and open the **WhatsApp Sandbox**.
2. From your phone, send the sandbox join code to the sandbox number.
3. Copy `.env.example` to `.env` and fill in your Account SID and Auth Token.
4. Install and run:
```bash
pip install -r requirements.txt
jupyter notebook whatsapp_reminder.ipynb
```

## Notes
- Messages are sent when you click a button; automatic scheduling at the registered times is a planned next step.
- Never commit your `.env` file. It is listed in `.gitignore`.
