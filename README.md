<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Love ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI',sans-serif;
}

body{
    background:linear-gradient(135deg,#ff758c,#ff7eb3,#ffd3a5);
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
}

.card{
    width:420px;
    background:white;
    padding:40px;
    border-radius:20px;
    text-align:center;
    box-shadow:0 15px 35px rgba(0,0,0,.25);
    animation:fadeIn 2s ease;
}

h1{
    color:#ff2d55;
    margin-bottom:20px;
    font-size:35px;
}

p{
    font-size:18px;
    color:#444;
    line-height:1.8;
}

.heart{
    font-size:60px;
    animation:beat 1s infinite;
    margin:20px 0;
}

button{
    margin-top:25px;
    padding:12px 30px;
    border:none;
    border-radius:30px;
    background:#ff2d55;
    color:white;
    font-size:18px;
    cursor:pointer;
    transition:.3s;
}

button:hover{
    background:#e60039;
    transform:scale(1.08);
}

#message{
    margin-top:25px;
    font-size:22px;
    color:#ff0066;
    font-weight:bold;
}

@keyframes beat{
    0%{transform:scale(1);}
    50%{transform:scale(1.2);}
    100%{transform:scale(1);}
}

@keyframes fadeIn{
    from{
        opacity:0;
        transform:translateY(40px);
    }
    to{
        opacity:1;
        transform:translateY(0);
    }
}
</style>

</head>
<body>

<div class="card">
<h1>❤️ For My Sweetheart ❤️</h1>

<div class="heart">💖</div>

<p>
Every moment with you is a beautiful memory.<br><br>
You are my happiness, my strength, and my forever favorite person.
Thank you for filling my life with love, laughter, and endless smiles.
</p>

<button onclick="showLove()">
Click Here ❤️
</button>

<div id="message"></div>

</div>

<script>
function showLove(){
document.getElementById("message").innerHTML =
"I Love You Forever ❤️🥰<br>You Are My World 🌍💕";
}
</script>

</body>
</html>
