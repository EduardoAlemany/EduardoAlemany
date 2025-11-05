<!-- Perfil GitHub: Eduardo — Desarrollador Web e Ingeniero en Ciencias Informáticas -->
<!-- Este bloque puede insertarse en tu README.md (GitHub soporta HTML) -->
<div align="center">
  <style>
    /* Tipografía y layout */
    .profile {
      --bg: #0d1117;           /* Fondo oscuro tipo GitHub */
      --card: #161b22;         /* Cards */
      --text: #e6edf3;         /* Texto principal */
      --muted: #9aa6b2;        /* Texto secundario */
      --accent: #3fb950;       /* Verde GitHub */
      --accent-2: #58a6ff;     /* Azul GitHub */
      --border: #30363d;
      font-family: Inter, system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, "Helvetica Neue", Arial, "Noto Sans", sans-serif;
      color: var(--text);
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 16px;
      overflow: hidden;
    }
    @media (prefers-color-scheme: light) {
      .profile {
        --bg: #ffffff;
        --card: #f6f8fa;
        --text: #24292f;
        --muted: #57606a;
        --accent: #2ea043;
        --accent-2: #0969da;
        --border: #d0d7de;
      }
    }
    .hero {
      padding: 32px 24px 16px;
      background: linear-gradient(135deg, rgba(88,166,255,0.15), rgba(63,185,80,0.15));
    }
    .hero h1 {
      font-size: 28px;
      margin: 0 0 8px;
      letter-spacing: 0.2px;
    }
    .hero p {
      margin: 0;
      color: var(--muted);
      font-size: 15px;
    }
    .badges {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      justify-content: center;
      padding: 16px 24px 8px;
    }
    .badge {
      font-size: 12px;
      padding: 6px 10px;
      border: 1px solid var(--border);
      border-radius: 999px;
      background: var(--card);
      color: var(--text);
      white-space: nowrap;
    }
    .section {
      padding: 18px 24px;
      border-top: 1px solid var(--border);
    }
    .section h2 {
      font-size: 16px;
      margin: 0 0 12px;
      color: var(--accent-2);
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 12px;
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px;
    }
    .card h3 {
      margin: 0 0 8px;
      font-size: 14px;
    }
    .card p {
      margin: 0;
      color: var(--muted);
      font-size: 13px;
      line-height: 1.5;
    }
    .stack {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 8px;
    }
    .pill {
      padding: 6px 8px;
      background: rgba(88,166,255,0.12);
      border: 1px dashed var(--border);
      border-radius: 8px;
      font-size: 12px;
    }
    .cta {
      display: flex;
      gap: 10px;
      justify-content: center;
      padding: 16px 24px 24px;
    }
    .button {
      padding: 8px 14px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--card);
      color: var(--text);
      font-size: 13px;
      text-decoration: none;
    }
    .button--primary {
      background: var(--accent-2);
      border-color: transparent;
      color: white;
    }
    /* Accesibilidad y detalles */
    .sr-only {
      position: absolute;
      width: 1px; height: 1px;
      padding: 0; margin: -1px;
      overflow: hidden; clip: rect(0,0,0,0);
      white-space: nowrap; border: 0;
    }
  </style>

  <div class="profile" role="region" aria-label="Perfil de desarrollador">
    <!-- Hero -->
    <div class="hero">
      <h1>Eduardo — Desarrollador Web e Ingeniero en Ciencias Informáticas</h1>
      <p>Frontend con Angular y Next.js · Backend con Django y Python · Bases de datos con PostgreSQL/pgAdmin · Aprendiendo PHP/Laravel</p>
    </div>

    <!-- Badges rápidas -->
    <div class="badges" aria-label="Resumen rápido">
      <span class="badge">Agile / Scrum</span>
      <span class="badge">Ingeniería de software</span>
      <span class="badge">Clean code</span>
      <span class="badge">Testing & CI</span>
      <span class="badge">Arquitectura</span>
      <span class="badge">Dev Tools</span>
    </div>

    <!-- Sobre mí -->
    <div class="section">
      <h2>Sobre mí</h2>
      <div class="grid">
        <div class="card">
          <h3>Perfil</h3>
          <p>Soy ingeniero en Ciencias Informáticas con base sólida en metodologías ágiles. Desarrollo soluciones end‑to‑end, desde el frontend con Angular/Next.js hasta el backend con Django y Python, integrando bases de datos PostgreSQL con administración en pgAdmin. Actualmente profundizo en PHP con Laravel para ampliar mi stack.</p>
        </div>
        <div class="card">
          <h3>Manera de trabajar</h3>
          <p>Priorizo robustez, claridad y mantenibilidad: diseño orientado a dominios, principios SOLID, documentación útil y pipelines de calidad. Me gusta convertir requerimientos en artefactos ingenieriles concretos que reduzcan riesgo y mejoren el time‑to‑value.</p>
        </div>
      </div>
    </div>

    <!-- Stack principal -->
    <div class="section">
      <h2>Stack técnico</h2>
      <div class="grid">
        <div class="card">
          <h3>Frontend</h3>
          <div class="stack">
            <span class="pill">Angular</span>
            <span class="pill">Next.js</span>
            <span class="pill">TypeScript</span>
            <span class="pill">React</span>
            <span class="pill">HTML5</span>
            <span class="pill">CSS / SASS</span>
          </div>
        </div>
        <div class="card">
          <h3>Backend</h3>
          <div class="stack">
            <span class="pill">Django</span>
            <span class="pill">Python</span>
            <span class="pill">REST APIs</span>
            <span class="pill">Auth & JWT</span>
            <span class="pill">Celery</span>
          </div>
        </div>
        <div class="card">
          <h3>Datos</h3>
          <div class="stack">
            <span class="pill">PostgreSQL</span>
            <span class="pill">pgAdmin</span>
            <span class="pill">ORM (Django)</span>
            <span class="pill">Migrations</span>
            <span class="pill">Indexing</span>
          </div>
        </div>
        <div class="card">
          <h3>Aprendiendo</h3>
          <div class="stack">
            <span class="pill">PHP</span>
            <span class="pill">Laravel</span>
            <span class="pill">Blade</span>
            <span class="pill">Eloquent</span>
          </div>
        </div>
      </div>
    </div>

    <!-- Artefactos ingenieriles -->
    <div class="section">
      <h2>Artefactos y prácticas</h2>
      <div class="grid">
        <div class="card">
          <h3>Metodologías ágiles</h3>
          <p>Scrum, refinamiento de backlog, historias de usuario, definición de listo/hecho, métricas de flujo y retrospectivas accionables.</p>
        </div>
        <div class="card">
          <h3>Ingeniería de software</h3>
          <p>Diagramas de arquitectura, ADRs, diseño de módulos, pruebas unitarias/integra, documentación técnica clara y reproducible.</p>
        </div>
        <div class="card">
          <h3>Calidad y entrega</h3>
          <p>Linting y formateo, testing automatizado, análisis estático, revisión de código y CI para asegurar estabilidad y velocidad.</p>
        </div>
      </div>
    </div>

    <!-- Proyectos destacados (placeholders: edítalos con tus repos) -->
    <div class="section">
      <h2>Proyectos destacados</h2>
      <div class="grid">
        <div class="card">
          <h3>Aplicación Angular + Django</h3>
          <p>SPA con Angular y API en Django REST. Autenticación JWT, roles, y panel administrativo.</p>
        </div>
        <div class="card">
          <h3>Next.js SSR con PostgreSQL</h3>
          <p>Plataforma con SSR/ISR, acceso a datos eficiente y caching, implementada sobre PostgreSQL.</p>
        </div>
        <div class="card">
          <h3>Laravel (learning journey)</h3>
          <p>Hands‑on con rutas, controladores, Blade, Eloquent y pruebas. Documentación del proceso de aprendizaje.</p>
        </div>
      </div>
    </div>

    <!-- Contacto / CTA -->
    <div class="cta" aria-label="Acciones">
      <a class="button button--primary" href="https://github.com/tu-usuario" rel="nofollow">Ver repositorios</a>
      <a class="button" href="mailto:tu-email@ejemplo.com">Contactar</a>
      <a class="button" href="https://www.linkedin.com/in/tu-perfil" rel="nofollow">LinkedIn</a>
    </div>
  </div>
</div>
