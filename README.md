# Birthday-wish
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy Birthday My Love ❤️</title>
<style>
    body {
        margin: 0;
        padding: 0;
        background: linear-gradient(to right, #ff758c, #ff7eb3);
        font-family: 'Segoe UI', sans-serif;
        text-align: center;
        color: white;
    }
    .container {
        margin-top: 100px;
    }
    h1 {
        font-size: 40px;
    }
    p {
        font-size: 20px;
        max-width: 600px;
        margin: auto;
        line-height: 1.6;
    }
    .btn {
        margin-top: 30px;
        padding: 12px 25px;
        font-size: 18px;
        border: none;
        border-radius: 25px;
        background: white;
        color: #ff4b7d;
        cursor: pointer;
    }
    .hidden {
        display: none;
        margin-top: 30px;
        font-size: 22px;
        animation: fadeIn 2s;
    }
    @keyframes fadeIn {
        from {opacity: 0;}
        to {opacity: 1;}
    }
</style>
</head>

<body>

<div class="container">
    <h1>🎂 Happy Birthday My Love 💖</h1>

    <p id="msg">
        Hey my dear Anu bby 😘<br><br>
        Un birthday na enaku romba special day da…<br>
        Nee vandhadhunaala dhan en life la happiness vandhudhu 💕<br><br>
        Un smile paatha odane en stress ellam poidum 😌<br>
        Un voice kekkaama oru naalum pogave mudiyadhu 🥺<br><br>
        I promise… naan epovume un kooda iruppen ❤️<br>
        Happy Birthday my everything 🎂💖
    </p>

    <button class="btn" onclick="showLove()">Click here ❤️</button>

    <div class="hidden" id="loveMsg">
        🥺💘<br><br>
        "Nee illa na naan illa…<br>
        Un love dhaan en life ah complete panradhu 💞<br><br>
        En kooda irundha podhum… world eh venam 💕<br>
        I love you so much Anu bby 😘❤️"
    </div>
</div>

<script>
function showLove() {
    document.getElementById("loveMsg").style.display = "block";
}
</script>

</body>
</html>
