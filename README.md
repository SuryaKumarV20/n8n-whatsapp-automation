1. README.md

Save this content into a file named README.md:

📲 WhatsApp Automation – n8n Workflow
This repository contains a no-code automation workflow built using n8n that demonstrates how to create a simple WhatsApp-like webhook handler.

🧠 Use Case
The workflow receives HTTP requests with sender and message information, processes the data via a Function node, and returns a custom response.

🔧 How It Works
Webhook node receives GET request with sender & message query.

Function node parses the input and generates a response.

Output is sent back to the user.

🧪 How to Test
Run n8n:
docker compose up

Open your browser and go to:
http://localhost:5678

Import the workflow:

Click the top right menu → Import from file → Select whatsapp-automation-workflow.json

Click "Execute Node" on the Webhook node to start listening.

Paste this URL in your browser:

http://localhost:5678/webhook-test/whatsapp?sender=Surya&message=Hello%20there

You will see:

{
"message": "Workflow was started"
}

Check the output from the Function node.

📂 Files Included
whatsapp-automation-workflow.json → export of the workflow

.env.example → sample environment config (if needed)

🧾 Example Response
{
"reply": "Hello Surya, you said: "Hello there"",
"status": "success"
}

