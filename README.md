<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>StudyMind AI — Your Personal Learning Agent</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Syne:wght@400;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap');

  * { margin: 0; padding: 0; box-sizing: border-box; }

  :root {
    --bg: #0d0f14;
    --surface: #14171f;
    --surface2: #1c2030;
    --accent: #6ee7b7;
    --accent2: #818cf8;
    --accent3: #f472b6;
    --text: #e2e8f0;
    --muted: #64748b;
    --border: rgba(255,255,255,0.07);
  }

  body {
    background: var(--bg);
    font-family: 'DM Sans', sans-serif;
    color: var(--text);
    height: 100vh;
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }

  .bg-orbs { position: fixed; inset: 0; pointer-events: none; z-index: 0; }
  .orb {
    position: absolute; border-radius: 50%; filter: blur(80px); opacity: 0.12;
    animation: drift 8s ease-in-out infinite alternate;
  }
  .orb1 { width: 400px; height: 400px; background: var(--accent2); top: -100px; right: -100px; }
  .orb2 { width: 300px; height: 300px; background: var(--accent); bottom: 0; left: -80px; animation-delay: -3s; }
  .orb3 { width: 200px; height: 200px; background: var(--accent3); top: 50%; left: 40%; animation-delay: -5s; }

  @keyframes drift {
    from { transform: translate(0,0) scale(1); }
    to   { transform: translate(20px,30px) scale(1.08); }
  }

  /* ── Header ── */
  .header {
    position: relative; z-index: 10;
    padding: 14px 24px;
    border-bottom: 1px solid var(--border);
    display: flex; align-items: center; gap: 14px;
    background: rgba(13,15,20,0.85);
    backdrop-filter: blur(14px);
    flex-shrink: 0;
  }
  .logo {
    width: 38px; height: 38px;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    border-radius: 10px;
    display: flex; align-items: center; justify-content: center;
    font-size: 20px; flex-shrink: 0;
  }
  .header-text h1 {
    font-family: 'Syne', sans-serif; font-size: 17px; font-weight: 800;
    background: linear-gradient(90deg, var(--accent), var(--accent2));
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
  }
  .header-text p { font-size: 11px; color: var(--muted); margin-top: 1px; }

  .modes { margin-left: auto; display: flex; gap: 6px; }
  .mode-btn {
    padding: 5px 13px; border-radius: 20px; border: 1px solid var(--border);
    background: transparent; color: var(--muted);
    font-family: 'DM Sans', sans-serif; font-size: 11.5px; cursor: pointer;
    transition: all 0.2s;
  }
  .mode-btn.active { background: var(--accent2); color: #fff; border-color: var(--accent2); }
  .mode-btn:hover:not(.active) { border-color: var(--accent2); color: var(--accent2); }

  /* ── Chat ── */
  .main { position: relative; z-index: 5; flex: 1; display: flex; flex-direction: column; overflow: hidden; }

  .chat-area {
    flex: 1; overflow-y: auto; padding: 22px 22px 12px;
    display: flex; flex-direction: column; gap: 16px;
    scroll-behavior: smooth;
  }
  .chat-area::-webkit-scrollbar { width: 4px; }
  .chat-area::-webkit-scrollbar-thumb { background: var(--border); border-radius: 4px; }

  /* Welcome */
  .welcome {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 18px; padding: 22px;
    animation: fadeUp 0.5s ease;
  }
  .welcome h2 { font-family: 'Syne', sans-serif; font-size: 19px; font-weight: 800; margin-bottom: 8px; }
  .welcome p  { font-size: 13.5px; color: var(--muted); line-height: 1.65; }
  .quick-prompts { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 16px; }
  .qp {
    padding: 7px 14px; border-radius: 20px; border: 1px solid var(--border);
    background: var(--surface2); color: var(--text);
    font-size: 12px; cursor: pointer; font-family: 'DM Sans', sans-serif;
    transition: all 0.2s;
  }
  .qp:hover { border-color: var(--accent); color: var(--accent); transform: translateY(-1px); }

  /* Messages */
  .msg { display: flex; gap: 10px; animation: fadeUp 0.35s ease; }
  .msg.user { flex-direction: row-reverse; }

  .avatar {
    width: 32px; height: 32px; border-radius: 50%; flex-shrink: 0;
    display: flex; align-items: center; justify-content: center; font-size: 15px;
  }
  .avatar.ai   { background: linear-gradient(135deg, var(--accent), var(--accent2)); }
  .avatar.user-av { background: var(--surface2); border: 1px solid var(--border); }

  .bubble {
    max-width: 78%; padding: 12px 16px; border-radius: 16px;
    font-size: 13.5px; line-height: 1.7;
  }
  .bubble.ai   { background: var(--surface); border: 1px solid var(--border); border-top-left-radius: 4px; }
  .bubble.user { background: linear-gradient(135deg, var(--accent2), #6366f1); color: #fff; border-top-right-radius: 4px; }
  .bubble strong { color: var(--accent); }
  .bubble .sec { display: block; font-family: 'Syne', sans-serif; font-size: 11.5px; font-weight: 700;
                 color: var(--accent2); margin-bottom: 6px; text-transform: uppercase; letter-spacing: .5px; }

  /* Typing */
  .typing { display: flex; align-items: center; gap: 5px; padding: 6px 0; }
  .typing span { width: 7px; height: 7px; border-radius: 50%; background: var(--muted); animation: bounce 1.2s ease infinite; }
  .typing span:nth-child(2) { animation-delay: .2s; }
  .typing span:nth-child(3) { animation-delay: .4s; }
  @keyframes bounce { 0%,60%,100%{transform:translateY(0)} 30%{transform:translateY(-5px)} }

  /* Input */
  .input-bar {
    padding: 14px 22px 18px; border-top: 1px solid var(--border);
    background: rgba(13,15,20,0.9); backdrop-filter: blur(14px); flex-shrink: 0;
  }
  .input-wrap {
    display: flex; gap: 10px; align-items: flex-end;
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 14px; padding: 10px 12px; transition: border-color .2s;
  }
  .input-wrap:focus-within { border-color: var(--accent2); }
  textarea {
    flex: 1; background: transparent; border: none; outline: none;
    color: var(--text); font-family: 'DM Sans', sans-serif; font-size: 13.5px;
    resize: none; max-height: 110px; line-height: 1.55;
  }
  textarea::placeholder { color: var(--muted); }
  .send-btn {
    width: 36px; height: 36px; border-radius: 10px; flex-shrink: 0;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    border: none; cursor: pointer; display: flex; align-items: center; justify-content: center;
    transition: transform .15s, opacity .15s; color: #0d0f14;
  }
  .send-btn:hover  { transform: scale(1.07); }
  .send-btn:disabled { opacity: .4; cursor: default; transform: none; }

  /* Quiz */
  .quiz-card { background: var(--surface2); border: 1px solid var(--border); border-radius: 12px; padding: 14px; margin-top: 10px; }
  .quiz-opt {
    display: block; width: 100%; text-align: left; padding: 9px 13px;
    margin: 5px 0; border-radius: 8px; border: 1px solid var(--border);
    background: transparent; color: var(--text); font-family: 'DM Sans', sans-serif;
    font-size: 13px; cursor: pointer; transition: all .2s;
  }
  .quiz-opt:hover            { border-color: var(--accent2); background: rgba(129,140,248,.1); }
  .quiz-opt.correct          { border-color: var(--accent);  background: rgba(110,231,183,.1); color: var(--accent); }
  .quiz-opt.wrong            { border-color: var(--accent3); background: rgba(244,114,182,.1); color: var(--accent3); }

  /* API key banner */
  .api-banner {
    background: rgba(244,114,182,0.08); border: 1px solid rgba(244,114,182,0.25);
    border-radius: 12px; padding: 14px 18px; font-size: 12.5px; color: #fca5a5;
    line-height: 1.6; margin-bottom: 10px;
  }
  .api-banner a { color: var(--accent2); text-decoration: underline; cursor: pointer; }
  .api-key-input {
    display: flex; gap: 8px; margin-top: 10px;
  }
  .api-key-input input {
    flex: 1; background: var(--surface2); border: 1px solid var(--border);
    border-radius: 8px; padding: 8px 12px; color: var(--text);
    font-family: 'DM Sans', sans-serif; font-size: 12.5px; outline: none;
  }
  .api-key-input input:focus { border-color: var(--accent2); }
  .api-key-input button {
    padding: 8px 14px; border-radius: 8px; border: none;
    background: var(--accent2); color: #fff;
    font-family: 'DM Sans', sans-serif; font-size: 12px; cursor: pointer;
  }

  @keyframes fadeUp {
    from { opacity:0; transform:translateY(10px); }
    to   { opacity:1; transform:translateY(0); }
  }

  /* Responsive */
  @media (max-width: 600px) {
    .modes { gap: 4px; }
    .mode-btn { padding: 4px 9px; font-size: 10.5px; }
    .header-text p { display: none; }
    .bubble { max-width: 88%; }
  }
</style>
</head>
<body>

<div class="bg-orbs">
  <div class="orb orb1"></div>
  <div class="orb orb2"></div>
  <div class="orb orb3"></div>
</div>

<!-- Header -->
<div class="header">
  <div class="logo">📚</div>
  <div class="header-text">
    <h1>StudyMind AI</h1>
    <p>Your personal learning agent</p>
  </div>
  <div class="modes">
    <button class="mode-btn active" onclick="setMode('tutor',this)">Tutor</button>
    <button class="mode-btn" onclick="setMode('quiz',this)">Quiz</button>
    <button class="mode-btn" onclick="setMode('summary',this)">Summarize</button>
    <button class="mode-btn" onclick="setMode('explain',this)">ELI5</button>
  </div>
</div>

<!-- Main -->
<div class="main">
  <div class="chat-area" id="chatArea">

    <!-- API Key Banner -->
    <div class="api-banner" id="apiBanner">
      🔑 <strong>Setup needed:</strong> This app uses the Claude AI API. Enter your free Anthropic API key below to activate it.
      Get one at <a href="https://console.anthropic.com" target="_blank">console.anthropic.com</a> → it's free to start!
      <div class="api-key-input">
        <input type="password" id="apiKeyInput" placeholder="sk-ant-api03-..." />
        <button onclick="saveKey()">Activate ✓</button>
      </div>
    </div>

    <!-- Welcome -->
    <div class="welcome" id="welcomeCard">
      <h2>Hey! I'm your Study Agent 🎓</h2>
      <p>I can tutor you on any topic, quiz you, summarize content, or explain things simply. Pick a mode above or just ask anything below!</p>
      <div class="quick-prompts">
        <button class="qp" onclick="sendQuick('What is Prompt Engineering and why is it important?')">What is Prompt Engineering?</button>
        <button class="qp" onclick="sendQuick('Quiz me on Generative AI basics')">Quiz me on Gen AI</button>
        <button class="qp" onclick="sendQuick('Explain what a Large Language Model is in simple terms')">What is an LLM?</button>
        <button class="qp" onclick="sendQuick('Explain neural networks like I am 10 years old')">Explain neural nets simply</button>
        <button class="qp" onclick="sendQuick('What are the key differences between supervised and unsupervised learning?')">ML types explained</button>
      </div>
    </div>

  </div>

  <!-- Input -->
  <div class="input-bar">
    <div class="input-wrap">
      <textarea id="userInput" rows="1"
        placeholder="Ask me anything to study... 💡"
        onkeydown="handleKey(event)"
        oninput="autoResize(this)"></textarea>
      <button class="send-btn" id="sendBtn" onclick="sendMessage()">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
          <line x1="22" y1="2" x2="11" y2="13"/>
          <polygon points="22 2 15 22 11 13 2 9 22 2"/>
        </svg>
      </button>
    </div>
  </div>
</div>

<script>
  // ── State ──
  let currentMode = 'tutor';
  let isLoading   = false;
  let apiKey       = localStorage.getItem('studymind_api_key') || '';

  const modePrompts = {
    tutor:   "You are an expert, friendly tutor. Explain topics clearly with real examples. Use **bold** for key terms. Structure your answers well. Keep it engaging and educational. Don't be too long — be concise but thorough.",
    quiz:    "You are a quiz master. When given a topic, generate ONE multiple-choice question with exactly 4 options. Format STRICTLY as:\nQUESTION: [question]\nA) [option]\nB) [option]\nC) [option]\nD) [option]\nANSWER: [letter only]\nEXPLANATION: [one sentence]. Nothing else.",
    summary: "You are a summarization expert. Give a crisp TL;DR in one sentence, then list 4–6 bullet-point key takeaways. Be concise. Use **bold** for the most important words.",
    explain: "You are brilliant at explaining hard things simply. Explain everything like talking to a curious 10-year-old. Use fun analogies, everyday comparisons, and emojis. Zero jargon!"
  };

  const placeholders = {
    tutor:   "Ask me anything to study... 💡",
    quiz:    "Type a topic to be quizzed on (e.g. 'Python basics')...",
    summary: "Paste text or a topic to summarize...",
    explain: "What should I explain simply? 🎈"
  };

  // ── Init ──
  if (apiKey) {
    document.getElementById('apiBanner').style.display = 'none';
  }

  // ── API Key ──
  function saveKey() {
    const val = document.getElementById('apiKeyInput').value.trim();
    if (!val.startsWith('sk-')) { alert('That doesn\'t look like a valid key. It should start with sk-ant-...'); return; }
    apiKey = val;
    localStorage.setItem('studymind_api_key', apiKey);
    document.getElementById('apiBanner').style.display = 'none';
    addMessage('ai', '✅ API key saved! You\'re all set. Ask me anything or pick a mode above 🚀');
  }

  // ── Mode ──
  function setMode(mode, btn) {
    currentMode = mode;
    document.querySelectorAll('.mode-btn').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    document.getElementById('userInput').placeholder = placeholders[mode];
  }

  // ── Helpers ──
  function autoResize(el) {
    el.style.height = 'auto';
    el.style.height = Math.min(el.scrollHeight, 110) + 'px';
  }

  function handleKey(e) {
    if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); sendMessage(); }
  }

  function scrollBottom() {
    const a = document.getElementById('chatArea');
    a.scrollTop = a.scrollHeight;
  }

  function addMessage(role, content, quizData) {
    const area = document.getElementById('chatArea');
    const div  = document.createElement('div');
    div.className = `msg ${role}`;
    const avatarHtml = role === 'ai'
      ? `<div class="avatar ai">🤖</div>`
      : `<div class="avatar user-av">🧑</div>`;
    div.innerHTML = `${avatarHtml}<div class="bubble ${role === 'ai' ? 'ai' : 'user'}">${formatText(content)}</div>`;
    area.appendChild(div);
    if (quizData) attachQuizOptions(div.querySelector('.bubble'), quizData);
    scrollBottom();
    return div;
  }

  function formatText(text) {
    return text
      .replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>')
      .replace(/^#{1,3} (.+)$/gm, '<span class="sec">$1</span>')
      .replace(/\n/g, '<br>');
  }

  function showTyping() {
    const area = document.getElementById('chatArea');
    const div  = document.createElement('div');
    div.className = 'msg ai'; div.id = 'typingDot';
    div.innerHTML = `<div class="avatar ai">🤖</div><div class="bubble ai"><div class="typing"><span></span><span></span><span></span></div></div>`;
    area.appendChild(div);
    scrollBottom();
  }

  function removeTyping() {
    const t = document.getElementById('typingDot');
    if (t) t.remove();
  }

  // ── Quiz parser ──
  function parseQuiz(text) {
    const q = text.match(/QUESTION:\s*(.+)/);
    const a = text.match(/A\)\s*(.+)/);
    const b = text.match(/B\)\s*(.+)/);
    const c = text.match(/C\)\s*(.+)/);
    const d = text.match(/D\)\s*(.+)/);
    const ans = text.match(/ANSWER:\s*([ABCD])/);
    const exp = text.match(/EXPLANATION:\s*(.+)/s);
    if (q && ans) return { question: q[1], options: { A: a?.[1], B: b?.[1], C: c?.[1], D: d?.[1] }, answer: ans[1], explanation: exp?.[1]?.trim() };
    return null;
  }

  function attachQuizOptions(bubble, quiz) {
    const card = document.createElement('div');
    card.className = 'quiz-card';
    ['A','B','C','D'].forEach(letter => {
      if (!quiz.options[letter]) return;
      const btn = document.createElement('button');
      btn.className = 'quiz-opt';
      btn.textContent = `${letter}) ${quiz.options[letter]}`;
      btn.onclick = function() {
        card.querySelectorAll('.quiz-opt').forEach(b => {
          b.disabled = true;
          if (b.textContent[0] === quiz.answer) b.classList.add('correct');
          else if (b === this) b.classList.add('wrong');
        });
        const exp = document.createElement('p');
        exp.style.cssText = 'margin-top:10px;font-size:12px;color:#94a3b8;line-height:1.5;';
        exp.textContent = `✅ Correct: ${quiz.answer}) ${quiz.options[quiz.answer]}. ${quiz.explanation || ''}`;
        card.appendChild(exp);
        scrollBottom();
      };
      card.appendChild(btn);
    });
    bubble.innerHTML = `<strong>${quiz.question}</strong>`;
    bubble.appendChild(card);
  }

  // ── Send ──
  async function sendQuick(text) {
    document.getElementById('userInput').value = text;
    await sendMessage();
  }

  async function sendMessage() {
    const input = document.getElementById('userInput');
    const text  = input.value.trim();
    if (!text || isLoading) return;
    if (!apiKey) {
      alert('Please enter your API key first to activate StudyMind AI!');
      return;
    }

    isLoading = true;
    document.getElementById('sendBtn').disabled = true;
    input.value = ''; input.style.height = 'auto';

    addMessage('user', text);
    showTyping();

    try {
      const res = await fetch('https://api.anthropic.com/v1/messages', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'x-api-key': apiKey,
          'anthropic-version': '2023-06-01',
          'anthropic-dangerous-allow-browser': 'true'
        },
        body: JSON.stringify({
          model: 'claude-sonnet-4-20250514',
          max_tokens: 1000,
          system: modePrompts[currentMode],
          messages: [{ role: 'user', content: text }]
        })
      });

      const data  = await res.json();
      const reply = data.content?.[0]?.text || 'Sorry, something went wrong. Try again!';
      removeTyping();

      if (currentMode === 'quiz') {
        const quizData = parseQuiz(reply);
        if (quizData) {
          const msgDiv = document.createElement('div');
          msgDiv.className = 'msg ai';
          msgDiv.innerHTML = `<div class="avatar ai">🤖</div><div class="bubble ai"></div>`;
          document.getElementById('chatArea').appendChild(msgDiv);
          attachQuizOptions(msgDiv.querySelector('.bubble'), quizData);
          scrollBottom();
        } else { addMessage('ai', reply); }
      } else {
        addMessage('ai', reply);
      }

    } catch(err) {
      removeTyping();
      addMessage('ai', '⚠️ Could not reach the AI. Check your API key or internet connection.');
    }

    isLoading = false;
    document.getElementById('sendBtn').disabled = false;
    input.focus();
  }
</script>
</body>
</html>
