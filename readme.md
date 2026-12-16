# 📝 Text Summarization System

An AI-powered Text Summarization Web Application built using **Python, FastAPI, Hugging Face Transformers, and the T5-Small Transformer model**. The application allows users to input lengthy text, emails, conversations, or paragraphs and generates concise, meaningful summaries using Natural Language Processing (NLP) and Transformer-based abstractive summarization.

The project provides a simple and interactive web interface using HTML, CSS, and Jinja2 templates, making AI-powered text summarization accessible through a browser.

---

## 🚀 Project Overview

In today's digital world, people deal with large amounts of textual information, including emails, documents, customer conversations, and reports. Reading and extracting important information from lengthy content can be time-consuming.

This project addresses that problem by leveraging the **T5-Small Transformer model** to automatically understand input text and generate shorter, contextually meaningful summaries.

### Key Objectives
- Reduce the time required to read lengthy textual content.
- Generate concise and meaningful summaries.
- Demonstrate practical implementation of Transformer-based NLP.
- Provide an easy-to-use web interface for text summarization.
- Build an API-driven application that can be extended and integrated into other platforms.

---

## ✨ Features

- **AI-Powered Summarization:** Uses Hugging Face's pretrained T5-Small Transformer model.
- **Abstractive Summarization:** Generates summaries by understanding context rather than simply extracting sentences.
- **FastAPI Backend:** Provides a lightweight and high-performance backend.
- **Interactive Web Interface:** Built using HTML, CSS, and Jinja2 templates.
- **Text Preprocessing:** Handles input text through tokenization and model-compatible formatting.
- **Dynamic Output:** Displays generated summaries directly on the web interface.
- **REST API Support:** Enables future integration with external applications.
- **Reusable Architecture:** Can be extended for email summarization, customer support conversations, and document processing.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| FastAPI | Backend framework and API development |
| Hugging Face Transformers | Pretrained NLP model integration |
| T5-Small | Transformer-based text summarization |
| PyTorch | Deep learning framework |
| Jinja2 | Dynamic HTML template rendering |
| HTML5 | Webpage structure |
| CSS3 | Frontend styling |
| Git & GitHub | Version control and project management |

---

## 🧠 Understanding the T5-Small Transformer

The project uses **T5-Small (Text-to-Text Transfer Transformer)**, a pretrained language model developed by Google and available through Hugging Face.

T5 follows a text-to-text framework in which different NLP tasks are treated as text generation problems.

For summarization, the model receives input text with a task prefix:

`"summarize: Your input text goes here"`

The model then generates a shorter version of the original content while attempting to preserve its important information.

### Why T5-Small?
- Pretrained model available through Hugging Face.
- Relatively lightweight compared to larger Transformer models.
- Supports abstractive text summarization.
- Uses its own tokenizer for converting text into model-compatible tokens.
- Can run locally without requiring a paid API.

---

## ⚙️ Project Architecture & Workflow

The application follows a simple client-server architecture.

### Workflow

```text
          USER
            |
            v
    Enter Text in Web Interface
            |
            v
      HTML + CSS Frontend
            |
            v
       Jinja2 Templates
            |
            v
       FastAPI Backend
            |
            v
      Receive Input Text
            |
            v
      T5 Tokenizer
            |
            v
   Convert Text into Token IDs
            |
            v
       T5-Small Model
            |
            v
     Generate Summary
            |
            v
       Decode Output
            |
            v
      FastAPI Response
            |
            v
       Jinja2 Rendering
            |
            v
   Display Generated Summary
            |
            v
           USER
```

### Step-by-Step Execution

**1. User Input**

The user enters lengthy text, an email, a conversation, or a paragraph into the web application's input field.

**2. Frontend Processing**

The HTML interface collects the text and submits it to the FastAPI backend.

**3. Backend Processing**

FastAPI receives the submitted content and handles the summarization request.

**4. Tokenization**

The Hugging Face T5 tokenizer converts the input text into numerical token IDs that the Transformer model can understand.

**5. Model Inference**

The tokenized input is passed to the pretrained T5-Small model, which generates a shorter representation of the original content.

**6. Decoding**

The generated token IDs are converted back into readable natural language using the T5 tokenizer.

**7. Output Rendering**

FastAPI passes the generated summary to the Jinja2 template, which dynamically displays the result on the webpage.

**8. User Output**

The user receives a concise and meaningful summary of the original text.

---

## 📂 Project Structure

```text
Text-Summarizer/
│
├── app/
│   ├── main.py
│   │
│   ├── templates/
│   │   └── index.html
│   │
│   └── static/
│       └── style.css
│
├── requirements.txt
├── README.md
└── .gitignore
```

*Note: Adjust the folder structure according to your actual project implementation.*

---

## 💻 Installation & Setup

Follow these steps to run the project locally.

### Prerequisites

- Python 3.9 or above
- pip package manager
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Text-Summarizer.git
```

### Step 2: Navigate to Project Directory

```bash
cd Text-Summarizer
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**macOS/Linux:**
```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Run the FastAPI Application

If your FastAPI instance is named `app` inside `app/main.py`:

```bash
uvicorn app.main:app --reload
```

### Step 6: Open the Application

Visit:

```text
http://127.0.0.1:8000
```

The application should now be accessible through your browser.

**Note:** The first model initialization may take some time because Hugging Face needs to download the pretrained T5-Small model and its tokenizer.

---

## 📦 Dependencies

The project uses the following Python libraries:

```text
fastapi
uvicorn
transformers
torch
jinja2
python-multipart
sentencepiece
```

Install them using:

```bash
pip install fastapi uvicorn transformers torch jinja2 python-multipart sentencepiece
```

---

## 🌍 Real-World Applications

The Text Summarization System can be extended and integrated into various industries.

| Industry | Application |
|---|---|
| Customer Support | Automatically summarize customer queries and support tickets. |
| Email Management | Generate short summaries of lengthy email conversations. |
| Healthcare | Summarize lengthy medical documents for easier review by authorized professionals. |
| Education | Generate concise summaries of study materials and lecture notes. |
| Business | Summarize business reports, meetings, and documentation. |
| CRM Platforms | Summarize customer interactions and communication histories. |

---

## 🔮 Future Enhancements

The project can be further improved with the following features:

- **PDF & DOCX Support:** Allow users to upload documents for summarization.
- **Multiple Language Support:** Extend summarization to multilingual content.
- **Summary Length Control:** Allow users to select short, medium, or detailed summaries.
- **User Authentication:** Introduce secure user accounts and summarization history.
- **Database Integration:** Store previous summarization requests and results.
- **Cloud Deployment:** Deploy the application for public access.
- **API Integration:** Connect the summarization service with external CRM, email, and helpdesk platforms.
- **Performance Optimization:** Explore model quantization and efficient inference techniques.

---

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Understanding Transformer architecture and NLP applications.
- Working with pretrained Hugging Face models.
- Implementing T5 tokenization and text generation.
- Building backend applications using FastAPI.
- Integrating machine learning models into web applications.
- Rendering dynamic webpages using Jinja2.
- Connecting frontend interfaces with backend APIs.
- Understanding the end-to-end workflow of an AI-powered application.

---

## 👩‍💻 Developer

**Neetika Aheer**

Final-Year Computer Engineering Student  
Interested in Artificial Intelligence, Machine Learning, NLP, and Software Product Development.

- GitHub: [@aheerneetika](https://github.com/aheerneetika)

---

## ⭐ Support

If you find this project interesting or useful, consider giving the repository a ⭐ on GitHub!

**Built with Python, FastAPI, Hugging Face Transformers, and T5-Small.**