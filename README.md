# AI Expense Tracker 💰

An AI-powered expense tracking workflow built using **n8n, Google Gemini, Telegram Bot, and Google Sheets**.

## 🚀 Features

- Add expenses through Telegram messages.
- Understand natural language inputs.
- Supports English, Malayalam, and Manglish.
- Automatically identifies expense date, amount, description, and category.
- Stores expense records in Google Sheets.
- Ask questions about previous expenses.
- Get expense summaries and total spending.

## 🛠️ Technologies Used

- n8n – Workflow automation
- Google Gemini – AI-powered message understanding
- Telegram Bot – User interaction
- Google Sheets – Expense storage

## ⚙️ How It Works

1. Send an expense message through Telegram.
2. Google Gemini analyzes the message.
3. The workflow identifies whether it is a new expense or a query.
4. New expenses are saved in Google Sheets.
5. For queries, the AI analyzes existing expense records and sends a response through Telegram.

## 📂 Project Files

- `EXPENSE TRACKER og.json` – Exported n8n workflow.

## 🔧 Setup

1. Import the JSON workflow into n8n.
2. Configure your Telegram Bot credentials.
3. Connect your Google Gemini API.
4. Connect your Google Sheets account.
5. Select your expense database spreadsheet.
6. Activate the workflow.

## 📌 Example Messages

- `Spent 200 on petrol`
- `Yesterday I spent 150 on food`
- `ഇന്ന് 100 രൂപ ഭക്ഷണത്തിന് ചെലവാക്കി`
- `How much did I spend this month?`
- `Show my total food expenses`

## 👨‍💻 Author

Created as an AI-powered workflow automation project.

## 📄 License

This project is open-source and available under the MIT License.
