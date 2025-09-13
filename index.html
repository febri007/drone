<?php
// Desktop: background YouTube landscape
// Mobile: background YouTube Shorts (fullscreen cover, tanpa tombol)
date_default_timezone_set('Asia/Jakarta');
$desktopVideoId = '4fhl9F8DZDU';
$shortsVideoId  = '7yKy4JMvkj8';
?>
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
<title>Febri Nugroho • DJI Air 3S</title>
<style>
  *,*::before,*::after{box-sizing:border-box}
  html,body{height:100%}
  body{margin:0;background:#000;color:#f8fafc;font:15px/1.6 system-ui,-apple-system,"Segoe UI",Roboto,Arial,"Noto Sans";overflow:hidden}

  .hero{position:fixed;inset:0;overflow:hidden}
  .videowrap{position:absolute;inset:0;z-index:0;overflow:hidden}

  /* ===== DESKTOP background (16:9) ===== */
  .yt-desktop{position:absolute;inset:0;display:block}
  .yt-desktop iframe{
    position:absolute; top:50%; left:50%;
    width:100vw; height:56.25vw;          /* 16:9 */
    min-width:177.78vh; min-height:100vh; /* cover */
    transform:translate(-50%,-50%);
    border:0; object-fit:cover; pointer-events:none;
  }

  /* ===== MOBILE background (Shorts 9:16) =====
     Pakai teknik "cover" untuk aspek 9:16:
     - Lebar dasar: 100vw, tinggi = 177.78vw (16/9 * 100)
     - Minimum: penuhi tinggi 100vh dan lebar minimal 56.25vh (9/16 * 100)
  */
  .yt-mobile{
    position:absolute; inset:0;
    z-index:0;
    display:none; /* default: tidak tampil di desktop */
  }
  .yt-mobile iframe{
    position:absolute; top:50%; left:50%;
    width:100vw; height:177.78vw;     /* 9:16 cover basis lebar */
    min-height:100vh; min-width:56.25vh; /* jaga selalu menutup layar */
    transform:translate(-50%,-50%);
    border:0; pointer-events:none; /* jadi background murni */
  }

  /* Tampilkan mode mobile */
  @media(max-width:920px){
    .yt-desktop{display:none}
    .yt-mobile{display:block}
  }

  /* Overlay & teks */
  .overlay{position:absolute;inset:0;z-index:1;background:
      radial-gradient(1200px 480px at 75% 12%,rgba(34,211,238,.18) 0%,transparent 60%),
      linear-gradient(180deg,rgba(0,0,0,.30),rgba(0,0,0,.65))}
  .vignette::after{content:"";position:absolute;inset:0;z-index:2;pointer-events:none;background:radial-gradient(1400px 900px at 50% 120%,rgba(0,0,0,.55) 0%,transparent 60%)}

  .center{position:absolute;inset:0;z-index:3;display:grid;place-items:center;text-align:center;padding:16px}
  .title{margin:0 0 8px;font-weight:800;font-size:clamp(28px,6.5vw,64px);background:linear-gradient(180deg,#e6f9ff 0%,#bfe9ff 60%,#9edcff 100%);-webkit-background-clip:text;background-clip:text;color:transparent;text-shadow:0 10px 30px rgba(0,0,0,.45)}
  .tagline{margin:0;color:#cfe7ff;font-size:clamp(12px,3.6vw,18px);font-weight:500;text-shadow:0 8px 24px rgba(0,0,0,.5)}
  .dash{width:clamp(60px,22vw,160px);height:2px;margin:16px auto;background:linear-gradient(90deg,transparent,#7dd3fc,transparent)}
  .foot{position:absolute;left:50%;transform:translateX(-50%);bottom:10px;z-index:3;padding:6px 10px;border-radius:999px;font-size:12px;color:#cbd5e1;background:rgba(0,0,0,.35);backdrop-filter:blur(6px)}

  /* ===== Box Harga & Layanan ===== */
  .prices,.services{position:fixed;left:0;right:0;z-index:4;display:flex;justify-content:center;pointer-events:none;transition:transform .35s ease,opacity .35s ease}
  .prices .wrap,.services .wrap{position:relative;pointer-events:auto;width:min(1100px,96vw);border-radius:16px;backdrop-filter:blur(10px);padding:12px}
  .prices{bottom:0}
  .prices .wrap{background:rgba(8,12,22,.85);box-shadow:0 18px 60px rgba(0,0,0,.55)}
  .grid{display:grid;gap:10px;grid-template-columns:repeat(3,1fr)}
  @media(max-width:920px){.grid{grid-template-columns:1fr}}

  .card{display:grid;grid-template-columns:auto 1fr auto;align-items:center;gap:10px;padding:12px;border-radius:12px;border:1px solid rgba(148,163,184,.18);background:linear-gradient(180deg,rgba(255,255,255,.06),rgba(255,255,255,.04))}
  .ic{width:42px;height:42px;border-radius:10px;display:grid;place-items:center;background:#0b1222;color:#8be4ff;font-weight:800}
  .name{font-weight:700}
  .spec{color:#cbd5e1;font-size:12px}
  .price{font-weight:800;color:#bbf7d0;white-space:nowrap}

  .close{display:none}
  @media(max-width:920px){
    .close{display:block;position:absolute;top:8px;right:8px;z-index:2;pointer-events:auto;border:1px solid rgba(148,163,184,.25);background:#0c1326;color:#e5e7eb;border-radius:10px;padding:6px 10px;font-size:12px;cursor:pointer}
  }

  .services{bottom:90px}
  .services .wrap{background:rgba(10,16,30,.9);border:1px solid rgba(148,163,184,.22);box-shadow:0 16px 50px rgba(0,0,0,.55)}
  .services .grid{display:grid;gap:10px;grid-template-columns:repeat(3,1fr)}
  @media(max-width:920px){.services{bottom:70px}.services .grid{grid-template-columns:1fr}}

  .svc{display:flex;gap:10px;align-items:center;padding:12px;border-radius:12px;border:1px solid rgba(148,163,184,.18);background:linear-gradient(180deg,rgba(255,255,255,.05),rgba(255,255,255,.03))}
  .svc .icon{width:38px;height:38px;border-radius:10px;display:grid;place-items:center;background:#0b1222;color:#93c5fd;font-weight:800}
  .svc .label{font-weight:700}
  .svc .desc{font-size:12px;color:#cbd5e1;opacity:.95}
  .nego{margin-top:8px;text-align:center;font-weight:800;color:#fef08a}
  .svc a{display:inline-block;margin-top:6px;padding:6px 12px;font-size:12px;font-weight:600;text-decoration:none;color:#fff;background:#0ea5e9;border-radius:8px;box-shadow:0 3px 10px rgba(0,0,0,.4)}

  .hidden{transform:translateY(120%);opacity:0}
  .show{transform:translateY(0);opacity:1}

  .view-btn{display:none;position:fixed;bottom:80px;right:20px;z-index:6;padding:12px 20px;background:#0ea5e9;color:#fff;border:none;border-radius:30px;font-size:14px;font-weight:600;cursor:pointer;box-shadow:0 6px 20px rgba(0,0,0,.4)}
  .svc-btn{position:fixed;bottom:80px;left:20px;z-index:6;padding:12px 16px;border-radius:30px;border:1px solid rgba(148,163,184,.3);background:#0b1222cc;color:#e5f0ff;font-weight:700;cursor:pointer;backdrop-filter:blur(6px);box-shadow:0 8px 24px rgba(0,0,0,.4)}
  @media(max-width:920px){.view-btn{display:block}}
  @media(max-width:920px){.hide-fab{opacity:0;pointer-events:none;transform:translateY(14px)}}
</style>
</head>
<body>
  <main class="hero vignette">
    <!-- ===== Video background ===== -->
    <div class="videowrap">
      <!-- DESKTOP: landscape background -->
      <div class="yt-desktop">
        <iframe
          src="https://www.youtube-nocookie.com/embed/<?= $desktopVideoId ?>?start=30&autoplay=1&mute=1&controls=0&rel=0&playsinline=1&loop=1&playlist=<?= $desktopVideoId ?>&modestbranding=1&vq=hd1080"
          referrerpolicy="origin"
          allow="autoplay; encrypted-media; picture-in-picture"
          allowfullscreen></iframe>
      </div>

      <!-- MOBILE: Shorts background (9:16) -->
<!-- MOBILE: Shorts background (9:16) -->
<div class="yt-mobile">
  <iframe
    src="https://www.youtube-nocookie.com/embed/<?= $shortsVideoId ?>?start=13&autoplay=1&mute=1&playsinline=1&controls=0&loop=1&playlist=<?= $shortsVideoId ?>&rel=0&modestbranding=1"
    referrerpolicy="origin"
    allow="autoplay; encrypted-media; picture-in-picture"
    allowfullscreen></iframe>
</div>


      <div class="overlay"></div>
    </div>

    <!-- Overlay teks -->
    <div class="center">
      <div>
        <h1 class="title">Febri Nugroho</h1>
        <div class="dash"></div>
        <p class="tagline">Shoot on anytime, anywhere.</p>
      </div>
    </div>

    <!-- Footer waktu -->
    <div class="foot"><?= date('D, d M Y · H:i') ?> WIB</div>

    <!-- ===== Box Harga ===== -->
    <section id="prices" class="prices show">
      <div class="wrap">
        <button id="closePrices" class="close">Tutup ✕</button>
        <div class="grid">
          <div class="card">
            <div class="ic">F+M4</div>
            <div>
              <div class="name">DJI Flip & Mini 4 Pro</div>
              <div class="spec">Drone ringan, portabel, vertical shooting, HDR 4K/60, proteksi penuh</div>
            </div>
            <div class="price"></div>
          </div>
          <div class="card">
            <div class="ic">A3</div>
            <div>
              <div class="name">DJI Air 3S <span class="muted">• dual-camera travel</span></div>
              <div class="spec">1″ wide 24 mm + 70 mm medium-tele • hingga 14-stop DR • Free Panorama • 4K/60 HDR</div>
            </div>
            <div class="price">1.2&nbsp;Jt*</div>
          </div>
          <div class="card">
            <div class="ic">M2/3</div>
            <div>
              <div class="name">DJI Mavic 3/4 Pro</div>
              <div class="spec">Seri Mavic Pro, kamera flagship, performa tinggi</div>
            </div>
            <div class="price"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===== Box Layanan Lain ===== -->
    <section id="services" class="services hidden" aria-label="Layanan Lain">
      <div class="wrap">
        <button id="closeServices" class="close">Tutup ✕</button>
        <div class="grid">
          <div class="svc">
            <div class="icon">360</div>
            <div>
              <div class="label">View Lokasi 360</div>
              <div class="desc">Tampilan 360° untuk memahami kontur & lingkungan sekitar lokasi.</div>
            </div>
          </div>
          <div class="svc">
            <div class="icon">MK</div>
            <div>
              <div class="label">Marking Lokasi</div>
              <div class="desc">Penandaan batas, akses & titik penting langsung pada peta kerja.</div>
              <a href="https://febri063.my.id/view360" target="_blank" rel="noopener">View</a>
            </div>
          </div>
          <div class="svc">
            <div class="icon">ON</div>
            <div>
              <div class="label">Online View</div>
              <div class="desc">Pantau hasil survey secara daring, mudah dibagikan ke tim & klien.</div>
              <a href="https://febri063.my.id/sample" target="_blank" rel="noopener">View Sample</a>
            </div>
          </div>
        </div>
        <div class="nego">Harga Negotiable</div>
      </div>
    </section>

    <!-- Tombol -->
    <button id="viewBtn" class="view-btn">View Package</button>
    <button id="svcBtn" class="svc-btn">Layanan Lain</button>
  </main>

<script>
/* Toggle panel Harga / Layanan Lain */
const prices   = document.getElementById('prices');
const services = document.getElementById('services');
const viewBtn  = document.getElementById('viewBtn');
const svcBtn   = document.getElementById('svcBtn');
const closePrices   = document.getElementById('closePrices');
const closeServices = document.getElementById('closeServices');

function isMobile(){ return window.matchMedia('(max-width: 920px)').matches; }
function hideFABs(){ if(isMobile()){ viewBtn.classList.add('hide-fab'); svcBtn.classList.add('hide-fab'); } }
function showFABs(){ if(isMobile()){ viewBtn.classList.remove('hide-fab'); svcBtn.classList.remove('hide-fab'); } }

function showPrices(){
  prices.classList.add('show'); prices.classList.remove('hidden');
  services.classList.add('hidden'); services.classList.remove('show');
  hideFABs();
}
function showServices(){
  services.classList.add('show'); services.classList.remove('hidden');
  prices.classList.add('hidden'); prices.classList.remove('show');
  hideFABs();
}

function applyInitial(){
  if(isMobile()){
    prices.classList.remove('show'); prices.classList.add('hidden');
    showFABs();
  }else{
    prices.classList.add('show'); prices.classList.remove('hidden');
    showFABs();
  }
}
applyInitial();
window.addEventListener('resize', applyInitial);

viewBtn.addEventListener('click', showPrices);
svcBtn.addEventListener('click', ()=>{ services.classList.contains('show') ? showPrices() : showServices(); });
closePrices.addEventListener('click', ()=>{ prices.classList.add('hidden'); prices.classList.remove('show'); showFABs(); });
closeServices.addEventListener('click', ()=>{ services.classList.add('hidden'); services.classList.remove('show'); showFABs(); });
</script>
</body>
</html>
