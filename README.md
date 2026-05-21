<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAP-MON: Strategic Link</title>
    <style>
        body {
            background-color: #0d1117;
            color: #c9d1d9;
            font-family: 'Courier New', Courier, monospace;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            margin: 0;
            padding: 20px;
            min-height: 100vh;
        }

        h1 {
            font-size: 1.5rem;
            color: #58a6ff;
            text-shadow: 0 0 10px rgba(88, 166, 255, 0.5);
            margin-bottom: 5px;
        }

        #status {
            width: 320px;
            background: rgba(22, 27, 34, 0.8);
            border: 1px solid #30363d;
            border-left: 4px solid #58a6ff;
            padding: 12px;
            border-radius: 4px;
            margin-bottom: 15px;
            font-size: 0.85rem;
            line-height: 1.4;
            box-shadow: 0 4px 12px rgba(0,0,0,0.5);
        }

        #board {
            display: grid;
            grid-template-rows: repeat(7, 48px);
            grid-template-columns: repeat(5, 48px);
            gap: 4px;
            background-color: #161b22;
            padding: 8px;
            border-radius: 6px;
            border: 2px solid #30363d;
            box-shadow: 0 8px 24px rgba(0,0,0,0.7);
        }

        .cell {
            background-color: #21262d;
            border-radius: 4px;
            display: flex;
            justify-content: center;
            align-items: center;
            position: relative;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .player-area {
            background-color: rgba(56, 139, 253, 0.15);
            border: 1px solid rgba(56, 139, 253, 0.4);
            box-shadow: inset 0 0 8px rgba(56, 139, 253, 0.2);
        }

        .enemy-area {
            background-color: rgba(248, 81, 73, 0.15);
            border: 1px solid rgba(248, 81, 73, 0.4);
            box-shadow: inset 0 0 8px rgba(248, 81, 73, 0.2);
        }

        .piece-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            position: absolute;
            z-index: 10;
        }

        .piece {
            width: 34px;
            height: 34px;
            border-radius: 6px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 1.3rem;
            font-weight: bold;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            user-select: none;
        }

        .hp-bar {
            font-size: 0.65rem;
            color: #fff;
            background: rgba(0, 0, 0, 0.7);
            padding: 1px 4px;
            border-radius: 3px;
            margin-top: 2px;
            font-weight: bold;
            border: 1px solid #555;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }
    </style>
</head>
<body>

    <h1>CAP-MON: Strategic Link</h1>
    <div id="status">システム起動中...</div>
    <div id="board"></div>

    <script>
        const ROWS = 7;
        const COLS = 5;

        let boardState = Array(ROWS).fill().map(() => Array(COLS).fill(0));

        let currentTurn = "player";
        let selectedMonster = null;
        let isAiThinking = false;

        boardState[3][1] = 9; 
        boardState[3][3] = 9; 
        boardState[2][2] = 9; 

        let monsters = [
            { id: 1, name: "🤖", code: "NEO-01", side: "player", type: "soldier", x: 0, y: 6, color: "#58a6ff", hp: 3, maxHp: 3 }, 
            { id: 2, name: "🏹", code: "ARC-04", side: "player", type: "archer",  x: 2, y: 6, color: "#79c0ff", hp: 2, maxHp: 2 }, 
            { id: 3, name: "♞", code: "KNT-07", side: "player", type: "knight",  x: 4, y: 6, color: "#1f6feb", hp: 4, maxHp: 4 }, 
            
            { id: 4, name: "👾", code: "SHD-X",  side: "enemy",  type: "soldier", x: 1, y: 0, color: "#ff7b72", hp: 3, maxHp: 3 }, 
            { id: 5, name: "🦅", code: "ASN-Z",  side: "enemy",  type: "assassin",x: 3, y: 0, color: "#f85149", hp: 3, maxHp: 3 }  
        ];

        monsters.forEach(m => {
            boardState[m.y][m.x] = (m.side === "player") ? 1 : 2;
        });

        const boardElement = document.getElementById('board');

        function drawBoard() {
            boardElement.innerHTML = ''; 

            for (let y = 0; y < ROWS; y++) {
                for (let x = 0; x < COLS; x++) {
                    const cell = document.createElement('div');
                    cell.className = 'cell';
                    
                    if (boardState[y][x] === 1) cell.classList.add('player-area');
                    if (boardState[y][x] === 2) cell.classList.add('enemy-area');
                    if (boardState[y][x] === 9) {
                        cell.style.backgroundColor = "#21262d"; 
                        cell.style.border = "1px solid #30363d";
                        cell.innerText = "⛰️"; 
                    }

                    const monster = monsters.find(m => m.x === x && m.y === y);
                    
                    if (monster) {
                        const container = document.createElement('div');
                        container.className = 'piece-container';

                        const piece = document.createElement('div');
                        piece.className = 'piece';
                        piece.innerText = monster.name;
                        piece.style.backgroundColor = monster.color;
                        piece.style.border = `2px solid ${monster.side === 'player' ? '#58a6ff' : '#ff7b72'}`;
                        piece.style.boxShadow = `0 0 12px ${monster.color}`;
                        
                        if (selectedMonster === monster) {
                            piece.style.transform = "scale(1.15)";
                            piece.style.boxShadow = "0 0 20px #fff";
                            piece.style.animation = "pulse 1s infinite";
                        }

                        const hpBar = document.createElement('div');
                        hpBar.className = 'hp-bar';
                        hpBar.innerText = `HP:${monster.hp}/${monster.maxHp}`;
                        if (monster.hp <= 1) hpBar.style.color = "#ff7b72";

                        container.appendChild(piece);
                        container.appendChild(hpBar);
                        cell.appendChild(container);
                    }

                    if (boardState[y][x] !== 9) {
                        cell.addEventListener('click', () => {
                            handleCellClick(x, y);
                        });
                    }

                    boardElement.appendChild(cell);
                }
            }
            updateStatusLabel();
        }

        function handleCellClick(targetX, targetY) {
            if (isAiThinking) return; 

            const clickedMonster = monsters.find(m => m.x === targetX && m.y === targetY);

            if (clickedMonster && clickedMonster.side === currentTurn) {
                selectedMonster = clickedMonster;
                drawBoard();
                return;
            }

            if (selectedMonster) {
                if (clickedMonster && clickedMonster.side !== currentTurn) {
                    const attacked = attackMonster(selectedMonster, clickedMonster);
                    if (attacked) endTurn();
                } else if (!clickedMonster) {
                    const moved = moveMonster(selectedMonster, targetX, targetY);
                    if (moved) endTurn();
                }
            }
        }

        function endTurn() {
            selectedMonster = null;
            if (checkGameOver()) return;

            currentTurn = "enemy";
            isAiThinking = true;
            drawBoard();

            setTimeout(() => {
                runEnemyAI();
            }, 800);
        }

        function runEnemyAI() {
            const enemyPieces = monsters.filter(m => m.side === "enemy");
            if (enemyPieces.length === 0) return;

            const aiMonster = enemyPieces[Math.floor(Math.random() * enemyPieces.length)];
            let closestPlayer = null;
            let minDistance = 999;
            const playerPieces = monsters.filter(m => m.side === "player");

            playerPieces.forEach(p => {
                const dist = Math.abs(p.x - aiMonster.x) + Math.abs(p.y - aiMonster.y);
                if (dist < minDistance) {
                    minDistance = dist;
                    closestPlayer = p;
                }
            });

            if (closestPlayer) {
                const distanceX = Math.abs(closestPlayer.x - aiMonster.x);
                const distanceY = Math.abs(closestPlayer.y - aiMonster.y);
                let attacked = false;

                if (aiMonster.type === "soldier" && ((distanceX === 1 && distanceY === 0) || (distanceX === 0 && distanceY === 1))) {
                    attacked = attackMonster(aiMonster, closestPlayer);
                } else if (aiMonster.type === "assassin" && (distanceX === 1 && distanceY === 1)) {
                    attacked = attackMonster(aiMonster, closestPlayer);
                }

                if (!attacked) {
                    let bestX = aiMonster.x;
                    let findY = aiMonster.y;
                    let bestDist = minDistance;

                    for (let ty = 0; ty < ROWS; ty++) {
                        for (let tx = 0; tx < COLS; tx++) {
                            if (boardState[ty][tx] === 9) continue;
                            if (monsters.some(m => m.x === tx && m.y === ty)) continue;

                            let validMove = false;
                            const dx = Math.abs(tx - aiMonster.x);
                            const dy = Math.abs(ty - aiMonster.y);

                            if (aiMonster.type === "soldier" && ((dx === 1 && dy === 0) || (dx === 0 && dy === 1))) validMove = true;
                            if (aiMonster.type === "assassin" && (dx === 1 && dy === 1)) validMove = true;

                            if (validMove) {
                                const newDist = Math.abs(closestPlayer.x - tx) + Math.abs(closestPlayer.y - ty);
                                if (newDist < bestDist) {
                                    bestDist = newDist;
                                    bestX = tx;
                                    findY = ty;
                                }
                            }
                        }
                    }

                    aiMonster.x = bestX;
                    aiMonster.y = findY;
                    boardState[findY][bestX] = 2; 
                }
            }

            isAiThinking = false;
            currentTurn = "player";
            drawBoard();
            checkGameOver();
        }

        function moveMonster(monster, targetX, targetY) {
            const distanceX = Math.abs(targetX - monster.x);
            const distanceY = Math.abs(targetY - monster.y);
            let canMove = false;

            if (monster.type === "soldier") {
                if ((distanceX === 1 && distanceY === 0) || (distanceX === 0 && distanceY === 1)) canMove = true;
            } else if (monster.type === "archer") {
                if (distanceX === 1 && distanceY === 1) canMove = true;
            } else if (monster.type === "knight") {
                if (distanceX === 0 && (distanceY === 1 || distanceY === 2)) {
                    const midY = (monster.y + targetY) / 2;
                    if (distanceY === 2 && (boardState[midY][monster.x] === 9 || monsters.some(m => m.x === monster.x && m.y === midY))) return false;
                    canMove = true;
                }
            }

            if (canMove) {
                monster.x = targetX;
                monster.y = targetY;
                boardState[targetY][targetX] = (monster.side === "player") ? 1 : 2;
                return true;
            }
            return false;
        }

        function attackMonster(attacker, target) {
            const distanceX = Math.abs(target.x - attacker.x);
            const distanceY = Math.abs(target.y - attacker.y);
            let canAttack = false;

            if (attacker.type === "soldier" || attacker.type === "knight") {
                if ((distanceX === 1 && distanceY === 0) || (distanceX === 0 && distanceY === 1)) canAttack = true;
            } else if (attacker.type === "archer") {
                if ((distanceX === 2 && distanceY === 0) || (distanceX === 0 && distanceY === 2)) {
                    const midX = (attacker.x + target.x) / 2;
                    const midY = (attacker.y + target.y) / 2;
                    if (boardState[midY][midX] !== 9 && !monsters.some(m => m.x === midX && m.y === midY)) canAttack = true;
                }
            } else if (attacker.type === "assassin") {
                if (distanceX === 1 && distanceY === 1) canAttack = true;
            }

            if (canAttack) {
                target.hp -= 1;
                let logMessage = `⚔️ [${attacker.code}] が [${target.code}] に1ダメージ！\n`;

                if (target.hp > 0) {
                    if ((attacker.type === "soldier" || attacker.type === "knight" || attacker.type === "assassin") && 
                        ((distanceX === 1 && distanceY === 0) || (distanceX === 0 && distanceY === 1))) {
                        attacker.hp -= 1;
                        logMessage += `⚡ COUNTER: [${target.code}] の反撃！ [${attacker.code}] に1ダメージ！\n`;
                    }
                }

                alert(logMessage);

                if (target.hp <= 0) {
                    alert(`💥 [${target.code}] DESTROYED!`);
                    monsters = monsters.filter(m => m.id !== target.id);
                }
                if (attacker.hp <= 0) {
                    alert(`💥 [${attacker.code}] 反撃により大破 DESTROYED!`);
                    monsters = monsters.filter(m => m.id !== attacker.id);
                }

                return true;
            }
            if (attacker.side === "player") alert("射程外、または障害物があります。");
            return false;
        }

        function checkGameOver() {
            const hasPlayer = monsters.some(m => m.side === "player");
            const hasEnemy = monsters.some(m => m.side === "enemy");
            
            if (!hasEnemy) { document.getElementById('status').innerHTML = "🏁 <span style='color:#58a6ff;'><strong>MISSION CLEAR</strong></span><br>敵部隊の完全排除に成功。"; return true; }
            if (!hasPlayer) { document.getElementById('status').innerHTML = "💀 <span style='color:#ff7b72;'><strong>MISSION FAILED</strong></span><br>自軍ユニットが全滅しました。"; return true; }
            return false;
        }

        function updateStatusLabel() {
            let pScore = 0;
            let eScore = 0;
            for (let y = 0; y < ROWS; y++) {
                for (let x = 0; x < COLS; x++) {
                    if (boardState[y][x] === 1) pScore++;
                    if (boardState[y][x] === 2) eScore++;
                }
            }
            
            let statusHtml = "";
            if (selectedMonster) {
                statusHtml += `SELECT: <span style="color:${selectedMonster.color}; font-weight:bold;">[${selectedMonster.code}] (HP:${selectedMonster.hp}/${selectedMonster.maxHp})</span><br>`;
            } else {
                statusHtml += `SELECT: ユニット未選択<br>`;
            }
            
            const turnText = (currentTurn === "player") ? "<span style='color:#58a6ff;'>🌐 YOUR TURN</span>" : "<span style='color:#ff7b72;'>🤖 ENEMY PHASE</span>";
            statusHtml += `PHASE : ${turnText}<br>`;
            statusHtml += `TERRITORY: BLUE ${pScore} / RED ${eScore}`;
            
            document.getElementById('status').innerHTML = statusHtml;
        }

        drawBoard();
    </script>
</body>
</html>