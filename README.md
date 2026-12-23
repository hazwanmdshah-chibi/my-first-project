# my-first-project
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My First Project</title>
  <style>
    body {
      font-family: Verdana, sans-serif;
      background: #e8f1ff;
      color: #14284b;
      text-align: center;
      padding: 60px 20px;
    }
    button {
      font: inherit;
      background: #1d4ed8;
      color: white;
      border: none;
      border-radius: 8px;
      padding: 12px 24px;
      cursor: pointer;
    }
    #date {
      font-size: 1.3rem;
      margin-top: 24px;
    }
  </style>
</head>
<body>
  <h1>Hello, I am learning Claude</h1>
  <button id="dateButton">Show today's date</button>
  <p id="date" aria-live="polite"></p>

  <script>
    const button = document.getElementById("dateButton");
    const output = document.getElementById("date");

    button.addEventListener("click", function () {
      const today = new Date();
      output.textContent = today.toLocaleDateString("en-SG", {
        weekday: "long",
        day: "numeric",
        month: "long",
        year: "numeric"
      });
    });
  </script>
</body>
</html>
