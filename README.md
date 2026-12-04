# christmas-tree
christmas-tree
[christmas-tree.html](https://github.com/user-attachments/files/35883074/christmas-tree.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
<title>3D 粒子圣诞树 · Merry Christmas</title>
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Cpath d='M32 4l4.6 12.6L50 14l-7 10.6L56 32l-13 7.4L50 50l-13.4-2.6L32 60l-4.6-12.6L14 50l7-10.6L8 32l13-7.4L14 14l13.4 2.6z' fill='%23ffd27a'/%3E%3C/svg%3E" />
<style>
  * { box-sizing: border-box; }
  html, body {
    height: 100%;
    margin: 0;
    background: #02040a;
    overflow: hidden;
  }
  body {
    font-family: "PingFang SC", "Microsoft YaHei", -apple-system, sans-serif;
    color: #e8f1ff;
    -webkit-font-smoothing: antialiased;
    user-select: none;
  }
  #scene {
    position: fixed;
    inset: 0;
    display: block;
    width: 100%;
    height: 100%;
    touch-action: none;
    cursor: grab;
  }
  .vignette {
    position: fixed;
    inset: 0;
    z-index: 2;
    pointer-events: none;
    background: radial-gradient(ellipse at 50% 44%, rgba(0,0,0,0) 34%, rgba(0,0,0,.16) 68%, rgba(0,0,0,.52) 100%);
  }
  .hud {
    position: fixed;
    z-index: 3;
    top: clamp(24px, 5vh, 56px);
    left: clamp(20px, 4.2vw, 68px);
    pointer-events: none;
  }
  .eyebrow {
    font-size: 10px;
    letter-spacing: .42em;
    color: rgba(158, 190, 218, .75);
    margin-bottom: 15px;
    text-transform: uppercase;
  }
  h1 {
    margin: 0;
    font-family: "Times New Roman", "Songti SC", "Noto Serif SC", serif;
    font-weight: 600;
    font-size: clamp(42px, 6vw, 88px);
    line-height: .92;
    letter-spacing: .005em;
    background: linear-gradient(115deg, #fff3cf 0%, #ffd27a 32%, #fff9e6 56%, #f5b34f 100%);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    filter: drop-shadow(0 8px 30px rgba(255, 178, 70, .18));
  }
  h1 span {
    display: inline-block;
    font-size: .62em;
    letter-spacing: .06em;
    margin-top: 8px;
  }
  .sub {
    margin: 20px 0 0;
    font-size: 11px;
    letter-spacing: .32em;
    color: rgba(170, 202, 224, .72);
  }
  .sub::after {
    content: "";
    display: block;
    width: 64px;
    height: 1px;
    margin-top: 18px;
    background: linear-gradient(90deg, rgba(255, 205, 130, .85), rgba(255, 205, 130, 0));
  }
  .panel {
    position: fixed;
    z-index: 4;
    top: clamp(20px, 4vh, 48px);
    right: clamp(16px, 3.4vw, 56px);
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
    justify-content: flex-end;
    max-width: 340px;
  }
  .btn {
    appearance: none;
    -webkit-appearance: none;
    border: 1px solid rgba(180, 220, 255, .16);
    background: rgba(7, 17, 29, .42);
    color: #dbeaff;
    padding: 10px 18px;
    border-radius: 999px;
    font-size: 12px;
    letter-spacing: .16em;
    font-family: inherit;
    cursor: pointer;
    backdrop-filter: blur(14px);
    -webkit-backdrop-filter: blur(14px);
    transition: border-color .25s ease, color .25s ease, box-shadow .25s ease, transform .25s ease;
  }
  .btn:hover {
    border-color: rgba(255, 210, 130, .55);
    color: #ffe8b8;
    box-shadow: 0 0 24px rgba(255, 190, 90, .16);
    transform: translateY(-1px);
  }
  .btn.active {
    border-color: rgba(120, 255, 200, .45);
    color: #b8ffe4;
    box-shadow: 0 0 22px rgba(80, 255, 185, .12);
  }
  .hint {
    position: fixed;
    z-index: 4;
    left: 50%;
    bottom: clamp(18px, 4vh, 40px);
    transform: translateX(-50%);
    display: flex;
    align-items: center;
    gap: 20px;
    padding: 11px 24px;
    border-radius: 999px;
    background: rgba(4, 11, 19, .38);
    border: 1px solid rgba(140, 180, 210, .12);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    color: rgba(185, 212, 232, .68);
    font-size: 11px;
    letter-spacing: .16em;
    white-space: nowrap;
  }
  .hint span::before {
    content: "";
    display: inline-block;
    width: 3px;
    height: 3px;
    border-radius: 50%;
    background: rgba(255, 202, 120, .85);
    margin-right: 8px;
    vertical-align: middle;
  }
  .loader {
    position: fixed;
    inset: 0;
    z-index: 10;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 22px;
    background: #02040a;
    transition: opacity 1s ease;
  }
  .loader.hidden {
    opacity: 0;
    pointer-events: none;
  }
  .loader .ring {
    width: 44px;
    height: 44px;
    border-radius: 50%;
    border: 1px solid rgba(255, 205, 130, .16);
    border-top-color: #ffd188;
    animation: spin 1.1s linear infinite;
  }
  .loader p {
    margin: 0;
    font-size: 11px;
    letter-spacing: .4em;
    color: rgba(180, 206, 228, .7);
  }
  @keyframes spin { to { transform: rotate(360deg); } }
  @media (max-width: 720px) {
    .hud { top: 22px; left: 20px; }
    .eyebrow { font-size: 9px; letter-spacing: .32em; margin-bottom: 10px; }
    h1 { font-size: clamp(38px, 12vw, 56px); }
    .sub { font-size: 10px; letter-spacing: .22em; margin-top: 14px; }
    .sub::after { margin-top: 12px; width: 46px; }
    .panel { top: 18px; right: 14px; gap: 7px; max-width: 220px; }
    .btn { padding: 8px 12px; font-size: 11px; letter-spacing: .1em; }
    .hint { gap: 12px; padding: 9px 16px; font-size: 10px; letter-spacing: .1em; }
    .hint span:nth-child(n+3) { display: none; }
  }
</style>
</head>
<body>
<canvas id="scene"></canvas>
<div class="vignette"></div>

<header class="hud">
  <div class="eyebrow">3D PARTICLE · CHRISTMAS</div>
  <h1>Merry<br><span>Christmas</span></h1>
  <p class="sub">雪山 · 极光 · 飘雪 · 烟花</p>
</header>

<nav class="panel">
  <button class="btn" id="btnScatter" type="button">散开</button>
  <button class="btn" id="btnFirework" type="button">烟花</button>
  <button class="btn active" id="btnSnow" type="button">飘雪</button>
</nav>

<div class="hint">
  <span>拖拽旋转</span>
  <span>滚轮缩放</span>
  <span>点击聚散</span>
  <span>双击烟花</span>
</div>

<div class="loader" id="loader">
  <div class="ring"></div>
  <p>正在点亮圣诞树</p>
</div>

<script>
  window.__sceneReady = false;
  setTimeout(function () {
    if (!window.__sceneReady) {
      var p = document.querySelector("#loader p");
      if (p) p.textContent = "加载失败，请检查网络后刷新";
    }
  }, 12000);
</script>

<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/"
  }
}
</script>

<script type="module">
import * as THREE from "three";
import { EffectComposer } from "three/addons/postprocessing/EffectComposer.js";
import { RenderPass } from "three/addons/postprocessing/RenderPass.js";
import { UnrealBloomPass } from "three/addons/postprocessing/UnrealBloomPass.js";
import { OutputPass } from "three/addons/postprocessing/OutputPass.js";

/* ---------- helpers ---------- */
const clamp = (v, a, b) => Math.min(b, Math.max(a, v));
const rand = (a, b) => a + Math.random() * (b - a);
const easeInOutCubic = (t) => (t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2);

function mulberry32(a) {
  return function () {
    a |= 0;
    a = (a + 0x6d2b79f5) | 0;
    let t = Math.imul(a ^ (a >>> 15), 1 | a);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}

function makeNoise1D(seed) {
  const rng = mulberry32(seed);
  const n = 128;
  const table = new Float32Array(n);
  for (let i = 0; i < n; i++) table[i] = rng();
  return (x) => {
    const xi = Math.floor(x);
    const f = x - xi;
    const i0 = ((xi % n) + n) % n;
    const i1 = (i0 + 1) % n;
    const u = f * f * (3 - 2 * f);
    return table[i0] + (table[i1] - table[i0]) * u;
  };
}

const isMobile = matchMedia("(pointer: coarse)").matches || innerWidth < 720;
if (isMobile) {
  const hintSpans = document.querySelectorAll(".hint span");
  if (hintSpans[1]) hintSpans[1].textContent = "双指缩放";
}

/* ---------- renderer / scene ---------- */
const canvas = document.getElementById("scene");
const loader = document.getElementById("loader");
const btnScatter = document.getElementById("btnScatter");
const btnFirework = document.getElementById("btnFirework");
const btnSnow = document.getElementById("btnSnow");

const renderer = new THREE.WebGLRenderer({
  canvas,
  antialias: true,
  powerPreference: "high-performance"
});
renderer.setPixelRatio(Math.min(devicePixelRatio, isMobile ? 1.6 : 2));
renderer.setSize(innerWidth, innerHeight);
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.0;
renderer.outputColorSpace = THREE.SRGBColorSpace;
renderer.setClearColor(0x02040a, 1);

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(50, innerWidth / innerHeight, 0.1, 4000);

const timeUniform = { value: 0 };
const scaleUniform = { value: innerHeight * 0.55 };

/* ---------- sky ---------- */
function createSkyTexture() {
  const c = document.createElement("canvas");
  c.width = 32;
  c.height = 512;
  const ctx = c.getContext("2d");
  const g = ctx.createLinearGradient(0, 0, 0, 512);
  g.addColorStop(0.0, "#01030a");
  g.addColorStop(0.3, "#030916");
  g.addColorStop(0.52, "#061426");
  g.addColorStop(0.7, "#0a2030");
  g.addColorStop(0.86, "#0c2a33");
  g.addColorStop(1.0, "#07131c");
  ctx.fillStyle = g;
  ctx.fillRect(0, 0, 32, 512);
  const tex = new THREE.CanvasTexture(c);
  tex.colorSpace = THREE.SRGBColorSpace;
  tex.magFilter = THREE.LinearFilter;
  tex.minFilter = THREE.LinearFilter;
  return tex;
}
scene.background = createSkyTexture();

/* ---------- stars ---------- */
function createStars() {
  const count = 1400;
  const pos = new Float32Array(count * 3);
  const size = new Float32Array(count);
  const phase = new Float32Array(count);
  for (let i = 0; i < count; i++) {
    const y = rand(12, 330);
    const rr = Math.sqrt(Math.max(0, 330 * 330 - y * y)) * rand(0.55, 1.0);
    const a = rand(0, Math.PI * 2);
    pos[i * 3] = Math.cos(a) * rr;
    pos[i * 3 + 1] = y;
    pos[i * 3 + 2] = Math.sin(a) * rr;
    size[i] = rand(0.45, 1.8);
    phase[i] = Math.random();
  }
  const geo = new THREE.BufferGeometry();
  geo.setAttribute("position", new THREE.BufferAttribute(pos, 3));
  geo.setAttribute("aSize", new THREE.BufferAttribute(size, 1));
  geo.setAttribute("aPhase", new THREE.BufferAttribute(phase, 1));

  const mat = new THREE.ShaderMaterial({
    uniforms: { uTime: timeUniform, uScale: scaleUniform },
    vertexShader: `
      attribute float aSize;
      attribute float aPhase;
      uniform float uTime;
      uniform float uScale;
      varying float vAlpha;
      void main() {
        vec4 mv = modelViewMatrix * vec4(position, 1.0);
        gl_Position = projectionMatrix * mv;
        gl_PointSize = aSize * uScale / max(0.1, -mv.z);
        vAlpha = 0.35 + 0.65 * (0.5 + 0.5 * sin(uTime * (0.5 + aPhase * 1.5) + aPhase * 40.0));
      }
    `,
    fragmentShader: `
      varying float vAlpha;
      void main() {
        float d = length(gl_PointCoord - 0.5);
        if (d > 0.5) discard;
        float a = smoothstep(0.5, 0.0, d);
        gl_FragColor = vec4(vec3(0.74, 0.85, 1.0), a * a * vAlpha * 0.9);
      }
    `,
    transparent: true,
    depthWrite: false,
    blending: THREE.AdditiveBlending
  });

  const points = new THREE.Points(geo, mat);
  points.frustumCulled = false;
  return points;
}
scene.add(createStars());

/* ---------- aurora ---------- */
const auroraFragment = `
  varying vec2 vUv;
  uniform float uTime;
  uniform float uSeed;
  uniform float uIntensity;
  uniform vec3 uTintA;
  uniform vec3 uTintB;

  float hash(vec2 p) {
    p = fract(p * vec2(123.34, 345.45));
    p += dot(p, p + 34.345);
    return fract(p.x * p.y);
  }
  float noise(vec2 p) {
    vec2 i = floor(p);
    vec2 f = fract(p);
    vec2 u = f * f * (3.0 - 2.0 * f);
    float a = hash(i);
    float b = hash(i + vec2(1.0, 0.0));
    float c = hash(i + vec2(0.0, 1.0));
    float d = hash(i + vec2(1.0, 1.0));
    return mix(mix(a, b, u.x), mix(c, d, u.x), u.y);
  }
  float fbm(vec2 p) {
    float v = 0.0;
    float a = 0.5;
    for (int i = 0; i < 4; i++) {
      v += a * noise(p);
      p = p * 2.03 + vec2(11.3, 7.7);
      a *= 0.5;
    }
    return v;
  }

  void main() {
    vec2 uv = vUv;
    float t = uTime * 0.03 + uSeed;
    float n = fbm(vec2(uv.x * 2.4 + t, uv.y * 1.6 - t * 0.6));
    float n2 = noise(vec2(uv.x * 80.0 - t * 2.5, uv.y * 2.0 + t));
    float n3 = noise(vec2(uv.x * 160.0 + t * 4.0, uv.y * 1.2));
    float center = 0.59 + 0.06 * sin(uv.x * 5.0 + t * 2.4 + n * 2.0);
    float band = exp(-pow((uv.y - center) / 0.13, 2.0));
    float rays = 0.4 + 0.6 * smoothstep(0.15, 0.85, n2 * 0.55 + n3 * 0.45);
    float edge = smoothstep(0.0, 0.14, uv.x) * smoothstep(1.0, 0.86, uv.x);
    float vert = smoothstep(0.15, 0.38, uv.y) * smoothstep(1.0, 0.72, uv.y);
    float alpha = band * rays * edge * vert * uIntensity;
    vec3 col = mix(uTintA, uTintB, clamp((uv.y - 0.44) * 2.2 + 0.1 * n, 0.0, 1.0));
    gl_FragColor = vec4(col * alpha, alpha);
  }
`;

function createAurora(opts) {
  const geo = new THREE.PlaneGeometry(1800, 380);
  const mat = new THREE.ShaderMaterial({
    uniforms: {
      uTime: timeUniform,
      uSeed: { value: opts.seed },
      uTintA: { value: new THREE.Color(opts.tintA) },
      uTintB: { value: new THREE.Color(opts.tintB) },
      uIntensity: { value: opts.intensity }
    },
    vertexShader: `
      varying vec2 vUv;
      void main() {
        vUv = uv;
        gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
      }
    `,
    fragmentShader: auroraFragment,
    transparent: true,
    depthWrite: false,
    blending: THREE.AdditiveBlending,
    side: THREE.DoubleSide
  });
  const mesh = new THREE.Mesh(geo, mat);
  mesh.position.set(opts.position[0], opts.position[1], opts.position[2]);
  mesh.scale.set(opts.scale[0], opts.scale[1], 1);
  mesh.frustumCulled = false;
  return mesh;
}

scene.add(createAurora({ position: [0, 52, -330], scale: [1, 1], seed: 0.0, tintA: 0x39ffc0, tintB: 0x6a5cff, intensity: 0.42 }));
scene.add(createAurora({ position: [-300, 42, -350], scale: [0.9, 0.8], seed: 4.7, tintA: 0x1fd0ff, tintB: 0x2dff9a, intensity: 0.26 }));
scene.add(createAurora({ position: [320, 47, -355], scale: [0.85, 0.9], seed: 9.2, tintA: 0x7a5cff, tintB: 0x1fe6b0, intensity: 0.18 }));

/* ---------- snow ground ---------- */
function createGround() {
  const geo = new THREE.PlaneGeometry(1200, 1200);
  const mat = new THREE.ShaderMaterial({
    uniforms: { uTime: timeUniform },
    vertexShader: `
      varying vec3 vWorld;
      void main() {
        vec4 wp = modelMatrix * vec4(position, 1.0);
        vWorld = wp.xyz;
        gl_Position = projectionMatrix * viewMatrix * wp;
      }
    `,
    fragmentShader: `
      varying vec3 vWorld;
      uniform float uTime;
      float hash(vec2 p) {
        p = fract(p * vec2(123.34, 345.45));
        p += dot(p, p + 34.345);
        return fract(p.x * p.y);
      }
      float vnoise(vec2 p) {
        vec2 i = floor(p);
        vec2 f = fract(p);
        f = f * f * (3.0 - 2.0 * f);
        float a = hash(i);
        float b = hash(i + vec2(1.0, 0.0));
        float c = hash(i + vec2(0.0, 1.0));
        float d = hash(i + vec2(1.0, 1.0));
        return mix(mix(a, b, f.x), mix(c, d, f.x), f.y);
      }
      void main() {
        float dist = length(vWorld.xz);
        vec3 deep = vec3(0.004, 0.011, 0.021);
        vec3 mid = vec3(0.010, 0.030, 0.046);
        vec3 col = mix(mid, deep, smoothstep(20.0, 280.0, dist));
        col += vec3(0.06, 0.24, 0.16) * exp(-dist * 0.045) * 0.24;
        col += vec3(0.22, 0.14, 0.05) * exp(-dist * 0.10) * 0.2;
        float macro = vnoise(vWorld.xz * 0.06) * 0.6 + vnoise(vWorld.xz * 0.18) * 0.4;
        col *= 0.78 + 0.44 * macro;
        vec2 cell = floor(vWorld.xz * 2.2);
        vec2 fp = fract(vWorld.xz * 2.2) - 0.5;
        float h = hash(cell);
        float dotMask = smoothstep(0.2, 0.0, length(fp));
        float tw = step(0.984, h) * dotMask * (0.5 + 0.5 * sin(uTime * 2.0 + h * 90.0));
        col += vec3(0.5, 0.7, 1.0) * tw * 0.5 * exp(-dist * 0.02);
        gl_FragColor = vec4(col, 1.0);
      }
    `
  });
  const mesh = new THREE.Mesh(geo, mat);
  mesh.rotation.x = -Math.PI / 2;
  mesh.position.set(0, 0, -80);
  return mesh;
}
scene.add(createGround());

/* ---------- mountains ---------- */
function createMountain(opts) {
  const { width, height, z, peaks, seed, baseColor, snowColor, opacity = 1 } = opts;
  const segments = isMobile ? 160 : 260;
  const baseY = -10;
  const rng = mulberry32(seed * 97 + 13);
  const peakList = [];
  for (let i = 0; i < peaks; i++) {
    peakList.push({
      x: (i + rng()) / peaks,
      h: 0.5 + rng() * 0.5,
      w: 0.018 + rng() * 0.032
    });
  }
  peakList.push({ x: 0.5, h: 1.0, w: 0.045 });
  const nz = makeNoise1D(seed + 5);
  const hs = [];
  for (let i = 0; i <= segments; i++) {
    const t = i / segments;
    let h = 0.05;
    for (let p = 0; p < peakList.length; p++) {
      const peak = peakList[p];
      const d = Math.abs(t - peak.x);
      if (d < peak.w) h = Math.max(h, peak.h * Math.pow(1 - d / peak.w, 1.35));
    }
    h *= 0.8 + 0.45 * nz(t * 7.0 + 3.0);
    h += (nz(t * 29.0 + 17.0) - 0.5) * 0.06;
    hs.push(Math.max(0.03, h));
  }

  const cBase = new THREE.Color(baseColor);
  const cTop = new THREE.Color(snowColor).multiplyScalar(0.16).add(new THREE.Color(baseColor).multiplyScalar(0.84));
  const cSnow = new THREE.Color(snowColor);

  const bp = [];
  const bc = [];
  for (let i = 0; i < segments; i++) {
    const x0 = -width / 2 + width * (i / segments);
    const x1 = -width / 2 + width * ((i + 1) / segments);
    const y0 = hs[i] * height;
    const y1 = hs[i + 1] * height;
    bp.push(x0, baseY, 0, x1, baseY, 0, x0, y0, 0);
    bc.push(cBase.r, cBase.g, cBase.b, cBase.r, cBase.g, cBase.b, cTop.r, cTop.g, cTop.b);
    bp.push(x1, baseY, 0, x1, y1, 0, x0, y0, 0);
    bc.push(cBase.r, cBase.g, cBase.b, cTop.r, cTop.g, cTop.b, cTop.r, cTop.g, cTop.b);
  }
  const bodyGeo = new THREE.BufferGeometry();
  bodyGeo.setAttribute("position", new THREE.Float32BufferAttribute(bp, 3));
  bodyGeo.setAttribute("color", new THREE.Float32BufferAttribute(bc, 3));
  const body = new THREE.Mesh(bodyGeo, new THREE.MeshBasicMaterial({
    vertexColors: true,
    transparent: opacity < 1,
    opacity
  }));

  const cp = [];
  const cc = [];
  const capH = 2.2;
  for (let i = 0; i < segments; i++) {
    const x0 = -width / 2 + width * (i / segments);
    const x1 = -width / 2 + width * ((i + 1) / segments);
    const y0 = hs[i] * height;
    const y1 = hs[i + 1] * height;
    cp.push(x0, y0, 0, x1, y1, 0, x0, y0 - capH, 0);
    cp.push(x1, y1, 0, x1, y1 - capH, 0, x0, y0 - capH, 0);
    const m0 = 0.05 + 0.55 * Math.min(1, hs[i] * 2.4);
    const m1 = 0.05 + 0.55 * Math.min(1, hs[i + 1] * 2.4);
    for (let k = 0; k < 3; k++) cc.push(cSnow.r * m0, cSnow.g * m0, cSnow.b * m0);
    for (let k = 0; k < 3; k++) cc.push(cSnow.r * m1, cSnow.g * m1, cSnow.b * m1);
  }
  const capGeo = new THREE.BufferGeometry();
  capGeo.setAttribute("position", new THREE.Float32BufferAttribute(cp, 3));
  capGeo.setAttribute("color", new THREE.Float32BufferAttribute(cc, 3));
  const cap = new THREE.Mesh(capGeo, new THREE.MeshBasicMaterial({
    vertexColors: true,
    transparent: true,
    opacity: 0.14,
    side: THREE.DoubleSide,
    depthWrite: false
  }));
  cap.position.z = 0.6;

  const group = new THREE.Group();
  group.add(body);
  group.add(cap);
  group.position.z = z;
  return group;
}

scene.add(createMountain({ width: 2400, height: 72, z: -260, peaks: 20, seed: 24, baseColor: 0x050b16, snowColor: 0x6e93c0 }));
scene.add(createMountain({ width: 1900, height: 46, z: -180, peaks: 15, seed: 71, baseColor: 0x030811, snowColor: 0x82a8d0 }));

/* ---------- particle christmas tree ---------- */
const TREE_H = 25.5;
const TREE_R = 9.6;
const treeGroup = new THREE.Group();
scene.add(treeGroup);

const positions = [];
const colors = [];
const sizes = [];
const scatters = [];
const delays = [];
const phases = [];

const cGreenDark = new THREE.Color(0x0b5c3c);
const cGreen = new THREE.Color(0x22d488);
const cGreenBright = new THREE.Color(0x74ffc0);
const cFrost = new THREE.Color(0xc4fff4);
const cGold = new THREE.Color(0xffd27a);
const cGoldDeep = new THREE.Color(0xffa63d);
const cRed = new THREE.Color(0xff6076);
const cIce = new THREE.Color(0x9fe8ff);

function pushParticle(x, y, z, color, size, delay) {
  positions.push(x, y, z);
  colors.push(color.r, color.g, color.b);
  sizes.push(size);
  const u = rand(-1, 1);
  const th = rand(0, Math.PI * 2);
  const s = Math.sqrt(Math.max(0, 1 - u * u));
  const r = rand(17, 37);
  scatters.push(
    Math.cos(th) * s * r * 1.1,
    Math.max(3, 14 + u * r * 0.8 + rand(-3, 6)),
    Math.sin(th) * s * r * 0.8
  );
  delays.push(delay === undefined ? Math.random() * 0.5 : delay);
  phases.push(Math.random() * Math.PI * 2);
}

// foliage
const FOLIAGE_COUNT = isMobile ? 7500 : 11500;
for (let i = 0; i < FOLIAGE_COUNT; i++) {
  const t = 1 - Math.sqrt(1 - Math.random());
  const ang = rand(0, Math.PI * 2);
  let r = TREE_R * Math.pow(1 - t, 0.88) * rand(0.9, 1.02);
  const interior = Math.random() < 0.16;
  if (interior) r *= Math.pow(Math.random(), 0.6);
  const y = 1.0 + t * TREE_H + rand(-0.25, 0.25);
  const x = Math.cos(ang) * r;
  const z = Math.sin(ang) * r;

  let color;
  const roll = Math.random();
  if (roll < 0.035) {
    color = cGold.clone().lerp(cGoldDeep, Math.random());
  } else if (roll < 0.11) {
    color = cGreenBright.clone().lerp(cFrost, Math.random());
  } else {
    color = cGreenDark.clone().lerp(cGreen, Math.random()).lerp(cGreenBright, rand(0, 0.4));
  }
  if (interior) color.multiplyScalar(0.55);

  const size = roll < 0.035 ? rand(0.75, 1.5) : rand(0.25, 0.72);
  pushParticle(x, y, z, color, size);
}

// golden spiral light strands
const STRANDS = 2;
const STRAND_POINTS = isMobile ? 600 : 850;
for (let s = 0; s < STRANDS; s++) {
  for (let i = 0; i < STRAND_POINTS; i++) {
    const t = i / STRAND_POINTS;
    const ang = t * Math.PI * 2 * 10.5 + s * Math.PI;
    const r = TREE_R * Math.pow(1 - t, 0.9) * 1.008;
    const y = 1.0 + t * TREE_H;
    const x = Math.cos(ang) * r + rand(-0.16, 0.16);
    const z = Math.sin(ang) * r + rand(-0.16, 0.16);
    const color = cGold.clone().lerp(cGoldDeep, Math.random() * 0.55);
    pushParticle(x, y + rand(-0.15, 0.15), z, color, rand(0.7, 1.4));
  }
}

// ornaments
const ORNAMENT_COUNT = isMobile ? 100 : 160;
for (let i = 0; i < ORNAMENT_COUNT; i++) {
  const t = Math.pow(Math.random(), 1.2);
  const ang = rand(0, Math.PI * 2);
  const r = TREE_R * Math.pow(1 - t, 0.9) * 1.02;
  const y = 1.0 + t * TREE_H;
  const palette = [cGold, cRed, cIce];
  const color = palette[(Math.random() * palette.length) | 0].clone();
  pushParticle(Math.cos(ang) * r, y, Math.sin(ang) * r, color, rand(1.4, 2.8));
}

// glowing snow dust at the base
for (let i = 0; i < 380; i++) {
  const ang = rand(0, Math.PI * 2);
  const r = Math.pow(Math.random(), 0.65) * 13;
  const color = Math.random() < 0.5
    ? new THREE.Color(0xffc873).multiplyScalar(0.75)
    : new THREE.Color(0x5fffc0).multiplyScalar(0.55);
  pushParticle(Math.cos(ang) * r, 0.35 + Math.random() * 0.6, Math.sin(ang) * r, color, rand(0.5, 1.4));
}

const treeGeo = new THREE.BufferGeometry();
treeGeo.setAttribute("position", new THREE.Float32BufferAttribute(positions, 3));
treeGeo.setAttribute("aColor", new THREE.Float32BufferAttribute(colors, 3));
treeGeo.setAttribute("aSize", new THREE.Float32BufferAttribute(sizes, 1));
treeGeo.setAttribute("aScatter", new THREE.Float32BufferAttribute(scatters, 3));
treeGeo.setAttribute("aDelay", new THREE.Float32BufferAttribute(delays, 1));
treeGeo.setAttribute("aPhase", new THREE.Float32BufferAttribute(phases, 1));

const treeMat = new THREE.ShaderMaterial({
  uniforms: {
    uTime: timeUniform,
    uScale: scaleUniform,
    uAssemble: { value: 0 }
  },
  vertexShader: `
    uniform float uTime;
    uniform float uAssemble;
    uniform float uScale;
    attribute vec3 aColor;
    attribute vec3 aScatter;
    attribute float aSize;
    attribute float aDelay;
    attribute float aPhase;
    varying vec3 vColor;
    varying float vAlpha;

    void main() {
      float k = smoothstep(aDelay, aDelay + 0.6, uAssemble);
      vec3 p = mix(aScatter, position, k);

      float swirl = (1.0 - k) * 1.6 * (mod(aPhase, 2.0) < 1.0 ? 1.0 : -1.0);
      float cs = cos(swirl);
      float sn = sin(swirl);
      p.xz = mat2(cs, -sn, sn, cs) * p.xz;

      p.x += sin(uTime * 0.8 + aPhase * 2.0) * 0.13 * k;
      p.z += cos(uTime * 0.7 + aPhase * 1.7) * 0.13 * k;
      p.y += sin(uTime * 1.1 + aPhase * 3.0) * 0.08 * k;

      vec4 mv = modelViewMatrix * vec4(p, 1.0);
      gl_Position = projectionMatrix * mv;

      float twinkle = 0.75 + 0.35 * sin(uTime * 2.0 + aPhase * 9.0);
      gl_PointSize = aSize * uScale / max(0.1, -mv.z);
      vColor = aColor * twinkle;
      vAlpha = mix(0.35, 1.0, k);
    }
  `,
  fragmentShader: `
    varying vec3 vColor;
    varying float vAlpha;
    void main() {
      vec2 c = gl_PointCoord - 0.5;
      float d = length(c);
      if (d > 0.5) discard;
      float a = smoothstep(0.5, 0.0, d);
      float core = pow(a, 2.2);
      gl_FragColor = vec4(vColor * (0.9 + 0.7 * core), vAlpha * (0.05 + 0.34 * core));
    }
  `,
  transparent: true,
  depthWrite: false,
  blending: THREE.AdditiveBlending
});

const treePoints = new THREE.Points(treeGeo, treeMat);
treePoints.frustumCulled = false;
treeGroup.add(treePoints);

/* ---------- star topper ---------- */
function createStarTexture() {
  const s = 256;
  const c = document.createElement("canvas");
  c.width = s;
  c.height = s;
  const ctx = c.getContext("2d");
  const cx = s / 2;

  const glow = ctx.createRadialGradient(cx, cx, 0, cx, cx, cx);
  glow.addColorStop(0.0, "rgba(255,255,244,1)");
  glow.addColorStop(0.05, "rgba(255,248,214,1)");
  glow.addColorStop(0.16, "rgba(255,214,120,0.72)");
  glow.addColorStop(0.4, "rgba(255,182,72,0.16)");
  glow.addColorStop(1.0, "rgba(255,160,50,0)");
  ctx.fillStyle = glow;
  ctx.fillRect(0, 0, s, s);

  ctx.globalCompositeOperation = "lighter";
  ctx.translate(cx, cx);
  for (let i = 0; i < 4; i++) {
    ctx.rotate(Math.PI / 2);
    const lg = ctx.createLinearGradient(0, 0, cx, 0);
    lg.addColorStop(0.0, "rgba(255,255,236,0.95)");
    lg.addColorStop(0.3, "rgba(255,238,176,0.34)");
    lg.addColorStop(1.0, "rgba(255,220,140,0)");
    ctx.fillStyle = lg;
    ctx.beginPath();
    ctx.moveTo(0, -3.2);
    ctx.lineTo(cx, 0);
    ctx.lineTo(0, 3.2);
    ctx.closePath();
    ctx.fill();
  }

  const tex = new THREE.CanvasTexture(c);
  tex.colorSpace = THREE.SRGBColorSpace;
  return tex;
}

const starTex = createStarTexture();
const starMat = new THREE.SpriteMaterial({
  map: starTex,
  color: 0xffffff,
  transparent: true,
  depthWrite: false,
  blending: THREE.AdditiveBlending,
  opacity: 0.95
});
const starSprite = new THREE.Sprite(starMat);
starSprite.position.set(0, TREE_H + 1.55, 0);
starSprite.scale.setScalar(14);
treeGroup.add(starSprite);

const starGlowMat = new THREE.SpriteMaterial({
  map: starTex,
  color: 0xffd98c,
  transparent: true,
  depthWrite: false,
  blending: THREE.AdditiveBlending,
  opacity: 0.24
});
const starGlow = new THREE.Sprite(starGlowMat);
starGlow.position.set(0, TREE_H + 1.55, 0);
starGlow.scale.setScalar(30);
treeGroup.add(starGlow);

/* ---------- snowfall ---------- */
const SNOW_MAX = isMobile ? 2000 : 3200;
const snowGeo = new THREE.BufferGeometry();
{
  const pos = new Float32Array(SNOW_MAX * 3);
  const spd = new Float32Array(SNOW_MAX);
  const sz = new Float32Array(SNOW_MAX);
  const ph = new Float32Array(SNOW_MAX);
  for (let i = 0; i < SNOW_MAX; i++) {
    pos[i * 3] = rand(-92, 92);
    pos[i * 3 + 1] = rand(0, 88);
    pos[i * 3 + 2] = rand(-70, 42);
    spd[i] = rand(1.4, 5.4);
    sz[i] = rand(0.2, 0.56);
    ph[i] = Math.random();
  }
  snowGeo.setAttribute("position", new THREE.BufferAttribute(pos, 3));
  snowGeo.setAttribute("aSpeed", new THREE.BufferAttribute(spd, 1));
  snowGeo.setAttribute("aSize", new THREE.BufferAttribute(sz, 1));
  snowGeo.setAttribute("aPhase", new THREE.BufferAttribute(ph, 1));
}

const snowMat = new THREE.ShaderMaterial({
  uniforms: {
    uTime: timeUniform,
    uScale: scaleUniform,
    uOpacity: { value: 1 }
  },
  vertexShader: `
    attribute float aSpeed;
    attribute float aSize;
    attribute float aPhase;
    uniform float uTime;
    uniform float uScale;
    uniform float uOpacity;
    varying float vAlpha;
    void main() {
      vec3 p = position;
      p.y = mod(position.y - uTime * aSpeed, 88.0);
      p.x += sin(uTime * 0.5 + aPhase * 6.28) * (0.8 + 0.03 * p.y) + sin(uTime * 0.13 + aPhase) * 2.2;
      p.z += cos(uTime * 0.4 + aPhase * 6.28) * 1.4;

      vec4 mv = modelViewMatrix * vec4(p, 1.0);
      gl_Position = projectionMatrix * mv;
      gl_PointSize = aSize * uScale / max(0.1, -mv.z);
      vAlpha = uOpacity * (0.5 + 0.5 * sin(uTime * 1.5 + aPhase * 30.0));
    }
  `,
  fragmentShader: `
    varying float vAlpha;
    void main() {
      float d = length(gl_PointCoord - 0.5);
      if (d > 0.5) discard;
      float a = smoothstep(0.5, 0.0, d);
      gl_FragColor = vec4(vec3(0.88, 0.94, 1.0), a * a * vAlpha * 0.75);
    }
  `,
  transparent: true,
  depthWrite: false,
  blending: THREE.AdditiveBlending
});

const snowPoints = new THREE.Points(snowGeo, snowMat);
snowPoints.frustumCulled = false;
scene.add(snowPoints);

/* ---------- fireworks ---------- */
const FW_MAX = isMobile ? 1800 : 2800;
const fwPos = new Float32Array(FW_MAX * 3);
const fwCol = new Float32Array(FW_MAX * 3);
const fwSize = new Float32Array(FW_MAX);
const fwAlpha = new Float32Array(FW_MAX);
const fwVel = new Float32Array(FW_MAX * 3);
const fwLife = new Float32Array(FW_MAX);
const fwMax = new Float32Array(FW_MAX);
const fwPhase = new Float32Array(FW_MAX);

const fwGeo = new THREE.BufferGeometry();
fwGeo.setAttribute("position", new THREE.BufferAttribute(fwPos, 3).setUsage(THREE.DynamicDrawUsage));
fwGeo.setAttribute("aColor", new THREE.BufferAttribute(fwCol, 3).setUsage(THREE.DynamicDrawUsage));
fwGeo.setAttribute("aSize", new THREE.BufferAttribute(fwSize, 1).setUsage(THREE.DynamicDrawUsage));
fwGeo.setAttribute("aAlpha", new THREE.BufferAttribute(fwAlpha, 1).setUsage(THREE.DynamicDrawUsage));

const fwMat = new THREE.ShaderMaterial({
  uniforms: { uScale: scaleUniform },
  vertexShader: `
    uniform float uScale;
    attribute vec3 aColor;
    attribute float aSize;
    attribute float aAlpha;
    varying vec3 vColor;
    varying float vAlpha;
    void main() {
      vec4 mv = modelViewMatrix * vec4(position, 1.0);
      gl_Position = projectionMatrix * mv;
      gl_PointSize = aSize * uScale / max(0.1, -mv.z);
      vColor = aColor;
      vAlpha = aAlpha;
    }
  `,
  fragmentShader: `
    varying vec3 vColor;
    varying float vAlpha;
    void main() {
      float d = length(gl_PointCoord - 0.5);
      if (d > 0.5) discard;
      float a = smoothstep(0.5, 0.0, d);
      float core = pow(a, 2.0);
      gl_FragColor = vec4(vColor * (1.2 + core), core * vAlpha);
    }
  `,
  transparent: true,
  depthWrite: false,
  blending: THREE.AdditiveBlending
});

const fwPoints = new THREE.Points(fwGeo, fwMat);
fwPoints.frustumCulled = false;
scene.add(fwPoints);

let fwCursor = 0;
let nextFirework = 5.5;

function spawnFirework(x, y, z) {
  const palettes = [
    [0xffd27a, 0xff8a5c],
    [0x8fffe0, 0x4f9dff],
    [0xff7b9c, 0xffd6f0],
    [0xc9a4ff, 0x6f8dff],
    [0xfff3c4, 0xffc04f]
  ];
  const pal = palettes[(Math.random() * palettes.length) | 0];
  const c1 = new THREE.Color(pal[0]);
  const c2 = new THREE.Color(pal[1]);
  const cx = x === undefined ? rand(-40, 40) : x;
  const cy = y === undefined ? rand(32, 64) : y;
  const cz = z === undefined ? rand(-50, 5) : z;

  const count = isMobile ? 140 : 200;
  for (let k = 0; k < count; k++) {
    const i = fwCursor++ % FW_MAX;
    const u = rand(-1, 1);
    const th = rand(0, Math.PI * 2);
    const s = Math.sqrt(Math.max(0, 1 - u * u));
    const speed = rand(9, 24) * (Math.random() < 0.2 ? 1.25 : 1);
    fwVel[i * 3] = Math.cos(th) * s * speed;
    fwVel[i * 3 + 1] = u * speed + 2.5;
    fwVel[i * 3 + 2] = Math.sin(th) * s * speed * 0.8;
    fwPos[i * 3] = cx;
    fwPos[i * 3 + 1] = cy;
    fwPos[i * 3 + 2] = cz;
    const c = c1.clone().lerp(c2, Math.random());
    fwCol[i * 3] = c.r;
    fwCol[i * 3 + 1] = c.g;
    fwCol[i * 3 + 2] = c.b;
    fwSize[i] = rand(1.3, 3.3);
    fwAlpha[i] = 1;
    fwLife[i] = rand(1.4, 2.5);
    fwMax[i] = fwLife[i];
    fwPhase[i] = rand(0, Math.PI * 2);
  }

  for (let k = 0; k < 3; k++) {
    const i = fwCursor++ % FW_MAX;
    fwPos[i * 3] = cx;
    fwPos[i * 3 + 1] = cy;
    fwPos[i * 3 + 2] = cz;
    fwVel[i * 3] = 0;
    fwVel[i * 3 + 1] = 0;
    fwVel[i * 3 + 2] = 0;
    fwCol[i * 3] = 1.0;
    fwCol[i * 3 + 1] = 0.94;
    fwCol[i * 3 + 2] = 0.78;
    fwSize[i] = rand(22, 38);
    fwAlpha[i] = 1;
    fwLife[i] = rand(0.18, 0.32);
    fwMax[i] = fwLife[i];
    fwPhase[i] = 0;
  }

  fwGeo.attributes.position.needsUpdate = true;
  fwGeo.attributes.aColor.needsUpdate = true;
  fwGeo.attributes.aSize.needsUpdate = true;
  fwGeo.attributes.aAlpha.needsUpdate = true;
}

function updateFireworks(dt) {
  for (let i = 0; i < FW_MAX; i++) {
    if (fwLife[i] <= 0) continue;
    fwLife[i] -= dt;
    if (fwLife[i] <= 0) {
      fwAlpha[i] = 0;
      continue;
    }
    fwVel[i * 3 + 1] -= 9.0 * dt;
    const drag = Math.pow(0.982, dt * 60);
    fwVel[i * 3] *= drag;
    fwVel[i * 3 + 1] *= drag;
    fwVel[i * 3 + 2] *= drag;
    fwPos[i * 3] += fwVel[i * 3] * dt;
    fwPos[i * 3 + 1] += fwVel[i * 3 + 1] * dt;
    fwPos[i * 3 + 2] += fwVel[i * 3 + 2] * dt;
    const n = fwLife[i] / fwMax[i];
    fwAlpha[i] = Math.pow(n, 1.2) * (0.6 + 0.4 * Math.sin(elapsed * 26 + fwPhase[i]));
  }
  fwGeo.attributes.position.needsUpdate = true;
  fwGeo.attributes.aAlpha.needsUpdate = true;
}

/* ---------- camera control ---------- */
const cam = {
  theta: 0,
  phi: 0.1,
  radius: 72,
  tTheta: 0,
  tPhi: 0.1,
  tRadius: 72,
  px: 0,
  py: 0
};
const lookTarget = new THREE.Vector3(0, 13.5, 0);
const pointers = new Map();
let dragStart = null;
let isDragging = false;
let pinchDist = 0;

function updateCamera(dt) {
  const smooth = Math.min(1, dt * 6);
  cam.theta += (cam.tTheta - cam.theta) * smooth;
  cam.phi += (cam.tPhi - cam.phi) * smooth;
  cam.radius += (cam.tRadius - cam.radius) * smooth;

  const th = cam.theta + Math.sin(elapsed * 0.16) * 0.012;
  const ph = cam.phi;
  const r = cam.radius;

  camera.position.set(
    Math.sin(th) * Math.cos(ph) * r,
    13.5 + Math.sin(ph) * r,
    Math.cos(th) * Math.cos(ph) * r
  );

  const tx = cam.px * 1.2;
  const ty = 13.5 - cam.py * 0.8;
  lookTarget.x += (tx - lookTarget.x) * Math.min(1, dt * 2.4);
  lookTarget.y += (ty - lookTarget.y) * Math.min(1, dt * 2.4);
  camera.lookAt(lookTarget);
}

canvas.addEventListener("pointerdown", (e) => {
  canvas.setPointerCapture(e.pointerId);
  pointers.set(e.pointerId, { x: e.clientX, y: e.clientY });
  if (pointers.size === 1) {
    dragStart = { x: e.clientX, y: e.clientY, t: performance.now() };
    isDragging = false;
  } else if (pointers.size === 2) {
    const [a, b] = [...pointers.values()];
    pinchDist = Math.hypot(a.x - b.x, a.y - b.y);
    isDragging = true;
  }
  canvas.style.cursor = "grabbing";
});

canvas.addEventListener("pointermove", (e) => {
  cam.px = (e.clientX / innerWidth) * 2 - 1;
  cam.py = (e.clientY / innerHeight) * 2 - 1;
  const p = pointers.get(e.pointerId);
  if (!p) return;

  const dx = e.clientX - p.x;
  const dy = e.clientY - p.y;
  p.x = e.clientX;
  p.y = e.clientY;

  if (pointers.size === 1) {
    if (dragStart && Math.hypot(e.clientX - dragStart.x, e.clientY - dragStart.y) > 5) isDragging = true;
    cam.tTheta = clamp(cam.tTheta - dx * 0.0045, -0.55, 0.55);
    cam.tPhi = clamp(cam.tPhi + dy * 0.0022, -0.03, 0.34);
  } else if (pointers.size === 2) {
    const [a, b] = [...pointers.values()];
    const d = Math.hypot(a.x - b.x, a.y - b.y);
    if (pinchDist > 0) {
      cam.tRadius = clamp((cam.tRadius * pinchDist) / Math.max(1, d), 46, 108);
    }
    pinchDist = d;
  }
});

function endPointer(e) {
  const wasSingle = pointers.size === 1;
  pointers.delete(e.pointerId);
  if (wasSingle) {
    const tap = dragStart && !isDragging && performance.now() - dragStart.t < 320;
    if (tap) toggleScatter();
    dragStart = null;
  }
  if (pointers.size === 0) {
    isDragging = false;
    pinchDist = 0;
    canvas.style.cursor = "grab";
  } else {
    pinchDist = 0;
  }
}
canvas.addEventListener("pointerup", endPointer);
canvas.addEventListener("pointercancel", endPointer);

canvas.addEventListener("wheel", (e) => {
  e.preventDefault();
  cam.tRadius = clamp(cam.tRadius * (1 + e.deltaY * 0.0012), 46, 108);
}, { passive: false });

canvas.addEventListener("dblclick", () => {
  spawnFirework();
  setTimeout(() => spawnFirework(), 260);
});

/* ---------- assemble / scatter ---------- */
let assemble = 0;
let assembleTween = { from: 0, to: 1, start: 1.1, dur: 3.3 };
let scattered = false;

function toggleScatter() {
  scattered = !scattered;
  assembleTween = {
    from: assemble,
    to: scattered ? 0 : 1,
    start: elapsed,
    dur: 2.3
  };
  btnScatter.textContent = scattered ? "聚拢" : "散开";
  btnScatter.classList.toggle("active", scattered);
}

btnScatter.addEventListener("click", toggleScatter);
btnFirework.addEventListener("click", () => {
  spawnFirework();
  if (Math.random() < 0.6) setTimeout(() => spawnFirework(), 320);
});

let snowTarget = 1;
btnSnow.addEventListener("click", () => {
  snowTarget = snowTarget > 0.5 ? 0 : 1;
  btnSnow.classList.toggle("active", snowTarget > 0.5);
});

function updateAssemble() {
  const p = clamp((elapsed - assembleTween.start) / assembleTween.dur, 0, 1);
  assemble = assembleTween.from + (assembleTween.to - assembleTween.from) * easeInOutCubic(p);
  treeMat.uniforms.uAssemble.value = assemble;
}

/* ---------- post processing ---------- */
const composer = new EffectComposer(renderer);
composer.addPass(new RenderPass(scene, camera));
const bloom = new UnrealBloomPass(
  new THREE.Vector2(innerWidth, innerHeight),
  isMobile ? 0.26 : 0.32,
  0.4,
  0.68
);
composer.addPass(bloom);
composer.addPass(new OutputPass());

/* ---------- resize ---------- */
addEventListener("resize", () => {
  const w = innerWidth;
  const h = innerHeight;
  camera.aspect = w / h;
  camera.updateProjectionMatrix();
  renderer.setSize(w, h);
  composer.setSize(w, h);
  bloom.setSize(w, h);
  scaleUniform.value = h * 0.55;
});

/* ---------- loop ---------- */
let elapsed = 0;
let last = performance.now();
let firstFrame = true;

function updateStarsAndSnow(dt) {
  snowMat.uniforms.uOpacity.value += (snowTarget - snowMat.uniforms.uOpacity.value) * Math.min(1, dt * 3);
  starSprite.scale.setScalar(7 * (1 + 0.05 * Math.sin(elapsed * 2.1)));
  starGlow.scale.setScalar(14 * (1 + 0.08 * Math.sin(elapsed * 1.5)));
  starMat.opacity = 0.9 + 0.1 * Math.sin(elapsed * 2.6);
}

function animate() {
  requestAnimationFrame(animate);
  const now = performance.now();
  const dt = Math.min(0.05, (now - last) / 1000);
  last = now;
  elapsed += dt;

  timeUniform.value = elapsed;

  updateAssemble();
  updateCamera(dt);
  updateFireworks(dt);
  updateStarsAndSnow(dt);

  treeGroup.rotation.y += dt * 0.05;

  if (elapsed > nextFirework) {
    spawnFirework();
    if (Math.random() < 0.35) setTimeout(() => spawnFirework(), 420);
    nextFirework = elapsed + rand(5.5, 10.5);
  }

  composer.render();

  if (firstFrame) {
    firstFrame = false;
    window.__sceneReady = true;
    setTimeout(() => loader.classList.add("hidden"), 700);
  }
}

animate();
</script>
</body>
</html>
