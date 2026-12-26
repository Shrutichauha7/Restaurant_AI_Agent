# Restaurant_AI_Agent


An AI-powered restaurant order management system built using **Python, LangChain, LangGraph, and Large Language Models (LLMs)**.

The project aims to automate the restaurant ordering process through a stateful AI agent that understands customer orders, checks menu availability, handles partial orders, and manages cooking and serving operations with controlled retry mechanisms.

## Project Overview

The Restaurant Order Management AI Agent allows users to place food orders using natural language.

The LLM extracts the dish name and requested quantity from user input. The system validates the order against the restaurant menu and determines whether the requested quantity is fully available, partially available, or unavailable.

Based on the availability and user's decision, the system manages the order lifecycle, including cooking, serving, failure handling, and order completion.

The agent is specifically designed for restaurant order management and does not function as a general-purpose conversational assistant.



## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangGraph | Stateful agent orchestration |
| LangChain | LLM integration |
| LLM | Natural-language order extraction |
| TypedDict | Defining the shared agent state |
| Annotated Messages | Maintaining conversation history |



## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Shrutichauha7/Restaurant_AI_Agent.git
```

### 2. Navigate to the Project Directory

```bash
cd Restaurant_AI_Agent
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate


### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Add the required LLM API key to your `.env` file.

```env
LLM_API_KEY=your_api_key
```

### 6. Run the Application

```bash
python main.py
```


## Project Goal

The primary goal is to build a reliable, stateful AI agent using LangGraph that can manage a complete restaurant ordering process while demonstrating LLM-based information extraction, graph-based orchestration, conditional execution, state management, and controlled failure recovery.

