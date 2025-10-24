<!DOCTYPE html>
<html lang="pt-BR" class="h-full">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Encantarte - Cestas Personalizadas</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'chocolate': '#2D1810',
                        'chocolate-light': '#4A2C1A',
                        'cream': '#F8F5F0',
                        'cream-dark': '#E8E0D0',
                        'gold': '#C9A961',
                        'gold-muted': '#A68B47',
                        'gold-light': '#E5D4A1'
                    },
                    fontFamily: {
                        'serif': ['Georgia', 'serif'],
                        'sans': ['Inter', 'system-ui', 'sans-serif']
                    }
                }
            }
        }
    </script>
    <style>
        body {
            box-sizing: border-box;
        }
        .luxury-texture {
            background-image: 
                radial-gradient(circle at 20% 80%, rgba(201, 169, 97, 0.08) 0%, transparent 50%),
                radial-gradient(circle at 80% 20%, rgba(45, 24, 16, 0.05) 0%, transparent 50%),
                linear-gradient(180deg, #F8F5F0 0%, #E8E0D0 100%);
        }
        .subtle-pattern {
            background-image: 
                linear-gradient(45deg, rgba(45, 24, 16, 0.02) 25%, transparent 25%),
                linear-gradient(-45deg, rgba(45, 24, 16, 0.02) 25%, transparent 25%),
                linear-gradient(45deg, transparent 75%, rgba(45, 24, 16, 0.02) 75%),
                linear-gradient(-45deg, transparent 75%, rgba(45, 24, 16, 0.02) 75%);
            background-size: 30px 30px;
            background-position: 0 0, 0 15px, 15px -15px, -15px 0px;
        }
        .hero-overlay {
            background: linear-gradient(135deg, rgba(45, 24, 16, 0.85) 0%, rgba(74, 44, 26, 0.75) 100%);
        }
        .elegant-card {
            backdrop-filter: blur(10px);
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .elegant-card:hover {
            transform: translateY(-12px);
            box-shadow: 0 32px 64px -12px rgba(45, 24, 16, 0.2);
        }
        .product-card {
            transition: all 0.3s ease;
        }
        .product-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 40px rgba(45, 24, 16, 0.15);
        }
        .gold-accent {
            background: linear-gradient(135deg, #C9A961 0%, #E5D4A1 50%, #C9A961 100%);
        }
        .text-shadow {
            text-shadow: 2px 2px 4px rgba(45, 24, 16, 0.3);
        }
        .selection-card {
            transition: all 0.3s ease;
            cursor: pointer;
        }
        .selection-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(45, 24, 16, 0.15);
        }
        .selection-card.selected {
            border-color: #C9A961;
            background-color: rgba(201, 169, 97, 0.1);
        }
        .product-image {
            width: 100%;
            height: 200px;
            object-fit: cover;
            background-color: #F8F5F0;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #4A2C1A;
            font-size: 14px;
            text-align: center;
        }
    </style>
</head>
<body class="h-full luxury-texture font-sans">
    <!-- Header -->
    <header class="bg-chocolate text-cream shadow-2xl relative">
        <div class="absolute inset-0 subtle-pattern opacity-20"></div>
        <nav class="container mx-auto px-6 py-6 relative z-10">
            <div class="flex justify-between items-center">
                <div class="flex items-center space-x-4">
                    <!-- SUBSTITUA "SUA_LOGO_AQUI.png" pelo link da sua logo -->
                    <img src="SUA_LOGO_AQUI.png" alt="Encantarte Logo" class="h-12 w-auto" onerror="this.style.display='none';">
                    <div>
                        <h1 class="text-3xl font-serif font-bold text-gold tracking-wide">Encantarte</h1>
                        <p class="text-sm text-cream opacity-80 tracking-widest uppercase">Cestas Personalizadas</p>
                    </div>
                </div>
                <div class="hidden md:flex space-x-8">
                    <a href="#linhas" class="text-cream hover:text-gold transition-colors font-medium tracking-wide">Nossas Linhas</a>
                    <a href="#produtos-prontos" class="text-cream hover:text-gold transition-colors font-medium tracking-wide">Encanto Pronto</a>
                    <a href="#sob-medida" class="text-cream hover:text-gold transition-colors font-medium tracking-wide">Sob Medida</a>
                    <a href="#contato" class="text-cream hover:text-gold transition-colors font-medium tracking-wide">Contato</a>
                </div>
            </div>
        </nav>
    </header>

    <main>
        <!-- Banner de Herói -->
        <section class="relative min-h-screen flex items-center justify-center overflow-hidden">
            <div class="absolute inset-0 bg-gradient-to-br from-chocolate via-chocolate-light to-chocolate"></div>
            <div class="absolute inset-0 hero-overlay"></div>
            <div class="absolute inset-0 subtle-pattern opacity-10"></div>
            
            <div class="relative z-10 text-center px-6 max-w-5xl mx-auto">
                <h2 class="text-5xl md:text-7xl font-serif font-bold text-cream mb-8 leading-tight text-shadow">
                    Transformamos sentimentos em 
                    <span class="text-gold">presentes inesquecíveis</span>
                </h2>
                <p class="text-xl md:text-2xl text-cream opacity-90 mb-12 max-w-3xl mx-auto font-light leading-relaxed">
                    Cada cesta é uma obra de arte artesanal, criada com curadoria sensível e atenção aos detalhes que fazem a diferença
                </p>
                <button onclick="document.getElementById('produtos-prontos').scrollIntoView({behavior: 'smooth'})" class="gold-accent text-chocolate px-12 py-5 rounded-none text-lg font-semibold transition-all duration-300 transform hover:scale-105 shadow-2xl tracking-wide uppercase">
                    Descubra a Cesta Perfeita
                </button>
            </div>
        </section>

        <!-- Seção Nossas Linhas -->
        <section id="linhas" class="py-20 px-6">
            <div class="container mx-auto">
                <div class="text-center mb-16">
                    <h3 class="text-5xl font-serif font-bold text-chocolate mb-6">Nossas Linhas</h3>
                    <div class="w-24 h-1 bg-gold mx-auto mb-6"></div>
                    <p class="text-xl text-chocolate-light max-w-3xl mx-auto font-light leading-relaxed">
                        Duas filosofias distintas para momentos únicos: a praticidade do pronto e a exclusividade do personalizado
                    </p>
                </div>

                <div class="grid lg:grid-cols-2 gap-12 max-w-7xl mx-auto">
                    <!-- Encanto Pronto -->
                    <div class="bg-white rounded-none shadow-2xl overflow-hidden elegant-card border-l-4 border-chocolate">
                        <div class="relative h-80 bg-gradient-to-br from-cream to-cream-dark flex items-center justify-center">
                            <div class="absolute inset-0 subtle-pattern opacity-30"></div>
                            <div class="relative z-10 text-center">
                                <div class="w-20 h-20 bg-chocolate rounded-full flex items-center justify-center mx-auto mb-4">
                                    <svg class="w-10 h-10 text-gold" fill="currentColor" viewBox="0 0 24 24">
                                        <path d="M12 2L13.09 8.26L20 9L13.09 9.74L12 16L10.91 9.74L4 9L10.91 8.26L12 2Z"/>
                                    </svg>
                                </div>
                                <h4 class="text-3xl font-serif font-bold text-chocolate mb-2">Encanto Pronto</h4>
                                <p class="text-chocolate-light font-medium tracking-wide">21 Cestas Exclusivas</p>
                            </div>
                        </div>
                        <div class="p-10">
                            <p class="text-chocolate-light mb-8 leading-relaxed text-lg font-light">
                                21 cestas exclusivas já montadas com curadoria sensível e temáticas especiais. 
                                Produtos artesanais selecionados, apresentação impecável e entrega imediata.
                            </p>
                            <div class="grid grid-cols-2 gap-4 mb-8">
                                <div class="text-center p-4 bg-cream rounded-none">
                                    <h5 class="font-semibold text-chocolate mb-1">21 Opções Únicas</h5>
                                    <p class="text-sm text-chocolate-light">Pronta entrega</p>
                                </div>
                                <div class="text-center p-4 bg-cream rounded-none">
                                    <h5 class="font-semibold text-chocolate mb-1">Curadoria Especial</h5>
                                    <p class="text-sm text-chocolate-light">Temas exclusivos</p>
                                </div>
                            </div>
                            <button onclick="document.getElementById('produtos-prontos').scrollIntoView({behavior: 'smooth'})" class="w-full bg-chocolate text-cream py-4 rounded-none font-semibold hover:bg-chocolate-light transition-colors tracking-wide uppercase">
                                Ver Todas as Cestas
                            </button>
                        </div>
                    </div>

                    <!-- Sob Medida -->
                    <div class="bg-white rounded-none shadow-2xl overflow-hidden elegant-card border-l-4 border-gold">
                        <div class="relative h-80 bg-gradient-to-br from-gold-light to-gold flex items-center justify-center">
                            <div class="absolute inset-0 subtle-pattern opacity-20"></div>
                            <div class="relative z-10 text-center">
                                <div class="w-20 h-20 bg-chocolate rounded-full flex items-center justify-center mx-auto mb-4">
                                    <svg class="w-10 h-10 text-gold" fill="currentColor" viewBox="0 0 24 24">
                                        <path d="M12 2C13.1 2 14 2.9 14 4C14 5.1 13.1 6 12 6C10.9 6 10 5.1 10 4C10 2.9 10.9 2 12 2ZM21 9V7L15 1H5C3.9 1 3 1.9 3 3V21C3 22.1 3.9 23 5 23H19C20.1 23 21 22.1 21 21V9ZM19 9H14V4H5V21H19V9Z"/>
                                    </svg>
                                </div>
                                <h4 class="text-3xl font-serif font-bold text-chocolate mb-2">Sob Medida</h4>
                                <p class="text-chocolate font-medium tracking-wide">Crie a Sua</p>
                            </div>
                        </div>
                        <div class="p-10">
                            <p class="text-chocolate-light mb-8 leading-relaxed text-lg font-light">
                                <strong>Desenhe um presente verdadeiramente único.</strong> Nossa expertise artesanal 
                                transforma sua intenção em uma cesta exclusiva, onde cada elemento conta sua história.
                            </p>
                            <div class="grid grid-cols-2 gap-4 mb-8">
                                <div class="text-center p-4 bg-gold bg-opacity-10 rounded-none">
                                    <h5 class="font-semibold text-chocolate mb-1">Personalização Total</h5>
                                    <p class="text-sm text-chocolate-light">Sua visão realizada</p>
                                </div>
                                <div class="text-center p-4 bg-gold bg-opacity-10 rounded-none">
                                    <h5 class="font-semibold text-chocolate mb-1">Consultoria Exclusiva</h5>
                                    <p class="text-sm text-chocolate-light">Acompanhamento dedicado</p>
                                </div>
                            </div>
                            <button onclick="document.getElementById('sob-medida').scrollIntoView({behavior: 'smooth'})" class="w-full bg-gold text-chocolate py-4 rounded-none font-semibold hover:bg-gold-muted transition-colors tracking-wide uppercase">
                                Iniciar Projeto
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Seção Produtos Encanto Pronto -->
        <section id="produtos-prontos" class="py-20 px-6 bg-cream">
            <div class="container mx-auto">
                <div class="text-center mb-16">
                    <h3 class="text-5xl font-serif font-bold text-chocolate mb-6">Linha Encanto Pronto</h3>
                    <div class="w-24 h-1 bg-gold mx-auto mb-6"></div>
                    <p class="text-xl text-chocolate-light max-w-3xl mx-auto font-light leading-relaxed">
                        21 cestas exclusivas prontas para encantar. Cada uma com sua personalidade única e curadoria especial.
                    </p>
                </div>

                <div class="grid md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-8 max-w-7xl mx-auto">
                    <!-- Produto 1 - Cesta Aurora -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <!-- SUBSTITUA pelo link da foto da Cesta Aurora -->
                            <img src="FOTO_CESTA_AURORA.jpg" alt="Cesta Aurora" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Aurora</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Aurora</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Desperte com sabores únicos nesta cesta matinal especial.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 45,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 2 - Cesta Doce Despertar -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_DOCE_DESPERTAR.jpg" alt="Cesta Doce Despertar" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Doce Despertar</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Doce Despertar</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Doçura e carinho para começar o dia com alegria.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 55,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 3 - Cesta Manhã Especial -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_MANHA_ESPECIAL.jpg" alt="Cesta Manhã Especial" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Manhã Especial</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Manhã Especial</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Uma manhã única com sabores selecionados especialmente.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 65,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 4 - Cesta Energia Matinal -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_ENERGIA_MATINAL.jpg" alt="Cesta Energia Matinal" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Energia Matinal</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Energia Matinal</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Energia e vitalidade para começar o dia com disposição.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 58,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 5 - Cesta Romântica -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_ROMANTICA.jpg" alt="Cesta Romântica" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Romântica</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Romântica</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Momentos especiais a dois com muito amor e carinho.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 75,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 6 - Cesta Família -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_FAMILIA.jpg" alt="Cesta Família" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Família</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Família</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">União e alegria para compartilhar em família.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 85,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 7 - Cesta Gourmet -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_GOURMET.jpg" alt="Cesta Gourmet" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Gourmet</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Gourmet</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Sabores refinados para paladares exigentes.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 95,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 8 - Cesta Tradicional -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_TRADICIONAL.jpg" alt="Cesta Tradicional" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Tradicional</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Tradicional</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Clássicos atemporais que nunca saem de moda.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 52,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 9 - Cesta Delícia -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_DELICIA.jpg" alt="Cesta Delícia" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Delícia</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Delícia</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Pura delícia em cada item cuidadosamente selecionado.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 48,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 10 - Cesta Carinho -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_CARINHO.jpg" alt="Cesta Carinho" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Carinho</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Carinho</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Demonstre seu carinho com esta cesta especial.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 42,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 11 - Cesta Alegria -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_ALEGRIA.jpg" alt="Cesta Alegria" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Alegria</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Alegria</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Espalhe alegria com esta cesta colorida e saborosa.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 50,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 12 - Cesta Harmonia -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_HARMONIA.jpg" alt="Cesta Harmonia" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Harmonia</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Harmonia</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Equilíbrio perfeito de sabores e texturas.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 62,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 13 - Cesta Encanto -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_ENCANTO.jpg" alt="Cesta Encanto" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Encanto</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Encanto</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Encante com esta seleção especial de produtos.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 68,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 14 - Cesta Gratidão -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_GRATIDAO.jpg" alt="Cesta Gratidão" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Gratidão</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Gratidão</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Expresse sua gratidão de forma especial.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 55,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 15 - Cesta Celebração -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_CELEBRACAO.jpg" alt="Cesta Celebração" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Celebração</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Celebração</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Para celebrar momentos únicos e especiais.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 78,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 16 - Cesta Nostalgia -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_NOSTALGIA.jpg" alt="Cesta Nostalgia" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Nostalgia</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Nostalgia</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Sabores que despertam memórias afetivas.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 60,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 17 - Cesta Bem-Estar -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_BEM_ESTAR.jpg" alt="Cesta Bem-Estar" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Bem-Estar</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Bem-Estar</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Cuidado e bem-estar em cada produto selecionado.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 72,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 18 - Cesta Aconchego -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_ACONCHEGO.jpg" alt="Cesta Aconchego" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Aconchego</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Aconchego</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Aconchego e conforto para momentos especiais.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 58,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 19 - Cesta Inspiração -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_INSPIRACAO.jpg" alt="Cesta Inspiração" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Inspiração</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Inspiração</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Inspire e seja inspirado com esta seleção única.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 65,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 20 - Cesta Serenidade -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_SERENIDADE.jpg" alt="Cesta Serenidade" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Serenidade</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Serenidade</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Tranquilidade e paz em cada item escolhido.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 54,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>

                    <!-- Produto 21 - Cesta Plenitude -->
                    <div class="bg-white shadow-xl overflow-hidden product-card border border-cream-dark">
                        <div class="product-image">
                            <img src="FOTO_CESTA_PLENITUDE.jpg" alt="Cesta Plenitude" class="w-full h-full object-cover" onerror="this.outerHTML='<div class=&quot;product-image&quot;>Adicionar foto da<br>Cesta Plenitude</div>';">
                        </div>
                        <div class="p-6">
                            <h4 class="text-xl font-serif font-bold text-chocolate mb-2">Cesta Plenitude</h4>
                            <p class="text-chocolate-light text-sm mb-4 leading-relaxed">Completude e satisfação em cada detalhe.</p>
                            <div class="text-2xl font-bold text-gold mb-4">R$ 88,00</div>
                            <button class="w-full bg-chocolate text-cream py-2 rounded-none font-semibold hover:bg-chocolate-light transition-colors text-sm">
                                Solicitar Orçamento
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Seção Sob Medida Detalhada -->
        <section id="sob-medida" class="py-20 px-6">
            <div class="container mx-auto max-w-5xl">
                <div class="text-center mb-16">
                    <h3 class="text-5xl font-serif font-bold text-chocolate mb-6">Consultoria Personalizada</h3>
                    <div class="w-24 h-1 bg-gold mx-auto mb-6"></div>
                    <p class="text-xl text-chocolate-light max-w-3xl mx-auto font-light leading-relaxed">
                        Compartilhe sua visão e criaremos uma experiência única e memorável
                    </p>
                </div>

                <div class="bg-white shadow-2xl p-12 border border-gold border-opacity-20">
                    <form class="space-y-12">
                        <!-- Tipo de Cesta -->
                        <div>
                            <h4 class="text-2xl font-serif font-semibold text-chocolate mb-6">Selecione o Estilo</h4>
                            <div class="grid md:grid-cols-3 gap-6">
                                <div class="selection-card border-2 border-cream-dark p-6 text-center">
                                    <div class="w-16 h-16 bg-chocolate rounded-full flex items-center justify-center mx-auto mb-4">
                                        <svg class="w-8 h-8 text-gold" fill="currentColor" viewBox="0 0 24 24">
                                            <path d="M12 21.35L10.55 20.03C5.4 15.36 2 12.27 2 8.5C2 5.41 4.42 3 7.5 3C9.24 3 10.91 3.81 12 5.08C13.09 3.81 14.76 3 16.5 3C19.58 3 22 5.41 22 8.5C22 12.27 18.6 15.36 13.45 20.03L12 21.35Z"/>
                                        </svg>
                                    </div>
                                    <h5 class="font-semibold text-chocolate mb-2">Cesta Coração</h5>
                                    <p class="text-sm text-chocolate-light">Para momentos especiais e declarações de afeto</p>
                                </div>
                                <div class="selection-card border-2 border-cream-dark p-6 text-center">
                                    <div class="w-16 h-16 bg-chocolate rounded-full flex items-center justify-center mx-auto mb-4">
                                        <svg class="w-8 h-8 text-gold" fill="currentColor" viewBox="0 0 24 24">
                                            <path d="M7 4V2C7 1.45 7.45 1 8 1H16C16.55 1 17 1.45 17 2V4H20C20.55 4 21 4.45 21 5S20.55 6 20 6H19V19C19 20.1 18.1 21 17 21H7C5.9 21 5 20.1 5 19V6H4C3.45 6 3 5.55 3 5S3.45 4 4 4H7Z"/>
                                        </svg>
                                    </div>
                                    <h5 class="font-semibold text-chocolate mb-2">Vime Clássica</h5>
                                    <p class="text-sm text-chocolate-light">Elegância tradicional e sofisticação atemporal</p>
                                </div>
                                <div class="selection-card border-2 border-cream-dark p-6 text-center">
                                    <div class="w-16 h-16 bg-chocolate rounded-full flex items-center justify-center mx-auto mb-4">
                                        <svg class="w-8 h-8 text-gold" fill="currentColor" viewBox="0 0 24 24">
                                            <path d="M12 2L2 7L12 12L22 7L12 2ZM2 17L12 22L22 17M2 12L12 17L22 12"/>
                                        </svg>
                                    </div>
                                    <h5 class="font-semibold text-chocolate mb-2">Bambu Sustentável</h5>
                                    <p class="text-sm text-chocolate-light">Consciência ambiental com design contemporâneo</p>
                                </div>
                            </div>
                        </div>

                        <!-- Propósito -->
                        <div>
                            <h4 class="text-2xl font-serif font-semibold text-chocolate mb-6">Ocasião Especial</h4>
                            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-4">
                                <div class="selection-card bg-cream p-4 text-center border border-cream-dark">
                                    <h5 class="font-medium text-chocolate">Celebração de Aniversário</h5>
                                </div>
                                <div class="selection-card bg-cream p-4 text-center border border-cream-dark">
                                    <h5 class="font-medium text-chocolate">Chá de Bebê</h5>
                                </div>
                                <div class="selection-card bg-cream p-4 text-center border border-cream-dark">
                                    <h5 class="font-medium text-chocolate">Agradecimento Especial</h5>
                                </div>
                                <div class="selection-card bg-cream p-4 text-center border border-cream-dark">
                                    <h5 class="font-medium text-chocolate">Homenagem Afetiva</h5>
                                </div>
                                <div class="selection-card bg-cream p-4 text-center border border-cream-dark">
                                    <h5 class="font-medium text-chocolate">Chá de Casa Nova</h5>
                                </div>
                                <div class="selection-card bg-cream p-4 text-center border border-cream-dark">
                                    <h5 class="font-medium text-chocolate">Momento Romântico</h5>
                                </div>
                            </div>
                        </div>

                        <!-- Orçamento -->
                        <div>
                            <label for="budget" class="block text-2xl font-serif font-semibold text-chocolate mb-4">Investimento Desejado</label>
                            <div class="relative max-w-md">
                                <span class="absolute left-4 top-4 text-chocolate-light font-medium">R$</span>
                                <input type="number" id="budget" placeholder="250,00" class="w-full pl-12 pr-6 py-4 border-2 border-cream-dark focus:border-gold focus:outline-none text-chocolate text-lg">
                            </div>
                            <p class="text-chocolate-light mt-3 font-light">Nossos projetos personalizados iniciam a partir de R$ 120,00</p>
                        </div>

                        <!-- Mensagem Especial -->
                        <div>
                            <label for="message" class="block text-2xl font-serif font-semibold text-chocolate mb-4">Compartilhe Sua História</label>
                            <textarea id="message" rows="6" placeholder="Descreva o momento especial, a pessoa que receberá o presente, suas preferências e qualquer detalhe que considere importante para criarmos algo verdadeiramente único..." class="w-full px-6 py-4 border-2 border-cream-dark focus:border-gold focus:outline-none text-chocolate resize-none text-lg leading-relaxed"></textarea>
                        </div>

                        <!-- Botão -->
                        <div class="text-center pt-8">
                            <button type="submit" class="gold-accent text-chocolate px-16 py-5 text-lg font-semibold transition-all duration-300 transform hover:scale-105 shadow-xl tracking-wide uppercase">
                                Solicitar Consultoria Personalizada
                            </button>
                        </div>
                    </form>
                </div>
            </div>
        </section>
    </main>

    <!-- Rodapé -->
    <footer id="contato" class="bg-chocolate text-cream py-16">
        <div class="container mx-auto px-6">
            <div class="text-center">
                <div class="flex justify-center items-center space-x-4 mb-8">
                    <!-- SUBSTITUA "SUA_LOGO_AQUI.png" pelo link da sua logo -->
                    <img src="SUA_LOGO_AQUI.png" alt="Encantarte Logo" class="h-10 w-auto" onerror="this.style.display='none';">
                    <div>
                        <h3 class="text-3xl font-serif font-bold text-gold">Encantarte</h3>
                        <p class="text-sm opacity-80 tracking-widest uppercase">Cestas Personalizadas</p>
                    </div>
                </div>
                
                <p class="text-xl mb-12 max-w-3xl mx-auto opacity-90 font-light leading-relaxed">
                    Transformamos seus sentimentos em presentes únicos e inesquecíveis através da arte artesanal
                </p>

                <!-- Redes Sociais -->
                <div class="flex justify-center space-x-8 mb-12">
                    <a href="#" class="w-12 h-12 bg-chocolate-light rounded-full flex items-center justify-center hover:bg-gold hover:text-chocolate transition-colors">
                        <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M24 4.557c-.883.392-1.832.656-2.828.775 1.017-.609 1.798-1.574 2.165-2.724-.951.564-2.005.974-3.127 1.195-.897-.957-2.178-1.555-3.594-1.555-3.179 0-5.515 2.966-4.797 6.045-4.091-.205-7.719-2.165-10.148-5.144-1.29 2.213-.669 5.108 1.523 6.574-.806-.026-1.566-.247-2.229-.616-.054 2.281 1.581 4.415 3.949 4.89-.693.188-1.452.232-2.224.084.626 1.956 2.444 3.379 4.6 3.419-2.07 1.623-4.678 2.348-7.29 2.04 2.179 1.397 4.768 2.212 7.548 2.212 9.142 0 14.307-7.721 13.995-14.646.962-.695 1.797-1.562 2.457-2.549z"/>
                        </svg>
                    </a>
                    <a href="#" class="w-12 h-12 bg-chocolate-light rounded-full flex items-center justify-center hover:bg-gold hover:text-chocolate transition-colors">
                        <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M12.017 0C5.396 0 .029 5.367.029 11.987c0 5.079 3.158 9.417 7.618 11.174-.105-.949-.199-2.403.041-3.439.219-.937 1.406-5.957 1.406-5.957s-.359-.72-.359-1.781c0-1.663.967-2.911 2.168-2.911 1.024 0 1.518.769 1.518 1.688 0 1.029-.653 2.567-.992 3.992-.285 1.193.6 2.165 1.775 2.165 2.128 0 3.768-2.245 3.768-5.487 0-2.861-2.063-4.869-5.008-4.869-3.41 0-5.409 2.562-5.409 5.199 0 1.033.394 2.143.889 2.741.099.12.112.225.085.345-.09.375-.293 1.199-.334 1.363-.053.225-.172.271-.402.165-1.495-.69-2.433-2.878-2.433-4.646 0-3.776 2.748-7.252 7.92-7.252 4.158 0 7.392 2.967 7.392 6.923 0 4.135-2.607 7.462-6.233 7.462-1.214 0-2.357-.629-2.75-1.378l-.748 2.853c-.271 1.043-1.002 2.35-1.492 3.146C9.57 23.812 10.763 24.009 12.017 24.009c6.624 0 11.99-5.367 11.99-11.988C24.007 5.367 18.641.001.012.001z"/>
                        </svg>
                    </a>
                    <a href="#" class="w-12 h-12 bg-chocolate-light rounded-full flex items-center justify-center hover:bg-gold hover:text-chocolate transition-colors">
                        <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/>
                        </svg>
                    </a>
                </div>

                <!-- WhatsApp -->
                <div class="inline-flex items-center space-x-4 bg-green-600 hover:bg-green-700 text-white px-8 py-4 transition-colors cursor-pointer mb-12">
                    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                        <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893A11.821 11.821 0 0020.885 3.488"/>
                    </svg>
                    <span class="font-semibold tracking-wide">Fale Conosco no WhatsApp</span>
                </div>

                <div class="border-t border-chocolate-light pt-8 opacity-60">
                    <p class="font-light">&copy; 2024 Encantarte - Cestas Personalizadas. Todos os direitos reservados.</p>
                </div>
            </div>
        </div>
    </footer>

    <script>
        // Smooth scrolling para links internos
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Sistema de seleção para cards
        function setupSelectionCards() {
            document.querySelectorAll('.selection-card').forEach(card => {
                card.addEventListener('click', function() {
                    // Remove seleção de cards do mesmo grupo
                    const parent = this.closest('div[class*="grid"]');
                    parent.querySelectorAll('.selection-card').forEach(sibling => {
                        sibling.classList.remove('selected');
                    });
                    
                    // Adiciona seleção ao card clicado
                    this.classList.add('selected');
                });
            });
        }

        // Formulário de orçamento
        document.querySelector('form').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const button = this.querySelector('button[type="submit"]');
            const originalText = button.textContent;
            
            button.textContent = 'Enviando Solicitação...';
            button.disabled = true;
            button.classList.add('opacity-75');
            
            setTimeout(() => {
                button.textContent = 'Solicitação Enviada com Sucesso';
                button.classList.remove('gold-accent');
                button.classList.add('bg-green-600', 'text-white');
                
                setTimeout(() => {
                    button.textContent = originalText;
                    button.disabled = false;
                    button.classList.remove('opacity-75', 'bg-green-600', 'text-white');
                    button.classList.add('gold-accent');
                    this.reset();
                    
                    // Remove seleções
                    document.querySelectorAll('.selection-card.selected').forEach(card => {
                        card.classList.remove('selected');
                    });
                }, 3000);
            }, 2000);
        });

        // Inicializar funcionalidades
        setupSelectionCards();

        // Efeito parallax sutil no hero
        window.addEventListener('scroll', () => {
            const scrolled = window.pageYOffset;
            const hero = document.querySelector('section');
            if (hero) {
                hero.style.transform = `translateY(${scrolled * 0.5}px)`;
            }
        });
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'993d2b39506e1433',t:'MTc2MTM0NzY0OS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
