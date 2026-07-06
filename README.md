done<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Y.A.S Custom Clothing & Merch</title>

<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700&family=Montserrat:wght@300;400;600&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{
background:#0b0b0b;
color:white;
font-family:Montserrat,sans-serif;
}

header{
background:#000;
padding:20px;
position:sticky;
top:0;
z-index:999;
}

nav{
display:flex;
justify-content:space-between;
align-items:center;
max-width:1200px;
margin:auto;
}

.logo{
font-family:Orbitron,sans-serif;
font-size:28px;
font-weight:bold;
color:#46d8ff;
}

nav ul{
display:flex;
list-style:none;
gap:20px;
}

nav a{
color:white;
text-decoration:none;
font-weight:600;
}

nav a:hover{
color:#46d8ff;
}

.hero{
height:90vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
padding:20px;
background:linear-gradient(rgba(0,0,0,.65),rgba(0,0,0,.75)),url("https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=1600&q=80");
background-size:cover;
background-position:center;
}

.hero h1{
font-size:60px;
font-family:Orbitron,sans-serif;
color:#46d8ff;
}

.hero p{
font-size:22px;
margin:20px 0;
max-width:700px;
}

.button{
display:inline-block;
padding:15px 35px;
background:#46d8ff;
color:black;
font-weight:bold;
border-radius:50px;
text-decoration:none;
transition:.3s;
}

.button:hover{
transform:scale(1.05);
background:#00aaff;
}

.section{
padding:80px 20px;
max-width:1200px;
margin:auto;
}

.section h2{
text-align:center;
font-size:40px;
margin-bottom:40px;
font-family:Orbitron,sans-serif;
}

.products{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:30px;
}

.card{
background:#171717;
border-radius:12px;
overflow:hidden;
transition:.3s;
}

.card:hover{
transform:translateY(-8px);
}

.card img{
width:100%;
display:block;
}

.card h3{
padding:15px;
}

.card p{
padding:0 15px 20px;
color:#bbb;
}

footer{
background:#000;
padding:40px;
text-align:center;
margin-top:50px;
color:#aaa;
}

</style>

</head>

<body>

<header>

<nav>

<div class="logo">Y.A.S</div>

<ul>

<li><a href="#">Home</a></li>
<li><a href="#">Shop</a></li>
<li><a href="#">Hoodies</a></li>
<li><a href="#">T-Shirts</a></li>
<li><a href="#">Events</a></li>
<li><a href="#">Contact</a></li>

</ul>

</nav>

</header>

<section class="hero">

<h1>Y.A.S Custom Clothing & Merch</h1>

<p>Built by Enthusiasts. Worn with Pride.</p>

<a class="button" href="#">SHOP NOW</a>

</section>

<section class="section">

<h2>Featured Collections</h2>

<div class="products">

<div class="card">
<img src="https://picsum.photos/500/500?1">
<h3>Performance Hoodies</h3>
<p>Premium heavyweight hoodies.</p>
</div>

<div class="card">
<img src="https://picsum.photos/500/500?2">
<h3>Automotive T-Shirts</h3>
<p>DTF printed premium tees.</p>
</div>

<div class="card">
<img src="https://picsum.photos/500/500?3">
<h3>Limited Editions</h3>
<p>Exclusive event merchandise.</p>
</div>

</div>

</section>

<footer>

© 2026 Y.A.S Custom Clothing & Merch

</footer>

</body>
</html>