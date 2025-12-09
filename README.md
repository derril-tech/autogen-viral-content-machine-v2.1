# 🚀 Viral Content Machine
**Powered by OpenAI + Multi-Agent AI**

🌐 **[View Live Application](https://autogen-viral-content-machine.vercel.app)**

> **Transform a simple campaign brief into viral-ready content across X, LinkedIn, and Instagram. Watch four specialized AI agents collaborate in real-time to create platform-optimized posts, visual prompts, and posting schedules—all in seconds.** ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB.svg)](https://react.dev/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1--mini-green.svg)](https://openai.com/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-blueviolet.svg)](https://railway.app/)
[![Vercel](https://img.shields.io/badge/Deploy-Vercel-black.svg)](https://vercel.com/)

---

## ✨ What It Does

Viral Content Machine is an intelligent campaign generation platform that uses a **multi-agent AI workflow** to:

1. **Analyze Trends** — Trend Scout identifies current viral topics and audience interests
2. **Create Copy** — Copywriter crafts platform-native content for X, LinkedIn, and Instagram
3. **Design Visuals** — Designer generates detailed prompts for AI image generation
4. **Optimize Schedule** — Scheduler creates posting schedules for maximum engagement

All orchestrated seamlessly with real-time visibility into agent collaboration.

---

## 🎯 Core Features

### 🤖 **AI-Powered Campaign Generation**
- **Real OpenAI Integration** — GPT-4.1-mini for intelligent, context-aware responses
- **Multi-Agent Orchestration** — Four specialized agents working in sequence
- **Context-Aware Conversations** — Each agent builds on previous agent insights
- **Enhanced Prompts** — Fine-tuned system prompts for maximum quality output

### 📊 **Rich Campaign Management**
- **Campaign Dashboard** — Browse, search, and filter past campaigns
- **Real-Time Playground** — Watch agents collaborate with live transcript
- **Agent Visualization** — Interactive network diagram showing agent interactions
- **Campaign Analytics** — Metrics on content count, platform distribution, and engagement

### 🎨 **Modern UI/UX**
- **Three-Pane Layout** — Config, Transcript, and Artefacts (responsive on mobile)
- **Mobile-Optimized** — Tab-based interface for seamless mobile experience
- **Dark/Light Mode** — Beautiful theme with system preference support
- **Touch-Friendly** — 44px+ touch targets, optimized for mobile devices

### 📱 **Complete Feature Set**

| Feature | Description |
|---------|-------------|
| 🎯 **Multi-Platform Content** | Generate optimized posts for X, LinkedIn, Instagram |
| 📝 **Campaign Templates** | Pre-built templates for quick starts |
| 📊 **Analytics Dashboard** | Track content metrics and platform distribution |
| 🔄 **Campaign Refinement** | Iteratively improve campaigns with AI |
| 📤 **Export Campaigns** | Download as JSON or PDF |
| 🔗 **Shareable Links** | Share campaigns with public links |
| 📅 **Posting Schedules** | AI-optimized posting times per platform |
| 🎨 **Visual Prompts** | Detailed prompts for AI image generation |
| 💾 **Campaign History** | Save and revisit past campaigns |
| 🔍 **Search & Filter** | Find campaigns quickly |

---

## 🏗️ Tech Stack

### **Frontend** ⚛️
| Technology | Purpose |
|------------|---------|
| **Next.js 16** | React 19 with App Router, Server Components |
| **TypeScript** | Type-safe development, strict mode |
| **MUI (Material UI)** | Primary component library |
| **Tailwind CSS** | Utility-first styling |
| **shadcn/ui** | Beautiful primitives where needed |
| **Lucide Icons** | Modern icon set |

### **Backend** 🐍
| Technology | Purpose |
|------------|---------|
| **FastAPI** | High-performance Python API |
| **OpenAI GPT-4.1-mini** | Intelligent agent responses |
| **Pydantic v2** | Data validation and serialization |
| **Python 3.11+** | Modern async/await patterns |

### **Data & Cache** 💾
| Technology | Purpose |
|------------|---------|
| **Supabase** | PostgreSQL persistence with RPC functions |
| **Upstash Redis** | Job queue & caching (optional) |

### **External APIs** 🔌
| API | Purpose |
|-----|---------|
| **OpenAI** | GPT-4.1-mini for agent responses |

### **Deployment** 🚀
| Platform | Service |
|----------|---------|
| **Vercel** | Frontend hosting with edge functions |
| **Railway** | Backend API deployment |

---

## 📖 User Guide

### Getting Started

1. **Enter Campaign Brief** — Describe your product, target audience, platforms, and vibe
2. **Choose Template (Optional)** — Start from a pre-built template
3. **Run Campaign** — Watch four AI agents collaborate in real-time
4. **Explore Results** — Review platform-specific posts, visual prompts, and schedule
5. **Refine & Export** — Iterate on campaigns or export as JSON/PDF

### Understanding Your Results

| Section | What It Shows |
|---------|---------------|
| **Agent Transcript** | Full conversation between four specialized agents |
| **Platform Content** | Optimized posts for X, LinkedIn, Instagram |
| **Visual Prompts** | Detailed prompts for AI image generation tools |
| **Posting Schedule** | AI-optimized times for maximum engagement |
| **Analytics** | Content metrics and platform distribution |

### Pro Tips

- **Be specific** with your campaign brief for better results
- **Use templates** to quickly start common campaign types
- **Refine campaigns** to iterate and improve content
- **Export campaigns** to share with your team
- **Check analytics** to understand content distribution

---

## 🎨 Customization

### Theme Options
- ☀️ **Light Mode** — Clean, professional interface
- 🌙 **Dark Mode** — Easy on the eyes (default)
- 🖥️ **System** — Follows OS preference

### Campaign Options
- **Templates** — Pre-built campaign templates
- **Custom Briefs** — Full control over campaign input
- **Refinement** — Three types: improve, regenerate, adjust

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| Campaign Generation | ~5-15 seconds |
| Frontend Bundle | Optimized with Next.js |
| Mobile Performance | 60fps, touch-optimized |
| API Response Time | < 500ms (p95) |
| Mobile Ready | ✅ Yes (fully responsive) |

---

## 🛡️ Security

- ✅ Environment variables for all secrets
- ✅ CORS protection for API endpoints
- ✅ Input sanitization and validation
- ✅ Graceful error handling
- ✅ Secure Supabase RPC functions

---

## 👨‍💻 Creator

**Derril Filemon**

This project demonstrates proficiency in:
- 🤖 **AI/ML Integration** — OpenAI GPT-4.1-mini, multi-agent orchestration, prompt engineering
- ⚛️ **Modern React** — Next.js 16, React 19, Server Components, App Router
- 🐍 **Python Backend** — FastAPI, async/await, Pydantic v2, structured logging
- 🎨 **UI/UX Design** — Responsive design, mobile-first, accessibility, dark mode
- ☁️ **Cloud Architecture** — Supabase, Redis, Railway, Vercel, edge deployment
- 🔧 **DevOps** — CI/CD, environment management, health checks, monitoring
- 📱 **Mobile Optimization** — Touch targets, responsive layouts, performance optimization

---

## 🙏 Acknowledgments

- **[OpenAI](https://openai.com/)** — GPT-4.1-mini API
- **[Supabase](https://supabase.com/)** — Database & RPC functions
- **[Upstash](https://upstash.com/)** — Redis caching
- **[Railway](https://railway.app/)** — Backend deployment
- **[Vercel](https://vercel.com/)** — Frontend hosting
- **[MUI](https://mui.com/)** — Component library
- **[Tailwind CSS](https://tailwindcss.com/)** — Utility-first CSS

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

[Live Demo](https://autogen-viral-content-machine.vercel.app) 

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/yourusername)

</div>
