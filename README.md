# AI Voice Interview & English Learning Bot

This is a comprehensive application that helps users practice for interviews and improve their English speaking skills using AI-powered feedback. The application has been restructured with a clear separation between the frontend and backend components.

## Architecture

### Frontend (Client-Side)
Located in the `frontend/` directory:
- **HTML**: `index.html` - Main application structure
- **CSS**: `ai_voice_interview_bot.css` - Styling and responsive design
- **JavaScript**: `ai_voice_interview_bot.js` - Client-side logic, speech recognition/synthesis, UI interactions

The frontend uses:
- Web Speech API for speech recognition and synthesis
- Fetch API to communicate with the backend
- Async/await for handling API responses
- Modern ES6+ JavaScript features

### Backend (Server-Side)
Located in the `backend/` directory:
- **Node.js/Express** server
- **Firebase Admin SDK** integration for user authentication and data storage
- API endpoints for:
  - `/api/questions/:category` - Get interview questions by category
  - `/api/questions` - Get all interview questions
  - `/api/english-prompts` - Get English practice prompts
  - `/api/perfect-answer` - Get perfect answers for questions
  - `/api/feedback` - Get feedback for user responses
  - `/api/user-stats` - Manage user statistics

Firebase features include:
- User authentication and profiles
- Firestore database for storing user progress
- Secure token verification
- Real-time data synchronization

## Features

### Interview Practice
- Multiple question categories (HR, CSE Fundamentals, Programming, DSA, etc.)
- Category selection and switching
- Real-time speech recognition
- Detailed feedback with grammar, pronunciation, confidence, and fluency scores
- Perfect answer suggestions with listen/edit/save functionality

### English Practice
- Multiple practice modes (Daily English, Sentence Practice, Seminar Practice, Think & Speak)
- Real-time speech recognition
- Feedback on grammar and pronunciation
- Perfect answer suggestions with listen/edit/save functionality

### Performance Tracking
- Grammar, pronunciation, confidence, and fluency scores
- Detailed analysis and improvement suggestions
- Golden interview strategy guide

## Setup Instructions

1. **Install Dependencies**:
   ```bash
   npm run install-all
   ```

2. **Firebase Setup** (Optional but Recommended):
   - Create a Firebase project at https://console.firebase.google.com
   - Enable Firestore Database
   - Create a service account and download the private key file
   - Rename the file to `serviceAccountKey.json` and place it in the `backend/` directory
   - The application will automatically use Firebase when the file is present
   
   If you don't have a service account key, the app will run in development mode without persistent user data.

3. **Running the Application**:
   To run the application, you need to start both the frontend and backend servers:
   
   **Method 1 - Using npm script (Recommended)**:
   ```bash
   npm start
   ```
   This will start both the frontend (on port 3000) and backend (on port 5000) servers.
   
   **Method 2 - Running servers separately**:
   - Terminal 1 (Backend):
     ```bash
     cd backend
     node server.js
     ```
   - Terminal 2 (Frontend):
     ```bash
     cd frontend
     npx serve -s .
     ```
   
   **Access the application**:
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000
   
   **Important**: Make sure the backend server is running on port 5000 before attempting to log in or register, as the authentication features depend on the backend API.

2. **Run the Application**:
   ```bash
   npm start
   ```
   
   Or for development with both servers running:
   ```bash
   npm run dev
   ```

3. **Access the Application**:
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000

## API Endpoints

### Interview Questions
- `GET /api/questions/:category` - Get questions for a specific category
- `GET /api/questions` - Get all questions

### English Practice
- `GET /api/english-prompts` - Get English practice prompts

### Answers & Feedback
- `POST /api/perfect-answer` - Get perfect answer for a question
- `POST /api/feedback` - Get feedback for user response

### User Statistics
- `GET /api/user-stats` - Get user statistics
- `POST /api/user-stats` - Update user statistics

## Technologies Used

- **Frontend**: HTML5, CSS3, JavaScript (ES6+), Web Speech API
- **Backend**: Node.js, Express.js, CORS middleware
- **Architecture**: Separated frontend and backend with RESTful API communication

## Key Improvements

1. **Clear Separation of Concerns**: Frontend handles UI and user interaction, backend handles data processing and business logic
2. **Scalability**: Backend can be scaled independently to handle more users
3. **Maintainability**: Clear division makes code easier to maintain and update
4. **Flexibility**: Frontend can be replaced with a mobile app while keeping the same backend API
5. **Real-time Updates**: Backend can provide dynamic content and personalized responses

## Usage Tips

- Use Chrome or Edge browsers for optimal speech recognition
- Ensure your microphone is working and permissions are granted
- Speak clearly and at a moderate pace for better recognition
- Use the "Show Perfect Answer" feature to learn ideal responses
- Edit and save perfect answers to customize them for your needs
- Track your progress in the Feedback section

## Troubleshooting

- If speech recognition isn't working, check browser permissions for microphone access
- If API calls fail, ensure the backend server is running on port 5000
- For security reasons, some browsers may require HTTPS for speech recognition (local development with localhost is usually allowed)