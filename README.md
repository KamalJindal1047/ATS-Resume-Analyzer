Resumely — AI Resume ATS Analyzer
Resumely is a web application that helps job seekers understand how well their resume may perform in Applicant Tracking Systems (ATS) and how closely it matches a target job description. It uses Google's Gemini AI to review resume content and returns a structured report with an ATS signal score, a verdict, strengths, recommended improvements, keyword matching, and section-level feedback.
Note: The score is an AI-generated guidance signal, not a guarantee of passing an ATS or getting an interview.

Features
- User authentication: Sign up and sign in with a password-based account.
- Resume input: Upload a PDF or DOCX resume, or enter resume text.
- Job description matching: Optionally provide a job description for tailored keyword and relevance feedback.
- AI-powered analysis: Gemini produces a structured report with a score from 0–100, verdict, summary, strengths, improvements, matched/missing keywords, and section scores/notes.
- Analysis history: View previous analyses and retrieve an individual report.
- Interactive results: Filter/search keywords, mark recommended improvements as completed, copy report summaries or missing keywords, and print/save a report as PDF.
- Resume file storage: Cloudinary integration is configured for resume uploads/storage.
Technology Stack
Frontend
- React 18
- React Router
- Redux Toolkit / React Redux
- esbuild
- live-server
Backend
- Node.js (ES Modules)
- Express.js REST API
- MongoDB with Mongoose
- JSON Web Tokens (JWT)
- bcryptjs for password hashing
- Multer for file upload handling
- pdf-parse for PDF text extraction
- Mammoth for DOCX text extraction
- Google Gemini API (@google/generative-ai)
- Cloudinary for file storage
- Helmet/security middleware, CORS, and rate limiting
Project Structure
Resume_ATS_industry_architecture-main/
├── backEnd/
│   ├── config/          # Database, environment, security, Cloudinary config
│   ├── controllers/     # Request handlers for authentication and analysis
│   ├── middlewares/     # Authentication, uploads, error handling
│   ├── models/          # MongoDB User and Analysis models
│   ├── routes/          # Authentication and analysis API routes
│   ├── services/        # Business logic, AI analysis, file storage
│   ├── scripts/         # Demo data seed script
│   ├── .env.example     # Environment variable template
│   └── index.js         # Backend entry point
└── frontEnd/
    ├── public/          # HTML and bundled application assets
    └── src/
        ├── components/  # Auth, Analyzer, Dashboard, Results UI
        ├── constants/   # Sample/demo content
        ├── services/   # API client functions
        └── store/       # Redux store and slices
How It Works
1. A user signs up or logs in.
2. The user uploads a resume (PDF/DOCX) or enters resume text.
3. Optionally, the user provides a job description for role-specific matching.
4. The backend extracts text from the uploaded file when applicable and validates that enough resume text is available.
5. Resume text and the job description are sent to Gemini with a structured analysis prompt and response schema.
6. The AI evaluates the resume using these broad categories:
   - Contact/header completeness
   - Experience evidence
   - Skills and keyword evidence
   - ATS-friendly formatting
   - Job-description alignment (neutral treatment if no JD is provided)
7. The response is validated, saved to MongoDB, and returned to the frontend.
8. The frontend displays the report and allows the user to review keywords, work through improvements, copy information, or print/save the report.
Local Setup
Prerequisites
Install the following:
- Node.js and npm
- MongoDB (local instance or hosted MongoDB connection)
- Google Gemini API key
- Cloudinary credentials (if using Cloudinary file storage)
1. Clone the repository
git clone <your-repository-url>
cd Resume_ATS_industry_architecture-main
2. Configure backend environment
From the backEnd directory, copy .env.example to .env and fill in your own values:
cd backEnd
cp .env.example .env
Example environment configuration:
PORT=4000
MONGO_URI=mongodb://127.0.0.1:27017
MONGO_DATABASE=resumely
JWT_SECRET=replace-with-a-long-random-secret
JWT_EXPIRES_IN=7d
CLIENT_ORIGIN=http://localhost:3000,http://127.0.0.1:3000
NODE_ENV=development
GEMINI_API_KEY=your-gemini-api-key
GEMINI_MODEL=gemini-3.5-flash
CLOUDINARY_API_KEY=your-cloudinary-api-key
CLOUDINARY_API_SECRET=your-cloudinary-api-secret
Do not commit your real .env file, API keys, secrets, or credentials.
3. Install and start the backend
cd backEnd
npm install
npm run dev
The backend API runs at http://localhost:4000 by default.
4. Install and start the frontend
Open a second terminal:
cd frontEnd
npm install
npm run dev
The frontend development server runs at http://localhost:3000.
5. Production frontend build
cd frontEnd
npm run build
This bundles the frontend into frontEnd/public/app.js.
API Overview
The API is mounted under /api.
Method	Endpoint	Description	Authentication
POST	/api/auth/signup	Create an account	No
POST	/api/auth/login	Log in	No
POST	/api/auth/signin	Login alias	No
POST	/api/analyses/analyze	Analyze a resume	Yes
POST	/api/analyze	Analyze resume (compatibility route)	Yes
GET	/api/analyses	Get the current user's analysis history	Yes
GET	/api/analyses/:id	Fetch a specific analysis	Yes
GET	/	API health/status response	No


For resume analysis, the upload form uses the multipart field name resume. The request can also include text and an optional job description, depending on the frontend/API implementation.
AI Report Fields
The analysis response includes:
- score: numeric ATS signal score (0–100)
- verdict: short evaluation verdict
- summary: overall report summary
- strengths: positive resume observations
- improvements: suggested changes
- keywords.matched: keywords identified in the resume that align with the target
- keywords.missing: relevant keywords not found in the resume
- sections: section-level score and note objects
Security Notes
- Passwords are hashed using bcryptjs.
- Authenticated routes use JWT-based authentication.
- API security headers, CORS controls, and rate limits are configured.
- Resume and job-description content is treated as user-supplied data in the AI prompt.
- Use a strong, unique JWT secret and keep API credentials outside source control.
- Avoid uploading resumes containing sensitive information to environments you do not trust.
Limitations
- AI feedback may not perfectly reflect the behavior of every ATS vendor or employer.
- The score is an estimate and should be used as feedback, not as a hiring outcome prediction.
- Resume text extraction quality can affect the analysis, especially with scanned PDFs or complex layouts.
- Job-description alignment is more useful when a target JD is supplied.
- API usage may incur costs or be subject to quotas based on your Gemini/Cloudinary accounts.
Future Improvements
Potential future additions include resume editing suggestions, downloadable formatted reports, more detailed role-specific scoring, improved support for scanned documents using OCR, and additional analytics across saved analyses.
License
No license file was identified in the project archive. Add a license before distributing the project for reuse.
