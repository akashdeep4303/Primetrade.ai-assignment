# Trader Performance vs Market Sentiment Analysis

**Primetrade.ai Data Science Intern Assignment**

This repository contains a comprehensive analysis exploring the relationship between Bitcoin market sentiment (Fear/Greed Index) and Hyperliquid trader performance. The analysis identifies patterns that could inform smarter trading strategies.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Setup Instructions](#setup-instructions)
- [Running the Analysis](#running-the-analysis)
- [Analysis Workflow](#analysis-workflow)
- [Deliverables](#deliverables)
- [Troubleshooting](#troubleshooting)

---

## 🎯 Overview

**Objective**: Analyze how market sentiment (Fear/Greed) relates to trader behavior and performance on Hyperliquid to uncover patterns that could inform smarter trading strategies.

**Key Questions Answered**:
- Does performance (PnL, win rate, drawdown) differ between Fear vs Greed days?
- Do traders change behavior based on sentiment (trade frequency, leverage, long/short bias)?
- What insights can we derive for different trader segments?

---

## 📁 Project Structure

```
Primetrade/
├── fear_greed_index.csv          # Bitcoin Fear & Greed Index data
├── historical_data.csv            # Hyperliquid trader transaction data
├── notebooks/
│   └── trader_sentiment_analysis.ipynb  # Main analysis notebook
├── requirements.txt              # Python dependencies
├── README.md                      # This file
└── venv/                         # Python virtual environment (created during setup)
```

### Dataset Descriptions

- **`fear_greed_index.csv`**: Daily Bitcoin market sentiment data
  - Columns: `timestamp`, `value`, `classification`, `date`
  - Classifications: Fear, Extreme Fear, Neutral, Greed, Extreme Greed

- **`historical_data.csv`**: Hyperliquid trader transaction history
  - Columns: Account, Coin, Execution Price, Size Tokens, Size USD, Side, Timestamp, Closed PnL, Fee, etc.
  - Contains trade-level data for performance analysis

---

## 🚀 Setup Instructions

### Prerequisites

- **Python 3.9+** (Python 3.13.1 recommended)
- **VS Code** or **Cursor** with Jupyter extension installed
- **Git** (optional, for cloning)

### Step-by-Step Setup

#### 1. Clone or Download the Repository

```bash
# If using Git
git clone <repository-url>
cd Primetrade

# Or simply download and extract the project folder
```

#### 2. Create a Virtual Environment

Creating a virtual environment isolates project dependencies and prevents conflicts:

```bash
# Navigate to project directory
cd /Users/akashdeep/Desktop/Primetrade

# Create virtual environment
python3 -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate

# On Windows:
# venv\Scripts\activate
```

**What this does**: Creates an isolated Python environment in the `venv/` folder where all packages will be installed.

#### 3. Install Dependencies

Install all required Python packages:

```bash
# Ensure virtual environment is activated (you should see (venv) in your terminal)
pip install --upgrade pip
pip install -r requirements.txt
```

**What gets installed**:
- `pandas` - Data manipulation and analysis
- `numpy` - Numerical computing
- `matplotlib` - Plotting and visualization
- `seaborn` - Statistical data visualization
- `jupyterlab` - Jupyter notebook environment
- `ipykernel` - Jupyter kernel for VS Code integration
- `scikit-learn` - Machine learning utilities (for bonus tasks)

#### 4. Verify Installation

Test that everything is installed correctly:

```bash
python -c "import pandas, numpy, matplotlib, seaborn, ipykernel; print('✅ All packages installed successfully!')"
```

You should see: `✅ All packages installed successfully!`

#### 5. Configure Jupyter Kernel (for VS Code/Cursor)

Register the Python environment as a Jupyter kernel:

```bash
python -m ipykernel install --user --name primetrade --display-name "Python (primetrade)"
```

**What this does**: Makes your virtual environment available as a kernel option in VS Code/Cursor notebooks.

---

## ▶️ Running the Analysis

### Method 1: VS Code/Cursor (Recommended)

This is the easiest way to run the analysis interactively.

#### Step 1: Open the Project

1. Open **VS Code** or **Cursor**
2. File → Open Folder → Select the `Primetrade` directory

#### Step 2: Open the Notebook

1. Navigate to `notebooks/trader_sentiment_analysis.ipynb`
2. Click to open the notebook

#### Step 3: Select the Kernel

1. Look at the **top-right corner** of the notebook
2. Click on the **kernel selector** (may show "Select Kernel" or a Python version)
3. Choose **"Python (primetrade)"** from the dropdown
   - If you don't see it, click "Select Another Kernel" → "Python Environments" → choose `venv/bin/python`

#### Step 4: Run the Analysis

**Option A: Run All Cells**
- Click the **"Run All"** button in the toolbar
- Or use keyboard shortcut: `Cmd+Shift+P` → "Run All Cells"

**Option B: Run Cells Individually**
- Click on a cell
- Press **`Shift + Enter`** to run the cell and move to the next
- Or click the **"Run"** button next to each cell

#### Step 5: View Results

- **Charts and plots** will appear inline below their respective cells
- **Tables and data summaries** will display in the output area
- Scroll through the notebook to see all results

### Method 2: Jupyter Lab (Alternative)

If you prefer using Jupyter Lab directly:

```bash
# Activate virtual environment
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Start Jupyter Lab
jupyter lab

# Your browser will open automatically
# Navigate to notebooks/trader_sentiment_analysis.ipynb
# Select kernel: Python (primetrade) or Python 3
```

---

## 🔄 Analysis Workflow

The notebook follows a structured three-part workflow:

### High-Level Workflow

```mermaid
graph TD
    A[Start: Load Datasets] --> B[Part A: Data Preparation]
    B --> C[Part B: Analysis]
    C --> D[Part C: Insights & Strategy]
    D --> E[End: Deliverables]
    
    B --> B1[Load & Inspect Data]
    B1 --> B2[Clean & Transform]
    B2 --> B3[Engineer Metrics]
    B3 --> B4[Align by Date]
    
    C --> C1[Performance Analysis]
    C --> C2[Behavior Analysis]
    C --> C3[Segment Analysis]
    
    D --> D1[Key Insights]
    D --> D2[Strategy Recommendations]
```

### Detailed Workflow: Part A - Data Preparation

```mermaid
flowchart LR
    A[Raw CSV Files] --> B[Load into Pandas]
    B --> C[Inspect Shape & Missing Values]
    C --> D[Convert Timestamps]
    D --> E[Map Sentiment Labels]
    E --> F[Create Daily Metrics]
    F --> G[Merge with Sentiment]
    G --> H[Ready for Analysis]
    
    style A fill:#e1f5ff
    style H fill:#c8e6c9
```

**What happens in Part A**:
1. **Load Data**: Read both CSV files into pandas DataFrames
2. **Data Quality Check**: Inspect dimensions, missing values, duplicates
3. **Time Alignment**: Convert timestamps to daily dates for both datasets
4. **Sentiment Mapping**: Simplify classifications (Extreme Fear → Fear, Extreme Greed → Greed)
5. **Metric Engineering**: Calculate daily metrics per trader:
   - Total PnL (profit/loss)
   - Win rate (percentage of winning trades)
   - Trade frequency (number of trades per day)
   - Average position size
   - Long/short ratio
   - Drawdown proxy (loss magnitude)
6. **Data Merge**: Combine trader metrics with daily sentiment labels

### Detailed Workflow: Part B - Analysis

```mermaid
flowchart TD
    A[Aligned Dataset] --> B[Performance Analysis]
    A --> C[Behavior Analysis]
    A --> D[Segment Definition]
    
    B --> B1[Compare PnL by Sentiment]
    B --> B2[Compare Win Rate by Sentiment]
    B --> B3[Compare Drawdowns by Sentiment]
    
    C --> C1[Trade Frequency Patterns]
    C --> C2[Position Size Patterns]
    C --> C3[Long/Short Bias Patterns]
    
    D --> D1[Frequent vs Infrequent]
    D --> D2[Higher-win vs Lower-win]
    
    B1 --> E[Visualizations]
    B2 --> E
    B3 --> E
    C1 --> E
    C2 --> E
    C3 --> E
    D1 --> E
    D2 --> E
    
    E --> F[Insights Extraction]
    
    style A fill:#fff9c4
    style E fill:#c8e6c9
    style F fill:#ffccbc
```

**What happens in Part B**:
1. **Performance Comparison**: Aggregate metrics by sentiment (Fear/Greed/Neutral)
   - Mean and median daily PnL
   - Average win rates
   - Drawdown patterns
   - Visualizations: bar charts, box plots

2. **Behavior Analysis**: Compare trading behavior across sentiment regimes
   - Trade frequency (more/less active?)
   - Position sizing (larger/smaller positions?)
   - Direction bias (more long or short?)

3. **Segmentation**: Identify trader groups
   - **Frequent vs Infrequent**: Based on average trades per day
   - **Higher-win vs Lower-win**: Based on average win rate
   - Analyze how each segment performs under different sentiment

### Detailed Workflow: Part C - Actionable Output

```mermaid
graph LR
    A[Analysis Results] --> B[Key Insights]
    A --> C[Pattern Identification]
    
    B --> D[Strategy Idea 1]
    B --> E[Strategy Idea 2]
    B --> F[Strategy Idea 3]
    
    C --> D
    C --> E
    C --> F
    
    D --> G[Final Recommendations]
    E --> G
    F --> G
    
    style A fill:#e1f5ff
    style G fill:#c8e6c9
```

**What happens in Part C**:
1. **Summarize Findings**: Extract 3-4 key insights from the analysis
2. **Strategy Formulation**: Propose actionable rules based on patterns
3. **Documentation**: Write clear recommendations for traders/platform

---

## 📊 Deliverables

### Notebook Structure

The `trader_sentiment_analysis.ipynb` notebook contains:

- **Part A - Data Preparation** (Cells 1-5)
  - Data loading and inspection
  - Cleaning and transformation
  - Metric engineering
  - Data alignment

- **Part B - Analysis** (Cells 6-10)
  - Performance vs sentiment comparisons
  - Behavior vs sentiment analysis
  - Trader segmentation
  - Visualizations (charts and tables)

- **Part C - Actionable Output** (Cell 11)
  - Methodology summary
  - Key insights (3-4 findings)
  - Strategy recommendations (2-3 actionable rules)

### Expected Outputs

When you run the notebook, you'll see:

1. **Data summaries**: Row/column counts, missing value reports
2. **Performance tables**: Aggregated metrics by sentiment
3. **Behavior tables**: Trading patterns by sentiment
4. **Visualizations**: 
   - Bar charts comparing Fear vs Greed performance
   - Box plots showing PnL distributions
   - Segment comparison charts
5. **Insights document**: Written summary with strategy ideas

---

## 🔧 Troubleshooting

### Issue: "Unable to start Kernel... timeout"

**Solution 1: Restart VS Code/Cursor**
1. Completely quit the application (Cmd+Q on Mac, Alt+F4 on Windows)
2. Reopen VS Code/Cursor
3. Open the notebook again
4. Select kernel: "Python (primetrade)"

**Solution 2: Use Python Environment Directly**
1. Click kernel selector → "Select Another Kernel"
2. Choose "Python Environments"
3. Select: `/Users/akashdeep/Desktop/Primetrade/venv/bin/python`

**Solution 3: Re-register Kernel**
```bash
source venv/bin/activate
python -m ipykernel install --user --name primetrade --display-name "Python (primetrade)" --force
```

### Issue: "ModuleNotFoundError" or Import Errors

**Solution**: Reinstall dependencies
```bash
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### Issue: Charts Not Displaying

**Solution**: Ensure matplotlib backend is set correctly
- The notebook uses `%matplotlib inline` which should work automatically
- If issues persist, try restarting the kernel and running cells again

### Issue: Data File Not Found

**Solution**: Check file paths
- Ensure `fear_greed_index.csv` and `historical_data.csv` are in the project root
- The notebook uses relative paths: `../fear_greed_index.csv` (from notebooks folder)

---

## 📝 Notes

- **Execution Time**: Running all cells takes approximately 1-2 minutes depending on your machine
- **Memory Usage**: The datasets are moderate size (~200K+ rows), should run smoothly on most machines
- **Reproducibility**: All random operations use fixed seeds where applicable
- **Python Version**: Tested with Python 3.13.1, compatible with 3.9+

---

## 🎓 Assignment Completion Checklist

- [x] Part A: Data preparation with all required metrics
- [x] Part B: Analysis with charts/tables and 3+ insights
- [x] Part C: Actionable strategy recommendations
- [x] Clean, reproducible notebook
- [x] README with setup instructions
- [x] Requirements file for dependencies

---

## 📧 Contact

For questions about this analysis, please refer to the assignment instructions or contact the Primetrade.ai team.

---

**Happy Analyzing! 🚀**
