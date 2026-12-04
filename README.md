```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#059669">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="PoupAI">
    <meta name="mobile-web-app-capable" content="yes">
    <title>PoupAI - Cofrinho Inteligente</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Canvas Confetti para comemorações -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#ecfdf5',
                            100: '#d1fae5',
                            500: '#10b981',
                            600: '#059669',
                            700: '#047857',
                            900: '#064e3b',
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased min-h-screen flex flex-col">

    <!-- Notificação Toast Customizada (Substitui alert()) -->
    <div id="toast-container" class="fixed top-4 right-4 left-4 sm:left-auto z-50 flex flex-col gap-2 pointer-events-none sm:max-w-sm"></div>

    <!-- Cabeçalho -->
    <header class="bg-white border-b border-slate-200 sticky top-0 z-30">
        <div class="max-w-5xl mx-auto px-3 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-2">
            <div class="flex items-center gap-2 min-w-0">
                <div class="bg-brand-500 text-white p-2 rounded-xl shadow-sm shrink-0">
                    <i data-lucide="piggy-bank" class="w-5 h-5 sm:w-6 sm:h-6"></i>
                </div>
                <div class="min-w-0">
                    <h1 class="font-bold text-sm sm:text-lg text-slate-900 leading-tight truncate">PoupAI • Cofrinho</h1>
                    <p class="text-xs text-slate-500 hidden sm:block">Construa seu futuro, um real de cada vez</p>
                </div>
            </div>
            
            <div class="flex items-center gap-1.5 sm:gap-2.5 shrink-0">
                <!-- Badge de Sequência -->
                <div class="flex items-center gap-1 bg-amber-50 border border-amber-200 text-amber-700 px-2 sm:px-3 py-1 rounded-full text-[11px] sm:text-sm font-semibold whitespace-nowrap" title="Total de depósitos realizados">
                    <i data-lucide="flame" class="w-3.5 h-3.5 text-amber-500 fill-amber-500 shrink-0"></i>
                    <span id="deposit-count-badge">0 dep.</span>
                </div>

                <!-- Botão Calendário -->
                <button type="button" onclick="toggleCalendarSection()" id="calendar-header-btn" class="flex items-center gap-1 bg-emerald-50 hover:bg-emerald-100 border border-emerald-200 text-emerald-700 p-2 sm:px-3 sm:py-1.5 rounded-xl text-xs font-semibold transition-colors shrink-0" title="Calendário de Economias">
                    <i data-lucide="calendar-days" class="w-4 h-4 text-emerald-600"></i>
                    <span class="hidden sm:inline" id="calendar-header-label">Calendário</span>
                </button>

                <!-- Botão Open Finance -->
                <button type="button" onclick="openFinanceModal()" id="open-finance-header-btn" class="flex items-center gap-1 bg-indigo-50 hover:bg-indigo-100 border border-indigo-200 text-indigo-700 p-2 sm:px-3 sm:py-1.5 rounded-xl text-xs font-semibold transition-colors shrink-0" title="Conectar contas via Open Finance">
                    <i data-lucide="landmark" class="w-4 h-4 text-indigo-600"></i>
                    <span class="hidden sm:inline" id="open-finance-status-label">Open Finance</span>
                </button>

                <!-- Botão Lembretes / Notificações -->
                <button type="button" onclick="openReminderModal()" id="reminder-header-btn" class="relative p-2 text-slate-500 hover:text-slate-800 hover:bg-slate-100 rounded-xl transition-colors shrink-0" title="Configurar Lembrete Diário">
                    <i data-lucide="bell" class="w-4 h-4 sm:w-5 sm:h-5"></i>
                    <span id="reminder-active-dot" class="hidden absolute top-1.5 right-1.5 w-2 h-2 bg-brand-500 rounded-full ring-2 ring-white"></span>
                </button>
                
                <!-- Botão Editar Meta -->
                <button type="button" onclick="openGoalModal()" class="p-2 text-slate-500 hover:text-slate-800 hover:bg-slate-100 rounded-xl transition-colors shrink-0" title="Configurar Meta">
                    <i data-lucide="target" class="w-4 h-4 sm:w-5 sm:h-5"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- Conteúdo Principal -->
    <main class="flex-1 max-w-5xl w-full mx-auto px-3 sm:px-6 lg:px-8 py-5 sm:py-8 space-y-6">
        
        <!-- Banner Motivacional Dinâmico -->
        <div class="bg-gradient-to-r from-brand-600 to-teal-600 rounded-2xl p-5 sm:p-6 text-white shadow-lg shadow-brand-500/20 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
            <div class="space-y-1">
                <div class="inline-flex items-center gap-1.5 bg-white/20 backdrop-blur-sm px-2.5 py-0.5 rounded-full text-xs font-medium mb-1">
                    <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
                    <span>Dica de Motivação</span>
                </div>
                <p id="motivational-quote" class="text-base sm:text-lg font-medium leading-snug">
                    "Não importa o quão devagar você vá, desde que você não pare de guardar."
                </p>
            </div>
            <button type="button" onclick="newQuote()" class="shrink-0 bg-white/15 hover:bg-white/25 text-white text-xs font-semibold px-3.5 py-2 rounded-xl transition-colors flex items-center gap-1.5">
                <i data-lucide="refresh-cw" class="w-3.5 h-3.5"></i>
                Nova frase
            </button>
        </div>

        <!-- Grid Principal: Saldo + Adicionar Depósito -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
            
            <!-- Card de Saldo e Progresso da Meta (7 colunas no desktop) -->
            <div class="lg:col-span-7 bg-white rounded-2xl p-5 sm:p-6 border border-slate-200 shadow-sm flex flex-col justify-between space-y-6">
                <div>
                    <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
                        <span class="text-sm font-medium text-slate-500 flex items-center gap-1.5">
                            <i data-lucide="wallet" class="w-4 h-4 text-brand-500"></i>
                            Total Guardado até agora
                        </span>
                        <button type="button" onclick="openGoalModal()" id="goal-title-badge" class="text-xs font-semibold bg-brand-50 hover:bg-brand-100 text-brand-700 px-2.5 py-1 rounded-lg transition-colors">
                            Meta: Reserva de Emergência
                        </button>
                    </div>
                    
                    <div class="flex items-baseline gap-2 my-2">
                        <h2 id="total-saved-display" class="text-3xl sm:text-5xl font-extrabold text-slate-900 tracking-tight">
                            R$ 0,00
                        </h2>
                    </div>
                    <p id="remaining-text" class="text-sm text-slate-500">
                        Faltam <span class="font-semibold text-slate-700">R$ 1.000,00</span> para alcançar sua meta!
                    </p>
                </div>

                <!-- Barra de Progresso -->
                <div class="space-y-2">
                    <div class="flex justify-between text-xs sm:text-sm font-semibold">
                        <span class="text-brand-600" id="progress-percentage">0% concluído</span>
                        <span class="text-slate-600" id="goal-amount-display">Meta: R$ 1.000,00</span>
                    </div>
                    <div class="w-full bg-slate-100 rounded-full h-4 overflow-hidden p-0.5 border border-slate-200/60">
                        <div id="progress-bar" class="bg-gradient-to-r from-brand-500 to-teal-400 h-full rounded-full transition-all duration-700 ease-out" style="width: 0%"></div>
                    </div>
                </div>

                <!-- Simulador de Rendimento CDI Rico -->
                <div class="bg-gradient-to-br from-orange-50 via-amber-50/40 to-white border border-orange-200/80 rounded-2xl p-3.5 sm:p-4 space-y-3 overflow-hidden">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                        <div class="flex items-center gap-2">
                            <span class="bg-orange-500 text-white text-[10px] font-extrabold px-2 py-0.5 rounded-md tracking-wide uppercase shrink-0">Rico CDI</span>
                            <h3 class="text-xs font-bold text-slate-800">Projeção de Rendimento Líquido</h3>
                        </div>
                        <div class="flex items-center gap-1.5 w-full sm:w-auto">
                            <select id="cdi-percent-select" onchange="updateCdiSettings()" class="flex-1 sm:flex-initial min-w-0 text-[11px] font-semibold bg-white border border-orange-200 text-slate-700 rounded-lg px-2 py-1.5 focus:outline-none focus:ring-1 focus:ring-orange-400">
                                <option value="100">100% CDI (Liquidez Diária)</option>
                                <option value="105">105% CDI (CDB Rico)</option>
                                <option value="110">110% CDI (Promocional)</option>
                            </select>
                            <div class="flex items-center bg-white border border-orange-200 rounded-lg px-2 py-1.5 shrink-0" title="Taxa CDI anual estimada (%)">
                                <span class="text-[10px] text-slate-400 mr-1">CDI:</span>
                                <input type="number" id="cdi-rate-input" step="0.1" min="1" max="30" value="11.15" onchange="updateCdiSettings()" class="w-11 text-[11px] font-bold text-slate-800 focus:outline-none text-right">
                                <span class="text-[10px] text-slate-500 ml-0.5">%</span>
                            </div>
                        </div>
                    </div>

                    <div class="grid grid-cols-3 gap-1.5 sm:gap-2 pt-1">
                        <div class="bg-white/90 p-2 sm:p-2.5 rounded-xl border border-orange-100 min-w-0">
                            <span class="text-[10px] text-slate-400 block truncate">Por dia útil</span>
                            <span id="cdi-daily-display" class="text-[11px] sm:text-sm font-extrabold text-emerald-600 whitespace-nowrap block mt-0.5">+R$ 0,00</span>
                        </div>
                        <div class="bg-white/90 p-2 sm:p-2.5 rounded-xl border border-orange-100 min-w-0">
                            <span class="text-[10px] text-slate-400 block truncate">Em 30 dias</span>
                            <span id="cdi-monthly-display" class="text-[11px] sm:text-sm font-extrabold text-emerald-600 whitespace-nowrap block mt-0.5">+R$ 0,00</span>
                        </div>
                        <div class="bg-white/90 p-2 sm:p-2.5 rounded-xl border border-orange-100 min-w-0">
                            <span class="text-[10px] text-slate-400 block truncate">Em 12 meses</span>
                            <span id="cdi-yearly-display" class="text-[11px] sm:text-sm font-extrabold text-orange-600 whitespace-nowrap block mt-0.5">+R$ 0,00</span>
                        </div>
                    </div>
                    <div class="text-[10px] text-slate-500 flex flex-col sm:flex-row sm:items-center justify-between gap-1 pt-0.5">
                        <span>*Estimativa líquida já descontando IR regressivo.</span>
                        <span id="cdi-total-1y" class="font-semibold text-slate-700 whitespace-nowrap">Total em 1 ano: R$ 0,00</span>
                    </div>
                </div>

                <!-- Conquistas / Marcos Rápidos -->
                <div class="pt-4 border-t border-slate-100">
                    <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-400 mb-3">Suas Conquistas</h3>
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 sm:gap-3" id="achievements-grid">
                        <!-- Preenchido via JS -->
                    </div>
                </div>
            </div>

            <!-- Card de Ação: Guardar Dinheiro (5 colunas no desktop) -->
            <div class="lg:col-span-5 bg-white rounded-2xl p-5 sm:p-6 border border-slate-200 shadow-sm flex flex-col justify-between space-y-5">
                <div>
                    <div class="flex items-center justify-between gap-2">
                        <h3 class="text-lg font-bold text-slate-900 flex items-center gap-2">
                            <i data-lucide="plus-circle" class="w-5 h-5 text-brand-500"></i>
                            Guardar Dinheiro
                        </h3>
                        <span id="current-clock-pill" class="text-[11px] font-semibold text-slate-500 bg-slate-100 px-2.5 py-1 rounded-full">
                            --/-- --:--
                        </span>
                    </div>
                    <p class="text-xs text-slate-500 mt-1">Escolha um atalho rápido ou digite quanto você poupou hoje.</p>
                </div>

                <!-- Atalhos Rápidos -->
                <div>
                    <span class="text-xs font-semibold text-slate-400 uppercase tracking-wider block mb-2">Atalhos de 1 Clique</span>
                    <div class="grid grid-cols-3 gap-2">
                        <button type="button" onclick="quickDeposit(5, 'Cafezinho evitado ☕')" class="py-2.5 px-2 bg-slate-50 hover:bg-brand-50 hover:text-brand-700 hover:border-brand-200 border border-slate-200 rounded-xl text-xs sm:text-sm font-bold text-slate-700 transition-all active:scale-95">
                            + R$ 5
                        </button>
                        <button type="button" onclick="quickDeposit(20, 'Delivery evitado 🍔')" class="py-2.5 px-2 bg-slate-50 hover:bg-brand-50 hover:text-brand-700 hover:border-brand-200 border border-slate-200 rounded-xl text-xs sm:text-sm font-bold text-slate-700 transition-all active:scale-95">
                            + R$ 20
                        </button>
                        <button type="button" onclick="quickDeposit(50, 'Economia extra 💪')" class="py-2.5 px-2 bg-slate-50 hover:bg-brand-50 hover:text-brand-700 hover:border-brand-200 border border-slate-200 rounded-xl text-xs sm:text-sm font-bold text-slate-700 transition-all active:scale-95">
                            + R$ 50
                        </button>
                    </div>
                </div>

                <!-- Formulário de Valor Personalizado -->
                <form onsubmit="handleCustomDeposit(event)" class="space-y-3">
                    <div>
                        <label for="amount-input" class="block text-xs font-semibold text-slate-600 mb-1">Outro Valor (R$)</label>
                        <div class="relative">
                            <span class="absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 font-bold text-sm">R$</span>
                            <input type="text" inputmode="decimal" id="amount-input" placeholder="0,00" required
                                class="w-full pl-10 pr-4 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-slate-900 font-bold focus:outline-none focus:ring-2 focus:ring-brand-500 focus:bg-white transition-all">
                        </div>
                    </div>

                    <div>
                        <label for="note-input" class="block text-xs font-semibold text-slate-600 mb-1">Motivo / Descrição (opcional)</label>
                        <input type="text" id="note-input" placeholder="Ex: Troco do mercado, Freela..."
                            class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm text-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500 focus:bg-white transition-all">
                    </div>

                    <button type="submit" class="w-full py-3 px-4 bg-brand-600 hover:bg-brand-700 active:scale-[0.99] text-white font-bold rounded-xl shadow-md shadow-brand-600/20 transition-all flex items-center justify-center gap-2">
                        <i data-lucide="piggy-bank" class="w-5 h-5"></i>
                        Guardar no Cofrinho
                    </button>
                </form>
            </div>
        </div>

        <!-- Seção de Calendário Real & Metas Registradas -->
        <section id="calendar-section" class="bg-white rounded-2xl p-5 sm:p-6 border border-slate-200 shadow-sm space-y-4">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                <div>
                    <h3 class="text-base sm:text-lg font-bold text-slate-900 flex items-center gap-2">
                        <i data-lucide="calendar-check-2" class="w-5 h-5 text-brand-600"></i>
                        <span id="calendar-month-title">Calendário de Economias</span>
                    </h3>
                    <p class="text-xs text-slate-500 mt-0.5">
                        Data atual: <strong id="calendar-today-label" class="text-slate-700">--</strong> • Toque em um dia para filtrar metas e depósitos.
                    </p>
                </div>
                <div class="flex items-center gap-2">
                    <button type="button" onclick="clearSelectedDayFilter()" id="clear-day-filter-btn" class="hidden text-xs font-semibold bg-amber-50 hover:bg-amber-100 text-amber-700 border border-amber-200 px-3 py-1.5 rounded-xl transition-colors">
                        Mostrar mês inteiro
                    </button>
                    <button type="button" onclick="selectTodayInCalendar()" class="text-xs font-semibold bg-brand-50 hover:bg-brand-100 text-brand-700 border border-brand-200 px-3 py-1.5 rounded-xl transition-colors">
                        Ir para Hoje
                    </button>
                </div>
            </div>

            <!-- Cabeçalho dos Dias da Semana -->
            <div class="grid grid-cols-7 gap-1 text-center text-[11px] font-bold text-slate-400 uppercase tracking-wide">
                <div>Dom</div>
                <div>Seg</div>
                <div>Ter</div>
                <div>Qua</div>
                <div>Qui</div>
                <div>Sex</div>
                <div>Sáb</div>
            </div>

            <!-- Grade dos Dias do Mês -->
            <div id="calendar-days-grid" class="grid grid-cols-7 gap-1.5 sm:gap-2">
                <!-- Preenchido via JS -->
            </div>

            <!-- Resumo de Metas & Registros do Dia Selecionado -->
            <div id="calendar-day-summary" class="bg-slate-50 border border-slate-200/80 rounded-2xl p-4 space-y-2.5">
                <!-- Preenchido via JS -->
            </div>
        </section>

        <!-- Seção Inferior: Desafio do Dia & Histórico -->
        <div class="grid g
