![IMG_20250910_220927](https://github.com/user-attachments/assets/6408320d-5d17-401e-8cc5-6ce2f580c0b8)
<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Rock Paper Scissors</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #0b1220;
      --accent: #06b6d4;
      --muted: #94a3b8;
      --win: #16a34a;
      --lose: #dc2626;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: "Segoe UI", Roboto, "Noto Sans", Arial;
      background: linear-gradient(180deg, #071029 0%, #09111a 100%);
      color: #e6eef6;
      padding: 24px;
    }
    .container {
      width: 100%;
      max-width: 720px;
      background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      border: 1px solid rgba(255,255,255,0.04);
      border-radius: 12px;
      padding: 20px;
      box-shadow: 0 10px 30px rgba(2,6,23,0.6);
    }
    h1 { margin: 0 0 12px 0; font-size: 1.6rem; color: var(--accent); }
    .choices { display:flex; gap:12px; margin: 18px 0; }
    .choice {
      flex:1;
      background: rgba(255,255,255,0.02);
      border: 1px solid rgba(255,255,255,0.03);
      padding: 18px;
      border-radius: 10px;
      text-align:center;
      cursor:pointer;
      user-select:none;
      transition: transform .12s ease, box-shadow .12s ease;
    }
    .choice:hover { transform: translateY(-6px); box-shadow: 0 12px 24px rgba(2,6,23,0.6); }
    .choice.disabled { opacity: 0.45; pointer-events: none; transform: none; box-shadow: none; }
    .choice .emoji { font-size: 34px; display:block; margin-bottom:8px; }
    .info { display:flex; gap:12px; align-items:center; justify-content:space-between; margin-top:8px; }
    .panel {
      background: rgba(255,255,255,0.015);
      padding: 12px 14px;
      border-radius: 8px;
      border: 1px solid rgba(255,255,255,0.02);
      min-width: 46%;
      text-align:center;
    }
    .result {
      margin-top:16px;
      padding: 14px;
      border-radius: 10px;
      font-weight:600;
      text-align:center;
      font-size:1.05rem;
    }
    .result.draw { color: var(--muted); background: rgba(148,163,184,0.06); }
    .result.win  { color: var(--win);  background: rgba(22,163,74,0.06); border: 1px solid rgba(22,163,74,0.12); }
    .result.lose { color: var(--lose); background: rgba(220,38,38,0.06); border: 1px solid rgba(220,38,38,0.12); }
    .actions { display:flex; gap:8px; justify-content:center; margin-top:14px; }
    button {
      background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      border: 1px solid rgba(255,255,255,0.04);
      color: inherit;
      padding: 10px 14px;
      border-radius: 8px;
      cursor: pointer;
      font-weight:600;
    }
    button.secondary { opacity: 0.9; }
    .scoreboard { display:flex; gap:8px; align-items:center; justify-content:center; margin-top:12px; }
    .score {
      padding:8px 12px;
      border-radius:8px;
      background: rgba(255,255,255,0.01);
      border: 1px solid rgba(255,255,255,0.02);
      text-align:center;
      min-width:100px;
    }
    footer { margin-top:14px; text-align:center; color:var(--muted); font-size:0.9rem; }
    @media (max-width:520px){
      .choices{flex-direction:column}
      .info { flex-direction:column }
    }
  </style>
</head>
<body>
  <div class="container" role="application" aria-label="Rock Paper Scissors Game">
    <h1>Rock · Paper · Scissors</h1>

    <div class="choices" id="choices">
      <div class="choice" data-val="1" tabindex="0" title="Rock (1)">
        <span class="emoji">✊</span>
        <div>Rock</div>
      </div>
      <div class="choice" data-val="2" tabindex="0" title="Paper (2)">
        <span class="emoji">✋</span>
        <div>Paper</div>
      </div>
      <div class="choice" data-val="3" tabindex="0" title="Scissors (3)">
        <span class="emoji">✌️</span>
        <div>Scissors</div>
      </div>
    </div>

    <div class="info" aria-hidden="false">
      <div class="panel" id="playerPanel">
        <div style="font-size:0.85rem;color:var(--muted)">Your Choice</div>
        <div id="playerChoice">—</div>
      </div>
      <div class="panel" id="compPanel">
        <div style="font-size:0.85rem;color:var(--muted)">Computer</div>
        <div id="computerChoice">—</div>
      </div>
    </div>

    <div id="resultBox" class="result draw" aria-live="polite">Choose one to start</div>

    <div class="actions">
      <button id="resetBtn" class="secondary">Reset Score</button>
      <button id="playAgainBtn">Play Again</button>
    </div>

    <div class="scoreboard">
      <div class="score">You: <span id="scoreYou">0</span></div>
      <div class="score">Computer: <span id="scoreComp">0</span></div>
      <div class="score">Draws: <span id="scoreDraw">0</span></div>
    </div>

    <footer>Tip: Keyboard — press 1 (Rock), 2 (Paper), 3 (Scissors)</footer>
  </div>

  <script>
    // mapping: 1 => Rock, 2 => Paper, 3 => Scissors
    const names = {1: "Rock ✊", 2: "Paper ✋", 3: "Scissors ✌️"};
    const choicesEl = document.getElementById('choices');
    const playerChoiceEl = document.getElementById('playerChoice');
    const computerChoiceEl = document.getElementById('computerChoice');
    const resultBox = document.getElementById('resultBox');
    const playAgainBtn = document.getElementById('playAgainBtn');
    const resetBtn = document.getElementById('resetBtn');
    const scoreYou = document.getElementById('scoreYou');
    const scoreComp = document.getElementById('scoreComp');
    const scoreDraw = document.getElementById('scoreDraw');

    let disabled = false;
    let scores = {you:0, comp:0, draw:0};

    function randChoice() {
      // random between 1 and 3
      return Math.floor(Math.random()*3) + 1;
    }

    function decide(user, comp) {
      if (user === comp) return 'draw';
      // user wins cases:
      if ((user===1 && comp===3) || (user===2 && comp===1) || (user===3 && comp===2)) return 'win';
      return 'lose';
    }

    function setResultVisual(kind, text){
      resultBox.className = 'result ' + (kind === 'win' ? 'win' : (kind === 'lose' ? 'lose' : 'draw'));
      resultBox.textContent = text;
    }

    function disableChoices(flag){
      const els = choicesEl.querySelectorAll('.choice');
      els.forEach(e => {
        if (flag) e.classList.add('disabled'); else e.classList.remove('disabled');
      });
      disabled = flag;
    }

    function handleUserChoice(userVal){
      if (disabled) return;
      // set player choice UI
      playerChoiceEl.textContent = names[userVal];
      // computer
      const compVal = randChoice();
      computerChoiceEl.textContent = names[compVal];

      const outcome = decide(userVal, compVal);
      if (outcome === 'win') {
        scores.you += 1;
        setResultVisual('win', "Result: You Win!");
      } else if (outcome === 'lose') {
        scores.comp += 1;
        setResultVisual('lose', "Result: Computer Wins!");
      } else {
        scores.draw += 1;
        setResultVisual('draw', "Result: It's a Draw!");
      }
      // update scoreboard
      scoreYou.textContent = scores.you;
      scoreComp.textContent = scores.comp;
      scoreDraw.textContent = scores.draw;

      // disable until Play Again
      disableChoices(true);
    }

    // attach click handlers
    choicesEl.addEventListener('click', (e) => {
      const ch = e.target.closest('.choice');
      if (!ch) return;
      const val = Number(ch.getAttribute('data-val'));
      handleUserChoice(val);
    });

    // keyboard support: 1,2,3
    window.addEventListener('keydown', (e) => {
      if (['1','2','3'].includes(e.key)) {
        // if choices disabled, ignore
        if (disabled) return;
        handleUserChoice(Number(e.key));
      }
      if (e.key === 'r' || e.key === 'R') { // quick reset
        resetGame();
      }
      if (e.key === 'p' || e.key === 'P') { // quick play again
        playAgain();
      }
    });

    function playAgain(){
      // clear choices & enable
      playerChoiceEl.textContent = "—";
      computerChoiceEl.textContent = "—";
      setResultVisual('draw', "Choose one to play");
      disableChoices(false);
    }

    function resetGame(){
      scores = {you:0, comp:0, draw:0};
      scoreYou.textContent = 0;
      scoreComp.textContent = 0;
      scoreDraw.textContent = 0;
      playAgain();
    }

    playAgainBtn.addEventListener('click', playAgain);
    resetBtn.addEventListener('click', resetGame);

    // initialize
    playAgain();
  </script>
</body>
</html>
