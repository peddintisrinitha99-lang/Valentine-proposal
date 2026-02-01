# Valentine-proposal
Hey Naveen... Will you be my valentine?
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Will you be my Valentine?</title>

  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: #ffe6eb;
      font-family: 'Arial', sans-serif;
    }

    .card {
      background: #fff;
      padding: 40px;
      border-radius: 20px;
      text-align: center;
      width: 320px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.15);
      position: relative;
    }

    h2 {
      margin-bottom: 30px;
      color: #333;
    }

    .buttons {
      display: flex;
      justify-content: center;
      gap: 20px;
      position: relative;
    }

    button {
      border: none;
      padding: 12px 28px;
      border-radius: 25px;
      font-size: 16px;
      cursor: pointer;
    }

    #yes {
      background: #ff4d6d;
      color: white;
    }

    #no {
      background: #ddd;
      position: absolute;
      right: -60px;
    }

    #message {
      margin-top: 25px;
      font-size: 18px;
      color: #ff4d6d;
    }

    small {
      display: block;
      margin-top: 15px;
      color: #777;
    }
  </style>
</head>

<body>
  <div class="card">
    <h2>Hey Naveen 💕<br>Will you be my Valentine?</h2>

    <div class="buttons">
      <button id="yes" onclick="yesClick()">Yes</button>
      <button id="no" onmouseover="moveNo()">No</button>
    </div>

    <div id="message"></div>
    <small>"No" seems a bit shy 😈</small>
  </div>

  <script>
    function yesClick() {
      document.getElementById("message").innerHTML =
        "Yayyy 💖 I knew it 🥰";
    }

    function moveNo() {
      const noBtn = document.getElementById("no");
      const x = Math.random() * 200 - 100;
      const y = Math.random() * 200 - 100;
      noBtn.style.transform = `translate(${x}px, ${y}px)`;
    }
  </script>
</body>
</html>
