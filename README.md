# ⚡ Project Task Generator

An intelligent AI-powered development assistant that automatically breaks down project briefs into actionable technical tasks and generates production-ready code for both backend and frontend.

## 📋 Overview

**Project Task Generator** is a Streamlit-based application that uses OpenAI's GPT-3.5 to:
- Analyze high-level project descriptions
- Decompose projects into specific technical tasks
- Automatically assign tasks to Backend or Frontend development
- Generate complete, working code for each task
- Provide a clean, modern interface for task and code management

## ✨ Key Features

### 🎯 Project Analysis
- Parse project briefs and extract requirements
- Identify all necessary technical tasks
- Assign priority levels to tasks
- Organize tasks by development category

### 🔧 Backend Code Generation
- Generate complete **FastAPI** REST API endpoints
- Create **SQLite3** database models using **SQLAlchemy ORM**
- Implement business logic and utility functions
- Add data validation and error handling
- Provide complete dependency lists

### 🎨 Frontend Code Generation
- Create production-ready **React** components
- Implement React hooks (useState, useEffect)
- Generate responsive styling (CSS/Tailwind)
- Add API integration functions
- Include form validation and error handling
- Provide NPM dependencies

### 💻 Modern User Interface
- Clean gradient-based design
- Task cards with category badges
- Organized tabbed code display
- Real-time code generation
- Export functionality for all generated code

## 🚀 Getting Started

### Prerequisites

- **Python 3.8+**
- **OpenAI API Key** (Get it from [platform.openai.com](https://platform.openai.com/api-keys))
- **pip** (Python package manager)

### Installation

1. **Clone or download the project**
```bash
git clone <repository-url>
cd project-task-generator
```

2. **Create a virtual environment** (recommended)
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install streamlit openai
```

Or install from a requirements file:
```bash
pip install -r requirements.txt
```

### Running the Application

1. **Start the Streamlit server**
```bash
streamlit run app.py
```

2. **Open in browser**
- The app will automatically open at `http://localhost:8501`
- Or manually navigate to that URL

3. **Configure your OpenAI API Key**
- Enter your API key in the sidebar (Settings section)
- The key is stored only in session memory (not persisted to disk)

## 📖 Usage Guide

### Step 1️⃣: Describe Your Project

Enter a detailed project description in the text area. Be specific about features and functionality.

**Example inputs:**
```
Build a task management app with user authentication, task creation, editing, deletion, 
task sharing between users, and real-time notifications.
```

```
Create a social media platform where users can create profiles, post updates, like and 
comment on posts, follow other users, and message each other privately.
```

```
Develop an e-commerce platform with product catalog, shopping cart, user authentication, 
payment processing, order tracking, and admin dashboard.
```

### Step 2️⃣: Analyze the Project

- Click the **"🔍 Analyze Project"** button
- The AI Coordinator analyzes your brief
- Tasks are broken down and categorized as Backend or Frontend
- A confirmation message shows the number of tasks generated

### Step 3️⃣: Review Tasks

- View all generated tasks in card format
- Each task shows:
  - **Task ID and Name**
  - **Category Badge** (Backend/Frontend)
  - **Detailed Description**
  - **Priority Level**
- Use the **"Filter by type"** dropdown to view specific categories
- View project statistics in the sidebar

### Step 4️⃣: Generate Code

- Click **"⚙️ Generate"** button next to any task
- The AI agent creates complete, working code
- Generated code appears in organized tabs:

**For Backend Tasks:**
- 📦 **Models** - SQLAlchemy database models
- 🛣️ **Routes** - FastAPI endpoints
- ⚙️ **Logic** - Business logic functions
- 📋 **Dependencies** - Required Python packages

**For Frontend Tasks:**
- ⚛️ **Component** - React component code
- 🎨 **Styles** - CSS/Tailwind styling
- 🔗 **Hooks** - Custom hooks and API calls
- 📋 **Dependencies** - Required NPM packages

### Step 5️⃣: Export Code

- Click **"📥 Export All Code as JSON"** to download all generated code
- A JSON file containing tasks and code is downloaded
- Timestamp is included for organization

## 🏗️ Architecture

```
┌────────────────────────────────────────┐
│     User Input (Project Brief)         │
│    in Streamlit Web Interface          │
└────────────────┬───────────────────────┘
                 │
                 ▼
┌────────────────────────────────────────┐
│   ProjectCoordinator Agent (GPT-3.5)   │
│   • Analyzes project description       │
│   • Breaks down into tasks             │
│   • Assigns priorities                 │
│   • Routes to specialist agents        │
└────────────┬───────────────────────────┘
             │
    ┌────────┴─────────┐
    ▼                  ▼
┌─────────────┐   ┌──────────────┐
│   Backend   │   │   Frontend   │
│ Developer   │   │   Developer  │
│  (GPT-3.5)  │   │   (GPT-3.5)  │
└─────────────┘   └──────────────┘
    │                  │
    ▼                  ▼
┌─────────────────────────────────┐
│   Generated Code Output         │
│ • Python + FastAPI + SQLite     │
│ • React + JavaScript + CSS      │
│ • Complete with dependencies    │
└─────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────┐
│   Streamlit UI Display          │
│ • Tabbed code viewing           │
│ • JSON export functionality     │
│ • Real-time statistics          │
└─────────────────────────────────┘
```

## 🛠️ Technology Stack

### Frontend (Streamlit Interface)
- **Framework**: Streamlit 1.28+
- **UI Library**: HTML/CSS custom styling
- **Images**: Icons from icons8.com

### AI/Backend Processing
- **LLM**: OpenAI GPT-3.5-turbo
- **API Client**: OpenAI Python SDK
- **Language**: Python 3.8+

### Generated Code - Backend
- **Framework**: FastAPI
- **Database**: SQLite3
- **ORM**: SQLAlchemy
- **Authentication**: JWT-based
- **Validation**: Pydantic

### Generated Code - Frontend
- **Framework**: React (functional components)
- **State Management**: React Hooks (useState, useEffect)
- **Styling**: Tailwind CSS or inline CSS
- **HTTP Client**: Fetch API

## 📁 Project Structure

```
project-task-generator/
│
├── app.py                    # Main Streamlit application
├── README.md                 # This file
├── requirements.txt          # Python dependencies
│
└── generated_code/           # Optional: Store exported code
    ├── project_code_*.json
    └── ...
```

## 📦 Dependencies

### Python Packages

Create a `requirements.txt` file:

```txt
streamlit>=1.28.0
openai>=1.3.0
```

### Installation

```bash
pip install -r requirements.txt
```

## 🎯 Example Workflows

### Example 1: Task Management App

**Input:**
```
Build a task management app with user authentication and task sharing
```

**Generated Tasks:**
1. User Authentication System (Backend)
2. Task Database Schema (Backend)
3. Task CRUD API Endpoints (Backend)
4. Login/Register Interface (Frontend)
5. Task Dashboard Component (Frontend)
6. Task Form Component (Frontend)

**Output:** Complete code for all 6 tasks ready for integration

### Example 2: Blog Platform

**Input:**
```
Create a blog platform with user profiles, posts, and comments
```

**Generated Tasks:**
1. User Profile Management (Backend)
2. Blog Post API (Backend)
3. Comment System (Backend)
4. User Profile Page (Frontend)
5. Blog Post Editor (Frontend)
6. Comment Section (Frontend)

### Example 3: E-Commerce System

**Input:**
```
Develop an e-commerce system with product catalog and shopping cart
```

**Generated Tasks:**
1. Product Catalog API (Backend)
2. Shopping Cart Management (Backend)
3. Order Processing (Backend)
4. Product Listing Page (Frontend)
5. Product Detail Page (Frontend)
6. Shopping Cart Interface (Frontend)

## ⚙️ Configuration

### Customizing OpenAI Settings

Edit the API call parameters in the agent classes:

```python
response = self.client.chat.completions.create(
    model="gpt-3.5-turbo",     # Model name
    temperature=0.5,            # Creativity (0.0-1.0)
    max_tokens=2500             # Max response length
)
```

**Parameter Guide:**
- **temperature**: Lower = more deterministic, Higher = more creative
- **max_tokens**: Maximum length of generated responses
- **model**: Change to other OpenAI models as available

### Environment Variables

For production use, store your API key as an environment variable:

```bash
export OPENAI_API_KEY='your-api-key-here'
```

Then modify `app.py`:
```python
import os
api_key = os.getenv('OPENAI_API_KEY')
```

## 🔒 Security Notes

- **API Keys**: Stored in session state only, never persisted
- **Never commit** API keys to version control
- **Use environment variables** for production deployments
- Consider adding authentication for production Streamlit deployments
- Always validate generated code before deploying to production

## 🐛 Troubleshooting

### "Backend Developer Error" or "Frontend Developer Error"

**Cause**: API request failed or response parsing failed

**Solutions:**
1. Check your OpenAI API key is valid and active
2. Verify you have sufficient API credits
3. Check internet connection
4. Try a simpler project description
5. Increase `max_tokens` in the code

### API Key Not Working

**Solutions:**
1. Verify key from [platform.openai.com](https://platform.openai.com/api-keys)
2. Ensure no extra spaces in the key
3. Check that the key has permissions to use GPT-3.5
4. Verify account has sufficient credits

### No Code Generated

**Cause**: Task description too vague or API rate limit reached

**Solutions:**
1. Be more specific in your project description
2. Wait a few minutes before retrying
3. Check OpenAI API status page
4. Try generating for a simpler task first

### Code Quality Issues

**Solutions:**
1. Provide more specific requirements in project brief
2. Manually review and edit generated code
3. Test code in your local environment
4. Report issues to improve prompts

## 🚀 Production Deployment

### Deploy with Streamlit Cloud

1. Push your code to GitHub
2. Visit [share.streamlit.io](https://share.streamlit.io)
3. Deploy from your GitHub repository
4. Add secrets in Streamlit Cloud dashboard

### Deploy Locally

```bash
streamlit run app.py --server.port 8501
```

### Deploy with Docker

Create a `Dockerfile`:
```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY app.py .
CMD ["streamlit", "run", "app.py"]
```

Build and run:
```bash
docker build -t task-generator .
docker run -p 8501:8501 task-generator
```



## 🎓 Learning Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [React Documentation](https://react.dev/)
- [SQLAlchemy ORM Guide](https://docs.sqlalchemy.org/en/20/orm/)
- [Streamlit Documentation](https://docs.streamlit.io/)
- [OpenAI API Guide](https://platform.openai.com/docs/guides/gpt)

---
