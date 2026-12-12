<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Barbie - Um Mundo Rosa</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #fff0f6;
            color: #5c2144;
        }

        header {
            background-color: #ff69b4;
            color: white;
            text-align: center;
            padding: 30px;
        }

        header h1 {
            font-size: 40px;
            margin-bottom: 10px;
        }

        nav {
            background-color: #e84393;
            padding: 15px;
            text-align: center;
            position: sticky;
            top: 0;
            z-index: 10;
            padding: 14px 10px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
            font-weight: bold;
        }

        nav a:hover {
            color: #ffe4f1;
        }

        .banner {
            text-align: center;
            padding: 40px 20px;
            background: linear-gradient(#ffc0cb, #fff0f6);
        }

        .banner img {
            width: 220px;
            max-width: 90%;
            border-radius: 20px;
            margin-top: 20px;
        }

        section {
            padding: 30px;
            max-width: 900px;
            margin: auto;
        }

        h2 {
            color: #e84393;
            margin-bottom: 15px;
        }

        p {
            line-height: 1.7;
            margin-bottom: 15px;
        }

        .curiosidades {
            background-color: #ffe0ef;
            border-radius: 15px;
            padding: 25px;
        }

        .curiosidades ul {
            padding-left: 25px;
            line-height: 2;
        }

        footer {
            background-color: #e84393;
            color: white;
            text-align: center;
            padding: 20px;
        }

        @media (max-width: 600px) {
            header h1 {
                font-size: 30px;
            }

            nav a {
                display: inline-block;
                margin: 8px;
            }

            section {
                padding: 20px;
            }
        }
    </style>
</head>

<body>

    <header>
        <h1>Barbie</h1>
        <p>Um mundo de sonhos, moda e possibilidades!</p>
    </header>

    <nav>
        <a href="#historia">História</a>
        <a href="#profissoes">Profissões</a>
        <a href="#curiosidades">Curiosidades</a>
    </nav>

    <div class="banner">
        <h2>Você pode ser tudo o que quiser!</h2>
        <p>Conheça a boneca que inspirou gerações.</p>

        <img
            src="https://images.unsplash.com/photo-1596462502278-27bfdc403348"
            alt="Boneca e brinquedos coloridos">
    </div>

    <section id="historia">
        <h2>A história da Barbie</h2>

        <p>
            Barbie é uma boneca criada pela empresária Ruth Handler
            e lançada em 1959 pela empresa Mattel.
        </p>

        <p>
            Seu nome completo é Barbara Millicent Roberts.
            Ao longo dos anos, Barbie se tornou um dos brinquedos
            mais famosos do mundo.
        </p>

        <p>
        Ela representa criatividade, imaginação e a ideia de
            que meninas podem construir diferentes caminhos
            para o futuro.
        </p>
    </section>

    <section id="profissoes">
        <h2>Barbie e suas profissões</h2>

        <p>
            Barbie já representou diversas profissões, mostrando
            que é possível explorar diferentes áreas e realizar sonhos.
        </p>

        <p>
            Entre suas profissões estão médica, astronauta,
            professora, engenheira, veterinária e piloto.
        </p>
    </section>

    <section id="curiosidades" class="curiosidades">
        <h2>Curiosidades sobre a Barbie</h2>

        <ul>
            <li>Foi lançada em 9 de março de 1959.</li>
            <li>Seu nome completo é Barbara Millicent Roberts.</li>
            <li>Já teve centenas de estilos e profissões.</li>
            <li>Possui amigos, familiares e diferentes versões.</li>
            <li>Seu universo inspira filmes, moda e colecionadores.</li>
        </ul>
    </section>

    <footer>
        <p>Trabalho escolar sobre a Barbie 💕</p>
        <p>Desenvolvido com HTML e CSS</p>
    </footer>

</body>
</html>

        
