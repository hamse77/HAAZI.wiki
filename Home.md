<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Online Rock, Paper, Scissors Game</title>

    <!-- Inline CSS -->
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #e9ecef;
            margin: 0;
            padding: 20px;
            text-align: center;
            position: relative; /* Positioning for overlay */
        }
        h1 {
            color: #ffcc00;
            text-shadow: 2px 2px 4px #000;
        }
        .player {
            margin: 20px;
            padding: 20px;
            background-color: rgba(0, 0, 0, 0.7);
            border-radius: 10px;
            display: inline-block;
        }
        .choice {
            font-size: 100px; /* Size of emoji */
            cursor: pointer;
            transition: transform 0.2s;
        }
        .choice:hover {
            transform: scale(1.1);
        }
        #result {
            margin-top: 20px;
            font-size: 1.5em;
            color: #d9534f;
            text-shadow: 1px 1px 2px #000;
        }
        /* Full-screen overlay styles */
        #overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.8);
            color: #fff;
            display: none; /* Hidden by default */
            justify-content: center;
            align-items: center;
            flex-direction: column;
            z-index: 1000; /* On top of other elements */
        }
        #overlay h2 {
            font-size: 3em;
            margin: 0;
            text-shadow: 2px 2px 4px #000;
        }
        #overlay p {
            font-size: 2em;
            margin-top: 20px;
        }
        #inviteLink {
            margin-top: 20px;
            font-size: 1.2em;
        }
        /* Go Back button styles */
        #goBackButton {
            margin-top: 30px;
            padding: 10px 20px;
            font-size: 1.2em;
            background-color: #28a745;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        #goBackButton:hover {
            background-color: #218838;
        }
        /* Player registration styles */
        #registration {
            margin: 20px;
            display: none; /* Hidden by default */
        }
        #registration input {
            padding: 10px;
            font-size: 1em;
            margin: 10px;
        }
        #startGameButton {
            padding: 10px 20px;
            font-size: 1em;
            background-color: #007bff;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        #startGameButton:hover {
            background-color: #0056b3;
        }
    </style>
</head>
<body>

    <h1>Online Rock, Paper, Scissors Game</h1>

    <!-- Player Registration Section -->
    <div id="registration">
        <h2>Enter Player Names</h2>
        <input type="text" id="player1Name" placeholder="Player 1 Name" />
        <input type="text" id="player2Name" placeholder="Player 2 Name" />
        <button id="startGameButton" onclick="startGame()">Start Game</button>
    </div>

    <div class="player" id="player1" style="display: none;">
        <h2 id="player1DisplayName"></h2>
        <span class="choice" onclick="playerChoice('player1', 'rock')">🪨</span>
        <span class="choice" onclick="playerChoice('player1', 'paper')">📃</span>
        <span class="choice" onclick="playerChoice('player1', 'scissors')">✂</span>
    </div>

    <div class="player" id="player2" style="display: none;">
        <h2 id="player2DisplayName"></h2>
        <span class="choice" onclick="playerChoice('player2', 'rock')">🪨</span>
        <span class="choice" onclick="playerChoice('player2', 'paper')">📃</span>
        <span class="choice" onclick="playerChoice('player2', 'scissors')">✂</span>
    </div>

    <div id="result"></div>

    <!-- Full-screen overlay for winner announcement -->
    <div id="overlay">
        <h2 id="winner"></h2>
        <p>🎉 Congratulations! 🎉</p>
        <!-- Go Back Button -->
        <button id="goBackButton" onclick="resetGame()">Go Back</button>
    </div>

    <div id="inviteLink"></div>

    <!-- Inline JavaScript -->
    <script>
        let player1Selection = '';
        let player2Selection = '';
        let player1Name = '';
        let player2Name = '';
        let gameId = Math.random().toString(36).substring(2, 10); // Generate a random game ID

        // Load custom sound effect for winner
        const winSound = new Audio('https://pfst.cf2.poecdn.net/processed/2f683162f83244effc25d9db4d6fa166c65f7c8c0b70743c9f5a043fbc0e5fa8');

        // Show registration section on page load
        window.onload = function() {
            document.getElementById('registration').style.display = 'block';
            generateInviteLink(); // Generate invite link on load
        };

        function startGame() {
            player1Name = document.getElementById('player1Name').value;
            player2Name = document.getElementById('player2Name').value;

            if (player1Name && player2Name) {
                document.getElementById('player1DisplayName').textContent = player1Name;
                document.getElementById('player2DisplayName').textContent = player2Name;

                document.getElementById('registration').style.display = 'none'; // Hide registration
                document.getElementById('player1').style.display = 'inline-block'; // Show Player 1
                document.getElementById('player2').style.display = 'inline-block'; // Show Player 2
            } else {
                alert('Please enter names for both players.');
            }
        }

        function playerChoice(player, choice) {
            if (player === 'player1') {
                player1Selection = choice;
                disableButtons('player2'); // Disable Player 2's buttons
            } else {
                player2Selection = choice;
                disableButtons('player1'); // Disable Player 1's buttons
            }
            checkWinner();
        }

        function disableButtons(player) {
            const choices = document.querySelectorAll(#${player} .choice);
            choices.forEach(choice => {
                choice.style.pointerEvents = 'none'; // Disable clicking
                choice.style.opacity = '0.5'; // Make buttons look disabled
            });
        }

        function checkWinner() {
            const result = document.getElementById('result');
            const overlay = document.getElementById('overlay');
            const winnerText = document.getElementById('winner');

            if (player1Selection && player2Selection) {
                if (player1Selection === player2Selection) {
                    result.textContent = "It's a tie!";
                    overlay.style.display = 'none'; // Hide overlay
                } else if (
                    (player1Selection === 'rock' && player2Selection === 'scissors') ||
                    (player1Selection === 'paper' && player2Selection === 'rock') ||
                    (player1Selection === 'scissors' && player2Selection === 'paper')
                ) {
                    result.textContent = ${player1Name} wins!;
                    winnerText.textContent = ${player1Name} is the Champion!; // Display winner
                    winSound.play(); // Play custom win sound
                    overlay.style.display = 'flex'; // Show overlay
                } else {
                    result.textContent = ${player2Name} wins!;
                    winnerText.textContent = ${player2Name} is the Champion!; // Display winner
                    winSound.play(); // Play custom win sound
                    overlay.style.display = 'flex'; // Show overlay
                }

                // Reset selections for the next round
                player1Selection = '';
                player2Selection = '';
            }
        }

        // Function to reset the game
        function resetGame() {
            const overlay = document.getElementById('overlay');
            const result = document.getElementById('result');
            overlay.style.display = 'none'; // Hide overlay
            result.textContent = ''; // Clear result text
            player1Selection = ''; // Reset player 1 selection
            player2Selection = ''; // Reset player 2 selection
            
            // Re-enable buttons for both players
            enableButtons('player1');
            enableButtons('player2');
        }

        function enableButtons(player) {
            const choices = document.querySelectorAll(#${player} .choice);
            choices.forEach(choice => {
                choice.style.pointerEvents = 'auto'; // Enable clicking
                choice.style.opacity = '1'; // Reset opacity
            });
        }

        // Function to generate an invite link
        function generateInviteLink() {
            const inviteLink = https://yourgameurl.com/join?game=${gameId}; // Replace with your actual game URL
            document.getElementById('inviteLink').innerHTML = `
                <p>Invite a friend to join your game:</p>
                <input type="text" value="${inviteLink}" readonly style="width: 300px;">
                <button onclick="copyLink('${inviteLink}')">Copy Link</button>
            `;
        }

        // Function to copy the invite link to clipboard
        function copyLink(link) {
            navigator.clipboard.writeText(link).then(() => {
                alert('Invite link copied to clipboard! You can share this link with others.');
            });
        }

    </script>

</body>
</html>