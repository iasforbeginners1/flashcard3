<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>History Focus Master - Final Fix</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Crimson+Pro:wght@400;600&display=swap" rel="stylesheet">
<style>
  :root { --cream: #f5f0e8; --parchment: #e8dcc8; --ink: #1a1208; --amber: #c8860a; --rust: #8b3a0f; }
  body { background: var(--cream); font-family: 'Crimson Pro', serif; text-align: center; padding: 10px; margin: 0; overflow-x: hidden; }
  
  /* Overlays */
  #overlay { position: fixed; inset: 0; background: rgba(26,18,8,0.98); z-index: 1000; display: flex; flex-direction: column; align-items: center; justify-content: center; color: var(--cream); padding: 20px; }
  #overlay input { padding: 15px; font-size: 1.2rem; border-radius: 8px; border: none; margin: 20px; width: 80%; max-width: 300px; text-align: center; }
  
  .stage-indicator { font-weight: bold; font-size: 1rem; color: var(--rust); margin-top: 10px; border: 2px solid var(--rust); display: inline-block; padding: 5px 15px; border-radius: 20px; text-transform: uppercase; }
  .stats { display: flex; justify-content: center; gap: 25px; margin: 15px; font-weight: bold; }
  #timer { font-size: 1.5rem; color: #d9534f; min-width: 80px; }
  
  /* Distraction Box */
  #distraction-ui { display:none; background: white; border: 4px solid var(--rust); width: 90px; height: 90px; margin: 10px auto; line-height: 90px; font-size: 3.5rem; font-weight: bold; border-radius: 15px; color: var(--ink); box-shadow: 0 0 20px rgba(139,58,15,0.3); }

  /* Flashcard */
  .card-area { perspective: 1000px; width: min(450px, 95%); height: 250px; margin: 20px auto; cursor: pointer; }
  .card { width: 100%; height: 100%; position: relative; transform-style: preserve-3d; transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1); }
  .card.flipped { transform: rotateY(180deg); }
  .face { position: absolute; inset: 0; border-radius: 20px; backface-visibility: hidden; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 25px; box-shadow: 0 10px 30px rgba(0,0,0,0.15); border: 2px solid var(--amber); }
  .face-front { background: var(--parchment); }
  .face-back { background: var(--ink); color: var(--cream); transform: rotateY(180deg); }
  
  button { padding: 14px 35px; border-radius: 30px; border: none; background: var(--amber); color: white; cursor: pointer; font-family: 'Playfair Display'; margin: 10px; font-size: 1.1rem; transition: 0.3s; box-shadow: 0 4px 10px rgba(0,0,0,0.2); }
  button:hover { background: var(--rust); transform: translateY(-2px); }
  .hidden { display: none !important; }
</style>
</head>
<body>

<!-- Start & Instruction Overlay -->
<div id="overlay">
  <div id="name-section">
    <h1 style="font-family: 'Playfair Display'; color: var(--gold);">HISTORY FOCUS MASTER</h1>
    <p>अपना नाम दर्ज करें</p>
    <input type="text" id="player-name" placeholder="आपका नाम..." maxlength="15">
    <br>
    <button onclick="initGame()">GAME शुरू करें</button>
  </div>
  
  <div id="instruction-section" class="hidden">
    <h2 style="color: var(--gold); font-family: 'Playfair Display';">STAGE 2 के लिए तैयार?</h2>
    <p style="font-size: 1.2rem;">ध्यान रहे: आपको गिनना है कि <br><strong style="font-size: 1.5rem; color: #fff;">'6' कितनी बार आया!</strong></p>
    <h1 id="countdown" style="font-size: 5rem; margin: 10px;">3</h1>
  </div>
</div>

<div id="game-ui" class="hidden">
  <div class="stage-indicator" id="stage-text">STAGE 1: FOCUS MODE</div>
  <div id="leader-info" style="margin-top: 10px; font-size: 0.9rem; color: var(--amber);"></div>
  
  <div class="stats">
    <div id="timer">15s</div>
    <div>SCORE: <span id="score-val">0</span></div>
  </div>

  <div id="distraction-ui">1</div>

  <div class="card-area" onclick="flipCard()">
    <div id="card-element" class="card">
      <div class="face face-front">
        <p id="q-text" style="font-weight:600; font-size: 1.2rem; line-height: 1.4;"></p>
        <p style="margin-top:20px; font-size: 0.8rem; opacity: 0.6; font-style: italic;">Tap to reveal answer</p>
      </div>
      <div class="face face-back">
        <p id="a-text" style="font-size: 1.1rem; line-height: 1.5;"></p>
      </div>
    </div>
  </div>

  <button id="main-action-btn" onclick="handleNext()">NEXT QUESTION</button>
</div>

<script>
const quizData = [
  {q: "अशोक के धम्म की परिभाषा कहाँ से ली गई है?", a: "<strong>राहुलोवादसुत</strong> (Rahulovadasutta)"},
  {q: "सिन्धु घाटी सभ्यता का 'हुलास' स्थल कहाँ है?", a: "<strong>उत्तर प्रदेश</strong> (UP)"},
  {q: "प्रथम बौद्ध संगीiti कहाँ हुई थी?", a: "<strong>राजगृह</strong> (Rajgriha)"}
];

let state = {
  playerName: "",
  currentStep: 0,
  score: 0,
  stage: 1,
  timeLeft: 15,
  sixCounter: 0,
  startTime: null
};

let intervals = { timer: null, distraction: null };

// Load Leaderboard from LocalStorage
const getLeader = () => ({
  name: localStorage.getItem("leaderName") || "None",
  score: parseInt(localStorage.getItem("highScore")) || 0
});

function initGame() {
  state.playerName = document.getElementById('player-name').value.trim();
  if(!state.playerName) return alert("कृपया अपना नाम लिखें!");
  
  document.getElementById('name-section').classList.add('hidden');
  document.getElementById('overlay').classList.add('hidden');
  document.getElementById('game-ui').classList.remove('hidden');
  
  const leader = getLeader();
  document.getElementById('leader-info').innerText = `CURRENT LEADER: ${leader.name} (${leader.score})`;
  
  loadNextCard();
}

function startTimer() {
  clearInterval(intervals.timer);
  state.timeLeft = 15;
  document.getElementById('timer').innerText = state.timeLeft + "s";
  
  intervals.timer = setInterval(() => {
    state.timeLeft--;
    document.getElementById('timer').innerText = state.timeLeft + "s";
    if(state.timeLeft <= 0) {
      clearInterval(intervals.timer);
      handleNext();
    }
  }, 1000);
}

function loadNextCard() {
  const card = document.getElementById('card-element');
  card.classList.remove('flipped');
  
  document.getElementById('q-text').innerText = quizData[state.currentStep].q;
  document.getElementById('a-text').innerHTML = quizData[state.currentStep].a;
  
  startTimer();
}

function flipCard() {
  document.getElementById('card-element').classList.toggle('flipped');
}

function handleNext() {
  clearInterval(intervals.timer);
  
  if (state.currentStep < quizData.length - 1) {
    // Move to next question in current stage
    state.currentStep++;
    state.score += 10;
    document.getElementById('score-val').innerText = state.score;
    loadNextCard();
  } else {
    // Current Stage Finished
    state.score += 10;
    document.getElementById('score-val').innerText = state.score;
    
    if (state.stage === 1) {
      triggerStage2Transition();
    } else {
      endGame();
    }
  }
}

function triggerStage2Transition() {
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
      startStage2();
    }
  }, 1000);
}

function startStage2() {
  state.stage = 2;
  state.currentStep = 0;
  state.startTime = Date.now();
  state.sixCounter = 0;
  
  document.getElementById('stage-text').innerText = "STAGE 2: DISTRACTION MODE";
  document.getElementById('distraction-ui').style.display = 'block';
  
  // Start Distraction Generator
  intervals.distraction = setInterval(() => {
    const num = Math.floor(Math.random() * 6) + 1;
    document.getElementById('distraction-ui').innerText = num;
    if(num === 6) state.sixCounter++;
  }, 850);
  
  loadNextCard();
}

function endGame() {
  clearInterval(intervals.timer);
  clearInterval(intervals.distraction);
  
  const timeTaken = Math.floor((Date.now() - state.startTime) / 1000);
  const userGuess = prompt(`खत्म! स्टेज 2 में '6' कितनी बार आया? \n(आपने ${timeTaken} सेकेंड्स लिए)`);
  
  let finalBonus = 0;
  if (parseInt(userGuess) === state.sixCounter) {
    finalBonus = 50 + Math.max(0, 60 - timeTaken);
    alert(`कमाल है! सही गिनती। बोनस पॉइंट्स: ${finalBonus}`);
  } else {
    alert(`ओह! '6' कुल ${state.sixCounter} बार आया था। कोई बोनस नहीं।`);
  }
  
  state.score += finalBonus;
  
  // Leaderboard Check[cite: 1]
  const currentLeader = getLeader();
  if (state.score > currentLeader.score) {
    localStorage.setItem("highScore", state.score);
    localStorage.setItem("leaderName", state.playerName);
    alert(`बधाई हो ${state.playerName}! आप नए LEADER हैं! स्कोर: ${state.score}`);
  } else {
    alert(`आपका स्कोर: ${state.score}. लीडर अभी भी ${currentLeader.name} है।`);
  }
  
  location.reload();
}
</script>
</body>
</html>
