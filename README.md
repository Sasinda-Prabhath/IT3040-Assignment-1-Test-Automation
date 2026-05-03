# IT3040 Assignment 1: Test Automation

**Automated Testing for Singlish to Sinhala Transliteration System**

Student ID: IT23220874

---

## 📋 Project Overview

This project implements automated test automation using Playwright to validate a Singlish to Sinhala transliteration system. The automation script reads test cases from an Excel file, executes them against the web application, and records the results automatically.

**Repository:** [GitHub](https://github.com/Sasinda-Prabhath/IT3040-Assignment-1-Test-Automation)

---

## 🏗️ Project Structure

```
IT3040-Assignment-1-Test-Automation/
├── IT23220874_test_automation.py      # Main automation script
├── IT23220874\ -\ Test\ cases.xlsx     # Test cases & results
├── IT23220874_Requrements.txt.txt      # Requirements documentation
├── requirements.txt                    # Python dependencies
├── .gitignore                          # Git ignore file
└── README.md                           # This file
```

---

## 🛠️ Technologies Used

- **Python 3.x** - Programming language
- **Playwright** - Browser automation & UI testing
- **OpenPyXL** - Excel file handling
- **Pytest** (optional) - Test framework

---

## 📦 Installation & Setup

### Prerequisites
- Python 3.8+ installed
- pip package manager
- Git

### Step 1: Clone the Repository
```bash
git clone https://github.com/Sasinda-Prabhath/IT3040-Assignment-1-Test-Automation.git
cd IT3040-Assignment-1-Test-Automation
```

### Step 2: Create Virtual Environment (Optional but Recommended)
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
playwright install
```

---

## 🚀 How to Run

### Basic Usage
```bash
python IT23220874_test_automation.py --excel "IT23220874 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator"
```

### Command-line Arguments
- `--excel`: Path to Excel file containing test cases
- `--url`: URL of the transliteration system to test

---

## ✅ Test Coverage

### Test Case Statistics
- **Total Test Cases:** 50+
- **Test Type:** Negative Testing
- **Coverage Areas:**
  - Mixed language inputs (Singlish + English)
  - Spelling variations and typos
  - Emojis & special symbols
  - Real-world scenarios (banking, travel, app contexts)
  - System-related messages (errors, logs)
  - Numeric and date inputs
  - Edge cases and boundary conditions

---

## 📊 Results & Output

The automation script automatically updates the Excel file with:
- **Actual Output** - The system's transliteration result
- **Status** - PASS or FAIL based on comparison with expected output
- **Execution Time** - How long each test took

---

## ⚠️ Important Notes

1. **Strict Comparison** - The system uses exact string matching
2. **Expected Failures** - Some failures may be intentional due to:
   - Transliteration algorithm limitations
   - Mixed language complexity
   - UI timing delays
3. **Excel File** - Test cases and results are stored in the Excel file, which is updated after each run

---

## 📝 Module Information

- **Module:** IT3040
- **Assignment:** Assignment 1 (Option 1)
- **Student ID:** IT23220874
- **Status:** ✅ Complete

---

## 🔗 Resources

- [Playwright Documentation](https://playwright.dev/)
- [OpenPyXL Documentation](https://openpyxl.readthedocs.io/)
- [Transliteration System](https://www.pixelssuite.com/chat-translator)

---

## 📄 License

This project is part of an academic assignment and may have restrictions on usage.

---

## 👨‍💻 Author

**IT23220874**

For questions or issues, please open an issue on GitHub.
