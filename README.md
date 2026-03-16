# AI Business Assistant

AI Business Assistant is an automation system that helps businesses manage customer messages automatically.  
It receives messages from clients, analyzes the intention using artificial intelligence, stores the information, and responds automatically.

This project demonstrates how automation and AI can be combined to improve customer interaction workflows.

---

## Features

- Receive client messages through a Webhook
- AI analyzes the customer's intention
- Automatic classification of requests
- Store customer data in Google Sheets
- Automatic responses to the client
- Simple web interface to test the bot

---

## Technologies Used

- n8n (workflow automation)
- AI API (for intention analysis)
- Google Sheets
- HTML
- CSS
- JavaScript

---

## System Architecture

The automation works with the following flow:

Client (HTML Form)
↓
Webhook (n8n)
↓
AI analyzes the message
↓
Switch Node (reservation / question / support)
↓
Store data in Google Sheets
↓
Send automatic response

---

## Example Request

The system expects a JSON request like this:

```json
{
  "name": "Carlos",
  "message": "I want to book an appointment for tomorrow"
}
```
---

## Example Response
```
{
  "response": "Perfect, we received your reservation request. Our team will contact you soon."
}
```
---

## Interface Images

![Alt text](Interface_Images/image1.png)

![Alt text](Interface_Images/image2.png)

![Alt text](Interface_Images/image3.png)

