
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Página Web Bonita</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css">
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            background: linear-gradient(45deg, #f3ec78, #af4261);
            color: #333;
        }

        header {
            background: linear-gradient(45deg, #af4261, #f3ec78);
            color: #ffffff;
            padding: 20px;
            text-align: center;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
        }

        nav {
            background-color: rgba(255, 255, 255, 0.8);
            color: #333;
            padding: 10px 0;
            text-align: center;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
        }

        nav a {
            color: #333;
            text-decoration: none;
            margin: 0 20px;
            transition: color 0.3s ease;
        }

        nav a:hover {
            color: #af4261;
        }

        section {
            padding: 50px 20px;
            text-align: center;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: center;
            align-items: center;
            flex-wrap: wrap;
        }

        .feature {
            background-color: rgba(255, 255, 255, 0.8);
            border-radius: 8px;
            padding: 30px;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease;
            margin: 20px;
            flex: 1 1 300px;
            max-width: 300px;
        }

        .feature:hover {
            transform: translateY(-5px);
        }

        .feature i {
            font-size: 48px;
            color: #af4261;
            margin-bottom: 20px;
        }

        footer {
            background: linear-gradient(45deg, #af4261, #f3ec78);
            color: #ffffff;
            padding: 20px 0;
            text-align: center;
            position: fixed;
            bottom: 0;
            width: 100%;
            box-shadow: 0 -2px 4px rgba(0, 0, 0, 0.1);
        }

        footer p {
            margin: 0;
        }

        @media (max-width: 768px) {
            header, nav {
                padding: 15px;
            }
            section {
                padding: 30px 10px;
            }
            .feature {
                padding: 20px;
            }
        }
    </style>
</head>
<body>

    <header>
        <h1>Mi Página Web Bonita</h1>
    </header>

    <nav>
        <a href="#">Inicio</a>
        <a href="#">Acerca de</a>
        <a href="#">Contacto</a>
    </nav>

    <section>
        <div class="container">
            <div class="feature">
                <i class="fas fa-heart"></i>
                <h3>Diseño Atractivo</h3>
                <p>Un diseño moderno y atractivo para capturar la atención.</p>
            </div>
            <div class="feature">
                <i class="fas fa-star"></i>
                <h3>Funcionalidad</h3>
                <p>Funcionalidades intuitivas y fáciles de usar para una gran experiencia.</p>
            </div>
            <div class="feature">
                <i class="fas fa-mobile-alt"></i>
                <h3>Responsivo</h3>
                <p>Diseño adaptable para brindar una experiencia óptima en todos los dispositivos.</p>
            </div>
        </div>
    </section>

    <footer>
        <p>&copy; 2024 Mi Página Web Bonita</p>
    </footer>

</body>
</html>
