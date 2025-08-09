# MG-luminor-<!--
MG Luminor - Single-file HTML/CSS/JS website
How to use:
 - Save this file as index.html and open in browser.
 - Replace hero and gallery images with your own (look for <!-- REPLACE IMAGE --> comments).
 - To deploy: upload to GitHub Pages, Vercel, or any static hosting.

Author: ChatGPT
-->

<!doctype html>
<html lang="sr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>MG Luminor — Molersko gipsarski radovi</title>
  <meta name="description" content="MG Luminor — profesionalni molersko-gipsarski radovi: gletovanje, brušenje, dekorativni malteri, bojenje.">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#f6f7f8; --accent:#d39a1a; --dark:#2b2b2b; --muted:#6b6b6b;
      --container:1100px;
    }
    *{box-sizing:border-box}
    body{font-family:Inter,system-ui,Arial,sans-serif;margin:0;color:var(--dark);background:var(--bg);-webkit-font-smoothing:antialiased}
    .container{max-width:var(--container);margin:0 auto;padding:0 20px}

    header{position:fixed;inset:0 0 auto 0;height:70px;display:flex;align-items:center;background:rgba(255,255,255,0.85);backdrop-filter:blur(4px);box-shadow:0 2px 8px rgba(0,0,0,0.05);z-index:40}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:46px;height:46px;border-radius:8px;background:linear-gradient(135deg,var(--accent),#f2c86b);display:flex;align-items:center;justify-content:center;font-weight:700;color:white;box-shadow:0 4px 10px rgba(0,0,0,0.08)}
    .brand h1{font-size:18px;margin:0}
    .brand p{margin:0;font-size:12px;color:var(--muted)}
    nav{margin-left:auto}
    nav a{margin-left:18px;text-decoration:none;color:var(--dark);font-weight:600}

    /* HERO */
    .hero{height:78vh;min-height:420px;display:flex;align-items:center;color:white;position:relative}
    .hero::before{content:"";position:absolute;inset:0;background-image:url('https://images.unsplash.com/photo-1570129477492-45c003edd2be?q=80&w=1600&auto=format&fit=crop&ixlib=rb-4.0.3&s=5b7d2b4a1c2e5d5b3a6ee0c3f6f0f7c9');background-size:cover;background-position:center;filter:brightness(0.55);}
    /* REPLACE IMAGE: change URL above to your preferred background */
    .hero .container{position:relative;z-index:2}
    .hero-card{max-width:820px;padding:28px;border-radius:12px;background:linear-gradient(180deg,rgba(0,0,0,0.18),rgba(0,0,0,0.12));backdrop-filter:blur(2px)}
    .hero h2{font-size:40px;margin:0 0 8px;letter-spacing:-0.5px}
    .hero p{margin:0 0 18px;color:rgba(255,255,255,0.95)}
    .btn{display:inline-block;padding:12px 18px;border-radius:8px;background:var(--accent);color:white;text-decoration:none;font-weight:700}

    section{padding:64px 0}
    .services{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
    .card{background:white;padding:18px;border-radius:10px;box-shadow:0 6px 18px rgba(20,20,20,0.04)}
    .card h3{margin:0 0 8px}
    .muted{color:var(--muted)}

    .gallery-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
    .gallery-grid img{width:100%;height:180px;object-fit:cover;border-radius:8px}

    .contact-card{display:flex;gap:18px;align-items:center}
    .contact-info{flex:1}
    .phone{font-size:22px;font-weight:700;color:var(--accent)}

    footer{padding:28px 0;text-align:center;color:var(--muted);font-size:14px}

    /* responsive */
    @media (max-width:900px){.services{grid-template-columns:repeat(2,1fr)}.gallery-grid{grid-template-columns:repeat(2,1fr)}.hero h2{font-size:28px}}
    @media (max-width:600px){.services{grid-template-columns:1fr}.gallery-grid{grid-template-columns:1fr}.hero{height:60vh}}
  </style>
</head>
<body>
  <header>
    <div class="container" style="display:flex;align-items:center;gap:18px">
      <div class="brand">
        <div class="logo">MG</div>
        <div>
          <h1>MG Luminor</h1>
          <p>Molersko gipsarski radovi</p>
        </div>
      </div>
      <nav>
        <a href="#usluge">Usluge</a>
        <a href="#galerija">Galerija</a>
        <a href="#kontakt">Kontakt</a>
      </nav>
    </div>
  </header>

  <main style="padding-top:90px">
    <section class="hero">
      <div class="container">
        <div class="hero-card">
          <h2>MG Luminor</h2>
          <p>Profesionalni molersko-gipsarski radovi — gletovanje, brušenje, dekorativni završni radovi i bojenje.
          Radimo brzo, čisto i pouzdano. 100% zadovoljstvo.
          </p>
          <a class="btn" href="#kontakt">Zatraži ponudu</a>
        </div>
      </div>
    </section>

    <section id="usluge">
      <div class="container">
        <h2>Naše usluge</h2>
        <p class="muted">Od pripreme zidova i plafona, do završnih dekorativnih radova.</p>
        <div class="services" style="margin-top:18px">
          <div class="card">
            <h3>Gletovanje & brušenje</h3>
            <p class="muted">Precizno nanosimo i brusemo površine za savršen završni sloj.</p>
          </div>
          <div class="card">
            <h3>Molerski radovi</h3>
            <p class="muted">Ofarbamo unutrašnje i spoljašnje površine, koristimo visokokvalitetne boje.</p>
          </div>
          <div class="card">
            <h3>Dekorativni & izolacija</h3>
            <p class="muted">Dekorativni malteri, tapete, termoizolacija i završne obrade.</p>
          </div>
        </div>
      </div>
    </section>

    <section id="galerija">
      <div class="container">
        <h2>Galerija radova</h2>
        <p class="muted">Neke od izvedenih radova — klikni za veću sliku.</p>
        <div class="gallery-grid" style="margin-top:16px">
          <!-- Replace these images with your own photos -->
          <img src="https://images.unsplash.com/photo-1600585154340-be6161a56a0c?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=3d8a1a6a9b8f7c6d5e4f2a1b" alt="rad1">
          <img src="https://images.unsplash.com/photo-1600585154036-1d8b7f3b2146?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=6a2b4a1c2e3f4b5c6d7e8f9a" alt="rad2">
          <img src="https://images.unsplash.com/photo-1581090700227-8c6b0b4f3f7b?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=4b2c1d3e5f6a7b8c9d0e1f2a" alt="rad3">
          <img src="https://images.unsplash.com/photo-1582582494705-8b6a7b8c9d0e?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=1a2b3c4d5e6f7a8b9c0d" alt="rad4">
          <img src="https://images.unsplash.com/photo-1581091215367-2a4a5b6c7d8e?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=abcdef1234567890abcdef12" alt="rad5">
          <img src="https://images.unsplash.com/photo-1581091012184-5b6c7d8e9f0a?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=123456abcdef7890abcdef12" alt="rad6">
        </div>
      </div>
    </section>

    <section id="kontakt">
      <div class="container">
        <h2>Kontakt</h2>
        <div class="contact-card" style="margin-top:12px">
          <div class="contact-info">
            <p class="muted">Pozovite ili pošaljite poruku za brzu procjenu i dogovor termina.</p>
            <div class="phone">+387 60 123 456</div>
            <p style="margin:8px 0" class="muted">Email: <a href="mailto:mg.luminor@example.com">mg.luminor@example.com</a></p>
            <p class="muted">Radimo: Pon-Pet 08:00 — 18:00</p>
          </div>
          <div style="min-width:320px">
            <form action="mailto:mg.luminor@example.com" method="post" enctype="text/plain">
              <div style="margin-bottom:8px"><input name="Ime" placeholder="Ime i prezime" required style="width:100%;padding:10px;border:1px solid #e4e4e4;border-radius:8px"></div>
              <div style="margin-bottom:8px"><input name="Telefon" placeholder="Telefon" required style="width:100%;padding:10px;border:1px solid #e4e4e4;border-radius:8px"></div>
              <div style="margin-bottom:8px"><textarea name="Poruka" placeholder="Kratka poruka" rows="5" style="width:100%;padding:10px;border:1px solid #e4e4e4;border-radius:8px"></textarea></div>
              <button class="btn" type="submit">Pošalji</button>
            </form>
          </div>
        </div>
      </div>
    </section>

  </main>

  <footer>
    <div class="container">© <span id="year"></span> MG Luminor — Molersko gipsarski radovi. Sva prava zadržana.</div>
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
    // Simple smooth scroll for anchor links
    document.querySelectorAll('a[href^="#"]').forEach(a=>{
      a.addEventListener('click',e=>{
        e.preventDefault();
        const el = document.querySelector(a.getAttribute('href'));
        if(el) el.scrollIntoView({behavior:'smooth',block:'start'});
      })
    })
  </script>
</body>
</html>
