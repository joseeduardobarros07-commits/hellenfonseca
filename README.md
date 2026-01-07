<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Studio Hellen Fonseca | Nails & Beauty</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        /* Cores do Projeto: Rosa (#FF69B4), Preto (#121212), Branco (#FFFFFF) */
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #121212;
            color: #ffffff;
            line-height: 1.6;
        }

        /* Cabeçalho */
        header {
            background-color: #000000;
            padding: 20px 5%;
            text-align: center;
            border-bottom: 3px solid #FF69B4;
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        header h1 {
            color: #FF69B4;
            font-size: 1.8rem;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        /* Seção Hero (Destaque) */
        .hero {
            padding: 100px 10%;
            text-align: center;
            background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), url('https://images.unsplash.com/photo-1604654894610-df63bc536371?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
        }

        .hero h2 {
            font-size: 3rem;
            margin-bottom: 20px;
        }

        .hero span {
            color: #FF69B4;
        }

        /* Frase Motivacional */
        .motivation {
            background-color: #1a1a1a;
            padding: 60px 15%;
            text-align: center;
            font-style: italic;
            border-left: 5px solid #FF69B4;
            margin: 40px 0;
        }

        .motivation p {
            font-size: 1.5rem;
            color: #f1f1f1;
        }

        /* Botões de Contato */
        .contact-buttons {
            display: flex;
            justify-content: center;
            gap: 20px;
            padding: 50px 0;
            flex-wrap: wrap;
        }

        .btn {
            text-decoration: none;
            padding: 15px 35px;
            border-radius: 50px;
            font-weight: bold;
            display: flex;
            align-items: center;
            gap: 10px;
            transition: transform 0.3s ease;
        }

        .btn:hover {
            transform: scale(1.05);
        }

        .btn-insta {
            background: linear-gradient(45deg, #f09433 0%, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888 100%);
            color: white;
        }

        .btn-whatsapp {
            background-color: #25d366;
            color: white;
        }

        /* Serviços (Opcional) */
        .services {
            padding: 50px 10%;
            text-align: center;
        }

        .service-list {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-top: 30px;
        }

        .service-item {
            border: 1px solid #FF69B4;
            padding: 30px;
            border-radius: 10px;
            transition: 0.3s;
        }

        .service-item:hover {
            background-color: #FF69B4;
            color: black;
        }

        /* Rodapé / Diretrizes */
        footer {
            background-color: #000000;
            padding: 40px 10%;
            margin-top: 50px;
            border-top: 1px solid #333;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
            font-size: 0.9rem;
            color: #bbb;
        }

        .footer-content h4 {
            color: #FF69B4;
            margin-bottom: 15px;
        }

        .copyright {
            text-align: center;
            padding-top: 30px;
            color: #666;
            font-size: 0.8rem;
        }
    </style>
</head>
<body>

    <header>
        <h1>Studio Hellen Fonseca</h1>
    </header>

    <section class="hero">
        <h2>Sua autoestima começa <br>pelas <span>suas mãos.</span></h2>
        <p>Especialista em alongamento e design de unhas.</p>
    </section>

    <section class="motivation">
        <p>"Uma mulher com as unhas feitas não quer guerra com ninguém. Invista em você, você é sua maior prioridade!"</p>
    </section>

    <div class="contact-buttons">
        <a href="https://wa.me/5515996420555" target="_blank" class="btn btn-whatsapp">
            <i class="fab fa-whatsapp"></i> Agendar no WhatsApp
        </a>
        <a href="https://www.instagram.com/hellen_fonsecaaa?igsh=MWxua3FvcTlvcXNpNQ==" target="_blank" class="btn btn-insta">
            <i class="fab fa-instagram"></i> Seguir no Instagram
        </a>
    </div>

    <section class="services">
        <h3>Nossos Serviços</h3>
        <div class="service-list">
            <div class="service-item">
                <h4>Alongamento em Gel</h4>
            </div>
            <div class="service-item">
                <h4>Banho de Gel</h4>
            </div>
            <div class="service-item">
                <h4>Manicure & Pedicure</h4>
            </div>
        </div>
    </section>

    <footer>
        <div class="footer-content">
            <div>
                <h4>Sobre o Studio</h4>
                <p>O Studio Hellen Fonseca é dedicado a realçar a beleza feminina através de técnicas modernas e atendimento personalizado.</p>
            </div>
            <div>
                <h4>Diretrizes & Políticas</h4>
                <ul>
                    <li>• Atendimento apenas com agendamento prévio.</li>
                    <li>• Tolerância de atraso: 15 minutos.</li>
                    <li>• Cancelamentos devem ser feitos com 24h de antecedência.</li>
                    <li>• Garantimos a manutenção por até 7 dias após o procedimento.</li>
                </ul>
            </div>
        </div>
        <div class="copyright">
            &copy; 2026 Studio Hellen Fonseca. Todos os direitos reservados.
        </div>
    </footer>

</body>
</html>
