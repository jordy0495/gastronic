<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gastronic - Gastronomía y Recetas Nicaragüenses</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&family=Playfair+Display:ital,wght@0,600;0,800;1,400&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Plus Jakarta Sans', 'sans-serif'],
                        serif: ['Playfair Display', 'serif'],
                    },
                    colors: {
                        nica: {
                            blue: '#0055A5',
                            gold: '#D4AF37',
                            terracotta: '#C85A32',
                            amber: '#E67E22',
                            warmBg: '#FAF7F2',
                            darkBg: '#12161A',
                            cardDark: '#1E242B'
                        }
                    }
                }
            }
        }
    </script>
    <style>
        .glass-header {
            background: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(12px);
        }
        .dark .glass-header {
            background: rgba(18, 22, 26, 0.85);
            backdrop-filter: blur(12px);
        }
        .recipe-card-hover {
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .recipe-card-hover:hover {
            transform: translateY(-6px);
            box-shadow: 0 20px 25px -5px rgba(200, 90, 50, 0.15), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #F1F1F1;
        }
        .dark ::-webkit-scrollbar-track {
            background: #1E242B;
        }
        ::-webkit-scrollbar-thumb {
            background: #C85A32;
            border-radius: 4px;
        }
    </style>
</head>
<body class="bg-nica-warmBg dark:bg-nica-darkBg text-slate-800 dark:text-slate-100 font-sans transition-colors duration-300 min-h-screen flex flex-col">

    <header class="sticky top-0 z-40 glass-header border-b border-amber-900/10 dark:border-slate-800 transition-colors">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
            <!-- Logo -->
            <div class="flex items-center space-x-3 cursor-pointer" onclick="filterCategory('all')">
                <div class="w-11 h-11 bg-gradient-to-tr from-nica-terracotta to-nica-amber rounded-2xl flex items-center justify-center text-white shadow-lg shadow-nica-terracotta/30">
                    <i data-lucide="utensils-crossed" class="w-6 h-6"></i>
                </div>
                <div>
                    <span class="text-2xl font-extrabold tracking-tight font-serif bg-gradient-to-r from-nica-terracotta via-amber-600 to-nica-blue bg-clip-text text-transparent">Gastronic</span>
                    <span class="block text-[10px] uppercase tracking-widest text-amber-700 dark:text-amber-400 font-bold">Sabor & Tradición Nica</span>
                </div>
            </div>

            <!-- Search Bar (Desktop) -->
            <div class="hidden md:flex items-center flex-1 max-w-md mx-8 relative">
                <i data-lucide="search" class="w-5 h-5 absolute left-3.5 text-slate-400"></i>
                <input type="text" id="searchInput" oninput="handleSearch()" placeholder="Buscar Nacatamal, Vigorón, Macuá, Tiste..." 
                    class="w-full pl-11 pr-4 py-2.5 rounded-full bg-slate-100 dark:bg-slate-800/80 border border-transparent focus:border-nica-terracotta dark:focus:border-amber-500 focus:bg-white dark:focus:bg-slate-900 focus:outline-none text-sm transition-all shadow-inner">
            </div>

            <!-- Actions -->
            <div class="flex items-center space-x-3">
                <!-- Favorites Toggle Button -->
                <button onclick="openFavoritesModal()" class="relative p-2.5 rounded-full hover:bg-slate-200/60 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-200 transition-colors" title="Ver Mis Recetas Favoritas">
                    <i data-lucide="heart" class="w-5 h-5"></i>
                    <span id="favCounter" class="absolute -top-1 -right-1 bg-nica-terracotta text-white text-[11px] font-bold w-5 h-5 rounded-full flex items-center justify-center hidden">0</span>
                </button>

                <!-- Theme Toggle -->
                <button onclick="toggleDarkMode()" class="p-2.5 rounded-full hover:bg-slate-200/60 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-200 transition-colors" title="Cambiar Tema">
                    <i data-lucide="moon" id="themeIconMoon" class="w-5 h-5"></i>
                    <i data-lucide="sun" id="themeIconSun" class="w-5 h-5 hidden"></i>
                </button>

                <!-- Open Timer Modal Button -->
                <button onclick="openKitchenTimerModal()" class="hidden sm:flex items-center space-x-2 px-4 py-2 rounded-full bg-amber-500/10 text-amber-700 dark:text-amber-400 font-semibold text-xs border border-amber-500/20 hover:bg-amber-500/20 transition-all">
                    <i data-lucide="timer" class="w-4 h-4"></i>
                    <span>Temporizador</span>
                </button>
            </div>
        </div>

        <!-- Mobile Search Bar -->
        <div class="md:hidden px-4 pb-4">
            <div class="relative">
                <i data-lucide="search" class="w-4 h-4 absolute left-3.5 top-3 text-slate-400"></i>
                <input type="text" id="mobileSearchInput" oninput="handleMobileSearch()" placeholder="Buscar comida o bebida..." 
                    class="w-full pl-10 pr-4 py-2 rounded-full bg-slate-100 dark:bg-slate-800 border border-transparent focus:border-nica-terracotta text-sm">
            </div>
        </div>
    </header>

    <main class="flex-grow">
        <!-- Hero Banner -->
        <section class="relative overflow-hidden py-12 md:py-16 bg-gradient-to-b from-amber-500/10 via-transparent to-transparent">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                    <div class="lg:col-span-7 space-y-5 text-center lg:text-left">
                        <span class="inline-flex items-center space-x-2 px-3 py-1 rounded-full bg-nica-terracotta/10 text-nica-terracotta font-semibold text-xs uppercase tracking-wider border border-nica-terracotta/20">
                            <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
                            <span>El auténtico sabor nicaragüense</span>
                        </span>
                        <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold font-serif leading-tight tracking-tight text-slate-900 dark:text-white">
                            Descubre el Arte de la <span class="bg-gradient-to-r from-nica-terracotta via-amber-600 to-nica-blue bg-clip-text text-transparent">Cocina Nica</span>
                        </h1>
                        <p class="text-slate-600 dark:text-slate-300 text-base sm:text-lg max-w-2xl mx-auto lg:mx-0">
                            Explora las mejores recetas tradicionales de platillos típicos y bebidas autóctonas de Granada, León, Masaya y toda Nicaragua con guías interactivas paso a paso.
                        </p>
                        
                        <!-- Quick Stats Badges -->
                        <div class="pt-4 flex flex-wrap justify-center lg:justify-start gap-4">
                            <div class="flex items-center space-x-2 bg-white dark:bg-slate-800 px-4 py-2.5 rounded-2xl shadow-sm border border-slate-100 dark:border-slate-700">
                                <i data-lucide="utensils" class="w-5 h-5 text-nica-terracotta"></i>
                                <div>
                                    <span class="font-bold text-sm block leading-none">Platos Típicos</span>
                                    <span class="text-[11px] text-slate-500">Recetas Criollas</span>
                                </div>
                            </div>
                            <div class="flex items-center space-x-2 bg-white dark:bg-slate-800 px-4 py-2.5 rounded-2xl shadow-sm border border-slate-100 dark:border-slate-700">
                                <i data-lucide="cup-soda" class="w-5 h-5 text-nica-blue"></i>
                                <div>
                                    <span class="font-bold text-sm block leading-none">Bebidas Tradicionales</span>
                                    <span class="text-[11px] text-slate-500">Pinolillo, Tiste & Cocteles</span>
                                </div>
                            </div>
                            <div class="flex items-center space-x-2 bg-white dark:bg-slate-800 px-4 py-2.5 rounded-2xl shadow-sm border border-slate-100 dark:border-slate-700">
                                <i data-lucide="layers" class="w-5 h-5 text-emerald-600"></i>
                                <div>
                                    <span class="font-bold text-sm block leading-none">Pop-ups Interactivos</span>
                                    <span class="text-[11px] text-slate-500">Calculadora de porciones</span>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Highlighted Dish Feature -->
                    <div class="lg:col-span-5">
                        <div onclick="openRecipeModal('nacatamal')" class="cursor-pointer group relative rounded-3xl overflow-hidden shadow-2xl border-4 border-white dark:border-slate-800 recipe-card-hover">
                            <img src="https://images.unsplash.com/photo-1541544741938-0af808871cc0?auto=format&fit=crop&w=800&q=80" 
                                 alt="Nacatamal Nicaragüense" 
                                 class="w-full h-80 object-cover group-hover:scale-105 transition-transform duration-500"
                                 onerror="this.src='https://placehold.co/800x600/C85A32/FFFFFF?text=Nacatamal+Nicarag%C3%BCense'">
                            <div class="absolute inset-0 bg-gradient-to-t from-slate-950/90 via-slate-950/30 to-transparent flex flex-col justify-end p-6 text-white">
                                <span class="bg-amber-500 text-slate-900 font-extrabold text-[11px] uppercase tracking-wider px-3 py-1 rounded-full w-max mb-2">Plato Estrella</span>
                                <h3 class="text-2xl font-serif font-bold">Nacatamal Tradicional</h3>
                                <p class="text-xs text-slate-300 mt-1 line-clamp-2">Masa de maíz sazonada, carne de cerdo, papas, arroz y finas especias envueltas en hoja de plátano.</p>
                                <div class="mt-4 flex items-center justify-between">
                                    <span class="text-xs font-semibold flex items-center gap-1 text-amber-400">
                                        <i data-lucide="clock" class="w-4 h-4"></i> 4 Horas
                                    </span>
                                    <span class="text-xs font-semibold bg-white/20 hover:bg-white/30 backdrop-blur px-3 py-1.5 rounded-lg flex items-center gap-1">
                                        Ver Receta Completa <i data-lucide="arrow-right" class="w-3.5 h-3.5"></i>
                                    </span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 my-6">
            <div class="flex items-center justify-between mb-4">
                <h2 class="text-xl font-bold font-serif text-slate-900 dark:text-white flex items-center gap-2">
                    <i data-lucide="sliders-horizontal" class="w-5 h-5 text-nica-terracotta"></i>
                    Categorías Gastronómicas
                </h2>
                <span id="resultsCount" class="text-xs text-slate-500 dark:text-slate-400 font-medium">Mostrando todas las recetas</span>
            </div>

            <!-- Filter Buttons -->
            <div class="flex items-center space-x-2 overflow-x-auto pb-2 scrollbar-none" id="categoryButtonsContainer">
                <button onclick="filterCategory('all')" data-cat="all" class="cat-btn active flex items-center space-x-2 px-5 py-2.5 rounded-full text-xs font-bold whitespace-nowrap bg-nica-terracotta text-white shadow-md shadow-nica-terracotta/20 transition-all">
                    <i data-lucide="layout-grid" class="w-4 h-4"></i>
                    <span>Todas</span>
                </button>
                <button onclick="filterCategory('comida')" data-cat="comida" class="cat-btn flex items-center space-x-2 px-5 py-2.5 rounded-full text-xs font-bold whitespace-nowrap bg-white dark:bg-slate-800 text-slate-700 dark:text-slate-200 border border-slate-200 dark:border-slate-700 hover:border-nica-terracotta transition-all">
                    <i data-lucide="soup" class="w-4 h-4 text-nica-terracotta"></i>
                    <span>Comidas Típicas</span>
                </button>
                <button onclick="filterCategory('bebida')" data-cat="bebida" class="cat-btn flex items-center space-x-2 px-5 py-2.5 rounded-full text-xs font-bold whitespace-nowrap bg-white dark:bg-slate-800 text-slate-700 dark:text-slate-200 border border-slate-200 dark:border-slate-700 hover:border-nica-blue transition-all">
                    <i data-lucide="glass-water" class="w-4 h-4 text-nica-blue"></i>
                    <span>Bebidas Tradicionales</span>
                </button>
                <button onclick="filterCategory('postre')" data-cat="postre" class="cat-btn flex items-center space-x-2 px-5 py-2.5 rounded-full text-xs font-bold whitespace-nowrap bg-white dark:bg-slate-800 text-slate-700 dark:text-slate-200 border border-slate-200 dark:border-slate-700 hover:border-amber-500 transition-all">
                    <i data-lucide="cookie" class="w-4 h-4 text-amber-500"></i>
                    <span>Postres y Antojos</span>
                </button>
                <button onclick="filterCategory('coctel')" data-cat="coctel" class="cat-btn flex items-center space-x-2 px-5 py-2.5 rounded-full text-xs font-bold whitespace-nowrap bg-white dark:bg-slate-800 text-slate-700 dark:text-slate-200 border border-slate-200 dark:border-slate-700 hover:border-emerald-500 transition-all">
                    <i data-lucide="wine" class="w-4 h-4 text-emerald-500"></i>
                    <span>Bebidas con Piquete</span>
                </button>
            </div>
        </section>

        <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mb-16">
            <div id="recipesGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6 sm:gap-8">
                <!-- Recipe cards dynamically populated by JavaScript -->
            </div>

            <!-- Empty State for Search -->
            <div id="emptySearchState" class="hidden text-center py-16 bg-white dark:bg-slate-800/50 rounded-3xl border border-dashed border-slate-300 dark:border-slate-700 my-8">
                <i data-lucide="search-x" class="w-16 h-16 text-slate-400 mx-auto mb-3"></i>
                <h3 class="text-lg font-bold">No encontramos recetas con ese nombre</h3>
                <p class="text-sm text-slate-500 dark:text-slate-400 mt-1">Prueba buscando palabras como "Indio Viejo", "Chicha", "Vigorón" o cambia el filtro.</p>
                <button onclick="resetFilters()" class="mt-4 px-4 py-2 bg-nica-terracotta text-white font-semibold text-xs rounded-full hover:bg-amber-700 transition-colors">
                    Ver Todas las Recetas
                </button>
            </div>
        </section>

        <section class="bg-gradient-to-r from-slate-900 to-slate-950 text-white py-14 mb-12">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center max-w-2xl mx-auto mb-10">
                    <span class="text-xs uppercase tracking-widest font-bold text-amber-400">Ruta Gastronómica</span>
                    <h2 class="text-3xl sm:text-4xl font-serif font-bold mt-1">Sabores por Regiones de Nicaragua</h2>
                    <p class="text-sm text-slate-400 mt-2">Cada rincón nicaragüense guarda un secreto culinario transmitido por generaciones.</p>
                </div>

                <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-4 text-center">
                    <div onclick="filterByOrigin('Granada')" class="p-4 rounded-2xl bg-white/5 hover:bg-white/10 border border-white/10 cursor-pointer transition-all hover:scale-105">
                        <div class="w-10 h-10 mx-auto mb-2 rounded-full bg-amber-500/20 text-amber-400 flex items-center justify-center font-bold">GR</div>
                        <h4 class="font-bold text-sm">Granada</h4>
                        <p class="text-[11px] text-slate-400">Vigorón Tradicional</p>
                    </div>
                    <div onclick="filterByOrigin('León')" class="p-4 rounded-2xl bg-white/5 hover:bg-white/10 border border-white/10 cursor-pointer transition-all hover:scale-105">
                        <div class="w-10 h-10 mx-auto mb-2 rounded-full bg-blue-500/20 text-blue-400 flex items-center justify-center font-bold">LE</div>
                        <h4 class="font-bold text-sm">León</h4>
                        <p class="text-[11px] text-slate-400">Quesillo & Cosas del Horno</p>
                    </div>
                    <div onclick="filterByOrigin('Masaya')" class="p-4 rounded-2xl bg-white/5 hover:bg-white/10 border border-white/10 cursor-pointer transition-all hover:scale-105">
                        <div class="w-10 h-10 mx-auto mb-2 rounded-full bg-emerald-500/20 text-emerald-400 flex items-center justify-center font-bold">MS</div>
                        <h4 class="font-bold text-sm">Masaya</h4>
                        <p class="text-[11px] text-slate-400">Indio Viejo & Bahao</p>
                    </div>
                    <div onclick="filterByOrigin('Matagalpa')" class="p-4 rounded-2xl bg-white/5 hover:bg-white/10 border border-white/10 cursor-pointer transition-all hover:scale-105">
                        <div class="w-10 h-10 mx-auto mb-2 rounded-full bg-amber-700/20 text-amber-300 flex items-center justify-center font-bold">MT</div>
                        <h4 class="font-bold text-sm">Matagalpa</h4>
                        <p class="text-[11px] text-slate-400">Café Criollo & Güirilas</p>
                    </div>
                    <div onclick="filterByOrigin('Masatepe')" class="p-4 rounded-2xl bg-white/5 hover:bg-white/10 border border-white/10 cursor-pointer transition-all hover:scale-105">
                        <div class="w-10 h-10 mx-auto mb-2 rounded-full bg-purple-500/20 text-purple-400 flex items-center justify-center font-bold">MP</div>
                        <h4 class="font-bold text-sm">Masatepe</h4>
                        <p class="text-[11px] text-slate-400">Sopa de Mondongo</p>
                    </div>
                    <div onclick="filterByOrigin('Costa Caribe')" class="p-4 rounded-2xl bg-white/5 hover:bg-white/10 border border-white/10 cursor-pointer transition-all hover:scale-105">
                        <div class="w-10 h-10 mx-auto mb-2 rounded-full bg-cyan-500/20 text-cyan-400 flex items-center justify-center font-bold">CC</div>
                        <h4 class="font-bold text-sm">Costa Caribe</h4>
                        <p class="text-[11px] text-slate-400">Rondón & Pan de Coco</p>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-8">
                <div class="space-y-4">
                    <div class="flex items-center space-x-3">
                        <div class="w-9 h-9 bg-nica-terracotta rounded-xl flex items-center justify-center text-white font-bold">
                            <i data-lucide="utensils-crossed" class="w-5 h-5"></i>
                        </div>
                        <span class="text-xl font-bold font-serif text-white">Gastronic</span>
                    </div>
                    <p class="text-xs text-slate-400 leading-relaxed">
                        Plataforma digital dedicada a preservar, difundir y celebrar la riqueza culinaria nicaragüense a través de recetas detalladas e interactivas.
                    </p>
                </div>

                <div>
                    <h4 class="text-sm font-bold text-white mb-3">Platillos Destacados</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#" onclick="openRecipeModal('nacatamal'); return false;" class="hover:text-amber-400 transition-colors">Nacatamal de Cerdo</a></li>
                        <li><a href="#" onclick="openRecipeModal('vigoron'); return false;" class="hover:text-amber-400 transition-colors">Vigorón Granadino</a></li>
                        <li><a href="#" onclick="openRecipeModal('indio_viejo'); return false;" class="hover:text-amber-400 transition-colors">Indio Viejo Tradicional</a></li>
                        <li><a href="#" onclick="openRecipeModal('gallo_pinto'); return false;" class="hover:text-amber-400 transition-colors">Gallo Pinto con Queso Frito</a></li>
                    </ul>
                </div>

                <div>
                    <h4 class="text-sm font-bold text-white mb-3">Bebidas y Antojos</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#" onclick="openRecipeModal('pinolillo'); return false;" class="hover:text-amber-400 transition-colors">Pinolillo en Jícara</a></li>
                        <li><a href="#" onclick="openRecipeModal('macua'); return false;" class="hover:text-amber-400 transition-colors">El Macuá (Trago Nacional)</a></li>
                        <li><a href="#" onclick="openRecipeModal('tiste'); return false;" class="hover:text-amber-400 transition-colors">Tiste Nicaragüense</a></li>
                        <li><a href="#" onclick="openRecipeModal('bunuelos'); return false;" class="hover:text-amber-400 transition-colors">Buñuelos de Yuca con Miel</a></li>
                    </ul>
                </div>

                <div>
                    <h4 class="text-sm font-bold text-white mb-3">Servidor & Estado</h4>
                    <div class="bg-slate-800/80 p-3 rounded-xl border border-slate-700 text-xs space-y-2">
                        <div class="flex items-center justify-between">
                            <span class="text-slate-400">Estado del Servidor:</span>
                            <span class="text-emerald-400 font-bold flex items-center gap-1">
                                <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span> Activo
                            </span>
                        </div>
                        <div class="flex items-center justify-between">
                            <span class="text-slate-400">Hosting Temporal:</span>
                            <span class="text-amber-400 font-mono text-[11px]">gastronic-nica.live</span>
                        </div>
                        <div class="pt-1">
                            <span class="text-[10px] text-slate-500 block">Deploy ID: #NICA-2026-LIVE</span>
                        </div>
                    </div>
                </div>
            </div>

            <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row justify-between items-center text-xs text-slate-500 gap-4">
                <p>© 2026 Gastronic Nicaragua. Todos los derechos reservados.</p>
                <p class="flex items-center gap-1">
                    Hecho con <i data-lucide="heart" class="w-3.5 h-3.5 text-nica-terracotta fill-nica-terracotta"></i> para la gastronomía nicaragüense.
                </p>
            </div>
        </div>
    </footer>

    <!-- RECIPE POP-UP MODAL -->
    <div id="recipeModal" class="fixed inset-0 z-50 flex items-center justify-center p-3 sm:p-6 overflow-y-auto hidden">
        <!-- Backdrop -->
        <div onclick="closeRecipeModal()" class="fixed inset-0 bg-slate-950/70 backdrop-blur-sm transition-opacity"></div>

        <!-- Modal Content Window -->
        <div class="relative bg-white dark:bg-slate-900 rounded-3xl shadow-2xl max-w-4xl w-full max-h-[92vh] overflow-y-auto border border-slate-200 dark:border-slate-800 z-10 text-slate-800 dark:text-slate-100 my-auto">
            
            <!-- Sticky Close & Action Header -->
            <div class="sticky top-0 right-0 z-20 flex justify-between items-center p-4 bg-white/80 dark:bg-slate-900/80 backdrop-blur-md border-b border-slate-100 dark:border-slate-800">
                <div class="flex items-center space-x-2">
                    <span id="modalCategoryBadge" class="px-3 py-1 rounded-full text-[11px] font-extrabold uppercase tracking-wider bg-nica-terracotta/10 text-nica-terracotta">
                        Comida Típica
                    </span>
                    <span id="modalOriginBadge" class="px-3 py-1 rounded-full text-[11px] font-semibold bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300">
                        Granada
                    </span>
                </div>
                
                <div class="flex items-center space-x-2">
                    <!-- Favorite Toggle inside Modal -->
                    <button id="modalFavBtn" onclick="toggleFavoriteFromModal()" class="p-2.5 rounded-full hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-400 transition-colors">
                        <i data-lucide="heart" class="w-5 h-5"></i>
                    </button>
                    <!-- Share Recipe -->
                    <button onclick="copyRecipeLink()" class="p-2.5 rounded-full hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-500 transition-colors" title="Copiar Enlace">
                        <i data-lucide="share-2" class="w-5 h-5"></i>
                    </button>
                    <!-- Close Button -->
                    <button onclick="closeRecipeModal()" class="p-2.5 rounded-full bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 transition-colors">
                        <i data-lucide="x" class="w-5 h-5"></i>
                    </button>
                </div>
            </div>

            <!-- Modal Body -->
            <div class="p-6 sm:p-8 space-y-6">
                
                <!-- Title & Meta Overview -->
                <div class="grid grid-cols-1 md:grid-cols-12 gap-6 items-center">
                    <div class="md:col-span-7 space-y-3">
                        <h2 id="modalTitle" class="text-3xl sm:text-4xl font-serif font-extrabold text-slate-900 dark:text-white leading-tight">
                            Vigorón Granadino
                        </h2>
                        <p id="modalDescription" class="text-slate-600 dark:text-slate-300 text-sm leading-relaxed">
                            Platillo tradicional a base de yuca cocida tierna, chicharrón crujiente de cerdo y ensalada agridulce de repollo con mimbre, servido sobre hojas de plátano.
                        </p>
                        
                        <!-- Quick Attributes -->
                        <div class="grid grid-cols-3 gap-3 pt-2">
                            <div class="p-3 rounded-2xl bg-amber-500/10 dark:bg-amber-500/5 border border-amber-500/20 text-center">
                                <i data-lucide="clock" class="w-4 h-4 mx-auto text-amber-600 dark:text-amber-400 mb-1"></i>
                                <span class="block text-[10px] text-slate-500 dark:text-slate-400 uppercase">Tiempo</span>
                                <span id="modalTime" class="text-xs font-bold text-slate-800 dark:text-slate-200">45 Min</span>
                            </div>
                            <div class="p-3 rounded-2xl bg-emerald-500/10 dark:bg-emerald-500/5 border border-emerald-500/20 text-center">
                                <i data-lucide="gauge" class="w-4 h-4 mx-auto text-emerald-600 dark:text-emerald-400 mb-1"></i>
                                <span class="block text-[10px] text-slate-500 dark:text-slate-400 uppercase">Dificultad</span>
                                <span id="modalDifficulty" class="text-xs font-bold text-slate-800 dark:text-slate-200">Fácil</span>
                            </div>
                            <div class="p-3 rounded-2xl bg-nica-blue/10 dark:bg-nica-blue/5 border border-nica-blue/20 text-center">
                                <i data-lucide="flame" class="w-4 h-4 mx-auto text-nica-blue mb-1"></i>
                                <span class="block text-[10px] text-slate-500 dark:text-slate-400 uppercase">Calorías</span>
                                <span id="modalCalories" class="text-xs font-bold text-slate-800 dark:text-slate-200">550 kcal</span>
                            </div>
                        </div>
                    </div>

                    <!-- Recipe Banner Image -->
                    <div class="md:col-span-5">
                        <div class="rounded-2xl overflow-hidden shadow-lg border border-slate-200 dark:border-slate-800 max-h-64">
                            <img id="modalImage" src="" alt="Receta" class="w-full h-full object-cover">
                        </div>
                    </div>
                </div>

                <hr class="border-slate-200 dark:border-slate-800">

                <!-- Portion Adjuster Bar -->
                <div class="flex flex-col sm:flex-row items-center justify-between p-4 rounded-2xl bg-slate-50 dark:bg-slate-800/60 border border-slate-200 dark:border-slate-700/60 gap-4">
                    <div class="flex items-center space-x-2">
                        <i data-lucide="users" class="w-5 h-5 text-nica-terracotta"></i>
                        <div>
                            <span class="text-xs font-bold block">Porciones a preparar</span>
                            <span class="text-[11px] text-slate-500">Los ingredientes se calculan automáticamente</span>
                        </div>
                    </div>
                    
                    <div class="flex items-center space-x-3 bg-white dark:bg-slate-900 px-3 py-1.5 rounded-xl shadow-sm border border-slate-200 dark:border-slate-700">
                        <button onclick="updatePortions(-1)" class="w-8 h-8 rounded-lg bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 text-slate-700 dark:text-slate-200 font-extrabold flex items-center justify-center transition-colors">-</button>
                        <span id="portionCount" class="font-extrabold text-lg text-nica-terracotta min-w-[24px] text-center">4</span>
                        <button onclick="updatePortions(1)" class="w-8 h-8 rounded-lg bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 text-slate-700 dark:text-slate-200 font-extrabold flex items-center justify-center transition-colors">+</button>
                    </div>
                </div>

                <!-- Two Column Layout for Ingredients and Instructions -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
                    
                    <!-- Left: Ingredients Checklist -->
                    <div class="lg:col-span-5 space-y-4">
                        <div class="flex items-center justify-between">
                            <h3 class="text-lg font-bold font-serif flex items-center gap-2">
                                <i data-lucide="shopping-basket" class="w-5 h-5 text-nica-terracotta"></i>
                                Ingredientes
                            </h3>
                            <span class="text-xs text-slate-400">Haz clic para tachar</span>
                        </div>

                        <div id="modalIngredientsList" class="space-y-2 text-sm">
                            <!-- Populated dynamically -->
                        </div>

                        <!-- Tip Box -->
                        <div class="p-4 rounded-2xl bg-amber-500/10 border border-amber-500/20 text-amber-900 dark:text-amber-300 text-xs space-y-1 mt-4">
                            <span class="font-bold flex items-center gap-1 text-amber-700 dark:text-amber-400">
                                <i data-lucide="lightbulb" class="w-4 h-4"></i> El Secreto de la Abuela:
                            </span>
                            <p id="modalSecretTip">Añade un chorrito de vinagre negro y mimbre fresco para obtener ese sabor agridulce característico de la ensalada.</p>
                        </div>
                    </div>

                    <!-- Right: Preparation Steps -->
                    <div class="lg:col-span-7 space-y-4">
                        <h3 class="text-lg font-bold font-serif flex items-center gap-2">
                            <i data-lucide="chef-hat" class="w-5 h-5 text-nica-blue"></i>
                            Paso a Paso de Preparación
                        </h3>

                        <div id="modalInstructionsList" class="space-y-4 text-sm">
                            <!-- Populated dynamically -->
                        </div>
                    </div>
                </div>

                <!-- Kitchen Timer Launcher Button in Modal -->
                <div class="pt-4 flex justify-end">
                    <button onclick="launchTimerFromModal()" class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-nica-terracotta to-amber-600 text-white font-bold text-xs shadow-lg shadow-nica-terracotta/20 hover:opacity-90 transition-opacity flex items-center space-x-2">
                        <i data-lucide="timer" class="w-4 h-4"></i>
                        <span>Iniciar Cocción con Temporizador</span>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- FAVORITES MODAL -->
    <div id="favModal" class="fixed inset-0 z-50 flex items-center justify-center p-4 hidden">
        <div onclick="closeFavoritesModal()" class="fixed inset-0 bg-slate-950/70 backdrop-blur-sm"></div>
        <div class="relative bg-white dark:bg-slate-900 rounded-3xl shadow-2xl max-w-xl w-full p-6 z-10 text-slate-800 dark:text-slate-100 border border-slate-200 dark:border-slate-800">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-xl font-bold font-serif flex items-center gap-2">
                    <i data-lucide="heart" class="w-5 h-5 text-nica-terracotta fill-nica-terracotta"></i>
                    Mis Recetas Guardadas
                </h3>
                <button onclick="closeFavoritesModal()" class="p-2 rounded-full hover:bg-slate-100 dark:hover:bg-slate-800">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            
            <div id="favListContainer" class="space-y-3 max-h-80 overflow-y-auto pr-1">
                <!-- Dynamically filled -->
            </div>
        </div>
    </div>

    <!-- TIMER MODAL -->
    <div id="timerModal" class="fixed inset-0 z-50 flex items-center justify-center p-4 hidden">
        <div onclick="closeKitchenTimerModal()" class="fixed inset-0 bg-slate-950/70 backdrop-blur-sm"></div>
        <div class="relative bg-white dark:bg-slate-900 rounded-3xl shadow-2xl max-w-sm w-full p-6 z-10 text-center text-slate-800 dark:text-slate-100 border border-slate-200 dark:border-slate-800">
            <button onclick="closeKitchenTimerModal()" class="absolute top-4 right-4 p-2 rounded-full hover:bg-slate-100 dark:hover:bg-slate-800">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>
            
            <i data-lucide="timer" class="w-12 h-12 text-nica-terracotta mx-auto mb-2 animate-pulse"></i>
            <h3 class="text-xl font-serif font-bold">Temporizador de Cocina</h3>
            <p class="text-xs text-slate-500 mb-6">Controla el tiempo exacto de tus cocciones</p>

            <div class="text-5xl font-mono font-extrabold text-slate-900 dark:text-white my-4 tracking-wider" id="timerDisplay">
                25:00
            </div>

            <!-- Timer Quick Controls -->
            <div class="flex justify-center space-x-2 mb-6">
                <button onclick="setTimerMinutes(5)" class="px-3 py-1 bg-slate-100 dark:bg-slate-800 text-xs font-bold rounded-lg hover:bg-slate-200">5 min</button>
                <button onclick="setTimerMinutes(15)" class="px-3 py-1 bg-slate-100 dark:bg-slate-800 text-xs font-bold rounded-lg hover:bg-slate-200">15 min</button>
                <button onclick="setTimerMinutes(30)" class="px-3 py-1 bg-slate-100 dark:bg-slate-800 text-xs font-bold rounded-lg hover:bg-slate-200">30 min</button>
                <button onclick="setTimerMinutes(45)" class="px-3 py-1 bg-slate-100 dark:bg-slate-800 text-xs font-bold rounded-lg hover:bg-slate-200">45 min</button>
            </div>

            <div class="flex items-center justify-center space-x-3">
                <button id="startTimerBtn" onclick="toggleTimer()" class="px-6 py-2.5 bg-nica-terracotta text-white font-bold text-xs rounded-full shadow-lg shadow-nica-terracotta/30 hover:bg-amber-700 transition-all flex items-center space-x-2">
                    <i data-lucide="play" class="w-4 h-4"></i>
                    <span>Iniciar</span>
                </button>
                <button onclick="resetTimer()" class="px-4 py-2.5 bg-slate-200 dark:bg-slate-800 text-slate-700 dark:text-slate-300 font-bold text-xs rounded-full hover:bg-slate-300 transition-all">
                    Reiniciar
                </button>
            </div>
        </div>
    </div>

    <!-- Notification Toast -->
    <div id="toastNotification" class="fixed bottom-6 right-6 z-50 transform translate-y-20 opacity-0 transition-all duration-300 bg-slate-900 text-white px-5 py-3 rounded-2xl shadow-2xl flex items-center space-x-3 text-xs border border-slate-700">
        <i data-lucide="check-circle" class="w-5 h-5 text-emerald-400"></i>
        <span id="toastMessage">Acción realizada con éxito</span>
    </div>

    <script>
        // --- RECIPES DATABASE ---
        const recipesData = {
            'nacatamal': {
                id: 'nacatamal',
                title: 'Nacatamal Tradicional de Cerdo',
                category: 'comida',
                categoryLabel: 'Comida Típica',
                origin: 'Nicaragua Entera',
                time: '4 Horas',
                difficulty: 'Avanzado',
                calories: '750 kcal',
                servings: 6,
                image: 'https://images.unsplash.com/photo-1541544741938-0af808871cc0?auto=format&fit=crop&w=800&q=80',
                description: 'El platillo festivo nicaragüense por excelencia. Masa de maíz esponjosa condimentada con manteca y naranja agria, rellena de lomo de cerdo marinado, arroz, papa, hierbabuena y tomate, cocinado al vapor en hojas de plátano.',
                tip: 'Cocinar a fuego lento durante 4 horas exactas para que la manteca emulsióne perfectamente la masa de maíz.',
                ingredients: [
                    { name: 'Masa de maíz molida', amount: 1, unit: 'kg' },
                    { name: 'Lomo de cerdo troceado', amount: 800, unit: 'g' },
                    { name: 'Manteca de cerdo limpia', amount: 250, unit: 'g' },
                    { name: 'Naranja agria fresca', amount: 4, unit: 'unid' },
                    { name: 'Arroz pre-cocido', amount: 200, unit: 'g' },
                    { name: 'Papas medianas cortadas en rodajas', amount: 3, unit: 'unid' },
                    { name: 'Tomates, chiltomas y cebollas', amount: 3, unit: 'unid' },
                    { name: 'Hojas de plátano soasadas y mecate de cabuya', amount: 12, unit: 'hojas' }
                ],
                instructions: [
                    'Adobar la carne de cerdo con jugo de naranja agria, ajo majado, achiote, sal y pimienta desde la noche anterior.',
                    'Amasar la masa de maíz con caldo de carne, manteca de cerdo tibia, sal y jugo de naranja agria hasta lograr una consistencia suave y cremosa.',
                    'Armar en cruz las hojas de plátano soasadas. Colocar una porción generosa de masa en el centro.',
                    'Agregar un trozo de cerdo, una cucharada de arroz, rodajas de papa, tomate, chiltoma y una ramita de hierbabuena fresca.',
                    'Envolver cuidadosamente apretando los extremos y amarrar firmemente con mecatillo.',
                    'Colocar en una porra grande con rejilla al fondo, cubrir con agua sin tapar los nacatamales y cocinar al vapor a fuego constante durante 4 horas.'
                ]
            },
            'vigoron': {
                id: 'vigoron',
                title: 'Vigorón Granadino',
                category: 'comida',
                categoryLabel: 'Comida Típica',
                origin: 'Granada',
                time: '45 Min',
                difficulty: 'Fácil',
                calories: '550 kcal',
                servings: 4,
                image: 'https://images.unsplash.com/photo-1565299585323-38d6b0865b47?auto=format&fit=crop&w=800&q=80',
                description: 'Icono de la ciudad colonial de Granada. Combina yuca harinosa recién salcochada con crujiente chicharrón con cáscara y la inigualable ensalada agridulce de repollo con mimbre.',
                tip: 'Sirve siempre sobre hojas de plátano verde para conservar la autenticidad y el aroma tradicional.',
                ingredients: [
                    { name: 'Yuca fresca pelada y cortada', amount: 1.5, unit: 'kg' },
                    { name: 'Chicharrón de cerdo crujiente con carne', amount: 500, unit: 'g' },
                    { name: 'Repollo picado bien fino', amount: 1, unit: 'cabeza' },
                    { name: 'Mimbre (vinagrillo) o vinagre negro de guineo', amount: 0.5, unit: 'taza' },
                    { name: 'Tomate picado en cubitos', amount: 2, unit: 'unid' },
                    { name: 'Sal al gusto y chile congo machacado', amount: 1, unit: 'pizca' }
                ],
                instructions: [
                    'Poner a hervir la yuca en abundante agua con suficiente sal hasta que reviente y quede suave y harinosa.',
                    'Preparar la ensalada mezclando el repollo picado finamente, el tomate picado, el mimbre o vinagre de guineo y una pizca de sal.',
                    'Disponer sobre hojas de plátano una cama abundante de yuca caliente recién salcochada.',
                    'Colocar encima trozos crujientes de chicharrón de cerdo.',
                    'Coronar con una porción generosa de la ensalada agridulce de repollo y añadir chile congo al gusto.'
                ]
            },
            'indio_viejo': {
                id: 'indio_viejo',
                title: 'Indio Viejo Tradicional',
                category: 'comida',
                categoryLabel: 'Comida Típica',
                origin: 'Masaya',
                time: '1.5 Horas',
                difficulty: 'Intermedio',
                calories: '620 kcal',
                servings: 5,
                image: 'https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=800&q=80',
                description: 'Guiso ancestral mesoamericano elaborado a base de tortilla de maíz remojada o masa, carne de res desmenuzada (falda o cecina), yerbabuena fresca y achiote.',
                tip: 'El secreto está en dorar ligeramente la masa con la manteca de cerdo y achiote antes de verter el caldo.',
                ingredients: [
                    { name: 'Carne de res (falda o cecina)', amount: 750, unit: 'g' },
                    { name: 'Tortillas de maíz del día anterior remojadas', amount: 8, unit: 'unid' },
                    { name: 'Naranja agria', amount: 3, unit: 'unid' },
                    { name: 'Hierbabuena fresca picada', amount: 1, unit: 'manojo' },
                    { name: 'Chiltomas verdes y rojas, cebolla y ajo', amount: 2, unit: 'unid' },
                    { name: 'Achiote molido y manteca de cerdo', amount: 2, unit: 'cucharadas' }
                ],
                instructions: [
                    'Cocer la carne de res con ajo, cebolla y sal hasta que esté muy suave. Reservar el caldo de res.',
                    'Desmenuzar la carne deshilachándola muy fina.',
                    'Licuar o majar las tortillas remojadas en un poco de caldo hasta obtener una crema de maíz espesa.',
                    'Sofreír en manteca caliente las cebollas, chiltomas, ajo y el achiote. Añadir la carne desmenuzada.',
                    'Verter la masa de tortilla disuelta y mover constantemente a fuego medio para evitar que se pegue.',
                    'Sazonar con abundante yerbabuena picada y jugo de naranja agria hasta que la mezcla alcance su textura espesa característica.'
                ]
            },
            'gallo_pinto': {
                id: 'gallo_pinto',
                title: 'Gallo Pinto con Queso Frito y Tajadas',
                category: 'comida',
                categoryLabel: 'Comida Típica',
                origin: 'Nicaragua Entera',
                time: '25 Min',
                difficulty: 'Fácil',
                calories: '480 kcal',
                servings: 4,
                image: 'https://images.unsplash.com/photo-1512621776951-a57141f2eefd?auto=format&fit=crop&w=800&q=80',
                description: 'El alma del desayuno nicaragüense. Arroz y frijoles rojos fritos en aceite con cebolla picada hasta lograr el punto perfecto, acompañado de queso blanco salado frito y tajadas de plátano verde.',
                tip: 'Utiliza arroz de un día antes y frijoles rojos recién cocidos con su caldo reductivo.',
                ingredients: [
                    { name: 'Arroz blanco cocido (de preferencia del día anterior)', amount: 3, unit: 'tazas' },
                    { name: 'Frijoles rojos cocidos con su caldo', amount: 2, unit: 'tazas' },
                    { name: 'Cebolla picada finamente', amount: 1, unit: 'grande' },
                    { name: 'Queso duro blanco salado nicaragüense', amount: 400, unit: 'g' },
                    { name: 'Plátanos verdes para tajadas', amount: 2, unit: 'unid' },
                    { name: 'Aceite vegetal', amount: 0.5, unit: 'taza' }
                ],
                instructions: [
                    'En una sartén grande, sofreír la cebolla picada en aceite hasta que esté transparente.',
                    'Agregar los frijoles rojos con un poco de su caldo y dejar reducir durante 3 minutos a fuego medio.',
                    'Incorporar el arroz blanco cocido y mezclar constantemente hasta que el arroz absorba el color del frijol y quede bien integrado.',
                    'En sartén aparte, freír tajadas delgadas de plátano verde hasta que estén crujientes y doradas.',
                    'Freír cortes gruesos de queso duro salado en aceite caliente hasta dorar la superficie.',
                    'Servir el Gallo Pinto caliente con el queso frito, tajadas y crema agria nica.'
                ]
            },
            'pinolillo': {
                id: 'pinolillo',
                title: 'Pinolillo en Jícara',
                category: 'bebida',
                categoryLabel: 'Bebida Tradicional',
                origin: 'Nicaragua',
                time: '15 Min',
                difficulty: 'Fácil',
                calories: '210 kcal',
                servings: 4,
                image: 'https://images.unsplash.com/photo-1544787219-7f47ccb76574?auto=format&fit=crop&w=800&q=80',
                description: 'Símbolo de la identidad nacional. Bebida elaborada con harina de maíz tostado con cacao entero, canela en raja y clavos de olor, servida helada en jícaras artesanales.',
                tip: 'Tostar el maíz junto con el cacao en un comal de barro le otorga el aroma ahumado autóctono.',
                ingredients: [
                    { name: 'Harina de Pinolillo (maíz tostado y cacao molido con canela)', amount: 1, unit: 'taza' },
                    { name: 'Agua bien fría o leche entera', amount: 1, unit: 'litro' },
                    { name: 'Dulce de atado (rapadura de dulce) o azúcar', amount: 0.75, unit: 'taza' },
                    { name: 'Hielo picado', amount: 2, unit: 'tazas' }
                ],
                instructions: [
                    'En una pichel o batidor de madera, colocar la harina de pinolillo molida.',
                    'Agregar el agua fría o leche poco a poco mientras se bate vigorosamente con molinillo de madera.',
                    'Endulzar al gusto con dulce de raspadura derretido o azúcar blanca.',
                    'Servir bien helado en jícaras artesanales con suficiente hielo picado.'
                ]
            },
            'tiste': {
                id: 'tiste',
                title: 'Tiste Nicaragüense',
                category: 'bebida',
                categoryLabel: 'Bebida Tradicional',
                origin: 'La Paz Centro / León',
                time: '15 Min',
                difficulty: 'Fácil',
                calories: '240 kcal',
                servings: 4,
                image: 'https://images.unsplash.com/photo-1517578239113-b03992ba353c?auto=format&fit=crop&w=800&q=80',
                description: 'Bebida tradicional muy similar al pinolillo pero con mayor proporción de cacao y especias achiotadas que le dan su característico color rojizo oscuro y sabor intenso.',
                tip: 'Batir energéticamente justo antes de tomar para mantener en suspensión el polvo especiado.',
                ingredients: [
                    { name: 'Polvo de Tiste (maíz tostado, cacao y canela fina)', amount: 1, unit: 'taza' },
                    { name: 'Agua helada o leche fresca', amount: 1, unit: 'litro' },
                    { name: 'Azúcar o dulce de panela', amount: 0.75, unit: 'taza' },
                    { name: 'Hielo en cubos', amount: 2, unit: 'tazas' }
                ],
                instructions: [
                    'Mezclar el polvo de tiste con el agua o leche fría en un pichel amplio.',
                    'Endulzar generosamente y batir con molinillo tradicional hasta formar espumita.',
                    'Servir en vasos altos o jarras de barro con abundante hielo.'
                ]
            },
            'chicha': {
                id: 'chicha',
                title: 'Chicha de Maíz Resobada',
                category: 'bebida',
                categoryLabel: 'Bebida Tradicional',
                origin: 'Chinandega / Masaya',
                time: '24 Horas',
                difficulty: 'Intermedio',
                calories: '290 kcal',
                servings: 8,
                image: 'https://images.unsplash.com/photo-1556881286-fc6915169721?auto=format&fit=crop&w=800&q=80',
                description: 'Bebida festiva rosada elaborada con maíz nacido o rosado cocido, ligeramente fermentado, endulzado con esencia de frambuesa o dulce de rapadura y servido muy frío en procesiones y fiestas patronales.',
                tip: 'Dejar reposar una noche entera a temperatura ambiente para alcanzar el grado óptimo de fermentación suave.',
                ingredients: [
                    { name: 'Maíz blanco o rojo lavado', amount: 1, unit: 'kg' },
                    { name: 'Dulce de panela o atado de dulce', amount: 2, unit: 'tapas' },
                    { name: 'Esencia de frambuesa o colorante rojo vegetal', amount: 1, unit: 'cucharadita' },
                    { name: 'Esencia de vainilla y pimienta chapa', amount: 1, unit: 'cucharadita' },
                    { name: 'Hielo abundante', amount: 1, unit: 'bolsa' }
                ],
                instructions: [
                    'Remojar el maíz durante 12 horas y luego molerlo finamente.',
                    'Cocer la masa diluida en agua a fuego lento revolviendo con cuchara de madera hasta espesar.',
                    'Agregar el dulce de panela rallado y dejar reposar toda la noche.',
                    'Al día siguiente, disolver con más agua helada, agregar esencia de frambuesa para dar el clásico color rosado y servir heladísimo.'
                ]
            },
            'macua': {
                id: 'macua',
                title: 'El Macuá (Coctel Nacional)',
                category: 'coctel',
                categoryLabel: 'Coctel Nacional',
                origin: 'Nicaragua',
                time: '5 Min',
                difficulty: 'Muy Fácil',
                calories: '190 kcal',
                servings: 1,
                image: 'https://images.unsplash.com/photo-1514362545857-3bc16c4c7d1b?auto=format&fit=crop&w=800&q=80',
                description: 'El cóctel oficial de Nicaragua creado en 2006. Preparado con Ron Blanco Nicaragüense (Flor de Caña), jugo de guayaba agria o dulce, jugo de maracuyá y un toque de limón.',
                tip: 'Agitar en coctelera con hielo frappé hasta que la copa quede escarchada.',
                ingredients: [
                    { name: 'Ron Blanco Nicaragüense 4 Años', amount: 1.5, unit: 'oz' },
                    { name: 'Jugo de guayaba natural', amount: 1.5, unit: 'oz' },
                    { name: 'Jugo de maracuyá sin azúcar', amount: 1, unit: 'oz' },
                    { name: 'Jugo de limón fresco', amount: 0.5, unit: 'oz' },
                    { name: 'Jarabe de azúcar simple', amount: 0.5, unit: 'oz' },
                    { name: 'Rodaja de naranja y cereza para decorar', amount: 1, unit: 'unid' }
                ],
                instructions: [
                    'En una coctelera con hielo, agregar el ron blanco nica, jugo de guayaba, maracuyá, limón y jarabe.',
                    'Agitar enérgicamente durante 15 segundos.',
                    'Colar y servir en un vaso alto (Highball) lleno de hielo fresco.',
                    'Decorar con una rodaja de naranja fresca y una cereza.'
                ]
            },
            'bunuelos': {
                id: 'bunuelos',
                title: 'Buñuelos de Yuca con Miel',
                category: 'postre',
                categoryLabel: 'Postre Tradicional',
                origin: 'Managua / Masaya',
                time: '40 Min',
                difficulty: 'Fácil',
                calories: '380 kcal',
                servings: 6,
                image: 'https://images.unsplash.com/photo-1578985545062-69928b1d9587?auto=format&fit=crop&w=800&q=80',
                description: 'Bocadillos fritos elaborados con mezcla de yuca rallada y queso blanco artesanal, bañados con una rica miel hirviente infusionada con pimienta de chapa y canela.',
                tip: 'El queso debe ser salado para lograr el contraste perfecto entre lo dulce de la miel y el toque ácido/salado del buñuelo.',
                ingredients: [
                    { name: 'Yuca cruda rallada finamente', amount: 500, unit: 'g' },
                    { name: 'Queso blanco salado rallado', amount: 400, unit: 'g' },
                    { name: 'Huevo entero', amount: 1, unit: 'unid' },
                    { name: 'Polvo de hornear', amount: 1, unit: 'cucharadita' },
                    { name: 'Dulce de panela o atado de dulce para la miel', amount: 1, unit: 'tapa' },
                    { name: 'Canela en raja y pimienta de chapa', amount: 2, unit: 'rajitas' }
                ],
                instructions: [
                    'Mezclar en un recipiente la yuca rallada, el queso salado, el huevo y el polvo de hornear hasta obtener una masa maleable.',
                    'Formar bolitas del tamaño de una pelota de golf.',
                    'Freír en aceite caliente a fuego medio hasta que estén doradas y crujientes por fuera y esponjosas por dentro.',
                    'Preparar la miel hirviendo el dulce de panela con agua, canela y pimienta de chapa hasta obtener un almíbar espeso.',
                    'Servir los buñuelos calientes bañados generosamente con la miel especiada.'
                ]
            }
        };

        // --- APP STATE ---
        let activeCategory = 'all';
        let searchQuery = '';
        let currentRecipeModal = null;
        let currentPortions = 4;
        let favorites = JSON.parse(localStorage.getItem('gastronic_favs') || '[]');
        
        // Timer state
        let timerInterval = null;
        let timerSeconds = 1500; // 25 mins default
        let isTimerRunning = false;

        // --- INITIALIZATION ---
        window.addEventListener('DOMContentLoaded', () => {
            lucide.createIcons();
            renderRecipesGrid();
            updateFavCounter();
            checkThemePreference();
        });

        function renderRecipesGrid() {
            const grid = document.getElementById('recipesGrid');
            const emptyState = document.getElementById('emptySearchState');
            const resultsCount = document.getElementById('resultsCount');

            let recipesArray = Object.values(recipesData);

            // Filter Category
            if (activeCategory !== 'all') {
                recipesArray = recipesArray.filter(r => r.category === activeCategory);
            }

            // Search query filter
            if (searchQuery.trim() !== '') {
                const q = searchQuery.toLowerCase();
                recipesArray = recipesArray.filter(r => 
                    r.title.toLowerCase().includes(q) || 
                    r.description.toLowerCase().includes(q) ||
                    r.origin.toLowerCase().includes(q)
                );
            }

            resultsCount.textContent = `Mostrando ${recipesArray.length} receta(s)`;

            if (recipesArray.length === 0) {
                grid.innerHTML = '';
                emptyState.classList.remove('hidden');
                return;
            }

            emptyState.classList.add('hidden');

            grid.innerHTML = recipesArray.map(recipe => {
                const isFav = favorites.includes(recipe.id);
                return `
                <div onclick="openRecipeModal('${recipe.id}')" class="group bg-white dark:bg-nica-cardDark rounded-3xl overflow-hidden border border-slate-200/80 dark:border-slate-800 shadow-sm recipe-card-hover cursor-pointer flex flex-col justify-between">
                    <div>
                        <!-- Image Container -->
                        <div class="relative h-52 overflow-hidden">
                            <img src="${recipe.image}" 
                                 alt="${recipe.title}" 
                                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                                 onerror="this.src='https://placehold.co/600x400/C85A32/FFFFFF?text=${encodeURIComponent(recipe.title)}'">
                            
                            <div class="absolute top-3 left-3 flex gap-2">
                                <span class="px-3 py-1 rounded-full text-[10px] font-extrabold uppercase tracking-wider bg-white/90 dark:bg-slate-900/90 backdrop-blur text-nica-terracotta shadow-sm">
                                    ${recipe.categoryLabel}
                                </span>
                                <span class="px-2.5 py-1 rounded-full text-[10px] font-semibold bg-slate-900/80 backdrop-blur text-white">
                                    ${recipe.origin}
                                </span>
                            </div>

                            <button onclick="event.stopPropagation(); toggleFavorite('${recipe.id}')" class="absolute top-3 right-3 p-2 rounded-full bg-white/80 dark:bg-slate-900/80 backdrop-blur text-slate-700 dark:text-slate-200 hover:text-nica-terracotta transition-colors shadow-sm">
                                <i data-lucide="heart" class="w-4 h-4 ${isFav ? 'text-nica-terracotta fill-nica-terracotta' : ''}"></i>
                            </button>
                        </div>

                        <!-- Card Info -->
                        <div class="p-5 space-y-2">
                            <h3 class="text-xl font-bold font-serif text-slate-900 dark:text-white group-hover:text-nica-terracotta transition-colors line-clamp-1">
                                ${recipe.title}
                            </h3>
                            <p class="text-xs text-slate-500 dark:text-slate-400 leading-relaxed line-clamp-2">
                                ${recipe.description}
                            </p>
                        </div>
                    </div>

                    <!-- Footer Attributes -->
                    <div class="px-5 pb-5 pt-2 border-t border-slate-100 dark:border-slate-800/60 flex items-center justify-between text-xs font-medium text-slate-600 dark:text-slate-300">
                        <span class="flex items-center gap-1.5">
                            <i data-lucide="clock" class="w-4 h-4 text-amber-500"></i> ${recipe.time}
                        </span>
                        <span class="flex items-center gap-1 text-nica-terracotta font-bold group-hover:translate-x-1 transition-transform">
                            Ver Receta <i data-lucide="chevron-right" class="w-4 h-4"></i>
                        </span>
                    </div>
                </div>
                `;
            }).join('');

            lucide.createIcons();
        }

        // FILTER LOGIC
        function filterCategory(cat) {
            activeCategory = cat;
            document.querySelectorAll('.cat-btn').forEach(btn => {
                if (btn.dataset.cat === cat) {
                    btn.classList.add('bg-nica-terracotta', 'text-white', 'shadow-md');
                    btn.classList.remove('bg-white', 'dark:bg-slate-800', 'text-slate-700', 'dark:text-slate-200');
                } else {
                    btn.classList.remove('bg-nica-terracotta', 'text-white', 'shadow-md');
                    btn.classList.add('bg-white', 'dark:bg-slate-800', 'text-slate-700', 'dark:text-slate-200');
                }
            });
            renderRecipesGrid();
        }

        function filterByOrigin(originName) {
            searchQuery = originName;
            document.getElementById('searchInput').value = originName;
            document.getElementById('mobileSearchInput').value = originName;
            renderRecipesGrid();
            window.scrollTo({ top: 450, behavior: 'smooth' });
        }

        function handleSearch() {
            searchQuery = document.getElementById('searchInput').value;
            renderRecipesGrid();
        }

        function handleMobileSearch() {
            searchQuery = document.getElementById('mobileSearchInput').value;
            renderRecipesGrid();
        }

        function resetFilters() {
            activeCategory = 'all';
            searchQuery = '';
            document.getElementById('searchInput').value = '';
            document.getElementById('mobileSearchInput').value = '';
            filterCategory('all');
        }

        function openRecipeModal(recipeId) {
            const recipe = recipesData[recipeId];
            if (!recipe) return;

            currentRecipeModal = recipe;
            currentPortions = recipe.servings;

            document.getElementById('modalTitle').textContent = recipe.title;
            document.getElementById('modalCategoryBadge').textContent = recipe.categoryLabel;
            document.getElementById('modalOriginBadge').textContent = recipe.origin;
            document.getElementById('modalDescription').textContent = recipe.description;
            document.getElementById('modalTime').textContent = recipe.time;
            document.getElementById('modalDifficulty').textContent = recipe.difficulty;
            document.getElementById('modalCalories').textContent = recipe.calories;
            document.getElementById('modalSecretTip').textContent = recipe.tip;
            
            const imgEl = document.getElementById('modalImage');
            imgEl.src = recipe.image;
            imgEl.onerror = () => { imgEl.src = `https://placehold.co/800x600/C85A32/FFFFFF?text=${encodeURIComponent(recipe.title)}`; };

            document.getElementById('portionCount').textContent = currentPortions;

            renderModalIngredients();
            renderModalInstructions();
            updateModalFavBtnState();

            const modal = document.getElementById('recipeModal');
            modal.classList.remove('hidden');
            document.body.style.overflow = 'hidden';

            lucide.createIcons();
        }

        function closeRecipeModal() {
            const modal = document.getElementById('recipeModal');
            modal.classList.add('hidden');
            document.body.style.overflow = 'auto';
            currentRecipeModal = null;
        }

        function updatePortions(delta) {
            if (!currentRecipeModal) return;
            const newCount = currentPortions + delta;
            if (newCount < 1 || newCount > 30) return;
            currentPortions = newCount;
            document.getElementById('portionCount').textContent = currentPortions;
            renderModalIngredients();
        }

        function renderModalIngredients() {
            if (!currentRecipeModal) return;
            const container = document.getElementById('modalIngredientsList');
            const ratio = currentPortions / currentRecipeModal.servings;

            container.innerHTML = currentRecipeModal.ingredients.map((ing, idx) => {
                let scaledAmount = (ing.amount * ratio).toFixed(1);
                if (scaledAmount.endsWith('.0')) scaledAmount = parseInt(scaledAmount);

                return `
                <label class="flex items-center space-x-3 p-2.5 rounded-xl hover:bg-slate-100 dark:hover:bg-slate-800/60 cursor-pointer transition-colors border border-transparent hover:border-slate-200 dark:hover:border-slate-700">
                    <input type="checkbox" class="w-4 h-4 rounded border-slate-300 text-nica-terracotta focus:ring-nica-terracotta">
                    <span class="font-bold text-nica-terracotta text-xs min-w-[60px]">
                        ${scaledAmount} ${ing.unit}
                    </span>
                    <span class="text-slate-700 dark:text-slate-200 flex-1">${ing.name}</span>
                </label>
                `;
            }).join('');
        }

        function renderModalInstructions() {
            if (!currentRecipeModal) return;
            const container = document.getElementById('modalInstructionsList');

            container.innerHTML = currentRecipeModal.instructions.map((step, idx) => `
                <div class="flex items-start space-x-3 p-3 rounded-2xl bg-slate-50 dark:bg-slate-800/40 border border-slate-100 dark:border-slate-800">
                    <div class="w-7 h-7 rounded-xl bg-nica-terracotta text-white font-extrabold text-xs flex items-center justify-center shrink-0 shadow-md">
                        ${idx + 1}
                    </div>
                    <p class="text-slate-700 dark:text-slate-200 leading-relaxed pt-0.5 text-xs sm:text-sm">
                        ${step}
                    </p>
                </div>
            `).join('');
        }

        function toggleFavorite(recipeId) {
            const idx = favorites.indexOf(recipeId);
            if (idx > -1) {
                favorites.splice(idx, 1);
                showToast('Receta removida de favoritos');
            } else {
                favorites.push(recipeId);
                showToast('¡Receta guardada en tus favoritos!');
            }
            localStorage.setItem('gastronic_favs', JSON.stringify(favorites));
            updateFavCounter();
            renderRecipesGrid();
        }

        function toggleFavoriteFromModal() {
            if (!currentRecipeModal) return;
            toggleFavorite(currentRecipeModal.id);
            updateModalFavBtnState();
        }

        function updateModalFavBtnState() {
            if (!currentRecipeModal) return;
            const btn = document.getElementById('modalFavBtn');
            const isFav = favorites.includes(currentRecipeModal.id);
            btn.innerHTML = `<i data-lucide="heart" class="w-5 h-5 ${isFav ? 'text-nica-terracotta fill-nica-terracotta' : 'text-slate-400'}"></i>`;
            lucide.createIcons();
        }

        function updateFavCounter() {
            const counter = document.getElementById('favCounter');
            counter.textContent = favorites.length;
            if (favorites.length > 0) {
                counter.classList.remove('hidden');
            } else {
                counter.classList.add('hidden');
            }
        }

        function openFavoritesModal() {
            const container = document.getElementById('favListContainer');
            if (favorites.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-8 text-slate-400">
                        <i data-lucide="heart-off" class="w-12 h-12 mx-auto mb-2 opacity-50"></i>
                        <p class="text-sm">Aún no tienes recetas favoritas guardadas.</p>
                    </div>
                `;
            } else {
                container.innerHTML = favorites.map(id => {
                    const r = recipesData[id];
                    if (!r) return '';
                    return `
                    <div onclick="closeFavoritesModal(); openRecipeModal('${r.id}')" class="flex items-center justify-between p-3 rounded-2xl bg-slate-50 dark:bg-slate-800 hover:bg-amber-500/10 cursor-pointer border border-slate-200 dark:border-slate-700 transition-colors">
                        <div class="flex items-center space-x-3">
                            <img src="${r.image}" alt="${r.title}" class="w-12 h-12 rounded-xl object-cover">
                            <div>
                                <h4 class="font-bold text-xs text-slate-900 dark:text-white">${r.title}</h4>
                                <span class="text-[10px] text-slate-500">${r.origin} • ${r.time}</span>
                            </div>
                        </div>
                        <button onclick="event.stopPropagation(); toggleFavorite('${r.id}'); openFavoritesModal();" class="p-2 text-slate-400 hover:text-red-500">
                            <i data-lucide="trash-2" class="w-4 h-4"></i>
                        </button>
                    </div>
                    `;
                }).join('');
            }

            document.getElementById('favModal').classList.remove('hidden');
            lucide.createIcons();
        }

        function closeFavoritesModal() {
            document.getElementById('favModal').classList.add('hidden');
        }

        function openKitchenTimerModal() {
            document.getElementById('timerModal').classList.remove('hidden');
        }

        function closeKitchenTimerModal() {
            document.getElementById('timerModal').classList.add('hidden');
        }

        function launchTimerFromModal() {
            closeRecipeModal();
            openKitchenTimerModal();
        }

        function setTimerMinutes(mins) {
            timerSeconds = mins * 60;
            updateTimerDisplay();
        }

        function updateTimerDisplay() {
            const m = Math.floor(timerSeconds / 60).toString().padStart(2, '0');
            const s = (timerSeconds % 60).toString().padStart(2, '0');
            document.getElementById('timerDisplay').textContent = `${m}:${s}`;
        }

        function toggleTimer() {
            const btn = document.getElementById('startTimerBtn');
            if (isTimerRunning) {
                clearInterval(timerInterval);
                isTimerRunning = false;
                btn.innerHTML = `<i data-lucide="play" class="w-4 h-4"></i><span>Continuar</span>`;
            } else {
                isTimerRunning = true;
                btn.innerHTML = `<i data-lucide="pause" class="w-4 h-4"></i><span>Pausar</span>`;
                timerInterval = setInterval(() => {
                    if (timerSeconds > 0) {
                        timerSeconds--;
                        updateTimerDisplay();
                    } else {
                        clearInterval(timerInterval);
                        isTimerRunning = false;
                        playTimerFinishedBeep();
                        showToast('⏰ ¡El tiempo de cocción ha terminado!');
                        btn.innerHTML = `<i data-lucide="play" class="w-4 h-4"></i><span>Iniciar</span>`;
                    }
                }, 1000);
            }
            lucide.createIcons();
        }

        function resetTimer() {
            clearInterval(timerInterval);
            isTimerRunning = false;
            timerSeconds = 1500;
            updateTimerDisplay();
            const btn = document.getElementById('startTimerBtn');
            btn.innerHTML = `<i data-lucide="play" class="w-4 h-4"></i><span>Iniciar</span>`;
            lucide.createIcons();
        }

        function playTimerFinishedBeep() {
            try {
                const ctx = new (window.AudioContext || window.webkitAudioContext)();
                const osc = ctx.createOscillator();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(880, ctx.currentTime);
                osc.connect(ctx.destination);
                osc.start();
                osc.stop(ctx.currentTime + 0.8);
            } catch (e) {
                console.log('Audio Context not allowed without interaction');
            }
        }

        // UTILITIES & TOASTS
        function copyRecipeLink() {
            document.execCommand('copy');
            showToast('¡Enlace a la receta copiado al portapapeles!');
        }

        function showToast(msg) {
            const toast = document.getElementById('toastNotification');
            document.getElementById('toastMessage').textContent = msg;
            toast.classList.remove('translate-y-20', 'opacity-0');
            setTimeout(() => {
                toast.classList.add('translate-y-20', 'opacity-0');
            }, 3000);
        }

        // DARK MODE TOGGLE
        function toggleDarkMode() {
            const isDark = document.documentElement.classList.toggle('dark');
            document.getElementById('themeIconMoon').classList.toggle('hidden', isDark);
            document.getElementById('themeIconSun').classList.toggle('hidden', !isDark);
            localStorage.setItem('gastronic_theme', isDark ? 'dark' : 'light');
        }

        function checkThemePreference() {
            const savedTheme = localStorage.getItem('gastronic_theme');
            if (savedTheme === 'dark' || (!savedTheme && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
                document.documentElement.classList.add('dark');
                document.getElementById('themeIconMoon').classList.add('hidden');
                document.getElementById('themeIconSun').classList.remove('hidden');
            }
        }
    </script>
</body>
</html>
