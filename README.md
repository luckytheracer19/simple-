# simple-
<!DOCTYPE html>
<html>
<head>
<title>Simple Shooting Game</title>
<style>
body {
    margin: 0;
    overflow: hidden;
    background: black;
}
canvas {
    display: block;
}
</style>
</head>
<body>
<canvas id="game"></canvas>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

let player = {
    x: canvas.width/2,
    y: canvas.height - 80,
    size: 40,
    color: "cyan"
};

let bullets = [];
let enemies = [];
let score = 0;

// Controls
window.addEventListener("keydown", (e) => {
    if(e.key === "ArrowLeft") player.x -= 20;
    if(e.key === "ArrowRight") player.x += 20;
    if(e.key === " ") shoot();
});

function shoot() {
    bullets.push({
        x: player.x,
        y: player.y,
        size: 5
    });
}

function spawnEnemy() {
    enemies.push({
        x: Math.random() * canvas.width,
        y: 0,
        size: 30
    });
}

setInterval(spawnEnemy, 1000);

function update() {
    ctx.clearRect(0,0,canvas.width,canvas.height);

    // Player
    ctx.fillStyle = player.color;
    ctx.fillRect(player.x, player.y, player.size, player.size);

    // Bullets
    bullets.forEach((b, i) => {
        b.y -= 10;
        ctx.fillStyle = "yellow";
        ctx.fillRect(b.x, b.y, b.size, b.size);

        if(b.y < 0) bullets.splice(i,1);
    });

    // Enemies
    enemies.forEach((e, ei) => {
        e.y += 3;
        ctx.fillStyle = "red";
        ctx.fillRect(e.x, e.y, e.size, e.size);

        // Collision
        bullets.forEach((b, bi) => {
            if(b.x < e.x + e.size &&
               b.x + b.size > e.x &&
               b.y < e.y + e.size &&
               b.y + b.size > e.y) {
                enemies.splice(ei,1);
                bullets.splice(bi,1);
                score++;
            }
        });

        if(e.y > canvas.height) enemies.splice(ei,1);
    });

    // Score
    ctx.fillStyle = "white";
    ctx.font = "20px Arial";
    ctx.fillText("Score: " + score, 20, 30);

    requestAnimationFrame(update);
}

update();
</script>
</body>
</html>
