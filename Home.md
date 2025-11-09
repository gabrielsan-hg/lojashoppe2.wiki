<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Minha Loja Virtual - Produtos Shoppe</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #ff6b6b;
            --secondary: #4ecdc4;
            --dark: #292f36;
            --light: #f7fff7;
            --accent: #ffe66d;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f9f9f9;
            color: #333;
            line-height: 1.6;
        }
        
        header {
            background-color: var(--primary);
            color: white;
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            display: flex;
            align-items: center;
        }
        
        .logo i {
            margin-right: 10px;
            color: var(--accent);
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 2rem;
        }
        
        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }
        
        nav ul li a:hover {
            color: var(--accent);
        }
        
        .search-bar {
            display: flex;
            margin-left: 2rem;
        }
        
        .search-bar input {
            padding: 0.5rem 1rem;
            border: none;
            border-radius: 4px 0 0 4px;
            width: 250px;
        }
        
        .search-bar button {
            background-color: var(--dark);
            color: white;
            border: none;
            padding: 0.5rem 1rem;
            border-radius: 0 4px 4px 0;
            cursor: pointer;
        }
        
        .mobile-menu {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
        }
        
        .hero {
            background: linear-gradient(rgba(41, 47, 54, 0.8), rgba(41, 47, 54, 0.9)), url('https://images.unsplash.com/photo-1607082348824-0a96f2a4b9da?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            padding: 4rem 0;
            text-align: center;
        }
        
        .hero h1 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }
        
        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }
        
        .btn {
            display: inline-block;
            background-color: var(--primary);
            color: white;
            padding: 0.8rem 1.5rem;
            border-radius: 5px;
            text-decoration: none;
            font-weight: bold;
            transition: background-color 0.3s;
            margin: 0.5rem;
        }
        
        .btn:hover {
            background-color: #ff5252;
        }
        
        .btn-secondary {
            background-color: var(--secondary);
        }
        
        .btn-secondary:hover {
            background-color: #3dbeb6;
        }
        
        section {
            padding: 4rem 0;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            color: var(--dark);
            position: relative;
        }
        
        .section-title::after {
            content: '';
            display: block;
            width: 80px;
            height: 4px;
            background-color: var(--primary);
            margin: 0.5rem auto;
        }
        
        .categories {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 1rem;
            margin-bottom: 2rem;
        }
        
        .category-btn {
            background-color: white;
            border: 2px solid var(--secondary);
            color: var(--dark);
            padding: 0.5rem 1.5rem;
            border-radius: 30px;
            cursor: pointer;
            font-weight: 500;
            transition: all 0.3s;
        }
        
        .category-btn.active, .category-btn:hover {
            background-color: var(--secondary);
            color: white;
        }
        
        .products {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 2rem;
        }
        
        .product-card {
            background-color: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s;
            display: flex;
            flex-direction: column;
        }
        
        .product-card:hover {
            transform: translateY(-10px);
        }
        
        .product-img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }
        
        .product-content {
            padding: 1.5rem;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
        }
        
        .product-content h3 {
            margin-bottom: 0.5rem;
            color: var(--dark);
            font-size: 1.1rem;
        }
        
        .product-price {
            font-size: 1.3rem;
            font-weight: bold;
            color: var(--primary);
            margin: 0.5rem 0;
        }
        
        .product-old-price {
            text-decoration: line-through;
            color: #777;
            font-size: 0.9rem;
        }
        
        .product-discount {
            background-color: var(--primary);
            color: white;
            padding: 0.2rem 0.5rem;
            border-radius: 4px;
            font-size: 0.8rem;
            display: inline-block;
            margin-left: 0.5rem;
        }
        
        .product-rating {
            color: var(--accent);
            margin: 0.5rem 0;
        }
        
        .product-shipping {
            color: var(--secondary);
            font-size: 0.9rem;
            margin: 0.5rem 0;
        }
        
        .product-link {
            margin-top: auto;
        }
        
        .product-link .btn {
            display: block;
            text-align: center;
            width: 100%;
        }
        
        .filters {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 2rem;
            flex-wrap: wrap;
            gap: 1rem;
        }
        
        .sort-options select {
            padding: 0.5rem 1rem;
            border: 1px solid #ddd;
            border-radius: 4px;
            background-color: white;
        }
        
        .view-options {
            display: flex;
            gap: 0.5rem;
        }
        
        .view-btn {
            background-color: white;
            border: 1px solid #ddd;
            padding: 0.5rem;
            border-radius: 4px;
            cursor: pointer;
            color: var(--dark);
        }
        
        .view-btn.active {
            background-color: var(--secondary);
            color: white;
            border-color: var(--secondary);
        }
        
        .pagination {
            display: flex;
            justify-content: center;
            margin-top: 3rem;
            gap: 0.5rem;
        }
        
        .pagination-btn {
            background-color: white;
            border: 1px solid #ddd;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            cursor: pointer;
            color: var(--dark);
        }
        
        .pagination-btn.active {
            background-color: var(--primary);
            color: white;
            border-color: var(--primary);
        }
        
        .newsletter {
            background-color: var(--dark);
            color: white;
            padding: 4rem 0;
            text-align: center;
        }
        
        .newsletter h2 {
            margin-bottom: 1rem;
        }
        
        .newsletter p {
            max-width: 600px;
            margin: 0 auto 2rem;
        }
        
        .newsletter-form {
            display: flex;
            max-width: 500px;
            margin: 0 auto;
        }
        
        .newsletter-form input {
            flex-grow: 1;
            padding: 0.8rem 1rem;
            border: none;
            border-radius: 4px 0 0 4px;
        }
        
        .newsletter-form button {
            background-color: var(--primary);
            color: white;
            border: none;
            padding: 0.8rem 1.5rem;
            border-radius: 0 4px 4px 0;
            cursor: pointer;
            font-weight: bold;
        }
        
        footer {
            background-color: #222;
            color: white;
            padding: 3rem 0 1rem;
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }
        
        .footer-column h3 {
            margin-bottom: 1.5rem;
            font-size: 1.2rem;
            color: var(--accent);
        }
        
        .footer-column ul {
            list-style: none;
        }
        
        .footer-column ul li {
            margin-bottom: 0.8rem;
        }
        
        .footer-column ul li a {
            color: #bbb;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-column ul li a:hover {
            color: white;
        }
        
        .social-links {
            display: flex;
            gap: 1rem;
        }
        
        .social-links a {
            color: white;
            font-size: 1.5rem;
        }
        
        .payment-methods {
            display: flex;
            gap: 0.5rem;
            flex-wrap: wrap;
            margin-top: 1rem;
        }
        
        .payment-method {
            width: 40px;
            height: 25px;
            background-color: white;
            border-radius: 4px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.8rem;
            font-weight: bold;
        }
        
        .copyright {
            text-align: center;
            padding-top: 1.5rem;
            border-top: 1px solid #444;
            color: #bbb;
            font-size: 0.9rem;
        }
        
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                text-align: center;
            }
            
            nav ul {
                margin-top: 1rem;
                flex-direction: column;
                align-items: center;
            }
            
            nav ul li {
                margin: 0.5rem 0;
            }
            
            .search-bar {
                margin: 1rem 0 0;
                width: 100%;
            }
            
            .search-bar input {
                width: 100%;
            }
            
            .hero h1 {
                font-size: 2rem;
            }
            
            .filters {
                flex-direction: column;
                align-items: flex-start;
            }
            
            .newsletter-form {
                flex-direction: column;
            }
            
            .newsletter-form input {
                border-radius: 4px;
                margin-bottom: 0.5rem;
            }
            
            .newsletter-form button {
                border-radius: 4px;
            }
        }
        
        .shoppe-badge {
            background-color: #ff6b6b;
            color: white;
            padding: 0.2rem 0.5rem;
            border-radius: 4px;
            font-size: 0.7rem;
            display: inline-block;
            margin-left: 0.5rem;
        }
    </style>
</head>
<body>
    <header>
        <div class="container header-content">
            <div class="logo">
                <i class="fas fa-shopping-bag"></i>
                <span>Minha Loja</span>
            </div>
            <nav>
                <ul>
                    <li><a href="#home">Início</a></li>
                    <li><a href="#products">Produtos</a></li>
                    <li><a href="#categories">Categorias</a></li>
                    <li><a href="#offers">Ofertas</a></li>
                    <li><a href="#contact">Contato</a></li>
                </ul>
            </nav>
            <div class="search-bar">
                <input type="text" placeholder="Buscar produtos...">
                <button><i class="fas fa-search"></i></button>
            </div>
            <div class="mobile-menu">
                <i class="fas fa-bars"></i>
            </div>
        </div>
    </header>

    <section id="home" class="hero">
        <div class="container">
            <h1>As Melhores Ofertas da Shoppe</h1>
            <p>Encontre produtos incríveis com preços imbatíveis. Frete grátis em compras acima de R$ 99,00.</p>
            <a href="#products" class="btn">Ver Produtos</a>
            <a href="#offers" class="btn btn-secondary">Ofertas do Dia</a>
        </div>
    </section>

    <section id="products" class="container">
        <h2 class="section-title">Produtos em Destaque</h2>
        
        <div class="filters">
            <div class="categories">
                <button class="category-btn active">Todos</button>
                <button class="category-btn">Eletrônicos</button>
                <button class="category-btn">Moda</button>
                <button class="category-btn">Casa</button>
                <button class="category-btn">Beleza</button>
                <button class="category-btn">Esportes</button>
            </div>
            
            <div class="sort-options">
                <select>
                    <option>Ordenar por: Mais Relevantes</option>
                    <option>Menor Preço</option>
                    <option>Maior Preço</option>
                    <option>Melhor Avaliados</option>
                    <option>Mais Vendidos</option>
                </select>
            </div>
        </div>
        
        <div class="products">
            <!-- Produto 1 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1526170375885-4d8ecf77b99f?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80" alt="Fone de Ouvido Bluetooth" class="product-img">
                <div class="product-content">
                    <h3>Fone de Ouvido Bluetooth <span class="shoppe-badge">SHOPPE</span></h3>
                    <div class="product-rating">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star-half-alt"></i>
                        <span>(248)</span>
                    </div>
                    <div class="product-price">R$ 89,90</div>
                    <div class="product-shipping">Frete grátis</div>
                    <div class="product-link">
                        <a href="https://shoppe.com.br/fone-bluetooth" target="_blank" class="btn">Comprar na Shoppe</a>
                    </div>
                </div>
            </div>
            
            <!-- Produto 2 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80" alt="Smartwatch" class="product-img">
                <div class="product-content">
                    <h3>Smartwatch Esportivo <span class="shoppe-badge">SHOPPE</span></h3>
                    <div class="product-rating">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="far fa-star"></i>
                        <span>(187)</span>
                    </div>
                    <div class="product-price">R$ 159,90</div>
                    <div class="product-old-price">R$ 199,90</div>
                    <div class="product-shipping">Frete grátis</div>
                    <div class="product-link">
                        <a href="https://shoppe.com.br/smartwatch" target="_blank" class="btn">Comprar na Shoppe</a>
                    </div>
                </div>
            </div>
            
            <!-- Produto 3 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1546868871-7041f2a55e12?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80" alt="Tênis Esportivo" class="product-img">
                <div class="product-content">
                    <h3>Tênis Esportivo Masculino <span class="shoppe-badge">SHOPPE</span></h3>
                    <div class="product-rating">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <span>(342)</span>
                    </div>
                    <div class="product-price">R$ 129,90</div>
                    <div class="product-shipping">Frete grátis</div>
                    <div class="product-link">
                        <a href="https://shoppe.com.br/tenis-esportivo" target="_blank" class="btn">Comprar na Shoppe</a>
                    </div>
                </div>
            </div>
            
            <!-- Produto 4 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1585386959984-a4155224a1ad?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80" alt="Perfume Importado" class="product-img">
                <div class="product-content">
                    <h3>Perfume Importado 100ml <span class="shoppe-badge">SHOPPE</span></h3>
                    <div class="product-rating">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star-half-alt"></i>
                        <span>(156)</span>
                    </div>
                    <div class="product-price">R$ 79,90</div>
                    <div class="product-old-price">R$ 119,90</div>
                    <div class="product-discount">-33%</div>
                    <div class="product-shipping">Frete grátis</div>
                    <div class="product-link">
                        <a href="https://shoppe.com.br/perfume-importado" target="_blank" class="btn">Comprar na Shoppe</a>
                    </div>
                </div>
            </div>
            
            <!-- Produto 5 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1576566588028-4147f3842f27?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80" alt="Kit Maquiagem" class="product-img">
                <div class="product-content">
                    <h3>Kit Maquiagem Profissional <span class="shoppe-badge">SHOPPE</span></h3>
                    <div class="product-rating">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="far fa-star"></i>
                        <span>(421)</span>
                    </div>
                    <div class="product-price">R$ 69,90</div>
                    <div class="product-shipping">Frete grátis</div>
                    <div class="product-link">
                        <a href="https://shoppe.com.br/kit-maquiagem" target="_blank" class="btn">Comprar na Shoppe</a>
                    </div>
                </div>
            </div>
            
            <!-- Produto 6 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1543512214-318c7553f230?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80" alt="Air Fryer" class="product-img">
                <div class="product-content">
                    <h3>Air Fryer 5L Digital <span class="shoppe-badge">SHOPPE</span></h3>
                    <div class="product-rating">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <span>(512)</span>
                    </div>
                    <div class="product-price">R$ 399,90</div>
                    <div class="product-old-price">R$ 499,90</div>
                    <div class="product-discount">-20%</div>
                    <div class="product-shipping">Frete grátis</div>
                    <div class="product-link">
                        <a href="https://shoppe.com.br/air-fryer" target="_blank" class="btn">Comprar na Shoppe</a>
                    </div>
                </div>
            </div>
            
            <!-- Produto 7 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1526178613552-2b45c6c302f0?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80" alt="Câmera de Segurança" class="product-img">
                <div class="product-content">
                    <h3>Câmera Segurança Wi-Fi <span class="shoppe-badge">SHOPPE</span></h3>
                    <div class="product-rating">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star-half-alt"></i>
                        <span>(189)</span>
                    </div>
                    <div class="product-price">R$ 149,90</div>
                    <div class="product-shipping">Frete grátis</div>
                    <div class="product-link">
                        <a href="https://shoppe.com.br/camera-seguranca" target="_blank" class="btn">Comprar na Shoppe</a>
                    </div>
                </div>
            </div>
            
            <!-- Produto 8 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1553062407-98eeb64c6a62?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80" alt="Mochila Executiva" class="product-img">
                <div class="product-content">
                    <h3>Mochila Executiva Antifurto <span class="shoppe-badge">SHOPPE</span></h3>
                    <div class="product-rating">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="far fa-star"></i>
                        <span>(276)</span>
                    </div>
                    <div class="product-price">R$ 119,90</div>
                    <div class="product-old-price">R$ 159,90</div>
                    <div class="product-discount">-25%</div>
                    <div class="product-shipping">Frete grátis</div>
                    <div class="product-link">
                        <a href="https://shoppe.com.br/mochila-executiva" target="_blank" class="btn">Comprar na Shoppe</a>
                    </div>
                </div>
            </div>
        </div>
        
        <div class="pagination">
            <button class="pagination-btn active">1</button>
            <button class="pagination-btn">2</button>
            <button class="pagination-btn">3</button>
            <button class="pagination-btn">4</button>
            <button class="pagination-btn">5</button>
            <button class="pagination-btn">></button>
        </div>
    </section>

    <section id="offers" class="container">
        <h2 class="section-title">Ofertas Especiais</h2>
        <div class="products">
            <!-- Produto em oferta 1 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1505740420928-5e560c06d30e?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80" alt="Fone de Ouvido" class="product-img">
                <div class="product-content">
                    <h3>Fone de Ouvido com Cancelamento de Ruído <span class="shoppe-badge">SHOPPE</span></h3>
                    <div class="product-rating">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star-half-alt"></i>
                        <span>(312)</span>
                    </div>
                    <div class="product-price">R$ 199,90</div>
                    <div class="product-old-price">R$ 299,90</div>
                    <div class="product-discount">-33%</div>
                    <div class="product-shipping">Frete grátis</div>
                    <div class="product-link">
                        <a href="https://shoppe.com.br/fone-cancelamento-ruido" target="_blank" class="btn">Comprar na Shoppe</a>
                    </div>
                </div>
            </div>
            
            <!-- Produto em oferta 2 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1524805444758-089113d48a6d?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80" alt="Smartwatch" class="product-img">
                <div class="product-content">
                    <h3>Smartwatch com Monitor Cardíaco <span class="shoppe-badge">SHOPPE</span></h3>
                    <div class="product-rating">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="far fa-star"></i>
                        <span>(198)</span>
                    </div>
                    <div class="product-price">R$ 229,90</div>
                    <div class="product-old-price">R$ 329,90</div>
                    <div class="product-discount">-30%</div>
                    <div class="product-shipping">Frete grátis</div>
                    <div class="product-link">
                        <a href="https://shoppe.com.br/smartwatch-cardiaco" target="_blank" class="btn">Comprar na Shoppe</a>
                    </div>
                </div>
            </div>
            
            <!-- Produto em oferta 3 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80" alt="Tênis Esportivo" class="product-img">
                <div class="product-content">
                    <h3>Tênis de Corrida Amortecimento <span class="shoppe-badge">SHOPPE</span></h3>
                    <div class="product-rating">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <span>(445)</span>
                    </div>
                    <div class="product-price">R$ 179,90</div>
                    <div class="product-old-price">R$ 249,90</div>
                    <div class="product-discount">-28%</div>
                    <div class="product-shipping">Frete grátis</div>
                    <div class="product-link">
                        <a href="https://shoppe.com.br/tenis-corrida" target="_blank" class="btn">Comprar na Shoppe</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section class="newsletter">
        <div class="container">
            <h2>Receba Nossas Ofertas</h2>
            <p>Cadastre-se e receba as melhores promoções da Shoppe diretamente no seu e-mail</p>
            <form class="newsletter-form">
                <input type="email" placeholder="Seu melhor e-mail" required>
                <button type="submit">Cadastrar</button>
            </form>
        </div>
    </section>

    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>Minha Loja</h3>
                    <p>As melhores ofertas da Shoppe em um só lugar. Produtos selecionados com qualidade e preço baixo.</p>
                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-youtube"></i></a>
                    </div>
                </div>
                <div class="footer-column">
                    <h3>Categorias</h3>
                    <ul>
                        <li><a href="#">Eletrônicos</a></li>
                        <li><a href="#">Moda Masculina</a></li>
                        <li><a href="#">Moda Feminina</a></li>
                        <li><a href="#">Casa e Decoração</a></li>
                        <li><a href="#">Beleza e Saúde</a></li>
                        <li><a href="#">Esportes</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Institucional</h3>
                    <ul>
                        <li><a href="#">Sobre Nós</a></li>
                        <li><a href="#">Politica de Privacidade</a></li>
                        <li><a href="#">Termos de Uso</a></li>
                        <li><a href="#">Trocas e Devoluções</a></li>
                        <li><a href="#">Dúvidas Frequentes</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Atendimento</h3>
                    <ul>
                        <li><i class="fas fa-envelope"></i> contato@minhaloja.com</li>
                        <li><i class="fas fa-phone"></i> (11) 9999-9999</li>
                        <li><i class="fas fa-clock"></i> Seg-Sex: 9h às 18h</li>
                    </ul>
                    <h3 style="margin-top: 1.5rem;">Formas de Pagamento</h3>
                    <div class="payment-methods">
                        <div class="payment-method">PIX</div>
                        <div class="payment-method">CC</div>
                        <div class="payment-method">CD</div>
                        <div class="payment-method">BOL</div>
                    </div>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2023 Minha Loja - Todos os direitos reservados</p>
                <p>Este site não é afiliado à Shoppe. Os produtos são redirecionados para a plataforma oficial.</p>
            </div>
        </div>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // Filtros de categoria
            const categoryBtns = document.querySelectorAll('.category-btn');
            categoryBtns.forEach(btn => {
                btn.addEventListener('click', () => {
                    categoryBtns.forEach(b => b.classList.remove('active'));
                    btn.classList.add('active');
                });
            });
            
            // Paginação
            const paginationBtns = document.querySelectorAll('.pagination-btn');
            paginationBtns.forEach(btn => {
                btn.addEventListener('click', () => {
                    if (btn.textContent !== '>') {
                        paginationBtns.forEach(b => b.classList.remove('active'));
                        btn.classList.add('active');
                    }
                });
            });
            
            // Newsletter form
            const newsletterForm = document.querySelector('.newsletter-form');
            newsletterForm.addEventListener('submit', function(e) {
                e.preventDefault();
                const email = this.querySelector('input').value;
                alert(`Obrigado por se cadastrar! Enviaremos ofertas para: ${email}`);
                this.reset();
            });
            
            // Busca
            const searchInput = document.querySelector('.search-bar input');
            const searchBtn = document.querySelector('.search-bar button');
            
            searchBtn.addEventListener('click', () => {
                if (searchInput.value.trim() !== '') {
                    alert(`Buscando por: ${searchInput.value}`);
                }
            });
            
            searchInput.addEventListener('keypress', (e) => {
                if (e.key === 'Enter') {
                    if (searchInput.value.trim() !== '') {
                        alert(`Buscando por: ${searchInput.value}`);
                    }
                }
            });
        });
    </script>
</body>
</html>