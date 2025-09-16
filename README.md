# GeminiDecode: Multilanguage Document Extraction

A powerful document processing tool that leverages Google's Gemini AI model to extract and process information from documents in multiple languages.

## Features

- Extract text and information from documents in multiple languages
- Utilizes Google's Gemini Pro AI model for accurate processing
- User-friendly Streamlit-based interface
- Supports various document formats
- Easy to use and deploy

## Prerequisites

Before running the project, ensure you have:

- Python 3.12 or higher
- Microsoft Visual C++ Build Tools (for some dependencies)
- A Google API key with access to Gemini API

## Installation

1. Clone the repository:
```bash
git clone https://github.com/Yasaswethareddy/MultiLanguage-Decoder.git
cd <repository-directory>
```

2. Create and activate a virtual environment:
```bash
python -m venv venv
.\venv\Scripts\activate.ps1  # For Windows PowerShell
```

3. Install the required dependencies:
```bash
pip install -r requirements.txt
```

## Configuration

1. Create a `.env` file in the root directory with your Google API key:
```
GOOGLE_API_KEY="your-api-key-here"
```

## Running the Application

1. Ensure you're in the virtual environment and all dependencies are installed
2. Run the application:
```bash
streamlit run app.py
```

The application will start and provide you with a local URL (typically http://localhost:8501) to access the interface in your web browser.

## Usage

1. Open the provided URL in your web browser
2. Upload your document file
3. The application will process the document using Gemini AI
4. View the extracted information and results

## Dependencies

The project relies on the following key dependencies:
- streamlit: For the web interface
- google-generativeai: For accessing Gemini AI
- PyPDF2: For PDF document processing
- Other supporting libraries as listed in requirements.txt

## Troubleshooting

If you encounter any issues:

1. Ensure all dependencies are properly installed
2. Verify your Google API key is valid and has the necessary permissions
3. Check that Microsoft Visual C++ Build Tools are installed if required
4. Make sure you're running the application from within the virtual environment

## License

[Add your license information here]

## Contributing

[Add contribution guidelines if applicable]