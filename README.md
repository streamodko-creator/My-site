<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BOARSE 2024 6.1</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#0d0d0d;
color:white;
}

header{
height:100vh;
display:flex;
justify-content:center;
align-items:center;
flex-direction:column;
background:linear-gradient(black,#1a1a1a);
}

h1{
font-size:70px;
color:orange;
}

p{
font-size:20px;
margin:15px;
color:#ccc;
}

button{
padding:15px 35px;
font-size:18px;
background:orange;
border:none;
border-radius:30px;
cursor:pointer;
}

button:hover{
background:#ff7b00;
}

section{
padding:80px 20px;
text-align:center;
}

.gallery{
display:flex;
justify-content:center;
flex-wrap:wrap;
gap:20px;
}

.gallery img{
width:300px;
border-radius:15px;
transition:.3s;
}

.gallery img:hover{
transform:scale(1.05);
}

.spec{
max-width:700px;
margin:auto;
font-size:20px;
line-height:40px;
}

footer{
padding:40px;
background:black;
text-align:center;
}
</style>

</head>

<body>

<header>

<h1>BOARSE 2024 6.1</h1>

<p>Ride Beyond Limits</p>

<button onclick="document.getElementById('gallery').scrollIntoView({behavior:'smooth'})">
Explore
</button>

</header>

<section id="gallery">

<h2>Gallery</h2>
<br>

<div class="gallery">

<img src="bike1.jpg">
<img src="bike2.jpg">
<img src="bike3.jpg">
<img src="bike4.jpg">

</div>

</section>

<section>

<h2>Specifications</h2>

<div class="spec">

Frame : BOARSE 2024 6.1 <br>
Color : Black / Orange <br>
Type : Dirt Jump / Street <br>
Brakes : Disc Brake <br>
Fork : Suspension <br>

</div>

</section>

<section>

<h2>Contact</h2>

<h1>📞 8664 0888</h1>

</section>


<footer>

© 2026 BOARSE

</footer>

</body>
</html> My-site
