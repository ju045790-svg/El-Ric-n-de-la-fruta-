# El-Ric-n-de-la-fruta-
vender frutas 
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Frutería FreshPacks - Catálogo</title>
    <style>
        :root {
            --primary: #4CAF50;
            --primary-dark: #388E3C;
            --accent: #FF5722;
            --bg: #f9f9f9;
            --text: #333;
            --card-bg: #fff;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg);
            color: var(--text);
            line-height: 1.6;
        }

        /* Encabezado */
        header {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: white;
            text-align: center;
            padding: 2.5rem 1rem;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        header h1 {
            font-size: 2.5rem;
            margin-bottom: 0.5rem;
        }

        header p {
            font-size: 1.1rem;
            opacity: 0.9;
        }

        /* Contenedor Principal */
        .container {
            max-width: 1200px;
            margin: 2rem auto;
            padding: 0 1rem;
        }

        .category-title {
            border-left: 5px solid var(--accent);
            padding-left: 10px;
            margin: 2rem 0 1rem 0;
            color: var(--primary-dark);
        }

        /* Rejilla de Productos */
        .catalog-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        /* Tarjeta de Producto */
        .product-card {
            background-color: var(--card-bg);
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            display: flex;
            flex-direction: column;
        }

        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 25px rgba(0,0,0,0.15);
        }

        /* Espacio para la foto (Placeholder con color para que le pongas tus imágenes luego) */
        .product-image {
            width: 100%;
            height: 220px;
            background-color: #e0e0e0;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #777;
            font-weight: bold;
            position: relative;
        }

        .badge-promo {
            position: absolute;
            top: 10px;
            right: 10px;
            background-color: var(--accent);
            color: white;
            padding: 0.3rem 0.7rem;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: bold;
        }

        .product-info {
            padding: 1.5rem;
            display: flex;
            flex-direction: column;
            flex-grow: 1;
        }

        .product-title {
            font-size: 1.3rem;
            margin-bottom: 0.5rem;
            color: #222;
        }

        .product-description {
            font-size: 0.9rem;
            color: #666;
            margin-bottom: 1.5rem;
            flex-grow: 1;
        }

        .product-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: auto;
        }

        .product-price {
            font-size: 1.5rem;
            font-weight: bold;
            color: var(--primary-dark);
        }

        .btn-order {
            background-color: var(--accent);
            color: white;
            border: none;
            padding: 0.6rem 1.2rem;
            border-radius: 25px;
            cursor: pointer;
            font-weight: bold;
            transition: background 0.2s;
            text-decoration: none;
            font-size: 0.9rem;
        }

        .btn-order:hover {
            background-color: #e64a19;
        }

        /* Pie de página */
        footer {
            background-color: #222;
            color: white;
            text-align: center;
            padding: 2rem 1rem;
            margin-top: 4rem;
        }

        footer p {
            font-size: 0.9rem;
            opacity: 0.7;
        }
    </style>
</head>
<body>

    <header>
        <h1>Frutería FreshPacks</h1>
        <p>Frutas frescas, picadas y listas para disfrutar en cualquier lugar</p>
    </header>

    <div class="container">
        
        <h2 class="category-title">Vasos Individuales y Packs Clásicos</h2>
        <div class="catalog-grid">
            
            <div class="product-card">
                <div class="product-image">
                    Vaso Trío Clásico (Mediano)
                </div>
                <div class="product-info">
                    <h3 class="product-title">Vaso Trío Tropical</h3>
                    <p class="product-description">Combinación clásica y refrescante de piña, sandía y melón cortados en cubos perfectos. Incluye tenedor.</p>
                    <div class="product-footer">
                        <span class="product-price">C$ 40</span>
                        <button class="btn-order">Pedir</button>
                    </div>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">
                    Vaso Premium con Tapa Domo
                </div>
                <div class="product-info">
                    <h3 class="product-title">FreshPack Antiox</h3>
                    <p class="product-description">Deliciosa mezcla premium con base de piña, fresas frescas, uvas moradas y arándanos para iniciar tu día con energía.</p>
                    <div class="product-footer">
                        <span class="product-price">C$ 65</span>
                        <button class="btn-order">Pedir</button>
                    </div>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">
                    Vaso Ensalada Citrus
                </div>
                <div class="product-info">
                    <h3 class="product-title">Vaso Cítrico Mix</h3>
                    <p class="product-description">Una combinación ácida y refrescante de mandarina, kiwi, piña y uvas verdes. Alto en vitamina C.</p>
                    <div class="product-footer">
                        <span class="product-price">C$ 55</span>
                        <button class="btn-order">Pedir</button>
                    </div>
                </div>
            </div>

        </div>

        <h2 class="category-title">Especialidades y Toppings Locos</h2>
        <div class="catalog-grid">

            <div class="product-card">
                <div class="product-image">
                    <span class="badge-promo">¡El más buscado!</span>
                    Vaso Loco Chamoyada
                </div>
                <div class="product-info">
                    <h3 class="product-title">Vaso Loco Callejero</h3>
                    <p class="product-description">Trozos de mango, piña y pepino, bañados en salsa chamoy, tajín casero, limón y una deliciosa brocheta de dulce de tamarindo.</p>
                    <div class="product-footer">
                        <span class="product-price">C$ 75</span>
                        <button class="btn-order">Pedir</button>
                    </div>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">
                    Copa Frutas con Yogur y Cereales
                </div>
                <div class="product-info">
                    <h3 class="product-title">Copa Fit Delice</h3>
                    <p class="product-description">Base de banano, melón y fresas, acompañada de una capa superior de yogur griego, granola crujiente y un toque de miel.</p>
                    <div class="product-footer">
                        <span class="product-price">C$ 80</span>
                        <button class="btn-order">Pedir</button>
                    </div>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">
                    Bandeja Familiar / Compartir
                </div>
                <div class="product-info">
                    <h3 class="product-title">Mega Bandeja Arcoíris</h3>
                    <p class="product-description">Perfecta para reuniones o compartir. Filas ordenadas de fresas, kiwis, mandarinas, arándanos, uvas y piña listos para servir.</p>
                    <div class="product-footer">
                        <span class="product-price">C$ 90</span>
                        <button class="btn-order">Pedir</button>
                    </div>
                </div>
            </div>

        </div>

    </div>

    <footer>
        <p>&copy; 2026 Frutería FreshPacks - Proyecto Universitario de Emprendimiento</p>
        <p style="font-size: 0.8rem; margin-top: 0.5rem;">Jalapa, Nueva Segovia</p>
    </footer>

</body>
</html>
