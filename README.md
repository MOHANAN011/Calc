# Ex.06 Design of a Standard Calculator
## Date: 02-12-2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
"""

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modern Calculator</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #141e30, #243b55);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .calculator {
            width: 340px;
            padding: 25px;
            background-color: #1c1c1c;
            border-radius: 25px;
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.5);
        }

        .calculator h2 {
            color: #ffffff;
            text-align: center;
            margin-bottom: 20px;
            font-size: 24px;
        }

        .display {
            background-color: #101010;
            color: #ffffff;
            padding: 15px;
            border-radius: 12px;
            margin-bottom: 20px;
            text-align: right;
            min-height: 105px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            overflow: hidden;
        }

        #input {
            color: #aaaaaa;
            font-size: 18px;
            min-height: 25px;
            overflow-wrap: anywhere;
        }

        #result {
            color: #00e676;
            font-size: 32px;
            font-weight: bold;
            overflow-wrap: anywhere;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
        }

        button {
            height: 60px;
            border: none;
            border-radius: 12px;
            background-color: #333333;
            color: white;
            font-size: 22px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.2s;
        }

        button:hover {
            background-color: #555555;
            transform: scale(1.04);
        }

        button:active {
            transform: scale(0.95);
        }

        .operator {
            background-color: #ff9800;
            color: #ffffff;
        }

        .operator:hover {
            background-color: #e68900;
        }

        .clear {
            background-color: #e53935;
        }

        .clear:hover {
            background-color: #c62828;
        }

        .delete {
            background-color: #607d8b;
        }

        .delete:hover {
            background-color: #455a64;
        }

        .equal {
            background-color: #00c853;
            color: #ffffff;
            grid-row: span 2;
            height: auto;
        }

        .equal:hover {
            background-color: #009624;
        }

        .zero {
            grid-column: span 2;
        }

        @media (max-width: 380px) {
            .calculator {
                width: 95%;
                padding: 18px;
            }

            button {
                height: 55px;
            }
        }
    </style>
</head>

<body>

    <div class="calculator">

        <h2>Calculator</h2>

        <!-- Calculator Display -->
        <div class="display">
            <div id="input">0</div>
            <div id="result">0</div>
        </div>

        <!-- Calculator Buttons -->
        <div class="buttons">

            <button class="clear" onclick="clearCalculator()">C</button>
            <button class="delete" onclick="deleteLast()">DEL</button>
            <button class="operator" onclick="appendOperator('/')">÷</button>
            <button class="operator" onclick="appendOperator('*')">×</button>

            <button onclick="appendNumber('7')">7</button>
            <button onclick="appendNumber('8')">8</button>
            <button onclick="appendNumber('9')">9</button>
            <button class="operator" onclick="appendOperator('-')">−</button>

            <button onclick="appendNumber('4')">4</button>
            <button onclick="appendNumber('5')">5</button>
            <button onclick="appendNumber('6')">6</button>
            <button class="operator" onclick="appendOperator('+')">+</button>

            <button onclick="appendNumber('1')">1</button>
            <button onclick="appendNumber('2')">2</button>
            <button onclick="appendNumber('3')">3</button>
            <button class="equal" onclick="calculate()">=</button>

            <button class="zero" onclick="appendNumber('0')">0</button>
            <button onclick="appendDecimal()">.</button>

        </div>

    </div>

    <script>
        let expression = "";
        let justCalculated = false;

        const inputDisplay = document.getElementById("input");
        const resultDisplay = document.getElementById("result");

        // Update the calculator display
        function updateDisplay() {
            inputDisplay.textContent = expression || "0";

            if (!expression) {
                resultDisplay.textContent = "0";
                return;
            }

            try {
                let value = evaluateExpression(expression);
                resultDisplay.textContent = formatResult(value);
            } catch (error) {
                resultDisplay.textContent = "";
            }
        }

        // Format numbers for display
        function formatResult(value) {
            if (!Number.isFinite(value)) {
                return "Error";
            }

            return Number(value.toPrecision(12)).toString();
        }

        // Add a number
        function appendNumber(number) {
            if (justCalculated) {
                expression = "";
                justCalculated = false;
            }

            if (expression === "Error") {
                expression = "";
            }

            expression += number;
            updateDisplay();
        }

        // Add a decimal point
        function appendDecimal() {
            if (justCalculated) {
                expression = "";
                justCalculated = false;
            }

            if (expression === "Error") {
                expression = "";
            }

            let currentNumber = expression.split(/[+\-*/]/).pop();

            if (!currentNumber.includes(".")) {
                expression += currentNumber === "" ? "0." : ".";
            }

            updateDisplay();
        }

        // Add an arithmetic operator
        function appendOperator(operator) {
            if (expression === "Error") {
                expression = "";
            }

            if (expression === "") {
                if (operator === "-") {
                    expression = "-";
                } else {
                    return;
                }
            } else {
                let lastChar = expression.slice(-1);

                if ("+-*/".includes(lastChar)) {
                    expression = expression.slice(0, -1);
                }

                expression += operator;
            }

            justCalculated = false;
            updateDisplay();
        }

        // Clear the calculator
        function clearCalculator() {
            expression = "";
            justCalculated = false;
            updateDisplay();
        }

        // Delete the last character
        function deleteLast() {
            if (justCalculated) {
                expression = "";
                justCalculated = false;
            } else {
                expression = expression.slice(0, -1);
            }

            updateDisplay();
        }

        // Evaluate the expression safely
        function evaluateExpression(expression) {
            let tokens = expression.match(
                /(?:\d+\.?\d*|\.\d+)|[+\-*/]/g
            );

            if (!tokens || tokens.join("") !== expression) {
                throw new Error("Invalid expression");
            }

            let position = 0;

            function parseNumber() {
                let sign = 1;

                if (tokens[position] === "-") {
                    sign = -1;
                    position++;
                } else if (tokens[position] === "+") {
                    position++;
                }

                let token = tokens[position++];

                if (!token || "+-*/".includes(token)) {
                    throw new Error("Invalid number");
                }

                return sign * Number(token);
            }

            function parseTerm() {
                let value = parseNumber();

                while (
                    tokens[position] === "*" ||
                    tokens[position] === "/"
                ) {
                    let operator = tokens[position++];
                    let next = parseNumber();

                    if (operator === "/" && next === 0) {
                        throw new Error("Cannot divide by zero");
                    }

                    value = operator === "*" ?
                        value * next : value / next;
                }

                return value;
            }

            function parseExpression() {
                let value = parseTerm();

                while (
                    tokens[position] === "+" ||
                    tokens[position] === "-"
                ) {
                    let operator = tokens[position++];
                    let next = parseTerm();

                    value = operator === "+" ?
                        value + next : value - next;
                }

                return value;
            }

            let result = parseExpression();

            if (position !== tokens.length) {
                throw new Error("Invalid expression");
            }

            if (!Number.isFinite(result)) {
                throw new Error("Invalid result");
            }

            return result;
        }

        // Calculate the final result
        function calculate() {
            if (!expression) {
                return;
            }

            try {
                let result = evaluateExpression(expression);

                expression = formatResult(result);
                resultDisplay.textContent = expression;
                inputDisplay.textContent = expression;

                justCalculated = true;

            } catch (error) {
                inputDisplay.textContent = expression;
                resultDisplay.textContent = error.message ===
                    "Cannot divide by zero" ?
                    "Cannot divide by zero" : "Invalid Input";

                justCalculated = true;
            }
        }

        // Keyboard support
        document.addEventListener("keydown", function(event) {
            const key = event.key;

            if (key >= "0" && key <= "9") {
                appendNumber(key);
            } else if (key === ".") {
                appendDecimal();
            } else if ("+-*/".includes(key)) {
                appendOperator(key);
            } else if (key === "Enter" || key === "=") {
                calculate();
            } else if (key === "Backspace") {
                deleteLast();
            } else if (key === "Escape") {
                clearCalculator();
            }
        });
    </script>

</body>
</html>

"""

## OUTPUT:
![alt text](<Screenshot 2026-12-02 234335.png>)
![alt text](<Screenshot 2026-12-02 234348.png>)
![alt text](<Screenshot 2026-12-02 234404.png>)
![alt text](<Screenshot 2026-12-02 234426.png>)
![alt text](<Screenshot 2026-12-02 234436.png>)

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
