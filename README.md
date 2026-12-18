<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Voice Over Studio</title>
<style>
  :root{--bg:#0f1115;--panel:#171a21;--panel2:#1e222b;--line:#2a2f3a;--text:#e8eaef;--mute:#9aa1ad;--acc:#f0a64a;--ok:#5cc98b;--err:#ef6b6b}
  *{box-sizing:border-box;min-width:0}
  [hidden]{display:none!important}
  body{margin:0;background:var(--bg);color:var(--text);font:15px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
  .wrap{max-width:900px;margin:0 auto;padding:28px 18px 60px}
  h1{font-size:26px;margin:0 0 4px;letter-spacing:-.01em}
  .sub{color:var(--mute);margin:0 0 22px}
  .card{background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:18px;margin-bottom:14px}
  .card h2{font-size:13px;text-transform:uppercase;letter-spacing:.07em;color:var(--mute);margin:0 0 12px;font-weight:600}
  .l{display:block;font-size:12px;text-transform:uppercase;letter-spacing:.06em;color:var(--mute);margin-bottom:6px}
  .val{float:right;color:var(--text);text-transform:none;letter-spacing:0}
  textarea{width:100%;min-height:230px;resize:vertical;background:#0c0e12;color:var(--text);border:1px solid var(--line);border-radius:8px;padding:14px;font:16px/1.6 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
  textarea:focus,select:focus,button:focus-visible,input:focus-visible{outline:2px solid var(--acc);outline-offset:1px}
  .meta{display:flex;justify-content:space-between;color:var(--mute);font-size:13px;margin-top:6px}
  .chips{display:flex;flex-wrap:wrap;gap:6px;margin-top:10px;align-items:center}
  .chip{background:var(--panel2);color:var(--text);border:1px solid var(--line);border-radius:999px;padding:5px 12px;font:13px system-ui,sans-serif;cursor:pointer}
  .chip:hover{border-color:var(--acc)}
  .hint{color:var(--mute);font-size:13px}
  .tip{color:var(--mute);font-size:13px;margin:10px 0 0}
  .seg{display:inline-flex;border:1px solid var(--line);border-radius:10px;overflow:hidden}
  .seg button{background:transparent;color:var(--mute);border:0;border-radius:0;padding:10px 18px;font:600 14px system-ui,sans-serif;cursor:pointer}
  .seg button.on{background:var(--acc);color:#1a1205}
  .seg small{font-weight:400}
  .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:14px;margin-top:14px}
  .span2{grid-column:span 2}
  @media(max-width:520px){.span2{grid-column:auto}}
  select{width:100%;background:#0c0e12;color:var(--text);border:1px solid var(--line);border-radius:8px;padding:9px 10px;font:inherit}
  input[type=range]{width:100%;accent-color:var(--acc)}
  .row{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
  .row select{flex:1}
  button{background:var(--acc);color:#1a1205;border:0;border-radius:8px;padding:11px 18px;font:600 15px system-ui,sans-serif;cursor:pointer}
  button.ghost{background:transparent;color:var(--text);border:1px solid var(--line)}
  button.sm{padding:7px 12px;font-size:14px}
  button:disabled{opacity:.45;cursor:not-allowed}
  .own{display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin-top:14px}
  .panel{background:var(--panel2);border:1px solid var(--line);border-radius:10px;padding:14px;margin-top:12px}
  .panel p{margin:0 0 8px}
  blockquote{margin:0 0 12px;padding:10px 14px;border-left:3px solid var(--acc);background:#0c0e12;border-radius:6px;font-size:16px}
  .check{display:flex;gap:8px;align-items:flex-start;margin-bottom:10px;cursor:pointer}
  .check input{margin-top:4px;accent-color:var(--acc)}
  .rec{color:var(--err);font-weight:600}
  details.more{margin-top:14px}
  details summary{cursor:pointer;color:var(--mute);font-size:14px}
  .status{font-size:14px;color:var(--mute);min-height:21px;margin-top:12px}
  .status.ok{color:var(--ok)} .status.err{color:var(--err)}
  .bar{height:6px;background:#0c0e12;border-radius:3px;overflow:hidden;margin-top:8px}
  .bar>i{display:block;height:100%;width:0;background:var(--acc);transition:width .2s}
  audio{width:100%;margin-top:14px}
  .parts{list-style:none;padding:0;margin:8px 0 0;max-height:360px;overflow:auto;border-top:1px solid var(--line)}
  .parts li{display:flex;gap:10px;align-items:center;padding:8px 0;border-bottom:1px solid var(--line)}
  .parts .n{color:var(--mute);font-size:12px;width:22px;text-align:right;flex:none}
  .parts .t{flex:1;font-size:14px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .parts .d{color:var(--mute);font-size:12px;width:44px;text-align:right;flex:none}
  .parts button{padding:5px 10px;font-size:13px;flex:none}
  .parts li.busy .t{color:var(--acc)}
  .hist{list-style:none;padding:0;margin:0}
  .hist li{display:flex;gap:12px;align-items:center;padding:10px 0;border-top:1px solid var(--line);flex-wrap:wrap}
  .hist li:first-child{border-top:0}
  .hist .t{flex:1;min-width:160px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;color:var(--mute);font-size:14px}
  .hist audio{width:240px;margin:0;height:34px}
  .hist a{color:var(--acc);font-size:14px;text-decoration:none}
  .help ul{padding-left:20px;margin:10px 0;color:var(--mute);font-size:14px}
  .help li{margin-bottom:6px}
  pre{background:#0c0e12;border:1px solid var(--line);border-radius:8px;padding:10px;max-height:220px;overflow:auto;font-size:12px;white-space:pre-wrap;color:var(--mute)}
  @media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<div class="wrap">
  <h1>Voice Over Studio</h1>
  <p class="sub">Natural voice-overs from text, made on your own computer. Free and private.</p>

  <section class="card">
    <h2>1 · Script</h2>
    <label class="l" for="text">What should the voice say?</label>
    <textarea id="text">So, here's the thing. Most people overthink this stuff. [chuckle] You don't need a fancy studio, or a big budget. You just need a clear idea, a few good words, and a voice that actually sounds like it means it.

So let's keep it simple. And let's get started.</textarea>
    <div class="meta"><span id="wc">0 words</span><span id="est">~0s</span></div>
    <div class="chips" id="soundChips"><span class="hint">Add a sound:</span></div>
    <details class="more">
      <summary>Style tags (experimental)</summary>
      <div class="chips" id="styleChips"></div>
      <p class="tip">Put a style tag at the start of a sentence, for example: <b>[whispering]</b> Come a little closer.</p>
    </details>
    <p class="tip">Sounds and style tags work with the <b>Natural</b> engine. <b>[pause]</b> or <b>[pause 1.5]</b> adds an exact pause (in seconds). A blank line adds a longer breath.</p>
  </section>

  <section class="card">
    <h2>2 · Voice</h2>
    <div class="seg"><button id="engCb" type="button" class="on">Natural <small>(best)</small></button><button id="engKo" type="button">Fast</button></div>
    <p class="tip" id="engNote"></p>

    <div id="cbBox">
      <div class="grid">
        <div class="span2">
          <label class="l" for="cbVoice">Voice</label>
          <div class="row"><select id="cbVoice"></select><button class="ghost" id="previewBtn" type="button">Preview</button></div>
        </div>
        <div>
          <label class="l" for="delivery">Delivery</label>
          <select id="delivery">
            <option value="0">Steady (same each time)</option>
            <option value="0.8" selected>Natural (recommended)</option>
            <option value="0.95">Lively (more variety)</option>
          </select>
        </div>
        <div>
          <label class="l" for="pace">Pace <span class="val" id="paceV">1.00×</span></label>
          <input id="pace" type="range" min="0.85" max="1.15" step="0.01" value="1">
        </div>
      </div>
      <div class="own">
        <span class="hint">Or use your own voice:</span>
        <button class="ghost sm" id="recBtn" type="button">● Record 10–15 s</button>
        <button class="ghost sm" id="upBtn" type="button">Upload a clip</button>
        <button class="ghost sm" id="delVoice" type="button" hidden>Remove my voice</button>
        <input type="file" id="upFile" accept="audio/*,.mp3,.wav,.m4a,.ogg,.webm" hidden>
      </div>
      <div id="recPanel" class="panel" hidden>
        <p>Read this out loud, relaxed, like you're talking to a friend:</p>
        <blockquote>Hey! So I've been meaning to tell you about this. It's honestly pretty simple once you get the hang of it. You just relax, take your time, and say it like you mean it.</blockquote>
        <div class="row"><button id="recStop" type="button">■ Stop</button><span class="rec" id="recTime">0 s</span><span class="hint">Stops by itself at 15 s. Use a quiet room.</span></div>
      </div>
      <div id="upPanel" class="panel" hidden>
        <label class="check"><input type="checkbox" id="consent"> <span>This is my voice, or I have the speaker's permission to use their voice.</span></label>
        <div class="row"><button id="upPick" type="button" disabled>Choose audio file…</button><span class="hint">5–15 seconds of one person talking, no music.</span></div>
      </div>
    </div>

    <div id="koBox" hidden>
      <div class="grid">
        <div><label class="l" for="koVoice">Voice</label><select id="koVoice"></select></div>
        <div><label class="l" for="speed">Speed <span class="val" id="speedV">0.95×</span></label><input id="speed" type="range" min="0.6" max="1.5" step="0.05" value="0.95"></div>
      </div>
    </div>

    <details class="more" open>
      <summary>Sound and output</summary>
      <div class="grid">
        <div><label class="l" for="pause">Pause between sentences <span class="val" id="pauseV">0.30 s</span></label><input id="pause" type="range" min="0" max="1.5" step="0.05" value="0.3"></div>
        <div>
          <label class="l" for="polish">Sound</label>
          <select id="polish">
            <option value="warm">Warm broadcast</option>
            <option value="clean">Clean, light polish</option>
            <option value="raw">Raw model output</option>
          </select>
        </div>
        <div>
          <label class="l" for="fmt">Download as</label>
          <select id="fmt"><option value="mp3">MP3</option><option value="wav">WAV (lossless)</option></select>
        </div>
        <div>
          <label class="l" for="device">Run on</label>
          <select id="device"><option value="auto">Auto – graphics card if possible</option><option value="cpu">CPU only</option></select>
        </div>
      </div>
    </details>
  </section>

  <section class="card">
    <h2>3 · Generate</h2>
    <div class="row">
      <button id="go" type="button">Generate voice-over</button>
      <button id="stop" class="ghost" type="button" disabled>Stop</button>
    </div>
    <div class="status" id="status">Ready.</div>
    <div class="bar"><i id="bar"></i></div>
    <audio id="player" controls hidden></audio>
    <div class="row" id="dlRow" hidden style="margin-top:10px">
      <a id="dl"><button class="ghost" type="button" id="dlBtn">Download</button></a>
      <span class="hint" id="dlInfo"></span>
    </div>
    <div id="partsBox" hidden>
      <p class="tip">Not happy with a line? Click <b>↻ New take</b> to redo just that part. Changing pause, sound or format re-mixes instantly.</p>
      <ol class="parts" id="parts"></ol>
    </div>
  </section>

  <section class="card" id="histCard" hidden>
    <h2>Earlier versions (this session)</h2>
    <ul class="hist" id="hist"></ul>
  </section>

  <details class="card help">
    <summary>Help and troubleshooting</summary>
    <ul>
      <li>Open this file directly in Chrome or Edge, not inside Claude's preview window.</li>
      <li>First time only: the Natural engine downloads its voice model (about 560 MB with a graphics card, about 720 MB on CPU), plus a 90 MB model for the starter voices. After that it loads from your browser's storage.</li>
      <li>Speed: with a graphics card it's roughly real time. On CPU only, expect about 2–4 minutes per minute of audio.</li>
      <li>For the most natural result, write the way people talk: short sentences, contractions ("you're", "let's"), the odd "So," or "Look,". Use sounds like [chuckle] or [sigh] sparingly.</li>
      <li>If one line sounds odd, use <b>↻ New take</b> on that part instead of regenerating everything.</li>
      <li>Own voice: only use your own voice, or a voice you have permission to use.</li>
    </ul>
    <pre id="log">No messages yet.</pre>
    <div class="row"><button class="ghost sm" id="copyLog" type="button">Copy details</button><button class="ghost sm" id="resetEngine" type="button" title="Forget which setup worked or failed, and try the graphics card again">Reset engine setup</button></div>
  </details>
</div>

<script type="module">
{
// ======================= pure:start (no DOM) =======================
const SR = 24000;
const SOUND_TAGS = ["laugh","chuckle","sigh","gasp","clear throat","cough","sniff","groan","shush"];
const STYLE_TAGS = ["whispering","happy","sarcastic","dramatic","narration","advertisement","surprised","angry","fear","crying"];
const TAG_RE = new RegExp("\\[\\s*(" + [...SOUND_TAGS, ...STYLE_TAGS].map(t => t.replace(" ", "\\s+")).join("|") + ")\\s*\\]", "gi");
const PAUSE_RE = /\[\s*pause(?:\s+(\d+(?:\.\d+)?)\s*s?)?\s*\]/i;
const ABBR_RE = /\b(?:Mr|Mrs|Ms|Dr|Prof|Sr|Jr|St|Mt|Inc|Ltd|Co|No|Fig|approx|Ave|Blvd)\.$/i;

function expandCommon(s){
  return s
    .replace(/[“”]/g, '"').replace(/[‘’]/g, "'")
    .replace(/\s*&\s*/g, " and ")
    .replace(/\be\.g\.,?/gi, "for example,").replace(/\bi\.e\.,?/gi, "that is,")
    .replace(/\betc\./gi, "etcetera").replace(/\bvs\.?(?=\s)/gi, "versus")
    .replace(/(\d)\s*%/g, "$1 percent")
    .replace(/\s+/g, " ").trim();
}
function canonTags(s){ return s.replace(TAG_RE, (m, t) => "[" + t.toLowerCase().replace(/\s+/g, " ") + "]"); }
function stripTags(s){ return s.replace(TAG_RE, " ").replace(/\s+/g, " ").trim(); }

// Same clean-up the Chatterbox authors apply before speaking (their punc_norm), plus a few extras.
function puncNormCB(t){
  t = t.replace(/\s+/g, " ").trim();
  if (!t) return t;
  t = t.replace(/(\d):(\d\d)\b/g, "$1 $2")
       .replace(/\.{3,}|…/g, ", ")
       .replace(/\s*[—–]\s*|\s+--?\s+/g, ", ")
       .replace(/:/g, ",").replace(/;/g, ", ")
       .replace(/\s+,/g, ",").replace(/,(\s*,)+/g, ",").replace(/,\s*([.!?])/g, "$1")
       .replace(/\s+/g, " ").trim();
  t = t.replace(/^((?:\[[^\]]+\]\s*)*)([a-z])/, (m, tags, ch) => tags + ch.toUpperCase());
  if (!/[.!?,\-]$/.test(t) && !/\]$/.test(t)) t += ".";
  return t;
}
function naturalizeKO(s){
  return s.replace(/\.{3,}/g, "…").replace(/\s+--\s+|\s*—\s*/g, " — ").replace(/\s+/g, " ").trim();
}
function splitSentences(p){
  const out = []; let cur = "";
  for (let i = 0; i < p.length; i++){
    const ch = p[i]; cur += ch;
    if (".!?…".includes(ch)){
      while (i + 1 < p.length && /[.!?…"'”’)]/.test(p[i + 1])) cur += p[++i];
      if (i + 1 >= p.length || /\s/.test(p[i + 1])){
        if (ch === "." && ABBR_RE.test(cur.trim())) continue;
        if (cur.trim()) out.push(cur.trim());
        cur = "";
      }
    }
  }
  if (cur.trim()) out.push(cur.trim());
  return out;
}
function splitLong(s, max){
  const res = []; let b = "";
  const add = w => { if (b && b.length + 1 + w.length > max){ res.push(b); b = ""; } b += (b ? " " : "") + w; };
  for (const part of s.split(/(?<=[,;:])\s+/)){
    if (part.length > max) part.split(/\s+/).forEach(add); else add(part);
  }
  if (b) res.push(b);
  return res;
}
function groupChunks(sents, max){
  const out = []; let buf = "";
  for (const s of sents){
    for (const part of (s.length > max ? splitLong(s, max) : [s])){
      if (buf && buf.length + 1 + part.length > max){ out.push(buf); buf = ""; }
      buf += (buf ? " " : "") + part;
    }
  }
  if (buf) out.push(buf);
  return out;
}
// Script -> parts. gap: number (exact seconds) | "sent" | "para"
function splitScript(raw, engine){
  const max = engine === "cb" ? 160 : 380;
  const out = [];
  const paras = raw.replace(/\r/g, "").split(/\n\s*\n/).map(s => s.trim()).filter(Boolean);
  paras.forEach(p => {
    const startIdx = out.length;
    const segs = p.split(new RegExp(PAUSE_RE.source, "gi"));
    for (let si = 0; si < segs.length; si += 2){
      let seg = expandCommon(segs[si] || "");
      seg = engine === "cb" ? canonTags(seg) : stripTags(seg);
      if (seg){
        for (const c of groupChunks(splitSentences(seg), max)){
          const t = engine === "cb" ? puncNormCB(c) : naturalizeKO(c);
          const hasWords = !!(t && t.replace(TAG_RE, "").replace(/[\s.,!?'"\-…]/g, ""));
          const hasTag = engine === "cb" && /\[[a-z ]+\]/.test(t);
          if (hasWords || hasTag) out.push({ t, gap: "sent" });
        }
      }
      if (si + 1 < segs.length){
        const secs = Math.min(10, parseFloat(segs[si + 1]) || 0.8);
        if (out.length > startIdx) out[out.length - 1].gap = secs;
        else out.push({ t: "", gap: secs });
      }
    }
    if (out.length > startIdx && typeof out[out.length - 1].gap !== "number") out[out.length - 1].gap = "para";
  });
  for (const c of out){
    if (typeof c.gap !== "number"){
      const end = c.t.slice(-3);
      c.factor = c.gap === "para" ? 2.4 : /[?!]/.test(end) ? 1.3 : /…/.test(end) ? 1.6 : 1;
      c.jit = 0.85 + Math.random() * 0.35;
    }
  }
  return out;
}
function estSecs(text){
  const words = (text.replace(TAG_RE, " ").match(/[A-Za-z0-9'’]+/g) || []).length;
  const tags = (text.match(TAG_RE) || []).length;
  return words / 2.6 + tags * 0.8 + 0.4;
}
// Repetition penalty over generated speech tokens only (the prompt is text tokens from another vocabulary).
function speechRepPenalty(promptLen, penalty){
  return (ids, logits) => {
    const V = logits.dims[logits.dims.length - 1], d = logits.data;
    for (let b = 0; b < ids.length; b++){
      const off = b * V, row = ids[b], seen = new Set();
      for (let j = promptLen; j < row.length; j++){
        const t = Number(row[j]);
        if (t >= 0 && t < V && !seen.has(t)){ seen.add(t); const v = d[off + t]; d[off + t] = v < 0 ? v * penalty : v / penalty; }
      }
    }
    return logits;
  };
}
// Nucleus (top-p) filtering, which the library's sampler doesn't apply on its own.
function topPWarper(p){
  let idx = null, pr = null;
  return (ids, logits) => {
    const V = logits.dims[logits.dims.length - 1], d = logits.data, B = Math.round(d.length / V);
    if (!idx || idx.length !== V){ idx = new Uint32Array(V); pr = new Float64Array(V); }
    for (let b = 0; b < B; b++){
      const off = b * V; let mx = -Infinity;
      for (let i = 0; i < V; i++) if (d[off + i] > mx) mx = d[off + i];
      let sum = 0;
      for (let i = 0; i < V; i++){ idx[i] = i; const e = Math.exp(d[off + i] - mx); pr[i] = e; sum += e; }
      idx.sort((x, y) => pr[y] - pr[x]);
      let cum = 0, keep = 0;
      while (keep < V){ cum += pr[idx[keep]] / sum; keep++; if (cum >= p) break; }
      for (let j = keep; j < V; j++) d[off + idx[j]] = -Infinity;
    }
    return logits;
  };
}
function trimEdges(a, rel = 0.02, padMs = 60){
  let peak = 0; for (let i = 0; i < a.length; i++){ const v = Math.abs(a[i]); if (v > peak) peak = v; }
  if (peak < 1e-4) return new Float32Array(0);
  const thr = Math.max(peak * rel, 0.002);
  let s = 0; while (s < a.length && Math.abs(a[s]) < thr) s++;
  let e = a.length - 1; while (e > s && Math.abs(a[e]) < thr) e--;
  const pad = Math.round(SR * padMs / 1000);
  return a.slice(Math.max(0, s - pad), Math.min(a.length, e + pad + 1));
}
function fade(a, ms = 8){
  const n = Math.min(Math.round(SR * ms / 1000), a.length >> 1);
  for (let i = 0; i < n; i++){ const g = i / n; a[i] *= g; a[a.length - 1 - i] *= g; }
  return a;
}
// Pitch-preserving tempo change (WSOLA). rate > 1 = faster.
function timeStretch(x, rate){
  if (!x.length || Math.abs(rate - 1) < 0.005) return x;
  const N = Math.round(SR * 0.03), Hs = N >> 1, Ha = Math.max(1, Math.round(Hs * rate)), tol = Math.round(SR * 0.008);
  const win = new Float32Array(N); for (let i = 0; i < N; i++) win[i] = 0.5 - 0.5 * Math.cos(2 * Math.PI * i / N);
  const outLen = Math.ceil(x.length / rate) + 2 * N;
  const y = new Float32Array(outLen), w = new Float32Array(outLen);
  let prev = 0, inPos = Ha, outPos = Hs;
  for (let k = 0; k < N && k < x.length; k++){ y[k] += x[k] * win[k]; w[k] += win[k]; }
  while (inPos + N + tol < x.length && outPos + N < outLen){
    const target = prev + Hs;
    let best = inPos, bestS = -Infinity;
    if (target + N < x.length){
      for (let dlt = -tol; dlt <= tol; dlt++){
        const p = inPos + dlt; if (p < 0) continue;
        let s = 0; for (let k = 0; k < N; k += 3) s += x[target + k] * x[p + k];
        if (s > bestS){ bestS = s; best = p; }
      }
    }
    for (let k = 0; k < N; k++){ y[outPos + k] += x[best + k] * win[k]; w[outPos + k] += win[k]; }
    prev = best; inPos += Ha; outPos += Hs;
  }
  const L = Math.min(outPos + N, outLen), out = new Float32Array(L);
  for (let i = 0; i < L; i++) out[i] = w[i] > 1e-3 ? y[i] / w[i] : 0;
  return trimEdges(out, 0.005, 20);
}
// Prepare a voice sample: trim, cap at ~10 s (cut at a quiet spot), level it.
function prepRef(x){
  x = trimEdges(x, 0.03, 40);
  const maxLen = SR * 10;
  if (x.length > maxLen){
    let bestI = maxLen, bestE = Infinity; const win = Math.round(SR * 0.05);
    for (let i = SR * 7; i + win <= maxLen; i += Math.round(SR * 0.01)){
      let e = 0; for (let k = 0; k < win; k++) e += x[i + k] * x[i + k];
      if (e < bestE){ bestE = e; bestI = i + (win >> 1); }
    }
    x = x.slice(0, bestI);
  }
  let ss = 0, pk = 0; for (const v of x){ ss += v * v; const av = Math.abs(v); if (av > pk) pk = av; }
  const rms = Math.sqrt(ss / Math.max(1, x.length)) || 1e-6;
  let g = 0.063 / rms; if (pk * g > 0.95) g = 0.95 / pk;
  const out = new Float32Array(x.length); for (let i = 0; i < x.length; i++) out[i] = x[i] * g;
  return fade(out, 10);
}
function assemble(parts){
  const lead = Math.round(SR * 0.15);
  let total = lead * 2;
  parts.forEach((p, i) => { total += p.audio.length + (i < parts.length - 1 || typeof p.gap === "number" ? Math.round(SR * p.gapAfter) : 0); });
  const out = new Float32Array(total); let o = lead;
  parts.forEach((p, i) => { out.set(p.audio, o); o += p.audio.length; if (i < parts.length - 1 || typeof p.gap === "number") o += Math.round(SR * p.gapAfter); });
  return out.subarray(0, Math.min(total, o + lead));
}
function normalize(a, target = 0.89){
  let pk = 0; for (const v of a){ const av = Math.abs(v); if (av > pk) pk = av; }
  if (pk > 0){ const g = target / pk; for (let i = 0; i < a.length; i++) a[i] *= g; }
  return a;
}
function encodeWav(samples, sr){
  const buf = new ArrayBuffer(44 + samples.length * 2), v = new DataView(buf);
  const w = (o, s) => { for (let i = 0; i < s.length; i++) v.setUint8(o + i, s.charCodeAt(i)); };
  w(0, "RIFF"); v.setUint32(4, 36 + samples.length * 2, true); w(8, "WAVE"); w(12, "fmt ");
  v.setUint32(16, 16, true); v.setUint16(20, 1, true); v.setUint16(22, 1, true);
  v.setUint32(24, sr, true); v.setUint32(28, sr * 2, true); v.setUint16(32, 2, true); v.setUint16(34, 16, true);
  w(36, "data"); v.setUint32(40, samples.length * 2, true);
  let o = 44; for (let i = 0; i < samples.length; i++, o += 2){ const s = Math.max(-1, Math.min(1, samples[i])); v.setInt16(o, s < 0 ? s * 0x8000 : s * 0x7FFF, true); }
  return new Blob([buf], { type: "audio/wav" });
}
// ======================= pure:end =======================

const KOKORO_URL = "https://cdn.jsdelivr.net/npm/kokoro-js@1.2.1/+esm";
const TF_VERSIONS = ["4.2.0", "4.0.1"];
const tfUrl = v => `https://cdn.jsdelivr.net/npm/@huggingface/transformers@${v}/dist/transformers.min.js`;
const LAME_URL = "https://cdn.jsdelivr.net/npm/@breezystack/lamejs@1.2.7/+esm";
const KOKORO_ID = "onnx-community/Kokoro-82M-v1.0-ONNX";
const CB_GPU = { id: "spacekaren/chatterbox-turbo-webgpu", dtype: "q4f16", device: "webgpu", mb: 560 };
const CB_CPU = { id: "ResembleAI/chatterbox-turbo-ONNX", dtype: "q4", device: "wasm", mb: 720 };
const REF_TEXT = "So here's the thing. Most people overthink this stuff, but honestly? You just slow down, keep it simple, and talk like you're talking to a friend.";
const PREVIEW_TEXT = "Hey there. So, this is how I sound. Nice and easy, no rush.";

const KO_VOICES = [
  ["am_michael","Michael · US male · warm, casual"],["am_fenrir","Fenrir · US male · deep"],["am_adam","Adam · US male"],
  ["am_puck","Puck · US male · lively"],["am_onyx","Onyx · US male · low"],["am_echo","Echo · US male"],["am_eric","Eric · US male"],
  ["am_liam","Liam · US male"],["bm_george","George · UK male"],["bm_fable","Fable · UK male"],["bm_lewis","Lewis · UK male"],
  ["bm_daniel","Daniel · UK male"],["af_heart","Heart · US female · warm"],["af_bella","Bella · US female"],["af_nicole","Nicole · US female · soft"],
  ["af_sarah","Sarah · US female"],["af_sky","Sky · US female"],["af_nova","Nova · US female"],["af_river","River · US female"],
  ["af_alloy","Alloy · US female"],["af_aoede","Aoede · US female"],["af_jessica","Jessica · US female"],["af_kore","Kore · US female"],
  ["bf_emma","Emma · UK female"],["bf_isabella","Isabella · UK female"],["bf_alice","Alice · UK female"],["bf_lily","Lily · UK female"],
];
const STARTERS = ["am_michael","am_fenrir","am_adam","am_puck","am_onyx","am_eric","am_liam","bm_george","bm_fable","bm_lewis","af_heart","af_bella","af_nicole","af_sarah","bf_emma","bf_isabella"];
const voiceName = id => (KO_VOICES.find(v => v[0] === id) || [id, id])[1];

const $ = id => document.getElementById(id);
const els = {};
["text","wc","est","soundChips","styleChips","engCb","engKo","engNote","cbBox","koBox","cbVoice","previewBtn","delivery","pace","paceV",
 "recBtn","upBtn","delVoice","upFile","recPanel","recStop","recTime","upPanel","consent","upPick","koVoice","speed","speedV","pause","pauseV",
 "polish","fmt","device","go","stop","status","bar","player","dlRow","dl","dlBtn","dlInfo","partsBox","parts","histCard","hist","log","copyLog"].forEach(k => els[k] = $(k));

// ---------- log ----------
const logLines = [];
function log(...a){
  const line = `[${new Date().toLocaleTimeString()}] ` + a.map(x => x instanceof Error ? (x.stack || x.message) : typeof x === "string" ? x : (() => { try { return JSON.stringify(x); } catch { return String(x); } })()).join(" ");
  logLines.push(line); if (logLines.length > 300) logLines.shift();
  els.log.textContent = logLines.join("\n");
  console.log("[VOS]", ...a);
}
els.copyLog.onclick = async () => {
  const txt = `Voice Over Studio log\n${navigator.userAgent}\nWebGPU: ${!!navigator.gpu}\n\n` + logLines.join("\n");
  try { await navigator.clipboard.writeText(txt); els.copyLog.textContent = "Copied"; } catch { els.copyLog.textContent = "Select the text above and copy it"; }
  setTimeout(() => els.copyLog.textContent = "Copy details", 2500);
};
document.getElementById("resetEngine").onclick = () => {
  try { localStorage.removeItem("vos3_cb_bad"); localStorage.removeItem("vos3_cb_ok"); } catch {}
  log("Engine setup reset; the graphics card will be tried again next time.");
  setStatus("Engine setup reset. Next run will try the graphics card again.", "ok");
};
function setStatus(msg, cls = ""){ els.status.textContent = msg; els.status.className = "status " + cls; }
function setBar(p){ els.bar.style.width = Math.max(0, Math.min(100, p)) + "%"; }
window.addEventListener("error", e => log("Page error:", e.message));
window.addEventListener("unhandledrejection", e => log("Unhandled:", e.reason?.message || String(e.reason)));

// ---------- settings ----------
const S = Object.assign({ engine: "cb", cbVoice: "starter:am_michael", delivery: "0.8", pace: "1", koVoice: "am_michael", speed: "0.95", pause: "0.3", polish: "warm", fmt: "mp3", device: "auto" },
  (() => { try { return JSON.parse(localStorage.getItem("vos3") || "{}"); } catch { return {}; } })());
function saveSettings(){
  Object.assign(S, { cbVoice: els.cbVoice.value || S.cbVoice, delivery: els.delivery.value, pace: els.pace.value, koVoice: els.koVoice.value, speed: els.speed.value, pause: els.pause.value, polish: els.polish.value, fmt: els.fmt.value, device: els.device.value });
  try { localStorage.setItem("vos3", JSON.stringify(S)); } catch {}
}
try { const t = localStorage.getItem("vos3_text"); if (t) els.text.value = t; } catch {}

// ---------- IndexedDB (saved voices + model cache fallback) ----------
function idbStore(dbName, storeName){
  let p = null;
  const open = () => p ??= new Promise((res, rej) => {
    const r = indexedDB.open(dbName, 1);
    r.onupgradeneeded = () => r.result.createObjectStore(storeName);
    r.onsuccess = () => res(r.result);
    r.onerror = () => rej(r.error);
    r.onblocked = () => rej(new Error("IndexedDB blocked"));
  });
  const run = async (mode, fn) => {
    const db = await open();
    return new Promise((res, rej) => {
      const tx = db.transaction(storeName, mode); const req = fn(tx.objectStore(storeName));
      tx.oncomplete = () => res(req ? req.result : undefined);
      tx.onerror = () => rej(tx.error); tx.onabort = () => rej(tx.error || new Error("IndexedDB aborted"));
    });
  };
  return { get: k => run("readonly", s => s.get(k)), set: (k, v) => run("readwrite", s => s.put(v, k)), del: k => run("readwrite", s => s.delete(k)) };
}
const kv = idbStore("voice-over-studio", "kv");
const fileStore = idbStore("voice-over-studio-models", "files");
const idbCache = {
  async match(key){
    try { const b = await fileStore.get(String(key)); if (!b) return undefined;
      return new Response(b, { headers: { "content-length": String(b.size), "content-type": "application/octet-stream" } }); }
    catch (e){ log("Cache read failed:", e.message); return undefined; }
  },
  async put(key, res){ try { await fileStore.set(String(key), await res.blob()); } catch (e){ log("Cache write failed:", e.message); } }
};
let cacheMode = null;
async function decideCache(){
  if (cacheMode) return cacheMode;
  try {
    if (!("caches" in self)) throw new Error("no Cache API");
    const c = await caches.open("vos-probe"); await c.put("https://probe.invalid/x", new Response("1")); await caches.delete("vos-probe");
    cacheMode = "browser";
  } catch { cacheMode = "indexedDB" in self ? "idb" : "none"; }
  log("Model storage:", cacheMode);
  return cacheMode;
}
async function applyEnv(env){
  if (!env) return;
  const m = await decideCache();
  try { env.allowLocalModels = false; } catch {}
  if (m === "idb"){ try { env.useBrowserCache = false; env.useCustomCache = true; env.customCache = idbCache; } catch {} }
}
function progressTracker(label){
  const files = {}; let last = 0;
  return p => {
    if (p && p.status === "progress" && p.file){
      files[p.file] = [p.loaded || 0, p.total || 0];
      let l = 0, t = 0; for (const [a, b] of Object.values(files)){ l += a; t += b; }
      const now = performance.now();
      if (now - last > 150 || (t && l >= t)){ last = now; setBar(t ? l / t * 100 : 0); setStatus(`${label}… ${(l / 1e6).toFixed(0)} / ${(t / 1e6).toFixed(0)} MB`); }
    }
  };
}

// ---------- Fast engine (Kokoro) ----------
let KO = null;
async function getKokoro(){
  if (KO) return KO;
  setStatus("Loading the fast voice engine…");
  const mod = await import(KOKORO_URL);
  await applyEnv(mod.env);
  KO = await mod.KokoroTTS.from_pretrained(KOKORO_ID, { dtype: "q8", device: "wasm", progress_callback: progressTracker("Downloading voice model (one time)") });
  log("Fast engine ready");
  return KO;
}

// ---------- Natural engine (Chatterbox Turbo) ----------
// Library 4.3.x ships a pre-release ONNX runtime (1.31-dev) that refuses these model files
// ("Can't create a session … /Slice … int32"). 4.2.0 / 4.0.1 run them, so we pin those.
let CB = null;
const planKey = p => `${p.v}|${p.cfg.device}`;
const lsGet = (k, d) => { try { return JSON.parse(localStorage.getItem(k)) ?? d; } catch { return d; } };
const lsSet = (k, v) => { try { localStorage.setItem(k, JSON.stringify(v)); } catch {} };
function markBad(key){ const b = new Set(lsGet("vos3_cb_bad", [])); b.add(key); lsSet("vos3_cb_bad", [...b]); }
async function gpuUsable(){
  if (els.device.value === "cpu" || !navigator.gpu) return false;
  try {
    const ad = await navigator.gpu.requestAdapter({ powerPreference: "high-performance" });
    if (ad && ad.features.has("shader-f16")) return true;
    log("Graphics card found, but it lacks fp16 support; using CPU.");
  } catch (e){ log("WebGPU check failed:", e.message); }
  return false;
}
// Setups to try, best first: graphics card, then CPU, on each library version.
async function cbPlans(){
  const gpu = await gpuUsable();
  const all = [];
  for (const v of TF_VERSIONS){ if (gpu) all.push({ v, cfg: CB_GPU }); all.push({ v, cfg: CB_CPU }); }
  const bad = new Set(lsGet("vos3_cb_bad", []));
  let plans = all.filter(p => !bad.has(planKey(p)));
  if (!plans.length){ lsSet("vos3_cb_bad", []); plans = all; }
  const good = lsGet("vos3_cb_ok", "");
  plans.sort((a, b) => (planKey(b) === good) - (planKey(a) === good));
  return plans;
}
// Library versions before 4.3 keep the model's working memory after each line; free it ourselves.
function patchKvRelease(T){
  try {
    const parent = Object.getPrototypeOf(T.ChatterboxModel.prototype);
    if (!parent || Object.prototype.hasOwnProperty.call(parent, "__vosPatched")) return;
    const orig = parent.generate;
    if (typeof orig !== "function") return;
    Object.defineProperty(parent, "generate", { configurable: true, writable: true, value: async function (args){
      const out = await orig.call(this, args);
      if (out && out.past_key_values && args && args.return_dict_in_generate) this.__vosKV = out.past_key_values;
      return out;
    } });
    Object.defineProperty(parent, "__vosPatched", { value: true });
  } catch (e){ log("Memory clean-up patch skipped:", e.message); }
}
async function loadCB(plan){
  const { v, cfg } = plan;
  setStatus("Loading the natural voice engine…");
  const T = await import(tfUrl(v));
  await applyEnv(T.env);
  const releaseKv = !/^4\.([3-9]|\d\d)\./.test(v);
  if (releaseKv) patchKvRelease(T);
  const prog = progressTracker(`Loading natural voice model (first time downloads ~${cfg.mb} MB)`);
  const processor = await T.AutoProcessor.from_pretrained(cfg.id, { progress_callback: prog });
  const model = await T.ChatterboxModel.from_pretrained(cfg.id, { device: cfg.device, dtype: cfg.dtype, progress_callback: prog });
  log(`Natural engine ready: library ${v}, ${cfg.device === "webgpu" ? "graphics card" : "CPU"}, ${cfg.id} (${cfg.dtype})`);
  return { T, processor, model, cfg, v, key: planKey(plan), releaseKv, speakers: new Map() };
}
async function dropCB(){ if (CB){ try { await CB.model.dispose(); } catch {} CB = null; } }
class EngineStartError extends Error {}
async function getCB(){
  const plans = await cbPlans();
  if (CB && CB.key === planKey(plans[0])) return CB;
  await dropCB();
  log("Natural engine setups to try:", plans.map(p => planKey(p)).join(", "));
  let lastErr = null;
  for (let i = 0; i < plans.length; i++){
    const p = plans[i];
    if (i > 0) setStatus(`That setup didn't work on this computer — trying another (${i + 1} of ${plans.length})…`);
    try {
      CB = await loadCB(p);
      lsSet("vos3_cb_ok", planKey(p));
      return CB;
    } catch (e){
      if (isNetErr(e)) throw e;
      lastErr = e;
      log(`Natural engine setup ${planKey(p)} (${p.cfg.id}) failed:`, e);
      markBad(planKey(p));
    }
  }
  const err = new EngineStartError("The natural voice engine couldn't start on this computer.");
  err.cause = lastErr;
  throw err;
}
async function cbSpeaker(cb, key, audio){
  if (cb.speakers.has(key)) return cb.speakers.get(key);
  const emb = await cb.model.encode_speech(new cb.T.Tensor("float32", audio, [1, audio.length]));
  cb.speakers.set(key, emb);
  return emb;
}
async function cbGenerate(cb, emb, text, temp){
  const inputs = await cb.processor._call(text);
  const promptLen = inputs.input_ids.dims[1];
  const procs = [speechRepPenalty(promptLen, 1.2)];
  const gen = { max_new_tokens: Math.min(1000, Math.ceil(text.length * 3) + 75), repetition_penalty: 1.0 };
  if (temp > 0){ Object.assign(gen, { do_sample: true, temperature: temp, top_k: 1000 }); procs.push(topPWarper(0.95)); }
  else gen.do_sample = false;
  try {
    const wav = await cb.model.generate({ ...inputs, ...emb, ...gen, logits_processor: procs });
    const w = wav.type === "float32" ? wav : wav.to("float32");
    return Float32Array.from(w.data);
  } finally {
    if (cb.releaseKv){
      const kv = cb.model.__vosKV; cb.model.__vosKV = null;
      if (kv){ try { await kv.dispose(); } catch (e){ log("Memory clean-up:", e.message); } }
    }
  }
}
async function cbSayChecked(cb, emb, text, temp){
  const est = estSecs(text);
  let best = null, bestErr = Infinity;
  for (let attempt = 0; attempt < 2; attempt++){
    const a = await cbGenerate(cb, emb, text, attempt === 0 ? temp : (temp > 0 ? temp : 0.7));
    const dur = trimEdges(a).length / SR;
    const err = dur > est ? dur / est : est / Math.max(dur, 0.05);
    if (err < bestErr){ best = a; bestErr = err; }
    if (dur <= est * 2.1 + 1.5 && (dur >= est * 0.4 || est < 1.2)) break;
    log(`A part came out ${dur.toFixed(1)} s (expected ~${est.toFixed(1)} s); making another take.`);
  }
  return best;
}

// ---------- voices ----------
let customVoice = null; // {audio, label, at}
async function loadCustomVoice(){ try { customVoice = (await kv.get("voice:custom")) || null; } catch { customVoice = null; } }
function fillVoiceSelects(){
  const cur = els.cbVoice.value || S.cbVoice;
  els.cbVoice.innerHTML = "";
  const g1 = document.createElement("optgroup"); g1.label = "Starter voices";
  for (const id of STARTERS){ const o = document.createElement("option"); o.value = "starter:" + id; o.textContent = voiceName(id); g1.append(o); }
  els.cbVoice.append(g1);
  if (customVoice){
    const g2 = document.createElement("optgroup"); g2.label = "Your voice";
    const o = document.createElement("option"); o.value = "custom"; o.textContent = `${customVoice.label} (${(customVoice.audio.length / SR).toFixed(0)} s)`; g2.append(o);
    els.cbVoice.append(g2);
  }
  els.cbVoice.value = [...els.cbVoice.options].some(o => o.value === cur) ? cur : "starter:am_michael";
  els.delVoice.hidden = !customVoice;
  if (!els.koVoice.options.length){ for (const [id, name] of KO_VOICES){ const o = document.createElement("option"); o.value = id; o.textContent = name; els.koVoice.append(o); } }
  els.koVoice.value = S.koVoice;
}
async function getRef(voiceKey){
  if (voiceKey === "custom"){
    if (!customVoice) throw new Error("No saved voice yet. Record or upload one first.");
    return customVoice.audio;
  }
  const id = voiceKey.split(":")[1];
  const key = `ref:${id}:v1`;
  try { const c = await kv.get(key); if (c && c.length > SR * 4) return c; } catch {}
  const tts = await getKokoro();
  setStatus(`Creating the ${voiceName(id).split(" ·")[0]} starter voice…`);
  const a = await tts.generate(REF_TEXT, { voice: id, speed: 0.92 });
  const ref = prepRef(a.audio);
  try { await kv.set(key, ref); } catch {}
  return ref;
}
function speakerKey(voiceKey){ return voiceKey === "custom" ? "custom:" + (customVoice?.at || 0) : voiceKey; }

async function decodeToMono(arrayBuffer){
  const ctx = new OfflineAudioContext(1, 1, SR);
  const buf = await ctx.decodeAudioData(arrayBuffer);
  const n = buf.length, out = new Float32Array(n);
  for (let c = 0; c < buf.numberOfChannels; c++){ const d = buf.getChannelData(c); for (let i = 0; i < n; i++) out[i] += d[i] / buf.numberOfChannels; }
  return out;
}
async function saveCustomVoice(raw, label){
  const audio = prepRef(raw);
  if (audio.length < SR * 5) throw new Error(`That clip has only ${(audio.length / SR).toFixed(1)} s of speech. It needs at least 5 seconds.`);
  customVoice = { audio, label, at: Date.now() };
  try { await kv.set("voice:custom", customVoice); } catch (e){ log("Couldn't save voice for next time:", e.message); }
  fillVoiceSelects(); els.cbVoice.value = "custom"; saveSettings();
  setStatus(`Saved "${label}" (${(audio.length / SR).toFixed(1)} s). Click Preview to hear it.`, "ok");
}

// recording
let rec = null;
els.recBtn.onclick = async () => {
  if (rec) return;
  els.upPanel.hidden = true;
  try {
    const stream = await navigator.mediaDevices.getUserMedia({ audio: { echoCancellation: false, noiseSuppression: true, autoGainControl: true, channelCount: 1 } });
    const mr = new MediaRecorder(stream), chunks = [];
    mr.ondataavailable = e => { if (e.data && e.data.size) chunks.push(e.data); };
    const done = new Promise(r => mr.onstop = r);
    mr.start(250);
    const t0 = performance.now();
    rec = { mr, stream, chunks, done, timer: setInterval(() => { const s = (performance.now() - t0) / 1000; els.recTime.textContent = s.toFixed(0) + " s"; if (s >= 15) stopRec(); }, 200) };
    els.recPanel.hidden = false; els.recBtn.disabled = true; setStatus("Recording… read the text above.");
  } catch (e){ log(e); setStatus(e.name === "NotAllowedError" ? "Microphone access was blocked. Allow it in the browser's address bar and try again." : "Couldn't start the microphone: " + e.message, "err"); }
};
async function stopRec(){
  if (!rec) return;
  const r = rec; rec = null; clearInterval(r.timer);
  try { r.mr.stop(); await r.done; } catch {}
  r.stream.getTracks().forEach(t => t.stop());
  els.recPanel.hidden = true; els.recBtn.disabled = false; els.recTime.textContent = "0 s";
  try {
    const blob = new Blob(r.chunks, { type: r.mr.mimeType || "audio/webm" });
    await saveCustomVoice(await decodeToMono(await blob.arrayBuffer()), "My recording");
  } catch (e){ log(e); setStatus(e.message, "err"); }
}
els.recStop.onclick = stopRec;
els.upBtn.onclick = () => { els.recPanel.hidden = true; els.upPanel.hidden = !els.upPanel.hidden; };
els.consent.onchange = () => els.upPick.disabled = !els.consent.checked;
els.upPick.onclick = () => els.upFile.click();
els.upFile.onchange = async () => {
  const f = els.upFile.files[0]; els.upFile.value = "";
  if (!f) return;
  try {
    setStatus("Reading the clip…");
    const label = f.name.replace(/\.[^.]+$/, "").slice(0, 40) || "Uploaded voice";
    await saveCustomVoice(await decodeToMono(await f.arrayBuffer()), label);
    els.upPanel.hidden = true;
  } catch (e){ log(e); setStatus(e.name === "EncodingError" ? "Couldn't read that file. Try an MP3 or WAV." : e.message, "err"); }
};
els.delVoice.onclick = async () => {
  try { await kv.del("voice:custom"); } catch {}
  customVoice = null; fillVoiceSelects(); saveSettings(); setStatus("Removed your saved voice.");
};

// ---------- audio finishing ----------
async function polish(samples, mode){
  if (mode === "raw" || !samples.length) return samples;
  const ctx = new OfflineAudioContext(1, samples.length, SR);
  const buf = ctx.createBuffer(1, samples.length, SR); buf.copyToChannel(samples, 0);
  const src = ctx.createBufferSource(); src.buffer = buf;
  const f = (type, freq, gain, Q = 0.7) => { const b = ctx.createBiquadFilter(); b.type = type; b.frequency.value = freq; b.gain.value = gain; b.Q.value = Q; return b; };
  const warm = mode === "warm";
  const chain = [f("highpass", 70, 0, 0.7), f("lowshelf", 160, warm ? 2.5 : 1), f("peaking", 380, warm ? -1.5 : -0.5, 1.0), f("peaking", 3200, warm ? 1.8 : 1, 0.9), f("highshelf", 7500, warm ? -2.5 : -1.5)];
  const comp = ctx.createDynamicsCompressor();
  comp.threshold.value = warm ? -22 : -18; comp.ratio.value = warm ? 3 : 2; comp.knee.value = 8; comp.attack.value = 0.006; comp.release.value = 0.18;
  let node = src; for (const c of chain){ node.connect(c); node = c; }
  node.connect(comp); comp.connect(ctx.destination); src.start();
  return (await ctx.startRendering()).getChannelData(0);
}
async function encodeMp3(samples){
  const { Mp3Encoder } = await import(LAME_URL);
  const enc = new Mp3Encoder(1, SR, 160);
  const pcm = new Int16Array(samples.length);
  for (let i = 0; i < samples.length; i++){ const s = Math.max(-1, Math.min(1, samples[i])); pcm[i] = s < 0 ? s * 0x8000 : s * 0x7FFF; }
  const parts = [];
  for (let i = 0; i < pcm.length; i += 1152){ const b = enc.encodeBuffer(pcm.subarray(i, i + 1152)); if (b.length) parts.push(new Uint8Array(b)); }
  const end = enc.flush(); if (end.length) parts.push(new Uint8Array(end));
  return new Blob(parts, { type: "audio/mpeg" });
}

// ---------- generation ----------
let parts = [], lastCtx = null, stopFlag = false, busyNow = false, urls = [];
function isNetErr(e){ return /failed to fetch|networkerror|load failed|err_internet|err_connection|network/i.test(e?.message || String(e)); }
function friendlyError(e){
  const msg = e?.message || String(e);
  if (isNetErr(e)) return window.top !== window
    ? "Can't download the voice model inside this preview window. Download the file and open it directly in Chrome or Edge."
    : "Couldn't download the voice model from huggingface.co. Check your internet, VPN, firewall or office network, then try again.";
  if (/out of memory|allocation|array buffer|RangeError: Array|memory access|Aborted\(\)/i.test(msg + " " + (e?.cause?.message || ""))) return "Your computer ran out of memory for the natural voice. Close other tabs and apps and try again, or switch to the Fast engine.";
  if (e instanceof EngineStartError) return "The natural voice couldn't start on this computer. Open Help below → Copy details, and send them to me. The Fast engine still works meanwhile.";
  return "Error: " + msg;
}
function busy(on){
  busyNow = on;
  for (const b of [els.go, els.previewBtn, els.engCb, els.engKo, els.recBtn, els.upBtn]) b.disabled = on;
  els.stop.disabled = !on;
  els.parts.querySelectorAll("button.redo").forEach(b => b.disabled = on || b.dataset.off === "1");
}
// Make sure a saved run still points at a live model (e.g. after switching CPU/graphics card).
async function refreshCtx(ctx){
  if (ctx.engine !== "cb") return ctx;
  const cb = await getCB();
  if (cb === ctx.cb) return ctx;
  return { ...ctx, cb, emb: await cbSpeaker(cb, speakerKey(ctx.voiceKey), await getRef(ctx.voiceKey)) };
}
async function prepareRun(engine){
  if (engine === "cb"){
    const voiceKey = els.cbVoice.value;
    const ref = await getRef(voiceKey);
    const cb = await getCB();
    setStatus("Learning the voice…");
    const emb = await cbSpeaker(cb, speakerKey(voiceKey), ref);
    return { engine, cb, emb, voiceKey, temp: +els.delivery.value, pace: +els.pace.value, label: voiceName(voiceKey.split(":")[1] || "").split(" ·")[0] || "custom" };
  }
  await getKokoro();
  return { engine, voice: els.koVoice.value, speed: +els.speed.value, label: els.koVoice.value.split("_")[1] };
}
async function renderPart(p, ctx){
  if (!p.t) return new Float32Array(0);
  let a;
  if (ctx.engine === "cb"){
    try { a = await cbSayChecked(ctx.cb, ctx.emb, p.t, ctx.temp); }
    catch (e){
      if (ctx.cb.cfg.device !== "webgpu" || isNetErr(e)) throw e;
      log(`Graphics card failed while speaking (library ${ctx.cb.v}), switching setup:`, e);
      setStatus("The graphics card had a problem — switching to CPU (slower)…");
      markBad(ctx.cb.key); await dropCB();
      ctx.cb = await getCB();
      ctx.emb = await cbSpeaker(ctx.cb, speakerKey(ctx.voiceKey), await getRef(ctx.voiceKey));
      a = await cbSayChecked(ctx.cb, ctx.emb, p.t, ctx.temp);
    }
    a = trimEdges(a);
    if (Math.abs(ctx.pace - 1) > 0.005) a = timeStretch(a, ctx.pace);
  } else {
    const tts = await getKokoro();
    const sp = Math.max(0.5, ctx.speed * (1 + (Math.random() - 0.5) * 0.05));
    a = trimEdges((await tts.generate(p.t, { voice: ctx.voice, speed: sp })).audio);
  }
  return fade(a, 6);
}
function stamp(){ const d = new Date(), z = n => String(n).padStart(2, "0"); return `${d.getFullYear()}-${z(d.getMonth() + 1)}-${z(d.getDate())}_${z(d.getHours())}-${z(d.getMinutes())}-${z(d.getSeconds())}`; }
async function mixAndShow(note){
  if (!parts.length || !parts.some(p => p.audio && p.audio.length)) return;
  const pause = +els.pause.value;
  const ready = parts.filter(p => p.audio);
  for (const p of ready) p.gapAfter = typeof p.gap === "number" ? p.gap : pause * p.factor * p.jit;
  let all = assemble(ready);
  all = await polish(all, els.polish.value);
  all = normalize(Float32Array.from(all));
  let blob = null, ext = "wav";
  if (els.fmt.value === "mp3"){
    try { blob = await encodeMp3(all); ext = "mp3"; } catch (e){ log("MP3 export didn't work, saving WAV instead:", e.message); }
  }
  if (!blob) blob = encodeWav(all, SR);
  const url = URL.createObjectURL(blob); urls.push(url);
  const name = `voiceover_${(lastCtx?.label || "voice").replace(/[^A-Za-z0-9-]/g, "")}_${stamp()}.${ext}`;
  els.player.src = url; els.player.hidden = false;
  els.dl.href = url; els.dl.download = name; els.dlRow.hidden = false;
  els.dlBtn.textContent = "Download " + ext.toUpperCase();
  els.dlInfo.textContent = `${(all.length / SR).toFixed(1)} s · ${(blob.size / 1e6).toFixed(1)} MB`;
  if (note){
    const li = document.createElement("li");
    li.innerHTML = `<span class="t"></span><audio controls preload="none"></audio><a>Download</a>`;
    li.querySelector(".t").textContent = `${note} · ${(all.length / SR).toFixed(1)} s · ${els.text.value.trim().slice(0, 80)}`;
    li.querySelector("audio").src = url;
    const a = li.querySelector("a"); a.href = url; a.download = name;
    els.hist.prepend(li); els.histCard.hidden = false;
    while (els.hist.children.length > 10) els.hist.lastElementChild.remove();
  }
  return all.length / SR;
}
let actx = null, curSrc = null;
function playFloat(a){
  try { actx ??= new AudioContext({ sampleRate: SR }); } catch { actx ??= new AudioContext(); }
  try { curSrc?.stop(); } catch {}
  const b = actx.createBuffer(1, Math.max(1, a.length), SR); if (a.length) b.copyToChannel(a, 0);
  const s = actx.createBufferSource(); s.buffer = b; s.connect(actx.destination); s.start(); curSrc = s;
}
function renderParts(activeIdx = -1){
  els.partsBox.hidden = !parts.length;
  els.parts.innerHTML = "";
  parts.forEach((p, i) => {
    const li = document.createElement("li");
    if (i === activeIdx) li.className = "busy";
    li.innerHTML = `<span class="n">${i + 1}</span><span class="t"></span><span class="d"></span><button class="ghost play" type="button" title="Play this part">▶</button><button class="ghost redo" type="button" title="Make a new take of this part">↻ New take</button>`;
    li.querySelector(".t").textContent = p.t || `(pause ${p.gap} s)`;
    li.querySelector(".t").title = p.t;
    li.querySelector(".d").textContent = p.audio ? (p.audio.length / SR).toFixed(1) + " s" : (i === activeIdx ? "…" : "");
    const play = li.querySelector(".play"), redo = li.querySelector(".redo");
    play.disabled = !p.audio || !p.audio.length;
    play.onclick = () => playFloat(p.audio);
    if (!p.t) redo.dataset.off = "1";
    redo.disabled = busyNow || !p.t || !lastCtx;
    redo.onclick = () => retake(i);
    els.parts.append(li);
  });
}
async function retake(i){
  if (busyNow || !lastCtx) return;
  busy(true);
  try {
    setStatus(`Making a new take of part ${i + 1}…`);
    renderParts(i);
    lastCtx = await refreshCtx(lastCtx);
    parts[i].audio = await renderPart(parts[i], lastCtx);
    renderParts();
    await mixAndShow(`New take of part ${i + 1}`);
    setStatus(`New take of part ${i + 1} is in. Listen above, or click ↻ again.`, "ok");
    playFloat(parts[i].audio);
  } catch (e){ log(e); setStatus(friendlyError(e), "err"); renderParts(); }
  finally { busy(false); }
}
async function generate(){
  const raw = els.text.value.trim();
  if (!raw){ setStatus("Type or paste a script first.", "err"); return; }
  const engine = S.engine;
  const chunks = splitScript(raw, engine);
  if (!chunks.some(c => c.t)){ setStatus("There's nothing to say in the script.", "err"); return; }
  busy(true); stopFlag = false; setBar(0);
  const t0 = performance.now();
  try {
    const ctx = await prepareRun(engine);
    lastCtx = ctx;
    parts = chunks.map(c => ({ ...c, audio: null }));
    const total = parts.reduce((s, p) => s + p.t.length, 0) || 1;
    let done = 0; const tg = performance.now();
    for (let i = 0; i < parts.length; i++){
      if (stopFlag) break;
      let eta = "";
      if (done > 0){ const left = (performance.now() - tg) / done * (total - done) / 1000; eta = left > 5 ? ` About ${left > 90 ? Math.round(left / 60) + " min" : Math.round(left) + " s"} left.` : ""; }
      setStatus(`Speaking part ${i + 1} of ${parts.length}…${eta}`);
      setBar(done / total * 100);
      renderParts(i);
      parts[i].audio = await renderPart(parts[i], ctx);
      done += parts[i].t.length;
    }
    parts = parts.filter(p => p.audio);
    renderParts();
    if (!parts.length){ setStatus("Stopped."); return; }
    setStatus("Mixing…");
    const secs = await mixAndShow(engine === "cb" ? "Natural" : "Fast");
    setBar(100);
    setStatus(`${stopFlag ? "Stopped early — " : "Done — "}${secs.toFixed(1)} s of audio in ${((performance.now() - t0) / 1000).toFixed(0)} s.`, "ok");
    els.player.play().catch(() => {});
  } catch (e){ log(e); setStatus(friendlyError(e), "err"); renderParts(); }
  finally { busy(false); }
}
async function preview(){
  busy(true); setBar(0);
  try {
    const engine = S.engine;
    const ctx = await prepareRun(engine);
    setStatus("Making a short preview…");
    const t = engine === "cb" ? puncNormCB(PREVIEW_TEXT) : PREVIEW_TEXT;
    const a = await renderPart({ t }, ctx);
    playFloat(a);
    setStatus("Playing the preview.", "ok"); setBar(100);
  } catch (e){ log(e); setStatus(friendlyError(e), "err"); }
  finally { busy(false); }
}
els.go.onclick = generate;
els.previewBtn.onclick = preview;
els.stop.onclick = () => { stopFlag = true; setStatus("Stopping after the current part…"); };

// ---------- UI wiring ----------
function insertAtCursor(txt){
  const ta = els.text, s = ta.selectionStart ?? ta.value.length, e = ta.selectionEnd ?? s;
  const before = ta.value.slice(0, s), after = ta.value.slice(e);
  const pre = before && !/\s$/.test(before) ? " " : "", post = after && !/^\s/.test(after) ? " " : "";
  ta.value = before + pre + txt + post + after;
  const pos = (before + pre + txt + post).length; ta.focus(); ta.setSelectionRange(pos, pos);
  onText();
}
for (const t of [...SOUND_TAGS, "pause"]){ const b = document.createElement("button"); b.type = "button"; b.className = "chip"; b.textContent = "[" + t + "]"; b.onclick = () => insertAtCursor("[" + t + "]"); els.soundChips.append(b); }
for (const t of STYLE_TAGS){ const b = document.createElement("button"); b.type = "button"; b.className = "chip"; b.textContent = "[" + t + "]"; b.onclick = () => insertAtCursor("[" + t + "]"); els.styleChips.append(b); }
function setEngine(e){
  S.engine = e;
  els.engCb.classList.toggle("on", e === "cb"); els.engKo.classList.toggle("on", e === "ko");
  els.cbBox.hidden = e !== "cb"; els.koBox.hidden = e !== "ko";
  els.engNote.textContent = e === "cb"
    ? "Most human-sounding. First use downloads about 560–720 MB once, then it works offline. Takes a bit longer to generate."
    : "Quick and light (about 90 MB), but sounds more robotic. Sounds like [laugh] are skipped.";
  saveSettings(); onText();
}
els.engCb.onclick = () => setEngine("cb");
els.engKo.onclick = () => setEngine("ko");
let textTimer = 0;
function onText(){
  const txt = els.text.value;
  const w = (stripTags(txt.replace(new RegExp(PAUSE_RE.source, "gi"), " ")).match(/\S+/g) || []).length;
  els.wc.textContent = w + " words";
  const rate = S.engine === "cb" ? 2.6 * (+els.pace.value) : 2.5 * (+els.speed.value);
  const secs = Math.round(w / rate);
  els.est.textContent = "~" + (secs >= 60 ? Math.floor(secs / 60) + " min " + (secs % 60) + " s" : secs + " s");
  clearTimeout(textTimer); textTimer = setTimeout(() => { try { localStorage.setItem("vos3_text", txt); } catch {} }, 400);
}
function labels(){
  els.paceV.textContent = (+els.pace.value).toFixed(2) + "×";
  els.speedV.textContent = (+els.speed.value).toFixed(2) + "×";
  els.pauseV.textContent = (+els.pause.value).toFixed(2) + " s";
}
els.text.addEventListener("input", onText);
for (const el of [els.pace, els.speed, els.pause, els.delivery, els.cbVoice, els.koVoice, els.device, els.polish, els.fmt]){
  el.addEventListener("input", () => { labels(); saveSettings(); onText(); });
}
let remixTimer = 0;
for (const el of [els.pause, els.polish, els.fmt]){
  el.addEventListener("change", () => {
    if (busyNow || !parts.length) return;
    clearTimeout(remixTimer);
    remixTimer = setTimeout(async () => { try { await mixAndShow(""); setStatus("Re-mixed with the new settings.", "ok"); } catch (e){ log(e); } }, 250);
  });
}

// init
els.delivery.value = S.delivery; els.pace.value = S.pace; els.speed.value = S.speed; els.pause.value = S.pause;
els.polish.value = S.polish; els.fmt.value = S.fmt; els.device.value = S.device;
await loadCustomVoice();
fillVoiceSelects();
labels(); setEngine(S.engine);
if (window.top !== window) setStatus("Tip: download this file and open it in Chrome or Edge — the voice models can't download inside a preview window.", "err");
log("Ready.", `WebGPU: ${!!navigator.gpu}`, `page: ${location.protocol}`);

window.__vos = { splitScript, puncNormCB, expandCommon, splitSentences, groupChunks, estSecs, speechRepPenalty, topPWarper, trimEdges, fade, timeStretch, prepRef, assemble, normalize, encodeWav, idbCache, decideCache, state: () => ({ parts, S, lastCtx, customVoice }) };
}
</script>
</body>
</html>
