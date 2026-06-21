# Graph Analysis System - Setup & Run Instructions

> **Note:** This project was developed as an assignment for **VectorShift (YC)**.

## 📋 Prerequisites

- **Node.js** (v14 or higher)
- **Python** (v3.7 or higher)
- **npm** or **yarn**
- **pip** (Python package manager)

---

## 🚀 Quick Start

### **1. Backend Setup**

```bash
# Navigate to backend directory
cd backend

# Install dependencies
pip install -r requirements.txt

# Start the backend server
uvicorn main:app --reload
```

**Backend will run on**: `http://127.0.0.1:8000`

### **2. Frontend Setup**

```bash
# Navigate to frontend directory (new terminal)
cd frontend

# Install dependencies
npm install

# Start the frontend development server
npm start
```

**Frontend will run on**: `http://localhost:3000`

---

## 📁 Project Structure

```
Assignment/
├── backend/
│   ├── main.py              # FastAPI backend server
│   └── requirements.txt     # Python dependencies
└── frontend/
    ├── package.json         # Node.js dependencies
    └── src/              # React source code
          |- App.js
          |- index.js
          |- index.css
          |- components/
          |- utils/
          |- styles/
          |- config/
          |- nodes/
```

---

## 📊 Project Overview

This project is a full-stack web application designed for Graph Analysis. The architecture is divided into two primary components:
- **Frontend**: A React-based user interface located in the `frontend/` directory. It provides the interactive visual components for creating and analyzing graphs, utilizing Node.js for its development environment.
- **Backend**: A Python-based server located in the `backend/` directory, built with FastAPI. It handles API requests, data processing, and graph analysis logic, and is served using Uvicorn.

### ⚙️ Workflow and Services

The application features an interactive, node-based pipeline builder where users can construct complex workflows by dragging, dropping, and connecting various service nodes on a visual canvas. 

The workflow supports a wide array of specialized services, including:
- **Input/Output Services**: Manage data ingestion and formatting results.
- **AI & Processing Services**: Incorporate powerful `LLM` integrations and robust `Text` processing nodes.
- **Integration Services**: Connect to external APIs and Databases.
- **Data Manipulation Services**: Utilize specialized nodes like `Filter`, `Transform`, and `Validator` to process flowing data.

Once a workflow graph is constructed, it can be submitted to the backend for analysis. The backend parses the workflow structure to compute node and edge metrics, and mathematically verifies if the graph forms a Directed Acyclic Graph (DAG) to ensure valid, non-cyclic execution paths.

This decoupled structure allows for a modular, maintainable, and scalable application.

---

**🎉 Your Graph Analysis System is ready to use!**

Open `http://localhost:3000` in your browser and start creating and analyzing graphs!

Developed By: Krish Patel

Email: krishpatel816022@gmail.com

Phone: +91 9909789345

LinkedIn: https://www.linkedin.com/in/krish-patel-14062722b