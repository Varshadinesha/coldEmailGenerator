# Cold Email Generator

This project is a Streamlit web application that automates the process of writing cold emails for job applications. It takes a URL of a job posting, extracts key information like the role, experience, and skills required, and then generates a personalized cold email. The application also leverages a portfolio of past projects to include relevant work samples in the email.

## Features

- **Automated Job Information Extraction:** Extracts job details from a given URL.
- **Personalized Email Generation:** Creates a customized cold email based on the extracted job description.
- **Portfolio Integration:** Intelligently selects and includes relevant portfolio links from a local CSV file.
- **Web-Based UI:** Easy-to-use interface built with Streamlit.

## Project Structure

```
.
├── .env
├── chains.py
├── main.py
├── portfolio.py
├── README.md
├── resource
│   └── my_portfolio.csv
├── utils.py
└── vectorstore
```

- **`main.py`**: The main entry point for the Streamlit application.
- **`chains.py`**: Contains the core logic for interacting with the language model (LLM) using LangChain. This includes extracting job information and generating emails.
- **`portfolio.py`**: Manages the project portfolio, loading data from `my_portfolio.csv` and using a ChromaDB vector store to find relevant projects.
- **`utils.py`**: Provides utility functions, such as cleaning the text scraped from web pages.
- **`resource/my_portfolio.csv`**: A CSV file containing your project portfolio with columns for "Techstack" and "Links".
- **`.env`**: A file to store your Google API key (`GOOGLE_API_KEY`).
- **`vectorstore`**: A directory that will be created to store the ChromaDB vector store.

## Setup

### Prerequisites

- Python 3.7+
- Pip

### Installation

1.  **Clone the repository:**

    ```bash
    git clone <repository-url>
    cd cold-email-generator
    ```

2.  **Install the dependencies:**

    ```bash
    pip install -r requirements.txt
    ```
    *(Note: A `requirements.txt` file is not provided. You will need to create one based on the imports in the Python files. See the "Dependencies" section below.)*

3.  **Create a `.env` file:**

    Create a file named `.env` in the root directory and add your Google API key:

    ```
    GOOGLE_API_KEY="your-google-api-key"
    ```

4.  **Create your portfolio:**

    Edit the `resource/my_portfolio.csv` file to include your own projects. The file should have two columns: "Techstack" and "Links".

## Dependencies

You will need to install the following Python libraries:

- streamlit
- langchain
- langchain-google-genai
- pandas
- chromadb
- python-dotenv

You can install them all with the following command:

```bash
pip install streamlit langchain langchain-google-genai pandas chromadb python-dotenv
```

## Usage

1.  **Run the Streamlit application:**

    ```bash
    streamlit run main.py
    ```

2.  **Open the application in your browser:**

    The application will typically be available at `http://localhost:8501`.

3.  **Enter a URL:**

    Paste the URL of a job posting into the text input field and click "Submit". The application will then generate a cold email for that job posting.
