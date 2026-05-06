<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>History Focus Master - 2 Stages</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Crimson+Pro:wght@400;600&display=swap" rel="stylesheet">
<style>
  :root { --cream: #f5f0e8; --parchment: #e8dcc8; --ink: #1a1208; --amber: #c8860a; --rust: #8b3a0f; }
  body { background: var(--cream); font-family: 'Crimson Pro', serif; text-align: center; padding: 10px; margin: 0; }
  .stage-indicator { font-weight: bold; font-size: 1.1rem; color: var(--rust); margin-top: 10px; border: 2px solid var(--rust); display: inline-block; padding: 5px 15px; border-radius: 20px; }
  .stats { display: flex; justify-content: center; gap: 30px; margin: 10px; font-weight: bold; }
  #timer { font-size: 1.4rem; color: #d9534f; }
  
  /* Distraction Box Style */
  #distraction-box { 
    display: none; background: white; border: 3px solid var(--rust); 
    width: 80px; height: 80px; margin: 10px auto; line-height: 80px; 
    font-size: 3rem; font-weight: bold; border-radius: 10px; color: var(--ink);
  }
  .warning-text { color: var(--rust); font-size: 0.9rem; font-weight: bold; margin-bottom: 5px; }

  .card-area { perspective: 1000px; width: min(450px, 95%); height: 220px; margin: 15px auto; cursor: pointer; }
  .card { width: 100%; height: 100%; position: relative; transform-style: preserve-3d; transition: transform 0.6s; }
  .card.flipped { transform: rotateY(180deg); }
  .face { position: absolute; inset: 0; border-radius: 15px; backface-visibility: hidden; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 20px; box-shadow: 0 5px 15px rgba(0,0,0,0.1); border: 2px solid var(--amber); }
  .face-front { background: var(--parchment); }
  .face-back { background: var(--ink); color: var(--cream); transform: rotateY(180deg); }
  
  button { padding: 10px 25px; border-radius: 25px; border: none; background: var(--amber); color: white; cursor: pointer; font-family: 'Playfair Display'; margin: 5px; }
</style>
</head>
<body>

<div id="game-container">
  <div class="stage-indicator" id="stage-text">STAGE 1: FOCUS MODE</div>
  
  <div class="stats">
    <div id="timer">15s</div>
    <div>Score: <span id="score">0</span></div>
  </div>

  <!-- Distraction Element (Random Numbers) -->
  <div id="distraction-ui" style="display:none;">
    <p class="warning-text">COUNT: How many times does "6" appear?</p>
    <div id="distraction-box">1</div>
  </div>

  <div class="card-area" onclick="flipCard()">
    <div class="card" id="card">
      <div class="face face-front">
        <p id="q-text" style="font-weight:600; font-size: 1.1rem;"></p>
        <small style="margin-top:10px; opacity:0.6;">Tap to reveal Answer</small>
      </div>
      <div class="face face-back">
        <p id="a-text" style="font-size: 1rem;"></p>
      </div>
    </div>
  </div>

  <button id="next-btn" onclick="nextAction()">Next Question</button>
</div>

<script>
const questions = [
  {q: "अशोक के धम्म की परिभाषा कहाँ से ली गई है?", a: "राहुलोवादसुत"},
  {q: "फाह्यान किसके काल में आया था?", a: "चंद्रगुप्त द्वितीय"},
  {q: "UP का प्रमुख सिंधु स्थल?", a: "हुलास"},
  {q: "प्रथम बौद्ध संगीति कहाँ हुई?", a: "राजगृह[cite: 1]"},
  {q: "अशोक ने धम्ममहामात्र कब नियुक्त किए?", a: "14वें वर्ष में[cite: 1]"}
];

let currentIdx = 0;
let score = 0;
let stage = 1;
let timeLeft = 15;
let timerInterval;
let distractionInterval;
let countOfSix = 0;
let actualSixCount = 0;

function startTimer() {
  clearInterval(timerInterval);
  timeLeft = 15;
  document.getElementById('timer').innerText = timeLeft + "s";
  timerInterval = setInterval(() => {
    timeLeft--;
    document.getElementById('timer').innerText = timeLeft + "s";
    if(timeLeft <= 0) {
      clearInterval(timerInterval);
      nextAction();
    }
  }, 1000);
}

function startDistraction() {
  document.getElementById('distraction-ui').style.display = 'block';
  document.getElementById('distraction-box').style.display = 'block';
  distractionInterval = setInterval(() => {
    let rand = Math.floor(Math.random() * 6) + 1;
    document.getElementById('distraction-box').innerText = rand;
    if(rand === 6) actualSixCount++; // Counting 6s automatically
  }, 800);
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
    alert("STAGE 1 CLEAR! Ab Stage 2 mein Random Numbers aayenge. Dhyan rakhein ki '6' kitni baar dikha!");
    document.getElementById('stage-text').innerText = "STAGE 2: RETRIEVAL + COUNTING";
    startDistraction();
    loadCard();
  } else {
    clearInterval(timerInterval);
    clearInterval(distractionInterval);
    let userCount = prompt("Game Over! Quiz complete. Ab bataiye, Stage 2 mein total kitni baar '6' aaya tha?");
    if(parseInt(userCount) === actualSixCount) {
      alert("AMAZING! Sahi jawab. Aapka focus kamaal ka hai. Score: " + (score + 50));
    } else {
      alert("Oops! '6' total " + actualSixCount + " baar aaya tha. Hard luck! Final Score: " + score);
    }
  }
}

loadCard();
</script>
</body>
</html>
