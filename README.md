# Memphi-s<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Memphi's — Bistrot</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Rye&family=Bitter:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500&family=Oswald:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#1b130c;
    --bg-elev:#241a10;
    --bg-elev-2:#2c2014;
    --ink:#f1e3c8;
    --ink-dim:#c7b699;
    --ink-faint:#8c7a5e;
    --rust:#b1481f;
    --rust-light:#d4732f;
    --brass:#c89a44;
    --brass-light:#e6c179;
    --oxblood:#671c1c;
    --denim:#3c4b54;
    --maxw:1320px;
  }

  *{box-sizing:border-box;margin:0;padding:0;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--bg);
    color:var(--ink);
    font-family:'Bitter',serif;
    font-size:17px;
    line-height:1.65;
    -webkit-font-smoothing:antialiased;
    overflow-x:hidden;
    position:relative;
  }
  /* film grain overlay */
  body::before{
    content:"";
    position:fixed;inset:0;
    pointer-events:none;
    z-index:300;
    opacity:0.05;
    mix-blend-mode:overlay;
    background-image:url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='2' stitchTiles='stitch'/></filter><rect width='100%25' height='100%25' filter='url(%23n)'/></svg>");
  }
  img{display:block;max-width:100%;}
  a{color:inherit;text-decoration:none;}
  ::selection{background:var(--rust);color:var(--ink);}

  /* ---------- utility / scene labels ---------- */
  .scene{
    font-family:'Oswald',sans-serif;
    font-size:12px;
    letter-spacing:0.24em;
    text-transform:uppercase;
    color:var(--brass-light);
    display:flex;align-items:center;gap:14px;
  }
  .scene .num{color:var(--rust-light);}
  .scene::after{
    content:"";flex:1;max-width:90px;height:1px;
    background:repeating-linear-gradient(90deg, var(--brass) 0 6px, transparent 6px 11px);
    opacity:.55;
  }
  h1,h2,h3{
    font-family:'Rye',serif;
    font-weight:400;
    line-height:1.05;
    letter-spacing:0.01em;
  }
  .tagline{
    font-family:'Bitter',serif;
    font-style:italic;
    font-weight:500;
  }

  /* ---------- layout helpers ---------- */
  .wrap{max-width:var(--maxw);margin:0 auto;padding:0 56px;}
  section{position:relative;}
  .panel{background:var(--bg-elev);}

  /* ---------- star badge motif ---------- */
  .star{fill:var(--brass);flex-shrink:0;}
  .rope-divider{
    display:flex;align-items:center;justify-content:center;gap:18px;
    padding:50px 0;
  }
  .rope-divider .line{
    height:0;width:130px;
    border-top:2px dashed var(--rust);
    opacity:.5;
  }

  /* ---------- placeholder image treatment (western/sepia) ---------- */
  .ph{position:relative;overflow:hidden;background:var(--bg-elev-2);}
  .ph img{
    width:100%;height:100%;object-fit:cover;
    filter:sepia(0.45) saturate(1.35) contrast(1.22) brightness(0.56) hue-rotate(-6deg);
    transform:scale(1.01);
    transition:transform 1.4s cubic-bezier(.2,.7,.2,1);
  }
  .ph:hover img{transform:scale(1.06);}
  .ph .ph-tint{
    position:absolute;inset:0;
    background:linear-gradient(180deg, rgba(20,13,7,0) 40%, rgba(20,13,7,0.6) 100%);
    pointer-events:none;
  }
  .ph .tack{
    position:absolute;top:14px;left:14px;z-index:2;
    width:20px;height:20px;
  }
  figcaption{
    font-family:'Oswald',sans-serif;
    font-size:11.5px;
    letter-spacing:0.14em;
    text-transform:uppercase;
    color:var(--ink-faint);
    margin-top:14px;
  }

  /* ================= NAV ================= */
  header{
    position:fixed;top:0;left:0;right:0;z-index:100;
    padding:28px 56px;
    display:flex;align-items:center;justify-content:space-between;
    transition:background .5s ease, padding .4s ease, border-color .5s ease;
    border-bottom:1px solid transparent;
  }
  header.scrolled{
    background:rgba(27,19,12,0.9);
    backdrop-filter:blur(10px);
    padding:16px 56px;
    border-bottom:1px solid rgba(200,154,68,0.25);
  }
  .logo{
    display:flex;align-items:center;gap:10px;
    font-family:'Rye',serif;
    font-size:22px;
    color:var(--ink);
  }
  .logo .star{width:18px;height:18px;}
  nav.primary-nav{display:flex;align-items:center;gap:42px;}
  nav.primary-nav a{
    font-family:'Oswald',sans-serif;
    font-size:12.5px;
    letter-spacing:0.16em;
    text-transform:uppercase;
    color:var(--ink-dim);
    position:relative;
    padding-bottom:4px;
  }
  nav.primary-nav a::after{
    content:"";position:absolute;left:0;bottom:0;width:0;height:1px;background:var(--rust-light);
    transition:width .35s ease;
  }
  nav.primary-nav a:hover{color:var(--ink);}
  nav.primary-nav a:hover::after{width:100%;}
  .nav-cta{
    font-family:'Oswald',sans-serif;
    font-size:12px;letter-spacing:0.14em;text-transform:uppercase;
    border:1px solid var(--rust-light);
    color:var(--brass-light) !important;
    padding:11px 22px;
    transition:background .3s ease, color .3s ease;
  }
  .nav-cta:hover{background:var(--rust);color:var(--ink) !important;}
  .nav-cta::after{display:none;}
  .burger{display:none;background:none;border:0;cursor:pointer;}
  .burger span{display:block;width:24px;height:2px;background:var(--ink);margin:6px 0;}

  /* ================= HERO (cinemascope) ================= */
  .hero{
    height:100svh;min-height:640px;
    display:flex;align-items:center;justify-content:center;
    position:relative;
    background:#000;
  }
  .hero .ph{position:absolute;inset:0;z-index:0;}
  .hero .ph .ph-tint{
    background:
      radial-gradient(ellipse 75% 55% at 50% 38%, rgba(177,72,31,0.14), transparent 62%),
      linear-gradient(0deg, rgba(10,7,4,0.92) 4%, rgba(10,7,4,0.3) 45%, rgba(10,7,4,0.55) 100%);
  }
  .letterbox{
    position:absolute;left:0;right:0;height:clamp(24px,5vh,52px);
    background:#000;z-index:3;
    display:flex;align-items:center;justify-content:space-between;
    padding:0 30px;
    font-family:'Oswald',sans-serif;
    font-size:10.5px;letter-spacing:0.18em;text-transform:uppercase;
    color:var(--ink-faint);
  }
  .letterbox.top{top:0;}
  .letterbox.bottom{bottom:0;}

  .hero-content{
    position:relative;z-index:2;
    padding:0 56px;
    max-width:var(--maxw);
    margin:0 auto;
    width:100%;
    text-align:center;
    display:flex;flex-direction:column;align-items:center;
  }
  .hero-content .scene{margin-bottom:26px;}
  .hero-content .scene::after{display:none;}
  .hero h1{
    font-size:clamp(70px, 13vw, 178px);
    color:var(--ink);
    text-transform:uppercase;
    text-shadow:0 6px 30px rgba(0,0,0,0.5);
  }
  .hero-sub{
    font-size:clamp(18px,2vw,24px);
    color:var(--brass-light);
    max-width:600px;
    margin:22px auto 26px;
  }
  .hero-desc{
    color:var(--ink-dim);
    max-width:480px;
    font-size:16px;
    margin:0 auto 40px;
  }
  .hero-actions{display:flex;align-items:center;justify-content:center;gap:32px;flex-wrap:wrap;}
  .btn-rust{
    font-family:'Oswald',sans-serif;
    font-size:13px;letter-spacing:0.14em;text-transform:uppercase;
    background:var(--rust);color:var(--ink);
    padding:18px 38px;
    border:1px solid var(--rust-light);
    box-shadow:inset 0 0 0 3px rgba(20,13,7,0.18);
    transition:background .3s ease,transform .3s ease;
    display:inline-block;
  }
  .btn-rust:hover{background:var(--rust-light);transform:translateY(-2px);}
  .link-arrow{
    font-family:'Oswald',sans-serif;
    font-size:12.5px;letter-spacing:0.14em;text-transform:uppercase;
    color:var(--ink-dim);
    border-bottom:1px solid rgba(200,154,68,0.35);
    padding-bottom:4px;
    transition:color .3s ease,border-color .3s ease;
  }
  .link-arrow:hover{color:var(--brass-light);border-color:var(--brass);}

  /* ================= LE SALOON (intro) ================= */
  .saloon{padding:170px 0;}
  .saloon .wrap{
    display:grid;
    grid-template-columns:0.95fr 1.05fr;
    gap:90px;
    align-items:center;
  }
  .saloon-text h2{
    font-size:clamp(32px,3.6vw,48px);
    margin:18px 0 32px;
    max-width:10em;
  }
  .saloon-text p{
    color:var(--ink-dim);
    font-size:18px;
    max-width:46ch;
  }
  .saloon-text p::first-letter{
    font-family:'Rye',serif;
    font-size:58px;
    float:left;
    line-height:0.75;
    padding:6px 12px 0 0;
    color:var(--rust-light);
  }
  .saloon-figures{display:flex;gap:26px;margin-top:46px;}
  .saloon-figure{font-family:'Oswald',sans-serif;}
  .saloon-figure .num{
    font-family:'Rye',serif;font-size:28px;color:var(--brass-light);display:block;
  }
  .saloon-figure .lbl{
    font-size:10.5px;letter-spacing:0.12em;text-transform:uppercase;color:var(--ink-faint);
  }
  .saloon-img-wrap{position:relative;}
  .saloon-img{
    position:relative;
    aspect-ratio:4/5;
    clip-path:polygon(0 0,100% 0,100% 96%,92% 100%,0 100%);
  }
  .saloon-tag{
    position:absolute;right:-26px;top:34px;
    background:var(--bg);
    border:1px solid rgba(200,154,68,0.3);
    padding:18px 22px;
    max-width:200px;
    z-index:2;
    transform:rotate(2deg);
  }
  .saloon-tag p{font-family:'Bitter',serif;font-style:italic;font-size:14.5px;color:var(--ink-dim);}

  /* ================= MENU (filmstrip grid) ================= */
  .menu{padding:60px 0 180px;}
  .menu-head{
    display:flex;justify-content:space-between;align-items:flex-end;
    gap:40px;margin-bottom:90px;flex-wrap:wrap;
  }
  .menu-head h2{font-size:clamp(34px,4.2vw,56px);margin-top:18px;max-width:11em;}
  .menu-head .menu-intro{
    max-width:32ch;color:var(--ink-dim);font-size:16px;
    padding-bottom:8px;
  }

  .menu-grid{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    column-gap:36px;
    row-gap:64px;
  }
  .dish{position:relative;}
  .dish:nth-child(even){transform:translateY(40px);}
  .dish .ph{aspect-ratio:1/1;}
  .dish-name-row{
    display:flex;align-items:center;gap:10px;margin:24px 0 8px;
  }
  .dish-name-row .star{width:13px;height:13px;}
  .dish h3{
    font-size:clamp(19px,1.6vw,23px);
    font-weight:400;
  }
  .dish p.desc{color:var(--ink-dim);font-size:15px;max-width:36ch;}
  .dish .price{
    font-family:'Oswald',sans-serif;color:var(--rust-light);font-size:14px;letter-spacing:0.06em;
    margin-top:12px;display:inline-block;
  }

  /* ================= RESERVATION BANNER ================= */
  .reserve-banner{
    height:64vh;min-height:460px;
    display:flex;align-items:center;justify-content:center;
    text-align:center;
  }
  .reserve-banner .ph{position:absolute;inset:0;}
  .reserve-banner .ph .ph-tint{
    background:linear-gradient(180deg, rgba(15,10,6,0.72), rgba(15,10,6,0.8));
  }
  .reserve-inner{position:relative;z-index:2;padding:0 28px;}
  .reserve-inner h2{
    font-size:clamp(32px,5vw,64px);
    color:var(--ink);
    max-width:14em;margin:0 auto 18px;
  }
  .reserve-inner .hero-sub{margin:0 auto 36px;}
  .reserve-inner .btn-rust{padding:19px 46px;}

  /* ================= FOOTER ================= */
  footer{
    background:var(--bg);
    padding:120px 0 0;
    border-top:1px solid rgba(200,154,68,0.25);
  }
  .footer-grid{
    display:grid;
    grid-template-columns:1.3fr 1fr 1fr 1fr;
    gap:60px;
    padding-bottom:90px;
  }
  .footer-brand .logo{margin-bottom:22px;}
  .footer-brand p{color:var(--ink-faint);font-size:14.5px;max-width:30ch;}
  .footer-col h4{
    font-family:'Oswald',sans-serif;
    font-size:11.5px;letter-spacing:0.18em;text-transform:uppercase;
    color:var(--brass-light);margin-bottom:22px;
  }
  .addr{margin-bottom:24px;}
  .addr .city{
    font-family:'Rye',serif;font-size:17px;color:var(--ink);display:block;margin-bottom:5px;
  }
  .addr span{color:var(--ink-faint);font-size:14.5px;line-height:1.55;}
  .hours-row{
    display:flex;justify-content:space-between;gap:14px;
    padding:11px 0;
    border-bottom:1px solid rgba(255,255,255,0.06);
    font-size:14.5px;
  }
  .hours-row:last-child{border-bottom:none;}
  .hours-row .d{color:var(--ink-dim);}
  .hours-row .t{color:var(--ink-faint);font-family:'Oswald',sans-serif;font-size:13px;letter-spacing:0.03em;}
  .hours-row.closed .t{color:var(--oxblood);}
  .contact-line{display:block;color:var(--ink-faint);font-size:14.5px;margin-bottom:14px;}
  .contact-line:hover{color:var(--brass-light);}

  .footer-bottom{
    border-top:1px solid rgba(200,154,68,0.25);
    padding:28px 0;
    display:flex;justify-content:space-between;align-items:center;
    font-family:'Oswald',sans-serif;
    font-size:11.5px;letter-spacing:0.08em;
    color:var(--ink-faint);
    flex-wrap:wrap;gap:10px;
  }

  /* ================= reveal on scroll ================= */
  .reveal{opacity:0;transform:translateY(28px);transition:opacity .9s ease, transform .9s ease;}
  .reveal.in{opacity:1;transform:translateY(0);}

  @media (prefers-reduced-motion: reduce){
    *{animation:none !important;transition:none !important;}
    html{scroll-behavior:auto;}
  }

  /* ================= RESPONSIVE ================= */
  @media (max-width:1080px){
    .wrap{padding:0 32px;}
    header{padding:24px 32px;}
    header.scrolled{padding:16px 32px;}
    .saloon .wrap{grid-template-columns:1fr;gap:60px;}
    .saloon-img-wrap{order:-1;max-width:420px;}
    .saloon-tag{display:none;}
    .menu-grid{grid-template-columns:repeat(2,1fr);}
    .dish:nth-child(even){transform:none;}
    .dish:nth-child(3n+2){transform:translateY(30px);}
    .footer-grid{grid-template-columns:1fr 1fr;row-gap:50px;}
    nav.primary-nav{display:none;}
    .burger{display:block;}
  }
  @media (max-width:760px){
    .hero-content{padding:0 24px;}
    .wrap{padding:0 24px;}
    .menu-grid{display:flex;flex-direction:column;gap:54px;}
    .dish:nth-child(3n+2){transform:none;}
    .menu-head{margin-bottom:54px;}
    .footer-grid{grid-template-columns:1fr;gap:46px;}
    .footer-bottom{flex-direction:column;align-items:flex-start;}
    .letterbox{padding:0 16px;font-size:9px;}
  }

  /* ================= mobile menu overlay ================= */
  .mnav{
    position:fixed;inset:0;background:rgba(15,10,6,0.98);
    z-index:200;
    display:flex;flex-direction:column;align-items:center;justify-content:center;gap:34px;
    opacity:0;pointer-events:none;transition:opacity .4s ease;
  }
  .mnav.open{opacity:1;pointer-events:auto;}
  .mnav a{
    font-family:'Rye',serif;font-size:28px;color:var(--ink);
  }
  .mnav .close{
    position:absolute;top:30px;right:32px;
    font-family:'Oswald',sans-serif;font-size:13px;letter-spacing:0.14em;text-transform:uppercase;
    background:none;border:0;color:var(--ink-dim);cursor:pointer;
  }
</style>
</head>
<body>

<!-- reusable star icon defs -->
<svg width="0" height="0" style="position:absolute">
  <symbol id="starShape" viewBox="0 0 40 40">
    <path d="M20 2 L24.7 14.5 38 14.9 27.3 23 31.2 36 20 28.3 8.8 36 12.7 23 2 14.9 15.3 14.5Z"/>
  </symbol>
</svg>

<!-- ============ HEADER ============ -->
<header id="siteHeader">
  <a href="#" class="logo">
    <svg class="star" viewBox="0 0 40 40"><use href="#starShape"></use></svg>
    MEMPHI'S
  </a>
  <nav class="primary-nav">
    <a href="#saloon">Le Saloon</a>
    <a href="#carte">La Carte</a>
    <a href="#reserver">Réservation</a>
    <a href="#contact">Contact</a>
    <a href="#reserver" class="nav-cta">Réserver</a>
  </nav>
  <button class="burger" id="burgerBtn" aria-label="Ouvrir le menu">
    <span></span><span></span><span></span>
  </button>
</header>

<div class="mnav" id="mnav">
  <button class="close" id="mnavClose">Fermer ✕</button>
  <a href="#saloon">Le Saloon</a>
  <a href="#carte">La Carte</a>
  <a href="#reserver">Réservation</a>
  <a href="#contact">Contact</a>
</div>

<!-- ============ HERO ============ -->
<section class="hero">
  <figure class="ph">
    <img src="https://picsum.photos/seed/memphis-saloon-hero/1920/1280" alt="Façade d'un bistrot façon saloon au crépuscule, ambiance western">
    <div class="ph-tint"></div>
  </figure>
  <div class="letterbox top">
    <span>MEMPHI'S — UNE LÉGENDE DU SUD</span>
    <span>35MM · SCÈNE I</span>
  </div>
  <div class="hero-content">
    <p class="scene"><span class="num">SCÈNE I</span> — Bienvenue au saloon</p>
    <h1>Memphi's</h1>
    <p class="hero-sub tagline">Un bistrot où le Sud rencontre la braise.</p>
    <p class="hero-desc">Viandes fumées, sauces maison et musique basse — Memphi's sert une cuisine généreuse dans un décor de western crépusculaire, entre cuir, fumée et lumière dorée.</p>
    <div class="hero-actions">
      <a href="#reserver" class="btn-rust">Réserver une table</a>
      <a href="#carte" class="link-arrow">Voir la carte</a>
    </div>
  </div>
  <div class="letterbox bottom">
    <span>EST. 2019</span>
    <span>PARIS · LYON</span>
  </div>
</section>

<!-- ============ LE SALOON ============ -->
<section class="saloon panel" id="saloon">
  <div class="wrap">
    <div class="saloon-text reveal">
      <p class="scene"><span class="num">SCÈNE II</span> — Le Saloon</p>
      <h2>Une salle qui sent le cuir et le feu de bois</h2>
      <p>Memphi's est né d'une envie simple : retrouver le goût franc des barbecues du Sud, sans quitter Paris. Banquettes en cuir patiné, bois brut et lumière tamisée composent un décor qui tient autant du saloon que du diner — un lieu pensé pour traîner à table, verre de bourbon à la main.</p>
      <div class="saloon-figures">
        <div class="saloon-figure">
          <span class="num">2019</span>
          <span class="lbl">Ouverture</span>
        </div>
        <div class="saloon-figure">
          <span class="num">14H</span>
          <span class="lbl">Fumaison lente</span>
        </div>
        <div class="saloon-figure">
          <span class="num">02</span>
          <span class="lbl">Adresses</span>
        </div>
      </div>
    </div>
    <div class="saloon-img-wrap reveal">
      <figure class="ph saloon-img">
        <img src="https://picsum.photos/seed/memphis-salle-cuir/900/1125" alt="Salle de bistrot Memphi's, banquettes en cuir et lumière tamisée">
        <div class="ph-tint"></div>
      </figure>
      <div class="saloon-tag">
        <p>« On y mange comme au bord d'une route du Tennessee. »</p>
      </div>
    </div>
  </div>
</section>

<!-- ============ MENU ============ -->
<section class="menu" id="carte">
  <div class="wrap">
    <div class="menu-head reveal">
      <div>
        <p class="scene"><span class="num">SCÈNE III</span> — La Carte</p>
        <h2>Six plats, une légende du Sud</h2>
      </div>
      <p class="menu-intro">Fumés lentement, mijotés longtemps — la carte de Memphi's ne fait pas dans la demi-mesure.</p>
    </div>

    <div class="menu-grid">
      <article class="dish reveal">
        <figure class="ph">
          <svg class="star tack" viewBox="0 0 40 40"><use href="#starShape"></use></svg>
          <img src="https://loremflickr.com/700/700/ribs,bbq,smoked" alt="Ribs fumées au bourbon">
          <div class="ph-tint"></div>
        </figure>
        <div class="dish-name-row">
          <svg class="star" viewBox="0 0 40 40"><use href="#starShape"></use></svg>
          <h3>Ribs Fumées au Bourbon</h3>
        </div>
        <p class="desc">Travers de porc fumés douze heures, glaçage bourbon et mélasse.</p>
        <span class="price">22 €</span>
      </article>

      <article class="dish reveal">
        <figure class="ph">
          <svg class="star tack" viewBox="0 0 40 40"><use href="#starShape"></use></svg>
          <img src="https://loremflickr.com/700/700/burger,cheeseburger" alt="Burger Memphi's au cheddar fumé">
          <div class="ph-tint"></div>
        </figure>
        <div class="dish-name-row">
          <svg class="star" viewBox="0 0 40 40"><use href="#starShape"></use></svg>
          <h3>Burger Memphi's</h3>
        </div>
        <p class="desc">Bœuf maturé, cheddar fumé, oignons caramélisés, pain brioché maison.</p>
        <span class="price">19 €</span>
      </article>

      <article class="dish reveal">
        <figure class="ph">
          <svg class="star tack" viewBox="0 0 40 40"><use href="#starShape"></use></svg>
          <img src="https://loremflickr.com/700/700/friedchicken,chicken" alt="Poulet frit du Sud sauce piquante au miel">
          <div class="ph-tint"></div>
        </figure>
        <div class="dish-name-row">
          <svg class="star" viewBox="0 0 40 40"><use href="#starShape"></use></svg>
          <h3>Poulet Frit du Sud</h3>
        </div>
        <p class="desc">Croustillant à l'ancienne, sauce piquante au miel, pickles maison.</p>
        <span class="price">18 €</span>
      </article>

      <article class="dish reveal">
        <figure class="ph">
          <svg class="star tack" viewBox="0 0 40 40"><use href="#starShape"></use></svg>
          <img src="https://loremflickr.com/700/700/chili,beef,stew" alt="Chili con carne mijoté">
          <div class="ph-tint"></div>
        </figure>
        <div class="dish-name-row">
          <svg class="star" viewBox="0 0 40 40"><use href="#starShape"></use></svg>
          <h3>Chili Con Carne</h3>
        </div>
        <p class="desc">Bœuf mijoté huit heures, fèves rouges, piments doux du jardin.</p>
        <span class="price">17 €</span>
      </article>

      <article class="dish reveal">
        <figure class="ph">
          <svg class="star tack" viewBox="0 0 40 40"><use href="#starShape"></use></svg>
          <img src="https://loremflickr.com/700/700/macandcheese,cheese,pasta" alt="Mac and cheese fumé au cheddar vieilli">
          <div class="ph-tint"></div>
        </figure>
        <div class="dish-name-row">
          <svg class="star" viewBox="0 0 40 40"><use href="#starShape"></use></svg>
          <h3>Mac &amp; Cheese Fumé</h3>
        </div>
        <p class="desc">Macaronis, cheddar vieilli, chapelure grillée au beurre noisette.</p>
        <span class="price">14 €</span>
      </article>

      <article class="dish reveal">
        <figure class="ph">
          <svg class="star tack" viewBox="0 0 40 40"><use href="#starShape"></use></svg>
          <img src="https://loremflickr.com/700/700/pecanpie,pie,dessert" alt="Tarte aux pécanes et caramel bourbon">
          <div class="ph-tint"></div>
        </figure>
        <div class="dish-name-row">
          <svg class="star" viewBox="0 0 40 40"><use href="#starShape"></use></svg>
          <h3>Tarte aux Pécanes</h3>
        </div>
        <p class="desc">Pécanes torréfiées, caramel au bourbon, chantilly légère.</p>
        <span class="price">10 €</span>
      </article>
    </div>
  </div>
</section>

<!-- ============ RESERVATION BANNER ============ -->
<section class="reserve-banner" id="reserver">
  <figure class="ph">
    <img src="https://picsum.photos/seed/memphis-table-soir/1920/1100" alt="Table dressée chez Memphi's à la tombée de la nuit">
    <div class="ph-tint"></div>
  </figure>
  <div class="reserve-inner reveal">
    <p class="scene" style="justify-content:center;"><span class="num">SCÈNE IV</span> — La Réservation</p>
    <h2 style="margin-top:18px;">Une table vous attend au saloon</h2>
    <p class="hero-sub tagline">Service au coin du bar, jusqu'à tard.</p>
    <a href="#contact" class="btn-rust">Réserver maintenant</a>
  </div>
</section>

<!-- ============ FOOTER ============ -->
<footer id="contact">
  <div class="wrap">
    <div class="footer-grid">
      <div class="footer-brand">
        <a href="#" class="logo">
          <svg class="star" viewBox="0 0 40 40"><use href="#starShape"></use></svg>
          MEMPHI'S
        </a>
        <p>Bistrot fumé et généreux, esprit western. Paris &amp; Lyon, depuis 2019.</p>
      </div>

      <div class="footer-col">
        <h4>Adresses</h4>
        <div class="addr">
          <span class="city">Paris</span>
          <span>18 Rue de Charonne<br>75011 Paris</span>
        </div>
        <div class="addr">
          <span class="city">Lyon</span>
          <span>6 Rue Mercière<br>69002 Lyon</span>
        </div>
      </div>

      <div class="footer-col">
        <h4>Horaires</h4>
        <div class="hours-row"><span class="d">Mardi – Jeudi</span><span class="t">18h00 – 23h30</span></div>
        <div class="hours-row"><span class="d">Vendredi – Samedi</span><span class="t">18h00 – 00h30</span></div>
        <div class="hours-row"><span class="d">Dimanche</span><span class="t">12h00 – 15h00</span></div>
        <div class="hours-row closed"><span class="d">Lundi</span><span class="t">Fermé</span></div>
      </div>

      <div class="footer-col">
        <h4>Contact</h4>
        <a href="tel:+33143000000" class="contact-line">+33 1 43 00 00 00</a>
        <a href="mailto:howdy@memphis-bistrot.fr" class="contact-line">howdy@memphis-bistrot.fr</a>
        <a href="#" class="contact-line">Instagram — @memphis.bistrot</a>
      </div>
    </div>

    <div class="footer-bottom">
      <span>© 2026 Memphi's. Tous droits réservés.</span>
      <span>Maquette de présentation — images placeholder</span>
    </div>
  </div>
</footer>

<script>
  const header = document.getElementById('siteHeader');
  window.addEventListener('scroll', () => {
    header.classList.toggle('scrolled', window.scrollY > 40);
  }, {passive:true});

  const burger = document.getElementById('burgerBtn');
  const mnav = document.getElementById('mnav');
  const mnavClose = document.getElementById('mnavClose');
  burger.addEventListener('click', () => mnav.classList.add('open'));
  mnavClose.addEventListener('click', () => mnav.classList.remove('open'));
  mnav.querySelectorAll('a').forEach(a => a.addEventListener('click', () => mnav.classList.remove('open')));

  const reveals = document.querySelectorAll('.reveal');
  if ('IntersectionObserver' in window) {
    const io = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('in');
          io.unobserve(entry.target);
        }
      });
    }, {threshold:0.15});
    reveals.forEach(el => io.observe(el));
  } else {
    reveals.forEach(el => el.classList.add('in'));
  }
</script>

</body>
</html>
