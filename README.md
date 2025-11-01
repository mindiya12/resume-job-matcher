\# 🎯 AI-Powered Resume Job Matcher for Sri Lanka



An intelligent job matching system that analyzes your resume and finds relevant LinkedIn jobs in Sri Lanka using AI, with personalized interview preparation questions.



\## 🌟 Features



\- \*\*🤖 AI-Powered Resume Analysis\*\*: Gemini AI extracts skills and determines job roles

\- \*\*🔍 Live Job Scraping\*\*: Real-time LinkedIn job search for Sri Lanka

\- \*\*💡 Smart Matching\*\*: Skills-based matching (not just keywords)

\- \*\*📝 Interview Prep\*\*: Auto-generated interview questions for each job

\- \*\*🇱🇰 Sri Lanka Focus\*\*: Tailored for the Sri Lankan job market



\## 🛠️ Tech Stack



\- \*\*n8n\*\* - Workflow automation platform

\- \*\*Gemini AI\*\* - Resume analysis \& interview question generation

\- \*\*HTML Scraping\*\* - Live LinkedIn job extraction

\- \*\*PDF Extraction\*\* - Resume parsing

\- \*\*JavaScript\*\* - Data processing \& aggregation



\## 📋 How It Works



Upload Resume (PDF)

↓

Extract \& Clean Text

↓

Gemini AI Analyzes Skills

↓

Build LinkedIn Search URL

↓

Scrape Live Jobs

↓

Split Jobs \& Generate Interview Questions

↓

Aggregate \& Display Results





\## 🚀 Setup Instructions



\### Prerequisites



\- n8n instance (local or cloud)

\- Gemini API key

\- Basic understanding of n8n workflows



\### Installation



1\. \*\*Clone this repository\*\*

git clone https://github.com/mindiya12/resume-job-matcher.git

cd resume-job-matcher





2\. \*\*Import workflow to n8n\*\*

\- Open n8n

\- Go to Workflows

\- Click "Import from File"

\- Select `workflow/resume\_job\_matcher\_workflow.json`



3\. \*\*Configure API Keys\*\*

\- Add your Gemini API key to the "Message a model" nodes

\- Update any other credentials as needed



4\. \*\*Test the workflow\*\*

\- Upload a sample resume (PDF)

\- Execute the workflow

\- Check the output form



\## 📊 Workflow Overview



\### Main Components



| Node | Purpose |

|------|---------|

| \*\*Form Trigger\*\* | Resume upload interface |

| \*\*Extract from File\*\* | PDF text extraction |

| \*\*Gemini AI\*\* | Skills analysis \& role detection |

| \*\*HTTP Request\*\* | LinkedIn job fetching |

| \*\*HTML Extract\*\* | Job data parsing |

| \*\*Split Out\*\* | Individual job processing |

| \*\*Gemini AI (Interview)\*\* | Question generation per job |

| \*\*Merge \& Aggregate\*\* | Combine all results |

| \*\*Form Display\*\* | Show matched jobs |



\## 🤝 Contributing



Contributions are welcome! Please feel free to submit a Pull Request.



\## 👨‍💻 Author



\*\*Your Name\*\*

\- LinkedIn: mindiya kulathilake

\- GitHub: @mindiya12



\## 🙏 Acknowledgments



\- n8n community for workflow automation platform

\- Google Gemini AI for intelligent analysis

\- Sri Lankan tech community



---



⭐ Star this repo if you find it helpful!



