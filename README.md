<!DOCTYPE html>
<html>
<head>
    <title>Gentry's Homework</title>
    <style>
        body {
            font-family: Arial;
            background: #121212;
            color: white;
            text-align: center;
        }
        input, button {
            padding: 10px;
            margin: 5px;
            border-radius: 5px;
            border: none;
        }
        button {
            background: #4CAF50;
            color: white;
            cursor: pointer;
        }
        .game {
            margin: 10px;
            padding: 10px;
            background: #1e1e1e;
            border-radius: 8px;
        }
        a {
            color: #00ffcc;
            text-decoration: none;
        }
    </style>
</head>
<body>

    <h1>📚 Gentry's Homework</h1>
    <p>(Totally educational… probably 😏)</p>

    <input id="name" placeholder="Game Name">
    <input id="link" placeholder="Game URL">
    <button onclick="addGame()">Add Game</button>

    <div id="list"></div>

    <script>
        let defaultGames = [
            { name: "Krunker", link: "https://krunker.io" },
            { name: "1v1.LOL", link: "https://1v1.lol" },
            { name: "Agar.io", link: "https://agar.io" },
            { name: "Slither.io", link: "https://slither.io" },
            { name: "Tetris", link: "https://tetris.com/play-tetris" },
            { name: "Cookie Clicker", link: "https://orteil.dashnet.org/cookieclicker/" },

            { name: "3D Tuning", link: "https://3dtuning.com" },
            { name: "Keyboard Simulator", link: "https://keyboardsimulator.xyz" },
            { name: "Oskar Stalberg", link: "https://oskarstalberg.com" },
            { name: "OpenGuessr", link: "https://openguessr.com" },
            { name: "Floor796", link: "https://floor796.com" },
            { name: "Slow Roads", link: "https://slowroads.io" },
            { name: "Cloud.gg", link: "https://cloud.gg" },
            { name: "Lostgamer", link: "https://lostgamer.io" },
            { name: "Eaglercraft", link: "https://eaglercraft.com" }
        ];

        let games = JSON.parse(localStorage.getItem("games"));

        if (!games) {
            games = defaultGames;
            localStorage.setItem("games", JSON.stringify(games));
        }

        function save() {
            localStorage.setItem("games", JSON.stringify(games));
        }

        function render() {
            const list = document.getElementById("list");
            list.innerHTML = "";

            games.forEach((game, index) => {
                const div = document.createElement("div");
                div.className = "game";
                div.innerHTML = `
                    <strong>${game.name}</strong><br>
                    <a href="${game.link}" target="_blank">Open</a><br>
                    <button onclick="removeGame(${index})">❌ Remove</button>
                `;
                list.appendChild(div);
            });
        }

        function addGame() {
            const name = document.getElementById("name").value;
            const link = document.getElementById("link").value;

            if (!name || !link) {
                alert("Fill both fields!");
                return;
            }

            games.push({ name, link });
            save();
            render();

            document.getElementById("name").value = "";
            document.getElementById("link").value = "";
        }

        function removeGame(index) {
            games.splice(index, 1);
            save();
            render();
        }

        render();
    </script>

</body>
</html>
