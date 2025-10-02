# 📱 n8n Agentic WhatsApp Mobile Shop Workflow 🤖

An **agentic AI workflow** built with [n8n](https://n8n.io/) and deployed using **Docker Desktop** that powers a **WhatsApp chatbot** for a **Mobile Shop**.  

This bot can:
- 📦 Take mobile orders directly via WhatsApp  
- 💬 Answer FAQs about the shop (timings, warranty, offers, etc.)  
- 🧠 Use simple memory for context retention  
- 📊 Store orders and inventory in **Google Sheets**  

It integrates with:
- 🌐 **Cloudflare Tunnel** — to securely expose your local n8n instance  
- 📞 **WhatsApp Cloud API** — for messaging  
- 🧠 **Gemini API** — for natural language understanding and responses  
- 📑 **Google Sheets** — for memory and order storage  

---

## 📋 Prerequisites

Before starting, make sure you have:

- 🐳 [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed  
- 🌐 [Cloudflare](https://www.cloudflare.com/) account  
- 🔑 A domain name from [Hostinger](https://www.hostinger.com/) (or any registrar)  
- 📞 [Meta Developer](https://developers.facebook.com/) account with WhatsApp Cloud API access  
- 🤖 [Google AI Studio](https://aistudio.google.com/) Gemini API key  
- 📊 Google Cloud project with **Sheets API** enabled  

---

## 🛠️ Step-by-Step Setup

### 1️⃣ Install Docker Desktop
Download and install Docker Desktop from the official site.  
Check if it’s installed correctly:

```bash
docker --version
docker compose version
```

---

### 2️⃣ Run n8n with Docker

Create a `docker-compose.yml` file in your project:

```yaml
version: '3.7'
services:
  n8n:
    image: n8nio/n8n:latest
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=0.0.0.0
      - N8N_PORT=5678
      - WEBHOOK_URL=https://n8n.your-domain.com/
      - GENERIC_TIMEZONE=Asia/Kolkata
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=changeme
    volumes:
      - ./n8n-data:/home/node/.n8n
```

Start n8n:

```bash
docker compose up -d
```

---

### 3️⃣ Create a Cloudflare Tunnel

Install `cloudflared` and authenticate:

```bash
cloudflared tunnel login
cloudflared tunnel create n8n-tunnel
```

Map a DNS record:

```bash
cloudflared tunnel route dns n8n-tunnel n8n.your-domain.com
```

Run the tunnel:

```bash
cloudflared tunnel run n8n-tunnel --url http://localhost:5678
```

✅ Your local n8n is now accessible at `https://n8n.your-domain.com`

---

### 4️⃣ Domain Setup (Hostinger → Cloudflare)

- Purchase a domain on [Hostinger](https://www.hostinger.com/)  
- Add the domain to Cloudflare  
- Change Hostinger’s nameservers to Cloudflare’s  
- Once DNS propagates, your domain points to the tunnel

---

### 5️⃣ Setup WhatsApp Cloud API

- Go to [Meta Developer Portal](https://developers.facebook.com/)  
- Create an app → Add **WhatsApp** product  
- Get:
  - `WHATSAPP_ACCESS_TOKEN`
  - `WHATSAPP_PHONE_NUMBER_ID`
- Set the webhook URL to:

```
https://n8n.your-domain.com/webhook/whatsapp
```

---

### 6️⃣ Setup Gemini API

- Go to [Google AI Studio](https://aistudio.google.com/)  
- Create a project and enable the **Gemini API**  
- Generate your `GEMINI_API_KEY`  
- Store it in your `.env` file or directly in n8n credentials

---

### 7️⃣ Google Sheets Integration (Memory + Orders)

- Enable **Google Sheets API** in [Google Cloud Console](https://console.cloud.google.com/)  
- Create a service account and download the JSON credentials  
- Share your spreadsheet with the service account email  
- Use the **Google Sheets Node** in n8n to:
  - Store order details  
  - Save user memory/context  

Example Sheets:
- `memory` — user context  
- `orders` — order details  

---

## 🔁 Workflow Structure

Your n8n workflow will typically look like this:

1. **Webhook Trigger** → Receive WhatsApp message  
2. **Google Sheets (Get Row)** → Retrieve memory  
3. **Function Node** → Build prompt  
4. **HTTP Request (Gemini)** → Generate reply  
5. **Google Sheets (Update Row)** → Save memory  
6. **HTTP Request (WhatsApp API)** → Send reply

---

## 🔐 Environment Variables (`.env`)

```env
# n8n
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=supersecret

# Webhook
WEBHOOK_URL=https://n8n.your-domain.com/

# WhatsApp
WHATSAPP_ACCESS_TOKEN=EAA...
WHATSAPP_PHONE_NUMBER_ID=123456789

# Gemini
GEMINI_API_KEY=AIza...

# Google Sheets
GOOGLE_CREDENTIALS_PATH=/path/to/service-account.json
```

---

## 🐳 Extended Docker Compose (with Cloudflared)

```yaml
version: '3.7'
services:
  n8n:
    image: n8nio/n8n:latest
    ports:
      - "5678:5678"
    environment:
      - WEBHOOK_URL=https://n8n.your-domain.com/
    volumes:
      - ./n8n-data:/home/node/.n8n

  cloudflared:
    image: cloudflare/cloudflared:latest
    volumes:
      - ~/.cloudflared:/etc/cloudflared
    command: tunnel run n8n-tunnel
```

---

## ✅ Test Your Setup

- Visit `https://n8n.your-domain.com` to access the n8n dashboard  
- Verify webhook on Meta Developer Portal  
- Send a test WhatsApp message  
- 🎉 Your agent should now respond!

---

## 🔒 Best Practices

- ⚠️ Never commit `.env` or credentials to GitHub  
- 🔑 Rotate your API keys periodically  
- 🔐 Enable Basic Auth or Cloudflare Access for n8n  
- 📈 Monitor usage and logs regularly

---

## 🚀 Future Improvements

- 💳 Add payment gateway (Stripe / Razorpay)  
- 🧠 Integrate vector database for better memory  
- 🧾 Add PDF invoice generation  
- 📦 Add inventory updates and notifications  

---

## 📚 Resources

- [n8n Documentation](https://docs.n8n.io/)  
- [Cloudflare Tunnel Docs](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/)  
- [WhatsApp Cloud API Docs](https://developers.facebook.com/docs/whatsapp/cloud-api)  
- [Gemini API Docs](https://cloud.google.com/vertex-ai/docs/generative-ai/start/quickstarts)  
- [Google Sheets API](https://developers.google.com/sheets/api)

---

### 💡 Conclusion

This project demonstrates how **Agentic Workflows + LLMs + No-Code Automation** can transform a simple mobile shop into an **AI-powered conversational business**.  
With just Docker, n8n, and a few APIs — you can build a scalable, intelligent WhatsApp agent in hours 🚀

---

Made with ❤️ using [Docker Desktop](https://docs.docker.com/desktop/), [n8n](https://n8n.io/), [Gemini](https://aistudio.google.com/), and ☁️ [Cloudflare](https://www.cloudflare.com/)
