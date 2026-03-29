# AI Exporters for Product Analyzer & Export Trend Intelligence

An AI-powered export assistant that helps Indonesian exporters identify their products from photos, classify them with international HS codes, and analyze import demand trends across Asian markets. The system combines Google Gemini AI for intelligent product recognition with real UN Comtrade trade data to surface the top importing countries and year-over-year growth for any given product.

![Python Version](https://img.shields.io/badge/python-3.11-blue)
![Docker](https://img.shields.io/badge/docker-supported-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Build Status](https://img.shields.io/badge/build-passing-brightgreen)

# Table of content

- [For Users](#for-users)
  - [Application Demo](#application-demo)
  - [Apps Features](#apps-features)
  - [How to Use the Apps](#how-to-use-the-apps)
- [For Developers](#for-developers)
  - [Project Structure](#project-structure)
  - [Getting Started](#getting-started)
  - [Code Explanation](#code-explanation)
  - [Run the project with Docker (Local)](#run-the-project-with-docker-local)
  - [Deploy to AWS (Cloud)](#deploy-to-aws-cloud)
  - [Contributors](#contributors)
  - [License](#license)


# For Users

## Application Demo

The deployed application is in this link:
*(Link to deployed Streamlit app — fill in when available)*


## Apps Features

The application consists of 2 main features.

### 1. Feature 1 — AI Product OCR & HS Code Classification

Upload a photo of any export product and the AI will automatically identify it. Powered by **Google Gemini 2.0 Flash Lite**, it returns:

- **Product Name** — the common international name of the product
- **Product Category** — the commodity category based on the 2-digit HS code (e.g., *Coffee, tea, maté and spices*)
- **HS Code** — a precise 6-digit Harmonized System code for international export classification
- **Common Trade Names** — at least 5 alternative product names or synonyms used in global trade

If the OCR result is incorrect (e.g., due to image quality), the user can manually enter the correct product name and the AI will re-classify it.

Both **English** and **Indonesian** output languages are supported.

### 2. Feature 2 — AI Countries Import Trend Recommendation

Once a product is identified, the app fetches 5 years of real import data from the **UN Comtrade API** to identify the top 3 Asian countries that import the product most. For each country, it displays a yearly breakdown of:

- **Import Volume** (in tons)
- **Import Value** (in USD)
- **Cost per kg**
- **Year-over-Year Growth (%)**

This helps exporters identify the most promising target markets based on actual trade data.


## How to use the Apps

### Step 1 — Upload a Product Photo

On the main page, click **"Choose an image..."** and upload a JPG, JPEG, or PNG photo of your export product (e.g., black pepper, vanilla, coconut oil).

### Step 2 — Select Output Language

Choose your preferred output language: **Indonesia** or **English**.

### Step 3 — Run AI OCR Analysis

Click **"Analisa gambar produk"**. The AI will process the image and display a result table with the product name, HS code, category, and common trade names.

### Step 4 — Verify or Correct the Product Name

A prompt will ask: *"Apakah nama produk sudah benar?"*

- Select **"Ya, sudah benar"** if the result is accurate.
- Select **"Tidak, ingin koreksi manual"** to type the correct product name. The AI will re-classify it automatically.

### Step 5 — Run Import Trend Analysis

Click **"Analisa trend produk"**. The app will query 5 years of UN Comtrade data and display import trends for the **top 3 Asian importing countries** of your product.

### Step 6 — Review Market Intelligence

Examine the per-country tables showing yearly import volume, value, cost per kg, and growth rate to decide on your best export target market.


# For Developers

## Project Structure

```
ai-for-exporters/
├── app.py                              # FastAPI app with 3 API endpoints
├── constants.py                        # Config: API keys, AI model init, data loading
├── streamlit.py                        # Streamlit frontend application
├── requirements.txt                    # Python package dependencies
├── Dockerfile                          # Docker image config (Python 3.11-slim + Granian)
├── environment.env                     # Environment variable template
├── data/
│   ├── hs_code_labels.json             # Maps 2-digit HS codes to commodity category labels
│   └── country_to_continent.json       # Maps country names to continents
├── generation_pipeline/
│   ├── ocr_main_function.py            # AI OCR processing and manual correction logic
│   ├── export_trend_main_function.py   # UN Comtrade API call + trend aggregation logic
│   └── prompt_for_ocr.py              # Gemini AI prompts (English & Indonesian)
├── model/
│   ├── request.py                      # Pydantic request schemas
│   └── response.py                     # Pydantic response schemas
└── database_logic/
    ├── table_creation.py               # PostgreSQL schema creation scripts
    ├── data_insertion.py               # Data insertion utility functions
    └── delete_table.py                 # Table deletion utilities
```

## Getting started

### Dependencies and Prerequisites

| Dependency | Version | Purpose |
|---|---|---|
| Python | 3.11 | Runtime environment |
| streamlit | 1.39.0 | Frontend web UI |
| fastapi | 0.111.0 | Backend REST API framework |
| uvicorn | 0.30.1 | ASGI server (development) |
| granian | 1.0.2 | High-performance ASGI server (production) |
| google-generativeai | 0.8.5 | Google Gemini AI for OCR and classification |
| google-genai | 1.18.0 | Google GenAI client with Google Search tool |
| comtradeapicall | 1.2.1 | UN Comtrade trade data API wrapper |
| pandas | 2.2.3 | Data processing and transformation |
| numpy | 1.26.4 | Numerical computations |
| Pillow | 10.0.0 | Image handling in Streamlit |
| pydantic | 2.11.7 | Request/response data validation |
| psycopg2 | 2.9.10 | PostgreSQL database connector |
| openpyxl | 3.1.5 | Excel file support |

### Tech stack

| Layer | Tech Stack |
|---|---|
| Frontend | Streamlit |
| Backend API | FastAPI |
| ASGI Server | Granian |
| AI Model | Google Gemini 2.0 Flash Lite |
| Trade Data | UN Comtrade API |
| Containerization | Docker |
| Database | PostgreSQL |
| Cloud Deployment | AWS (Application Load Balancer + ECS/EC2) |

### Credentials setup

This project requires API keys and environment variables. Follow these steps:

1. Copy the environment template file:
```bash
cp environment.env .env
```

2. Open `.env` and fill in your actual values:
```bash
nano .env  # or use any text editor
```

3. Below is the full list of required variables:

| Variable | Description | Required |
|---|---|---|
| `GEN_AI_API_KEY` | Google Generative AI API key (Gemini) | ✅ Yes |
| `UNCOMTRADE_SUBS_KEY` | UN Comtrade subscription key for trade data API | ✅ Yes |

> ⚠️ **Never commit your `.env` file.** Make sure `.env` is listed in your `.gitignore`.

**Example `environment.env` file:**
```env
# environment.env — copy this to .env and fill in your values
GEN_AI_API_KEY=your_google_genai_api_key_here
UNCOMTRADE_SUBS_KEY=your_uncomtrade_subscription_key_here
```


## Code explanation

### Key Backend files

| Category | File | Description |
|---|---|---|
| API Entry Point | `app.py` | Defines 3 FastAPI endpoints: `/ocr/*`, `/ocr-correction/*`, `/trend-analysis/*`. Handles async dispatch to generation pipeline functions. |
| Configuration | `constants.py` | Loads environment variables, initializes the Gemini AI client (`gemini-2.0-flash-lite`), and pre-loads HS code labels and country-to-continent mapping from JSON. |
| OCR Pipeline | `ocr_main_function.py` | Uploads image to Gemini, runs the OCR prompt, parses the structured response, and maps the 2-digit HS prefix to a product category label. Also handles manual correction via text-only re-classification. |
| Trend Pipeline | `export_trend_main_function.py` | Calls UN Comtrade API for the last 5 years of annual import data (flow code `M`, partner Indonesia `360`). Filters to Asian countries, ranks the top 3 by total import volume, formats values, and computes year-over-year growth. |
| AI Prompts | `prompt_for_ocr.py` | Contains structured OCR prompts in English and Indonesian telling Gemini to act as an export specialist and return `common_product_name`, `export_HS_code`, and `product_synonym`. |
| Request Models | `request.py` | Pydantic models: `OcrCorrection` (correct_product, language) and `TrendRequest` (hs_code, product_name). |
| Response Models | `response.py` | Pydantic `OcrResponse` model with fields: Product Name, Product Category, HS Code, Common Trade Name. |
| DB Schema | `table_creation.py` | Creates PostgreSQL tables: `company_main_data`, `user_daily_token`, `service_daily_usage`, `ai_ocr_analysis_metadata`. |
| DB Insertion | `data_insertion.py` | Generic `insert_data_logic()` function that inserts a pandas DataFrame into any specified PostgreSQL table. |

### Key Frontend files

| Category | File | Description |
|---|---|---|
| Frontend App | `streamlit.py` | Full Streamlit UI. Handles image upload, language selection, OCR display, manual correction flow, and trend analysis results rendering. Communicates with the FastAPI backend via HTTP requests. |


## Run the project with Docker (Local)

**Prerequisites:** Docker must be installed and running.

1. Clone the repository:
```bash
git clone https://github.com/nugrahazikry/ai-for-exporters.git
cd ai-for-exporters
```

2. Set up your environment file:
```bash
cp environment.env .env
# Edit .env and fill in GEN_AI_API_KEY and UNCOMTRADE_SUBS_KEY
```

3. Build the Docker image:
```bash
docker build -t ai-exporter-api .
```

4. Run the API container:
```bash
docker run --env-file .env -p 8000:8000 --name ai-exporter-api-container ai-exporter-api:latest
```

5. The API is now available at `http://localhost:8000`. Open the interactive docs at:
```
http://localhost:8000/docs
```

6. (Optional) Run the Streamlit frontend locally:
```bash
pip install streamlit Pillow requests pandas numpy
streamlit run streamlit.py
```
Then open `http://localhost:8501` in your browser.


## Deploy to AWS (Cloud)

The API is containerized and can be deployed to any container hosting service. The current production deployment uses **AWS** with an Application Load Balancer (ALB) in the `ap-southeast-3` (Jakarta) region.

**General steps to deploy on AWS ECS (Fargate):**

1. Push the Docker image to Amazon ECR:
```bash
aws ecr get-login-password --region ap-southeast-3 | docker login --username AWS --password-stdin <account_id>.dkr.ecr.ap-southeast-3.amazonaws.com

docker tag ai-exporter-api:latest <account_id>.dkr.ecr.ap-southeast-3.amazonaws.com/ai-exporter-api:latest
docker push <account_id>.dkr.ecr.ap-southeast-3.amazonaws.com/ai-exporter-api:latest
```

2. Create an ECS Task Definition pointing to the ECR image. Set the following environment variables in the task definition:
   - `GEN_AI_API_KEY`
   - `UNCOMTRADE_SUBS_KEY`

3. Create an ECS Service with a Fargate launch type and attach an **Application Load Balancer** on port `8000`.

4. Update the API endpoint URLs in `streamlit.py` to match the ALB DNS name:
```python
OCR_API_URL = "http://<your-alb-dns>/ocr/*"
OCR_CORRECTION_API_URL = "http://<your-alb-dns>/ocr-correction/*"
TREND_ANALYSIS_API_URL = "http://<your-alb-dns>/trend-analysis/*"
```

5. Deploy the Streamlit frontend separately (e.g., Streamlit Community Cloud, EC2, or another ECS service) pointing to the same ALB endpoints.


## Contributors
Contributors names and contact info:
1. **[Zikry Adjie Nugraha](https://github.com/nugrahazikry)**: Full development of the AI OCR pipeline, export trend analysis engine, FastAPI backend, Streamlit frontend, and cloud deployment infrastructure.