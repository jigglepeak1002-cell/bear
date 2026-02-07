<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Bear Maze – Mobile Ready</title>

<meta name="viewport"
content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">

<style>
:root { --vh: 1vh; }

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #000;
  overflow: hidden;
  font-family: Arial, sans-serif;
  touch-action: manipulation;
}

#game {
  height: calc(var(--vh) * 100);
  display: flex;
  flex-direction: column;
}

/* CANVAS AREA */
#canvasWrap {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
}

canvas {
  background: #000;
}

/* CONTROLS */
.controls {
  height: 120px;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 16px;
  background: #000;
  border-top: 2px solid #222;
}

.controls button {
  width: 72px;
  height: 72px;
  font-size: 32px;
  border-radius: 50%;
  border: none;
  background: #222;
  color: #fff;
}

.controls button:active {
  background: #666;
}
</style>
</head>

<body>

<div id="game">
  <div id="canvasWrap">
    <canvas id="canvas"></canvas>
  </div>

  <div class="controls">
    <button data-dir="left">⬅</button>
    <button data-dir="up">⬆</button>
    <button data-dir="down">⬇</button>
    <button data-dir="right">➡</button>
  </div>
</div>

<script>
/* ---------- MOBILE HEIGHT FIX ---------- */
function fixVH() {
  document.documentElement.style.setProperty(
    "--vh",
    window.innerHeight * 0.01 + "px"
  );
}
window.addEventListener("resize", fixVH);
fixVH();

/* ---------- CANVAS ---------- */
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

function resizeCanvas() {
  const size = Math.min(window.innerWidth, window.innerHeight - 120);
  canvas.width = size;
  canvas.height = size;
}
window.addEventListener("resize", resizeCanvas);
resizeCanvas();

/* ---------- LOAD ASSETS ---------- */
const bg = new Image();
const babyBear = new Image();
const motherBear = new Image();

/* 🔴 PATHS RELATIVE TO index.html */
bg.src = "assets/background.png";
babyBear.src = "assets/baby_bear.png";
motherBear.src = "assets/mother_bear.png";

let loaded = 0;
const TOTAL = 3;

[bg, babyBear, motherBear].forEach(img => {
  img.onload = () => loaded++;
  img.onerror = () => console.error("Failed to load:", img.src);
});

/* ---------- MAZE ---------- */
const SIZE = 21;
const maze = Array.from({ length: SIZE }, () => Array(SIZE).fill(1));

function carve(x, y) {
  maze[y][x] = 0;
  const dirs = [[2,0],[-2,0],[0,2],[0,-2]].sort(()=>Math.random()-0.5);
  for (const [dx, dy] of dirs) {
    const nx = x + dx;
    const ny = y + dy;
    if (nx > 0 && ny > 0 && nx < SIZE-1 && ny < SIZE-1 && maze[ny][nx] === 1) {
      maze[y + dy/2][x + dx/2] = 0;
      carve(nx, ny);
    }
  }
}
carve(1,1);

const player = { x:1, y:1 };
const mother = { x:SIZE-2, y:SIZE-2 };

/* ---------- MOVEMENT ---------- */
let moveDir = null;
let lastMove = 0;

function tryMove(dx, dy) {
  const nx = player.x + dx;
  const ny = player.y + dy;
  if (maze[ny]?.[nx] !== 0) return;

  player.x = nx;
  player.y = ny;

  if (nx === mother.x && ny === mother.y) {
    setTimeout(()=>{
      alert("🐻 Reunited with Mother!");
      location.reload();
    },100);
  }
}

/* ---------- GAME LOOP ---------- */
function loop(time) {
  if (loaded < TOTAL) {
    ctx.fillStyle = "#fff";
    ctx.fillText("Loading...", 20, 30);
    requestAnimationFrame(loop);
    return;
  }

  const TILE = canvas.width / SIZE;

  /* BACKGROUND (BIG) */
  ctx.drawImage(bg, 0, 0, canvas.width, canvas.height);

  /* WALLS */
  ctx.fillStyle = "#000";
  for (let y=0; y<SIZE; y++) {
    for (let x=0; x<SIZE; x++) {
      if (maze[y][x] === 1) {
        ctx.fillRect(x*TILE, y*TILE, TILE, TILE);
      }
    }
  }

  /* MOTHER BEAR (BIG) */
  const motherSize = TILE * 0.8;
  ctx.drawImage(
    motherBear,
    mother.x*TILE + (TILE - motherSize)/2,
    mother.y*TILE + (TILE - motherSize)/2,
    motherSize,
    motherSize
  );

  /* BABY BEAR (SMALL) */
  const babySize = TILE * 0.5;
  ctx.drawImage(
    babyBear,
    player.x*TILE + (TILE - babySize)/2,
    player.y*TILE + (TILE - babySize)/2,
    babySize,
    babySize
  );

  /* CONTINUOUS MOVE */
  if (moveDir && time - lastMove > 150) {
    lastMove = time;
    if (moveDir === "up") tryMove(0,-1);
    if (moveDir === "down") tryMove(0,1);
    if (moveDir === "left") tryMove(-1,0);
    if (moveDir === "right") tryMove(1,0);
  }

  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);

/* ---------- CONTROLS ---------- */
document.querySelectorAll(".controls button").forEach(btn => {
  btn.addEventListener("pointerdown", () => moveDir = btn.dataset.dir);
  btn.addEventListener("pointerup", () => moveDir = null);
  btn.addEventListener("pointerleave", () => moveDir = null);
});
</script>

</body>
</html>
