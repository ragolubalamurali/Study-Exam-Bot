# Study-Exam-Bot

Study-Exam-Bot is a lightweight Flask web application that provides exam-focused study helpers: quick revision, doubt solving, and quiz practice.

## Problem Solved

Students need a fast, centralized way to revise topics, practice questions, take quizzes, and clarify doubts. Study-Exam-Bot brings these learning tools together in a single chatbot interface, with optional Google Gemini-powered AI responses.

## Key Features

- **Quick Revision** – Review key topics efficiently.
- **Doubt Solving** – Get exam-focused explanations and clarifications.
- **Quiz Practice** – Test your knowledge with interactive practice questions.
- **AI Integration** – Optional Google Gemini support with a REST API fallback.

## Technologies and Tools

### Backend & AI
- **Python** & **Flask** – Web application and backend API
- **Google Gemini / Google Generative AI SDK** – AI-generated study responses
- **Google Generative Language REST API** – AI fallback mechanism
- **Requests** – HTTP API calls

### Frontend
- **HTML**, **CSS**, & **JavaScript** – Responsive chat interface
- **Jinja2** – Server-side templating

### Configuration & Deployment
- **python-dotenv** – Environment variable management
- **Gunicorn** – Production WSGI server

## Local Setup

1. Create a virtual environment (Python 3.11 or 3.12).
   > **Note:** If you want to use the official Google Generative AI SDK, create a **Python 3.11** virtual environment.
