# AI Tutor

An intelligent tutoring system powered by AI that helps students learn through interactive chat, automated quiz generation, text summarization, and flashcard creation. Upload documents and engage with AI to enhance your learning experience.

## 🚀 Features

- **AI-Powered Chat**: Upload PDFs and chat with an AI tutor about the content
- **Smart Summarization**: Generate concise summaries of long texts and documents
- **Automated Quiz Generation**: Create customized quizzes from your study materials
- **Flashcard Creation**: Generate flashcards for efficient memorization
- **User Authentication**: Secure signup and login system
- **History Tracking**: Keep track of all your learning activities
- **Profile Management**: Customize your learning profile
- **Document Upload**: Support for PDF and other document formats
- **Responsive Design**: Modern, mobile-friendly interface

## 🛠️ Tech Stack

### Backend
- **FastAPI**: High-performance web framework for building APIs
- **MongoDB**: NoSQL database for user data and history
- **LangChain**: Framework for building LLM applications
- **OpenAI/Mistral**: AI models for natural language processing
- **FAISS**: Vector databases for document indexing
- **PyPDF**: PDF processing libraries
- **JWT**: Authentication and authorization

### Frontend
- **React 18**: Modern JavaScript library for building user interfaces
- **TypeScript**: Type-safe JavaScript
- **Vite**: Fast build tool and development server
- **Tailwind CSS**: Utility-first CSS framework
- **Shadcn/ui**: Modern UI components built on Radix UI
 
## 📋 Prerequisites

Before running this application, make sure you have the following installed:

- **Python 3.8+**
- **Node.js 16+**
- **MongoDB** (local or cloud instance)
- **Git**

## 🔧 Installation

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd AI-tutor
```

### 2. Backend Setup

```bash
# Navigate to backend directory
cd Backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r ../requirements.txt

# Create .env file with your configuration
cp .env.example .env
# Edit .env with your API keys and database URL
```

### 3. Frontend Setup

```bash
# Navigate to frontend directory
cd ../Frontend

# Install dependencies
npm install

# Create .env file if needed
cp .env.example .env
# Configure API endpoints
```

### 4. Environment Variables

Create `.env` files in both Backend and Frontend directories:

**Backend/.env:**
```env
OPENAI_API_KEY=your_openai_api_key
MISTRAL_API_KEY=your_mistral_api_key
MONGODB_URL=mongodb://localhost:27017/ai_tutor
JWT_SECRET=your_jwt_secret_key
```

**Frontend/.env:**
```env
VITE_API_BASE_URL=http://localhost:8000
```
 
## 📁 Project Structure

```
AI-tutor/
├── Backend/
│   ├── main.py                 # FastAPI application entry point
│   ├── api/
│   │   ├── routes.py          # API endpoints
│   │   └── auth.py            # Authentication routes
│   ├── database/
│   │   ├── __init__.py        # Database connection
│   │   └── user.py            # User model
│   ├── ml/
│   │   ├── chat_engine.py     # AI chat functionality
│   │   ├── summarizer.py      # Text summarization
│   │   ├── quiz_generator.py  # Quiz generation
│   │   ├── flashcard_generator.py # Flashcard creation
│   │   ├── embedder.py        # Text embeddings
│   │   ├── loader.py          # Document loading
│   │   ├── vectorstore.py     # Vector database operations
│   │   └── db.py              # Database operations
│   ├── utils/
│   │   └── auth_utils.py      # Authentication utilities
│   └── vectorstore/           # Vector store data
├── Frontend/
│   ├── src/
│   │   ├── components/        # Reusable UI components
│   │   ├── pages/            # Application pages
│   │   ├── services/         # API service functions
│   │   ├── hooks/            # Custom React hooks
│   │   └── lib/              # Utility functions
│   ├── public/               # Static assets
│   └── index.html            # Main HTML file
├── requirements.txt           # Python dependencies
├── package.json              # Node.js dependencies
└── README.md                 # Project documentation
```

## 🔗 API Endpoints

### Authentication
- `POST /signup` - User registration
- `POST /login` - User login
- `GET /me` - Get current user info
- `PUT /update-profile` - Update user profile

### Document Processing
- `POST /upload` - Upload documents
- `POST /summarize` - Generate text summaries
- `POST /quiz` - Generate quizzes
- `POST /generate_flashcards` - Create flashcards

### AI Chat
- `POST /chat/upload` - Upload document for chat
- `POST /chat` - Chat with AI about uploaded content

### History
- `GET /history` - Get user activity history
- `GET /history/summarizer/{id}` - Get specific summary
- `GET /history/quiz/{id}` - Get specific quiz
- `GET /history/flashcards/{id}` - Get specific flashcards
- `DELETE /history/{type}/{id}` - Delete history item

**Happy Learning! 🎓**