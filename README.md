# Simple Interest Calculator using Flask

## Project Description

This project is a Simple Interest Calculator developed using Python Flask and HTML. It allows users to enter the Principal Amount, Rate of Interest, and Time Period to calculate Simple Interest and Total Amount.

The application demonstrates Flask routing, handling user input through HTML forms, and displaying results dynamically using Jinja2 templates.

## Technologies Used

- Python
- Flask Framework
- HTML
- Jinja2 Template Engine

## Features

- Simple and user-friendly interface.
- Accepts Principal Amount, Rate of Interest, and Time Period.
- Calculates Simple Interest automatically.
- Displays the entered values and calculated result.
- Displays the Total Amount.

## Formula

Simple Interest is calculated using:

```text
SI = (P × R × T) / 100
```

Where:

- P = Principal Amount
- R = Rate of Interest
- T = Time Period

Total Amount:

```text
Total Amount = Principal Amount + Simple Interest
```

## Project Structure

```text
Simple-Interest-Calculator/
│
├── app.py
├── templates/
│   └── index.html
│
└── README.md
```

## Installation and Execution

### Step 1: Install Python

Ensure that Python is installed on your system.

### Step 2: Install Flask

Open the terminal and execute:

```bash
pip install flask
```

### Step 3: Run the Application

Execute the following command:

```bash
python app.py
```

### Step 4: Open in Browser

Visit the following URL:

```text
http://127.0.0.1:3500/calculate
```

## Application Working

1. The user opens the Simple Interest Calculator page.
2. The user enters the Principal Amount, Rate of Interest, and Time Period.
3. The application receives the input values.
4. Python calculates the Simple Interest.
5. The application calculates the Total Amount.
6. The results are displayed on the webpage.

## Example

**Input:**

- Principal Amount: 1000
- Rate of Interest: 5
- Time Period: 2

**Output:**

- Simple Interest: 100
- Total Amount: 1100

## Conclusion

This project demonstrates how to develop a basic web application using Python Flask and HTML. It provides practical knowledge of Flask routing, form handling, template rendering, and performing calculations using Python.
