# Supply Chain Planning & Analytics

An interactive, Python-based Streamlit application designed to improve supply chain visibility, analyze operational performance, identify business risks, and support data-driven decision-making.

The application brings together three supply chain analytics use cases in a unified dashboard.

## Business Use Cases

### 1. Inbound Reorder Analysis
- Analyze inventory levels and replenishment requirements.
- Evaluate demand patterns and supplier lead times.
- Identify products requiring replenishment.
- Analyze reorder points and safety stock.
- Generate reorder alerts to support inventory planning.

### 2. Outbound Delivery Analysis
- Analyze outbound delivery performance.
- Compare on-time and delayed deliveries.
- Evaluate delivery lead times.
- Identify logistics bottlenecks.
- Analyze potentially affected customer orders.

### 3. Supplier Disruption Control Tower
- Monitor supplier performance.
- Identify purchase order disruptions.
- Analyze supplier-related delivery delays.
- Evaluate warehouse and supplier performance.
- Highlight potential supply chain risks.

## Key Application Features

- Unified multi-use-case Streamlit dashboard.
- Interactive KPI cards and analytical visualizations.
- CSV-based data integration and processing.
- Inventory, supplier, purchase order and delivery analysis.
- Business-focused insights for operational decision-making.
- CSV outputs for further analysis.

## Technology Stack

| Technology | Application |
|---|---|
| Python | Core programming and data processing |
| Streamlit | Interactive dashboard development |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Plotly | Interactive visualization support |

## Project Structure

```text
supply-chain-planning-analytics/
│
├── app.py
├── shared.py
├── uc1.py
├── uc2.py
├── uc3.py
├── README.md
├── requirements.txt
├── .gitignore
│
├── .streamlit/
│   └── config.toml
│
├── data/
│   └── integrated_dataset/
│
└── output/
```

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/baviskarmugdha210-hub/Supply-Chain-Analytics.git
```

### 2. Navigate to the project

```bash
cd Supply-Chain-Analytics
```

### 3. Create a virtual environment

```bash
py -3.13 -m venv .venv
```

### 4. Activate the environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 6. Launch the application

```bash
streamlit run app.py
```

### 7. Open the dashboard

```text
http://localhost:8501
```

## Project Objective

To demonstrate the application of Python-based analytics and interactive dashboard development to real-world supply chain challenges.

The project focuses on improving inventory replenishment decisions, monitoring outbound delivery performance, and identifying supplier-related disruptions through data-driven operational insights.

## Skills Demonstrated

- Python Programming
- Data Cleaning and Transformation
- Exploratory Data Analysis
- Supply Chain Analytics
- Inventory and Replenishment Analysis
- Supplier Performance Analysis
- Logistics and Delivery Analytics
- Interactive Dashboard Development
- Business Intelligence and Data Visualization

---

Developed as a practical supply chain analytics project using Python and Streamlit.
