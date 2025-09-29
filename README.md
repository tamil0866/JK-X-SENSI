<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ultimate Sensi Tool</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
</head>
<body>
    <header>
        <h1>🎮 Ultimate Sensi Tool 🎯</h1>
        <p>Optimize your gameplay with personalized sensitivity settings.</p>
    </header>

    <main class="calculator-container">
        <h2>Sensitivity Optimizer</h2>

        <div class="input-group">
            <label for="device">Device Model:</label>
            <input type="text" id="device" placeholder="e.g., Samsung S21, iPhone 14">
        </div>

        <div class="input-group">
            <label for="dpi">Current DPI:</label>
            <input type="number" id="dpi" value="480" min="100">
        </div>

        <div class="input-group slider-group">
            <label for="fov">Field of View (FOV):</label>
            <input type="range" id="fov" min="60" max="100" value="90">
            <span id="fov-value">90</span>
        </div>

        <button id="calculate-btn">Calculate Best Sensi</button>

        <div class="result-box" id="result-box">
            <h3>Recommended Settings:</h3>
            <p id="result-general">General: **85**</p>
            <p id="result-red-dot">Red Dot: **78**</p>
            <p id="result-scope">2x Scope: **62**</p>
        </div>
    </main>

    <footer>
        <p>&copy; 2024 Sensi Tools. For educational and optimization purposes only.</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
body {
    font-family: 'Roboto', sans-serif;
    background-color: #1a1a2e; /* Dark, gaming background */
    color: #e5e5e5;
    margin: 0;
    padding: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    min-height: 100vh;
}

header {
    text-align: center;
    padding: 40px 20px;
    background-color: #0f0f1a;
    width: 100%;
    border-bottom: 3px solid #ff416c; /* Accent color */
}

header h1 {
    color: #4CAF50; /* Green accent for the title */
    margin: 0;
    font-size: 2.5em;
}

header p {
    color: #aaa;
}

.calculator-container {
    background-color: #2a2a4a;
    padding: 30px;
    border-radius: 12px;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
    width: 90%;
    max-width: 500px;
    margin: 30px 0;
}

.calculator-container h2 {
    color: #ff416c;
    border-bottom: 2px solid #3a3a5a;
    padding-bottom: 10px;
    margin-bottom: 20px;
    text-align: center;
}

.input-group {
    margin-bottom: 20px;
}

label {
    display: block;
    margin-bottom: 5px;
    font-weight: bold;
    color: #ddd;
}

input[type="text"], input[type="number"] {
    width: calc(100% - 20px);
    padding: 10px;
    border: none;
    border-radius: 6px;
    background-color: #3a3a5a;
    color: white;
    box-sizing: border-box;
}

.slider-group {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
}

.slider-group label {
    flex: 1 1 100%;
}

.slider-group input[type="range"] {
    flex: 3;
    -webkit-appearance: none;
    appearance: none;
    height: 8px;
    background: #555;
    border-radius: 4px;
    margin-right: 15px;
}

.slider-group span {
    flex: 0;
    min-width: 30px;
    text-align: right;
    color: #ff416c;
    font-weight: bold;
}

#calculate-btn {
    width: 100%;
    padding: 15px;
    border: none;
    border-radius: 6px;
    background-color: #4CAF50; /* Green button */
    color: white;
    font-size: 1.1em;
    font-weight: bold;
    cursor: pointer;
    transition: background-color 0.3s;
}

#calculate-btn:hover {
    background-color: #45a049;
}

.result-box {
    margin-top: 30px;
    padding: 20px;
    background-color: #1a1a2e;
    border-radius: 8px;
    border: 1px solid #ff416c;
}

.result-box h3 {
    color: #ff416c;
    margin-top: 0;
}

.result-box p {
    margin: 8px 0;
    font-size: 1.1em;
}

footer {
    margin-top: auto;
    width: 100%;
    text-align: center;
    padding: 15px 0;
    background-color: #0f0f1a;
    color: #666;
    font-size: 0.8em;
}
document.addEventListener('DOMContentLoaded', () => {
    const fovSlider = document.getElementById('fov');
    const fovValueSpan = document.getElementById('fov-value');
    const calculateBtn = document.getElementById('calculate-btn');
    const resultBox = document.getElementById('result-box');
    const resultGeneral = document.getElementById('result-general');
    const resultRedDot = document.getElementById('result-red-dot');
    const resultScope = document.getElementById('result-scope');

    // Update FOV value display when slider is moved
    fovSlider.addEventListener('input', () => {
        fovValueSpan.textContent = fovSlider.value;
    });

    // Handle the Calculate button click
    calculateBtn.addEventListener('click', () => {
        // In a real application, you would put your complex
        // sensitivity calculation logic here.

        const device = document.getElementById('device').value;
        const dpi = parseInt(document.getElementById('dpi').value);
        const fov = parseInt(fovSlider.value);

        // --- Placeholder Calculation Logic ---
        // This is a dummy calculation for demonstration.
        // You would replace this with your actual, secret algorithm.
        let baseSensi = 80;
        if (dpi > 500) {
            baseSensi -= 5; // Lower DPI = higher sensi needed
        } else if (dpi < 400) {
            baseSensi += 5;
        }

        let general = Math.min(95, Math.max(70, baseSensi + Math.round((fov - 90) / 3)));
        let redDot = Math.round(general * 0.95);
        let scope2x = Math.round(general * 0.85);
        // ------------------------------------

        // Update the result box with the (dummy) calculated values
        resultGeneral.innerHTML = `General: **${general}**`;
        resultRedDot.innerHTML = `Red Dot: **${redDot}**`;
        resultScope.innerHTML = `2x Scope: **${scope2x}**`;

        resultBox.style.display = 'block';
    });

    // Hide the result box initially
    resultBox.style.display = 'none';
});
