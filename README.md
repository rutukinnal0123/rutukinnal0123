# Hi, I'm Rutu Kinnal 👋

**Data Science | Machine Learning | Generative AI | Data Analytics**  
BCA Student (8.75 CGPA) at KLE Technological University, Hubballi · **2nd Prize Winner (Energy & Utility Domain), KLE Tech Hackfest 2026**  
[LinkedIn](https://www.linkedin.com/in/rutu-kinnal-a50aa6426) · [Email](mailto:rutukinnal0123@gmail.com)

---

## Featured Projects

### 1. [AI Farming Assistant — Multimodal RAG Advisory Platform](https://github.com/rutukinnal0123/AI-Farming-Assistant)
`FastAPI` · `Streamlit` · `ChromaDB` · `Gemini 2.5 Flash` · `Hugging Face` · `SQLAlchemy` · `JWT` · `Pytest`
- **2,812 indexed chunks** across 13 Kerala agricultural PDFs (`1,067` unique pages) using `BAAI/bge-small-en-v1.5` in persisted ChromaDB, capped at `6,000` chars → `<150` words.
- **Gemini Multimodal Audio STT + Base64 MP3 TTS** with lazy local Whisper `base` offline fallback (no top-level load freeze).
- **Native bilingual English/Malayalam output** (removed brittle `deep-translator`), **SQLite fallback** (`3s` PostgreSQL probe timeout), JWT-scoped multi-farm CRUD, live weather fusion, and **`9/9` passing Pytest tests**.

### 2. [Rainfall Prediction — Leak-Free ML Pipeline & Explainable AI App](https://github.com/rutukinnal0123/Rainfall-Prediction)
`scikit-learn` · `SHAP` · `FastAPI` · `Streamlit` · `Pytest` · `Pandas`
- **86.49% test accuracy (`0.9275` ROC-AUC, `0.8383` Macro F1)** with leak-free `ColumnTransformer` pipelines (`292/74` stratified split) and **5-fold Stratified CV** across **4 classifier families (10 variants)**.
- Engineered **14 features** on `366` records (`dewpoint_depression` `r = -0.50`, `cloud_sunshine_ratio` `r = +0.47`, `temp_range` `r = -0.34`, cyclical wind).
- `class_weight='balanced'` raised minority dry-day recall **`66.7% → 83.3%`** (`20/24` caught); shipped global/local SHAP, FastAPI (`/health`, `/predict`, `/docs`), 3-tab Streamlit UI, 5 executed notebooks & **`10/10` passing Pytest tests**.

### 3. [Zomato Bengaluru Restaurant Exploratory Data Analysis](https://github.com/rutukinnal0123/zomato-data-analysis)
`Python` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `Jupyter`
- Cleaned **`7,105` listings** (`12` cols, `0` dupes) across `30` areas, `81` restaurant types, and `2,175` cuisine combinations (`68` rating nulls & `57` cost nulls median-imputed).
- Uncovered **8 visual insights**: `52.5%` (`3,727`) online ordering, median cost `₹400` for two (IQR `₹300–₹600`; post-imputation online avg `₹488.04` vs offline `₹595.57`), median rating `3.5` (online `3.55` vs offline `3.47`).

### 4. [The Wind Turbine Invisible Drag Detector — KLE Tech Hackfest 2026 (2nd Prize)](https://github.com/rutukinnal0123/Wind-Turbine-Invisible-Drag-Detector)
`XGBoost` · `Random Forest` · `Physics-Informed ML` · `SCADA Analytics` · `Python`
- Analyzed **`471,744` real Kelmarsh SCADA records** (2018 & 2021, 6 Senvion MM92 2.05 MW turbines, `299` channels).
- **2018 XGBoost healthy test:** `R² = 0.9977`, `MAE = 18.55 kW` · **2021 out-of-time healthy cohort:** `R² = 0.9953`, `MAE = 23.27 kW`.
- **2021 out-of-time fault detection:** **`99.60%` accuracy, `0.9994` ROC-AUC, `0.04%` FPR** (`64/147,989`), flagging **`₹3.0L` (2018) / `₹1.08L` (2021)** likely yaw loss and generating **`5,914` (2018) / `2,416` (2021)** maintenance tickets.

---

## Core Stack
- **Languages & DB:** Python, SQL, PostgreSQL, SQLite, Supabase, MySQL
- **ML & Analytics:** scikit-learn, XGBoost, SHAP, Pandas, NumPy, Tableau, Matplotlib, Seaborn, Pytest
- **GenAI & APIs:** RAG, LangChain, Gemini API, ChromaDB, Hugging Face Embeddings (`BAAI/bge-small-en-v1.5`), FastAPI, Streamlit, JWT
