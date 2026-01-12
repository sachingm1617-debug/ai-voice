## AI Voice Interview Bot - Hosting Guide

This guide will help you host the AI Voice Interview Bot application on various platforms. The AI Voice Interview Bot is an advanced interview preparation and English learning tool that uses Web Speech API for voice interaction, Firebase for authentication and data storage, and provides real-time feedback on responses.

**Application Overview**:
- **Frontend**: HTML, CSS, JavaScript with Web Speech API
- **Backend**: Node.js/Express server with Firebase integration
- **Database**: Firestore for user data and content
- **Authentication**: Firebase Authentication
- **Hosting**: Firebase Hosting (primary), with support for other platforms

## Local Hosting

### Prerequisites
- Node.js (v14 or higher)
- npm (comes with Node.js)

### Steps to Run the AI Voice Interview Bot Locally

1. **Install Dependencies**
   ```bash
   cd e:\ai
   npm install
   ```

2. **Start the AI Voice Interview Bot Server**
   ```bash
   npm start
   ```

3. **Access the AI Voice Interview Bot**
   - Open your browser and navigate to `http://localhost:3000`
   - The AI Voice Interview Bot will be running at `http://localhost:3000`
   - The backend API will be available at `http://localhost:5000/api`
   - The frontend interface will be available at `http://localhost:3000`
   - Start practicing interview questions and English conversations using the Web Speech API

## Deployment Options

### Option 1: Deploy to Heroku

1. Create a Heroku account at [https://heroku.com](https://heroku.com)
2. Install Heroku CLI
3. Login to Heroku CLI:
   ```bash
   heroku login
   ```
4. Create a new Heroku app:
   ```bash
   heroku create your-app-name
   ```
5. Deploy your app:
   ```bash
   git add .
   git commit -m "Deploy to Heroku"
   git push heroku main
   ```

### Option 2: Deploy to Vercel

1. Create a Vercel account at [https://vercel.com](https://vercel.com)
2. Install Vercel CLI:
   ```bash
   npm i -g vercel
   ```
3. Deploy your project:
   ```bash
   vercel
   ```

### Option 3: Deploy to Netlify

1. Create a Netlify account at [https://netlify.com](https://netlify.com)
2. Build your project:
   ```bash
   cd frontend
   npx serve -s .
   ```
3. Drag and drop the `frontend` folder to Netlify's deploy section

### Option 4: Deploy to GitHub Pages

1. Create a GitHub repository
2. Push your code to the repository
3. Go to repository settings
4. Under "Pages" section, select source as your main branch

### Option 5: Self-Hosting

1. Upload the entire project to your server
2. Install Node.js and npm
3. Navigate to the project directory
4. Run `npm install` to install dependencies
5. Run `npm start` to start the server
6. Configure your server to proxy requests to the Node.js application

## Production Configuration

### Environment Variables (if needed)
Create a `.env` file in the root directory:
```
PORT=3000
BACKEND_PORT=5000
NODE_ENV=production
```

### Server Configuration
The server is configured to:
- Serve static files from the `frontend` directory
- Handle API requests at `/api/*` endpoints
- Support CORS for cross-origin requests
- Handle SPA routing (all routes go to index.html)
- Run dual servers (frontend on port 3000, backend API on port 5000)

## File Structure
```
e:\ai\
├── frontend/          # Frontend files (HTML, CSS, JS)
├── server.js          # Dual-server setup (frontend + backend API)
├── package.json       # Dependencies and scripts
└── HOSTING_GUIDE.md   # This file
```

## AI Voice Interview Bot API Endpoints
The AI Voice Interview Bot provides the following API endpoints:
- `GET /api/questions/:category` - Get interview questions by category (HR, CSE Fundamentals, Programming, DSA, Web Tech, Project Based, Behavioral)
- `GET /api/english-prompts` - Get English practice prompts for conversation practice
- `POST /api/perfect-answer` - Get perfect answer for a question with Firebase integration
- `POST /api/feedback` - Get feedback on user response for improvement
- `GET /api/user-stats` - Get user statistics and progress tracking
- `POST /api/user-stats` - Update user statistics with Firebase integration
- `POST /auth/register` - Register new users with Firebase Authentication
- `POST /auth/login` - Authenticate users with Firebase Authentication

**API Access Notes**:
- During development: API endpoints are accessible at `http://localhost:5000/api/*`
- In production: API endpoints are accessible at `https://your-project-id.web.app/api/*`
- All endpoints require proper CORS handling
- Authentication required for protected endpoints

## Firebase Deployment

Follow these professional steps to host your AI Voice Interview Bot on Firebase:

1. **Create a Firebase Project**
   - Visit [Firebase Console](https://console.firebase.google.com/)
   - Click "Add Project" and follow the setup wizard
   - Note your project ID for later use

2. **Install Firebase CLI**
   ```bash
   npm install -g firebase-tools
   ```
   This command installs the Firebase Command Line Interface globally on your system, enabling you to execute Firebase commands from any directory. The CLI provides tools for authentication, project initialization, and deployment.

3. **Login to Firebase**
   ```bash
   firebase login
   ```
   This command authenticates you with Firebase and grants permission to deploy projects to your Firebase account. A browser window will open where you can select your Google account.

4. **Configure Service Account**
   - In Firebase Console, navigate to Project Settings (gear icon) > Service Accounts
   - Click on "Generate New Private Key" under Firebase Admin SDK
   - Select "JSON" format and click "Generate Key"
   - Save the downloaded file as `serviceAccountKey.json` in your project root directory
   - **Security Note**: Keep this file secure and never commit it to version control

5. **Initialize Firebase Hosting**
   ```bash
   firebase init hosting
   ```
   When prompted by the CLI:
   - Select your Firebase project from the list
   - Set public directory to `frontend` (this contains your HTML, CSS, and JS files)
   - Configure as single-page app: Answer "Yes" (this ensures routing works correctly)
   - Set up automatic builds: Answer "No" (we'll handle builds separately)
   - This creates `firebase.json` configuration file in your project root

6. **Deploy Your Application**
   ```bash
   firebase deploy
   ```
   This command publishes your AI Voice Interview Bot to Firebase Hosting, making it accessible on the web. The deployment process includes uploading your frontend files and configuring hosting settings.

7. **Access Your Deployed AI Voice Interview Bot**
   - Your application will be available at: `https://your-project-id.web.app`
   - The API endpoints will be accessible at: `https://your-project-id.web.app/api`
   - Monitor your deployment status at: `https://console.firebase.google.com/project/your-project-id/hosting/sites`

### Complete Hosting Links for AI Voice Interview Bot

### Development Environment
- **Frontend Interface**: `http://localhost:3000` - Main AI Voice Interview Bot interface
- **Backend API**: `http://localhost:5000/api` - Backend API endpoints
- **Complete Access**: The complete AI Voice Interview Bot is accessible at `http://localhost:3000` during local development

**Development Architecture**:
- Frontend and backend are developed separately for optimal performance
- Frontend serves the user interface and handles Web Speech API interactions
- Backend handles API requests, authentication, and database operations
- Cross-origin resource sharing (CORS) is enabled between both servers

**Development Frontend-Backend Connection**:
- Frontend communicates with backend via HTTP requests to API endpoints
- API endpoints are configured at `/api/*` paths
- During development: Frontend makes requests to `http://localhost:5000/api/*`
- Data Format: JSON format for data exchange
- CORS is enabled to allow cross-origin requests between servers

### Production Environment (After Firebase Deployment)
- **Application**: `https://your-project-id.web.app` - Main AI Voice Interview Bot (Frontend)
- **API Endpoints**: `https://your-project-id.web.app/api` - Backend API services
- **Firebase Console**: `https://console.firebase.google.com/project/your-project-id/overview` - Project management dashboard
- **Hosting Status**: `https://console.firebase.google.com/project/your-project-id/hosting/sites` - Deployment monitoring
- **API Documentation**: `https://your-project-id.web.app/api/docs` - API endpoints documentation (if implemented)
- **Admin Panel**: `https://your-project-id.web.app/admin` - Administrative interface

**Production Architecture**:
- Frontend and backend are integrated into a single deployed application
- All API requests are served from the same domain for optimal performance
- Security and performance optimizations are applied in production

**Production Frontend-Backend Connection**:
- Frontend and backend communicate through the same domain
- During production: Frontend makes requests to `/api/*` (same domain)
- No CORS required in production as both are served from the same origin
- Data Format: JSON format for data exchange
- Security: Enhanced security with same-origin policy protection

#### Database and Authentication Links
- **Firestore Database**: `https://console.firebase.google.com/project/your-project-id/firestore/data` - Database management interface
- **Firestore Data**: `https://console.firebase.google.com/project/your-project-id/firestore/databases/(default)/data` - Direct link to Firestore collections
- **Authentication**: `https://console.firebase.google.com/project/your-project-id/authentication/users` - User management system
- **Security Rules**: `https://console.firebase.google.com/project/your-project-id/firestore/rules` - Rule configuration panel
- **Database Performance**: `https://console.firebase.google.com/project/your-project-id/firestore/performance` - Performance monitoring

**Note**: Replace `your-project-id` with the actual ID of your Firebase project

### Firebase Configuration for Node.js Application

Our AI Voice Interview Bot uses Firebase Admin SDK for Node.js, which differs from both client-side Firebase SDK and other languages like Go. The configuration in our `server.js` file looks like this:

```javascript
const admin = require('firebase-admin');

try {
  // Load service account key
  const serviceAccount = require('./serviceAccountKey.json');
  
  // Initialize Firebase Admin SDK
  admin.initializeApp({
    credential: admin.credential.cert(serviceAccount)
  });
  
  // Initialize Firestore
  const db = admin.firestore();
  console.log('Firebase Admin SDK initialized successfully');
} catch (error) {
  console.log('Firebase service account not found, running in development mode');
  console.log('To enable Firebase, add a serviceAccountKey.json file in the root directory');
}
```

**Important Note**: This is different from the Firebase client SDK used in web applications. The client SDK configuration (for frontend JavaScript) looks like this:

```javascript
// Import the functions you need from the SDKs you need
import { initializeApp } from "firebase/app";
import { getAnalytics } from "firebase/analytics";

// Your web app's Firebase configuration
const firebaseConfig = {
  apiKey: "AIzaSyAfpATrpNNQBcc3BJdpLUK2bv6PE-nYEIw",
  authDomain: "ai-voice-interview-20d5e.firebaseapp.com",
  projectId: "ai-voice-interview-20d5e",
  storageBucket: "ai-voice-interview-20d5e.firebasestorage.app",
  messagingSenderId: "95210102648",
  appId: "1:95210102648:web:a917139a4546589014328d",
  measurementId: "G-DJSKHP3BQH"
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);
const analytics = getAnalytics(app);
```

**To create and configure the database for your Firebase project**:

1. **Enable Firestore Database**:
   - Go to Firebase Console
   - Select your project
   - Navigate to "Firestore Database" in the left menu
   - Click "Create Database"
   - Choose your preferred security rules (start with test mode for development)
   - Select a location for your database

2. **Enable Authentication**:
   - In Firebase Console, go to "Authentication"
   - Click "Get Started"
   - Enable email/password sign-in method
   - Configure other sign-in methods as needed

3. **Set up Security Rules** (for Firestore):
   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       // Allow read/write access for authenticated users
       match /{document} {
         allow read, write: if request.auth != null;
         
         // Specific collections for AI Voice Interview Bot
         match /users/{userId} {
           allow read, write: if request.auth != null && request.auth.uid == userId;
         }
         
         match /perfect-answers/{document} {
           allow read: if request.auth != null;
           allow write: if request.auth != null && request.auth.token.admin == true;
         }
         
         match /english-prompts/{document} {
           allow read: if request.auth != null;
           allow write: if request.auth != null && request.auth.token.admin == true;
         }
       }
     }
   }
   ```

**Key Differences**:
- **Admin SDK** (backend): Uses service account key file, provides full access to Firebase services, runs with elevated privileges
- **Client SDK** (frontend): Uses public configuration, limited access based on security rules, runs in browsers

Unlike Go code that uses `option.WithCredentialsFile()` and `firebase.NewApp()`, Node.js uses `admin.initializeApp()` with `admin.credential.cert()` to initialize the Firebase Admin SDK. The service account key file must be placed in the project root directory as `serviceAccountKey.json`. The AI Voice Interview Bot uses the Admin SDK for backend operations like authentication, database access, and user management.

### Firebase Hosting Links

- **Firebase Console**: [https://console.firebase.google.com/](https://console.firebase.google.com/)
- **Firebase CLI Documentation**: [https://firebase.google.com/docs/cli](https://firebase.google.com/docs/cli)
- **Firebase Hosting Documentation**: [https://firebase.google.com/docs/hosting](https://firebase.google.com/docs/hosting)
- **Your Deployed App**: `https://your-project-id.web.app`

### Service Account Configuration

Make sure your `serviceAccountKey.json` file contains the proper configuration:

```json
{
  "type": "service_account",
  "project_id": "your-project-id",
  "private_key_id": "your-private-key-id",
  "private_key": "-----BEGIN PRIVATE KEY-----\nYOUR_PRIVATE_KEY_HERE\n-----END PRIVATE KEY-----\n",
  "client_email": "firebase-adminsdk-xxxxx@your-project-id.iam.gserviceaccount.com",
  "client_id": "123456789012345678901",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://oauth2.googleapis.com/token",
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
  "client_x509_cert_url": "https://www.googleapis.com/robot/v1/metadata/x509/firebase-adminsdk-xxxxx%40your-project-id.iam.gserviceaccount.com"
}
```

⚠️ **Important Security Note**: Never commit the actual service account key file to version control. The `serviceAccountKey.json` file is already included in the `.gitignore` file for security purposes.

## Troubleshooting

### Common Issues

1. **Port Already in Use**
   - Change the PORT environment variable
   - Or kill the process using the port

2. **Missing Dependencies**
   - Run `npm install` again
   - Make sure you're in the correct directory

3. **CORS Issues**
   - The server includes CORS middleware by default
   - If using external API, configure accordingly

4. **API Connection Issues**
   - Check that both servers (port 3000 and 5000) are running
   - Verify that API endpoints are accessible

### Performance Tips
- Minify your CSS and JavaScript files for production
- Use a CDN for static assets
- Implement caching where appropriate
- Optimize images and media files
- Enable gzip compression

## Security Considerations
- Sanitize user inputs
- Implement rate limiting
- Use HTTPS in production
- Regular security updates
- Input validation
- Secure API endpoints in production

## Updating the Application
1. Pull the latest code
2. Run `npm install` to update dependencies
3. Restart the server
4. Test all functionality

## Support
For issues or questions, please check:
- The project README
- Console logs for error messages
- Ensure all dependencies are installed correctly
- Verify that both frontend and backend servers are running