# 🎻 Halilit vs. Thomann: AI Visual Price Conductor

**Automated Competitor Analysis using Computer Vision & LLMs.**

## 🚀 Overview
This tool automates the creation of a price comparison catalog between **Halilit (Israel)** and **Thomann (Germany)**. 
Unlike standard scrapers, this system uses **Google Gemini 1.5 Flash (Multimodal AI)** to visually verify that product A and product B are identical.

## 🧠 How it Works
1.  **The Harvester (Selenium):** * Scrapes the Halilit catalog (Price, Name, Image).
    * Searches Thomann for the top 3 potential candidates.
2.  **The Conductor (AI Agent):**
    * Feeds the *Halilit Image* and *Thomann Candidate Image* into Gemini 1.5.
    * Asks: *"Are these the exact same technical product?"*
    * Verifies model numbers and visual features (ignoring minor revision differences like 'MK3' vs 'MKIII' if identical).
3.  **The Analyst (Logic):**
    * Calculates Landed Cost: `(Thomann Price + Shipping) * VAT`.
    * Outputs a verified CSV with Gap Analysis.

## 🛠️ Installation

1.  **Clone the Repo:**
    ```bash
    git clone [https://github.com/yourusername/halilit-conductor.git](https://github.com/yourusername/halilit-conductor.git)
    cd halilit-conductor
    ```

2.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Setup API Keys:**
    * Create a `.env` file or set environment variables:
    ```bash
    export GOOGLE_API_KEY="your_gemini_api_key_here"
    ```

## 🏃‍♂️ Usage

Run the full pipeline:
```bash
python main.py
