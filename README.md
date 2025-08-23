# 🚀 SkillScan: AI-Powered Resume Analyzer  

SkillScan is an **AI-powered resume analysis tool** that helps job seekers and professionals evaluate their resumes against different job categories.  
It uses a **fine-tuned BERT model** for category prediction and **LLM-powered feedback** to highlight missing skills, suggest improvements, and boost your chances of landing your dream job!  

---

## ✨ Features  
- 📂 **Upload Resume** – Upload your resume in PDF format.  
- 🏷️ **Category Prediction** – Fine-tuned BERT predicts how well your resume fits a chosen job category.  
- 📊 **Relevance Score** – Confidence score showing how closely your resume matches the selected role.  
- 🤖 **LLM Feedback** – Smart AI feedback on missing skills, keywords, and tips for improvement.  
- 💬 **Interactive Chat Assistant** – Ask questions about your resume and get tailored advice.  

---

## 🛠️ Tech Stack  
- **Python**  
- **Streamlit** – Interactive web interface  
- **HuggingFace Transformers** – Fine-tuned [`distilbert-base-uncased`](https://huggingface.co/notshivain1/distilbert-base-uncased-resume-category-pred)  
- **Torch** – For model inference  
- **LangChain + Groq API** – For LLM-powered resume analysis  
- **PyPDF2**, **NLTK** – Resume text extraction and cleaning  
- **FAISS** – Vector database for semantic search  

---

## 🔍 How It Works  

### 1. Fine-Tuned BERT Model  
Trained on resumes across **24 job roles** including:  
HR, Engineering, Finance, Designer, Teacher, IT, Healthcare, Banking, Aviation, and more.  
➡️ Outputs a **confidence score** for how relevant the resume is to the selected category.  

### 2. LLM Feedback (via Groq)  
- Identifies **missing technical skills** and **role mismatches**.  
- Suggests **projects, keywords, or sections** to add.  
- Provides **natural-language career tips** to strengthen your resume.  

---


## Installation And How to run
- First get your api keys from groq and langchain (imp)
- start a virtual environment in your project
- run pip install -r requirements.txt
- add your api keys in .env folder
- download the faiss index from the url: https://drive.google.com/drive/folders/1s8XjJoOKWoKe5o21421ufjgfEUAppLLa?usp=sharing
- streamlit run App.py
 
