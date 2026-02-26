# alpa-campik-web
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ALPA CAMPYK - Experiencias de Cata y Maridaje en la Amazonía</title>
    <style>
        /* ===== ESTILOS GENERALES ===== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f9f7f2;
        }

        /* ===== VARIABLES DE COLOR ===== */
        :root {
            --verde-profundo: #2C5530;
            --marrón-cacao: #6B4F3C;
            --crema: #F5E6D3;
            --beige: #FAF0E6;
            --blanco: #FFFFFF;
            --texto-oscuro: #2C3E50;
            --texto-claro: #f9f7f2;
            --sombra: rgba(0, 0, 0, 0.1);
        }

        /* ===== HEADER Y NAVEGACIÓN ===== */
        header {
            background-color: var(--blanco);
            box-shadow: 0 2px 10px var(--sombra);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 5%;
            max-width: 1400px;
            margin: 0 auto;
        }

        .logo {
            display: flex;
            align-items: center;
        }

        .logo-text {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--verde-profundo);
            letter-spacing: 2px;
        }

        .logo-text span {
            color: var(--marrón-cacao);
            font-size: 1rem;
            display: block;
            font-weight: 300;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2.5rem;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--texto-oscuro);
            font-weight: 500;
            transition: color 0.3s ease;
            font-size: 1.1rem;
        }

        .nav-links a:hover {
            color: var(--verde-profundo);
        }

        .btn-reserva {
            background-color: var(--verde-profundo);
            color: var(--blanco) !important;
            padding: 0.5rem 1.5rem;
            border-radius: 50px;
            transition: background-color 0.3s ease;
        }

        .btn-reserva:hover {
            background-color: var(--marrón-cacao);
            color: var(--blanco) !important;
        }

        .menu-toggle {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--verde-profundo);
        }

        /* ===== HERO SECTION ===== */
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(44, 85, 48, 0.7), rgba(107, 79, 60, 0.7)), 
                        url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" width="100" height="100" viewBox="0 0 100 100"><rect width="100" height="100" fill="%232C5530"/><circle cx="30" cy="30" r="5" fill="%236B4F3C"/><circle cx="70" cy="60" r="8" fill="%236B4F3C"/><circle cx="40" cy="80" r="6" fill="%236B4F3C"/></svg>');
            background-size: cover, 50px 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: var(--blanco);
            padding: 0 1rem;
            margin-top: 0;
        }

        .hero-content {
            max-width: 900px;
        }

        .hero-content h1 {
            font-size: 4rem;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .hero-content p {
            font-size: 1.5rem;
            margin-bottom: 2rem;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.3);
        }

        .btn {
            display: inline-block;
            padding: 1rem 2.5rem;
            background-color: var(--crema);
            color: var(--verde-profundo);
            text-decoration: none;
            border-radius: 50px;
            font-weight: 600;
            font-size: 1.1rem;
            transition: transform 0.3s ease, background-color 0.3s ease;
            border: none;
            cursor: pointer;
        }

        .btn:hover {
            background-color: var(--blanco);
            transform: translateY(-3px);
        }

        .btn-outline {
            background-color: transparent;
            border: 2px solid var(--crema);
            color: var(--blanco);
            margin-left: 1rem;
        }

        .btn-outline:hover {
            background-color: var(--crema);
            color: var(--verde-profundo);
        }

        /* ===== SECCIONES GENERALES ===== */
        section {
            padding: 5rem 5%;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            color: var(--verde-profundo);
            margin-bottom: 1rem;
        }

        .section-subtitle {
            text-align: center;
            font-size: 1.2rem;
            color: var(--marrón-cacao);
            margin-bottom: 3rem;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
        }

        /* ===== PROPUESTA DE VALOR ===== */
        .propuesta-valor {
            background-color: var(--blanco);
        }

        .valor-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .valor-item {
            text-align: center;
            padding: 2rem;
            border-radius: 10px;
            background-color: var(--beige);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .valor-item:hover {
            transform: translateY(-10px);
            box-shadow: 0 10px 30px var(--sombra);
        }

        .valor-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .valor-item h3 {
            color: var(--verde-profundo);
            margin-bottom: 1rem;
            font-size: 1.5rem;
        }

        .valor-item p {
            color: var(--texto-oscuro);
        }

        /* ===== LA EXPERIENCIA ===== */
        .experiencia {
            background: linear-gradient(135deg, var(--verde-profundo) 0%, var(--marrón-cacao) 100%);
            color: var(--blanco);
        }

        .experiencia .section-title,
        .experiencia .section-subtitle {
            color: var(--blanco);
        }

        .experiencia-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .experiencia-item {
            background-color: rgba(255,255,255,0.1);
            backdrop-filter: blur(10px);
            padding: 2rem;
            border-radius: 10px;
            border-left: 4px solid var(--crema);
        }

        .experiencia-item h3 {
            margin-bottom: 1rem;
            font-size: 1.4rem;
        }

        /* ===== TIPOS DE EVENTOS ===== */
        .eventos-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .evento-card {
            background-color: var(--blanco);
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 5px 20px var(--sombra);
            transition: transform 0.3s ease;
        }

        .evento-card:hover {
            transform: translateY(-10px);
        }

        .evento-img {
            height: 200px;
            background: linear-gradient(135deg, var(--verde-profundo) 0%, var(--marrón-cacao) 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--blanco);
            font-size: 3rem;
        }

        .evento-content {
            padding: 2rem;
        }

        .evento-content h3 {
            color: var(--verde-profundo);
            margin-bottom: 1rem;
            font-size: 1.4rem;
        }

        .evento-content p {
            color: var(--texto-oscuro);
            margin-bottom: 1.5rem;
        }

        .evento-link {
            color: var(--marrón-cacao);
            text-decoration: none;
            font-weight: 600;
            transition: color 0.3s ease;
        }

        .evento-link:hover {
            color: var(--verde-profundo);
        }

        /* ===== SOBRE NOSOTROS ===== */
        .sobre-nosotros {
            background-color: var(--beige);
        }

        .nosotros-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .nosotros-contenido h3 {
            color: var(--verde-profundo);
            font-size: 1.8rem;
            margin-bottom: 1.5rem;
        }

        .nosotros-contenido p {
            margin-bottom: 1rem;
            color: var(--texto-oscuro);
        }

        .valores-lista {
            list-style: none;
            margin-top: 2rem;
        }

        .valores-lista li {
            margin-bottom: 0.8rem;
            padding-left: 2rem;
            position: relative;
        }

        .valores-lista li:before {
            content: "🌱";
            position: absolute;
            left: 0;
            color: var(--verde-profundo);
        }

        .nosotros-stats {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 2rem;
        }

        .stat-item {
            text-align: center;
            background-color: var(--blanco);
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 5px 15px var(--sombra);
        }

        .stat-numero {
            display: block;
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--verde-profundo);
        }

        .stat-label {
            color: var(--marrón-cacao);
            font-size: 1rem;
        }

        /* ===== GALERÍA ===== */
        .galeria-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
            margin-top: 3rem;
        }

        .galeria-item {
            position: relative;
            height: 250px;
            background: linear-gradient(135deg, var(--verde-profundo) 0%, var(--marrón-cacao) 100%);
            border-radius: 10px;
            overflow: hidden;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--blanco);
            font-size: 3rem;
        }

        .galeria-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(rgba(44,85,48,0.8), rgba(107,79,60,0.8));
            display: flex;
            align-items: center;
            justify-content: center;
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .galeria-item:hover .galeria-overlay {
            opacity: 1;
        }

        .galeria-text {
            color: var(--blanco);
            font-size: 1.2rem;
            font-weight: 600;
        }

        /* ===== CONTACTO ===== */
        .contacto-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            margin-top: 3rem;
        }

        .contacto-info {
            background-color: var(--beige);
            padding: 2rem;
            border-radius: 10px;
        }

        .contacto-item {
            margin-bottom: 2rem;
        }

        .contacto-item h3 {
            color: var(--verde-profundo);
            margin-bottom: 0.5rem;
            font-size: 1.3rem;
        }

        .contacto-item p {
            color: var(--texto-oscuro);
        }

        .formulario-contacto {
            background-color: var(--blanco);
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 5px 20px var(--sombra);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: var(--verde-profundo);
            font-weight: 500;
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 0.8rem;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-family: inherit;
            transition: border-color 0.3s ease;
        }

        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--verde-profundo);
        }

        .btn-enviar {
            background-color: var(--verde-profundo);
            color: var(--blanco);
            padding: 1rem 2rem;
            border: none;
            border-radius: 50px;
            font-weight: 600;
            cursor: pointer;
            transition: background-color 0.3s ease;
            width: 100%;
        }

        .btn-enviar:hover {
            background-color: var(--marrón-cacao);
        }

        /* ===== WHATSAPP FLOATING BUTTON ===== */
        .whatsapp-float {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background-color: #25D366;
            color: var(--blanco);
            width: 60px;
            height: 60px;
            border-radius: 50%;
            text-align: center;
            font-size: 30px;
            line-height: 60px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            z-index: 100;
            transition: transform 0.3s ease;
            text-decoration: none;
        }

        .whatsapp-float:hover {
            transform: scale(1.1);
        }

        /* ===== FOOTER ===== */
        footer {
            background-color: var(--verde-profundo);
            color: var(--blanco);
            padding: 3rem 5% 1rem;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            max-width: 1400px;
            margin: 0 auto;
        }

        .footer-section h3 {
            margin-bottom: 1rem;
            font-size: 1.3rem;
        }

        .footer-section ul {
            list-style: none;
        }

        .footer-section ul li {
            margin-bottom: 0.5rem;
        }

        .footer-section a {
            color: var(--blanco);
            text-decoration: none;
            transition: color 0.3s ease;
        }

        .footer-section a:hover {
            color: var(--crema);
        }

        .social-links {
            display: flex;
            gap: 1rem;
            margin-top: 1rem;
        }

        .social-links a {
            display: inline-block;
            width: 40px;
            height: 40px;
            background-color: rgba(255,255,255,0.1);
            border-radius: 50%;
            text-align: center;
            line-height: 40px;
            transition: background-color 0.3s ease;
        }

        .social-links a:hover {
            background-color: var(--crema);
            color: var(--verde-profundo);
        }

        .copyright {
            text-align: center;
            padding-top: 2rem;
            margin-top: 2rem;
            border-top: 1px solid rgba(255,255,255,0.1);
            font-size: 0.9rem;
        }

        /* ===== RESPONSIVE DESIGN ===== */
        @media (max-width: 768px) {
            .menu-toggle {
                display: block;
            }

            .nav-links {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                width: 100%;
                background-color: var(--blanco);
                flex-direction: column;
                padding: 2rem;
                text-align: center;
                gap: 1.5rem;
                box-shadow: 0 5px 10px var(--sombra);
            }

            .nav-links.active {
                display: flex;
            }

            .hero-content h1 {
                font-size: 2.5rem;
            }

            .hero-content p {
                font-size: 1.2rem;
            }

            .btn {
                display: block;
                width: 100%;
                margin: 1rem 0;
            }

            .btn-outline {
                margin-left: 0;
            }

            .nosotros-container,
            .contacto-container {
                grid-template-columns: 1fr;
            }

            .nosotros-stats {
                margin-top: 2rem;
            }

            .section-title {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>
    <!-- HEADER -->
    <header>
        <nav>
            <div class="logo">
                <div class="logo-text">ALPA CAMPYK<span>Experiencias Sensoriales</span></div>
            </div>
            <div class="menu-toggle">☰</div>
            <ul class="nav-links">
                <li><a href="#inicio">Inicio</a></li>
                <li><a href="#experiencia">Experiencia</a></li>
                <li><a href="#eventos">Eventos</a></li>
                <li><a href="#galeria">Galería</a></li>
                <li><a href="#nosotros">Nosotros</a></li>
                <li><a href="#contacto" class="btn-reserva">Reservar</a></li>
            </ul>
        </nav>
    </header>

    <!-- HERO SECTION -->
    <section id="inicio" class="hero">
        <div class="hero-content">
            <h1>ALPA CAMPYK</h1>
            <p>Experiencias exclusivas de cata y maridaje de chocolate orgánico y vino en el corazón de la Amazonía</p>
            <div>
                <a href="#contacto" class="btn">Reserva tu Experiencia</a>
                <a href="#experiencia" class="btn btn-outline">Descubre Más</a>
            </div>
        </div>
    </section>

    <!-- PROPUESTA DE VALOR -->
    <section class="propuesta-valor">
        <h2 class="section-title">¿Por qué ALPA CAMPYK?</h2>
        <p class="section-subtitle">Creamos momentos inolvidables que conectan con la esencia de nuestra tierra</p>
        <div class="valor-grid">
            <div class="valor-item">
                <div class="valor-icon">🌿</div>
                <h3>Experiencias Únicas</h3>
                <p>Eventos exclusivos con identidad amazónica, diseñados para crear recuerdos memorables</p>
            </div>
            <div class="valor-item">
                <div class="valor-icon">🍫</div>
                <h3>Chocolate Orgánico</h3>
                <p>Chocolate fino de aroma de productores locales, un verdadero tesoro amazónico</p>
            </div>
            <div class="valor-item">
                <div class="valor-icon">🍷</div>
                <h3>Vino Nacional</h3>
                <p>Selección de los mejores vinos ecuatorianos para maridajes perfectos</p>
            </div>
            <div class="valor-item">
                <div class="valor-icon">🌎</div>
                <h3>Sostenibilidad</h3>
                <p>Compromiso con prácticas responsables y apoyo a la economía local</p>
            </div>
        </div>
    </section>

    <!-- LA EXPERIENCIA -->
    <section id="experiencia" class="experiencia">
        <h2 class="section-title">La Experiencia ALPA CAMPYK</h2>
        <p class="section-subtitle">Un viaje sensorial que despierta todos tus sentidos</p>
        <div class="experiencia-grid">
            <div class="experiencia-item">
                <h3>🌺 Bienvenida Amazónica</h3>
                <p>Llegada a un espacio preparado con detalles y aromas que evocan la selva, creando el ambiente perfecto para la experiencia.</p>
            </div>
            <div class="experiencia-item">
                <h3>👨‍🍳 Guía Experta</h3>
                <p>Nuestros coordinadores te guiarán explicando el origen del cacao, sus notas de sabor y el arte del maridaje.</p>
            </div>
            <div class="experiencia-item">
                <h3>🍫 Degustación Guiada</h3>
                <p>Aprenderás a identificar los matices del chocolate fino de aroma y a encontrar la combinación perfecta con cada vino.</p>
            </div>
            <div class="experiencia-item">
                <h3>📖 Conexión Cultural</h3>
                <p>Descubre las historias sobre la identidad amazónica, el trabajo de los productores locales y la riqueza del territorio.</p>
            </div>
            <div class="experiencia-item">
                <h3>🎁 Recuerdo Especial</h3>
                <p>Al finalizar, recibirás un detalle único para llevar un pedazo de la Amazonía contigo.</p>
            </div>
        </div>
    </section>

    <!-- TIPOS DE EVENTOS -->
    <section id="eventos" class="eventos">
        <h2 class="section-title">Crea tu Momento Inolvidable</h2>
        <p class="section-subtitle">Diseñamos la experiencia perfecta para cada ocasión</p>
        <div class="eventos-grid">
            <div class="evento-card">
                <div class="evento-img">👥</div>
                <div class="evento-content">
                    <h3>Eventos Privados</h3>
                    <p>Para parejas, aniversarios, cumpleaños o reuniones con amigos. Un espacio íntimo y exclusivo para celebrar.</p>
                    <a href="#contacto" class="evento-link">Cotizar →</a>
                </div>
            </div>
            <div class="evento-card">
                <div class="evento-img">🏢</div>
                <div class="evento-content">
                    <h3>Eventos Corporativos</h3>
                    <p>Team building, agasajos a clientes o lanzamientos de producto. Fortalece lazos mientras descubres nuevos sabores.</p>
                    <a href="#contacto" class="evento-link">Cotizar →</a>
                </div>
            </div>
            <div class="evento-card">
                <div class="evento-img">🏨</div>
                <div class="evento-content">
                    <h3>Alianzas Turísticas</h3>
                    <p>Colaboramos con hoteles, lodges y operadoras para ofrecer a sus huéspedes una actividad auténtica y memorable.</p>
                    <a href="#contacto" class="evento-link">Cotizar →</a>
                </div>
            </div>
        </div>
    </section>

    <!-- GALERÍA -->
    <section id="galeria" class="galeria">
        <h2 class="section-title">Momentos que Saben a Recuerdo</h2>
        <p class="section-subtitle">Galería de nuestras experiencias</p>
        <div class="galeria-grid">
            <div class="galeria-item">
                🍫
                <div class="galeria-overlay">
                    <span class="galeria-text">Mesa de Cata</span>
                </div>
            </div>
            <div class="galeria-item">
                🍷
                <div class="galeria-overlay">
                    <span class="galeria-text">Maridaje Perfecto</span>
                </div>
            </div>
            <div class="galeria-item">
                🌿
                <div class="galeria-overlay">
                    <span class="galeria-text">Decoración Amazónica</span>
                </div>
            </div>
            <div class="galeria-item">
                👥
                <div class="galeria-overlay">
                    <span class="galeria-text">Experiencia Grupal</span>
                </div>
            </div>
            <div class="galeria-item">
                📝
                <div class="galeria-overlay">
                    <span class="galeria-text">Fichas de Cata</span>
                </div>
            </div>
            <div class="galeria-item">
                🎁
                <div class="galeria-overlay">
                    <span class="galeria-text">Detalles Especiales</span>
                </div>
            </div>
        </div>
    </section>

    <!-- SOBRE NOSOTROS -->
    <section id="nosotros" class="sobre-nosotros">
        <h2 class="section-title">Sobre Nosotros</h2>
        <p class="section-subtitle">La historia detrás del sabor</p>
        <div class="nosotros-container">
            <div class="nosotros-contenido">
                <h3>ALPA CAMPYK</h3>
                <p>Somos un equipo de apasionados por la cultura amazónica y la buena mesa. Nacemos en el corazón de Napo para ofrecer algo más que un evento: ofrecemos una conexión con el territorio a través del chocolate.</p>
                <p><strong>Misión:</strong> Brindar experiencias únicas y exclusivas mediante la organización de eventos de cata y maridaje que integran chocolate amazónico y vino nacional.</p>
                <p><strong>Visión:</strong> Ser la empresa líder de eventos turísticos de cata y maridaje en el cantón Carlos Julio Arosemena Tola, reconocida por la innovación, calidad y atención a cada detalle.</p>
                <ul class="valores-lista">
                    <li><strong>Innovación:</strong> Eventos creativos alineados a tendencias turísticas</li>
                    <li><strong>Empatía:</strong> Nos adaptamos a las necesidades de nuestros clientes</li>
                    <li><strong>Colaboración:</strong> Fomentamos alianzas con el sector turístico local</li>
                    <li><strong>Profesionalismo:</strong> Actuamos con integridad y responsabilidad</li>
                    <li><strong>Sostenibilidad:</strong> Promovemos prácticas responsables con el ambiente</li>
                </ul>
            </div>
            <div class="nosotros-stats">
                <div class="stat-item">
                    <span class="stat-numero">+50</span>
                    <span class="stat-label">Eventos Realizados</span>
                </div>
                <div class="stat-item">
                    <span class="stat-numero">+200</span>
                    <span class="stat-label">Clientes Satisfechos</span>
                </div>
                <div class="stat-item">
                    <span class="stat-numero">+10</span>
                    <span class="stat-label">Productores Locales</span>
                </div>
                <div class="stat-item">
                    <span class="stat-numero">5</span>
                    <span class="stat-label">Años de Experiencia</span>
                </div>
            </div>
        </div>
    </section>

    <!-- CONTACTO / RESERVAS -->
    <section id="contacto" class="contacto">
        <h2 class="section-title">Comencemos a Planificar</h2>
        <p class="section-subtitle">Cuéntanos tu idea y crearemos la experiencia perfecta para ti</p>
        <div class="contacto-container">
            <div class="contacto-info">
                <div class="contacto-item">
                    <h3>📍 Ubicación</h3>
                    <p>Cantón Carlos Julio Arosemena Tola, Napo - Ecuador</p>
                </div>
                <div class="contacto-item">
                    <h3>📞 WhatsApp</h3>
                    <p>+593 123 456 789</p>
                </div>
                <div class="contacto-item">
                    <h3>📧 Email</h3>
                    <p>info@alpacampyk.com</p>
                </div>
                <div class="contacto-item">
                    <h3>🕒 Horario de Atención</h3>
                    <p>Lunes a Viernes: 9:00 - 18:00</p>
                    <p>Sábados: 10:00 - 14:00</p>
                </div>
            </div>
            <div class="formulario-contacto">
                <form id="form-reserva">
                    <div class="form-group">
                        <label for="nombre">Nombre Completo *</label>
                        <input type="text" id="nombre" required>
                    </div>
                    <div class="form-group">
                        <label for="email">Correo Electrónico *</label>
                        <input type="email" id="email" required>
                    </div>
                    <div class="form-group">
                        <label for="telefono">Teléfono *</label>
                        <input type="tel" id="telefono" required>
                    </div>
                    <div class="form-group">
                        <label for="tipo-evento">Tipo de Evento *</label>
                        <select id="tipo-evento" required>
                            <option value="">Selecciona una opción</option>
                            <option value="privado">Evento Privado</option>
                            <option value="corporativo">Evento Corporativo</option>
                            <option value="hotel">Alianza Turística</option>
                            <option value="otro">Otro</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="fecha">Fecha Tentativa</label>
                        <input type="date" id="fecha">
                    </div>
                    <div class="form-group">
                        <label for="personas">Número de Personas</label>
                        <input type="number" id="personas" min="2" max="100">
                    </div>
                    <div class="form-group">
                        <label for="mensaje">Cuéntanos tu idea...</label>
                        <textarea id="mensaje" rows="4"></textarea>
                    </div>
                    <button type="submit" class="btn-enviar">Enviar Solicitud</button>
                </form>
            </div>
        </div>
    </section>

    <!-- WHATSAPP FLOATING BUTTON -->
    <a href="https://wa.me/593123456789?text=Hola%20ALPA%20CAMPYK,%20me%20gustaría%20información%20sobre%20sus%20experiencias%20de%20cata%20y%20maridaje" class="whatsapp-float" target="_blank">📱</a>

    <!-- FOOTER -->
    <footer>
        <div class="footer-content">
            <div class="footer-section">
                <h3>ALPA CAMPYK</h3>
                <p>Experiencias exclusivas de cata y maridaje de chocolate orgánico y vino en la Amazonía ecuatoriana.</p>
                <div class="social-links">
                    <a href="#">📘</a>
                    <a href="#">📷</a>
                    <a href="#">🐦</a>
                    <a href="#">▶️</a>
                </div>
            </div>
            <div class="footer-section">
                <h3>Enlaces Rápidos</h3>
                <ul>
                    <li><a href="#inicio">Inicio</a></li>
                    <li><a href="#experiencia">Experiencia</a></li>
                    <li><a href="#eventos">Eventos</a></li>
                    <li><a href="#galeria">Galería</a></li>
                    <li><a href="#nosotros">Nosotros</a></li>
                    <li><a href="#contacto">Contacto</a></li>
                </ul>
            </div>
            <div class="footer-section">
                <h3>Contacto</h3>
                <ul>
                    <li>📍 Carlos Julio Arosemena Tola, Napo</li>
                    <li>📞 +593 123 456 789</li>
                    <li>📧 info@alpacampyk.com</li>
                </ul>
            </div>
            <div class="footer-section">
                <h3>Horario</h3>
                <ul>
                    <li>Lun - Vie: 9:00 - 18:00</li>
                    <li>Sábados: 10:00 - 14:00</li>
                    <li>Domingos: Cerrado</li>
                </ul>
            </div>
        </div>
        <div class="copyright">
            <p>&copy; 2025 ALPA CAMPYK. Todos los derechos reservados. Diseñado con amor en la Amazonía ecuatoriana.</p>
        </div>
    </footer>

    <!-- JAVASCRIPT -->
    <script>
        // Menú móvil
        const menuToggle = document.querySelector('.menu-toggle');
        const navLinks =
