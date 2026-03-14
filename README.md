# 🧮 BMI Calculator (Beginner + Advanced)

A **Python-based BMI Calculator** that calculates Body Mass Index (BMI) using user input for weight and height.
This project includes **two versions**:

1. **Beginner Version** – Command-Line BMI Calculator
2. **Advanced Version** – GUI BMI Calculator with data storage and visualization

The project demonstrates **input validation, data storage, GUI development, and data visualization using Python**.

---

# 📌 Project Overview

## 🟢 Beginner Version – Command-Line BMI Calculator

This version runs in the **terminal/command line** and focuses on fundamental Python concepts.

### Features

* Input validation for weight and height
* BMI calculation
* BMI category detection
* Health advice based on BMI
* Option to calculate BMI multiple times
* Error handling for invalid input

---

## 🔵 Advanced Version – GUI BMI Calculator

The advanced version provides a **graphical interface using Tkinter** and additional features like **data storage and charts**.

### Features

* Graphical User Interface (GUI)
* BMI calculation with health feedback
* Save BMI records to **JSON file**
* View BMI history
* Generate **BMI trend charts**
* Export records to **CSV file**
* Average BMI calculation
* BMI trend analysis
* Data management system

---

# 🛠️ Technologies Used

* **Python**
* **Tkinter** (GUI development)
* **Matplotlib** (data visualization)
* **JSON** (data storage)
* **CSV Export**
* **Datetime module**
* **Exception handling**

---

# 📂 Project Structure

```
BMI-Calculator/
│
├── bmi_cli_calculator.py        # Beginner command-line version
├── bmi_gui_calculator.py        # Advanced GUI version
├── bmi_history.json             # Stored BMI records (generated automatically)
└── README.md
```

---

# ⚙️ Installation

### 1️⃣ Clone the Repository

```
git clone https://github.com/your-username/bmi-calculator.git
```

### 2️⃣ Open Project Folder

```
cd bmi-calculator
```

### 3️⃣ Install Required Libraries

```
pip install matplotlib
```

*(Tkinter is usually included with Python by default.)*

---

# ▶️ Usage

## Run Beginner Version

```
python bmi_cli_calculator.py
```

You will be asked to enter:

* Weight (kg)
* Height (meters)

The program will calculate and display your **BMI and health category**.

---

## Run Advanced GUI Version

```
python bmi_gui_calculator.py
```

The graphical interface will allow you to:

* Enter weight and height
* Calculate BMI
* Save results to history
* View historical records
* Generate BMI trend charts
* Export data to CSV

---

# 📊 BMI Categories

| Category      | BMI Range   |
| ------------- | ----------- |
| Underweight   | < 18.5      |
| Normal Weight | 18.5 – 24.9 |
| Overweight    | 25 – 29.9   |
| Obese         | 30+         |

---

# 🧠 Key Concepts Implemented

### Input Validation

Ensures users enter valid numeric values for weight and height.

### BMI Calculation

BMI is calculated using the formula:

```
BMI = Weight (kg) / Height² (m²)
```

### Data Storage

BMI records are stored in a **JSON file** for later analysis.

### Data Visualization

BMI trends are displayed using **Matplotlib charts**.

### Error Handling

The application handles invalid input, file errors, and unexpected issues gracefully.

---

# 🚀 Future Improvements

* Add **user profiles**
* Add **unit conversion (kg/lb, m/ft)**
* Add **health recommendations**
* Add **database storage (SQLite/MySQL)**
* Add **mobile-friendly interface**
* Add **AI-based health suggestions**

---

# 🤝 Contribution

Contributions are welcome!
Feel free to fork the repository and submit pull requests.

---

# 📜 License

This project is open-source and available under the MIT License.

---

# 👨‍💻 Author
Rushikesh Basaveshwar Swami

Python Developer | Learning AI, Automation, and Data Visualization
