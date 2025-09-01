# ReferralCraft AI

ReferralCraft AI is an intelligent tool that automates the process of drafting **personalized referral request messages** for job applications.  
It scrapes job postings from career pages, extracts structured details (role, skills, description, etc.), and then generates **friendly, professional LinkedIn referral messages** that also include **your most relevant portfolio projects**.  

Built with **Streamlit, LangChain, Groq LLM, and ChromaDB**, this project helps job seekers stand out by combining **AI-powered job parsing** with **personalized portfolio showcasing**.

---

## Features

- **Job Posting Extraction**  
  Scrapes job details from company career pages and cleans the text.  

- **AI-powered Job Parsing**  
  Uses Groq’s **Llama 3.1 70B** model to extract role, experience, required skills, and job descriptions in structured JSON.  

- **Portfolio Matching**  
  Matches the extracted job skills with relevant portfolio projects using **ChromaDB** vector search.  

- **Referral Message Generator**  
  Generates professional yet friendly LinkedIn referral requests tailored to each job.  

- **Streamlit Frontend**  
  Simple, interactive UI where users just paste a job URL to get a ready-to-use referral message.  

---

## Tech Stack

- [Python 3.9+](https://www.python.org/)  
- [Streamlit](https://streamlit.io/) – Web app UI  
- [LangChain](https://www.langchain.com/) – LLM orchestration  
- [Groq API](https://groq.com/) – Llama 3.1 70B for job parsing & message generation  
- [ChromaDB](https://www.trychroma.com/) – Vector database for portfolio matching  
- [Pandas](https://pandas.pydata.org/) – Portfolio CSV management  
- [Regex](https://docs.python.org/3/library/re.html) – Text cleaning  

---

## Project Structure

```
📦 ReferralCraftAI
 ┣ 📄 app.py               # Streamlit app entry point
 ┣ 📄 chains.py            # LLM chains for job extraction & email writing
 ┣ 📄 portfolio.py         # Portfolio loader & query via ChromaDB
 ┣ 📄 portfolio.csv        # Portfolio dataset (tech stacks + project links)
 ┣ 📄 utils.py             # Text preprocessing & cleaning
 ┣ 📓 message_generator.ipynb # Notebook for experimentation & testing
 ┣ 📄 requirements.txt     # Python dependencies
 ┗ 📄 README.md            # Project documentation
```

---

## Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/your-username/referralcraft-ai.git
cd referralcraft-ai
```

### 2. Create and activate a virtual environment
```bash
python -m venv venv
source venv/bin/activate   # On Mac/Linux
venv\Scripts\activate      # On Windows
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Set up environment variables
Create a `.env` file in the root directory:
```env
GROQ_API_KEY=your_groq_api_key_here
```

### 5. Run the Streamlit app
```bash
streamlit run app.py
```

---

## Usage

1. Open the app in your browser (default: `http://localhost:8501`)  
2. Paste a **job posting URL** into the input field  
3. The app will:  
   - Scrape and clean the job posting  
   - Extract structured job details using Groq LLM  
   - Match relevant portfolio projects from `portfolio.csv`  
   - Generate a **personalized LinkedIn referral message**  
4. Copy and use the message directly when reaching out to employees 🚀  

---

## Portfolio Customization

Update `portfolio.csv` with your own tech stack and project links:

```csv
"Techstack","Links"
"React, Node.js, MongoDB","https://github.com/yourname/react-project"
"Python, Django, MySQL","https://github.com/yourname/django-project"
"Machine Learning, Python, TensorFlow","https://github.com/yourname/ml-project"
```

The app will automatically use these links to personalize referral messages.  

---

## Development & Testing

You can experiment with the job extraction and referral message generation logic inside:  

**`message_generator.ipynb`** – A Jupyter Notebook with test cases and prototypes for message generation.  

---

## Future Improvements

- Support multiple job postings in batch mode  
- Add resume parsing to further customize messages  
- Provide multiple tone options (formal, casual, concise)  
- Deploy the app on **Streamlit Cloud / AWS / GCP** for public access  

---

## Contributing

Contributions are welcome!  
Feel free to **open an issue** or **submit a pull request** with improvements.  

---
 ## Author

**Rohana Upadhyaya**    
Location: Bengaluru, Karnataka 

