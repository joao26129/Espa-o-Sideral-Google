[Espaço Cideral.html](https://github.com/user-attachments/files/28930898/Espaco.Cideral.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Exploração Espacial: A Próxima Fronteira</title>
    <style>
        :root {
            --bg-color: #0b0d17;
            --card-bg: #161a2d;
            --text-color: #f4f5f6;
            --accent-color: #4f46e5;
            --accent-hover: #6366f1;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            line-height: 1.6;
        }

        header {
            background-color: rgba(11, 13, 23, 0.9);
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 1px solid #242946;
            backdrop-filter: blur(10px);
        }

        .nav-container {
            max-width: 1100px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 2rem;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: var(--text-color);
        }

        .logo span {
            color: var(--accent-color);
        }

        .nav-links {
            list-style: none;
            display: flex;
            gap: 2rem;
        }

        .nav-links a {
            color: var(--text-color);
            text-decoration: none;
            font-size: 0.95rem;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: var(--accent-color);
        }

        .hero {
            max-width: 1100px;
            margin: 0 auto;
            padding: 6rem 2rem;
            text-align: center;
        }

        .hero h1 {
            font-size: 3.5rem;
            line-height: 1.2;
            margin-bottom: 1.5rem;
        }

        .hero p {
            font-size: 1.2rem;
            color: #9ab;
            max-width: 600px;
            margin: 0 auto 2.5rem;
        }

        .btn {
            display: inline-block;
            background-color: var(--accent-color);
            color: white;
            padding: 0.8rem 2rem;
            border-radius: 5px;
            text-decoration: none;
            font-weight: bold;
            transition: background-color 0.3s;
        }

        .btn:hover {
            background-color: var(--accent-hover);
        }

        .content-section {
            max-width: 1100px;
            margin: 0 auto;
            padding: 4rem 2rem;
        }

        .section-title {
            font-size: 2rem;
            margin-bottom: 2rem;
            text-align: center;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 50px;
            height: 3px;
            background-color: var(--accent-color);
            margin: 0.5rem auto 0;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .card {
            background-color: var(--card-bg);
            border-radius: 8px;
            padding: 2rem;
            border: 1px solid #242946;
            transition: transform 0.3s, border-color 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
            border-color: var(--accent-color);
        }

        .card h3 {
            font-size: 1.3rem;
            margin-bottom: 1rem;
        }

        .card p {
            color: #9ab;
            font-size: 0.95rem;
        }

        footer {
            background-color: #07080e;
            text-align: center;
            padding: 2rem;
            margin-top: 4rem;
            font-size: 0.9rem;
            color: #678;
            border-top: 1px solid #161a2d;
        }

        @media (max-width: 768px) {
            .hero h1 { font-size: 2.5rem; }
            .nav-links { display: none; }
        }
    </style>
</head>
<body>

    <header>
        <nav class="nav-container">
            <div class="logo">Cosmos<span>.</span></div>
            <ul class="nav-links">
                <li><a href="#inicio">Início</a></li>
                <li><a href="#missoes">Missões</a></li>
                <li><a href="#sobre">Sobre</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section id="inicio" class="hero">
            <h1>Descubra os Mistérios do Universo</h1>
            <p>A exploração espacial molda o futuro da humanidade. Viaje conosco além da atmosfera e descubra os segredos das estrelas e de novos planetas.</p>
            <a href="#missoes" class="btn">Explorar Destinos</a>
        </section>

        <section id="missoes" class="content-section">
            <h2 class="section-title">Próximas Fronteiras</h2>
            <div class="grid">
                <div class="card">
                    <h3>Colonização de Marte</h3>
                    <p>O planeta vermelho é o foco principal das próximas décadas. Cientistas e engenheiros trabalham para criar habitats autossustentáveis na superfície marciana.</p>
                </div>
                <div class="card">
                    <h3>Mineração de Asteroides</h3>
                    <p>Asteroides próximos da Terra contêm metais preciosos e água congelada. A extração desses recursos pode abastecer futuras colônias no espaço profundo.</p>
                </div>
                <div class="card">
                    <h3>Telescópios de Nova Geração</h3>
                    <p>Novos observatórios no espaço permitem enxergar a atmosfera de exoplanetas distantes, buscando assinaturas químicas que indiquem a presença de vida.</p>
                </div>
            </div>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 Cosmos. Criado com foco na exploração do amanhã.</p>
    </footer>

</body>
</html>
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Teste Cosmos</title>
    <style>
        body { background: #0b0d17; color: white; font-family: sans-serif; padding: 50px; text-align: center; }
        .btn { background: #4f46e5; color: white; border: none; padding: 15px 30px; font-size: 18px; border-radius: 8px; cursor: pointer; margin-top: 20px; }
        .light-mode { background: white; color: #0b0d17; }
    </style>
</head>
<body>
    <button class="btn" onclick="document.body.classList.toggle('light-mode')">🌓 Alternar Tema</button>

</body>
</html>
