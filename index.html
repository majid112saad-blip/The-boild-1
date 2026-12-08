const BACKROOMS_MOD_CONFIG = {
  mapScaleMultiplier: 1.8,
  cakeCountMultiplier: 2.2,
  lightMultiplier: 0.72,
  jumpscareDurationMs: 1100
};

function applyDimLighting(sceneOrElement) {
  if (!sceneOrElement) return;
  if (sceneOrElement.style) {
    sceneOrElement.style.filter = `brightness(${BACKROOMS_MOD_CONFIG.lightMultiplier}) contrast(1.15)`;
  }
}

function playJumpscareSound() {
  const AudioCtx = window.AudioContext || window.webkitAudioContext;
  if (!AudioCtx) return;

  const ctx = new AudioCtx();
  const osc = ctx.createOscillator();
  const gain = ctx.createGain();

  osc.type = "sawtooth";
  osc.frequency.setValueAtTime(140, ctx.currentTime);
  osc.frequency.exponentialRampToValueAtTime(780, ctx.currentTime + 0.14);
  osc.frequency.exponentialRampToValueAtTime(190, ctx.currentTime + 0.9);

  gain.gain.setValueAtTime(0.35, ctx.currentTime);
  gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.95);

  osc.connect(gain);
  gain.connect(ctx.destination);

  osc.start();
  osc.stop(ctx.currentTime + 0.95);
}

function createBoiledOneJumpscareLayer() {
  let overlay = document.getElementById("boiled-one-jumpscare");
  if (overlay) return overlay;

  overlay = document.createElement("div");
  overlay.id = "boiled-one-jumpscare";
  overlay.style.cssText = `
    position: fixed;
    inset: 0;
    z-index: 999999;
    display: none;
    align-items: center;
    justify-content: center;
    background: rgba(8, 0, 0, 0.92);
    overflow: hidden;
    pointer-events: none;
  `;

  overlay.innerHTML = `
    <div id="boiled-one-lunge" style="
      width: 240px;
      height: 300px;
      border-radius: 46% 46% 38% 38%;
      background: radial-gradient(circle at 50% 35%, #5a463c 0%, #241814 75%);
      border: 3px solid #120907;
      box-shadow: 0 0 80px rgba(0, 0, 0, 0.95);
      position: relative;
      transform: scale(0.25);
      transition: transform 0.16s cubic-bezier(0.15, 0.95, 0.35, 1);
    ">
      <div style="
        position: absolute;
        top: 34%;
        left: 24%;
        width: 22px;
        height: 22px;
        border-radius: 50%;
        background: #fff5e4;
        box-shadow: 0 0 12px #fff;
      "></div>
      <div style="
        position: absolute;
        top: 34%;
        right: 24%;
        width: 22px;
        height: 22px;
        border-radius: 50%;
        background: #fff5e4;
        box-shadow: 0 0 12px #fff;
      "></div>
      <div style="
        position: absolute;
        bottom: 22%;
        left: 50%;
        transform: translateX(-50%);
        width: 86px;
        height: 54px;
        border-radius: 50%;
        background: #140505;
        border: 3px solid #7d3b32;
      "></div>
    </div>
  `;

  const shakeStyle = document.createElement("style");
  shakeStyle.textContent = `
    @keyframes boiledShake {
      0% { transform: scale(1.35) translate(-14px, 10px) rotate(-4deg); }
      25% { transform: scale(1.65) translate(16px, -12px) rotate(4deg); }
      50% { transform: scale(1.85) translate(-18px, -8px) rotate(-3deg); }
      75% { transform: scale(1.75) translate(14px, 12px) rotate(3deg); }
      100% { transform: scale(1.5) translate(0px, 0px) rotate(0deg); }
    }
    #boiled-one-lunge.active-lunge {
      animation: boiledShake 0.14s infinite;
    }
  `;

  document.head.appendChild(shakeStyle);
  document.body.appendChild(overlay);
  return overlay;
}

function triggerBoiledOneJumpscare() {
  const overlay = createBoiledOneJumpscareLayer();
  const lunge = document.getElementById("boiled-one-lunge");

  overlay.style.display = "flex";
  playJumpscareSound();

  requestAnimationFrame(() => {
    if (lunge) {
      lunge.style.transform = "scale(1.6)";
      lunge.classList.add("active-lunge");
    }
  });

  setTimeout(() => {
    if (lunge) {
      lunge.classList.remove("active-lunge");
      lunge.style.transform = "scale(0.25)";
    }
    overlay.style.display = "none";
  }, BACKROOMS_MOD_CONFIG.jumpscareDurationMs);
}
