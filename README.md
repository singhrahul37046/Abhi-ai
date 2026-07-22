# Abhi-AI Pro 🤖

**Ek powerful AI chatbot jo DeepSeek AI ko use karta hai - API key runtime mein daal sakte ho!**

## ✨ Features

- ✅ **No Hardcoded API Keys** - Code mein API key safe nahi padta
- ✅ **Interactive Web Chat** - Browser mein directly chat karo
- ✅ **DeepSeek Chat Model** - Latest AI model
- ✅ **Easy Setup** - Sirf API key dalo aur chat karo!
- ✅ **Error Handling** - Safe aur stable
- ✅ **Conversation History** - Pichla context yaad rehta hai

## 🚀 Quick Start

### Option 1: Web Interface (GitHub Pages) 🌐

1. **Go to:** [Abhi-AI Pro Live](https://singhrahul37046.github.io/Abhi-ai/)
2. **Get API Key:** https://platform.deepseek.com/api_keys se copy karo
3. **Paste Key:** Web interface mein daal do
4. **Start Chatting:** Aur chat karo!

### Option 2: Terminal/CLI (Node.js) 💻

#### Prerequisites Install Karo
Teri machine mein ye hona chahiye:
- **Node.js** (version 24+) - [Download karo](https://nodejs.org/)
- **npm** (Node ke saath aata hai)

Check karne ke liye:
```bash
node --version
npm --version
```

#### Setup Steps

```bash
# Step 1: Repo clone karo
git clone https://github.com/singhrahul37046/Abhi-ai.git
cd Abhi-ai

# Step 2: Dependencies install karo
npm install

# Step 3: App run karo
npm start
```

#### Chat Karna Start Karo

```
🔑 Apna DeepSeek API key enter karo:
> sk-or-v1-xxxxxxxxxxxxx

⏳ Connecting to DeepSeek AI...
✅ Successfully connected!

👤 Tum: Namaste! Tum kaun ho?
⏳ Soch raha hoon...

🤖 Abhi: Namaste! Main DeepSeek AI hoon, Deepseek ka banaya hua model...
```

## 💬 Commands (CLI mein)

| Command | Action |
|---------|---------|
| `exit` | App close karo |
| `quit` | App close karo |
| `q` | App close karo |

## 🔐 Security Tips

- ⚠️ **API key code mein KABHI paste mat karo**
- ✅ Terminal prompt ya web interface mein key enter karo
- 🔒 Key public nahi karna
- 💰 API usage limit set kar sake ho DeepSeek console se

## 📊 API Usage (DeepSeek)

- **Model**: deepseek-chat
- **Max Tokens**: 1024 per request
- **Pricing**: Check karo [DeepSeek Pricing](https://platform.deepseek.com/pricing)
- **Rate Limits**: API documentation mein check karo

## 🛠️ Troubleshooting

### Error: "Network Error" or "Failed to fetch"
- Internet connection check karo
- API key sahi se copy kiya?
- DeepSeek API status check karo: https://platform.deepseek.com/status

### Error: "API key invalid"
- Key sahi se copy kiya? (`sk-or-v1-` se start hona chahiye)
- Key valid hai? (https://platform.deepseek.com/api_keys par check karo)
- Key ko accidentally modify to nahi kiya?

### App nahi chal raha? (CLI)
```bash
# Fresh install try karo
rm -rf node_modules package-lock.json
npm install
npm start
```

### CORS Error on Web?
- Browser console mein error check karo
- Apna DeepSeek API key sahi diya?
- DeepSeek API endpoint accessible hai?

## 📚 Aur sikhne ke liye

- [DeepSeek Documentation](https://platform.deepseek.com/docs)
- [DeepSeek Models](https://platform.deepseek.com/docs/models)
- [API Reference](https://platform.deepseek.com/docs/api/overview)

## 🎯 Features In Progress

- [ ] Chat history save karna
- [ ] Multiple conversation threads
- [ ] Model selection options
- [ ] Custom system prompts
- [ ] Export chat as PDF

## 📝 License

MIT License - Free aur open source!

## 👨‍💻 Author

**Rahul Singh** - [@singhrahul37046](https://github.com/singhrahul37046)

---

**Made with ❤️ for AI lovers!**

### 🐛 Bugs ya suggestions?

[Create an issue](https://github.com/singhrahul37046/Abhi-ai/issues) par submit karo!