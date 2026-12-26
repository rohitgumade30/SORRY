<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>I'm Sorry Vaishu ❤️</title>
  <style>
    @import url('https://googleapis.com');

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }

    body {
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 100%);
      overflow: hidden;
      padding: 20px;
    }

    .card {
      background: #ffffff;
      padding: 40px 30px;
      border-radius: 24px;
      box-shadow: 0 15px 35px rgba(255, 77, 109, 0.2);
      text-align: center;
      max-width: 420px;
      width: 100%;
      position: relative;
      transition: transform 0.3s ease;
    }

    .heart {
      font-size: 60px;
      animation: beat 1s infinite alternate;
      display: inline-block;
      margin-bottom: 15px;
    }

    @keyframes beat {
      to {
        transform: scale(1.2);
      }
    }

    h1 {
      color: #ff4d6d;
      font-size: 28px;
      margin-bottom: 12px;
    }

    p {
      color: #555;
      font-size: 16px;
      line-height: 1.6;
      margin-bottom: 25px;
    }

    .highlight {
      color: #ff4d6d;
      font-weight: 600;
    }

    .buttons {
      display: flex;
      justify-content: center;
      gap: 15px;
      margin-top: 10px;
    }

    button {
      padding: 12px 24px;
      font-size: 16px;
      font-weight: 600;
      border: none;
      border-radius: 50px;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    #yesBtn {
      background-color: #ff4d6d;
      color: white;
      box-shadow: 0 5px 15px rgba(255, 77, 109, 0.4);
    }

    #yesBtn:hover {
      background-color: #e03a58;
      transform: scale(1.05);
    }

    #noBtn {
      background-color: #f1f1f1;
      color: #555;
    }

    .hidden {
      display: none;
    }

    .success-msg h2 {
      color: #ff4d6d;
      font-size: 26px;
      margin-bottom: 10px;
    }
  </style>
</head>
<body>

  <div class="card" id="mainCard">
    <div id="questionSection">
      <div class="heart">🥺❤️</div>
      <h1>I'm Sorry, Vaishu</h1>
      <p>
        I hate it when you're upset with me. I messed up, and I'm truly sorry. 
        You mean the world to me, and <span class="highlight">I love you so much, Vaishu!</span> 
        <br><br>Will you forgive me?
      </p>
      <div class="buttons">
        <button id="yesBtn" onclick="forgiveMe()">Yes, I forgive you ❤️</button>
        <button id="noBtn" onmouseover="moveButton()" onclick="moveButton()">No 😤</button>
      </div>
    </div>

    <div id="successSection" class="hidden success-msg">
      <div class="heart">🥰💖</div>
      <h1>Yay! Thank you, Vaishu!</h1>
      <p>
        I promise to make it up to you and always keep that pretty smile on your face. 
        <br><br><span class="highlight">Love you forever! ❤️</span>
      </p>
    </div>
  </div>

  <script>
    function forgiveMe() {
      document.getElementById('questionSection').classList.add('hidden');
      document.getElementById('successSection').classList.remove('hidden');
    }

    function moveButton() {
      const noBtn = document.getElementById('noBtn');
      const x = Math.random() * (window.innerWidth - noBtn.offsetWidth - 40);
      const y = Math.random() * (window.innerHeight - noBtn.offsetHeight - 40);
      
      noBtn.style.position = 'fixed';
      noBtn.style.left = `${Math.max(20, x)}px`;
      noBtn.style.top = `${Math.max(20, y)}px`;
    }
  </script>

</body>
</html>
