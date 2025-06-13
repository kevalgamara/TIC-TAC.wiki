<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tic Tac Toe</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            background-color: #f5f5f5;
        }
        
        h1 {
            color: #333;
            margin-bottom: 10px;
        }
        
        .scoreboard {
            display: flex;
            justify-content: space-around;
            width: 300px;
            margin-bottom: 20px;
        }
        
        .player-score {
            text-align: center;
            padding: 10px 20px;
            background-color: white;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        
        .player-score.x {
            border: 2px solid #f44336;
        }
        
        .player-score.o {
            border: 2px solid #2196F3;
        }
        
        .player-score.active {
            background-color: #e0e0e0;
        }
        
        .board {
            display: grid;
            grid-template-columns: repeat(3, 100px);
            grid-template-rows: repeat(3, 100px);
            gap: 5px;
            margin-bottom: 20px;
        }
        
        .cell {
            width: 100px;
            height: 100px;
            background-color: white;
            border: 2px solid #333;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 48px;
            cursor: pointer;
            transition: background-color 0.3s;
        }
        
        .cell:hover {
            background-color: #eee;
        }
        
        .status {
            font-size: 24px;
            margin-bottom: 20px;
            font-weight: bold;
            color: #333;
        }
        
        .buttons {
            display: flex;
            gap: 10px;
        }
        
        button {
            padding: 10px 20px;
            font-size: 16px;
            background-color: #4CAF50;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            transition: background-color 0.3s;
        }
        
        button:hover {
            background-color: #45a049;
        }
        
        .x {
            color: #f44336;
        }
        
        .o {
            color: #2196F3;
        }
        
        /* Popup styles */
        .popup {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.5);
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }
        
        .popup-content {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            text-align: center;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            animation: popup 0.4s;
        }
        
        @keyframes popup {
            from {transform: scale(0.8); opacity: 0;}
            to {transform: scale(1); opacity: 1;}
        }
        
        .popup h2 {
            margin-top: 0;
            color: #333;
        }
        
        .popup button {
            margin-top: 20px;
        }
    </style>
</head>
<body>
    <h1>Tic Tac Toe</h1>
    
    <div class="scoreboard">
        <div class="player-score x active" id="score-x">
            <h3>Player X</h3>
            <p>Wins: <span id="wins-x">0</span></p>
        </div>
        <div class="player-score o" id="score-o">
            <h3>Player O</h3>
            <p>Wins: <span id="wins-o">0</span></p>
        </div>
    </div>
    
    <div class="status">Player X's turn</div>
    <div class="board" id="board">
        <div class="cell" data-index="0"></div>
        <div class="cell" data-index="1"></div>
        <div class="cell" data-index="2"></div>
        <div class="cell" data-index="3"></div>
        <div class="cell" data-index="4"></div>
        <div class="cell" data-index="5"></div>
        <div class="cell" data-index="6"></div>
        <div class="cell" data-index="7"></div>
        <div class="cell" data-index="8"></div>
    </div>
    
    <div class="buttons">
        <button id="restart">Restart Game</button>
        <button id="reset">Reset Scores</button>
    </div>
    
    <!-- Popup for game result -->
    <div class="popup" id="popup">
        <div class="popup-content">
            <h2 id="popup-message">Player X wins!</h2>
            <button id="popup-button">Continue</button>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // Game elements
            const board = document.getElementById('board');
            const cells = document.querySelectorAll('.cell');
            const status = document.querySelector('.status');
            const restartButton = document.getElementById('restart');
            const resetButton = document.getElementById('reset');
            const popup = document.getElementById('popup');
            const popupMessage = document.getElementById('popup-message');
            const popupButton = document.getElementById('popup-button');
            
            // Score elements
            const scoreX = document.getElementById('score-x');
            const scoreO = document.getElementById('score-o');
            const winsX = document.getElementById('wins-x');
            const winsO = document.getElementById('wins-o');
            
            // Game state
            let currentPlayer = 'X';
            let gameState = ['', '', '', '', '', '', '', '', ''];
            let gameActive = true;
            let scores = { X: 0, O: 0 };
            
            const winningConditions = [
                [0, 1, 2], [3, 4, 5], [6, 7, 8], // rows
                [0, 3, 6], [1, 4, 7], [2, 5, 8], // columns
                [0, 4, 8], [2, 4, 6]             // diagonals
            ];
            
            // Handle cell click
            function handleCellClick(e) {
                const clickedCell = e.target;
                const clickedCellIndex = parseInt(clickedCell.getAttribute('data-index'));
                
                if (gameState[clickedCellIndex] !== '' || !gameActive) {
                    return;
                }
                
                gameState[clickedCellIndex] = currentPlayer;
                clickedCell.textContent = currentPlayer;
                clickedCell.classList.add(currentPlayer.toLowerCase());
                
                checkResult();
            }
            
            // Check game result
            function checkResult() {
                let roundWon = false;
                
                for (let i = 0; i < winningConditions.length; i++) {
                    const [a, b, c] = winningConditions[i];
                    
                    if (gameState[a] === '' || gameState[b] === '' || gameState[c] === '') {
                        continue;
                    }
                    
                    if (gameState[a] === gameState[b] && gameState[b] === gameState[c]) {
                        roundWon = true;
                        break;
                    }
                }
                
                if (roundWon) {
                    scores[currentPlayer]++;
                    updateScores();
                    showPopup(`Player ${currentPlayer} wins!`);
                    gameActive = false;
                    return;
                }
                
                if (!gameState.includes('')) {
                    showPopup("Game ended in a draw!");
                    gameActive = false;
                    return;
                }
                
                switchPlayer();
            }
            
            // Switch player
            function switchPlayer() {
                currentPlayer = currentPlayer === 'X' ? 'O' : 'X';
                status.textContent = `Player ${currentPlayer}'s turn`;
                
                // Update active player indicator
                scoreX.classList.toggle('active', currentPlayer === 'X');
                scoreO.classList.toggle('active', currentPlayer === 'O');
            }
            
            // Show popup with message
            function showPopup(message) {
                popupMessage.textContent = message;
                popup.style.display = 'flex';
            }
            
            // Update score display
            function updateScores() {
                winsX.textContent = scores.X;
                winsO.textContent = scores.O;
            }
            
            // Restart the current game
            function restartGame() {
                currentPlayer = 'X';
                gameState = ['', '', '', '', '', '', '', '', ''];
                gameActive = true;
                status.textContent = `Player ${currentPlayer}'s turn`;
                
                cells.forEach(cell => {
                    cell.textContent = '';
                    cell.classList.remove('x', 'o');
                });
                
                // Reset active player indicator
                scoreX.classList.add('active');
                scoreO.classList.remove('active');
            }
            
            // Reset all scores and current game
            function resetScores() {
                scores = { X: 0, O: 0 };
                updateScores();
                restartGame();
            }
            
            // Event listeners
            cells.forEach(cell => {
                cell.addEventListener('click', handleCellClick);
            });
            
            restartButton.addEventListener('click', restartGame);
            resetButton.addEventListener('click', resetScores);
            popupButton.addEventListener('click', () => {
                popup.style.display = 'none';
                restartGame();
            });
        });
    </script>
</body>
</html>