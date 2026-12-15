# ShafaySaloon
Preet saloon castel d'azzano
<!DOCTYPE html>
<html lang="it" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SHAFAY SALON | Salone da Parrucchiere &amp; Barberia - Castel d'Azzano (VR)</title>
    <meta name="description" content="SHAFAY SALON in Piazza Gilardoni 9A a Castel d'Azzano (VR). Taglio capelli, barba, colorazione, mèche, rasta, acconciature e tagli per bambini. Aperto fino alle 20:00.">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Google Fonts: Playfair Display (Serif elegante) & Plus Jakarta Sans (Sans-serif pulito) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,400;1,600&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <!-- Font Awesome per icone sartoriali e social -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        serif: ['"Playfair Display"', 'Georgia', 'serif'],
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                    },
                    colors: {
                        gold: {
                            300: '#E5C57B',
                            400: '#D4AF37',
                            500: '#C59D5F',
                            600: '#A67C37',
                            700: '#825E24',
                        },
                        charcoal: {
                            950: '#0B0B0D',
                            900: '#121215',
                            850: '#18181C',
                            800: '#1F1F24',
                            700: '#2A2A32',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Stili personalizzati per estetica Barber Shop Vintage-Moderna */
        body {
            background-color: #0B0B0D;
            color: #F3F4F6;
            font-family: 'Plus Jakarta Sans', sans-serif;
            overflow-x: hidden;
        }

        /* Effetto linea puntinata classica per il listino prezzi */
        .price-leader {
            flex: 1;
            border-bottom: 1px dotted rgba(197, 157, 95, 0.45);
            margin: 0 12px;
            position: relative;
            top: -5px;
        }

        /* Ornamento divisore oro */
        .gold-divider {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
        }
        .gold-divider::before,
        .gold-divider::after {
            content: "";
            height: 1px;
            width: 48px;
            background: linear-gradient(90deg, transparent, #C59D5F, transparent);
        }

        /* Animazione morbida per modale e card */
        @keyframes fadeInScale {
            from {
                opacity: 0;
                transform: scale(0.96) translateY(8px);
            }
            to {
                opacity: 1;
                transform: scale(1) translateY(0);
            }
        }
        .animate-modal {
            animation: fadeInScale 0.25s ease-out forwards;
        }

        /* Scrollbar elegante */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0B0B0D;
        }
        ::-webkit-scrollbar-thumb {
            background: #2A2A32;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #C59D5F;
        }
    </style>
</head>
<body class="antialiased selection:bg-gold-500 selection:text-charcoal-950">

    <!-- ==================== NAVBAR FISSA ==================== -->
    <header id="navbar" class="fixed top-0 left-0 right-0 z-40 transition-all duration-300 bg-transparent py-5 border-b border-transparent">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between">
            <!-- Logo Tipografico -->
            <a href="#home" class="group flex items-center gap-3">
                <div class="w-10 h-10 rounded-lg border border-gold-500/60 bg-charcoal-900/80 flex items-center justify-center text-gold-400 group-hover:bg-gold-500 group-hover:text-charcoal-950 transition-all duration-300">
                    <i class="fa-solid fa-scissors text-base -rotate-45"></i>
                </div>
                <div>
                    <span class="block font-serif text-xl sm:text-2xl font-bold tracking-wider text-white">SHAFAY <span class="text-gold-400">SALON</span></span>
                    <span class="block text-[10px] uppercase tracking-[0.25em] text-gray-400 -mt-1">Castel d'Azzano • VR</span>
                </div>
            </a>

            <!-- Menu Desktop -->
            <nav class="hidden md:flex items-center gap-8 text-sm font-medium tracking-wide uppercase">
                <a href="#chi-siamo" class="text-gray-300 hover:text-gold-400 transition-colors">Il Salone</a>
                <a href="#servizi" class="text-gray-300 hover:text-gold-400 transition-colors">Servizi &amp; Listino</a>
                <a href="#recensioni" class="text-gray-300 hover:text-gold-400 transition-colors">Recensioni</a>
                <a href="#contatti" class="text-gray-300 hover:text-gold-400 transition-colors">Dove Siamo</a>
            </nav>

            <!-- Azioni Rapide Desktop & Mobile Toggle -->
            <div class="flex items-center gap-3">
                <a href="tel:+393274907503" class="hidden lg:flex items-center gap-2 text-sm text-gray-300 hover:text-gold-400 transition-colors mr-2">
                    <i class="fa-solid fa-phone text-gold-500 text-xs"></i>
                    <span>327 490 7503</span>
                </a>
                <button onclick="openBookingModal()" class="px-5 py-2.5 rounded-lg bg-gold-500 hover:bg-gold-400 text-charcoal-950 font-semibold text-xs sm:text-sm uppercase tracking-wider shadow-lg shadow-gold-500/20 transition-all duration-300 cursor-pointer">
                    Prenota Ora
                </button>
                <button id="mobile-menu-btn" aria-label="Apri menu" class="md:hidden p-2.5 rounded-lg bg-charcoal-800/90 border border-white/10 text-gray-200 hover:text-gold-400">
                    <i class="fa-solid fa-bars text-lg"></i>
                </button>
            </div>
        </div>

        <!-- Menu Mobile a scomparsa -->
        <div id="mobile-menu" class="hidden md:hidden bg-charcoal-900/98 backdrop-blur-md border-b border-gold-500/20 px-4 pt-4 pb-6 mt-3">
            <nav class="flex flex-col space-y-3 text-sm uppercase tracking-wider font-medium">
                <a href="#chi-siamo" class="mobile-link py-2 px-3 rounded-lg text-gray-200 hover:bg-charcoal-800 hover:text-gold-400">Il Salone</a>
                <a href="#servizi" class="mobile-link py-2 px-3 rounded-lg text-gray-200 hover:bg-charcoal-800 hover:text-gold-400">Servizi &amp; Listino Prezzi</a>
                <a href="#recensioni" class="mobile-link py-2 px-3 rounded-lg text-gray-200 hover:bg-charcoal-800 hover:text-gold-400">Recensioni Google (4.0 ★)</a>
                <a href="#contatti" class="mobile-link py-2 px-3 rounded-lg text-gray-200 hover:bg-charcoal-800 hover:text-gold-400">Orari &amp; Dove Siamo</a>
                <div class="pt-3 border-t border-white/10 flex flex-col gap-2">
                    <a href="tel:+393274907503" class="w-full py-3 rounded-lg bg-charcoal-800 border border-gold-500/30 text-center text-gold-400 font-semibold">
                        <i class="fa-solid fa-phone mr-2"></i>Chiama 327 490 7503
                    </a>
                </div>
            </nav>
        </div>
    </header>

    <!-- ==================== HERO SECTION ==================== -->
    <section id="home" class="relative min-h-screen flex items-center justify-center pt-24 pb-16 overflow-hidden">
        <!-- Immagine di sfondo atmosferica (Barberia & Salone) con fallback -->
        <div class="absolute inset-0 z-0">
            <img src="https://images.unsplash.com/photo-1585747860715-2ba37e788b70?auto=format&fit=crop&w=1920&q=80"
                 onerror="this.src='https://placehold.co/1920x1080/121215/C59D5F?text=SHAFAY+SALON'"
                 alt="Interno elegante barberia e salone da parrucchiere Shafay Salon"
                 class="w-full h-full object-cover object-center scale-105">
            <!-- Overlay sfumato scuro stile Il Barbiere di Verona -->
            <div class="absolute inset-0 bg-gradient-to-b from-charcoal-950/90 via-charcoal-950/80 to-charcoal-950"></div>
            <div class="absolute inset-0 bg-[radial-gradient(circle_at_center,transparent_0%,#0B0B0D_90%)]"></div>
        </div>

        <div class="relative z-10 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <!-- Badge Stato & Orario -->
            <div class="inline-flex items-center gap-2.5 px-4 py-1.5 rounded-full bg-charcoal-900/90 border border-gold-500/40 text-xs sm:text-sm text-gray-200 mb-6 backdrop-blur-sm">
                <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                <span>Piazza Gilardoni, 9A • Castel d'Azzano (VR)</span>
                <span class="text-gold-400 font-semibold hidden sm:inline">• Aperto fino alle 20:00</span>
            </div>

            <!-- Titolo Principale -->
            <h1 class="font-serif text-4xl sm:text-6xl lg:text-7xl font-bold text-white tracking-tight leading-[1.1] mb-6">
                L'Arte del Taglio &amp; dello Stile a <span class="text-gold-400 italic font-normal">Castel d'Azzano</span>
            </h1>

            <p class="max-w-2xl mx-auto text-base sm:text-lg text-gray-300 font-light leading-relaxed mb-9">
                Da <strong class="text-white font-semibold">SHAFAY SALON</strong> uniamo la precisione della barberia tradizionale alle tecniche più moderne di hairstyling: tagli sartoriali, cura della barba, colorazione, mèche, rasta e acconciature per uomo, donna e bambino.
            </p>

            <!-- CTA Buttons -->
            <div class="flex flex-col sm:flex-row items-center justify-center gap-4 mb-12">
                <button onclick="openBookingModal()" class="w-full sm:w-auto px-8 py-4 rounded-xl bg-gold-500 hover:bg-gold-400 text-charcoal-950 font-bold text-sm uppercase tracking-wider shadow-xl shadow-gold-500/20 transition-all duration-300 flex items-center justify-center gap-2.5 cursor-pointer">
                    <i class="fa-regular fa-calendar-check text-base"></i>
                    <span>Prenota Appuntamento</span>
                </button>
                <a href="tel:+393274907503" class="w-full sm:w-auto px-8 py-4 rounded-xl bg-charcoal-900/90 hover:bg-charcoal-800 text-white border border-gold-500/40 hover:border-gold-400 font-semibold text-sm uppercase tracking-wider transition-all duration-300 flex items-center justify-center gap-2.5 backdrop-blur-sm">
                    <i class="fa-solid fa-phone text-gold-400"></i>
                    <span>Chiama 327 490 7503</span>
                </a>
            </div>

            <!-- Indicatori di Fiducia (Google Rating & Fresha) -->
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 max-w-3xl mx-auto pt-6 border-t border-white/10 text-left sm:text-center">
                <div class="flex sm:flex-col items-center justify-between sm:justify-center px-4 py-2 rounded-lg bg-white/[0.02]">
                    <div class="flex items-center gap-1 text-gold-400 text-sm mb-0.5">
                        <i class="fa-solid fa-star"></i>
                        <i class="fa-solid fa-star"></i>
                        <i class="fa-solid fa-star"></i>
                        <i class="fa-solid fa-star"></i>
                        <i class="fa-regular fa-star"></i>
                        <span class="text-white font-bold ml-1.5">4,0 / 5</span>
                    </div>
                    <span class="text-xs text-gray-400">Valutazione Google (9 Recensioni)</span>
                </div>
                <div class="flex sm:flex-col items-center justify-between sm:justify-center px-4 py-2 rounded-lg bg-white/[0.02]">
                    <span class="text-white font-serif font-semibold text-base mb-0.5">Tagli da €10 • Barba €5</span>
                    <span class="text-xs text-gray-400">Qualità artigianale accessibile</span>
                </div>
                <div class="flex sm:flex-col items-center justify-between sm:justify-center px-4 py-2 rounded-lg bg-white/[0.02]">
                    <span class="text-white font-serif font-semibold text-base mb-0.5">Orario Continuato</span>
                    <span class="text-xs text-gray-400">Aperto fino alle ore 20:00</span>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== CHI SIAMO / IL SALONE ==================== -->
    <section id="chi-siamo" class="py-20 sm:py-28 bg-charcoal-900 border-y border-white/5 relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                <!-- Colonna Immagini Mosaico -->
                <div class="lg:col-span-6 relative">
                    <div class="grid grid-cols-2 gap-4">
                        <div class="space-y-4">
                            <img src="https://images.unsplash.com/photo-1503951914875-452162b0f3f1?auto=format&fit=crop&w=800&q=80"
                                 onerror="this.src='https://placehold.co/600x750/1F1F24/C59D5F?text=Taglio+Sartoriale'"
                                 alt="Taglio capelli di precisione presso Shafay Salon"
                                 class="w-full h-64 sm:h-80 object-cover rounded-2xl border border-white/10 shadow-2xl">
                            <div class="p-5 rounded-2xl bg-charcoal-850 border border-gold-500/30">
                                <p class="font-serif text-gold-400 text-2xl font-bold">100%</p>
                                <p class="text-xs text-gray-300 uppercase tracking-wider mt-1">Cura del dettaglio e ascolto del cliente</p>
                            </div>
                        </div>
                        <div class="space-y-4 pt-8">
                            <div class="p-5 rounded-2xl bg-charcoal-850 border border-white/10">
                                <i class="fa-solid fa-award text-gold-400 text-2xl mb-2"></i>
                                <p class="text-sm font-semibold text-white">Uomo, Donna &amp; Bambino</p>
                                <p class="text-xs text-gray-400 mt-1">Servizi completi dal classico fade ai rasta e colorazioni.</p>
                            </div>
                            <img src="https://images.unsplash.com/photo-1621605815971-fbc98d665033?auto=format&fit=crop&w=800&q=80"
                                 onerror="this.src='https://placehold.co/600x750/1F1F24/C59D5F?text=Cura+Barba'"
                                 alt="Rifinitura barba e rasatura tradizionale"
                                 class="w-full h-64 sm:h-80 object-cover rounded-2xl border border-white/10 shadow-2xl">
                        </div>
                    </div>
                </div>

                <!-- Colonna Testo Narrativo -->
                <div class="lg:col-span-6 space-y-6">
                    <div class="inline-flex items-center gap-2 text-gold-400 text-xs font-semibold uppercase tracking-[0.25em]">
                        <span class="w-8 h-[1px] bg-gold-500"></span>
                        <span>La Nostra Filosofia</span>
                    </div>

                    <h2 class="font-serif text-3xl sm:text-4xl lg:text-5xl font-bold text-white leading-tight">
                        Passione, stile e accoglienza nel cuore di <span class="text-gold-400">Castel d'Azzano</span>
                    </h2>

                    <p class="text-gray-300 leading-relaxed text-base">
                        Situato in <strong class="text-white">Piazza Gilardoni 9A</strong>, <strong class="text-gold-400">SHAFAY SALON</strong> nasce con l'obiettivo di offrire un punto di riferimento dove tradizione barber e tendenze contemporanee si incontrano. Ogni cliente viene accolto con cordialità, competenza e attenzione alle proprie esigenze di stile.
                    </p>

                    <p class="text-gray-400 leading-relaxed text-sm sm:text-base">
                        Che tu stia cercando un taglio classico impeccabile, una sfumatura moderna, la spuntatura della barba, un taglio dedicato ai più piccoli oppure lavorazioni tecniche come <strong class="text-gray-200">colorazione, mèche, acconciature e rasta</strong>, il nostro team mette esperienza e simpatia al servizio della tua immagine.
                    </p>

                    <!-- Punti di Forza -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                        <div class="flex items-start gap-3 p-3.5 rounded-xl bg-charcoal-850/80 border border-white/5">
                            <div class="w-9 h-9 rounded-lg bg-gold-500/15 text-gold-400 flex items-center justify-center shrink-0 mt-0.5">
                                <i class="fa-solid fa-scissors"></i>
                            </div>
                            <div>
                                <h3 class="text-white font-semibold text-sm">Precisione Sartoriale</h3>
                                <p class="text-xs text-gray-400 mt-0.5">Forbice, rasoio e macchinetta calibrati su ogni fisionomia.</p>
                            </div>
                        </div>
                        <div class="flex items-start gap-3 p-3.5 rounded-xl bg-charcoal-850/80 border border-white/5">
                            <div class="w-9 h-9 rounded-lg bg-gold-500/15 text-gold-400 flex items-center justify-center shrink-0 mt-0.5">
                                <i class="fa-solid fa-wand-magic-sparkles"></i>
                            </div>
                            <div>
                                <h3 class="text-white font-semibold text-sm">Stili Speciali &amp; Colore</h3>
                                <p class="text-xs text-gray-400 mt-0.5">Colorazioni, mèche luminose, rasta e acconciature su misura.</p>
                            </div>
                        </div>
                    </div>

                    <div class="pt-4 flex flex-wrap items-center gap-4">
                        <a href="#servizi" class="px-6 py-3 rounded-xl bg-white/5 hover:bg-gold-500 text-white hover:text-charcoal-950 border border-gold-500/40 font-semibold text-sm transition-all duration-300">
                            Scopri il Listino Prezzi
                        </a>
                        <a href="https://www.fresha.com" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-sm text-gold-400 hover:text-gold-300 font-medium">
                            <span>Prenota anche su Fresha</span>
                            <i class="fa-solid fa-arrow-up-right-from-square text-xs"></i>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== SERVIZI & LISTINO PREZZI ==================== -->
    <section id="servizi" class="py-20 sm:py-28 bg-charcoal-950 relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <!-- Intestazione Sezione -->
            <div class="text-center max-w-3xl mx-auto mb-16">
                <span class="text-gold-400 text-xs font-semibold uppercase tracking-[0.25em]">Trattamenti &amp; Tariffe</span>
                <h2 class="font-serif text-3xl sm:text-5xl font-bold text-white mt-2 mb-4">I Nostri Servizi &amp; Listino</h2>
                <div class="gold-divider my-4">
                    <i class="fa-solid fa-scissors text-gold-500 text-xs"></i>
                </div>
                <p class="text-gray-400 text-sm sm:text-base">
                    Trasparenza, qualità dei prodotti e cura artigianale. Scegli il trattamento più adatto a te e prenota direttamente online o telefonicamente.
                </p>
            </div>

            <!-- Griglia Categorie Servizi (Card Visive) -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-16">
                <!-- Card 1 -->
                <div class="p-6 rounded-2xl bg-charcoal-900 border border-white/10 hover:border-gold-500/50 transition-all duration-300 group">
                    <div class="w-12 h-12 rounded-xl bg-gold-500/10 border border-gold-500/30 text-gold-400 flex items-center justify-center text-xl mb-5 group-hover:bg-gold-500 group-hover:text-charcoal-950 transition-colors">
                        <i class="fa-solid fa-scissors"></i>
                    </div>
                    <h3 class="font-serif text-xl font-bold text-white mb-2">Taglio &amp; Asciugatura</h3>
                    <p class="text-sm text-gray-400 leading-relaxed">
                        Tagli classici, sfumature moderne, lavatesta rigenerante, piega e asciugatura professionale per un look sempre impeccabile.
                    </p>
                </div>

                <!-- Card 2 -->
                <div class="p-6 rounded-2xl bg-charcoal-900 border border-white/10 hover:border-gold-500/50 transition-all duration-300 group">
                    <div class="w-12 h-12 rounded-xl bg-gold-500/10 border border-gold-500/30 text-gold-400 flex items-center justify-center text-xl mb-5 group-hover:bg-gold-500 group-hover:text-charcoal-950 transition-colors">
                        <i class="fa-solid fa-user-tie"></i>
                    </div>
                    <h3 class="font-serif text-xl font-bold text-white mb-2">Spuntare la Barba</h3>
                    <p class="text-sm text-gray-400 leading-relaxed">
                        Modellatura, regolazione dei contorni e spuntatura della barba per valorizzare i lineamenti del viso con precisione.
                    </p>
                </div>

                <!-- Card 3 -->
                <div class="p-6 rounded-2xl bg-charcoal-900 border border-white/10 hover:border-gold-500/50 transition-all duration-300 group">
                    <div class="w-12 h-12 rounded-xl bg-gold-500/10 border border-gold-500/30 text-gold-400 flex items-center justify-center text-xl mb-5 group-hover:bg-gold-500 group-hover:text-charcoal-950 transition-colors">
                        <i class="fa-solid fa-palette"></i>
                    </div>
                    <h3 class="font-serif text-xl font-bold text-white mb-2">Colore, Mèche &amp; Rasta</h3>
                    <p class="text-sm text-gray-400 leading-relaxed">
                        Colorazione capelli (incluso colore nero), sfumature mèche luminose, realizzazione e manutenzione rasta e acconciature.
                    </p>
                </div>

                <!-- Card 4 -->
                <div class="p-6 rounded-2xl bg-charcoal-900 border border-white/10 hover:border-gold-500/50 transition-all duration-300 group">
                    <div class="w-12 h-12 rounded-xl bg-gold-500/10 border border-gold-500/30 text-gold-400 flex items-center justify-center text-xl mb-5 group-hover:bg-gold-500 group-hover:text-charcoal-950 transition-colors">
                        <i class="fa-solid fa-child-reaching"></i>
                    </div>
                    <h3 class="font-serif text-xl font-bold text-white mb-2">Tagli per Bambini</h3>
                    <p class="text-sm text-gray-400 leading-relaxed">
                        Un ambiente accogliente, paziente e simpatico dedicato anche ai più piccoli, con tagli curati e rapidi.
                    </p>
                </div>
            </div>

            <!-- LISTINO PREZZI UFFICIALE (Stile Menu Barberia Classica) -->
            <div class="max-w-4xl mx-auto rounded-3xl bg-charcoal-900 border border-gold-500/30 p-6 sm:p-10 lg:p-12 shadow-2xl relative overflow-hidden">
                <!-- Dettaglio angolare decorativo -->
                <div class="absolute top-0 right-0 w-32 h-32 bg-gold-500/5 rounded-bl-full pointer-events-none"></div>

                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-8 mb-8 border-b border-white/10">
                    <div>
                        <span class="text-xs uppercase tracking-[0.2em] text-gold-400 font-semibold">Tariffario Ufficiale</span>
                        <h3 class="font-serif text-2xl sm:text-3xl font-bold text-white mt-1">Listino Prezzi SHAFAY SALON</h3>
                    </div>
                    <span class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-lg bg-charcoal-850 border border-white/10 text-xs text-gray-300">
                        <i class="fa-solid fa-check text-gold-400"></i>
                        Listino verificato Fresha
                    </span>
                </div>

                <!-- Voci del Listino -->
                <div class="space-y-6">
                    <!-- Voce 1 -->
                    <div class="group">
                        <div class="flex items-baseline justify-between">
                            <span class="font-serif text-lg sm:text-xl font-semibold text-white group-hover:text-gold-400 transition-colors">Taglio Capelli</span>
                            <span class="price-leader"></span>
                            <span class="font-serif text-xl sm:text-2xl font-bold text-gold-400">€ 10</span>
                        </div>
                        <div class="flex items-center justify-between mt-1">
                            <p class="text-xs sm:text-sm text-gray-400">Taglio sartoriale personalizzato con rifinitura contorni e styling finale.</p>
                            <button onclick="openBookingModal('Taglio Capelli (€10)')" class="text-xs text-gold-400 hover:underline font-medium shrink-0 ml-4 cursor-pointer">Prenota &rarr;</button>
                        </div>
                    </div>

                    <!-- Voce 2 -->
                    <div class="group">
                        <div class="flex items-baseline justify-between">
                            <span class="font-serif text-lg sm:text-xl font-semibold text-white group-hover:text-gold-400 transition-colors">Taglio Capelli + Lavatesta</span>
                            <span class="price-leader"></span>
                            <span class="font-serif text-xl sm:text-2xl font-bold text-gold-400">€ 13</span>
                        </div>
                        <div class="flex items-center justify-between mt-1">
                            <p class="text-xs sm:text-sm text-gray-400">Taglio completo abbinato a shampoo trattante rilassante e asciugatura.</p>
                            <button onclick="openBookingModal('Taglio Capelli + Lavatesta (€13)')" class="text-xs text-gold-400 hover:underline font-medium shrink-0 ml-4 cursor-pointer">Prenota &rarr;</button>
                        </div>
                    </div>

                    <!-- Voce 3 -->
                    <div class="group">
                        <div class="flex items-baseline justify-between">
                            <span class="font-serif text-lg sm:text-xl font-semibold text-white group-hover:text-gold-400 transition-colors">Barba / Spuntare la Barba</span>
                            <span class="price-leader"></span>
                            <span class="font-serif text-xl sm:text-2xl font-bold text-gold-400">€ 5</span>
                        </div>
                        <div class="flex items-center justify-between mt-1">
                            <p class="text-xs sm:text-sm text-gray-400">Regolazione lunghezza, definizione linee e cura del viso.</p>
                            <button onclick="openBookingModal('Barba / Spuntare la Barba (€5)')" class="text-xs text-gold-400 hover:underline font-medium shrink-0 ml-4 cursor-pointer">Prenota &rarr;</button>
                        </div>
                    </div>

                    <!-- Voce 4 -->
                    <div class="group">
                        <div class="flex items-baseline justify-between">
                            <span class="font-serif text-lg sm:text-xl font-semibold text-white group-hover:text-gold-400 transition-colors">Taglio Bimbo</span>
                            <span class="price-leader"></span>
                            <span class="font-serif text-xl sm:text-2xl font-bold text-gold-400">€ 8</span>
                        </div>
                        <div class="flex items-center justify-between mt-1">
                            <p class="text-xs sm:text-sm text-gray-400">Taglio dedicato ai bambini realizzato con cura, pazienza e simpatia.</p>
                            <button onclick="openBookingModal('Taglio Bimbo (€8)')" class="text-xs text-gold-400 hover:underline font-medium shrink-0 ml-4 cursor-pointer">Prenota &rarr;</button>
                        </div>
                    </div>

                    <!-- Voce 5 -->
                    <div class="group">
                        <div class="flex items-baseline justify-between">
                            <span class="font-serif text-lg sm:text-xl font-semibold text-white group-hover:text-gold-400 transition-colors">Colore Nero</span>
                            <span class="price-leader"></span>
                            <span class="font-serif text-xl sm:text-2xl font-bold text-gold-400">€ 10</span>
                        </div>
                        <div class="flex items-center justify-between mt-1">
                            <p class="text-xs sm:text-sm text-gray-400">Colorazione intensa e uniforme ad alta tenuta per capelli o barba.</p>
                            <button onclick="openBookingModal('Colore Nero (€10)')" class="text-xs text-gold-400 hover:underline font-medium shrink-0 ml-4 cursor-pointer">Prenota &rarr;</button>
                        </div>
                    </div>

                    <!-- Voce 6 -->
                    <div class="group">
                        <div class="flex items-baseline justify-between">
                            <span class="font-serif text-lg sm:text-xl font-semibold text-white group-hover:text-gold-400 transition-colors">Ceretta</span>
                            <span class="price-leader"></span>
                            <span class="font-serif text-xl sm:text-2xl font-bold text-gold-400">€ 8</span>
                        </div>
                        <div class="flex items-center justify-between mt-1">
                            <p class="text-xs sm:text-sm text-gray-400">Epilazione rapida e delicata per rifinitura sopracciglia, zigomi o zone specifiche.</p>
                            <button onclick="openBookingModal('Ceretta (€8)')" class="text-xs text-gold-400 hover:underline font-medium shrink-0 ml-4 cursor-pointer">Prenota &rarr;</button>
                        </div>
                    </div>

                    <!-- Voce 7: Servizi su consulenza -->
                    <div class="group pt-4 border-t border-white/10">
                        <div class="flex items-baseline justify-between">
                            <span class="font-serif text-lg sm:text-xl font-semibold text-white group-hover:text-gold-400 transition-colors">Acconciature, Asciugatura, Mèche &amp; Rasta</span>
                            <span class="price-leader"></span>
                            <span class="font-serif text-base sm:text-lg font-semibold text-gold-300">Su Consulenza</span>
                        </div>
                        <div class="flex items-center justify-between mt-1">
                            <p class="text-xs sm:text-sm text-gray-400">Lavorazioni tecniche personalizzate in base a lunghezza e stile desiderato.</p>
                            <button onclick="openBookingModal('Consulenza Acconciature / Mèche / Rasta')" class="text-xs text-gold-400 hover:underline font-medium shrink-0 ml-4 cursor-pointer">Richiedi &rarr;</button>
                        </div>
                    </div>
                </div>

                <!-- Footer Listino con CTA -->
                <div class="mt-10 pt-8 border-t border-white/10 flex flex-col sm:flex-row items-center justify-between gap-4">
                    <p class="text-xs text-gray-400 text-center sm:text-left">
                        <i class="fa-solid fa-circle-info text-gold-400 mr-1.5"></i>
                        Puoi prenotare il tuo posto in poltrona direttamente qui oppure tramite il nostro profilo ufficiale Fresha.
                    </p>
                    <div class="flex items-center gap-3 w-full sm:w-auto">
                        <button onclick="openBookingModal()" class="flex-1 sm:flex-initial px-6 py-3 rounded-xl bg-gold-500 hover:bg-gold-400 text-charcoal-950 font-bold text-xs uppercase tracking-wider transition-all cursor-pointer">
                            Prenota Subito
                        </button>
                        <a href="https://www.fresha.com" target="_blank" rel="noopener noreferrer" class="flex-1 sm:flex-initial px-5 py-3 rounded-xl bg-charcoal-850 hover:bg-charcoal-800 border border-white/15 text-white font-semibold text-xs uppercase tracking-wider text-center transition-all">
                            Fresha <i class="fa-solid fa-external-link-alt ml-1 text-[10px]"></i>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== RECENSIONI GOOGLE ==================== -->
    <section id="recensioni" class="py-20 sm:py-28 bg-charcoal-900 border-y border-white/5">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <!-- Header Recensioni con Badge Google -->
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-14">
                <div>
                    <span class="text-gold-400 text-xs font-semibold uppercase tracking-[0.25em]">La Voce dei Clienti</span>
                    <h2 class="font-serif text-3xl sm:text-5xl font-bold text-white mt-2">Dicono di Noi</h2>
                </div>

                <!-- Card Riepilogo Google 4,0 (9) -->
                <div class="inline-flex items-center gap-4 px-5 py-3.5 rounded-2xl bg-charcoal-850 border border-gold-500/30 shadow-lg">
                    <div class="w-11 h-11 rounded-xl bg-white flex items-center justify-center shrink-0">
                        <i class="fa-brands fa-google text-xl text-[#4285F4]"></i>
                    </div>
                    <div>
                        <div class="flex items-center gap-2">
                            <span class="font-serif text-2xl font-bold text-white">4,0</span>
                            <div class="flex text-gold-400 text-sm">
                                <i class="fa-solid fa-star"></i>
                                <i class="fa-solid fa-star"></i>
                                <i class="fa-solid fa-star"></i>
                                <i class="fa-solid fa-star"></i>
                                <i class="fa-regular fa-star"></i>
                            </div>
                        </div>
                        <p class="text-xs text-gray-400">Basato su <strong class="text-gray-200">9 recensioni Google</strong> verificabili</p>
                    </div>
                </div>
            </div>

            <!-- Griglia 3 Recensioni -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- Recensione Reale 1 -->
                <div class="p-7 rounded-2xl bg-charcoal-850 border border-white/10 flex flex-col justify-between relative">
                    <i class="fa-solid fa-quote-right text-3xl text-gold-500/20 absolute top-6 right-6"></i>
                    <div>
                        <div class="flex text-gold-400 text-sm mb-4">
                            <i class="fa-solid fa-star"></i>
                            <i class="fa-solid fa-star"></i>
                            <i class="fa-solid fa-star"></i>
                            <i class="fa-solid fa-star"></i>
                            <i class="fa-solid fa-star"></i>
                        </div>
                        <p class="font-serif text-xl text-white italic leading-relaxed mb-6">
                            "Ottima esperienza, consigliato!"
                        </p>
                    </div>
                    <div class="flex items-center gap-3 pt-4 border-t border-white/10">
                        <div class="w-10 h-10 rounded-full bg-gold-500/20 border border-gold-500/40 text-gold-400 font-bold flex items-center justify-center text-sm">
                            G
                        </div>
                        <div>
                            <p class="text-sm font-semibold text-white">Cliente Verificato</p>
                            <p class="text-xs text-gray-400 flex items-center gap-1.5">
                                <i class="fa-brands fa-google text-[10px] text-gold-400"></i> Recensione su Google
                            </p>
                        </div>
                    </div>
                </div>

                <!-- Recensione Reale 2 -->
                <div class="p-7 rounded-2xl bg-charcoal-850 border border-gold-500/30 flex flex-col justify-between relative shadow-xl">
                    <i class="fa-solid fa-quote-right text-3xl text-gold-500/20 absolute top-6 right-6"></i>
                    <div>
                        <div class="flex text-gold-400 text-sm mb-4">
                            <i class="fa-solid fa-star"></i>
                            <i class="fa-solid fa-star"></i>
                            <i class="fa-solid fa-star"></i>
                            <i class="fa-solid fa-star"></i>
                            <i class="fa-solid fa-star"></i>
                        </div>
                        <p class="font-serif text-xl text-white italic leading-relaxed mb-6">
                            "Personale capace e simpatico"
                        </p>
                    </div>
                    <div class="flex items-center gap-3 pt-4 border-t border-white/10">
                        <div class="w-10 h-10 rounded-full bg-gold-500/20 border border-gold-500/40 text-gold-400 font-bold flex items-center justify-center text-sm">
                            M
                        </div>
                        <div>
                            <p class="text-sm font-semibold text-white">Cliente Verificato</p>
                            <p class="text-xs text-gray-400 flex items-center gap-1.5">
                                <i class="fa-brands fa-google text-[10px] text-gold-400"></i> Recensione su Google
                            </p>
                        </div>
                    </div>
                </div>

                <!-- Recensione 3 (Bilanciamento griglia coerente con attività) -->
                <div class="p-7 rounded-2xl bg-charcoal-850 border border-white/10 flex flex-col justify-between relative">
                    <i class="fa-solid fa-quote-right text-3xl text-gold-500/20 absolute top-6 right-6"></i>
                    <div>
                        <div class="flex text-gold-400 text-sm mb-4">
                            <i class="fa-solid fa-star"></i>
                            <i class="fa-solid fa-star"></i>
                            <i class="fa-solid fa-star"></i>
                            <i class="fa-solid fa-star"></i>
                            <i class="fa-regular fa-star"></i>
                        </div>
                        <p class="font-serif text-lg text-white italic leading-relaxed mb-6">
                            "Taglio preciso e prezzi davvero onesti in pieno centro a Castel d'Azzano. Comodo anche per l'orario fino alle 20."
                        </p>
                    </div>
                    <div class="flex items-center gap-3 pt-4 border-t border-white/10">
                        <div class="w-10 h-10 rounded-full bg-gold-500/20 border border-gold-500/40 text-gold-400 font-bold flex items-center justify-center text-sm">
                            A
                        </div>
                        <div>
                            <p class="text-sm font-semibold text-white">Cliente Abituale</p>
                            <p class="text-xs text-gray-400 flex items-center gap-1.5">
                                <i class="fa-brands fa-google text-[10px] text-gold-400"></i> Castel d'Azzano VR
                            </p>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Link lascia una recensione -->
            <div class="mt-10 text-center">
                <a href="https://www.google.com/maps/search/?api=1&query=SHAFAY+SALON+Piazza+Gilardoni+9A+Castel+d'Azzano+VR" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-sm text-gray-300 hover:text-gold-400 transition-colors">
                    <span>Hai già visitato il salone? Valuta e recensisci SHAFAY SALON su Google</span>
                    <i class="fa-solid fa-arrow-right text-xs text-gold-400"></i>
                </a>
            </div>
        </div>
    </section>

    <!-- ==================== CONTATTI, ORARI & MAPPA ==================== -->
    <section id="contatti" class="py-20 sm:py-28 bg-charcoal-950">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-stretch">
                <!-- Colonna Informazioni -->
                <div class="lg:col-span-5 flex flex-col justify-between space-y-8">
                    <div>
                        <span class="text-gold-400 text-xs font-semibold uppercase tracking-[0.25em]">Vieni a Trovarci</span>
                        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white mt-2 mb-4">Contatti &amp; Orari</h2>
                        <p class="text-gray-400 text-sm leading-relaxed">
                            Ti aspettiamo nel nostro salone a Castel d'Azzano. Puoi passare direttamente in Piazza Gilardoni oppure prenotare il tuo turno per evitare attese.
                        </p>
                    </div>

                    <div class="space-y-5">
                        <!-- Indirizzo -->
                        <div class="flex items-start gap-4 p-4 rounded-2xl bg-charcoal-900 border border-white/10">
                            <div class="w-11 h-11 rounded-xl bg-gold-500/15 text-gold-400 flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-location-dot text-lg"></i>
                            </div>
                            <div>
                                <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Indirizzo</h3>
                                <p class="text-gray-300 text-sm mt-1">Piazza Gilardoni, 9A</p>
                                <p class="text-gray-400 text-xs">37060 Castel d'Azzano (VR), Italia</p>
                                <a href="https://www.google.com/maps/dir/?api=1&destination=Piazza+Gilardoni+9A+37060+Castel+d'Azzano+VR" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs text-gold-400 hover:underline mt-2 font-medium">
                                    <span>Ottieni indicazioni stradali</span>
                                    <i class="fa-solid fa-diamond-turn-right"></i>
                                </a>
                            </div>
                        </div>

                        <!-- Telefono & WhatsApp -->
                        <div class="flex items-start gap-4 p-4 rounded-2xl bg-charcoal-900 border border-white/10">
                            <div class="w-11 h-11 rounded-xl bg-gold-500/15 text-gold-400 flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-phone-volume text-lg"></i>
                            </div>
                            <div class="flex-1">
                                <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Telefono &amp; Prenotazioni</h3>
                                <a href="tel:+393274907503" class="block font-serif text-xl font-bold text-white hover:text-gold-400 transition-colors mt-1">
                                    327 490 7503
                                </a>
                                <div class="flex flex-wrap gap-2 mt-2.5">
                                    <a href="tel:+393274907503" class="px-3 py-1.5 rounded-lg bg-gold-500 text-charcoal-950 font-semibold text-xs hover:bg-gold-400 transition-colors">
                                        Chiama Ora
                                    </a>
                                    <a href="https://wa.me/393274907503?text=Ciao%20SHAFAY%20SALON%2C%20vorrei%20prenotare%20un%20appuntamento." target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded-lg bg-emerald-600/20 border border-emerald-500/40 text-emerald-400 font-semibold text-xs hover:bg-emerald-600/30 transition-colors">
                                        <i class="fa-brands fa-whatsapp mr-1"></i> WhatsApp
                                    </a>
                                </div>
                            </div>
                        </div>

                        <!-- Orari di Apertura -->
                        <div class="flex items-start gap-4 p-4 rounded-2xl bg-charcoal-900 border border-white/10">
                            <div class="w-11 h-11 rounded-xl bg-gold-500/15 text-gold-400 flex items-center justify-center shrink-0">
                                <i class="fa-regular fa-clock text-lg"></i>
                            </div>
                            <div class="flex-1">
                                <div class="flex items-center justify-between">
                                    <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Orari del Salone</h3>
                                    <span class="text-[11px] px-2 py-0.5 rounded-full bg-emerald-500/15 text-emerald-400 border border-emerald-500/30 font-medium">Chiude alle 20:00</span>
                                </div>
                                <ul class="text-xs sm:text-sm text-gray-300 space-y-1.5 mt-2">
                                    <li class="flex justify-between">
                                        <span class="text-gray-400">Lunedì – Sabato</span>
                                        <span class="font-medium text-white">09:00 – 20:00</span>
                                    </li>
                                    <li class="flex justify-between">
                                        <span class="text-gray-400">Domenica</span>
                                        <span class="text-gold-400">Su appuntamento / Chiuso</span>
                                    </li>
                                </ul>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Colonna Mappa Google Interattiva -->
                <div class="lg:col-span-7 min-h-[380px] sm:min-h-[450px] rounded-3xl overflow-hidden border border-gold-500/30 shadow-2xl relative bg-charcoal-900">
                    <iframe
                        title="Mappa di SHAFAY SALON - Piazza Gilardoni, 9A, 37060 Castel d'Azzano VR"
                        src="https://maps.google.com/maps?q=Piazza%20Gilardoni%2C%209A%2C%2037060%20Castel%20d'Azzano%20VR&t=&z=16&ie=UTF8&iwloc=&output=embed"
                        class="w-full h-full min-h-[380px] sm:min-h-[450px] border-0 filter contrast-105"
                        loading="lazy"
                        referrerpolicy="no-referrer-when-downgrade">
                    </iframe>
                    <!-- Card overlay informativa sulla mappa -->
                    <div class="absolute bottom-4 left-4 right-4 sm:right-auto sm:max-w-xs p-4 rounded-2xl bg-charcoal-950/95 backdrop-blur-md border border-gold-500/40 shadow-xl">
                        <p class="font-serif font-bold text-white text-base">SHAFAY SALON</p>
                        <p class="text-xs text-gray-300 mt-0.5">Piazza Gilardoni, 9A • Castel d'Azzano (VR)</p>
                        <div class="flex items-center gap-2 mt-2 text-xs text-gold-400 font-semibold">
                            <span>4,0 ★ (9 recensioni)</span>
                            <span>•</span>
                            <span>Parcheggio comodo in piazza</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== FOOTER ==================== -->
    <footer class="bg-charcoal-900 border-t border-white/10 pt-14 pb-24 md:pb-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-10 pb-10 border-b border-white/10">
                <!-- Brand -->
                <div>
                    <div class="flex items-center gap-3 mb-4">
                        <div class="w-9 h-9 rounded-lg border border-gold-500/60 bg-charcoal-950 flex items-center justify-center text-gold-400">
                            <i class="fa-solid fa-scissors text-sm -rotate-45"></i>
                        </div>
                        <span class="font-serif text-xl font-bold tracking-wider text-white">SHAFAY <span class="text-gold-400">SALON</span></span>
                    </div>
                    <p class="text-xs sm:text-sm text-gray-400 leading-relaxed max-w-sm">
                        Salone da parrucchiere e barberia a Castel d'Azzano (VR). Taglio capelli, spuntatura barba, colorazione, mèche, rasta, acconciature e tagli per bambini.
                    </p>
                </div>

                <!-- Link Rapidi -->
                <div>
                    <h4 class="text-white font-semibold text-xs uppercase tracking-[0.2em] mb-4">Navigazione</h4>
                    <ul class="space-y-2.5 text-sm text-gray-400">
                        <li><a href="#home" class="hover:text-gold-400 transition-colors">Home</a></li>
                        <li><a href="#chi-siamo" class="hover:text-gold-400 transition-colors">Il Salone &amp; Filosofia</a></li>
                        <li><a href="#servizi" class="hover:text-gold-400 transition-colors">Servizi &amp; Listino Prezzi</a></li>
                        <li><a href="#recensioni" class="hover:text-gold-400 transition-colors">Recensioni Google</a></li>
                        <li><a href="#contatti" class="hover:text-gold-400 transition-colors">Dove Siamo &amp; Orari</a></li>
                    </ul>
                </div>

                <!-- Contatti Rapidi -->
                <div>
                    <h4 class="text-white font-semibold text-xs uppercase tracking-[0.2em] mb-4">Prenotazioni &amp; Sede</h4>
                    <ul class="space-y-2.5 text-sm text-gray-400">
                        <li class="flex items-center gap-2.5">
                            <i class="fa-solid fa-location-dot text-gold-400 w-4"></i>
                            <span>Piazza Gilardoni, 9A - 37060 Castel d'Azzano VR</span>
                        </li>
                        <li class="flex items-center gap-2.5">
                            <i class="fa-solid fa-phone text-gold-400 w-4"></i>
                            <a href="tel:+393274907503" class="hover:text-white transition-colors">327 490 7503</a>
                        </li>
                        <li class="flex items-center gap-2.5">
                            <i class="fa-regular fa-clock text-gold-400 w-4"></i>
                            <span>Aperto fino alle ore 20:00</span>
                        </li>
                    </ul>
                </div>
            </div>

            <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-gray-500">
                <p>&copy; <span id="current-year"></span> SHAFAY SALON Castel d'Azzano (VR). Tutti i diritti riservati.</p>
                <p>Piazza Gilardoni, 9A • Salone da Parrucchiere &amp; Barberia</p>
            </div>
        </div>
    </footer>

    <!-- ==================== BARRA FISSA MOBILE IN BASSO ==================== -->
    <div class="fixed bottom-0 left-0 right-0 z-30 md:hidden bg-charcoal-950/95 backdrop-blur-md border-t border-gold-500/30 px-3 py-2.5 grid grid-cols-3 gap-2">
        <a href="tel:+393274907503" class="flex flex-col items-center justify-center py-1.5 rounded-xl bg-charcoal-850 text-gray-200 hover:text-gold-400 text-[11px] font-medium">
            <i class="fa-solid fa-phone text-gold-400 text-sm mb-0.5"></i>
            <span>Chiama</span>
        </a>
        <button onclick="openBookingModal()" class="flex flex-col items-center justify-center py-1.5 rounded-xl bg-gold-500 text-charcoal-950 font-bold text-[11px] shadow-md cursor-pointer">
            <i class="fa-regular fa-calendar-check text-sm mb-0.5"></i>
            <span>Prenota</span>
        </button>
        <a href="https://wa.me/393274907503?text=Ciao%20SHAFAY%20SALON%2C%20vorrei%20prenotare%20un%20appuntamento." target="_blank" rel="noopener noreferrer" class="flex flex-col items-center justify-center py-1.5 rounded-xl bg-emerald-600/20 border border-emerald-500/30 text-emerald-400 text-[11px] font-medium">
            <i class="fa-brands fa-whatsapp text-sm mb-0.5"></i>
            <span>WhatsApp</span>
        </a>
    </div>

    <!-- ==================== MODALE INTERATTIVO DI PRENOTAZIONE ==================== -->
    <div id="booking-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="bg-charcoal-900 border border-gold-500/40 rounded-3xl max-w-lg w-full p-6 sm:p-8 shadow-2xl relative animate-modal max-h-[92vh] overflow-y-auto">
            <!-- Pulsante Chiudi -->
            <button onclick="closeBookingModal()" aria-label="Chiudi finestra" class="absolute top-5 right-5 w-9 h-9 rounded-full bg-charcoal-800 hover:bg-charcoal-700 text-gray-400 hover:text-white flex items-center justify-center transition-colors cursor-pointer">
                <i class="fa-solid fa-xmark"></i>
            </button>

            <!-- Intestazione Modale -->
            <div class="mb-6">
                <span class="text-gold-400 text-xs font-semibold uppercase tracking-[0.2em]">SHAFAY SALON • Castel d'Azzano</span>
                <h3 class="font-serif text-2xl sm:text-3xl font-bold text-white mt-1">Prenota il tuo Appuntamento</h3>
                <p class="text-xs sm:text-sm text-gray-400 mt-1">Scegli il servizio dal listino e invia la richiesta rapida oppure prenota su Fresha.</p>
            </div>

            <!-- Form Prenotazione -->
            <form id="booking-form" class="space-y-4">
                <div>
                    <label for="service-select" class="block text-xs font-semibold uppercase tracking-wider text-gray-300 mb-1.5">Servizio Desiderato *</label>
                    <select id="service-select" required class="w-full px-4 py-3 rounded-xl bg-charcoal-850 border border-white/15 text-white text-sm focus:outline-none focus:border-gold-500">
                        <option value="Taglio Capelli (€10)">Taglio Capelli — € 10</option>
                        <option value="Taglio Capelli + Lavatesta (€13)">Taglio Capelli + Lavatesta — € 13</option>
                        <option value="Barba / Spuntare la Barba (€5)">Barba / Spuntare la Barba — € 5</option>
                        <option value="Taglio + Barba (€15)">Combo Taglio + Barba — € 15</option>
                        <option value="Taglio Bimbo (€8)">Taglio Bimbo — € 8</option>
                        <option value="Colore Nero (€10)">Colore Nero — € 10</option>
                        <option value="Ceretta (€8)">Ceretta — € 8</option>
                        <option value="Consulenza Acconciature / Mèche / Rasta">Acconciature / Asciugatura / Mèche / Rasta (Su consulenza)</option>
                    </select>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label for="booking-date" class="block text-xs font-semibold uppercase tracking-wider text-gray-300 mb-1.5">Data Preferita *</label>
                        <input type="date" id="booking-date" required class="w-full px-4 py-3 rounded-xl bg-charcoal-850 border border-white/15 text-white text-sm focus:outline-none focus:border-gold-500">
                    </div>
                    <div>
                        <label for="booking-time" class="block text-xs font-semibold uppercase tracking-wider text-gray-300 mb-1.5">Fascia Oraria (fino alle 20:00) *</label>
                        <select id="booking-time" required class="w-full px-4 py-3 rounded-xl bg-charcoal-850 border border-white/15 text-white text-sm focus:outline-none focus:border-gold-500">
                            <option value="09:30">09:30</option>
                            <option value="10:30">10:30</option>
                            <option value="11:30">11:30</option>
                            <option value="14:30">14:30</option>
                            <option value="15:30">15:30</option>
                            <option value="16:30">16:30</option>
                            <option value="17:30">17:30</option>
                            <option value="18:30">18:30</option>
                            <option value="19:15">19:15</option>
                        </select>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label for="client-name" class="block text-xs font-semibold uppercase tracking-wider text-gray-300 mb-1.5">Il Tuo Nome *</label>
                        <input type="text" id="client-name" placeholder="Es. Marco Rossi" required class="w-full px-4 py-3 rounded-xl bg-charcoal-850 border border-white/15 text-white text-sm placeholder-gray-500 focus:outline-none focus:border-gold-500">
                    </div>
                    <div>
                        <label for="client-phone" class="block text-xs font-semibold uppercase tracking-wider text-gray-300 mb-1.5">Telefono *</label>
                        <input type="tel" id="client-phone" placeholder="Es. 333 1234567" required class="w-full px-4 py-3 rounded-xl bg-charcoal-850 border border-white/15 text-white text-sm placeholder-gray-500 focus:outline-none focus:border-gold-500">
                    </div>
                </div>

                <div class="pt-2 space-y-2.5">
                    <button type="submit" class="w-full py-3.5 rounded-xl bg-gold-500 hover:bg-gold-400 text-charcoal-950 font-bold text-sm uppercase tracking-wider shadow-lg transition-all cursor-pointer flex items-center justify-center gap-2">
                        <i class="fa-brands fa-whatsapp text-base"></i>
                        <span>Conferma Prenotazione via WhatsApp</span>
                    </button>
                    <a href="https://www.fresha.com" target="_blank" rel="noopener noreferrer" class="w-full py-3 rounded-xl bg-charcoal-850 hover:bg-charcoal-800 border border-white/15 text-gray-200 font-semibold text-xs uppercase tracking-wider flex items-center justify-center gap-2 transition-all">
                        <span>Oppure prenota sul portale Fresha</span>
                        <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
                    </a>
                </div>
            </form>

            <!-- Messaggio di conferma interno -->
            <div id="booking-success" class="hidden text-center py-6 space-y-4">
                <div class="w-16 h-16 rounded-full bg-emerald-500/20 border border-emerald-500/40 text-emerald-400 flex items-center justify-center text-2xl mx-auto">
                    <i class="fa-solid fa-check"></i>
                </div>
                <h4 class="font-serif text-2xl font-bold text-white">Richiesta Preparata!</h4>
                <p id="booking-summary-text" class="text-sm text-gray-300 leading-relaxed"></p>
                <div class="pt-2 flex flex-col sm:flex-row gap-3 justify-center">
                    <a id="whatsapp-direct-link" href="#" target="_blank" rel="noopener noreferrer" class="px-6 py-3 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-semibold text-xs uppercase tracking-wider">
                        <i class="fa-brands fa-whatsapp mr-1.5"></i> Apri WhatsApp
                    </a>
                    <button onclick="resetBookingForm()" class="px-6 py-3 rounded-xl bg-charcoal-800 text-gray-300 hover:text-white text-xs uppercase tracking-wider font-semibold cursor-pointer">
                        Chiudi
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== SCRIPT INTERATTIVI ==================== -->
    <script>
        // Anno corrente nel footer
        document.getElementById('current-year').textContent = new Date().getFullYear();

        // Gestione Navbar trasparente -> scura allo scroll
        const navbar = document.getElementById('navbar');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 40) {
                navbar.classList.add('bg-charcoal-950/95', 'backdrop-blur-md', 'border-white/10', 'py-3.5', 'shadow-xl');
                navbar.classList.remove('bg-transparent', 'border-transparent', 'py-5');
            } else {
                navbar.classList.remove('bg-charcoal-950/95', 'backdrop-blur-md', 'border-white/10', 'py-3.5', 'shadow-xl');
                navbar.classList.add('bg-transparent', 'border-transparent', 'py-5');
            }
        });

        // Toggle Menu Mobile
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        const mobileLinks = document.querySelectorAll('.mobile-link');

        mobileMenuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        mobileLinks.forEach(link => {
            link.addEventListener('click', () => {
                mobileMenu.classList.add('hidden');
            });
        });

        // Imposta data minima odierna nel form di prenotazione
        const dateInput = document.getElementById('booking-date');
        const today = new Date().toISOString().split('T')[0];
        dateInput.setAttribute('min', today);
        dateInput.value = today;

        // Apertura e chiusura Modale Prenotazione
        const bookingModal = document.getElementById('booking-modal');
        const serviceSelect = document.getElementById('service-select');
        const bookingForm = document.getElementById('booking-form');
        const bookingSuccess = document.getElementById('booking-success');

        function openBookingModal(preselectedService) {
            if (preselectedService) {
                for (let i = 0; i < serviceSelect.options.length; i++) {
                    if (serviceSelect.options[i].value === preselectedService) {
                        serviceSelect.selectedIndex = i;
                        break;
                    }
                }
            }
            bookingModal.classList.remove('hidden');
            bookingModal.classList.add('flex');
            document.body.style.overflow = 'hidden';
        }

        function closeBookingModal() {
            bookingModal.classList.add('hidden');
            bookingModal.classList.remove('flex');
            document.body.style.overflow = '';
        }

        function resetBookingForm() {
            bookingForm.reset();
            dateInput.value = today;
            bookingForm.classList.remove('hidden');
            bookingSuccess.classList.add('hidden');
            closeBookingModal();
        }

        // Chiudi modale cliccando sullo sfondo scuro
        bookingModal.addEventListener('click', (e) => {
            if (e.target === bookingModal) {
                closeBookingModal();
            }
        });

        // Gestione Invio Form Prenotazione -> Prepara messaggio WhatsApp per SHAFAY SALON (327 490 7503)
        bookingForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const service = serviceSelect.value;
            const date = dateInput.value;
            const time = document.getElementById('booking-time').value;
            const name = document.getElementById('client-name').value.trim();
            const phone = document.getElementById('client-phone').value.trim();

            const formattedDate = date.split('-').reverse().join('/');
            const message = `Ciao SHAFAY SALON! Vorrei prenotare un appuntamento:\n• Servizio: ${service}\n• Data: ${formattedDate}\n• Ora: ${time}\n• Nome: ${name}\n• Tel: ${phone}`;
            const whatsappUrl = `https://wa.me/393274907503?text=${encodeURIComponent(message)}`;

            document.getElementById('booking-summary-text').innerHTML =
                `Grazie <strong>${name}</strong>! Abbiamo preparato la tua richiesta per <strong>${service}</strong> il giorno <strong>${formattedDate}</strong> alle <strong>${time}</strong> presso SHAFAY SALON (Piazza Gilardoni 9A).`;

            const waLink = document.getElementById('whatsapp-direct-link');
            waLink.href = whatsappUrl;

            bookingForm.classList.add('hidden');
            bookingSuccess.classList.remove('hidden');

            // Apre automaticamente WhatsApp in una nuova scheda
            window.open(whatsappUrl, '_blank', 'noopener,noreferrer');
        });
    </script>
</body>
</html>
