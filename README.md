<!DOCTYPE html>
<html>
<head>
    <title>Проверка отрицательного числа</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 500px;
            margin: 50px auto;
            padding: 20px;
        }
        .container {
            background: #f5f5f5;
            padding: 30px;
            border-radius: 8px;
            text-align: center;
        }
        .input-group {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
        }
        input {
            flex: 1;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 16px;
        }
        button {
            padding: 12px 24px;
            background: #007bff;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 16px;
        }
        .result {
            margin-top: 20px;
            padding: 20px;
            border-radius: 4px;
            font-weight: bold;
            font-size: 18px;
            color: #000000;
        }
        .true {
            color: #35c628;
        }
        .false {
            color: #b92119;
        }
        .result-value {
            font-weight: bold;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Проверка отрицательного числа</h1>
        <div class="input-group">
            <input type="text" id="numberInput" placeholder="Введите число...">
            <button onclick="checkNumber()">Проверить</button>
        </div>
        <div id="result" class="result"></div>
    </div>

    <script>
        function isNegative(num) {
            return num < 0;
        }

        function checkNumber() {
            const input = document.getElementById('numberInput');
            const resultDiv = document.getElementById('result');
            const num = parseFloat(input.value);
            
            if (isNaN(num)) {
                resultDiv.textContent = "Введите число";
                resultDiv.className = "result false";
                return;
            }
            
            const isNeg = isNegative(num);
            resultDiv.innerHTML = `Результат: <span class="result-value ${isNeg}">${isNeg}</span>`;
        }
    </script>
</body>
</html>
