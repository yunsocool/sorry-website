<!DOCTYPE html>
<html>
<head>
  <title>I'm Sorry</title>

  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      text-align: center;
      background: linear-gradient(to bottom, #ffd6e0, #fff);
      overflow: hidden;
    }

    h1 {
      margin-top: 60px;
      font-size: 40px;
      color: #ff4d6d;
    }

    p {
      color: #555;
    }

    .cats {
      margin-top: 40px;
    }

    .cat {
      font-size: 50px;
      margin: 10px;
      cursor: pointer;
      transition: transform 0.2s;
    }

    .cat:hover {
      transform: scale(1.3);
    }

    .message {
      display: none;
      margin-top: 40px;
      background: white;
      padding: 25px;
      border-radius: 20px;
      width: 300px;
      margin-left: auto;
      margin-right: auto;
      box-shadow: 0 10px 30px rgba(0,0,0,0.1);
      animation: fadeIn 1s ease;
    }

    @keyframes fadeIn {
      from {opacity: 0; transform: translateY(20px);}
      to {opacity: 1; transform: translateY(0);}
    }

    .heart {
      position: absolute;
      color: pink;
      font-size: 20px;
      animation: floatUp 3s linear forwards;
    }

    @keyframes floatUp {
      to {
        transform: translateY(-200px);
        opacity: 0;
      }
    }
  </style>

</head>

<body>

<h1>I'm Sorry 😔</h1>
<p>Click all the cats 🐱</p>

<div class="cats">
  <span class="cat" onclick="clickCat(this)">😺</span>
  <span class="cat" onclick="clickCat(this)">😻</span>
  <span class="cat" onclick="clickCat(this)">😸</span>
  <span class="cat" onclick="clickCat(this)">😽</span>
  <span class="cat" onclick="clickCat(this)">🐱</span>
</div>

<div id="message" class="message">
  <h2>Im Really Sorry </h2>
  <p>I didn't mean to upset you</p>
  <p>I shouldn't have done that I am really sorry puu </p>
  <p>Please forgive me ❤️</p>
</div>

<script>
let count = 0;

function clickCat(el) {
  el.style.visibility = "hidden";
  count++;

  // create floating hearts
  for(let i = 0; i < 3; i++) {
    let heart = document.createElement("div");
    heart.innerHTML = "💖";
    heart.className = "heart";
    heart.style.left = Math.random() * window.innerWidth + "px";
    heart.style.top = window.innerHeight - 50 + "px";
    document.body.appendChild(heart);

    setTimeout(() => heart.remove(), 3000);
  }

  if (count === 5) {
    document.getElementById("message").style.display = "block";
  }
}
</script>

</body>
</html>
