# Materials Property Extraction with Gemini

An LLM-powered application that extracts structured alloy compositions and material properties from scientific research papers.

The application processes uploaded PDF documents with Gemini and presents the extracted results through an interactive Streamlit interface.

**Live application:**  
[Open the Materials Property Extraction App](https://researchextraction-fqvnbccc7f7cejappbszctb.streamlit.app/)

This project was developed during an AI research internship at the Department of Materials and Manufacturing, Jönköping University, Sweden.

## Problem

Material properties such as tensile strength, thermal conductivity, density, elongation, and alloy composition are frequently embedded in tables and paragraphs across lengthy scientific publications.

Manually extracting this information is time-consuming and can produce inconsistent datasets. This application explores how a large language model can assist with converting unstructured scientific documents into structured data.

## Key Features

- Upload and process scientific PDF documents
- Extract text page by page using PDFPlumber
- Use Gemini to identify material-property information
- Return extracted information in a structured JSON format
- Capture source labels and supporting text snippets
- Skip documents that have already been processed
- Filter outputs that do not contain numeric material information
- Review and download results through Streamlit
- Preserve existing records when processing additional documents

## Extracted Information

The application can identify fields including:

- Chemical composition
- Alloy composition
- Density
- Yield strength and ultimate tensile strength
- Elongation
- Thermal conductivity
- Thermal expansion
- Manufacturing process
- Source page
- Source label
- Supporting source text
- Extraction source: table or narrative text

## Processing Workflow

1. The user uploads one or more research papers.
2. PDFPlumber extracts text from each page.
3. The page text is sent to Gemini with a structured extraction prompt.
4. Gemini returns candidate material-property records as JSON.
5. Rule-based validation removes records without numeric material information.
6. The extracted records are added to a Pandas DataFrame.
7. Results are displayed in Streamlit and saved as a structured CSV dataset.

## Technology Stack

- Python
- Streamlit
- Gemini API
- PDFPlumber
- Pandas
- JSON
- Regular expressions
- Python dotenv

## Run Locally

### Requirements

- Python 3.9 or later
- A Gemini API key

### Installation

Clone the repository:

```bash
git clone https://github.com/Ameenatcs/Research_Extraction.git
cd Research_Extraction
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Create a `.env` file in the project directory:

```text
GEMINI_API_KEY=YOUR_API_KEY_HERE
```

Do not commit the `.env` file or expose your API key publicly.

Start the Streamlit application:

```bash
streamlit run app.py
```

Open the application in your browser:

```text
http://localhost:8501
```

## Model Configuration

The application currently uses:

```python
MODEL_NAME = "models/gemini-2.5-flash"
```

A different supported Gemini model can be selected by updating `MODEL_NAME` in `app.py`. Model availability, pricing, quotas, and rate limits depend on the Google AI account and API plan being used.

## Output

The extracted records are stored in:

```text
materials_dataset_final.csv
```

Each extracted record retains information about its source so that the output can be reviewed against the original document.

## Current Limitations

- LLM-generated results can contain omissions or incorrect interpretations.
- Extraction quality depends on the formatting and text quality of the source PDF.
- Scanned documents may require OCR before processing.
- Complex tables may not be represented correctly by plain-text PDF extraction.
- Scientific and engineering results must be validated against the original papers.
- Processing large documents can consume significant API quota.

## Future Improvements

- Evaluate extraction accuracy using a manually labelled test set
- Add schema validation for Gemini responses
- Normalise material names, units, and property values
- Add OCR support for scanned documents
- Improve table-structure extraction
- Add automated tests and continuous integration
- Record model and prompt versions for reproducibility
