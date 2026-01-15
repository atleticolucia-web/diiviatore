# diiviatore
<!doctype html>
<html lang="es">
<head>
    <meta charset="utf-8">
    <title>DiiViatore</title>
    <link rel="icon" href="logo.jpeg">

    <style>
        /* RESET */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: Georgia, serif;
            background-color: #FFFFFF;
            color: #2E301B;
            line-height: 1.7;
        }

        /* NAVBAR */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background-color: #2E301B;
            color: #FFFFFF;
            z-index: 1000;
            box-shadow: 0 4px 12px rgba(0,0,0,0.3);
        }

        .nav-container {
            max-width: 1200px;
            margin: auto;
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .nav-logo {
            display: flex;
            align-items: center;
            gap: 0.8rem;
            font-weight: bold;
            font-size: 1.1rem;
        }

        .nav-logo img {
            width: 40px;
        }

        .nav-links a {
            color: #FFFFFF;
            text-decoration: none;
            margin-left: 1.5rem;
            font-size: 0.95rem;
            transition: opacity 0.3s ease;
        }

        .nav-links a:hover {
            opacity: 0.7;
        }

        /* HERO */
        header {
            margin-top: 70px;
            background: linear-gradient(
                rgba(46,48,27,0.85),
                rgba(46,48,27,0.85)
            );
            color: #FFFFFF;
            padding: 6rem 2rem;
            text-align: center;
        }

        .hero {
            max-width: 900px;
            margin: auto;
            animation: fadeUp 1.2s ease;
        }

        header h1 {
            font-size: 2.6rem;
            margin-bottom: 1rem;
        }

        header h2 {
            font-size: 1.3rem;
            font-style: italic;
            margin-bottom: 2rem;
        }

        .cta-btn {
            display: inline-block;
            background-color: #788863;
            color: #2E301B;
            padding: 0.9rem 2rem;
            border-radius: 30px;
            font-weight: bold;
            text-decoration: none;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .cta-btn:hover {
            transform: translateY(-4px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.3);
        }

        /* CONTENIDO */
        .container {
            max-width: 1100px;
            margin: auto;
            padding: 5rem 2rem;
        }

        .container h3 {
            font-size: 2rem;
            margin-bottom: 1.5rem;
            border-left: 6px solid #788863;
            padding-left: 1rem;
        }

        .intro {
            font-weight: bold;
            margin-bottom: 0.6rem;
        }

        /* ACTIVIDADES */
        .activities {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .activity {
            background-color: #788863;
            padding: 2rem;
            border-radius: 14px;
            transition: transform 0.4s ease, box-shadow 0.4s ease;
            animation: fadeUp 1s ease forwards;
        }

        .activity:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 35px rgba(0,0,0,0.25);
        }

        .activity .title {
            font-size: 1.4rem;
            margin-bottom: 1rem;
        }

        .activity ul {
            margin-left: 1.2rem;
            margin-bottom: 1rem;
        }

        .activity ul li {
            margin-bottom: 0.5rem;
        }

        .extra-info p {
            margin-bottom: 0.6rem;
            font-size: 0.95rem;
        }

        /* FOOTER */
        footer {
            background-color: #2E301B;
            color: #FFFFFF;
            text-align: center;
            padding: 2.5rem 1.5rem;
        }

        footer p {
            font-size: 0.9rem;
            opacity: 0.85;
        }

        /* ANIMACIONES */
        @keyframes fadeUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* RESPONSIVE */
        @media (max-width: 768px) {
            header h1 {
                font-size: 2rem;
            }

            .nav-links {
                display: none;
            }
        }
    </style>
</head>

<body>

    <!-- NAVBAR -->
    <nav>
        <div class="nav-container">
            <div class="nav-logo">
                <img src="file:///C:/Users/atlet/Downloads/logo.jpeg" alt="DiiViatore">
                DiiViatore
            </div>
            <div class="nav-links">
                <a href="#experiencia">Experiencia</a>
                <a href="#actividades">Actividades</a>
                <a href="#contacto">Reservar</a>
            </div>
        </div>
    </nav>

    <!-- HERO -->
    <header>
        <div class="hero">
            <h1>¿Alguna vez has soñado con visitar Olbia?</h1>
            <h2>Imperium perlustra, adventūram vive</h2>
            <a href="#contacto" class="cta-btn">Reserva tu viaje</a>
        </div>
    </header>

    <!-- CONTENIDO -->
    <main class="container" id="actividades">
        <h3>Descubre la antigua Olbia romana con DiiViatore</h3>

        <p class="intro">¿Qué actividades puedes realizar?</p>
        <p class="intro">Actividades que ofrecemos para los 5 días en Olbia:</p>

        <section class="activities">

            <article class="activity">
                <p class="title">Experiencia en las termas romanas</p>
                <ul>
                    <li>Zona del foro romano de Olbia, cerca del puerto</li>
                    <li>Área del antiguo Corso Umberto I</li>
                </ul>
            </article>

            <article class="activity">
                <p class="title">Visita a templos y rituales religiosos</p>
                <ul>
                    <li>Templos de Júpiter, Juno o Neptuno</li>
                    <li>Foro romano de Olbia</li>
                    <li>Eje urbano romano</li>
                </ul>
            </article>

            <article class="activity">
                <p class="title">Excursión al campo y villas rurales</p>
                <ul>
                    <li>Villas romanas cercanas</li>
                    <li>Agricultura y vida rural</li>
                    <li>Degustación histórica</li>
                </ul>
                <div class="extra-info">
                    <p>Vías romanas del interior</p>
                    <p>Valle del río Padrongianus</p>
                </div>
            </article>

            <article class="activity">
                <p class="title">Descubrimiento de la cultura local sarda</p>
                <div class="extra-info">
                    <p>Visita a nuraghes</p>
                    <p>Contacto romano-sardo</p>
                    <p>Experiencia cultural única</p>
                </div>
            </article>

        </section>
    </main>

    <!-- FOOTER -->
    <footer id="contacto">
        <p>© DiiViatore — Viajes históricos a la antigua Roma</p>
        <p>Imperium perlustra, adventūram vive</p>
    </footer>
<script>
    console.log("Página cargada correctamente.")
</script>
</body>
</html>
