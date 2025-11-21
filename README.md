 🍽️ Restaurant AI Agent & Automated Order System (N8n)

This repository contains the complete workflow setup, configuration files, and documentation for a fully automated Restaurant AI Agent, built using N8N.  
The system answers customer queries, provides restaurant information, and collects structured food orders — all integrated directly with Google Sheets.
Watch video here : https://docs.google.com/videos/d/1ypnaeAa0vTmHTdK5hj8eK3uB7z4CJvylSPTI3TWRois/edit?usp=sharing

🚀 Features

🔹 AI-Powered Restaurant Assistant
- Answers FAQs about services, menu, dishes, timings, and policies  
- Handles customer queries 24/7  
- Provides instant responses based on connected restaurant data  

🔹 Automated Order-Taking System
- Takes complete customer order details  
- Extracts:
  - Name  
  - Phone Number  
  - Email  
  - Delivery Address  
  - Order Items  
  - Total Price  
  - Special Instructions  
- Completely structured output using an LLM → Tool Call  

 🔹 Clean & Organized Google Sheets Storage
- Every order is added in google sheet
- Accurate formatting using Workflow 2  
- Eliminates messy or unstructured data in sheets  

🔹 Multi-Workflow Architecture
This system uses two workflows:

 1️⃣ Main AI Agent Workflow
- Communicates with customers  
- Captures order details  
- Calls the tool `send_order_data`  
- Passes structured JSON to Workflow 2  

 2️⃣ Order Writer Workflow
- Receives clean formatted data  
- Writes every field into Google Sheets  
- Creates a new row for each order  




 🛠️ How It Works (Short Explanation)

1. Customer interacts with the AI chatbot on the restaurant website  
2. The AI agent extracts all order details  
3. Agent triggers a **tool call** (`send_order_data`)  
4. Workflow 1 sends structured JSON to Workflow 2  
5. Workflow 2 writes data into Google Sheets with clean formatting  
6. Restaurant receives well-organized orders automatically  

---

 🔧 Requirements

- N8N account  
- Google Sheets integration  
- Website where the agent is embedded  
- Workflow file from this repository  

---

 📥 Importing the Workflow

1. Download the `workflow.json` file  
2. Open NA10 → Import Workflow  
3. Configure:
   - Sheet ID  
   - Agent Prompt  
   - Tool parameters  
4. Connect the workflow with your website chatbot  
5. Test the full ordering cycle  

---

 🌐 Deployment

The AI agent can be embedded in:

- Restaurant website  
- Landing page  
- Mobile-responsive site  
- Ordering portal  

Simply copy the NA10 embed script and paste it into your website HTML.

---
 🧩 Customization Options

You can extend the system with:

- Menu recommendations  
- Delivery radius validation  
- Price calculation  
- Payment integration  
- WhatsApp notifications  
- Dashboard for order monitoring  

---

## 🤝 Contributions

Pull requests are welcome!  
If you’d like to improve the prompt, schema, or workflow logic, feel free to contribute.

---

 📞 Support

For issues:  
Create a GitHub issue or contact me directly if you need help improving the agent, prompts, or workflow automation.

---

⭐ If you like this project

Please give the repository a star ⭐ — it helps others discover the project!



## 📁 Repository Structure

