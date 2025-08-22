<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sabores Exclusivos - Menú Gourmet</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;700&family=Cormorant+Garamond:wght@300;400;500;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --color-primary: #1a1a1a;
            --color-secondary: #c19a6b;
            --color-accent: #b38749;
            --color-light: #f8f5f0;
            --color-gold: #d4af37;
            --color-dark: #0d0d0d;
        }
        
        body {
            background-color: var(--color-light);
            font-family: 'Cormorant Garamond', serif;
            color: #333;
            line-height: 1.6;
            padding-top: 80px;
        }
        
        h1, h2, h3, h4, h5, h6, .navbar-brand {
            font-family: 'Cinzel', serif;
            font-weight: 600;
        }
        
        .navbar {
            background-color: var(--color-primary);
            padding: 15px 0;
            box-shadow: 0 2px 20px rgba(0, 0, 0, 0.3);
            border-bottom: 1px solid var(--color-gold);
        }
        
        .navbar-brand {
            font-size: 1.8rem;
            color: var(--color-gold) !important;
            letter-spacing: 1px;
        }
        
        .nav-link {
            color: #f8f5f0 !important;
            font-weight: 500;
            letter-spacing: 0.5px;
            transition: all 0.3s ease;
            position: relative;
            margin: 0 10px;
        }
        
        .nav-link:hover {
            color: var(--color-gold) !important;
        }
        
        .nav-link::after {
            content: '';
            position: absolute;
            width: 0;
            height: 1px;
            bottom: 0;
            left: 0;
            background-color: var(--color-gold);
            transition: width 0.3s ease;
        }
        
        .nav-link:hover::after {
            width: 100%;
        }
        
        .hero-section {
            background: linear-gradient(rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0.7)), url('https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxzZWFyY2h8Mnx8cmVzdGF1cmFudCUyMGx1eHVyeXxlbnwwfHwwfHw%3D&w=1000&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            padding: 150px 0;
            margin-bottom: 50px;
            text-align: center;
            position: relative;
        }
        
        .hero-section::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at center, transparent 30%, rgba(0,0,0,0.8));
        }
        
        .hero-section h1 {
            font-size: 4rem;
            margin-bottom: 20px;
            text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.6);
            color: #fff;
            position: relative;
        }
        
        .hero-section p {
            font-size: 1.5rem;
            max-width: 700px;
            margin: 0 auto 30px;
            position: relative;
        }
        
        .btn-gold {
            background-color: var(--color-gold);
            color: var(--color-dark);
            border: none;
            padding: 12px 30px;
            font-weight: 600;
            letter-spacing: 1px;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
            z-index: 1;
        }
        
        .btn-gold::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: all 0.6s ease;
            z-index: -1;
        }
        
        .btn-gold:hover::before {
            left: 100%;
        }
        
        .btn-gold:hover {
            background-color: var(--color-accent);
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }
        
        .category-filter {
            margin: 40px 0;
            padding: 20px 0;
        }
        
        .category-btn {
            margin: 8px;
            background-color: transparent;
            border: 1px solid var(--color-secondary);
            color: var(--color-dark);
            padding: 10px 25px;
            border-radius: 30px;
            transition: all 0.3s ease;
            font-weight: 500;
            letter-spacing: 0.5px;
        }
        
        .category-btn:hover, .category-btn.active {
            background-color: var(--color-secondary);
            color: var(--color-dark);
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }
        
        .menu-item {
            border-radius: 5px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
            transition: all 0.4s ease;
            margin-bottom: 30px;
            background-color: white;
            position: relative;
        }
        
        .menu-item::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(to bottom, transparent 0%, rgba(0,0,0,0.01) 100%);
            z-index: 1;
            pointer-events: none;
        }
        
        .menu-item:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.15);
        }
        
        .menu-img {
            height: 220px;
            object-fit: cover;
            width: 100%;
            transition: transform 0.5s ease;
        }
        
        .menu-item:hover .menu-img {
            transform: scale(1.05);
        }
        
        .menu-item-content {
            padding: 20px;
            position: relative;
        }
        
        .price {
            color: var(--color-gold);
            font-weight: bold;
            font-size: 1.3rem;
            font-family: 'Cinzel', serif;
        }
        
        .badge-veg {
            background-color: #2e8b57;
            color: white;
            padding: 5px 10px;
            font-size: 0.7rem;
            letter-spacing: 0.5px;
        }
        
        .badge-spicy {
            background-color: #c53d3d;
            color: white;
            padding: 5px 10px;
            font-size: 0.7rem;
            letter-spacing: 0.5px;
        }
        
        .badge-premium {
            background: linear-gradient(45deg, var(--color-gold), var(--color-accent));
            color: var(--color-dark);
            padding: 5px 10px;
            font-size: 0.7rem;
            letter-spacing: 0.5px;
            font-weight: bold;
        }
        
        .section-title {
            position: relative;
            margin-bottom: 40px;
            text-align: center;
        }
        
        .section-title::after {
            content: '';
            display: block;
            width: 50px;
            height: 2px;
            background: var(--color-gold);
            margin: 15px auto;
        }
        
        footer {
            background-color: var(--color-primary);
            color: white;
            padding: 40px 0 20px;
            margin-top: 80px;
        }
        
        .social-icons a {
            color: var(--color-light);
            font-size: 1.2rem;
            margin: 0 10px;
            transition: all 0.3s ease;
        }
        
        .social-icons a:hover {
            color: var(--color-gold);
            transform: translateY(-3px);
        }
        
        .cart-notification {
            position: fixed;
            bottom: 30px;
            right: 30px;
            z-index: 1000;
            display: none;
            background: var(--color-gold);
            color: var(--color-dark);
            border: none;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }
        
        /* Elegant card styling */
        .card {
            border: none;
            border-radius: 5px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
            transition: all 0.3s ease;
        }
        
        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
        }
        
        /* Modal styling */
        .modal-content {
            border: none;
            border-radius: 5px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
        }
        
        .modal-header {
            background-color: var(--color-primary);
            color: var(--color-light);
            border-bottom: 1px solid var(--color-gold);
        }
        
        .btn-close {
            filter: invert(1);
        }
        
        /* Decorative elements */
        .decorative-border {
            height: 1px;
            background: linear-gradient(90deg, transparent, var(--color-gold), transparent);
            margin: 30px 0;
        }
        
        /* Animation for menu items */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .menu-item {
            animation: fadeIn 0.6s ease forwards;
        }
        
        .menu-item:nth-child(2) { animation-delay: 0.1s; }
        .menu-item:nth-child(3) { animation-delay: 0.2s; }
        .menu-item:nth-child(4) { animation-delay: 0.3s; }
        .menu-item:nth-child(5) { animation-delay: 0.4s; }
        .menu-item:nth-child(6) { animation-delay: 0.5s; }
        
        /* Gold text effect */
        .gold-text {
            background: linear-gradient(to right, #bf953f, #fcf6ba, #b38728, #fbf5b7, #aa771c);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            font-weight: 700;
        }

        /* Share buttons */
        .share-buttons {
            position: fixed;
            bottom: 20px;
            left: 20px;
            z-index: 1000;
        }
        
        .share-btn {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 10px;
            color: white;
            font-size: 1.2rem;
            transition: all 0.3s ease;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
        }
        
        .share-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 15px rgba(0,0,0,0.3);
        }
        
        .facebook { background-color: #3b5998; }
        .whatsapp { background-color: #25D366; }
        .twitter { background-color: #1DA1F2; }
        .link { background-color: var(--color-gold); }

        /* Toast notification */
        .toast {
            position: fixed;
            bottom: 20px;
            right: 20px;
            z-index: 1050;
        }

        /* Responsive adjustments */
        @media (max-width: 768px) {
            .hero-section h1 {
                font-size: 2.5rem;
            }
            
            .hero-section {
                padding: 100px 0;
            }
            
            .share-buttons {
                bottom: 10px;
                left: 10px;
            }
            
            .share-btn {
                width: 40px;
                height: 40px;
                font-size: 1rem;
            }
        }
    </style>
</head>
<body>
    <!-- Navbar -->
    <nav class="navbar navbar-expand-lg navbar-dark fixed-top">
        <div class="container">
            <a class="navbar-brand" href="#">
                <i class="fas fa-crown me-2"></i>Sabores <span class="gold-text">Exclusivos</span>
            </a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link active" href="#">Inicio</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#menu">Menú</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#about">Experiencia</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#contact">Reservaciones</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#" data-bs-toggle="modal" data-bs-target="#cartModal">
                            <i class="fas fa-shopping-cart"></i> 
                            <span class="cart-count badge bg-gold">0</span>
                        </a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Share Buttons -->
    <div class="share-buttons">
        <a href="#" class="share-btn facebook" title="Compartir en Facebook">
            <i class="fab fa-facebook-f"></i>
        </a>
        <a href="#" class="share-btn whatsapp" title="Compartir por WhatsApp">
            <i class="fab fa-whatsapp"></i>
        </a>
        <a href="#" class="share-btn twitter" title="Compartir en Twitter">
            <i class="fab fa-twitter"></i>
        </a>
        <a href="#" id="copyLink" class="share-btn link" title="Copiar enlace">
            <i class="fas fa-link"></i>
        </a>
    </div>

    <!-- Hero Section -->
    <section class="hero-section text-center">
        <div class="container">
            <h1 class="display-3 fw-bold">Sabores <span class="gold-text">Exclusivos</span></h1>
            <p class="lead">Una experiencia culinaria premium donde cada bocado es una obra maestra</p>
            <a href="#menu" class="btn btn-gold btn-lg mt-3">Descubrir Menú</a>
        </div>
    </section>

    <!-- Category Filter -->
    <section class="container category-filter text-center" id="menu">
        <h2 class="mb-4 section-title">Nuestra <span class="gold-text">Carta</span></h2>
        <div class="decorative-border"></div>
        <div class="d-flex flex-wrap justify-content-center">
            <button class="btn category-btn active" data-category="all">Todo</button>
            <button class="btn category-btn" data-category="appetizer">Entradas</button>
            <button class="btn category-btn" data-category="main">Platos Principales</button>
            <button class="btn category-btn" data-category="dessert">Postres</button>
            <button class="btn category-btn" data-category="beverage">Bebidas</button>
        </div>
    </section>

    <!-- Menu Items -->
    <section class="container mb-5">
        <div class="row" id="menu-items">
            <!-- Los elementos del menú se cargarán dinámicamente con JavaScript -->
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-5 bg-light">
        <div class="container">
            <h2 class="text-center section-title">La Experiencia <span class="gold-text">Sabores</span></h2>
            <div class="decorative-border"></div>
            <div class="row align-items-center">
                <div class="col-lg-6">
                    <p class="lead">En <span class="gold-text">Sabores Exclusivos</span>, transformamos la gastronomía en arte. Con más de dos décadas de excelencia, nuestro restaurante ha sido reconocido internacionalmente por nuestra innovadora interpretación de la cocina de autor.</p>
                    <p>Nuestro chef ejecutivo, Daniel Ricci, galardonado con tres estrellas Michelin, combina técnicas ancestrales con vanguardistas conceptos culinarios, seleccionando personalmente ingredientes de productores locales y mercados exclusivos alrededor del mundo.</p>
                    <p>Nuestro equipo de expertos incluye:</p>
                    <ul class="list-unstyled">
                        <li><i class="fas fa-star text-warning me-2"></i> <strong>Dorian Aguilar</strong>, Director de Experiencias Gastronómicas</li>
                        <li><i class="fas fa-star text-warning me-2"></i> <strong>Gabriel Cordova</strong>, Summelier Master con una de las bodegas más exclusivas de Europa y América</li>
                    </ul>
                </div>
                <div class="col-lg-6">
                    <img src="https://images.unsplash.com/photo-1583394293214-28ded15ee548?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxzZWFyY2h8MTB8fGx1eHVyeSUyMGNoZWZ8ZW58MHx8MHx8&auto=format&fit=crop&w=500&q=60" alt="Nuestro Chef" class="img-fluid rounded shadow">
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-5">
        <div class="container">
            <h2 class="text-center mb-4 section-title">Reservaciones & <span class="gold-text">Contacto</span></h2>
            <div class="decorative-border"></div>
            <div class="row">
                <div class="col-md-6">
                    <div class="card mb-4">
                        <div class="card-body text-center">
                            <h5 class="card-title"><i class="fas fa-map-marker-alt me-2"></i>Ubicación Exclusiva</h5>
                            <p class="card-text">Avenida de los Gourmets #250, Distrito Premium</p>
                        </div>
                    </div>
                    <div class="card mb-4">
                        <div class="card-body text-center">
                            <h5 class="card-title"><i class="fas fa-phone me-2"></i>Concierge</h5>
                            <p class="card-text">+1 234 567 8900</p>
                        </div>
                    </div>
                    <div class="card">
                        <div class="card-body text-center">
                            <h5 class="card-title"><i class="fas fa-envelope me-2"></i>Email</h5>
                            <p class="card-text">reservas@saboresexclusivos.com</p>
                        </div>
                    </div>
                </div>
                <div class="col-md-6">
                    <div class="card">
                        <div class="card-body">
                            <h5 class="card-title text-center">Horarios de Experiencia</h5>
                            <ul class="list-group list-group-flush">
                                <li class="list-group-item d-flex justify-content-between align-items-center">
                                    Lunes a Jueves
                                    <span class="badge bg-dark">7:00 PM - 10:30 PM</span>
                                </li>
                                <li class="list-group-item d-flex justify-content-between align-items-center">
                                    Viernes y Sábado
                                    <span class="badge bg-dark">6:30 PM - 11:30 PM</span>
                                </li>
                                <li class="list-group-item d-flex justify-content-between align-items-center">
                                    Domingos
                                    <span class="badge bg-dark">Cerrado</span>
                                </li>
                            </ul>
                            <div class="text-center mt-4">
                                <button class="btn btn-gold" data-bs-toggle="modal" data-bs-target="#reservationModal">Solicitar Reservación</button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="text-center">
        <div class="container">
            <p>&copy; 2025 <span class="gold-text">Sabores Exclusivos</span>. Todos los derechos reservados.</p>
            <div class="social-icons mb-3">
                <a href="#"><i class="fab fa-instagram"></i></a>
                <a href="#"><i class="fab fa-facebook-f"></i></a>
                <a href="#"><i class="fab fa-tripadvisor"></i></a>
            </div>
            <p class="small">Una experiencia gastronómica incomparable</p>
        </div>
    </footer>

    <!-- Cart Modal -->
    <div class="modal fade" id="cartModal" tabindex="-1">
        <div class="modal-dialog modal-dialog-centered">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title"><i class="fas fa-shopping-cart me-2"></i>Su Selección</h5>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <p class="text-center" id="empty-cart-message">Su carrito está vacío</p>
                    <ul class="list-group mb-3" id="cart-items">
                        <!-- Los elementos del carrito se cargarán aquí -->
                    </ul>
                    <div class="d-flex justify-content-between fw-bold fs-5 mt-4">
                        <span>Total:</span>
                        <span id="cart-total">$0.00</span>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-outline-dark" data-bs-dismiss="modal">Continuar Explorando</button>
                    <button type="button" class="btn btn-gold" id="checkout-btn">Confirmar Reservación</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Reservation Modal -->
    <div class="modal fade" id="reservationModal" tabindex="-1">
        <div class="modal-dialog modal-dialog-centered">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title"><i class="fas fa-calendar-check me-2"></i>Solicitar Reservación</h5>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <form id="reservation-form">
                        <div class="mb-3">
                            <label for="name" class="form-label">Nombre completo</label>
                            <input type="text" class="form-control" id="name" required>
                        </div>
                        <div class="mb-3">
                            <label for="email" class="form-label">Email</label>
                            <input type="email" class="form-control" id="email" required>
                        </div>
                        <div class="mb-3">
                            <label for="phone" class="form-label">Teléfono</label>
                            <input type="tel" class="form-control" id="phone" required>
                        </div>
                        <div class="row">
                            <div class="col-md-6 mb-3">
                                <label for="date" class="form-label">Fecha</label>
                                <input type="date" class="form-control" id="date" required>
                            </div>
                            <div class="col-md-6 mb-3">
                                <label for="time" class="form-label">Hora</label>
                                <input type="time" class="form-control" id="time" required>
                            </div>
                        </div>
                        <div class="mb-3">
                            <label for="guests" class="form-label">Número de comensales</label>
                            <select class="form-select" id="guests" required>
                                <option value="1">1 persona</option>
                                <option value="2">2 personas</option>
                                <option value="3">3 personas</option>
                                <option value="4">4 personas</option>
                                <option value="5">5 personas</option>
                                <option value="6">6 personas</option>
                                <option value="7">7+ personas (mesa especial)</option>
                            </select>
                        </div>
                        <div class="mb-3">
                            <label for="special-requests" class="form-label">Peticiones especiales</label>
                            <textarea class="form-control" id="special-requests" rows="3"></textarea>
                        </div>
                    </form>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-outline-dark" data-bs-dismiss="modal">Cancelar</button>
                    <button type="button" class="btn btn-gold" id="submit-reservation">Enviar Solicitud</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Cart Notification -->
    <div class="toast align-items-center text-white bg-success border-0" role="alert" aria-live="assertive" aria-atomic="true" id="cart-toast">
        <div class="d-flex">
            <div class="toast-body">
                <i class="fas fa-check-circle me-2"></i> Producto añadido al carrito
            </div>
            <button type="button" class="btn-close btn-close-white me-2 m-auto" data-bs-dismiss="toast" aria-label="Close"></button>
        </div>
    </div>

    <!-- Bootstrap & jQuery -->
    <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
    
    <script>
        // API RESTful simulada con datos del menú premium
        const menuAPI = {
            getMenuItems: function() {
                return [
                    {
                        id: 1,
                        name: "Ceviche Mixto Premium",
                        description: "Selection de corvina, langostinos y pulpo con leche de tigre, camote ahumado y maíz andino.",
                        price: 28.90,
                        category: "appetizer",
                        image: "https://img.freepik.com/fotos-premium/ceviche-mixto-salsa-soja-mesa-madera_97105-77.jpg",
                        tags: ["spicy", "premium"]
                    },
                    {
                        id: 2,
                        name: "Lomo Saltado Wagyu",
                        description: "Lomo de res Wagyu A5, tomates heirloom, cebollas orgánicas y papas nativas fritas en aceite de trufa.",
                        price: 42.50,
                        category: "main",
                        image: "https://www.oliveandmango.com/images/uploads/2022_07_18_lomo_saltado_0.jpg",
                        tags: ["premium"]
                    },
                    {
                        id: 3,
                        name: "Suspiro Limeño con Oro Comestible",
                        description: "Dulce de leche de búfala, merengue italiano con vaina de vainilla Tahití y láminas de oro comestible 24k.",
                        price: 22.00,
                        category: "dessert",
                        image: "https://images.unsplash.com/photo-1623334044303-241021148842?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxzZWFyY2h8MTB8fGdvdXJtZXQlMjBkZXNzZXJ0fGVufDB8fDB8fA%3D%3D&auto=format&fit=crop&w=500&q=60",
                        tags: ["premium"]
                    },
                    {
                        id: 4,
                        name: "Pisco Sour Signature",
                        description: "Pisco de uva Quebranta añejo, limón de Chulucanas, jarabe de vaina de vainilla, espuma de clara de huevo orgánico y amargo de angostura.",
                        price: 18.00,
                        category: "beverage",
                        image: "https://images.unsplash.com/photo-1470337458703-46ad1756a187?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxzZWFyY2h8NXx8Z291cm1ldCUyMGNvY2t0YWlsfGVufDB8fDB8fA%3D%3D&auto=format&fit=crop&w=500&q=60",
                        tags: ["alcoholic", "premium"]
                    },
                    {
                        id: 5,
                        name: "Causa Limeña de Langosta",
                        description: "Papa amarilla orgánica con limón de Pica, rellena de langosta azul, palta Hass y mayonesa de ají amarillo.",
                        price: 26.50,
                        category: "appetizer",
                        image: "https://images.unsplash.com/photo-1559847848-10a410aac94d?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxzZWFyY2h8MTJ8fGdvdXJtZXQlMjBjYXVzYSUyMGxpbWVuYXxlbnwwfHwwfHw%3D&auto=format&fit=crop&w=500&q=60",
                        tags: ["vegetarian", "premium"]
                    },
                    {
                        id: 6,
                        name: "Ají de Gallina de Corral",
                        description: "Pollo de corral desmenuzado en salsa de ají amarillo de Huacacho, nueces de Macadamia y queso parmesano Reggiano.",
                        price: 32.00,
                        category: "main",
                        image: "https://images.unsplash.com/photo-1594048513352-8a8dc9478543?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxzZWFyY2h8MTZ8fGdvdXJtZXQlMjBhamklMjBkZSUyMGdhbGxpbmF8ZW58MHx8MHx8&auto=format&fit=crop&w=500&q=60",
                        tags: ["spicy", "premium"]
                    }
                ];
            }
        };

        // Variables globales
        let cart = [];
        let currentCategory = 'all';

        // Cargar elementos del menú
        function loadMenuItems() {
            const menuItems = menuAPI.getMenuItems();
            const menuContainer = document.getElementById('menu-items');
            menuContainer.innerHTML = '';

            const filteredItems = currentCategory === 'all' 
                ? menuItems 
                : menuItems.filter(item => item.category === currentCategory);

            filteredItems.forEach(item => {
                const col = document.createElement('div');
                col.className = 'col-md-6 col-lg-4 mb-4';
                
                // Determinar etiquetas
                let tagsHTML = '';
                if (item.tags.includes('vegetarian')) {
                    tagsHTML += '<span class="badge badge-veg me-1">Vegetariano</span>';
                }
                if (item.tags.includes('spicy')) {
                    tagsHTML += '<span class="badge badge-spicy me-1">Picante</span>';
                }
                if (item.tags.includes('alcoholic')) {
                    tagsHTML += '<span class="badge bg-warning me-1">Alcohólico</span>';
                }
                if (item.tags.includes('premium')) {
                    tagsHTML += '<span class="badge badge-premium me-1">Premium</span>';
                }

                col.innerHTML = `
                    <div class="menu-item">
                        <div class="position-relative overflow-hidden">
                            <img src="${item.image}" class="menu-img" alt="${item.name}">
                        </div>
                        <div class="menu-item-content">
                            <div class="d-flex justify-content-between align-items-center mb-2">
                                <h5>${item.name}</h5>
                                <span class="price">$${item.price.toFixed(2)}</span>
                            </div>
                            <div class="mb-2">
                                ${tagsHTML}
                            </div>
                            <p class="text-muted">${item.description}</p>
                            <button class="btn btn-gold add-to-cart w-100" data-id="${item.id}">
                                <i class="fas fa-cart-plus me-1"></i> Seleccionar
                            </button>
                        </div>
                    </div>
                `;
                
                menuContainer.appendChild(col);
            });

            // Añadir event listeners a los botones del carrito
            document.querySelectorAll('.add-to-cart').forEach(button => {
                button.addEventListener('click', function() {
                    const itemId = parseInt(this.getAttribute('data-id'));
                    addToCart(itemId);
                });
            });
        }

        // Filtrar por categoría
        function setupCategoryFilters() {
            document.querySelectorAll('.category-btn').forEach(button => {
                button.addEventListener('click', function() {
                    // Actualizar botones activos
                    document.querySelectorAll('.category-btn').forEach(btn => {
                        btn.classList.remove('active');
                    });
                    this.classList.add('active');
                    
                    // Cambiar categoría actual y recargar elementos
                    currentCategory = this.getAttribute('data-category');
                    loadMenuItems();
                });
            });
        }

        // Funciones del carrito
        function addToCart(itemId) {
            const menuItems = menuAPI.getMenuItems();
            const item = menuItems.find(i => i.id === itemId);
            
            if (item) {
                // Verificar si el artículo ya está en el carrito
                const existingItem = cart.find(i => i.id === itemId);
                
                if (existingItem) {
                    existingItem.quantity += 1;
                } else {
                    cart.push({
                        ...item,
                        quantity: 1
                    });
                }
                
                updateCartUI();
                
                // Mostrar notificación
                const toast = new bootstrap.Toast(document.getElementById('cart-toast'));
                toast.show();
            }
        }

        function updateCartUI() {
            // Actualizar contador del carrito
            const totalItems = cart.reduce((total, item) => total + item.quantity, 0);
            document.querySelector('.cart-count').textContent = totalItems;
            
            // Actualizar items del carrito en el modal
            const cartItemsContainer = document.getElementById('cart-items');
            const cartTotalElement = document.getElementById('cart-total');
            const emptyCartMessage = document.getElementById('empty-cart-message');
            
            if (cart.length === 0) {
                cartItemsContainer.innerHTML = '';
                cartTotalElement.textContent = '$0.00';
                emptyCartMessage.style.display = 'block';
                document.getElementById('checkout-btn').disabled = true;
                return;
            }
            
            emptyCartMessage.style.display = 'none';
            document.getElementById('checkout-btn').disabled = false;
            
            cartItemsContainer.innerHTML = '';
            let total = 0;
            
            cart.forEach(item => {
                const itemTotal = item.price * item.quantity;
                total += itemTotal;
                
                const li = document.createElement('li');
                li.className = 'list-group-item d-flex justify-content-between align-items-center';
                li.innerHTML = `
                    <div>
                        <h6 class="my-0">${item.name}</h6>
                        <small class="text-muted">$${item.price.toFixed(2)} x ${item.quantity}</small>
                    </div>
                    <div>
                        <button class="btn btn-sm btn-outline-secondary decrease-item" data-id="${item.id}">-</button>
                        <span class="mx-2">${item.quantity}</span>
                        <button class="btn btn-sm btn-outline-secondary increase-item" data-id="${item.id}">+</button>
                        <span class="text-muted ms-3">$${itemTotal.toFixed(2)}</span>
                    </div>
                `;
                
                cartItemsContainer.appendChild(li);
            });
            
            cartTotalElement.textContent = `$${total.toFixed(2)}`;
            
            // Añadir event listeners a los botones de incremento/decremento
            document.querySelectorAll('.increase-item').forEach(button => {
                button.addEventListener('click', function() {
                    const itemId = parseInt(this.getAttribute('data-id'));
                    increaseItemQuantity(itemId);
                });
            });
            
            document.querySelectorAll('.decrease-item').forEach(button => {
                button.addEventListener('click', function() {
                    const itemId = parseInt(this.getAttribute('data-id'));
                    decreaseItemQuantity(itemId);
                });
            });
        }

        function increaseItemQuantity(itemId) {
            const item = cart.find(i => i.id === itemId);
            if (item) {
                item.quantity += 1;
                updateCartUI();
            }
        }

        function decreaseItemQuantity(itemId) {
            const itemIndex = cart.findIndex(i => i.id === itemId);
            if (itemIndex !== -1) {
                if (cart[itemIndex].quantity > 1) {
                    cart[itemIndex].quantity -= 1;
                } else {
                    cart.splice(itemIndex, 1);
                }
                updateCartUI();
            }
        }

        // Funciones para compartir
        function setupShareButtons() {
            // Compartir en Facebook
            document.querySelector('.share-btn.facebook').addEventListener('click', function(e) {
                e.preventDefault();
                const url = encodeURIComponent(window.location.href);
                window.open(`https://www.facebook.com/sharer/sharer.php?u=${url}`, '_blank');
            });
            
            // Compartir en WhatsApp
            document.querySelector('.share-btn.whatsapp').addEventListener('click', function(e) {
                e.preventDefault();
                const text = encodeURIComponent('¡Mira este increíble menú gourmet de Sabores Exclusivos!');
                const url = encodeURIComponent(window.location.href);
                window.open(`https://wa.me/?text=${text}%20${url}`, '_blank');
            });
            
            // Compartir en Twitter
            document.querySelector('.share-btn.twitter').addEventListener('click', function(e) {
                e.preventDefault();
                const text = encodeURIComponent('¡Mira este increíble menú gourmet de Sabores Exclusivos!');
                const url = encodeURIComponent(window.location.href);
                window.open(`https://twitter.com/intent/tweet?text=${text}&url=${url}`, '_blank');
            });
            
            // Copiar enlace
            document.getElementById('copyLink').addEventListener('click', function(e) {
                e.preventDefault();
                navigator.clipboard.writeText(window.location.href).then(() => {
                    const toast = new bootstrap.Toast(document.getElementById('cart-toast'));
                    document.querySelector('.toast-body').innerHTML = '<i class="fas fa-check-circle me-2"></i> Enlace copiado al portapapeles';
                    toast.show();
                    
                    // Restaurar el mensaje original después de 3 segundos
                    setTimeout(() => {
                        document.querySelector('.toast-body').innerHTML = '<i class="fas fa-check-circle me-2"></i> Producto añadido al carrito';
                    }, 3000);
                });
            });
        }

        // Funciones de reservación
        function setupReservationForm() {
            document.getElementById('submit-reservation').addEventListener('click', function() {
                const name = document.getElementById('name').value;
                const email = document.getElementById('email').value;
                const phone = document.getElementById('phone').value;
                const date = document.getElementById('date').value;
                const time = document.getElementById('time').value;
                const guests = document.getElementById('guests').value;
                const requests = document.getElementById('special-requests').value;
                
                if (name && email && phone && date && time && guests) {
                    // Aquí normalmente enviarías los datos a un servidor
                    // Por ahora, solo mostraremos un mensaje de éxito
                    alert(`¡Gracias ${name}! Tu reservación para ${guests} personas el ${date} a las ${time} ha sido solicitada. Te contactaremos pronto para confirmar.`);
                    
                    // Cerrar el modal
                    const modal = bootstrap.Modal.getInstance(document.getElementById('reservationModal'));
                    modal.hide();
                    
                    // Limpiar el formulario
                    document.getElementById('reservation-form').reset();
                } else {
                    alert('Por favor, complete todos los campos obligatorios.');
                }
            });
        }

        // Inicializar la aplicación cuando el DOM esté listo
        document.addEventListener('DOMContentLoaded', function() {
            loadMenuItems();
            setupCategoryFilters();
            setupShareButtons();
            setupReservationForm();
            
            // Inicializar tooltips de Bootstrap
            const tooltipTriggerList = [].slice.call(document.querySelectorAll('[data-bs-toggle="tooltip"]'));
            tooltipTriggerList.map(function (tooltipTriggerEl) {
                return new bootstrap.Tooltip(tooltipTriggerEl);
            });
            
            // Configurar el botón de checkout
            document.getElementById('checkout-btn').addEventListener('click', function() {
                alert('¡Gracias por su selección! Un miembro de nuestro equipo se contactará con usted para confirmar su pedido y detalles de pago.');
                
                // Limpiar el carrito
                cart = [];
                updateCartUI();
                
                // Cerrar el modal
                const modal = bootstrap.Modal.getInstance(document.getElementById('cartModal'));
                modal.hide();
            });
        });
    </script>
</body>
</html>
