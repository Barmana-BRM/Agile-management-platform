# Agile-bot

Agile-bot is an intelligent SaaS platform designed for Agile project management through advanced automation and AI-driven insights. The platform automatically converts software requirement documents into actionable user stories, validates tasks, and optimizes sprint planning using state-of-the-art AI technologies.


## Overview

This project consists of three main components:
- **Backend**: Django REST Framework API with Celery for asynchronous task processing
- **Frontend**: Next.js application with modern UI components
- **LLM**: AI processing module for document analysis and task generation

## Key Features

### Intelligent Task Management
- **Automated User Story Generation**: Convert software requirement documents (PDF, DOCX) into precise user stories with acceptance criteria
- **AI-Powered Task Validation**: Ensure task accuracy and alignment with project goals using LLM-based validation
- **Sprint Planning**: Streamline project workflows with intelligent task allocation and capacity planning
- **Dependency Detection**: Automatically identify task dependencies and relationships
- **Team Management**: Assign tasks based on team composition and expertise

### Real-time Collaboration
- **WebSocket Support**: Real-time updates for task generation progress
- **Team Invitations**: Email-based team member invitations with role management
- **Live Progress Tracking**: Monitor document processing and task generation in real-time

### Document Processing
- **Multi-format Support**: Process PDF and DOCX requirement documents
- **Vector Embeddings**: Use Qdrant vector database for semantic search and context retrieval
- **Intelligent Parsing**: Extract requirements, user stories, and technical specifications automatically

## Tech Stack

### Backend
- **Framework**: Django 5.0 with Django REST Framework
- **Authentication**: JWT with Google OAuth2 integration
- **Task Queue**: Celery with Redis broker
- **WebSockets**: Django Channels for real-time communication
- **Storage**: Azure Blob Storage (production) / Local filesystem (development)
- **Database**: PostgreSQL (production) / SQLite (development)

### Frontend
- **Framework**: Next.js 14 with React 18
- **UI Components**: Shadcn/ui with Radix UI primitives
- **Styling**: Tailwind CSS with custom animations
- **Authentication**: NextAuth.js with Google OAuth
- **State Management**: React hooks and context
- **PDF Viewing**: React PDF Viewer for document preview

### AI Technologies
- **LLM Inference**: Groq AI (Llama 3.2)
- **Vector Database**: Qdrant for semantic search
- **Embeddings**: Cohere for text embeddings
- **Document Processing**: Docling for document parsing
- **Orchestration**: Google Gemini for task validation

## Project Structure

```
Agile-bot/
├── Backend/              # Django REST API and Celery workers
├── NFrontend/            # Next.js frontend application
├── LLM/                  # AI processing and vector database
├── ScreenShots/          # Application screenshots
└── docker-compose.yml    # Docker orchestration
```

## Quick Start

### Prerequisites
- Docker and Docker Compose
- Python 3.10+
- Node.js 18+
- Redis (for local development)

