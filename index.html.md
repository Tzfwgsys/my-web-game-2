<!DOCTYPE html>  
<html>  
<head>  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Endless Undertale Roguelike</title>  
<style>  
  body { margin: 0; background: black; color: white; font-family: monospace; text-align: center; }  
  canvas { border: 2px solid white; display: block; margin: auto; }  
  button { font-size: 16px; margin: 4px; padding: 10px; }  
</style>  
</head>  
<body>  
  
<h3>Floor <span id="floor">1</span></h3>  
<canvas id="game" width="400" height="300"></canvas>  
  
<div>  
  <button onclick="fight()">FIGHT</button>  
  <button onclick="act()">ACT</button>  
  <button onclick="item()">ITEM</button>  
  <button onclick="mercy()">MERCY</button>  
</div>  
  
<script>  
const canvas = document.getElementById("game");  
const ctx = canvas.getContext("2d");  
  
let floor = 1;  
let playerHP = 20;  
let enemyHP = 10;  
let mercyMeter = 0;  
let isEgg = false;  
  
let soul = {x: 200, y: 200, size: 10};  
let bullets = [];  
let attacking = false;  
  
// Touch movement  
canvas.addEventListener("touchmove", e => {  
  const rect = canvas.getBoundingClientRect();  
  const t = e.touches[0];  
  soul.x = t.clientX - rect.left;  
  soul.y = t.clientY - rect.top;  
});  
  
function newEnemy() {  
  isEgg = floor % 300 === 0;  
  enemyHP = isEgg ? 60 : 10 + Math.floor(floor / 5);  
  mercyMeter = 0;  
}  
  
function fight() {  
  enemyHP -= 5;  
  enemyTurn();  
}  
  
function act() {  
  mercyMeter += isEgg ? 5 : 30;  
  enemyTurn();  
}  
  
function item() {  
  playerHP = Math.min(20, playerHP + 5);  
  enemyTurn();  
}  
  
function mercy() {  
  if (mercyMeter >= 100 && !isEgg) {  
    nextFloor();  
  }  
}  
  
function enemyTurn() {  
  attacking = true;  
  bullets = [];  
  for (let i = 0; i < (isEgg ? 12 : 6); i++) {  
    bullets.push({  
      x: Math.random() * 380 + 10,  
      y: 0,  
      speed: isEgg ? 4 : 2  
    });  
  }  
}  
  
function nextFloor() {  
  floor++;  
  document.getElementById("floor").innerText = floor;  
  newEnemy();  
}  
  
function update() {  
  ctx.clearRect(0,0,400,300);  
  
  // Draw soul  
  ctx.fillStyle = "red";  
  ctx.fillRect(soul.x, soul.y, soul.size, soul.size);  
  
  // Bullets  
  if (attacking) {  
    bullets.forEach(b => {  
      b.y += b.speed;  
      ctx.fillStyle = "white";  
      ctx.fillRect(b.x, b.y, 6, 6);  
  
      if (  
        b.x < soul.x + soul.size &&  
        b.x + 6 > soul.x &&  
        b.y < soul.y + soul.size &&  
        b.y + 6 > soul.y  
      ) {  
        playerHP--;  
        b.y = 999;  
      }  
    });  
  
    bullets = bullets.filter(b => b.y < 300);  
    if (bullets.length === 0) {  
      attacking = false;  
      if (enemyHP <= 0) nextFloor();  
      if (playerHP <= 0) alert("YOU DIED AT FLOOR " + floor);  
    }  
  }  
  
  requestAnimationFrame(update);  
}  
  
newEnemy();  
update();  
</script>  
  
</body>  
</html>  
