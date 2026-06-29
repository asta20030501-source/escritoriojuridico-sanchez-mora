<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Escritorio Jurídico Sánchez Mora & Asociados</title>
    <!-- Iconos FontAwesome para Redes Sociales -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-color: #0f2027; /* Azul marino profundo - Seriedad y confianza */
            --secondary-color: #203a43;
            --accent-color: #c9a66b; /* Dorado - Prestigio y éxito */
            --text-color: #333;
            --bg-light: #f8f9fa;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            color: var(--text-color);
            line-height: 1.6;
            scroll-behavior: smooth;
        }

        /* Navegación */
        header {
            background-color: var(--primary-color);
            padding: 1.2rem 2rem;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.3);
        }

        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
        }

        .logo {
            color: #fff;
            font-size: 1.4rem;
            font-weight: bold;
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        .logo span {
            color: var(--accent-color);
        }

        nav a {
            color: #fff;
            text-decoration: none;
            margin-left: 1.5rem;
            font-size: 0.95rem;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--accent-color);
        }

        /* Sección Hero (Inicio) */
        .hero {
            background: linear-gradient(rgba(15, 32, 39, 0.85), rgba(32, 58, 67, 0.85)), url('https://images.unsplash.com/photo-1589829545856-d10d557cf95f?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80') no-repeat center center/cover;
            height: 75vh;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: #fff;
            padding: 0 1rem;
        }

        .hero-content h1 {
            font-size: 3.2rem;
            margin-bottom: 0.5rem;
            letter-spacing: 1px;
        }

        .hero-content h2 {
            font-size: 1.8rem;
            color: var(--accent-color);
            margin-top: 0;
            margin-bottom: 1.5rem;
            font-weight: 400;
        }

        .hero-content p {
            font-size: 1.2rem;
            max-width: 700px;
            margin: 0 auto 2.5rem auto;
            color: #dddddd;
        }

        .btn-whatsapp {
            background-color: #25d366;
            color: #fff;
            padding: 0.9rem 2.2rem;
            text-decoration: none;
            font-weight: bold;
            border-radius: 50px;
            font-size: 1.1rem;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            box-shadow: 0 4px 15px rgba(37, 211, 102, 0.3);
            transition: background 0.3s, transform 0.2s;
        }

        .btn-whatsapp:hover {
            background-color: #20ba59;
            transform: translateY(-3px);
        }

        /* Contenedores Generales */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 4.5rem 2rem;
        }

        .section-title {
            text-align: center;
            font-size: 2.2rem;
            color: var(--primary-color);
            margin-bottom: 3rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 80px;
            height: 3px;
            background-color: var(--accent-color);
            margin: 0.6rem auto 0 auto;
        }

        /* Bloques de Enfoque Principal (Asesoría, Contratos, Representación) */
        .enfoque-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .enfoque-card {
            text-align: center;
            padding: 2rem;
            background-color: var(--bg-light);
            border-radius: 8px;
            border: 1px solid #eee;
        }

        .enfoque-card i {
            font-size: 2.5rem;
            color: var(--accent-color);
            margin-bottom: 1rem;
        }

        .enfoque-card h3 {
            color: var(--primary-color);
            margin-top: 0;
            font-size: 1.4rem;
        }

        /* Servicios en Cuadrícula */
        .services-bg {
            background-color: var(--bg-light);
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 1.5rem;
        }

        .card {
            background: #fff;
            padding: 2rem;
            border-radius: 6px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.03);
            transition: transform 0.3s, box-shadow 0.3s;
            border-left: 5px solid var(--primary-color);
        }

        .card:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 15px rgba(0,0,0,0.08);
            border-left: 5px solid var(--accent-color);
        }

        .card h3 {
            color: var(--primary-color);
            margin: 0 0 0.5rem 0;
            font-size: 1.25rem;
        }

        .card p {
            margin: 0;
            font-size: 0.95rem;
            color: #666;
        }

        /* Sección Contacto Ajustada a WhatsApp Directo */
        .contacto-flex {
            display: flex;
            flex-wrap: wrap;
            gap: 3rem;
            margin-top: 2rem;
        }

        .info-col {
            flex: 1;
            min-width: 300px;
        }

        .cta-col {
            flex: 1;
            min-width: 300px;
            background: var(--bg-light);
            padding: 3rem 2.5rem;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            text-align: center;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            border-top: 4px solid #25d366;
        }

        .cta-col h3 {
            color: var(--primary-color);
            margin-top: 0;
            font-size: 1.6rem;
        }

        .cta-col p {
            color: #555;
            margin-bottom: 2rem;
            font-size: 1.05rem;
        }

        .info-item {
            display: flex;
            align-items: flex-start;
            margin-bottom: 2rem;
        }

        .info-item i {
            font-size: 1.5rem;
            color: var(--accent-color);
            margin-right: 1.2rem;
            margin-top: 0.2rem;
            width: 25px;
            text-align: center;
        }

        .info-item h4 {
            margin: 0 0 0.3rem 0;
            color: var(--primary-color);
            font-size: 1.1rem;
        }

        .info-item p, .info-item a {
            margin: 0;
            color: #555;
            text-decoration: none;
            font-size: 1rem;
        }

        .social-links {
            display: flex;
            gap: 1rem;
            margin-top: 0.5rem;
        }

        .social-icon {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background-color: var(--primary-color);
            color: #fff;
            border-radius: 50%;
            transition: background 0.3s;
        }

        .social-icon:hover {
            background-color: var(--accent-color);
            color: var(--primary-color);
        }

        /* Botón de WhatsApp más grande para el bloque final */
        .btn-whatsapp-large {
            background-color: #25d366;
            color: #fff;
            padding: 1.1rem 2.5rem;
            text-decoration: none;
            font-weight: bold;
            border-radius: 50px;
            font-size: 1.2rem;
            display: inline-flex;
            align-items: center;
            gap: 12px;
            box-shadow: 0 6px 20px rgba(37, 211, 102, 0.4);
            transition: background 0.3s, transform 0.2s;
        }

        .btn-whatsapp-large:hover {
            background-color: #20ba59;
            transform: translateY(-4px);
        }

        /* Footer */
        footer {
            background-color: var(--primary-color);
            color: #fff;
            text-align: center;
            padding: 2rem;
            font-size: 0.9rem;
            border-top: 3px solid var(--accent-color);
        }

        @media (max-width: 768px) {
            .hero-content h1 { font-size: 2.3rem; }
            .hero-content h2 { font-size: 1.4rem; }
            nav { display: none; }
            .contacto-flex { flex-direction: column; }
        }
    </style>
</head>
<body>

    <!-- Encabezado y Navegación -->
    <header>
        <div class="nav-container">
            <div class="logo">Sánchez Mora<span>.</span></div>
            <nav>
                <a href="#inicio">Inicio</a>
                <a href="#pilares">Enfoque</a>
                <a href="#servicios">Áreas de Práctica</a>
                <a href="#contacto">Contacto</a>
            </nav>
        </div>
    </header>

    <!-- Sección de Bienvenida -->
    <section id="inicio" class="hero">
        <div class="hero-content">
            <h1>Escritorio Jurídico Sánchez Mora</h1>
            <h2>Soluciones Legales e Integridad Profesional</h2>
            <p>Brindamos respaldo legal estratégico con el compromiso y la seriedad que sus asuntos civiles, corporativos y familiares requieren.</p>
            <a href="https://wa.me/584247643438" target="_blank" class="btn-whatsapp">
                <i class="fab fa-whatsapp"></i> Iniciar Consulta Exclusiva
            </a>
        </div>
    </section>

    <!-- Pilares del Servicio -->
    <section id="pilares" class="container">
        <h2 class="section-title">Nuestros Servicios Fundamentales</h2>
        <div class="enfoque-container">
            <div class="enfoque-card">
                <i class="fas fa-balance-scale"></i>
                <h3>Asesoría</h3>
                <p>Orientación jurídica preventiva y estratégica para la correcta toma de decisiones personales y empresariales.</p>
            </div>
            <div class="enfoque-card">
                <i class="fas fa-file-signature"></i>
                <h3>Contratos</h3>
                <p>Redacción, análisis y revisión exhaustiva de documentos jurídicos, convenios y acuerdos con plena validez legal.</p>
            </div>
            <div class="enfoque-card">
                <i class="fas fa-gavel"></i>
                <h3>Representación Legal</h3>
                <p>Defensa técnica y oportuna en gestiones judiciales, extrajudiciales y ante organismos públicos.</p>
            </div>
        </div>
    </section>

    <!-- Especialidades Jurídicas -->
    <section id="servicios" class="services-bg">
        <div class="container">
            <h2 class="section-title">Especialidades del Derecho</h2>
            <div class="grid">
                
                <div class="card">
                    <h3>Derecho Civil</h3>
                    <p>Propiedad, obligaciones, garantías, y resolución de disputas patrimoniales civiles.</p>
                </div>

                <div class="card">
                    <h3>Derecho de Familia</h3>
                    <p>Divorcios, rectificaciones de actas, Lopnna, manutención, regímenes de convivencia y protección familiar.</p>
                </div>

                <div class="card">
                    <h3>Derecho Sucesoral</h3>
                    <p>Declaraciones sucesorales, partición de herencias, testamentos y adjudicación de bienes.</p>
                </div>

                <div class="card">
                    <h3>Derecho Mercantil</h3>
                    <p>Constitución y registro de empresas, firmas personales, actas de asambleas y asesoría societaria.</p>
                </div>

                <div class="card">
                    <h3>Derecho Registral y Notarial</h3>
                    <p>Tratamiento, visado y protocolización de documentos ante notarías y registros públicos.</p>
                </div>

                <div class="card">
                    <h3>Derecho Laboral</h3>
                    <p>Cálculo de prestaciones, contratos de trabajo, asesoría a patronos y trabajadores, e inspectoría.</p>
                </div>

                <div class="card">
                    <h3>Derecho Administrativo</h3>
                    <p>Procedimientos gubernamentales, recursos jerárquicos y relaciones legales ante entes públicos.</p>
                </div>

                <div class="card">
                    <h3>Derecho Agrario</h3>
                    <p>Regularización de tierras, títulos de adjudicación, contratos rurales y protección de la actividad agropecuaria.</p>
                </div>

            </div>
        </div>
    </section>

    <!-- Información de Contacto Ajustada -->
    <section id="contacto" class="container">
        <h2 class="section-title">Atención e Información</h2>
        
        <div class="contacto-flex">
            <!-- Columna de datos -->
            <div class="info-col">
                
                <div class="info-item">
                    <i class="fas fa-map-marker-alt"></i>
                    <div>
                        <h4>Dirección</h4>
                        <p>Carrera 1 con esquina de calle 7,<br>casa 1-12</p>
                    </div>
                </div>

                <div class="info-item">
                    <i class="fas fa-phone-alt"></i>
                    <div>
                        <h4>Teléfono de Contacto</h4>
                        <p><a href="tel:+584247643438">0424-7643438</a></p>
                    </div>
                </div>

                <div class="info-item">
                    <i class="fas fa-share-alt"></i>
                    <div>
                        <h4>Redes Sociales</h4>
                        <div class="social-links">
                            <a href="https://instagram.com/Sanchezmoralegal" target="_blank" class="social-icon" title="Instagram">
                                <i class="fab fa-instagram"></i>
                            </a>
                            <a href="https://tiktok.com/@Sanchezmora.legal" target="_blank" class="social-icon" title="TikTok">
                                <i class="fab fa-tiktok"></i>
                            </a>
                        </div>
                    </div>
                </div>

            </div>

            <!-- Bloque de Llamado a la Acción Directo por WhatsApp -->
            <div class="cta-col">
                <h3>¿Necesita Asesoría Jurídica Inmediata?</h3>
                <p>Haga clic en el siguiente enlace para iniciar un chat directo con nuestro escritorio jurídico. Evaluaremos su caso de manera confidencial y oportuna.</p>
                <a href="https://wa.me/584247643438" target="_blank" class="btn-whatsapp-large">
                    <i class="fab fa-whatsapp"></i> Enviar Mensaje Directo
                </a>
            </div>
        </div>
    </section>

    <!-- Pie de página -->
    <footer>
        <p>&copy; 2026 Escritorio Jurídico Sánchez Mora. Todos los derechos reservados.</p>
    </footer>

</body>
</html>
