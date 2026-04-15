# dino-evolution
小恐龍遊戲
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <title>進化小恐龍：GitHub 冒險版</title>
    <style>
        body { margin: 0; display: flex; justify-content: center; align-items: center; height: 100vh; background: #f7f7f7; font-family: Arial, sans-serif; overflow: hidden; }
        canvas { background: #fff; border-bottom: 2px solid #535353; }
        .info { position: absolute; top: 10px; left: 10px; color: #535353; }
    </style>
</head>
<body>
    <div class="info">
        <div>分數: <span id="score">0</span></div>
        <div>狀態: <span id="status">初始小恐龍</span></div>
        <div>速度: <span id="speed-display">5.0</span></div>
    </div>
    <canvas id="gameCanvas"></canvas>

<script>
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
const scoreEl = document.getElementById('score');
const statusEl = document.getElementById('status');
const speedEl = document.getElementById('speed-display');

canvas.width = 800;
canvas.height = 200;

// 遊戲變數
let score = 0;
let gameSpeed = 5;
let isGameOver = false;
let animationId;

// 恐龍屬性
const dino = {
    x: 50,
    y: 150,
    width: 40,
    height: 40,
    color: "#535353",
    dy: 0,
    jumpForce: 12,
    gravity: 0.6,
    grounded: false,
    type: "default"
};

// 障礙物陣列
let obstacles = [];

// 鍵盤控制
window.addEventListener('keydown', (e) => {
    if (e.code === 'Space' || e.code === 'ArrowUp') {
        if (dino.grounded && !isGameOver) {
            dino.dy = -dino.jumpForce;
            dino.grounded = false;
        }
        if (isGameOver) restartGame();
    }
});

function spawnObstacle() {
    // 速度隨機波動：基礎速度 +/- 1.5
    let randomVariance = (Math.random() * 3 - 1.5);
    let size = Math.random() > 0.8 ? 50 : 30; // 隨機大小
    
    // 特殊障礙物（金色仙人掌機率）
    let isGold = Math.random() > 0.9;

    obstacles.push({
        x: canvas.width,
        y: 190 - size,
        width: size,
        height: size,
        speed: gameSpeed + randomVariance,
        color: isGold ? "#FFD700" : "#ff4d4d"
    });
}

function update() {
    if (isGameOver) return;

    // 1. 分數與難度邏輯
    score += 0.2;
    let displayScore = Math.floor(score);
    scoreEl.innerText = displayScore;

    // 隨分數增加基礎速度 (每 100 分增加 0.5)
    gameSpeed = 5 + Math.floor(displayScore / 100) * 0.5;
    speedEl.innerText = gameSpeed.toFixed(1);

    // 2. 進化系統
    if (displayScore >= 500) {
        dino.type = "Triceratops";
        dino.color = "#2a9d8f"; // 三角龍顏色
        dino.width = 60;        // 體型變大
        statusEl.innerText = "終極形態：三角龍";
    } else if (displayScore >= 200) {
        dino.type = "SmallDinoPlus";
        dino.color = "#f4a261"; // 進化小恐龍顏色
        statusEl.innerText = "進化：強化小恐龍";
    }

    // 3. 恐龍物理邏輯
    dino.dy += dino.gravity;
    dino.y += dino.dy;

    if (dino.y + dino.height > 190) {
        dino.y = 190 - dino.height;
        dino.dy = 0;
        dino.grounded = true;
    }

    // 4. 障礙物邏輯
    if (Math.random() < 0.02) {
        if (obstacles.length === 0 || (canvas.width - obstacles[obstacles.length-1].x) > 200) {
            spawnObstacle();
        }
    }

    obstacles.forEach((obs, index) => {
        obs.x -= obs.speed;

        // 碰撞偵測
        if (
            dino.x < obs.x + obs.width &&
            dino.x + dino.width > obs.x &&
            dino.y < obs.y + obs.height &&
            dino.y + dino.height > obs.y
        ) {
            gameOver();
        }

        // 移除出界障礙物
        if (obs.x + obs.width < 0) {
            obstacles.splice(index, 1);
        }
    });

    draw();
    animationId = requestAnimationFrame(update);
}

function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // 畫恐龍
    ctx.fillStyle = dino.color;
    ctx.fillRect(dino.x, dino.y, dino.width, dino.height);
    
    // 畫三角龍的角（簡單裝飾）
    if (dino.type === "Triceratops") {
        ctx.fillStyle = "#e9c46a";
        ctx.beginPath();
        ctx.moveTo(dino.x + 40, dino.y + 10);
        ctx.lineTo(dino.x + 70, dino.y);
        ctx.lineTo(dino.x + 40, dino.y + 20);
        ctx.fill();
    }

    // 畫障礙物
    obstacles.forEach(obs => {
        ctx.fillStyle = obs.color;
        ctx.fillRect(obs.x, obs.y, obs.width, obs.height);
    });

    // 地面
    ctx.strokeStyle = "#535353";
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.moveTo(0, 190);
    ctx.lineTo(canvas.width, 190);
    ctx.stroke();
}

function gameOver() {
    isGameOver = true;
    cancelAnimationFrame(animationId);
    ctx.fillStyle = "rgba(0,0,0,0.5)";
    ctx.fillRect(0,0,canvas.width, canvas.height);
    ctx.fillStyle = "white";
    ctx.font = "30px Arial";
    ctx.fillText("遊戲結束！按空白鍵重新開始", canvas.width/2 - 180, canvas.height/2);
}

function restartGame() {
    score = 0;
    gameSpeed = 5;
    obstacles = [];
    isGameOver = false;
    dino.type = "default";
    dino.color = "#535353";
    dino.width = 40;
    statusEl.innerText = "初始小恐龍";
    update();
}

// 啟動遊戲
update();
</script>
</body>
</html>
