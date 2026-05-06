<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>History Memory Game - 2 Stages</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Crimson+Pro:wght@400;600&display=swap" rel="stylesheet">
<style>
  :root { --cream: #f5f0e8; --parchment: #e8dcc8; --ink: #1a1208; --amber: #c8860a; --rust: #8b3a0f; }
  body { background: var(--cream); font-family: 'Crimson Pro', serif; text-align: center; padding: 10px; }
  .stage-indicator { font-weight: bold; font-size: 1.2rem; color: var(--rust); margin-bottom: 10px; border: 2px solid var(--rust); display: inline-block; padding: 5px 20px; border-radius: 20px; }
  .stats { display: flex; justify-content: center; gap: 30px; margin: 15px; }
  #timer { font-size: 1.5rem; color: #d9534f; font-weight: bold; }
  
  /* Dice Distraction Style */
  #dice-container { display: none; margin: 10px; font-size: 3rem; animation: shake 0.5s infinite; }
  @keyframes shake { 0% { transform: rotate(0deg); } 25% { transform: rotate(5deg); } 75% { transform: rotate(-5deg); } 100% { transform: rotate(0deg); } }

  .card-area { perspective: 1000px; width: min(450px, 95%); height: 250px; margin: 20px auto; cursor: pointer; }
  .card { width: 100%; height: 100%; position: relative; transform-style: preserve-3d; transition: transform 0.6s; }
  .card.flipped { transform: rotateY(180deg); }
  .face { position: absolute; inset: 0; border-radius: 15px; backface-visibility: hidden; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 20px; box-shadow: 0 5px 15px rgba(0,0,0,0.1); border: 2px solid var(--amber); }
  .face-front { background: var(--parchment); }
  .face-back { background: var(--ink); color: var(--cream); transform: rotateY(180deg); }
  
  button { padding: 12px 30px; border-radius: 25px; border: none; background: var(--amber); color: white; cursor: pointer; font-family: 'Playfair Display'; margin: 5px; }
  .hidden { display: none !important; }
</style>
</head>
<body>

<div id="game-container">
  <div class="stage-indicator" id="stage-text">STAGE 1: FOCUS MODE</div>
  
  <div class="stats">
    <div id="timer">15s</div>
    <div>Score: <span id="score">0</span></div>
  </div>

  <!-- Distraction Element (Dice) -->
  <div id="dice-container">🎲 <span id="dice-val">1</span></div>

  <div class="card-area" onclick="flipCard()">
    <div class="card" id="card">
      <div class="face face-front">
        <p id="q-text" style="font-weight:600;"></p>
        <small style="margin-top:10px; opacity:0.6;">Tap to see Answer</small>
      </div>
      <div class="face face-back">
        <p id="a-text"></p>
      </div>
    </div>
  </div>

  <button id="next-btn" onclick="nextAction()">Next</button>
</div>

<script>
const questions = [
  {q: "अशोक के धम्म की परिभाषा कहाँ से ली गई है?", a: "राहुलोवादसुत"},
  {q: "फाह्यान किसके काल में आया था?", a: "चंद्रगुप्त द्वितीय[cite: 1]"},
  {q: "UP का प्रमुख सिंधु स्थल?", a: "हुलास[cite: 1]"},
  {q: "प्रथम बौद्ध संगीति कहाँ हुई?", a: "राजगृह[cite: 1]"},
  {q: "अशोक ने धम्ममहामात्र कब नियुक्त किए?", a: "14वें वर्ष में[cite: 1]"}
];

let currentIdx = 0;
let score = 0;
let stage = 1;
let timeLeft = 15;
let timerInterval;
let diceInterval;

function startTimer() {
  clearInterval(timerInterval);
  timeLeft = 15;
  document.getElementById('timer').innerText = timeLeft + "s";
  timerInterval = setInterval(() => {
    timeLeft--;
    document.getElementById('timer').innerText = timeLeft + "s";
    if(timeLeft <= 0) {
      clearInterval(timerInterval);
      alert("Time Up!");
      nextAction();
    }
  }, 1000);
}

function startDistraction() {
  document.getElementById('dice-container').style.display = 'block';
  diceInterval = setInterval(() => {
    document.getElementById('dice-val').innerText = Math.floor(Math.random() * 6) + 1;
  }, 600);
}

function loadCard() {
  document.getElementById('card').classList.remove('flipped');
  document.getElementById('q-text').innerText = questions[currentIdx].q;
  document.getElementById('a-text').innerHTML = questions[currentIdx].a;
  startTimer();
}

function flipCard() {
  document.getElementById('card').classList.toggle('flipped');
}

function nextAction() {
  if (currentIdx < questions.length - 1) {
    currentIdx++;
    score += 10;
    document.getElementById('score').innerText = score;
    loadCard();
  } else if (stage === 1) {
    stage = 2;
    currentIdx = 0;
    alert("STAGE 1 CLEAR! Ab shuru hoga DISTRACTION MODE.");
    document.getElementById('stage-text').innerText = "STAGE 2: DISTRACTION MODE";
    startDistraction();
    loadCard();
  } else {
    clearInterval(timerInterval);
    clearInterval(diceInterval);
    alert("EXPERT LEVEL COMPLETE! Final Score: " + (score + 10));
  }
}

loadCard();
</script>
</body>
</html>
