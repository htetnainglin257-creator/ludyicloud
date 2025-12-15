<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>LUDY iCloud Service</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
:root{
--main:#4a6cf7;
--second:#7b4cf7;
}
body{
margin:0;
font-family:Arial,Helvetica,sans-serif;
background:#f6f7f9;
}
header{
background:#fff;
padding:15px;
border-bottom:1px solid #ddd;
}
.header-wrap{
max-width:1100px;
margin:auto;
display:flex;
align-items:center;
}
header img{height:48px;margin-right:15px}
h1{margin:0;font-size:22px}

nav{
background:#f8f9fa;
border-bottom:1px solid #ddd;
}
.nav-wrap{
max-width:1100px;
margin:auto;
}
.nav-wrap button{
background:none;
border:none;
padding:12px 18px;
font-size:15px;
cursor:pointer;
}
.nav-wrap button.active{
border-bottom:3px solid var(--main);
font-weight:bold;
}

section{
max-width:1100px;
margin:auto;
padding:20px;
display:none;
}
section.active{display:block}

.phone-img{text-align:center;margin:15px 0}
.phone-img img{max-width:260px}

table{
width:100%;
border-collapse:collapse;
margin-bottom:40px;
}
th,td{
border:1px solid #ccc;
padding:10px;
text-align:center;
}
th{
background:linear-gradient(90deg,var(--main),var(--second));
color:#fff;
}

.contact{
background:#fff;
padding:20px;
border-radius:8px;
margin:20px auto;
max-width:1100px;
}

footer{
text-align:center;
padding:15px;
background:linear-gradient(90deg,var(--main),var(--second));
color:#fff;
}

</style>

<script>
function showTab(id){
document.querySelectorAll("section").forEach(s=>s.classList.remove("active"));
document.querySelectorAll("nav button").forEach(b=>b.classList.remove("active"));
document.getElementById(id).classList.add("active");
document.getElementById(id+"Btn").classList.add("active");
}
</script>
</head>

<body onload="showTab('article')">

<header>
<div class="header-wrap">
<img src="logo.jpg">
<h1>LUDY iCloud Service</h1>
</div>
</header>

<nav>
<div class="nav-wrap">
<button id="articleBtn" onclick="showTab('article')">Article (iPhone)</button>
<button id="talkBtn" onclick="showTab('talk')">Talk (iPad)</button>
</div>
</nav>

<!-- IPHONE -->
<section id="article">

<h2>iPhone iCloud / WiFi Bypass</h2>

<h3>iPhone 11 Series</h3>
<div class="phone-img"><img src="images/iphone11.jpg"></div>
<table>
<tr><th>Model</th><th>CHA</th><th>Other</th></tr>
<tr><td>11</td><td>130,000</td><td>100,000</td></tr>
<tr><td>11 Pro</td><td>140,000</td><td>110,000</td></tr>
<tr><td>11 Pro Max</td><td>150,000</td><td>120,000</td></tr>
</table>

<h3>iPhone 12 Series</h3>
<div class="phone-img"><img src="images/iphone12.jpg"></div>
<table>
<tr><th>Model</th><th>CHA</th><th>Other</th></tr>
<tr><td>12 / mini</td><td>150,000</td><td>120,000</td></tr>
<tr><td>12 Pro</td><td>160,000</td><td>130,000</td></tr>
<tr><td>12 Pro Max</td><td>170,000</td><td>140,000</td></tr>
</table>

<h3>iPhone 13 Series</h3>
<div class="phone-img"><img src="images/iphone13.jpg"></div>
<table>
<tr><th>Model</th><th>CHA</th><th>Other</th></tr>
<tr><td>13 / mini</td><td>170,000</td><td>140,000</td></tr>
<tr><td>13 Pro</td><td>180,000</td><td>150,000</td></tr>
<tr><td>13 Pro Max</td><td>190,000</td><td>160,000</td></tr>
</table>

<h3>iPhone 14 Series</h3>
<div class="phone-img"><img src="images/iphone14.jpg"></div>
<table>
<tr><th>Model</th><th>CHA</th><th>Other</th></tr>
<tr><td>14 / Plus</td><td>190,000</td><td>160,000</td></tr>
<tr><td>14 Pro</td><td>200,000</td><td>170,000</td></tr>
<tr><td>14 Pro Max</td><td>210,000</td><td>180,000</td></tr>
</table>

<h3>iPhone 15 Series</h3>
<div class="phone-img"><img src="images/iphone15.jpg"></div>
<table>
<tr><th>Model</th><th>CHA</th><th>Other</th></tr>
<tr><td>15 / Plus</td><td>210,000</td><td>180,000</td></tr>
<tr><td>15 Pro</td><td>220,000</td><td>190,000</td></tr>
<tr><td>15 Pro Max</td><td>230,000</td><td>200,000</td></tr>
</table>

<h3>iPhone 16 Series</h3>
<div class="phone-img"><img src="images/iphone16.jpg"></div>
<table>
<tr><th>Model</th><th>CHA</th><th>Other</th></tr>
<tr><td>16 / Plus</td><td>230,000</td><td>200,000</td></tr>
<tr><td>16 Pro</td><td>240,000</td><td>210,000</td></tr>
<tr><td>16 Pro Max</td><td>250,000</td><td>220,000</td></tr>
</table>

<h3>iPhone 17 Series</h3>
<div class="phone-img"><img src="images/iphone17.jpg"></div>
<table>
<tr><th>Model</th><th>CHA</th><th>Other</th></tr>
<tr><td>17</td><td>250,000</td><td>220,000</td></tr>
<tr><td>17 Pro</td><td>260,000</td><td>230,000</td></tr>
<tr><td>17 Pro Max</td><td>270,000</td><td>240,000</td></tr>
</table>

</section>

<!-- IPAD -->
<section id="talk">

<h2>iPad iCloud / WiFi Bypass</h2>

<h3>iPad 6th Gen</h3>
<div class="phone-img"><img src="images/ipad6.jpg"></div>
<table>
<tr><th>Model</th><th>Price</th></tr>
<tr><td>iPad 6th Gen</td><td>40,000 Ks</td></tr>
</table>

<h3>iPad 7th Gen</h3>
<div class="phone-img"><img src="images/ipad7.jpg"></div>
<table>
<tr><th>Model</th><th>Price</th></tr>
<tr><td>iPad 7th Gen</td><td>60,000 Ks</td></tr>
</table>

<h3>iPad 8th Gen</h3>
<div class="phone-img"><img src="images/ipad8.jpg"></div>
<table>
<tr><th>Model</th><th>Price</th></tr>
<tr><td>iPad 8th Gen</td><td>80,000 Ks</td></tr>
</table>

<h3>iPad 9th Gen</h3>
<div class="phone-img"><img src="images/ipad9.jpg"></div>
<table>
<tr><th>Model</th><th>Price</th></tr>
<tr><td>iPad 9th Gen</td><td>100,000 Ks</td></tr>
</table>

<h3>iPad 10th Gen</h3>
<div class="phone-img"><img src="images/ipad10.jpg"></div>
<table>
<tr><th>Model</th><th>Price</th></tr>
<tr><td>iPad 10th Gen</td><td>120,000 Ks</td></tr>
</table>

<h3>iPad Air / Pro</h3>
<div class="phone-img"><img src="images/ipadair.jpg"></div>
<table>
<tr><th>Model</th><th>Price</th></tr>
<tr><td>iPad Air / Pro</td><td>Contact Us</td></tr>
</table>

</section>

<div class="contact">
<p>📞 09695457519</p>
<p>💬 Telegram: @ludy2007</p>
<p>📍 Lashio, Myanmar</p>
<a href="https://maps.apple/p/5d1Uwu6ZJd2xHL" target="_blank">View Map</a>
</div>

<footer>
© 2025 LUDY iCloud Service
</footer>

</body>
</html>
