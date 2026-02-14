<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Our Digital Love Letter</title>
    <style>
        :root {
            --romance-red: #d63031;
            --soft-pink: #fd79a8;
            --gold: #d4af37;
        }

        body {
            margin: 0;
            background: #fff5f5;
            font-family: 'Georgia', serif;
            overflow-x: hidden;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        /* Falling Hearts Animation */
        .heart {
            position: fixed;
            color: var(--soft-pink);
            font-size: 20px;
            user-select: none;
            z-index: -1;
            animation: fall linear forwards;
        }

        @keyframes fall {
            to { transform: translateY(100vh) rotate(360deg); opacity: 0; }
        }

        /* Envelope Styling */
        .envelope-wrapper {
            margin-top: 100px;
            perspective: 1000px;
            cursor: pointer;
        }

        .envelope {
            width: 300px;
            height: 200px;
            background: #f1c40f;
            position: relative;
            transition: transform 0.8s;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .wax-seal {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 50px;
            height: 50px;
            background: var(--romance-red);
            border-radius: 50%;
            border: 2px solid #b33939;
            z-index: 10;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            box-shadow: 0 4px 6px rgba(0,0,0,0.3);
        }

        /* Message Content */
        #message-area {
            display: none;
            width: 80%;
            max-width: 500px;
            background: white;
            padding: 40px;
            margin-top: 50px;
            border: 5px double var(--gold);
            text-align: center;
            font-style: italic;
            font-size: 1.5rem;
            animation: fadeIn 2s;
        }

        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

        .controls { margin: 20px; text-align: center; }
        button { padding: 10px 20px; cursor: pointer; background: var(--romance-red); color: white; border: none; border-radius: 20px; }
    </style>
</head>
<body>

    <div class="controls">
        <h2 id="countdown">Loading Countdown...</h2>
        <button onclick="generatePoem()">✨ Generate Secret Poem</button>
        <p id="poem-display"></p>
    </div>

    <div class="envelope-wrapper" onclick="openEnvelope()">
        <div class="envelope" id="env">
            <div class="wax-seal" id="seal">❤</div>
        </div>
    </div>

    <div id="message-area">
        <p id="user-text">"My love for you grows with every heartbeat..."</p>
    </div>

    <script>
        // 1. Falling Hearts Logic
        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('heart');
            heart.innerHTML = '❤';
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.animationDuration = Math.random() * 3 + 2 + 's';
            document.body.appendChild(heart);
            setTimeout(() => heart.remove(), 5000);
        }
        setInterval(createHeart, 300);

        // 2. Open Envelope
        function openEnvelope() {
            document.getElementById('env').style.transform = 'rotateX(180deg)';
            document.getElementById('seal').style.display = 'none';
            setTimeout(() => {
                document.getElementById('message-area').style.display = 'block';
            }, 500);
        }

        // 3. Countdown Timer
        const targetDate = new Date("Feb 14, 2026 00:00:00").getTime();
        setInterval(() => {
            const now = new Date().getTime();
            const diff = targetDate - now;
            const days = Math.floor(diff / (1000 * 60 * 60 * 24));
            document.getElementById('countdown').innerText = days + " Days Until Valentine's";
        }, 1000);

        // 4. Secret Poem Generator
        function generatePoem() {
            const poems = [
                "In your eyes, the stars find their home.",
                "Two hearts, one soul, a love that's grown.",
                "Every whisper of yours is my favorite song."
            ];
            document.getElementById('poem-display').innerText = poems[Math.floor(Math.random()*poems.length)];
        }
    </script>
</body>
</html>
