<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Página Web</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f0f0f0;
        }
        header {
            background-color: #333;
            color: #fff;
            padding: 20px 0;
            text-align: center;
        }
        nav {
            background-color: #666;
            color: #fff;
            padding: 10px 0;
            text-align: center;
        }
        nav a {
            color: #fff;
            text-decoration: none;
            margin: 0 10px;
        }
        nav a:hover {
            text-decoration: underline;
        }
        section {
            padding: 20px;
            margin: 20px;
            background-color: #fff;
            border-radius: 5px;
        }
        footer {
            background-color: #333;
            color: #fff;
            padding: 10px 0;
            text-align: center;
            position: fixed;
            bottom: 0;
            width: 100%;
        }
        .container {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            flex-wrap: wrap;
        }
        .article {
            flex: 1 1 calc(33.33% - 20px);
            margin: 10px;
            padding: 15px;
            background-color: #f9f9f9;
            border-radius: 5px;
        }
        .article h2 {
            margin-top: 0;
        }
        .article p {
            margin-bottom: 10px;
        }
        .contact-form {
            max-width: 600px;
            margin: 0 auto;
            padding: 20px;
            background-color: #f9f9f9;
            border-radius: 5px;
        }
        .contact-form label {
            display: block;
            margin-bottom: 10px;
        }
        .contact-form input[type="text"],
        .contact-form input[type="email"],
        .contact-form textarea {
            width: 100%;
            padding: 10px;
            margin-bottom: 10px;
            border: 1px solid #ccc;
            border-radius: 5px;
            box-sizing: border-box;
        }
        .contact-form textarea {
            height: 150px;
        }
        .contact-form input[type="submit"] {
            background-color: #333;
            color: #fff;
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            cursor: pointer;
        }
        .gallery {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            margin-top: 20px;
        }
        .gallery img {
            width: calc(33.33% - 10px);
            margin-bottom: 20px;
            border-radius: 5px;
        }
        @media screen and (max-width: 768px) {
            .article {
                flex: 1 1 calc(50% - 20px);
            }
            .gallery img {
                width: calc(50% - 10px);
            }
        }
        @media screen and (max-width: 480px) {
            .article {
                flex: 1 1 100%;
            }
            .gallery img {
                width: 100%;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1>Mi Página Web</h1>
    </header>
    <nav>
        <a href="#">Inicio</a>
        <a href="#">Acerca de</a>
        <a href="#">Contacto</a>
    </nav>
    <section>
        <h2>Artículos Recientes</h2>
        <div class="container">
            <div class="article">
                <h3>Artículo 1</h3>
                <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Integer eget eros eros. Nullam nec magna erat.</p>
                <a href="#">Leer más</a>
            </div>
            <div class="article">
                <h3>Artículo 2</h3>
                <p>Sed id mi nec magna maximus suscipit. Aliquam vel suscipit nunc. Vivamus auctor enim nec tellus fermentum, quis blandit magna convallis.</p>
                <a href="#">Leer más</a>
            </div>
            <div class="article">
                <h3>Artículo 3</h3>
                <p>Donec nec justo felis. Ut auctor, risus sed ultricies hendrerit, nisl est varius augue, sit amet fringilla mi elit vitae purus.</p>
                <a href="#">Leer más</a>
            </div>
        </div>
    </section>
    <section>
        <h2>Formulario de Contacto</h2>
        <form class="contact-form" action="#" method="post">
            <label for="name">Nombre:</label>
            <input type="text" id="name" name="name" required>
            <label for="email">Correo Electrónico:</label>
            <input type="email" id="email" name="email" required>
            <label for="message">Mensaje:</label>
            <textarea id="message" name="message" required></textarea>
            <input type="submit" value="Enviar">
        </form>
    </section>
    <section>
        <h2>Galería de Imágenes</h2>
        <div class="gallery">
            <img src="https://via.placeholder.com/300" alt="Imagen 1">
            <img src="https://via.placeholder.com/300" alt="Imagen 2">
            <img src="https://via.placeholder.com/300" alt="Imagen 3">
            <img src="https://via.placeholder.com/300" alt="Imagen 4">
            <img src="https://via.placeholder.com/300" alt="Imagen 5">
            <img src="https://via.placeholder.com/300" alt="Imagen 6">
        </div>
    </section>
    <footer>
        <p>Derechos de autor © 2024 - Mi Página Web</p>
    </footer>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #f0f0f0;
}

header {
    background-color: #333;
    color: #fff;
    padding: 20px 0;
    text-align: center;
}

nav {
    background-color: #666;
    color: #fff;
    padding: 10px 0;
    text-align: center;
}

nav a {
    color: #fff;
    text-decoration: none;
    margin: 0 10px;
}

nav a:hover {
    text-decoration: underline;
}

section {
    padding: 20px;
    margin: 20px;
    background-color: #fff;
    border-radius: 5px;
}

footer {
    background-color: #333;
    color: #fff;
    padding: 10px 0;
    text-align: center;
    position: fixed;
    bottom: 0;
    width: 100%;
}

.container {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    flex-wrap: wrap;
}

.article {
    flex: 1 1 calc(33.33% - 20px);
    margin: 10px;
    padding: 15px;
    background-color: #f9f9f9;
    border-radius: 5px;
}

.article h3 {
    margin-top: 0;
}

.article p {
    margin-bottom: 10px;
}

.contact-form {
    max-width: 600px;
    margin: 0 auto;
    padding: 20px;
    background-color: #f9f9f9;
    border-radius: 5px;
}

.contact-form label {
    display: block;
    margin-bottom: 10px;
}

.contact-form input[type="text"],
.contact-form input[type="email"],
.contact-form textarea {
    width: 100%;
    padding: 10px;
    margin-bottom: 10px;
    border: 1px solid #ccc;
    border-radius: 5px;
    box-sizing: border-box;
}

.contact-form textarea {
    height: 150px;
}

.contact-form input[type="submit"] {
    background-color: #333;
    color: #fff;
    border: none;
    padding: 10px 20px;
    border-radius: 5px;
    cursor: pointer;
}

.gallery {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    margin-top: 20px;
}

.gallery img {
    width: calc(33.33% - 10px);
    margin-bottom: 20px;
    border-radius: 5px;
}

@media screen and (max-width: 768px) {
    .article {
        flex: 1 1 calc(50% - 20px);
    }
    .gallery img {
        width: calc(50% - 10px);
    }
}

@media screen and (max-width: 480px) {
    .article {
        flex: 1 1 100%;
    }
    .gallery img {
        width: 100%;
    }
}

