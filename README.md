# rocnikovy-projekt
<!DOCTYPE html>
<html lang="cs">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Výměna kabelu lampy – Prezentace projektu</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #f59e0b;
      --border: #334155;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .deck-wrapper {
      width: 100%;
      max-width: 960px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      overflow: hidden;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
    }

    .topbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 14px 22px;
      border-bottom: 1px solid var(--border);
      background: rgba(15, 23, 42, 0.5);
      font-size: 0.9rem;
      color: var(--muted);
    }

    .slide {
      display: none;
      padding: 32px;
      min-height: 460px;
      flex-direction: column;
      justify-content: space-between;
      gap: 24px;
    }

    .slide.active {
      display: flex;
    }

    .slide-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 28px;
      align-items: center;
    }

    @media (max-width: 768px) {
      .slide-grid {
        grid-template-columns: 1fr;
      }
      .slide {
        padding: 22px;
        min-height: auto;
      }
    }

    h1 {
      font-size: 2rem;
      line-height: 1.2;
      margin-bottom: 12px;
      color: #fff;
    }

    h2 {
      font-size: 1.5rem;
      line-height: 1.25;
      margin-bottom: 12px;
      color: #fff;
    }

    p, li {
      line-height: 1.6;
      color: #e2e8f0;
    }

    ul {
      padding-left: 20px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .badge {
      display: inline-block;
      background: rgba(245, 158, 11, 0.15);
      color: var(--accent);
      border: 1px solid rgba(245, 158, 11, 0.35);
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 600;
      margin-bottom: 12px;
    }

    .media-box {
      background: #0b1120;
      border: 1px solid var(--border);
      border-radius: 12px;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      max-height: 420px;
    }

    .media-box img,
    .media-box video {
      width: 100%;
      max-height: 420px;
      object-fit: contain;
      display: block;
    }

    .controls {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 16px 22px;
      border-top: 1px solid var(--border);
      background: rgba(15, 23, 42, 0.5);
      gap: 12px;
    }

    button {
      background: var(--accent);
      color: #0f172a;
      border: none;
      padding: 10px 18px;
      border-radius: 10px;
      font-weight: 700;
      cursor: pointer;
      transition: opacity 0.15s ease;
    }

    button:hover:not(:disabled) {
      opacity: 0.9;
    }

    button:disabled {
      opacity: 0.35;
      cursor: not-allowed;
    }

    .counter {
      font-weight: 600;
      color: var(--muted);
    }
  </style>
</head>
<body>
  <div class="deck-wrapper">
    <div class="topbar">
      <span>Projekt: Výměna napájecího kabelu lampy</span>
      <span id="slide-counter" class="counter">1 / 10</span>
    </div>

    <!-- 1. Úvod -->
    <section class="slide active">
      <div>
        <span class="badge">Úvod projektu</span>
        <h1>Výměna napájecího kabelu lampy</h1>
        <p>Praktický postup opravy a výměny kabeláže včetně vypínače a vidlice, zakončený testem funkčnosti a kontrolou výsledku.</p>
      </div>
      <ul>
        <li>Ovládání šipkami na klávesnici (<strong>←</strong> / <strong>→</strong>) nebo tlačítky dole.</li>
        <li>Pro správné načtení médií umístěte soubory fotek a videa do stejné složky jako tento soubor.</li>
      </ul>
    </section>

    <!-- 2. Foto 1 -->
    <section class="slide">
      <div class="slide-grid">
        <div>
          <span class="badge">Krok 1 – Foto 1</span>
          <h2>Poškozený / původní vodič uvnitř lampy</h2>
          <p>Kontrola původního vedení, izolace a stavu žil před samotnou úpravou a opravou.</p>
        </div>
        <div class="media-box">
        <a href="https://photos.google.com/u/0/photo/AF1QipNox-FE9iafgYDShFD3Yyx9AJgWRULRCogdPJb-?hl=cs" target="_blank" rel="noopener noreferrer">
  <img src="7055.jpg" alt="Původní vodič uvnitř lampy" />
</a>

        </div>
      </div>
    </section>

    <!-- 3. Foto 2 -->
    <section class="slide">
      <div class="slide-grid">
        <div>
          <span class="badge">Krok 2 – Foto 2</span>
          <h2>Příprava a spojení vodičů</h2>
          <p>Úprava měděných žil a příprava pro bezpečné zaizolování spoje.</p>
        </div>
        <div class="media-box">
      <a href="https://photos.google.com/u/0/photo/AF1QipO-dlEjP9p2JKmfgCzlzRW92u9ZFsRuvUyQxMfV?hl=cs" target="_blank" rel="noopener noreferrer">

</a>

        </div>
      </div>
    </section>

    <!-- 4. Foto 3 -->
    <section class="slide">
      <div class="slide-grid">
        <div>
          <span class="badge">Krok 3 – Foto 3</span>
          <h2>Izolace jednotlivých žil</h2>
          <p>Oddělení a zaizolování jednotlivých vodičů tak, aby nedošlo ke kontaktu mezi nimi.</p>
        </div>
        <div class="media-box">
          <a href="https://photos.google.com/u/0/photo/AF1QipOR_Pi1YRS1rydw1UKQirZkhKXQCUJ1Uc_BQyw1?hl=cs" target="_blank" rel="noopener noreferrer">

        </div>
      </div>
    </section>

    <!-- 5. Foto 4 -->
    <section class="slide">
      <div class="slide-grid">
        <div>
          <span class="badge">Krok 4 – Foto 4</span>
          <h2>Finální zaizolování svazku</h2>
          <p>Dokončení izolačního ovinutí kabelového spoje a kontrola průchodu.</p>
        </div>
        <div class="media-box">
         <a href="https://photos.google.com/u/0/photo/AF1QipOuw6TZ7-U19xZ8bP-xpORmpO7WikAwoYBZ6ppD?hl=cs" target="_blank" rel="noopener noreferrer">
          <img src="7058.jpg" alt="Finální zaizolování svazku" />
        </div>
      </div>
    </section>

    <!-- 6. Foto 5 -->
    <section class="slide">
      <div class="slide-grid">
        <div>
          <span class="badge">Krok 5 – Foto 5</span>
          <h2>Zapojení kabelu do vypínače</h2>
          <p>Upevnění vodičů pod šroubové svorky a odlehčení tahu v těle šňůrového vypínače.</p>
        </div>
        <div class="media-box">
           <a href="https://photos.google.com/u/0/photo/AF1QipNox-FE9iafgYDShFD3Yyx9AJgWRULRCogdPJb-?hl=cs" target="_blank" rel="noopener noreferrer">
        </div>
      </div>
    </section>

    <!-- 7. Foto 6 -->
    <section class="slide">
      <div class="slide-grid">
        <div>
          <span class="badge">Krok 6 – Foto 6</span>
          <h2>Zapojení síťové vidlice</h2>
          <p>Připojení žil ke kontaktům zástrčky a kontrola mechanického zajištění kabelu.</p>
        </div>
        <div class="media-box">
         <a href="https://photos.google.com/u/0/photo/AF1QipPTGXicEHFET0ycUT80OOzkgp_sHnU8oU51qTZk?hl=cs" target="_blank" rel="noopener noreferrer">
        </div>
      </div>
    </section>

    <!-- 8. Foto 7 -->
    <section class="slide">
      <div class="slide-grid">
        <div>
          <span class="badge">Krok 7 – Foto 7</span>
          <h2>Kompletní síťová vidlice</h2>
          <p>Uzavřená a zkontrolovaná vidlice připravená k zapojení do zásuvky.</p>
        </div>
        <div class="media-box">
          <a href="https://photos.google.com/u/0/photo/AF1QipMSDjAp3BihuBVLDRK7JSDzHwMaFIFUOTARrVbU?hl=cs" target="_blank" rel="noopener noreferrer">
        </div>
      </div>
    </section>

    <!-- 9. Testovací video -->
    <section class="slide">
      <div class="slide-grid">
        <div>
          <span class="badge">Zkouška funkčnosti</span>
          <h2>Testovací video</h2>
          <p>Ověření funkčnosti po výměně kabelu a zapojení.</p>
        </div>
        <div class="media-box">
          <video controls preload="metadata">
            <source src="https://photos.google.com/u/0/photo/AF1QipMYzvVvTB2nxkQ5jxjNpZPvYQGXk-ZMM2sPv5gL?hl=cs"video/mp4" />
            Váš prohlížeč nepodporuje přehrávání videa.
          </video>
        </div>
      </div>
    </section>

    <!-- 10. Poslední fotka -->
    <section class="slide">
      <div class="slide-grid">
        <div>
          <span class="badge">Závěr</span>
          <h2>Finální stav lampy</h2>
          <p>Rozsvícená lampa s vitrážovým stínidlem po dokončení opravy.</p>
        </div>
        <div class="media-box">
         <a href="https://photos.google.com/u/0/photo/AF1QipP4h5RgkzHEmtSTSkJnBvhYgh2ndu4XdHDJuBxY?hl=cs" target="_blank" rel="noopener noreferrer">
        </div>
      </div>
    </section>

    <div class="controls">
      <button id="prev-btn" type="button">← Předchozí</button>
      <span id="status-text" class="counter">Snimek 1 z 10</span>
      <button id="next-btn" type="button">Další →</button>
    </div>
  </div>

  <script>
    const slides = Array.from(document.querySelectorAll(".slide"));
    const prevBtn = document.getElementById("prev-btn");
    const nextBtn = document.getElementById("next-btn");
    const counterEl = document.getElementById("slide-counter");
    const statusEl = document.getElementById("status-text");

    let currentIndex = 0;

    function pauseAllVideos() {
      document.querySelectorAll("video").forEach((vid) => vid.pause());
    }

    function updateSlides() {
      pauseAllVideos();
      slides.forEach((slide, idx) => {
        slide.classList.toggle("active", idx === currentIndex);
      });
      const total = slides.length;
      counterEl.textContent = `${currentIndex + 1} / ${total}`;
      statusEl.textContent = `Snímek ${currentIndex + 1} z ${total}`;
      prevBtn.disabled = currentIndex === 0;
      nextBtn.disabled = currentIndex === total - 1;
    }

    prevBtn.addEventListener("click", () => {
      if (currentIndex > 0) {
        currentIndex--;
        updateSlides();
      }
    });

    nextBtn.addEventListener("click", () => {
      if (currentIndex < slides.length - 1) {
        currentIndex++;
        updateSlides();
      }
    });

    document.addEventListener("keydown", (e) => {
      if (e.key === "ArrowRight" && currentIndex < slides.length - 1) {
        currentIndex++;
        updateSlides();
      } else if (e.key === "ArrowLeft" && currentIndex > 0) {
        currentIndex--;
        updateSlides();
      }
    });

    updateSlides();
  </script>
</body>
</html>
