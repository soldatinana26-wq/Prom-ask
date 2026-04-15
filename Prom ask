<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Prom?</title>
<style>
    body {
        text-align: center;
        font-family: Arial, sans-serif;
        background-color: #ffe6f0;
    }

    h1 {
        margin-top: 100px;
        font-size: 40px;
    }

    img {
        width: 250px;
        margin: 20px;
    }

    button {
        font-size: 20px;
        padding: 10px 20px;
        margin: 10px;
        cursor: pointer;
        border-radius: 10px;
        border: none;
    }

    #yes {
        background-color: #4CAF50;
        color: white;
    }

    #no {
        background-color: #ff4d4d;
        color: white;
        position: absolute;
    }
</style>
</head>

<body>

<h1>Will you go to prom with me? 💃🕺</h1>

<img src="https://media.giphy.com/media/3oEjI6SIIHBdRxXI40/giphy.gif">

<br>

<button id="yes" onclick="yesClicked()">Yes 😍</button>
<button id="no" onmouseover="moveNo()">No 😭</button>

<script>
function yesClicked() {
    document.body.innerHTML = "<h1>LET'S GOOOOO 🎉💖</h1><p>Best prom ever incoming 😎</p>";
}

function moveNo() {
    let button = document.getElementById("no");
    let x = Math.random() * window.innerWidth;
    let y = Math.random() * window.innerHeight;

    button.style.left = x + "px";
    button.style.top = y + "px";
}
</script>

</body>
</html>
