<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Fabiola Guada — Compañía Social Premium en Asunción</title>
  <meta name="description" content="Fabiola Guada, acompañante social y de eventos premium en Asunción. Presencia elegante, discreción y atención personalizada." />
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#faf7f5; --card:#ffffff; --accent:#1f2937; --muted:#6b7280;
      --maxw:1000px;
      --radius:12px;
      font-family: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    body{margin:0;background:var(--bg);color:var(--accent);-webkit-font-smoothing:antialiased;}
    .container{max-width:var(--maxw);margin:40px auto;padding:24px}
    header{display:flex;align-items:center;gap:20px}
    .logo{width:72px;height:72px;border-radius:16px;overflow:hidden;flex:0 0 72px;background:#ddd;display:flex;align-items:center;justify-content:center;font-family:"Playfair Display";font-size:20px;color:#444}
    h1{font-family:"Playfair Display";margin:0;font-weight:700;font-size:28px}
    p.lead{margin:8px 0 0;color:var(--muted)}
    .hero{display:grid;grid-template-columns:1fr 380px;gap:28px;margin-top:28px;align-items:start}
    .card{background:var(--card);border-radius:var(--radius);padding:20px;box-shadow:0 6px 18px rgba(16,24,40,0.06)}
    .about p{line-height:1.6;color:var(--muted)}
    .services{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;margin-top:12px}
    .service{background:linear-gradient(180deg,#fff,#fbfaf9);padding:12px;border-radius:10px;border:1px solid #f0eceb}
    .gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-top:12px}
    .gallery img{width:100%;height:140px;object-fit:cover;border-radius:8px}
    .contact h3{margin-top:0}
    form{display:flex;flex-direction:column;gap:10px}
    input, textarea{padding:10px;border-radius:8px;border:1px solid #e6e2e0;font-size:14px}
    button{padding:12px;border-radius:10px;border:0;background:#111827;color:white;font-weight:600;cursor:pointer}
    footer{margin-top:18px;color:var(--muted);font-size:13px;text-align:center}
    @media(max-width:900px){
      .hero{grid-template-columns:1fr}
      .gallery{grid-template-columns:repeat(2,1fr)}
    }
    @media(max-width:520px){
      .gallery{grid-template-columns:1fr}
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="logo">Fabiola</div>
      <div>
        <h1>Fabiola Guada — Compañía Social Premium en Asunción</h1>
        <p class="lead">Presencia elegante, discreción y atención personalizada. Compañía para cenas, eventos y viajes de alto nivel.</p>
      </div>
    </header>

    <section class="hero" aria-labelledby="about-heading">
      <div class="card about">
        <h2 id="about-heading">Sobre mí</h2>
        <p>Soy Fabiola Guada, una mujer elegante y sofisticada con gusto por los detalles y la buena conversación. Ofrezco compañía social y de eventos premium en Asunción y viajes seleccionados. Mi trato es cálido y profesional; la discreción y la confidencialidad son esenciales.</p>

        <div style="margin-top:14px">
          <h3>Servicios</h3>
          <div class="services">
            <div class="service"><strong>Acompañamiento social</strong><div style="color:var(--muted);font-size:13px">Cenas, eventos y presentaciones</div></div>
            <div class="service"><strong>Acompañamiento ejecutivo</strong><div style="color:var(--muted);font-size:13px">Reuniones y congresos</div></div>
            <div class="service"><strong>Viajes</strong><div style="color:var(--muted);font-size:13px">Escapadas y viajes coordinados</div></div>
            <div class="service"><strong>Anfitrionaje</strong><div style="color:var(--muted);font-size:13px">Presencia en eventos privados</div></div>
          </div>
        </div>

        <div style="margin-top:16px">
          <h3>Galería</h3>
          <div class="gallery">
            <img src="images/photo1.jpg" alt="Foto 1 — retrato elegante">
            <img src="images/photo2.jpg" alt="Foto 2 — vestido de noche">
            <img src="images/photo3.jpg" alt="Foto 3 — estilo casual chic">
          </div>
        </div>

        <div style="margin-top:16px">
          <h3>Preguntas frecuentes</h3>
          <p style="color:var(--muted);font-size:14px;margin:6px 0"><strong>¿Cómo reservo?</strong> Envía fecha y detalles por el formulario; contesto solicitudes serias y coordino condiciones.</p>
          <p style="color:var(--muted);font-size:14px;margin:6px 0"><strong>¿Atendés fuera de Asunción?</strong> Sí, con previa coordinación y condiciones de viaje.</p>
        </div>
      </div>

      <aside class="card contact" aria-labelledby="contact-heading">
        <h3 id="contact-heading">Contacto y reservas</h3>
        <p style="color:var(--muted);font-size:14px">Completa el formulario y te responderé a la brevedad. Uso canales seguros y confirmo identidad en pasos posteriores para proteger ambas partes.</p>

        <form action="https://formspree.io/f/yourformid" method="POST">
          <input type="text" name="nombre" placeholder="Nombre (opcional)" />
          <input type="email" name="email" placeholder="Correo electrónico" required />
          <input type="text" name="fecha" placeholder="Fecha aproximada / duración" />
          <input type="text" name="tipo" placeholder="Tipo de acompañamiento (cena, viaje, evento)" />
          <textarea name="mensaje" rows="5" placeholder="Mensaje breve con detalles"></textarea>
          <button type="submit">Enviar consulta</button>
        </form>

        <div style="margin-top:12px;color:var(--muted);font-size:13px">
          <strong>Correo:</strong> Guada.0@icloud.com<br>
          <strong>Ubicación:</strong> Asunción, Paraguay (por reservas).
        </div>
      </aside>
    </section>

    <footer class="card" style="margin-top:20px">
      <div style="font-size:13px;color:var(--muted)">
        Fabiola Guada — Asunción. Esta página describe servicios de acompañamiento social, protocolo y anfitrionaje. No incluye contenido explícito.
      </div>
    </footer>
  </div>
</body>
</html>
