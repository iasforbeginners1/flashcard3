<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>History Focus Master - Pro Edition</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Crimson+Pro:wght@400;600&display=swap" rel="stylesheet">
<style>
  :root { --cream: #f5f0e8; --parchment: #e8dcc8; --ink: #1a1208; --amber: #c8860a; --rust: #8b3a0f; }
  body { background: var(--cream); font-family: 'Crimson Pro', serif; text-align: center; padding: 10px; margin: 0; }
  
  #overlay { position: fixed; inset: 0; background: rgba(26,18,8,0.95); z-index: 100; display: flex; flex-direction: column; align-items: center; justify-content: center; color: var(--cream); padding: 20px; }
  #overlay input { padding: 12px; font-size: 1.1rem; border-radius: 8px; border: none; margin: 15px; width: 80%; max-width: 300px; }
  
  .stage-indicator { font-weight: bold; font-size: 1.1rem; color: var(--rust); margin-top: 10px; border: 2px solid var(--rust); display: inline-block; padding: 5px 15px; border-radius: 20px; }
  .stats { display: flex; justify-content: center; gap: 20px; margin: 10px; font-weight: bold; }
  #timer { font-size: 1.4rem; color: #d9534f; }
  
  #distraction-ui { display:none; background: white; border: 3px solid var(--rust); width: 80px; height: 80px; margin: 10px auto; line-height: 80px; font-size: 3rem; font-weight: bold; border-radius: 10px; color: var(--ink); }

  .card-area { perspective: 1000px; width: min(450px, 95%); height: 220px; margin: 15px auto; cursor: pointer; }
  .card { width: 100%; height: 100%; position: relative; transform-style: preserve-3d; transition: transform 0.6s; }
  .card.flipped { transform: rotateY(180deg); }
  .face { position: absolute; inset: 0; border-radius: 15px; backface-visibility: hidden; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 20px; box-shadow: 0 5px 15px rgba(0,0,0,0.1); border: 2px solid var(--amber); }
  .face-front { background: var(--parchment); }
  .face-back { background: var(--ink); color: var(--cream); transform: rotateY(180deg); }
  
  button { padding: 12px 30px; border-radius: 25px; border: none; background: var(--amber); color: white; cursor: pointer; font-family: 'Playfair Display'; margin: 5px; font-size: 1rem; }
  .hidden { display: none !important; }
</style>
</head>
<body>

<div id="overlay">
  <div id="name-section">
    <h2>स्वागत है! अपना नाम लिखें</h2>
    <input type="text" id="player-name" placeholder="आपका नाम यहाँ...">
    <br>
    <button onclick="startGame()">Game शुरू करें</button>
  </div>
  <div id="instruction-section" class="hidden">
    <h2 style="color: #d4a017;">Get Ready for STAGE 2!</h2>
    <p>अगले 3 सेकंड में distraction शुरू होगा।</p>
    <p>आपको "6" कितनी बार आया, याद रखना है!</p>
    <h1 id="countdown" style="font-size: 4rem;">3</h1>
  </div>
</div>

<div id="game-container">
  <div class="stage-indicator" id="stage-text">STAGE 1: FOCUS MODE</div>
  <div id="leader-text" style="color: #c8860a; font-weight: bold; margin-top: 5px;"></div>
  
  <div class="stats">
    <div id="timer">15s</div>
    <div>Score: <span id="score">0</span></div>
  </div>

  <div id="distraction-ui">1</div>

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
  {q: "सिन्धु घाटी सभ्यता का 'हुलास' स्थल कहाँ है?", a: "उत्तर प्रदेश"},
  {q: "प्रथम बौद्ध संगीति कहाँ हुई थी?", a: "राजगृह"}
];

let playerName = "";
let currentIdx = 0;
let score = 0;
let stage = 1;
let timeLeft = 15;
let timerInterval;
let distractionInterval;
let actualSixCount = 0;
let startTime;

let highScore = localStorage.getItem("highScore") || 0;
let leaderName = localStorage.getItem("leaderName") || "N/A";

function startGame() {
  playerName = document.getElementById('player-name').value;
  if(!playerName) return alert("कृपया नाम डालें");
  document.getElementById('name-section').classList.add('hidden');
  document.getElementById('overlay').classList.add('hidden');
  document.getElementById('leader-text').innerText = `Current Leader: ${leaderName} (${highScore})`;
  loadCard();
}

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
  distractionInterval = setInterval(() => {
    let rand = Math.floor(Math.random() * 6) + 1;
    document.getElementById('distraction-ui').innerText = rand;
    if(rand === 6) actualSixCount++;
  }, 800);
}

function loadCard() {
  document.getElementById('card').classList.remove('flipped');
  document.getElementById('q-text').innerText = questions[currentIdx].q;
  document.getElementById('a-text').innerHTML = questions[currentIdx].a;
  startTimer();
}

function flipCard() { document.getElementById('card').classList.toggle('flipped'); }

function nextAction() {
  if (currentIdx < questions.length - 1) {
    currentIdx++;
    score += 10;
    document.getElementById('score').innerText = score;
    loadCard();
  } else {
    if (stage === 1) {
      score += 10; // Last question of stage 1
      document.getElementById('score').innerText = score;
      prepareStage2();
    } else {
      finishGame();
    }
  }
}

function prepareStage2() {
  clearInterval(timerInterval);
  document.getElementById('overlay').classList.remove('hidden');
  document.getElementById('instruction-section').classList.remove('hidden');
  
  let count = 3;
  document.getElementById('countdown').innerText = count;
  let cd = setInterval(() => {
    count--;
    if(count > 0) {
      document.getElementById('countdown').innerText = count;
    } else {
      clearInterval(cd);
      document.getElementById('overlay').classList.add('hidden');
      document.getElementById('instruction-section').classList.add('hidden');
      
      stage = 2;
      currentIdx = 0;
      document.getElementById('stage-text').innerText = "STAGE 2: DISTRACTION MODE";
      startTime = Date.now();
      startDistraction();
      loadCard();
    }
  }, 1000);
}

function finishGame() {
  clearInterval(timerInterval);
  clearInterval(distractionInterval);
  let endTime = Date.now();
  let timeTaken = Math.floor((endTime - startTime) / 1000);
  
  let userCount = prompt(`Game Over! Stage 2 में '6' कितनी बार आया? (आपने ${timeTaken}s लिए)`);
  
  if(parseInt(userCount) === actualSixCount) {
    score += 50 + Math.max(0, (60 - timeTaken)); 
    alert(`Correct Count! Final Score: ${score}`);
  } else {
    alert(`Wrong Count! '6' total ${actualSixCount} baar aaya tha. Final Score: ${score}`);
  }

  if(score > highScore) {
    localStorage.setItem("highScore", score);
    localStorage.setItem("leaderName", playerName);
    alert(`New High Score! बधाई हो ${playerName}!`);
  }
  location.reload();
}
</script>
</body>
</html>
