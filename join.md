---
layout: null
permalink: /join/
---
<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Rejoins le Foyer — Il manque quoi ?</title>
  <style>
    body { margin:0; font-family:-apple-system,BlinkMacSystemFont,"SF Pro Rounded",sans-serif; background:#FFF4DF; color:#1E293B; display:flex; min-height:100vh; align-items:center; justify-content:center; padding:24px; box-sizing:border-box; }
    .card { background:#fff; border:3px solid #1E293B; border-radius:24px; box-shadow:0 6px 0 #1E293B; max-width:400px; width:100%; padding:28px 24px; text-align:center; }
    .emoji { font-size:52px; margin:0 0 8px; }
    h1 { font-size:24px; margin:0 0 10px; font-weight:900; }
    .code { display:inline-block; background:#F1F5F9; border:2px solid #1E293B; border-radius:14px; padding:10px 18px; font-size:28px; font-weight:900; letter-spacing:3px; color:#1CB0F6; margin:10px 0 20px; }
    a.btn { display:block; text-decoration:none; font-weight:800; font-size:17px; padding:14px 18px; border-radius:16px; border:3px solid #1E293B; margin-top:12px; }
    .primary { background:#58CC02; color:#fff; box-shadow:0 4px 0 #46A302; }
    .secondary { background:#1CB0F6; color:#fff; box-shadow:0 4px 0 #1899D6; }
    p { font-size:14px; color:#64748B; margin:8px 0 0; }
  </style>
</head>
<body>
  <div class="card">
    <div class="emoji">🏡🛒</div>
    <h1 id="title">Rejoins le Foyer</h1>
    <p>Liste de courses et photos partagées en direct via iCloud, sans compte.</p>
    <div class="code" id="code-box">----</div>
    <a class="btn primary" id="open-app" href="fairelescourses://join/">Ouvrir dans Il manque ?</a>
    <a class="btn secondary" href="https://apps.apple.com/fr/search?term=il%20manque%20quoi">Télécharger sur l'App Store</a>
  </div>
  <script>
    (function () {
      var params = new URLSearchParams(window.location.search);
      var raw = (params.get("code") || "").toUpperCase().replace(/[^A-Z0-9]/g, "");
      if (raw.length === 8) {
        var pretty = raw.slice(0, 4) + "-" + raw.slice(4);
        document.getElementById("title").textContent = "Rejoins le Foyer " + pretty;
        document.getElementById("code-box").textContent = pretty;
        document.getElementById("open-app").href = "fairelescourses://join/" + raw;
      } else {
        document.getElementById("code-box").style.display = "none";
      }
    })();
  </script>
</body>
</html>
