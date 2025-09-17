# BDH
BDH
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Budget Calculator</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="container">
    <h1>💰 Budget Calculator</h1>

    <div class="form-group">
      <label for="income">Monthly Income ($):</label>
      <input type="number" id="income" placeholder="Enter your income">
    </div>

    <div class="form-group">
      <label for="expenses">Monthly Expenses ($):</label>
      <input type="number" id="expenses" placeholder="Enter your expenses">
    </div>

    <button onclick="calculateBudget()">Calculate</button>

    <div id="result"></div>
  </div>

  <script src="script.js"></script>
</body>
</html>body {
  font-family: Arial, sans-serif;
  background: #f4f7fb;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  margin: 0;
}

.container {
  background: white;
  padding: 20px 30px;
  border-radius: 12px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
  width: 300px;
  text-align: center;
}

h1 {
  color: #333;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 15px;
  text-align: left;
}

label {
  display: block;
  font-size: 14px;
  margin-bottom: 5px;
}

input {
  width: 100%;
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 8px;
}

button {
  background: #007bff;
  color: white;
  border: none;
  padding: 10px;
  width: 100%;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
}

button:hover {
  background: #0056b3;
}

#result {
  margin-top: 20px;
  font-size: 16px;
  font-weight: bold;
}function calculateBudget() {
  const income = parseFloat(document.getElementById("income").value) || 0;
  const expenses = parseFloat(document.getElementById("expenses").value) || 0;
  const resultDiv = document.getElementById("result");

  const savings = income - expenses;

  if (income === 0 && expenses === 0) {
    resultDiv.innerHTML = "⚠️ Please enter income and expenses.";
    return;
  }

  if (savings > 0) {
    resultDiv.innerHTML = `✅ You will save $${savings.toFixed(2)} this month.`;
    resultDiv.style.color = "green";
  } else if (savings < 0) {
    resultDiv.innerHTML = `⚠️ You are overspending by $${Math.abs(savings).toFixed(2)}.`;
    resultDiv.style.color = "red";
  } else {
    resultDiv.innerHTML = "💡 You are breaking even (no savings, no loss).";
    resultDiv.style.color = "orange";
  }
}
