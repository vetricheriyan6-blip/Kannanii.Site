# Kannanii.Site
For herrr🫣
<!DOCTYPE html>
<html>
<head>
<title>For Jeevisha 💖</title>

<style>
body{
    margin:0;
    height:100vh;
    font-family:Arial;
    overflow:hidden;
    background:linear-gradient(135deg,#ffe6f0,#ffffff);
    display:flex;
    justify-content:center;
    align-items:center;
}

/* floating background */
.heart, .flower{
    position:absolute;
    animation:float 6s linear infinite;
    opacity:0.7;
}

.heart{
    color:pink;
    font-size:20px;
}

.flower{
    color:#ff66b2;
    font-size:18px;
}

@keyframes float{
    0%{transform:translateY(100vh) scale(0.8);}
    100%{transform:translateY(-10vh) scale(1.2);}
}

/* login box */
.box{
    position:relative;
    z-index:10;
    background:white;
    padding:25px;
    border-radius:20px;
    text-align:center;
    box-shadow:0 10px 25px rgba(0,0,0,0.1);
}

input{
    padding:10px;
    border:1px solid pink;
    border-radius:10px;
    margin-top:10px;
    outline:none;
}

button{
    margin-top:10px;
    padding:10px 15px;
    border:none;
    background:pink;
    color:white;
    border-radius:10px;
    cursor:pointer;
}

#main{
    display:none;
    text-align:center;
    position:relative;
    z-index:10;
}

h1{
    color:#ff4da6;
}
</style>
</head>

<body>

<!-- floating hearts & flowers -->
<div class="heart" style="left:10%;">🤍</div>
<div class="heart" style="left:25%; animation-delay:2s;">💗</div>
<div class="heart" style="left:40%; animation-delay:4s;">🤍</div>
<div class="heart" style="left:60%; animation-delay:1s;">💖</div>
<div class="heart" style="left:80%; animation-delay:3s;">🤍</div>

<div class="flower" style="left:15%; animation-delay:2.5s;">🌸</div>
<div class="flower" style="left:35%; animation-delay:1.5s;">🌷</div>
<div class="flower" style="left:55%; animation-delay:3.5s;">🌸</div>
<div class="flower" style="left:75%; animation-delay:0.5s;">🌷</div>

<!-- LOGIN -->
<div class="box" id="loginBox">
    <h3>Enter Password</h3>
    <input type="password" id="pass">
    <br>
    <button onclick="check()">Open</button>
</div>

<!-- MAIN -->
<div id="main">
    <h1>Hi Jeevisha 💖</h1>
    <p>Welcome to your special page 🌸</p>
</div>

<script>
function check(){
    var p = document.getElementById("pass").value;

    if(p == 2115){
        document.getElementById("loginBox").style.display="none";
        document.getElementById("main").style.display="block";
    }
    else{
        alert("Wrong password ❌");
    }
}
</script>

</body>
</html>
