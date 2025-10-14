# optimizermax-site
<!-- ===== OPTIMIZERMAX – STARTSEITE ===== -->
<section style="--bg:#0b1526;--fg:#eaf1ff;--acc:#ffd166;--mut:#a9b6d3; font-family:system-ui,-apple-system,Segoe UI,Roboto,Inter,Arial; background:var(--bg); color:var(--fg); line-height:1.45;">
  <div style="max-width:1120px;margin:0 auto;padding:48px 20px;">
    <!-- HEADER -->
    <header style="display:flex;align-items:center;justify-content:space-between;gap:16px;margin-bottom:24px;">
      <div style="font-weight:800;letter-spacing:.5px;">OPTIMIZERMAX</div>
      <nav style="display:flex;gap:18px;font-size:14px;">
        <a href="/#blog" style="color:var(--fg);text-decoration:none;">Blog</a>
        <a href="/ebook" style="color:var(--fg);text-decoration:none;">E-Book</a>
        <a href="/about" style="color:var(--fg);text-decoration:none;">Über</a>
        <a href="/kontakt" style="color:var(--fg);text-decoration:none;">Kontakt</a>
        <a href="/ebook" style="background:var(--acc);color:#111;padding:8px 12px;border-radius:8px;text-decoration:none;font-weight:700;">Kostenloses E-Book</a>
      </nav>
    </header>

    <!-- HERO -->
    <div style="display:grid;grid-template-columns:1.2fr .8fr;gap:28px;align-items:center;">
      <div>
        <h1 style="font-size: clamp(28px,3.8vw,46px);line-height:1.1;margin:0 0 10px;">
          Weniger Stress. Mehr Energie. <span style="color:var(--acc)">Besser schlafen.</span>
        </h1>
        <p style="color:var(--mut);max-width:62ch;margin:0 0 18px;">
          Wissenschaftlich fundierte, humorvolle Praxis-Tipps für Unternehmer, Eltern & Macher,
          die trotz Familie, Terminen und Druck <strong>klarer schlafen</strong>, <strong>gesünder leben</strong>
          und <strong>fokussierter trainieren</strong> wollen.
        </p>
        <div style="display:flex;gap:12px;flex-wrap:wrap;">
          <a href="/ebook" style="background:var(--acc);color:#111;padding:12px 18px;border-radius:10px;text-decoration:none;font-weight:800;">👉 kostenloses E-Book „Schlaf dich stark“</a>
          <a href="#blog" style="border:1px solid #2a3858;color:var(--fg);padding:12px 18px;border-radius:10px;text-decoration:none;">Neueste Artikel</a>
        </div>
      </div>
      <aside style="background:#0f1d37;border:1px solid #223257;border-radius:14px;padding:18px;">
        <h3 style="margin:0 0 8px;">Was dich hier erwartet</h3>
        <ul style="margin:0;padding-left:18px;color:var(--mut);">
          <li>Schlaf & Regeneration – klar erklärt, sofort anwendbar</li>
          <li>Bewegung & Natur als „Medizin“ im Alltag</li>
          <li>Routinen & Disziplin ohne Selbstoptimierungs-Stress</li>
          <li>Challenges (7/14/30 Tage) mit messbarem Fortschritt</li>
        </ul>
      </aside>
    </div>

    <!-- BLOG TEASER -->
    <section id="blog" style="margin-top:42px;">
      <h2 style="font-size: clamp(22px,3vw,32px);margin:0 0 14px;">Aktuell im Blog</h2>
      <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:16px;">
        <!-- Artikelkarte 1 -->
        <a href="/blog/kaffee-macht-muede" style="text-decoration:none;color:var(--fg);background:#0f1d37;border:1px solid #223257;border-radius:14px;padding:16px;display:block;">
          <div style="font-weight:700;margin-bottom:6px;">Warum Kaffee dich müde macht (und was wirklich wach hält)</div>
          <p style="color:var(--mut);margin:0;">Adenosin, Timing, Dosis – & ein smarter Plan, der dir Energie <em>langfristig</em> zurückgibt.</p>
        </a>
        <!-- Artikelkarte 2 -->
        <a href="/blog/eltern-schlaf" style="text-decoration:none;color:var(--fg);background:#0f1d37;border:1px solid #223257;border-radius:14px;padding:16px;display:block;">
          <div style="font-weight:700;margin-bottom:6px;">Schlaf trotz Kinder & Deadline: 7 Hacks, die wirklich helfen</div>
          <p style="color:var(--mut);margin:0;">Kurz, pragmatisch, elterngetestet. Mehr Tiefschlaf trotz vollem Kopf.</p>
        </a>
        <!-- Artikelkarte 3 -->
        <a href="/blog/bewegung-ist-medizin" style="text-decoration:none;color:var(--fg);background:#0f1d37;border:1px solid #223257;border-radius:14px;padding:16px;display:block;">
          <div style="font-weight:700;margin-bottom:6px;">Bewegung ist Medizin – so „dosierst“ du sie im Alltag</div>
          <p style="color:var(--mut);margin:0;">10-Minuten-Rezepte: Cardio, Kraft, Natur – für mehr Fokus & Laune.</p>
        </a>
      </div>
    </section>

    <!-- LEADMAGNET -->
    <section style="margin-top:46px;background:#0f1d37;border:1px solid #223257;border-radius:14px;padding:18px;">
      <h2 style="margin:0 0 6px;">Hol dir das kostenlose E-Book: „Schlaf dich stark“</h2>
      <p style="color:var(--mut);margin:0 0 12px;">7 wissenschaftlich fundierte Strategien für mehr Energie & Fokus – speziell für Eltern, Unternehmer & High Performer.</p>
      <!-- Ersetze action mit deinem E-Mail-Tool (GoDaddy Form, Mailchimp/ConvertKit) -->
      <form action="/api/subscribe" method="post" style="display:grid;grid-template-columns:1fr 1fr auto;gap:10px;">
        <input name="name" placeholder="Dein Name" required style="padding:12px;border-radius:10px;border:1px solid #2a3858;background:#0b1526;color:var(--fg)">
        <input name="email" type="email" placeholder="Deine E-Mail" required style="padding:12px;border-radius:10px;border:1px solid #2a3858;background:#0b1526;color:var(--fg)">
        <button type="submit" style="background:var(--acc);color:#111;padding:12px 16px;border:none;border-radius:10px;font-weight:800;cursor:pointer;">Jetzt kostenlos downloaden</button>
      </form>
      <small style="color:var(--mut);display:block;margin-top:8px;">1× pro Woche E-Mail mit neuen Artikeln & Tools. Abmeldung jederzeit mit 1 Klick.</small>
    </section>

    <!-- YOUTUBE CALL -->
    <section style="margin-top:42px;">
      <h2 style="margin:0 0 8px;">Begleite die Journey auf YouTube</h2>
      <p style="color:var(--mut);margin:0 0 10px;">Tägliche Shorts & Workouts. Persönliche Fortschritts-Journey. Echte Disziplin & Humor.</p>
      <a href="https://youtube.com/@Optimizermax" style="background:transparent;border:1px solid #2a3858;color:var(--fg);padding:10px 14px;border-radius:10px;text-decoration:none;">Zum Kanal @Optimizermax</a>
    </section>

    <!-- FOOTER -->
    <footer style="margin-top:42px;padding-top:18px;border-top:1px solid #1c2a49;color:var(--mut);font-size:13px; display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap;">
      <div>© 2025 Optimizermax</div>
      <div style="display:flex;gap:14px;">
        <a href="/impressum" style="color:var(--mut);text-decoration:none;">Impressum</a>
        <a href="/datenschutz" style="color:var(--mut);text-decoration:none;">Datenschutz</a>
        <a href="/kontakt" style="color:var(--mut);text-decoration:none;">Kontakt</a>
      </div>
    </footer>
  </div>
</section>

<!-- Strukturierte Daten (optional, SEO) -->
<script type="application/ld+json">
{
 "@context":"https://schema.org",
 "@type":"WebSite",
 "name":"Optimizermax",
 "url":"https://optimizermax.de",
 "potentialAction":{
   "@type":"SearchAction",
   "target":"https://optimizermax.de/search?q={query}",
   "query-input":"required name=query"
 }
}
</script>
