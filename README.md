# Rojak-n-Mee-Siam<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Rojak & Mee Siam | Geylang Serai</title>

<style>
:root{
  --green:#0b5d1e;
  --gold:#c9a227;
  --bg:#f7f7f7;
}

*{box-sizing:border-box;margin:0;padding:0;font-family:Arial,Helvetica,sans-serif}

body{background:var(--bg);color:#222;line-height:1.6}

/* HEADER */
header{
  background:white;
  position:sticky;
  top:0;
  z-index:1000;
  box-shadow:0 4px 20px rgba(0,0,0,.08)
}
.nav{
  max-width:1200px;
  margin:auto;
  padding:15px 20px;
  display:flex;
  justify-content:space-between;
  align-items:center
}
.logo{
  font-weight:800;
  color:var(--green);
  font-size:1.2rem
}
.menu-btn{
  font-size:1.5rem;
  cursor:pointer;
  display:none
}
nav a{
  margin-left:25px;
  text-decoration:none;
  color:#222;
  font-weight:600
}
nav a:hover{color:var(--green)}

/* MOBILE NAV */
@media(max-width:768px){
  .menu-btn{display:block}
  nav{
    position:absolute;
    top:70px;
    left:0;
    right:0;
    background:white;
    display:none;
    flex-direction:column;
    padding:20px
  }
  nav a{margin:12px 0}
  nav.show{display:flex}
}

/* SECTIONS */
section{
  padding:80px 20px;
  max-width:1100px;
  margin:auto
}
.section-title{
  text-align:center;
  font-size:2rem;
  color:var(--green);
  margin-bottom:10px
}
.section-sub{
  text-align:center;
  color:#666;
  margin-bottom:50px
}

/* HERO */
.hero{
  text-align:center;
  padding-top:100px
}
.hero h1{
  font-size:2.5rem;
  color:var(--green)
}
.hero span{color:var(--gold)}
.hero p{
  max-width:700px;
  margin:20px auto;
  color:#555
}

/* MENU */
.menu-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:20px
}
.card{
  background:white;
  padding:20px;
  border-radius:15px;
  box-shadow:0 10px 30px rgba(0,0,0,.08);
  transition:.3s
}
.card:hover{transform:translateY(-6px)}
.price{color:var(--green);font-weight:700}
.badge{
  display:inline-block;
  background:var(--green);
  color:white;
  padding:5px 10px;
  border-radius:20px;
  font-size:.75rem;
  margin-bottom:8px
}

/* INFO */
.info-box{
  background:white;
  padding:40px;
  border-radius:18px;
  box-shadow:0 15px 40px rgba(0,0,0,.08)
}
.info-box p{margin-bottom:15px}

/* REVIEW */
.review{
  background:white;
  padding:40px;
  border-radius:18px;
  box-shadow:0 15px 40px rgba(0,0,0,.08)
}
.stars{color:var(--gold);font-size:1.3rem;margin-bottom:10px}

/* FOOTER */
footer{
  background:#0b5d1e;
  color:white;
  text-align:center;
  padding:25px
}
</style>
</head>

<body>

<header>
  <div class="nav">
    <div class="logo">Rojak & Mee Siam</div>
    <div class="menu-btn" onclick="toggleMenu()">☰</div>
    <nav id="nav">
      <a href="#menu">Menu</a>
      <a href="#info">Info</a>
      <a href="#reviews">Reviews</a>
      <a href="#location">Location</a>
    </nav>
  </div>
</header>

<section class="hero">
  <h1>Authentic <span>Indian Rojak</span> & Mee Siam</h1>
  <p>Serving timeless flavours from the old Geylang Serai Market — a true legacy hawker experience.</p>
</section>

<section id="menu">
  <h2 class="section-title">Menu</h2>
  <p class="section-sub">Freshly prepared daily</p>

  <div class="menu-grid">
    <div class="card">
      <div class="badge">Morning Only • Limited</div>
      <h3>Mee Siam</h3>
      <p class="price">$4.00</p>
    </div>
    <div class="card"><h3>Paru Lembu</h3><p class="price">$2.00</p></div>
    <div class="card"><h3>Limpa Lembu</h3><p class="price">$2.00</p></div>
    <div class="card"><h3>Hati Lembu</h3><p class="price">$1.20</p></div>
    <div class="card"><h3>Sotong Kering</h3><p class="price">$2.00</p></div>
    <div class="card"><h3>Fish Cake</h3><p class="price">$1.60</p></div>
    <div class="card"><h3>Udang Tepong</h3><p class="price">$2.00</p></div>
    <div class="card"><h3>Tempeh</h3><p class="price">$2.00</p></div>
    <div class="card"><h3>Tahu</h3><p class="price">$1.20</p></div>
  </div>
</section>

<section id="info">
  <h2 class="section-title">Information</h2>
  <div class="info-box">
    <p>🕌 Closed every Friday from <b>12:30 PM – 2:00 PM</b> for prayer.</p>
    <p>🍠 Sweet potato rojak gravy with <b>unlimited refills</b>.</p>
    <p>🏨 Featured at The Fullerton Hotel.</p>
    <p>🇸🇬 Former Prime Minister Halimah Yacob’s husband has enjoyed rojak here.</p>
    <p>📞 Contact: Yet to come.</p>
  </div>
</section>

<section id="reviews">
  <h2 class="section-title">Customer Review</h2>
  <div class="review">
    <div class="stars">★★★★★</div>
    <p>
      A legacy Indian Rojak and Mee Siam stall that has existed for over 50 years.
      The sweet potato–based rojak gravy is nostalgic and authentic, while the
      Mamak-style Mee Siam is increasingly rare to find today. Long queues are a
      testament to its popularity.
    </p>
    <b>— Anonymous Customer</b>
  </div>
</section>

<section id="location">
  <h2 class="section-title">Location</h2>
  <p class="section-sub">Find us here</p>
  <p style="text-align:center;font-weight:600">
    Geylang Serai Market & Food Centre<br>
    Level 2, #02-126
  </p>
</section>

<footer>
  © Rojak & Mee Siam • Legacy Hawker
</footer>

<script>
function toggleMenu(){
  document.getElementById("nav").classList.toggle("show");
}
</script>

</body>
</html>
