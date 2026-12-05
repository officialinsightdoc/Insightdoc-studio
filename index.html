<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
<title>InsightDoc AI Studio v15.0 — Zero-Popup All-in-One</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:wght@500;600;700;800;900&family=JetBrains+Mono:wght@600;700&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/mp4-muxer@5.2.2/build/mp4-muxer.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/webm-muxer@5.1.4/build/webm-muxer.min.js"></script>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
  html, body {
    width: 100%; height: 100dvh; overflow: hidden;
    background: #060b10; color: #f8fafc;
    font-family: 'Inter', sans-serif;
  }
  .hidden { display: none !important; pointer-events: none !important; }

  /* ==================== VIEW 1: CLEAN AI CHAT ==================== */
  #chat-view {
    display: flex; flex-direction: column;
    width: 100%; height: 100dvh;
    background: radial-gradient(circle at 50% 0%, #0b2433 0%, #060b10 48%);
  }
  .top-bar {
    flex-shrink: 0; height: 58px; padding: 0 14px;
    display: flex; align-items: center; justify-content: space-between;
    border-bottom: 1px solid rgba(255,255,255,0.08);
    background: rgba(6, 11, 16, 0.92); backdrop-filter: blur(16px);
    position: sticky; top: 0; z-index: 20;
  }
  .brand { display: flex; align-items: center; gap: 10px; font-weight: 800; font-size: 16px; }
  .brand-dot {
    width: 30px; height: 30px; border-radius: 9px;
    background: linear-gradient(135deg, #ef233c, #991b1b);
    display: grid; place-items: center; font-family: 'Bebas Neue', sans-serif; font-size: 18px;
  }
  .top-pill {
    padding: 8px 13px; border-radius: 999px;
    border: 1px solid rgba(125,211,252,0.3);
    background: rgba(56,189,248,0.1); color: #7dd3fc;
    font-size: 12px; font-weight: 700; cursor: pointer;
  }
  .top-pill.active { background: rgba(56,189,248,0.28); border-color: #38bdf8; color: #fff; }

  #chat-feed {
    flex: 1; overflow-y: auto; padding: 16px 14px 24px;
    display: flex; flex-direction: column; gap: 14px; scroll-behavior: smooth;
  }
  .msg { display: flex; flex-direction: column; gap: 8px; max-width: 100%; }
  .msg.user { align-items: flex-end; }
  .msg.ai { align-items: flex-start; }
  .bubble { max-width: 90%; padding: 13px 15px; border-radius: 20px; font-size: 13.5px; line-height: 1.5; }
  .msg.user .bubble { background: linear-gradient(135deg, #0ea5e9, #0284c7); color: #fff; border-bottom-right-radius: 6px; font-weight: 600; }
  .msg.ai .bubble { width: 100%; max-width: 100%; background: rgba(255,255,255,0.05); border: 1px solid rgba(255,255,255,0.1); color: #e2e8f0; border-bottom-left-radius: 6px; }

  .quick-chips { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 10px; }
  .q-chip {
    padding: 8px 12px; border-radius: 999px; border: 1px solid rgba(125,211,252,0.28);
    background: rgba(56,189,248,0.08); color: #bae6fd; font-size: 12px; font-weight: 600; cursor: pointer;
  }

  .plan-grid { display: flex; flex-direction: column; gap: 10px; margin-top: 12px; }
  .el-card {
    padding: 12px; border-radius: 14px;
    background: rgba(4, 16, 24, 0.78); border: 1px solid rgba(125,211,252,0.22);
    display: flex; flex-direction: column; gap: 7px;
  }
  .el-head { display: flex; justify-content: space-between; font-size: 11.5px; font-weight: 800; color: #7dd3fc; }
  .el-hindi { font-size: 13px; color: #f8fafc; line-height: 1.4; }
  .el-need { font-size: 11.5px; color: #fde68a; }
  .el-thumb { width: 72px; height: 72px; object-fit: contain; border-radius: 10px; background: rgba(255,255,255,0.06); border: 1px solid rgba(255,255,255,0.16); display: none; }
  .el-actions { display: flex; gap: 7px; flex-wrap: wrap; align-items: center; margin-top: 3px; }
  .mini-btn {
    padding: 7px 11px; border-radius: 9px; border: 1px solid rgba(255,255,255,0.22);
    background: rgba(255,255,255,0.08); color: #fff; font-size: 11.5px; font-weight: 700; cursor: pointer;
  }
  .mini-btn.ok { border-color: #34d399; background: rgba(16,185,129,0.22); color: #a7f3d0; }
  .mini-btn.ai { border-color: #fbbf24; background: rgba(251,191,36,0.18); color: #fde68a; }

  .auto-all-btn {
    width: 100%; padding: 13px; border-radius: 14px; border: none; margin-top: 10px;
    background: linear-gradient(135deg, #f59e0b, #d97706); color: #090500;
    font-weight: 900; font-size: 13px; cursor: pointer;
  }
  .auto-all-btn:disabled { opacity: 0.65; }

  .bottom-dock {
    flex-shrink: 0; padding: 10px 12px calc(10px + env(safe-area-inset-bottom));
    background: rgba(6, 11, 16, 0.96); border-top: 1px solid rgba(255,255,255,0.1);
    display: flex; align-items: flex-end; gap: 8px;
  }
  .chat-pill {
    flex: 1; display: flex; align-items: center; gap: 6px;
    padding: 6px 6px 6px 14px; border-radius: 26px;
    background: rgba(255,255,255,0.08); border: 1px solid rgba(255,255,255,0.16);
  }
  #chat-input {
    flex: 1; background: transparent; border: none; outline: none;
    color: #fff; font-family: 'Inter', sans-serif; font-size: 14px;
    max-height: 84px; resize: none; line-height: 1.35; padding: 6px 0;
  }
  .send-btn {
    width: 38px; height: 38px; border-radius: 50%; border: none; flex-shrink: 0;
    background: #ffffff; color: #060b10; font-size: 18px; font-weight: 900; cursor: pointer;
  }
  .preview-nav-btn {
    flex-shrink: 0; height: 50px; padding: 0 16px; border-radius: 25px; border: none;
    background: linear-gradient(135deg, #ef233c, #fb7185); color: #fff;
    font-weight: 800; font-size: 13px; cursor: pointer;
    box-shadow: 0 6px 22px rgba(239,35,60,0.4);
  }

  /* ==================== VIEW 2: SPACIOUS SCROLLABLE STUDIO & PREVIEW ==================== */
  #studio-view {
    width: 100%; height: 100dvh; overflow-y: auto;
    background: #040b11;
    padding-bottom: calc(36px + env(safe-area-inset-bottom));
  }
  .stage-box {
    width: 100%; height: 54vh; min-height: 320px;
    display: flex; align-items: center; justify-content: center;
    padding: 16px; background: radial-gradient(circle at center, #08202e 0%, #02080d 100%);
    border-bottom: 1px solid rgba(125,211,252,0.16);
  }
  #render-canvas { max-width: 100%; max-height: 100%; object-fit: contain; border-radius: 16px; box-shadow: 0 16px 45px rgba(0,0,0,0.85); }

  .studio-scroll-body {
    max-width: 520px; margin: 0 auto; padding: 16px 14px;
    display: flex; flex-direction: column; gap: 16px;
  }
  .studio-card {
    padding: 16px; border-radius: 20px;
    background: rgba(10, 26, 38, 0.72); border: 1px solid rgba(125, 211, 252, 0.2);
    display: flex; flex-direction: column; gap: 12px;
  }
  .card-title { font-family: 'Bebas Neue', sans-serif; font-size: 24px; letter-spacing: 0.05em; color: #7dd3fc; }
  .s-btn {
    width: 100%; padding: 15px 14px; border-radius: 14px;
    border: 1px solid rgba(255,255,255,0.22);
    background: rgba(255,255,255,0.08); color: #fff;
    font-weight: 800; font-size: 13.5px; cursor: pointer; text-align: center; text-decoration: none; display: block;
  }
  .s-btn:disabled { opacity: 0.45; }
  .s-btn.amber { background: linear-gradient(135deg, #f59e0b, #d97706); color: #090500; border: none; font-weight: 900; }
  .s-btn.cyan { background: linear-gradient(135deg, #fff, #7dd3fc); color: #03111a; border: none; font-weight: 900; }
  .s-btn.red { background: linear-gradient(135deg, #ef233c, #fb7185); color: #fff; border: none; font-weight: 900; }
  .s-btn.green { background: #059669; border-color: #34d399; color: #fff; font-weight: 900; }
  .row-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }

  #studio-status { font-size: 12.5px; color: #34d399; font-weight: 700; line-height: 1.4; }
  .beat-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; }
  .beat-pill {
    display: flex; align-items: center; justify-content: space-between;
    padding: 8px 10px; border-radius: 12px;
    background: rgba(0,0,0,0.42); border: 1px solid rgba(255,255,255,0.12);
    font-family: 'JetBrains Mono', monospace; font-size: 11.5px;
  }
  .beat-pill button { border: none; border-radius: 6px; padding: 4px 7px; background: rgba(56,189,248,0.25); color: #fff; font-weight: 800; cursor: pointer; }
  .beat-pill .bp-play { background: rgba(251,191,36,0.3); color: #fde68a; }

  #fs-stage { position: fixed; inset: 0; z-index: 90; background: #000; display: flex; align-items: center; justify-content: center; }
  #fs-canvas { width: 100%; height: 100%; object-fit: contain; }
  #preview-back {
    position: fixed; top: 14px; left: 14px; z-index: 95;
    padding: 10px 16px; border-radius: 999px;
    background: rgba(2, 12, 20, 0.82); border: 1px solid rgba(255,255,255,0.35);
    color: #fff; font-weight: 800; font-size: 13px; cursor: pointer;
  }

  .modal {
    position: fixed; inset: 0; z-index: 100;
    display: flex; align-items: center; justify-content: center; padding: 16px;
    background: rgba(2, 8, 13, 0.88); backdrop-filter: blur(18px);
  }
  .modal-card {
    width: 100%; max-width: 390px; border-radius: 24px; padding: 18px;
    background: #0b1b26; border: 1px solid rgba(125,211,252,0.3);
    display: flex; flex-direction: column; gap: 12px;
  }
  .modal-card input, .modal-card select {
    width: 100%; padding: 11px 12px; border-radius: 12px;
    background: rgba(0,0,0,0.45); border: 1px solid rgba(125,211,252,0.35);
    color: #fff; font-size: 13px;
  }
  .bar-bg { width: 100%; height: 10px; border-radius: 99px; background: rgba(255,255,255,0.14); overflow: hidden; }
  .bar-fill { height: 100%; width: 0%; background: linear-gradient(90deg, #ef233c, #fbbf24, #38bdf8); }
</style>
</head>
<body>

<!-- ==================== VIEW 1: AI CHAT SCREEN ==================== -->
<div id="chat-view">
  <header class="top-bar">
    <div class="brand">
      <div class="brand-dot">ID</div>
      <div>
        <div style="font-size:15px;">InsightDoc AI</div>
        <div style="font-size:10px; color:#7dd3fc; font-weight:600;" id="model-badge">Zero-Popup FLUX + Gemini 4</div>
      </div>
    </div>
    <button class="top-pill" id="open-settings">🔑 Key &amp; Logo</button>
  </header>

  <main id="chat-feed">
    <div class="msg ai">
      <div class="bubble">
        <b>Bhai ab ZERO Popup Error — seedha Chrome mein chalega! 🚀</b><br><br>
        1️⃣ Neeche koi bhi <b>Topic</b> likho — Gemini script + vector art banayega.<br>
        2️⃣ Wahin <b>⚡ Auto-Generate ALL Real AI Photos</b> dabao — bina kisi login popup ke <b>FREE AI Photos</b> khud ban kar set ho jayengi!<br>
        3️⃣ Right corner mein <b>🎬 Preview</b> dabaa kar scroll karte hue Voice, Sync &amp; <b>60FPS MP4</b> export karo!
        <div class="quick-chips">
          <button class="q-chip" data-q="East India Company pe 12 scenes ki viral Hindi documentary banao">🏛️ East India Co.</button>
          <button class="q-chip" data-q="Bitcoin ka secret aur history pe 10 scenes ki video banao">₿ Bitcoin Secret</button>
          <button class="q-chip" data-q="Ratan Tata ke sabse bade business masterstroke pe 10 scenes banao">🇮🇳 Ratan Tata</button>
        </div>
      </div>
    </div>
  </main>

  <footer class="bottom-dock">
    <div class="chat-pill">
      <textarea id="chat-input" rows="1" placeholder="Topic ya change likho..."></textarea>
      <button class="send-btn" id="send-btn">↑</button>
    </div>
    <button class="preview-nav-btn" id="go-preview">🎬 Preview</button>
  </footer>
</div>

<!-- ==================== VIEW 2: SPACIOUS SCROLLABLE STUDIO ==================== -->
<div id="studio-view" class="hidden">
  <header class="top-bar">
    <button class="top-pill" id="back-to-chat">← Back to Chat</button>
    <div style="display:flex; gap:6px;">
      <button class="top-pill active" id="q-1080">1080p 60FPS</button>
      <button class="top-pill" id="q-2k">2K 60FPS</button>
    </div>
  </header>

  <div class="stage-box">
    <canvas id="render-canvas" width="1080" height="1920"></canvas>
  </div>

  <div class="studio-scroll-body">
    <div class="studio-card">
      <div class="card-title">1. VOICEOVER &amp; AUTO-SYNC</div>
      <div id="studio-status">Ready! Neeche Voice Generate dabao — saare scenes khud sync honge.</div>
      <button class="s-btn amber" id="gen-voice-btn">🎙️ Generate Pure Hindi Voice &amp; Auto-Sync</button>
      <div class="row-2">
        <button class="s-btn" id="upload-audio-btn">📂 Manual Audio</button>
        <button class="s-btn" id="resync-btn">🔄 Re-Sync</button>
      </div>
      <a class="s-btn green hidden" id="dl-wav" download="InsightDoc_Voice.wav">⬇️ Download Voiceover (.WAV)</a>
    </div>

    <div class="studio-card">
      <div class="card-title">2. TEST &amp; ADJUST SCENE TIMING</div>
      <div style="font-size:12px; color:#94a3b8;">Kisi bhi scene ke ▶ button pe click karke uski voice + visual check karo:</div>
      <div class="beat-grid" id="beat-strip"></div>
    </div>

    <div class="studio-card">
      <div class="card-title">3. PREVIEW &amp; EXPORT (60FPS MP4)</div>
      <button class="s-btn cyan" id="play-fs-btn">▶ Play Fullscreen Video Preview</button>
      <button class="s-btn red" id="render-btn">🎬 Render &amp; Save True 60FPS MP4</button>
      <a id="manual-dl" class="s-btn green hidden" download="InsightDoc_60FPS.mp4">⬇️ SAVE 60FPS VIDEO TO GALLERY</a>
    </div>
  </div>
</div>

<div id="fs-stage" class="hidden">
  <canvas id="fs-canvas" width="1080" height="1920"></canvas>
  <button id="preview-back">← Back</button>
</div>

<div id="settings-modal" class="modal hidden">
  <div class="modal-card">
    <div style="font-family:'Bebas Neue',sans-serif; font-size:28px; color:#7dd3fc;">STUDIO SETTINGS</div>
    <label style="font-size:12px; color:#fde68a; font-weight:700;">🔑 Free Gemini API Key (<a href="https://aistudio.google.com/apikey" target="_blank" style="color:#7dd3fc;">Get Key</a>)</label>
    <input type="password" id="api-key" placeholder="Paste Gemini Key (AIza...)" />

    <label style="font-size:12px; color:#fde68a; font-weight:700;">🎙️ Narrator Voice</label>
    <select id="voice-name">
      <option value="Charon">Charon (Deep Documentary)</option>
      <option value="Orus">Orus (Crisp Narrator)</option>
      <option value="Fenrir">Fenrir (Bold &amp; Intense)</option>
    </select>

    <label style="font-size:12px; color:#fde68a; font-weight:700;">📺 Channel Logo (Outro mein hamesha rahega)</label>
    <button class="s-btn" id="logo-btn">📂 Upload Channel Logo</button>

    <button class="s-btn cyan" id="close-settings">✓ Save &amp; Close</button>
  </div>
</div>

<div id="render-hud" class="modal hidden">
  <div class="modal-card" style="text-align:center;">
    <div style="font-family:'Bebas Neue',sans-serif; font-size:28px; color:#ff4d67;">RENDERING 60FPS MP4</div>
    <div style="font-size:13px; font-weight:800; color:#fff;" id="render-label">0%</div>
    <div style="font-size:12px; color:#cbd5e1;">Offline frame-by-frame render chal raha hai...</div>
    <div class="bar-bg"><div class="bar-fill" id="render-bar"></div></div>
  </div>
</div>

<input type="file" id="img-picker" accept="image/*" hidden />
<input type="file" id="logo-picker" accept="image/*" hidden />
<input type="file" id="audio-file" accept="audio/*" hidden />

<script>
(() => {
  const canvas = document.getElementById('render-canvas');
  const ctx = canvas.getContext('2d', { alpha: false });
  const fsCanvas = document.getElementById('fs-canvas');
  const fsCtx = fsCanvas.getContext('2d', { alpha: false });
  const LW = 1080, LH = 1920;
  let quality = '1080';

  const chatView = document.getElementById('chat-view');
  const studioView = document.getElementById('studio-view');
  const chatFeed = document.getElementById('chat-feed');
  const chatInput = document.getElementById('chat-input');
  const sendBtn = document.getElementById('send-btn');
  const settingsModal = document.getElementById('settings-modal');
  const apiKeyInput = document.getElementById('api-key');
  const voiceSelect = document.getElementById('voice-name');
  const logoBtn = document.getElementById('logo-btn');
  const studioStatus = document.getElementById('studio-status');
  const beatStrip = document.getElementById('beat-strip');
  const fsStage = document.getElementById('fs-stage');
  const renderHud = document.getElementById('render-hud');
  const renderLabel = document.getElementById('render-label');
  const renderBar = document.getElementById('render-bar');
  const manualDl = document.getElementById('manual-dl');
  const imgPicker = document.getElementById('img-picker');
  const logoPicker = document.getElementById('logo-picker');
  const audioFile = document.getElementById('audio-file');
  const dlWav = document.getElementById('dl-wav');

  try { const k = localStorage.getItem('gemini_studio_key'); if (k) apiKeyInput.value = k; } catch (_) {}

  let scenes = [
    { hindi_line: 'दुनिया की सबसे अमीर कंपनी।', headline: 'RICHEST EMPIRE?', subtext: 'HISTORY SECRET', theme: 'teal', layout: 'hero_cutout', element_name: 'Royal Crown & Globe', cut_bg: true, image_prompt: 'Dark moody metallic crown and gold globe isolated on pure solid white background, no text', start: 0.0 },
    { hindi_line: 'ना Apple है।', headline: 'NOT APPLE', subtext: 'TECH GIANT', theme: 'teal', layout: 'hero_slash', element_name: 'Silver Apple Logo', cut_bg: true, image_prompt: 'Minimalist chrome metallic apple icon isolated on pure solid white background, no text', start: 2.2 },
    { hindi_line: 'ना Amazon।', headline: 'NOT AMAZON', subtext: 'E-COMMERCE', theme: 'teal', layout: 'hero_slash', element_name: 'Amazon Box Logo', cut_bg: true, image_prompt: 'Minimalist ecommerce smile box icon isolated on pure solid white background, no text', start: 3.6 },
    { hindi_line: 'इतिहास की सबसे ताकतवर कंपनी थी — The East India Company।', headline: 'EAST INDIA CO.', subtext: 'THE RULER', theme: 'red', layout: 'hero_cutout', element_name: 'British Governor Portrait', cut_bg: true, image_prompt: '18th century British officer portrait in red uniform isolated on pure solid white background', start: 5.0 },
    { hindi_line: 'आज के हिसाब से इसकी कुल value थी करीब 7.9 Trillion Dollars।', headline: '$7.9 TRILLION', subtext: 'VALUATION', theme: 'teal', layout: 'floating_3d', element_name: '$100 Currency Note', cut_bg: true, image_prompt: 'Realistic wavy 100 dollar note isolated on pure solid white background', start: 9.8 },
    { hindi_line: 'सिर्फ मसालों का व्यापार करने आई एक कंपनी।', headline: 'SPICE TRADERS', subtext: 'SEA TRADE', theme: 'teal', layout: 'hero_cutout', element_name: '18th Century Warship', cut_bg: true, image_prompt: '18th century wooden British sailing warship isolated on pure solid white background', start: 14.8 },
    { hindi_line: 'पूरे हिंदुस्तान पर कब्ज़ा कर लिया।', headline: 'CAPTURED INDIA', subtext: 'LOCKED EMPIRE', theme: 'red', layout: 'chains_lock', element_name: 'Bharat India Map', cut_bg: true, image_prompt: 'Detailed antique golden map of India isolated on pure solid white background', start: 19.2 },
    { hindi_line: 'क्योंकि इसके पास खुद की 2 लाख 60 हज़ार सैनिकों की private army थी।', headline: '2,60,000 ARMY', subtext: 'PRIVATE FORCE', theme: 'red', layout: 'full_bg', element_name: 'Red-Coat Army Painting', cut_bg: false, image_prompt: 'Realistic historical painting of 18th century British red coat army marching, cinematic dark lighting', start: 23.0 },
    { hindi_line: 'तीन चीज़ों ने इसे अजेय बना दिया — पैसा, राजनीति, और फूट डालो की नीति।', headline: 'MONEY • POLITICS', subtext: 'DIVIDE & RULE', theme: 'teal', layout: 'three_pillars', element_name: 'Golden Crown Chess King', cut_bg: true, image_prompt: 'Ornate golden royal crown chess king isolated on pure solid white background', start: 28.8 },
    { hind
