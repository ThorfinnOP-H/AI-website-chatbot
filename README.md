# AI-Powered Website Chatbot 🤖

## Overview
This project is an automated, intelligent chatbot integrated into a sample website to handle user inquiries in real-time. It leverages **n8n** for workflow automation, the **ChatGPT API** for generating dynamic responses, and **Google Sheets** as a lightweight database to seamlessly log all user interactions and chat histories.

## 🛠️ Tech Stack
* **Workflow Automation:** n8n
* **AI Integration:** OpenAI ChatGPT API
* **Database:** Google Sheets
* **Frontend:** HTML/CSS/JavaScript (Sample Website)

## ⚙️ How It Works
1. **User Input:** A visitor types a message into the chat widget on the sample website.
2. **Webhook Trigger:** The frontend sends the message to an n8n webhook URL.
3. **AI Processing:** n8n forwards the query to the ChatGPT API, which generates an intelligent, context-aware response.
4. **Data Logging:** n8n simultaneously connects to the Google Sheets API to log the user's message, the AI's response, and a timestamp.
5. **Response Delivery:** The workflow returns the AI-generated response back to the website frontend, displaying it to the user.

## 🚀 Key Features
* **Real-time Responses:** Instant AI-driven replies to user queries.
* **Automated Data Entry:** Zero manual effort required to track leads or chat logs, as everything is dynamically stored in Google Sheets.
* **Easily Scalable:** The n8n architecture allows for quick integration with other CRMs or notification systems (like Slack or Telegram) in the future.

## 💻 Setup & Installation (Local Testing)
1. Import the n8n workflow JSON file (provided in this repository) into your n8n instance.
2. Add your **OpenAI API Key** to the ChatGPT node credentials.
3. Authenticate the **Google Sheets node** with your Google account and link it to an empty spreadsheet.
4. Copy the Webhook URL from the n8n start node and paste it into the `script.js` file of the sample website frontend.
5. Open `index.html` in your browser and start chatting!

