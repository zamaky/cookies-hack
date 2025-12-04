<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Mon site — [Ton Nom]</title>
  <style>
    /* Style simple et lisible */
    :root { font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial; color: #222; }
    body { margin:0; padding:0; display:flex; min-height:100vh; align-items:center; justify-content:center; background:#f6f7fb; }
    .card { width:95%; max-width:900px; background:#fff; border-radius:12px; box-shadow:0 8px 30px rgba(20,30,50,0.08); padding:28px; display:flex; gap:28px; flex-wrap:wrap; }
    .left { flex:1 1 320px; }
    .avatar { width:110px; height:110px; border-radius:14px; background:#ddd; display:block; margin-bottom:12px; }
    h1 { margin:0 0 8px 0; font-size:1.6rem; }
    p.lead { margin:0 0 16px 0; color:#555; }
    .socials a { margin-right:10px; color:#1a73e8; text-decoration:none; font-size:0.95rem; }

    form { flex:1 1 300px; min-width:260px; }
    label { display:block; font-size:0.9rem; margin-bottom:6px; color:#333; }
    input, textarea { width:100%; padding:10px 12px; margin-bottom:12px; border:1px solid #e0e6ef; border-radius:8px; font-size:0.95rem; box-sizing:border-box; }
    textarea { min-height:120px; resize:vertical; }
    button { background:#1a73e8; color:white; border:none; padding:12px 16px; border-radius:8px; cursor:pointer; font-weight:600; }
    .note { font-size:0.85rem; color:#666; margin-top:8px; }
    .success { background:#e6ffef; border:1px solid #bdeac8; color:#065f3b; padding:10px 12px; border-radius:8px; display:none; margin-top:8px; }
    .error { background:#fff0f0; border:1px solid #f2b9b9; color:#7a1b1b; padding:10px 12px; border-radius:8px; display:none; margin-top:8px; }
  </style>
</head>
<body>
  <div class="card" role="main">
    <div class="left">
      <img class="avatar" alt="Photo" src="https://via.placeholder.com/110" />
      <h1>[Ton Nom]</h1>
      <p class="lead">Bienvenue sur mon site ! Je fais [ton activité — ex: photographie, dev, conseil].</p>
      <div class="socials">
        <a href="#" target="_blank" rel="noopener">Twitter</a>
        <a href="#" target="_blank" rel="noopener">LinkedIn</a>
        <a href="#" target="_blank" rel="noopener">Instagram</a>
      </div>
      <p class="note">Tu peux me contacter via le formulaire — les messages arrivent directement dans ma boîte e-mail.</p>
    </div>

    <!-- FORMULAIRE -->
    <!-- Remplace l'URL action par celle que Formspree te fournira (voir instructions) -->
    <form id="contactForm" method="POST" action="https://formspree.io/f/XXXXXXXX">
      <label for="name">Nom</label>
      <input id="name" name="name" type="text" required />

      <label for="email">Email</label>
      <input id="email" name="email" type="email" required />

      <label for="message">Message</label>
      <textarea id="message" name="message" required></textarea>

      <!-- Champ invisible anti-spam -->
      <div style="display:none;">
        <label>Ne pas remplir</label>
        <input name="_gotcha" />
      </div>

      <!-- Pour Formspree : paramètre _replyto permet d'indiquer l'expéditeur -->
      <input type="hidden" name="_replyto" id="replytoInput" />

      <button type="submit">Envoyer</button>

      <div class="success" id="successBox">Merci — ton message a bien été envoyé !</div>
      <div class="error" id="errorBox">Oups, une erreur. Essaie encore ou contacte-moi par e-mail.</div>
    </form>
  </div>

  <script>
    // Petit JS pour UX (affiche message, envoie mail)
    const form = document.getElementById('contactForm');
    const successBox = document.getElementById('successBox');
    const errorBox = document.getElementById('errorBox');
    form.addEventListener('submit', async (e) => {
      e.preventDefault();
      successBox.style.display = 'none';
      errorBox.style.display = 'none';

      // copie email dans _replyto (Formspree)
      document.getElementById('replytoInput').value = document.getElementById('email').value;

      const data = new FormData(form);
      try {
        const resp = await fetch(form.action, {
          method: 'POST',
          body: data,
          headers: { 'Accept': 'application/json' }
        });
        if (resp.ok) {
          form.reset();
          successBox.style.display = 'block';
        } else {
          const json = await resp.json();
          if (json && json.errors) {
            errorBox.textContent = json.errors.map(e => e.message).join(' — ');
          }
          errorBox.style.display = 'block';
        }
      } catch (err) {
        errorBox.style.display = 'block';
      }
    });
  </script>
</body>
</html>
