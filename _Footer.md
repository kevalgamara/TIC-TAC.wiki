<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Keval Game Dashboard</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background: #111;
      color: #fff;
      padding: 20px;
    }
    h1 {
      text-align: center;
      color: #ff5500;
    }
    .stats, .game-list, .add-game {
      background: #222;
      padding: 20px;
      margin: 20px auto;
      max-width: 600px;
      border-radius: 10px;
    }
    input, button {
      padding: 10px;
      margin: 5px 0;
      width: 100%;
      border: none;
      border-radius: 5px;
    }
    button {
      background: #ff5500;
      color: white;
      cursor: pointer;
    }
    ul {
      list-style: none;
      padding: 0;
    }
    li {
      background: #333;
      margin: 5px 0;
      padding: 10px;
      border-radius: 5px;
    }
  </style>
</head>
<body>

  <h1>Keval Game Dashboard</h1>

  <div class="stats">
    <h2>📊 Game Stats</h2>
    <p>Total Plays: <span id="plays">1245</span></p>
    <p>Total Kills: <span id="kills">630</span></p>
    <p>Matches Played: <span id="matches">210</span></p>
  </div>

  <div class="game-list">
    <h2>🎮 Current Games</h2>
    <ul id="gameList">
      <li>FF MAX Game – <a href="ffmax.html" target="_blank" style="color:#ff5500">Play</a></li>
      <li>Ludo Game – <a href="ludo.html" target="_blank" style="color:#ff5500">Play</a></li>
      <li>TIC TAC <a href="index.html" target="_blank" style="color:#ff5500">Play</a></li>
    </ul>
  </div>

  <div class="add-game">
    <h2>➕ Add New Game</h2>
    <input type="text" id="gameName" placeholder="Game Name (e.g. Snake)" />
    <input type="text" id="gameLink" placeholder="File Name (e.g. snake.html)" />
    <button onclick="addGame()">Add Game</button>
  </div>

  <script>
    function addGame() {
      const name = document.getElementById("gameName").value;
      const link = document.getElementById("gameLink").value;
      if (name && link) {
        const gameList = document.getElementById("gameList");
        const li = document.createElement("li");
        li.innerHTML = `${name} – <a href="${link}" target="_blank" style="color:#ff5500">Play</a>`;
        gameList.appendChild(li);
        document.getElementById("gameName").value = '';
        document.getElementById("gameLink").value = '';
      }
    }
  </script>

</body>
</html>