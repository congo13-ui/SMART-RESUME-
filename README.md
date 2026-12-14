🚀 SmartResume AI — ATS Resume Analyzer
An intelligent ATS (Applicant Tracking System) Resume Analyzer built with Spring Boot and powered by Groq AI (LLaMA 3.1). Upload your resume (PDF or text), paste a job description, and get instant AI-driven feedback including ATS match score, missing keywords, strengths, improvement suggestions, and potential interview questions.

✨ Features
📄 PDF Resume Upload — Automatically extracts text from uploaded PDF resumes using Apache PDFBox
📝 Text Input Support — Paste resume text directly if you don't have a PDF
🤖 AI-Powered Analysis — Leverages Groq AI (LLaMA 3.1 8B) for intelligent resume evaluation
📊 ATS Match Score — Get a percentage match between your resume and the job description
🔍 Missing Keywords Detection — Identifies important keywords missing from your resume
💪 Key Strengths Highlight — Recognizes your resume's strongest points
💡 Improvement Suggestions — Actionable recommendations to optimize your resume
❓ Interview Prep — Generates top 5 potential interview questions based on the job role
🗄️ Analysis History — Stores all analysis records in an H2 in-memory database
🌐 Built-in Web UI — Clean, dark-themed responsive frontend served by Spring Boot
🛠️ Tech Stack
Layer	Technology
Backend	Java 17, Spring Boot 3.2.3
AI/LLM	Groq API (LLaMA 3.1 8B Instant)
PDF Parsing	Apache PDFBox 2.0.29
Database	H2 (In-Memory)
ORM	Spring Data JPA / Hibernate
Frontend	HTML, CSS, JavaScript (Vanilla)
Build Tool	Maven
📁 Project Structure
smartresume/
├── src/
│   ├── main/
│   │   ├── java/com/example/smartresume/
│   │   │   ├── SmartresumeApplication.java      # Main entry point
│   │   │   ├── controller/
│   │   │   │   └── ResumeController.java        # REST API endpoints
│   │   │   ├── service/
│   │   │   │   └── ResumeService.java           # PDF extraction & AI analysis logic
│   │   │   ├── model/
│   │   │   │   └── ResumeAnalysis.java          # JPA entity for analysis records
│   │   │   ├── dto/
│   │   │   │   ├── AnalysisRequest.java         # Request DTO (Lombok)
│   │   │   │   └── ResumeRequest.java           # Request DTO
│   │   │   └── repository/
│   │   │       └── ResumeRepository.java        # JPA repository interface
│   │   └── resources/
│   │       ├── application.properties           # App configuration
│   │       └── static/
│   │           └── index.html                   # Frontend UI
│   └── test/
├── .env                                         # Environment variables (not committed)
├── pom.xml                                      # Maven dependencies
└── README.md
⚡ Getting Started
Prerequisites
Java 17 or higher
Maven 3.8+ (or use the included Maven Wrapper)
Groq API Key — Get one free at console.groq.com
1. Clone the Repository
git clone https://github.com/AnkuKumar146/resumeatsanalysis.git
cd resumeatsanalysis
2. Configure Environment Variables
Create a .env file in the project root:

GROQ_API_KEY=your_groq_api_key_here
GROQ_API_URL=https://api.groq.com/openai/v1/chat/completions
Note: The .env file is included in .gitignore and will not be committed to version control.

3. Run the Application
Using Maven Wrapper (recommended):

./mvnw spring-boot:run
Using Maven:

mvn spring-boot:run
4. Open in Browser
Navigate to:

http://localhost:8080
🔗 API Endpoints
Analyze PDF Resume
POST /api/resume/analyze-pdf
Content-Type: multipart/form-data
Parameter	Type	Description
file	MultipartFile	PDF resume file
jobDescription	String	Target job description
Analyze Text Resume
POST /api/resume/analyze
Content-Type: application/json
{
  "resumeText": "Your full resume text here...",
  "jobDescription": "Target job description here..."
}
Response
{
  "analysisResult": "1. ATS Match Percentage: 75%\n2. Missing Keywords: ...\n3. Key Strengths: ...\n4. Suggestions: ...\n5. Interview Questions: ..."
}
🗃️ H2 Database Console
Access the H2 in-memory database console at:

http://localhost:8080/h2-console
Setting	Value
JDBC URL	jdbc:h2:mem:resumedb
Username	sa
Password	(leave blank)
📸 Screenshot
The web UI features a dark-themed, responsive interface where users can upload a PDF resume or paste resume text alongside a job description to receive AI-powered ATS analysis.

🤝 Contributing
Contributions are welcome! Feel free to:

Fork the repository
Create a feature branch (git checkout -b feature/new-feature)
Commit your changes (git commit -m 'Add new feature')
Push to the branch (git push origin feature/new-feature)
Open a Pull Request
📄 License
This project is open source and available under the MIT License.

👤 Author
MRBEAN

GitHub: MRBEAN
⭐ If you found this project helpful, consider giving it a star!
