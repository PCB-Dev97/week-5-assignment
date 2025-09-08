# week-5-assignment
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>JS Project: Variables, Functions, Loops & DOM</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Interactive JavaScript Demo</h1>
  </header>

  <main>
    <section id="console-section">
      <h2>Check console output</h2>
      <p>Open your browser console to see variable and conditional demo.</p>
    </section>

    <section id="functions-section">
      <h2>Call Custom Functions</h2>
      <button id="btnGreet">Greet Me</button>
      <button id="btnRandom">Random Number</button>
    </section>

    <section id="loops-section">
      <h2>Loop Examples</h2>
      <button id="btnFor">Run For Loop</button>
      <button id="btnForOf">Run For...of Loop</button>
      <ul id="loop-output"></ul>
    </section>

    <section id="dom-section">
      <h2>DOM Interactions</h2>
      <input type="text" id="nameInput" placeholder="Your name">
      <button id="btnDisplay">Display Name</button>
      <p id="nameDisplay"></p>

      <button id="btnColor">Change Background Color</button>
    </section>
  </main>

  <script src="script.js"></script>
</body>
</html>

style.css (Optional Styling)
body {
  font-family: sans-serif;
  margin: 2rem;
}
h1,h2 { color: #2c3e50; }
button {
  margin: 0.5rem;
  padding: 0.5rem 1rem;
}
#loop-output {
  margin-top: 1rem;
  list-style-type: decimal;
}

script.js
/* Part 1: Variable declarations and conditionals */

// Declare variables with const and let
const fixedValue = 10;
let dynamicValue = Math.floor(Math.random() * 20);

console.log("Fixed value:", fixedValue);
console.log("Dynamic value:", dynamicValue);

// Conditional example
if (dynamicValue > fixedValue) {
  console.log("dynamicValue is greater than fixedValue");
} else if (dynamicValue === fixedValue) {
  console.log("dynamicValue is equal to fixedValue");
} else {
  console.log("dynamicValue is less than fixedValue");
}

/* Part 2: Custom functions */

// Function 1: greet user
function greet(name) {
  console.log(`Hello, ${name}! Welcome to the demo.`);
}

// Function 2: generate random number
function getRandomNumber(max) {
  return Math.floor(Math.random() * max);
}

/* Part 3: Loop examples */

// For loop: iterate 5 times
function runForLoop() {
  console.log("Running standard for loop:");
  for (let i = 1; i <= 5; i++) {
    console.log(`Loop #${i}`);
  }
}

// For...of loop: iterate array
function runForOfLoop() {
  const items = ["apple", "banana", "cherry"];
  console.log("Running for...of loop:");
  for (const fruit of items) {
    console.log(fruit);
  }
}

/* Part 4: DOM interactions */

// Interaction 1: Button greet uses greet() function
document.getElementById("btnGreet").addEventListener("click", () => {
  const userName = prompt("Enter your name:");
  if (userName) greet(userName);
});

// Interaction 2: Button random shows random number alert
document.getElementById("btnRandom").addEventListener("click", () => {
  alert(`Random number (0–99): ${getRandomNumber(100)}`);
});

// Interaction 3 & 4: Loop buttons produce list on page
document.getElementById("btnFor").addEventListener("click", () => {
  const ul = document.getElementById("loop-output");
  ul.innerHTML = "";
  for (let i = 1; i <= 5; i++) {
    const li = document.createElement("li");
    li.textContent = `For loop item ${i}`;
    ul.appendChild(li);
  }
});

document.getElementById("btnForOf").addEventListener("click", () => {
  const items = ["Red", "Green", "Blue"];
  const ul = document.getElementById("loop-output");
  ul.innerHTML = "";
  for (const color of items) {
    const li = document.createElement("li");
    li.textContent = `Color: ${color}`;
    ul.appendChild(li);
  }
});

// Interaction 5: Display name in paragraph
document.getElementById("btnDisplay").addEventListener("click", () => {
  const input = document.getElementById("nameInput").value;
  document.getElementById("nameDisplay").textContent = 
    input ? `Hello, ${input}!` : "Please enter your name.";
});

// Interaction 6: Change background color
document.getElementById("btnColor").addEventListener("click", () => {
  document.body.style.backgroundColor = 
    document.body.style.backgroundColor === "lightyellow" ? "white" : "lightyellow";
});
