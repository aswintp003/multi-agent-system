# Multi-Agent Research Chatbot

A Python-based multi-agent system that researches topics on the web and generates structured research reports. It uses multiple AI agents (search, reader, writer, and critic) to gather information, write reports, and critique them for quality.

## Features

- 🌐 **Search Agent**: Finds recent, reliable information about a given topic.
- 📄 **Reader Agent**: Scrapes top resources for deeper content.
- ✍️ **Writer Agent**: Generates a structured research report (Introduction, Key Findings, Conclusion, Sources).
- 🧐 **Critic Agent**: Evaluates the report with a score, strengths, and areas for improvement.
- 🔐 Secure API key management using `.env`.

## Tech Stack

- **Language**: Python
- **Frameworks**: LangChain
- **Models**: OpenRouter
- **Tools**: `web_search`, `scrape_url` for gathering research
