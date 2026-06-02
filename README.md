# 🤖 Personal AI Life Agent (Discord & Telegram Bot)

> **Status: Current IP / Active Development**
>
> A personal AI agent accessible via **Discord** and **Telegram** that handles daily health tracking, mood logging, reminders, calendar management, and open-ended conversational interactions — powered by a multi-LLM agentic pipeline designed for **low cost** and **high personalization**.
>
> ---
>
> ## 📌 Project Overview
>
> This project is a fully personalized AI life assistant built on a multi-agent orchestration architecture. It integrates with popular messaging platforms (Discord & Telegram) so you can interact with your agent naturally — no new apps, no dashboards — just chat.
>
> The agent understands context across sessions, routes tasks intelligently to specialized sub-agents, dynamically selects the most cost-efficient LLM for each task, and maintains a persistent memory of your health, mood, and schedule over time.
>
> ---
>
> ## ✨ Key Features
>
> - **Health Tracking** — Log daily health metrics via natural language (e.g., "I slept 7 hours and had a headache today")
> - - **Mood Logging** — Capture mood entries and sentiment patterns over time
>   - - **Reminders** — Set, update, and receive natural language reminders
>     - - **Calendar Management** — Query and manage calendar events conversationally
>       - - **Open-Ended Conversations** — General-purpose AI assistant with personal context
>         - - **Cross-Session Memory** — Persistent long-term memory of your patterns, goals, and preferences
>           - - **Multi-Platform** — Available on both Discord and Telegram simultaneously
>             - - **Cost-Optimized** — Dynamic LLM routing to minimize API costs without quality loss
>              
>               - ---
>
> ## 🏗️ Architecture
>
> ### Multi-Agent Orchestration Layer
>
> Built using **LangChain**, the system coordinates a set of specialized agents, each with:
> - Scoped tool access relevant to its domain
> - - Isolated memory context
>   - - Intent routing logic for handling cross-agent conversation threads
>    
>     - **Specialized Agents:**
>     - - `HealthAgent` — Handles health metric logging and retrieval
>       - - `MoodAgent` — Manages mood entries and pattern analysis
>         - - `ReminderAgent` — Handles reminder creation, updates, and triggering
>           - - `CalendarAgent` — Manages calendar queries and event operations
>             - - `ConversationAgent` — General-purpose dialogue with personal context
>              
>               - ### Memory Architecture
>              
>               - | Memory Type | Scope | Storage |
>               - |---|---|---|
>               - | Short-term | Within a session | In-memory conversation buffer |
> | Long-term | Across sessions | Vector store (RAG) |
>
> The agent maintains short-term conversation context within each session and retrieves relevant long-term history (health logs, mood patterns, calendar events) via RAG to produce contextually aware responses.
>
> ### LLM Gateway Orchestration Layer
>
> A custom **multi-model routing layer** dynamically switches between LLM providers based on:
> - Task complexity classification
> - - Current token cost per provider
>   - - Daily spend thresholds
>    
>     - **Supported Providers:** OpenAI, Anthropic, Open-Source Models (via API)
>    
>     - This ensures high-quality responses for complex reasoning tasks while routing simpler tasks (e.g., reminder confirmations, log entries) to cheaper models — significantly reducing overall API spend.
>    
>     - ### RAG (Retrieval Augmented Generation)
>
> Personal context is stored and retrieved from a **vector store** containing:
> - Historical health logs
> - - Mood pattern history
>   - - Calendar events and summaries
>    
>     - On each interaction, relevant context is retrieved and injected into the agent's prompt to make responses contextually aware across sessions.
>    
>     - ---
>
> ## 🛠️ Tech Stack
>
> ### Core Framework
> | Technology | Role |
> |---|---|
> | **LangChain** | Multi-agent orchestration, tool binding, memory management |
> | **LangGraph** *(planned)* | Stateful agent graph for complex multi-step flows |
>
> ### LLM Providers
> | Provider | Use Case |
> |---|---|
> | **OpenAI (GPT-4o / GPT-4o-mini)** | High-complexity reasoning, general conversation |
> | **Anthropic (Claude)** | Complex analysis, long-context tasks |
> | **Open-Source Models** | Low-cost routing for simple intents |
>
> ### Memory & Storage
> | Technology | Role |
> |---|---|
> | **Vector Store** (e.g., Chroma / Pinecone) | Long-term RAG memory for personal context |
> | **In-Memory Buffer** | Short-term conversation context within sessions |
>
> ### Observability
> | Technology | Role |
> |---|---|
> | **Langfuse** | Full observability — prompt/response traces, token usage, latency, cost per interaction |
>
> ### Bot Interfaces
> | Technology | Role |
> |---|---|
> | **Discord.py** | Discord bot interface |
> | **python-telegram-bot** | Telegram bot interface |
>
> ### Cost Governance
> - Daily token spend tracking across all LLM providers
> - - Threshold-based alerting when usage approaches budget limits
>   - - Automatic routing of low-complexity tasks to cheaper model tiers
>    
>     - ---
>
> ## 📊 Observability with Langfuse
>
> All agent interactions are fully traced via **Langfuse**, capturing:
> - Prompt and response pairs per agent
> - - Token consumption per interaction
>   - - Latency per LLM call
>     - - Cost per interaction and daily rollups
>       - - Agent behavior patterns for optimization
>        
>         - This enables data-driven prompt engineering and ongoing cost optimization.
>        
>         - ---
>
> ## 🔁 Interaction Flow
>
> ```
> User Message (Discord / Telegram)
>         ↓
>   Intent Classification
>         ↓
>   Agent Router (LangChain Orchestrator)
>         ↓
>   Specialized Agent (Health / Mood / Reminder / Calendar / Conversation)
>         ↓
>   RAG Context Retrieval (Vector Store)
>         ↓
>   LLM Gateway (Model Selection based on task complexity & cost)
>         ↓
>   Response Generation
>         ↓
>   Langfuse Trace Logged
>         ↓
>   Reply sent back to User (Discord / Telegram)
> ```
>
> ---
>
> ## 🚀 Getting Started
>
> > ⚠️ This is a personal/private project. Configuration requires your own API keys and bot tokens.
> >
> > ### Prerequisites
> > - Python 3.10+
> > - - Discord Bot Token
> >   - - Telegram Bot Token
> >     - - OpenAI API Key
> >       - - Anthropic API Key
> >         - - Langfuse API Key
> >           - - Vector store setup (Chroma locally or Pinecone cloud)
> >            
> >             - ### Environment Variables
> >             - ```env
> >               DISCORD_BOT_TOKEN=your_discord_token
> >               TELEGRAM_BOT_TOKEN=your_telegram_token
> >               OPENAI_API_KEY=your_openai_key
> >               ANTHROPIC_API_KEY=your_anthropic_key
> >               LANGFUSE_PUBLIC_KEY=your_langfuse_public_key
> >               LANGFUSE_SECRET_KEY=your_langfuse_secret_key
> >               VECTOR_STORE_PATH=./data/vector_store
> >               DAILY_TOKEN_BUDGET=your_daily_spend_limit
> >               ```
> >
> > ### Installation
> > ```bash
> > git clone https://github.com/goossepeace/goosse_private_agent.git
> > cd goosse_private_agent
> > pip install -r requirements.txt
> > cp .env.example .env
> > # Fill in your API keys in .env
> > python main.py
> > ```
> >
> > ---
> >
> > ## 📁 Project Structure (Planned)
> >
> > ```
> > goosse_private_agent/
> > ├── agents/
> > │   ├── health_agent.py
> > │   ├── mood_agent.py
> > │   ├── reminder_agent.py
> > │   ├── calendar_agent.py
> > │   └── conversation_agent.py
> > ├── gateway/
> > │   └── llm_gateway.py          # Multi-model routing & cost governance
> > ├── memory/
> > │   ├── short_term.py           # Session-level conversation buffer
> > │   └── long_term.py            # RAG vector store interface
> > ├── interfaces/
> > │   ├── discord_bot.py
> > │   └── telegram_bot.py
> > ├── observability/
> > │   └── langfuse_tracker.py
> > ├── orchestrator.py             # Main agent router
> > ├── main.py                     # Entry point
> > ├── requirements.txt
> > └── README.md
> > ```
> >
> > ---
> >
> > ## 🔮 Roadmap
> >
> > - [ ] LangGraph integration for stateful multi-step agent flows
> > - [ ] - [ ] Web dashboard for health and mood analytics
> > - [ ] - [ ] Voice message support (Whisper transcription)
> > - [ ] - [ ] Proactive notifications (weekly health summaries, mood trend alerts)
> > - [ ] - [ ] Google Calendar and Apple Calendar integration
> > - [ ] - [ ] Fine-tuned personal model for intent classification
> >
> > - [ ] ---
> >
> > - [ ] ## 👤 Author
> >
> > - [ ] **Viswanadha Raju Mudduluru**
> > - [ ] - GitHub: [@goossepeace](https://github.com/goossepeace)
> > - [ ] - LinkedIn: [viswanadha-raju-mudduluru](https://linkedin.com/in/viswanadha-raju-mudduluru-1772b4206)
> >
> > - [ ] ---
> >
> > - [ ] ## ⚠️ Disclaimer
> >
> > - [ ] This is a personal project and current intellectual property (IP) under active development. The repository may not contain full source code at this stage.
