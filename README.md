# 🤖 AI-Powered ATS Resume Analyzer

An AI-powered ATS Resume Analyzer that evaluates resumes against job descriptions to measure candidate-job compatibility. Integrated with **Google Gemini AI**, the application analyzes resume content, extracts relevant skills, identifies missing keywords, and generates AI-driven suggestions to improve resume quality and ATS compatibility.

## 🚀 Features

- **Resume Analysis:** Analyze uploaded resumes against specific job descriptions.
- **AI-Powered Evaluation:** Integrated Google Gemini API for intelligent resume analysis.
- **ATS Compatibility:** Evaluate how well a resume matches a given job description.
- **Skill Extraction:** Automatically identify and extract relevant technical and professional skills.
- **Keyword Analysis:** Identify important keywords present and missing in the resume.
- **Skill Gap Identification:** Highlight missing skills and areas that need improvement.
- **AI Recommendations:** Generate actionable suggestions to improve resume quality and ATS compatibility.
- **Interactive UI:** User-friendly interface to display structured analysis and AI-generated insights.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database management |
| Google Gemini API | AI-powered resume analysis |
| JavaScript | Application logic |
| REST APIs | Frontend-backend communication |

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/ats-resume-analyzer.git
```

### 2. Navigate to the Project Directory

```bash
cd ats-resume-analyzer
```

### 3. Install Dependencies

Install frontend dependencies:

```bash
cd client
npm install
```

Install backend dependencies:

```bash
cd ../server
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside your backend directory and configure the required environment variables.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
GEMINI_API_KEY=your_google_gemini_api_key
```

**Note:** Never upload your `.env` file or expose your API keys on GitHub.

### 5. Run the Application

Start the backend server:

```bash
cd server
npm run dev
```

Start the frontend in another terminal:

```bash
cd client
npm run dev
```

Open the local URL provided by Vite in your browser.

## 🔄 How It Works

1. **Upload Resume:** The user uploads their resume for analysis.
2. **Enter Job Description:** The user provides the target job description.
3. **Resume Processing:** The backend processes the resume content.
4. **AI Analysis:** Google Gemini API analyzes the resume against the job description.
5. **Skill & Keyword Matching:** The system identifies matching skills, missing keywords, and skill gaps.
6. **Generate Results:** AI generates structured feedback, compatibility insights, and improvement suggestions.
7. **Improve Resume:** The user can use the recommendations to improve their resume for the target role.

## 🎯 Project Objectives

- Simplify the resume evaluation process.
- Help candidates understand their compatibility with job requirements.
- Identify missing technical skills and important keywords.
- Provide AI-driven recommendations for resume improvement.
- Help job seekers prepare more relevant and ATS-friendly resumes.

## 🔮 Future Enhancements

- Add support for multiple resume formats (PDF and DOCX).
- Implement user authentication and personalized dashboards.
- Provide detailed ATS scoring and visual analytics.
- Add resume comparison functionality.
- Enable downloadable AI-generated resume improvement reports.
- Support multiple job descriptions and role-based resume recommendations.

## 👨‍💻 Author

**Kamal Jindal**

- GitHub: [KamalJindal1047](https://github.com/KamalJindal1047)
- LinkedIn: [Add Your LinkedIn Profile](https://www.linkedin.com/)

---

⭐ If you find this project useful, consider giving it a star!
