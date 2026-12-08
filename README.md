# ADP-AI — Automated Data Processing & AI Analytics Platform

**ADP-AI** is an end-to-end automated data analytics, machine learning, and AI-powered reporting web application. Users can upload datasets, automatically clean and preprocess data, run predictive ML models, interact with an AI chat assistant for insights, visualize trends, and export comprehensive reports in PDF, Excel, and JSON formats.

---

## 🚀 Key Features

* **Seamless Dataset Upload & Preprocessing**: Upload raw datasets and perform automated cleaning, feature importance analysis, and preprocessing.
* **Automated Machine Learning Pipeline**:
  * **Classification & Regression**: Automated model selection and training.
  * **Random Forest Engine**: Dedicated ensemble modeling for high-accuracy predictions.
  * **Clustering & Forecasting**: Unsupervised pattern discovery and time-series forecasting.
  * **Recommendation Engine**: Intelligent data-driven recommendations.
* **AI-Powered Chat & Explanations**: Built-in LLM integration (`ChatBox`) to query datasets in natural language and receive automated explanations for model outputs.
* **Interactive Data Visualizations**: Rich, interactive charts, summary panels, and visualizers for exploring dataset distributions and prediction results.
* **Multi-Format Report Export**: Generate and download automated dataset health and analytics reports in **PDF**, **Excel (`.xlsx`)**, and **JSON** formats.
* **User Authentication & Onboarding**: Complete authentication flow with guided user onboarding and manual.

---

## 🛠️ Tech Stack

### **Frontend**
* **Framework**: React (Vite)
* **Styling**: Tailwind CSS & Custom CSS (`global.css`)
* **State Management**: React Context API (`DatasetContext`)
* **Components**: Modular UI with interactive charts, chat interface, data tables, and export panels

### **Backend**
* **Framework**: Python (FastAPI / Uvicorn)
* **Machine Learning & Data Science**: Scikit-learn, Pandas, NumPy
* **AI / LLM Integration**: Custom LLM & Prompt Engine (`app/ai/`)
* **Database**: SQLAlchemy / Relational DB (`app/database/`, `app/models/`)
* **Deployment / Reverse Proxy**: Nginx configuration included (`nginx.conf`)

---

## 📂 Project Structure

```text
ADP-AI-main/
├── backend/
│   ├── app/
│   │   ├── ai/                 # LLM integration, prompts, explanations & nginx config
│   │   ├── api/                # REST API endpoints (auth, chat, dataset, prediction, report, upload, export)
│   │   ├── core/               # App config, constants, logging, and security
│   │   ├── database/           # Database connection and session management
│   │   ├── ml/                 # ML engines (classification, regression, clustering, forecasting, random forest, recommendation)
│   │   ├── models/             # Database ORM models
│   │   ├── schemas/            # Pydantic request/response schemas
│   │   ├── services/           # Business logic services
│   │   ├── tests/              # API and unit tests
│   │   ├── utils/              # Helper functions and evaluation metrics
│   │   ├── main.py             # FastAPI application entry point
│   │   └── requirements.txt    # Python dependencies
│   └── reports/                # Generated analytics reports (PDF, XLSX, JSON)
│
└── frontend/
    ├── public/                 # Static assets, logos, and onboarding step visuals
    └── src/
        ├── components/         # Reusable UI components (Charts, ChatBox, UploadBox, DatasetTable, etc.)
        ├── context/            # Global dataset state management
        ├── pages/              # Main pages (Home, Dashboard)
        ├── services/           # API client integration (api.js)
        ├── styles/             # Tailwind and global stylesheets
        ├── App.jsx             # Root React component
        └── main.jsx            # Frontend entry point
```

---

## ⚙️ Installation & Setup

### **Prerequisites**
* **Node.js** (v18+ recommended)
* **Python** (v3.9+ recommended)

### **1. Clone the Repository**
```bash
git clone https://github.com<your-username>/ADP-AI.git
cd ADP-AI
```

### **2. Backend Setup**
```bash
cd backend/app
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file inside `backend/app/` and configure your environment variables (such as API keys and database URL):
```env
LLM_API_KEY=your_api_key_here
DATABASE_URL=sqlite:///./adp_ai.db
SECRET_KEY=your_secret_key
```

Start the backend server:
```bash
uvicorn main:app --reload --port 8000
```

### **3. Frontend Setup**
Open a new terminal and navigate to the `frontend` directory:
```bash
cd frontend
npm install
npm run dev
```

The application will be running at `http://localhost:5173` (or the port shown in your terminal) and connected to the backend at `http://localhost:8000`.

---

## 📖 Usage Workflow

1. **Sign Up / Log In**: Access the platform via the authentication page.
2. **Upload Dataset**: Drag and drop or select your CSV/Excel dataset using the **Upload Box**.
3. **Explore & Visualize**: View the cleaned dataset table, summary statistics, and interactive charts on the **Dashboard**.
4. **Run Predictions**: Let the ML engine automatically select and train the best model for classification, regression, or forecasting.
5. **Chat with AI**: Use the **ChatBox** to ask questions about your data and get AI-generated insights.
6. **Export Reports**: Download a complete report in **PDF**, **Excel**, or **JSON** format via the **Export Panel**.

---

## 🧪 Running Tests

To run backend API tests:
```bash
cd backend/app
pytest
```

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
