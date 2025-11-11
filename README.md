# 🧠 Humanizer — AI Chat App

**Humanizer** is a modern AI-powered chat application built with **Next.js** that makes GPT conversations feel **natural, emotional, and human-like** through advanced humanizing prompts.
It includes **Clerk authentication** for secure user management and **Stripe integration** for premium access and subscription handling.

---

## 🚀 Key Features

* 💬 **AI Chat with Humanizing Prompts**
  Interact with GPT in a more natural, emotionally intelligent, and context-aware way.
  Each response is carefully crafted to sound human — not robotic.

* 🔐 **Clerk Authentication**
  Secure sign-in and user management using Clerk’s robust authentication system.

* 💸 **Stripe Integration**
  Handle payments, premium subscriptions, and feature-based access through Stripe.

* ⚡ **Next.js App Router**
  Fully built on Next.js 14+ for optimized performance, fast routing, and server actions.

* 🪄 **Modern UI/UX**
  Clean, minimalistic interface built with Tailwind CSS and responsive layouts for all devices.


---

## 🧩 Tech Stack

**Frontend:**

* Next.js 14 (App Router)
* React
* Tailwind CSS

**Backend / APIs:**

* GPT (via OpenAI API or compatible model endpoint)
* Clerk (Authentication)
* Stripe (Payments & Subscriptions)

**Database (optional):**

* MongoDB / PostgreSQL (for user chats, subscription data, etc.)

---

## ⚙️ Setup & Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/humanizer-chatapp.git
cd humanizer-chatapp
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Add Environment Variables

Create a `.env.local` file in the root directory and include your API keys:

```bash
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
OPENAI_API_KEY=your_openai_api_key
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret
```

### 4. Run the Development Server

```bash
npm run dev
```

The app will be live at **[http://localhost:3000](http://localhost:3000)**

---

## 🧠 How It Works

1. **User logs in** securely via Clerk.
2. The user accesses the chat interface and interacts with the **GPT model**.
3. Responses are **humanized** using a custom prompt that improves tone, empathy, and fluency.
4. **Free-tier** users have limited chat access; **premium** users (via Stripe subscription) unlock full chat history and extended features.

---

## 💡 Future Enhancements

* 🗣️ Voice chat mode (speech-to-text + text-to-speech).
* 🧩 Custom prompt templates for user personalities.
* 📊 Dashboard for conversation insights.
* 🌐 Multi-language humanization support.

---

## 🏷️ Tags

`#NextJS` `#GPT` `#Clerk` `#Stripe` `#AIChatApp` `#Humanizer` `#FullStack`
