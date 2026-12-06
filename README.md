# Ex.No:06 JavaScript Calculator
## Date: 06-12-2026

## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
```
<html>
<head>
    <title>TR CALCULATORS</title>

    <style>
        body {
            background-color: #dce6f1;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            font-family: Arial;
        }

        .calculator {
            width: 320px;
            padding: 20px;
            background-color: #222;
            border-radius: 15px;
        }

        h2 {
            color: white;
            text-align: center;
        }

        #display {
            width: 95%;
            height: 60px;
            font-size: 28px;
            text-align: right;
            margin-bottom: 15px;
            border: none;
            border-radius: 8px;
            padding-right: 10px;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 8px;
        }

        button {
            height: 60px;
            font-size: 20px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            background-color: #eee;
        }

        button:hover {
            background-color: #bbb;
        }

        .operator {
            background-color: orange;
        }

        .clear {
            background-color: red;
            color: white;
        }

        .equal {
            background-color: green;
            color: white;
        }
    </style>
</head>

<body>

<div class="calculator">

    <h2>TR CALCULATOR</h2>

    <input type="text" id="display" readonly>

    <div class="buttons">

        <button class="clear" onclick="clearDisplay()">AC</button>
        <button onclick="deleteLast()">DEL</button>
        <button class="operator" onclick="addValue('%')">%</button>
        <button class="operator" onclick="addValue('/')">/</button>

        <button onclick="addValue('7')">7</button>
        <button onclick="addValue('8')">8</button>
        <button onclick="addValue('9')">9</button>
        <button class="operator" onclick="addValue('*')">*</button>

        <button onclick="addValue('4')">4</button>
        <button onclick="addValue('5')">5</button>
        <button onclick="addValue('6')">6</button>
        <button class="operator" onclick="addValue('-')">-</button>

        <button onclick="addValue('1')">1</button>
        <button onclick="addValue('2')">2</button>
        <button onclick="addValue('3')">3</button>
        <button class="operator" onclick="addValue('+')">+</button>

        <button onclick="addValue('0')">0</button>
        <button onclick="addValue('.')">.</button>
        <button class="equal" onclick="calculate()">=</button>
        <button onclick="clearDisplay()">C</button>

    </div>
</div>

<script>

    let display = document.getElementById("display");

    function addValue(value) {
        display.value += value;
    }

    function clearDisplay() {
        display.value = "";
    }

    function deleteLast() {
        display.value = display.value.slice(0, -1);
    }

    function calculate() {
        try {
            let result = Function('"use strict"; return (' + display.value + ')')();

            if (!Number.isFinite(result)) {
                throw new Error("Invalid calculation");
            }

            display.value = result;
        }
        catch {
            display.value = "Error";
        }
    }

</script>

</body>
</html>


```


## OUTPUT
![alt text](<Screenshot 2026-12-07 002045.png>)
![alt text](<Screenshot 2026-12-07 002151.png>)
## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


