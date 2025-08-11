# MyGPT

MyGPT is an AI-powered chatbot application leveraging OpenAI's GPT models. It features conversation history management to provide context-aware, intelligent responses similar to an advanced AI assistant.

## Features

- AI-powered chatbot using GPT models  
- Maintains conversation history for contextual responses  
- User-friendly chat interface  
- Backend and frontend separation for scalable development  
- Environment variables support via `.env` file  
- CORS enabled for cross-origin requests  

## Technology Stack

- **Backend:** Node.js, Express.js, OpenAI API  
- **Frontend:** React.js  
- **Database:** MongoDB 
- **Utilities:** dotenv, cors

## Prerequisites

- Node.js (v14 or higher)  
- npm or yarn  
- MongoDB (if using persistent history)  
- OpenAI API key

##Install dependencies

cd backend
npm install

cd ../frontend
npm install

##Configure environment variables in the backend .env file:

OPENAI_API_KEY=your_openai_api_key_here
PORT=8000
MONGODB_URI=your_mongodb_connection_string (if applicable)

##Running the Project

Start the backend server:
cd backend
npm run dev

Start the frontend development server:
cd frontend
npm start

