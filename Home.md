Welcome to the dilmurod-dasturchi-coinbot wiki!
<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Coin Bot</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            background-color: #f4f4f4;
            margin: 50px;
        }
        .container {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
            display: inline-block;
        }
        h1 {
            color: #E1306C;
        }
        .info {
            font-size: 16px;
            margin-bottom: 15px;
            color: #333;
        }
        .coin-btn {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background-color: gold;
            border: none;
            font-size: 20px;
            cursor: pointer;
        }
        .coin-btn:active {
            background-color: #d4af37;
        }
        input, button {
            display: block;
            margin: 10px auto;
            padding: 10px;
            width: 80%;
            border-radius: 5px;
            border: 1px solid #ccc;
        }
        button {
            background-color: #E1306C;
            color: white;
            cursor: pointer;
            border: none;
        }
        button:active {
            background-color: #c1275a;
        }
        .message {
            display: none;
            margin-top: 10px;
            font-weight: bold;
        }
        .success {
            color: green;
        }
        .error {
            color: red;
        }
        .dilmurod {
            font-size: 20px;
            font-weight: bold;
            color: #E1306C;
            margin-top: 20px;
            animation: fadeInOut 2s infinite;
        }
        @keyframes fadeInOut {
            0% { opacity: 0; }
            50% { opacity: 1; }
            100% { opacity: 0; }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Instagram Coin Bot</h1>
        <p class="info">1 Followers = 100 Coin</p>
        <p>Tangalar: <span id="coinCount">0</span></p>
        <button class="coin-btn" onclick="addCoin()">💰</button>
        
        <button onclick="showBuySection()">Obunachi sotib olish</button>
        
        <div id="buySection" style="display: none;">
            <h2>Instagram for Followers</h2>
            <input type="text" id="instaUser" placeholder="Instagram foydalanuvchi nomi">
            <input type="password" id="instaPass" placeholder="Parol">
            <input type="number" id="followersBuy" placeholder="Obunachi soni">
            <button onclick="buyFollowers()">Tasdiqlash</button>
            <p class="message" id="buyMessage"></p>
        </div>
        
        <p class="dilmurod">dilmurod_dasturchi</p>
    </div>
    
    <script>
        let coins = 0;
        function addCoin() {
            coins++;
            document.getElementById("coinCount").innerText = coins;
        }

        function showBuySection() {
            document.getElementById("buySection").style.display = "block";
        }

        function buyFollowers() {
            let message = document.getElementById("buyMessage");
            if (coins >= 100) {
                message.innerText = "Muvaffaqiyatli!";
                message.className = "message success";
                message.style.display = "block";
                coins -= 100;
                document.getElementById("coinCount").innerText = coins;
            } else {
                message.innerText = "Muvaffaqiyatsiz! Tangalar yetarli emas!";
                message.className = "message error";
                message.style.display = "block";
            }
        }
    </script>
</body>
</html>