<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Método Emagrecimento Caseiro | Perca Peso com Saúde</title>
    <!-- Fontes -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
    <!-- Ícones -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        :root {
            --primary: #27ae60;
            --primary-dark: #1e8449;
            --secondary: #2ecc71;
            --accent: #f1c40f;
            --text-dark: #2c3e50;
            --text-light: #5d6d7e;
            --white: #ffffff;
            --bg-light: #f8fcf9;
            --shadow: 0 10px 30px rgba(0,0,0,0.1);
            --transition: all 0.3s ease;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Inter', sans-serif;
            color: var(--text-dark);
            line-height: 1.6;
            background-color: var(--white);
        }

        h1, h2, h3 {
            font-family: 'Poppins', sans-serif;
            font-weight: 700;
        }

        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* --- HERO SECTION --- */
        .hero {
            padding: 80px 0 60px;
            background: linear-gradient(135deg, #f0fdf4 0%, #ffffff 100%);
            text-align: center;
        }

        .hero h1 {
            font-size: 2.8rem;
            color: var(--text-dark);
            line-height: 1.2;
            margin-bottom: 20px;
        }

        .hero h1 span {
            color: var(--primary);
        }

        .hero p {
            font-size: 1.2rem;
            color: var(--text-light);
            max-width: 800px;
            margin: 0 auto 30px;
        }

        .hero-content {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 40px;
        }

        .hero-image {
            width: 100%;
            max-width: 500px;
            border-radius: 20px;
            box-shadow: var(--shadow);
            transition: var(--transition);
        }

        .hero-image:hover {
            transform: translateY(-10px);
        }

        .badge {
            background: #e8f5e9;
            color: var(--primary-dark);
            padding: 8px 16px;
            border-radius: 50px;
            font-weight: 600;
            font-size: 0.9rem;
            display: inline-block;
            margin-bottom: 15px;
        }

        /* --- BOTÕES --- */
        .btn-cta {
            background: var(--primary);
            color: white;
            padding: 20px 40px;
            font-size: 1.3rem;
            font-weight: 800;
            text-decoration: none;
            border-radius: 50px;
            display: inline-block;
            box-shadow: 0 4px 15px rgba(39, 174, 96, 0.4);
            transition: var(--transition);
            animation: pulse 2s infinite;
            border: none;
            cursor: pointer;
        }

        .btn-cta:hover {
            background: var(--primary-dark);
            transform: scale(1.05);
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        /* --- PROBLEMA E SOLUÇÃO --- */
        .problem-solution {
            padding: 80px 0;
            background: var(--white);
        }

        .section-title {
            text-align: center;
            margin-bottom: 50px;
        }

        .section-title h2 {
            font-size: 2.2rem;
            margin-bottom: 15px;
        }

        .problem-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .card-simple {
            padding: 30px;
            background: var(--bg-light);
            border-radius: 15px;
            border-left: 5px solid var(--primary);
        }

        /* --- BENEFÍCIOS --- */
        .benefits {
            padding: 80px 0;
            background: var(--bg-light);
        }

        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px;
        }

        .benefit-card {
            background: var(--white);
            padding: 30px;
            border-radius: 20px;
            text-align: center;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            transition: var(--transition);
        }

        .benefit-card:hover {
            transform: translateY(-5px);
        }

        .benefit-card i {
            font-size: 2.5rem;
            color: var(--primary);
            margin-bottom: 20px;
        }

        .benefit-card h3 {
            margin-bottom: 10px;
            font-size: 1.2rem;
        }

        /* --- COMO FUNCIONA --- */
        .how-it-works {
            padding: 80px 0;
            text-align: center;
        }

        .steps-container {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            gap: 30px;
            margin-top: 50px;
        }

        .step {
            flex: 1;
            min-width: 250px;
            position: relative;
        }

        .step-number {
            width: 50px;
            height: 50px;
            background: var(--primary);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 1.5rem;
            margin: 0 auto 20px;
        }

        /* --- DEPOIMENTOS --- */
        .testimonials {
            padding: 80px 0;
            background: var(--bg-light);
        }

        .testimonial-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .testimonial-card {
            background: var(--white);
            padding: 30px;
            border-radius: 20px;
            box-shadow: var(--shadow);
        }

        .user-info {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
        }

        .user-info img {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            margin-right: 15px;
            object-fit: cover;
        }

        .stars {
            color: var(--accent);
            margin-bottom: 10px;
        }

        /* --- CHECKLIST --- */
        .what-you-get {
            padding: 80px 0;
        }

        .checklist {
            list-style: none;
            max-width: 600px;
            margin: 0 auto;
        }

        .checklist li {
            font-size: 1.1rem;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
        }

        .checklist li i {
            color: var(--primary);
            margin-right: 15px;
            font-size: 1.3rem;
        }

        /* --- OFERTA --- */
        .offer {
            padding: 80px 0;
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: white;
            text-align: center;
            border-radius: 30px;
            margin: 40px 20px;
        }

        .price-container {
            margin: 30px 0;
        }

        .old-price {
            text-decoration: line-through;
            font-size: 1.5rem;
            opacity: 0.8;
        }

        .new-price {
            font-size: 4rem;
            font-weight: 800;
            display: block;
            margin-top: -10px;
        }

        .offer .btn-cta {
            background: var(--white);
            color: var(--primary-dark);
            animation: none;
        }

        .offer .btn-cta:hover {
            background: #f0f0f0;
        }

        /* --- FAQ --- */
        .faq {
            padding: 80px 0;
        }

        .faq-item {
            max-width: 700px;
            margin: 0 auto 15px;
            border: 1px solid #eee;
            border-radius: 10px;
            overflow: hidden;
        }

        .faq-question {
            padding: 20px;
            background: var(--white);
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-weight: 600;
        }

        .faq-answer {
            padding: 0 20px;
            max-height: 0;
            overflow: hidden;
            transition: all 0.3s ease;
            background: #fdfdfd;
        }

        .faq-item.active .faq-answer {
            padding: 20px;
            max-height: 200px;
        }

        /* --- GARANTIA --- */
        .guarantee {
            padding: 60px 0;
            text-align: center;
            background: #fff;
        }

        .guarantee img {
            width: 120px;
            margin-bottom: 20px;
        }

        /* --- FOOTER --- */
        footer {
            padding: 40px 0;
            background: #2c3e50;
            color: #bdc3c7;
            text-align: center;
            font-size: 0.9rem;
        }

        .footer-links {
            margin-bottom: 20px;
        }

        .footer-links a {
            color: white;
            text-decoration: none;
            margin: 0 10px;
        }

        /* Responsividade */
        @media (max-width: 768px) {
            .hero h1 { font-size: 2rem; }
            .new-price { font-size: 3rem; }
            .step { margin-bottom: 40px; }
        }
    </style>
</head>
<body>

    <!-- HERO SECTION -->
    <header class="hero">
        <div class="container">
            <span class="badge"><i class="fas fa-bolt"></i> ACESSO IMEDIATO</span>
            <h1>Descubra o <span>Método Caseiro</span> que Está Ajudando Pessoas a Perder Peso Sem Academia</h1>
            <p>Um guia simples com estratégias práticas de alimentação e exercícios rápidos para ajudar você a emagrecer de forma saudável.</p>
            
            <div class="hero-content">
                <img src="https://images.unsplash.com/photo-1517836357463-d25dfeac3438?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Transformação Corporal" class="hero-image">
                <a href="#checkout" class="btn-cta">QUERO EMAGRECER AGORA</a>
            </div>
        </div>
    </header>

    <!-- PROBLEMA + SOLUÇÃO -->
    <section class="problem-solution">
        <div class="container">
            <div class="section-title">
                <h2>Cansado de dietas restritivas que não funcionam?</h2>
                <p>Nós entendemos a sua frustração. Emagrecer não precisa ser um sofrimento.</p>
            </div>
            <div class="problem-grid">
                <div class="card-simple">
                    <h3><i class="fas fa-times-circle" style="color:#e74c3c"></i> Dietas Complicadas</h3>
                    <p>Esqueça receitas com ingredientes caros e difíceis de encontrar no mercado.</p>
                </div>
                <div class="card-simple">
                    <h3><i class="fas fa-clock" style="color:#e74c3c"></i> Falta de Tempo</h3>
                    <p>Não precisa passar horas na academia. Nosso método foca em eficiência.</p>
                </div>
                <div class="card-simple">
                    <h3><i class="fas fa-check-circle" style="color:var(--primary)"></i> A Solução Simples</h3>
                    <p>O eBook foi criado para quem busca resultados reais com uma rotina que cabe no dia a dia.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- BENEFÍCIOS -->
    <section class="benefits">
        <div class="container">
            <div class="section-title">
                <h2>O Que Você Vai Conquistar</h2>
            </div>
            <div class="benefits-grid">
                <div class="benefit-card">
                    <i class="fas fa-home"></i>
                    <h3>Emagrecer em Casa</h3>
                    <p>Método 100% focado em resultados que você obtém no conforto do seu lar.</p>
                </div>
                <div class="benefit-card">
                    <i class="fas fa-utensils"></i>
                    <h3>Cardápio Fácil</h3>
                    <p>Sugestões de refeições simples, saborosas e que saciam a fome.</p>
                </div>
                <div class="benefit-card">
                    <i class="fas fa-running"></i>
                    <h3>Treinos de 10 Min</h3>
                    <p>Exercícios de alta intensidade para acelerar a queima de gordura rápido.</p>
                </div>
                <div class="benefit-card">
                    <i class="fas fa-fire"></i>
                    <h3>Metabolismo Ativo</h3>
                    <p>Estratégias para manter seu corpo queimando calorias mesmo em repouso.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- COMO FUNCIONA -->
    <section class="how-it-works">
        <div class="container">
            <div class="section-title">
                <h2>Como Funciona?</h2>
            </div>
            <div class="steps-container">
                <div class="step">
                    <div class="step-number">1</div>
                    <h3>Compre e Receba</h3>
                    <p>O acesso é imediato após a confirmação do pagamento no seu e-mail.</p>
                </div>
                <div class="step">
                    <div class="step-number">2</div>
                    <h3>Siga o Plano</h3>
                    <p>Leia o eBook e aplique as estratégias passo a passo no seu ritmo.</p>
                </div>
                <div class="step">
                    <div class="step-number">3</div>
                    <h3>Veja os Resultados</h3>
                    <p>Sinta a diferença na balança e nas suas roupas logo nas primeiras semanas.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- DEPOIMENTOS -->
    <section class="testimonials">
        <div class="container">
            <div class="section-title">
                <h2>Quem já aprovou o método</h2>
            </div>
            <div class="testimonial-grid">
                <div class="testimonial-card">
                    <div class="stars">
                        <i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i>
                    </div>
                    <p>"Finalmente consegui perder os 5kg que me incomodavam há anos. O plano alimentar é muito fácil!"</p>
                    <div class="user-info">
                        <img src="https://i.pravatar.cc/150?u=ana" alt="Ana Silva">
                        <div>
                            <strong>Ana Silva</strong>
                            <p style="font-size: 0.8rem;">Perdeu 7kg em 30 dias</p>
                        </div>
                    </div>
                </div>
                <div class="testimonial-card">
                    <div class="stars">
                        <i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i>
                    </div>
                    <p>"Os treinos de 10 minutos são incríveis. Faço antes de ir trabalhar e já sinto muito mais energia."</p>
                    <div class="user-info">
                        <img src="https://i.pravatar.cc/150?u=carlos" alt="Carlos Souza">
                        <div>
                            <strong>Carlos Souza</strong>
                            <p style="font-size: 0.8rem;">Eliminou a barriga</p>
                        </div>
                    </div>
                </div>
                <div class="testimonial-card">
                    <div class="stars">
                        <i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i>
                    </div>
                    <p>"O que eu mais gostei foi a lista de compras. Economizei no mercado e estou comendo melhor."</p>
                    <div class="user-info">
                        <img src="https://i.pravatar.cc/150?u=julia" alt="Julia Lopes">
                        <div>
                            <strong>Julia Lopes</strong>
                            <p style="font-size: 0.8rem;">Mais disposição</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- O QUE VOCÊ VAI RECEBER -->
    <section class="what-you-get">
        <div class="container">
            <div class="section-title">
                <h2>O que você vai receber hoje:</h2>
            </div>
            <ul class="checklist">
                <li><i class="fas fa-check-circle"></i> eBook completo de emagrecimento (PDF)</li>
                <li><i class="fas fa-check-circle"></i> Plano alimentar simples e econômico</li>
                <li><i class="fas fa-check-circle"></i> Guia de exercícios rápidos para fazer em casa</li>
                <li><i class="fas fa-check-circle"></i> Estratégias para perder gordura abdominal</li>
                <li><i class="fas fa-check-circle"></i> BÔNUS: Lista de compras inteligente</li>
            </ul>
        </div>
    </section>

    <!-- OFERTA (CHECKOUT) -->
    <section class="container" id="checkout">
        <div class="offer">
            <div class="section-title">
                <h2 style="color: white;">OFERTA EXCLUSIVA</h2>
                <p style="color: rgba(255,255,255,0.9)">Aproveite esta promoção por tempo limitado!</p>
            </div>
            <div class="price-container">
                <span class="old-price">De R$ 47,00</span>
                <span class="new-price">R$ 9,99</span>
                <p>Ou 1x no cartão ou Pix</p>
            </div>
            <button class="btn-cta" onclick="alert('Redirecionando para o Checkout Seguro...')">COMPRAR AGORA</button>
            <p style="margin-top: 20px; font-size: 0.8rem;"><i class="fas fa-shield-alt"></i> Pagamento 100% Seguro</p>
        </div>
    </section>

    <!-- GARANTIA -->
    <section class="guarantee">
        <div class="container">
            <img src="https://cdn-icons-png.flaticon.com/512/3514/3514532.png" alt="Selo de Garantia">
            <h3>Garantia Incondicional de 7 Dias</h3>
            <p>Se você não ficar satisfeito com o conteúdo, pode pedir o reembolso integral dentro de 7 dias. O seu risco é zero.</p>
        </div>
    </section>

    <!-- FAQ -->
    <section class="faq">
        <div class="container">
            <div class="section-title">
                <h2>Dúvidas Frequentes</h2>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">Funciona mesmo? <i class="fas fa-chevron-down"></i></div>
                <div class="faq-answer">Sim! O método é baseado em princípios de déficit calórico e exercícios que aceleram o metabolismo, comprovados cientificamente.</div>
            </div>

            <div class="faq-item">
                <div class="faq-question">Preciso fazer academia? <i class="fas fa-chevron-down"></i></div>
                <div class="faq-answer">Não. Todo o material foi desenvolvido para ser feito em casa, sem necessidade de equipamentos caros.</div>
            </div>

            <div class="faq-item">
                <div class="faq-question">Em quanto tempo vejo resultados? <i class="fas fa-chevron-down"></i></div>
                <div class="faq-answer">Muitos alunos relatam perda de peso já na primeira semana, mas os resultados variam de acordo com a dedicação individual.</div>
            </div>

            <div class="faq-item">
                <div class="faq-question">Como recebo o material? <i class="fas fa-chevron-down"></i></div>
                <div class="faq-answer">Imediatamente após a confirmação do pagamento, você receberá um link de download no seu e-mail.</div>
            </div>

            <div class="faq-item">
                <div class="faq-question">O pagamento é seguro? <i class="fas fa-chevron-down"></i></div>
                <div class="faq-answer">Sim, utilizamos as maiores plataformas de pagamento do Brasil para garantir total segurança dos seus dados.</div>
            </div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer>
        <div class="container">
            <div class="footer-links">
                <a href="#">Política de Privacidade</a> | 
                <a href="#">Termos de Uso</a> | 
                <a href="#">Contato</a>
            </div>
            <p>&copy; 2023 Método Emagrecimento Saudável. Todos os direitos reservados.</p>
            <p style="margin-top: 15px; font-size: 0.7rem; opacity: 0.7;">
                AVISO LEGAL: Os resultados podem variar de pessoa para pessoa. Este produto não substitui o acompanhamento médico ou nutricional.
            </p>
        </div>
    </footer>

    <!-- SCRIPT -->
    <script>
        // Accordion FAQ
        const faqItems = document.querySelectorAll('.faq-item');
        
        faqItems.forEach(item => {
            const question = item.querySelector('.faq-question');
            question.addEventListener('click', () => {
                const isActive = item.classList.contains('active');
                
                // Fecha todos os outros
                faqItems.forEach(otherItem => otherItem.classList.remove('active'));
                
                // Abre o clicado se não estava ativo
                if (!isActive) {
                    item.classList.add('active');
                }
            });
        });

        // Smooth Scroll para links internos
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
    </script>
</body>
</html>
