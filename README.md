🍳 Zero-Waste Chef — AI Recipe Generator

"Cooking with a conscience."

An AI-powered n8n workflow that turns leftover ingredients into zero-waste recipes, aligned with UN Sustainable Development Goal 2 (Zero Hunger). Built with Google Gemini and LangChain inside n8n.

🌍 What It Does
You give it ingredients → It gives you:

A full recipe with step-by-step instructions
How much food waste was prevented (in grams)
An environmental impact fact linked to SDG 2
A storage tip to keep your ingredients fresh longer


🧠 Workflow Architecture
Chat Interface (Trigger)
        ↓
Zero-Waste Chef Agent (LangChain)
        ↑               ↑
Google Gemini Model   Conversation Memory
NodeTypePurposeChat InterfacechatTriggerReceives user messagesZero-Waste Chef AgentagentCore AI with SDG 2 system promptGoogle Gemini ModellmChatGoogleGeminiLanguage model (PaLM API)Conversation MemorymemoryBufferWindowKeeps chat history in context

✅ Requirements

n8n (self-hosted or cloud)
A Google Gemini (PaLM) API key — get one at Google AI Studio
n8n version that supports @n8n/n8n-nodes-langchain


🚀 How to Use (Step by Step)
Step 1 — Import the Workflow

Open your n8n dashboard
Click Workflows in the left sidebar
Click + Add Workflow → Import from file
Upload the zero-waste-chef.json file from this repo
Click Import


Step 2 — Set Up Your Google Gemini API Key

Go to Google AI Studio and generate an API key
In n8n, go to Settings → Credentials
Click + Add Credential
Search for Google PaLM API and select it
Paste your API key and click Save
Go back to your workflow, click the Google Gemini Model node
Under Credentials, select the credential you just created


Step 3 — Activate the Workflow

Open the imported workflow
Toggle the Active switch in the top-right corner to turn it ON
You should see the status change to Active


Step 4 — Test It

Click the Chat Interface node
Click Open Chat (or use the chat panel on the right)
Type your ingredients, for example:

I have tomatoes, onions, garlic, and leftover rice

The AI will respond with a full recipe + sustainability impact


Step 5 — Example Output
# 🍳 Tomato Garlic Fried Rice
---
### 📝 INSTRUCTIONS
* Step 1: Heat oil in a pan over medium heat...
* Step 2: Sauté garlic and onions until golden...
* Step 3: Add rice and tomatoes, stir fry for 5 minutes...

### 🌍 SUSTAINABILITY IMPACT
* Food Waste Prevented: ~320 grams
* Environmental Fact: Using leftover rice reduces methane emissions from food decomposition, directly supporting SDG 2.
* Chef's Storage Tip: Store cooked rice in an airtight container in the fridge for up to 3 days.
---
*"Cooking with a conscience."*

⚠️ Important Notes

Never share your actual Google API key publicly
The YOUR_CREDENTIAL_ID placeholder in the JSON must be replaced with your own n8n credential after import
Streaming is enabled by default — responses appear word by word in the chat


📁 Files in This Repo
FileDescriptionzero-waste-chef.jsonThe n8n workflow fileREADME.mdThis file

🤝 Contributing
Feel free to fork this repo and improve the system prompt, add new tools, or connect it to other APIs. Pull requests are welcome!

📜 License
MIT License — free to use, modify, and share.

Built with ❤️ for SDG 2 — Zero Hunger