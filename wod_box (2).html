<!DOCTYPE html>
<html lang="pt-BR" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>SELVA & HYROX — WOD Timer & Treinos</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Teko (estilo placar esportivo) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=Teko:wght@600;700&display=swap" rel="stylesheet">
  <!-- Font Awesome para ícones esportivos -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Teko', 'sans-serif'],
          },
          colors: {
            boxBg: '#0B0D10',
            boxCard: '#151921',
            boxCardHover: '#1C222D',
            boxBorder: '#262E3D',
            neonLime: '#CCFF00',
            neonOrange: '#FF5500',
            neonCyan: '#00E5FF',
          }
        }
      }
    }
  </script>

  <style>
    /* Ajustes customizados para legibilidade extrema e experiência mobile touch */
    body {
      background-color: #0B0D10;
      color: #F3F4F6;
      -webkit-tap-highlight-color: transparent;
      overflow-x: hidden;
    }

    /* Barra de rolagem discreta para categorias */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Efeito de brilho neon quando Wake Lock está ativo */
    .wakelock-active-glow {
      box-shadow: 0 0 18px rgba(204, 255, 0, 0.35);
    }

    /* Números tabulares no cronômetro para evitar pulos visuais */
    .tabular-timer {
      font-variant-numeric: tabular-nums;
      font-family: 'Teko', monospace, sans-serif;
    }

    /* Animação pulsante suave */
    @keyframes pulseFast {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.7; transform: scale(1.03); }
    }
    .animate-pulse-fast {
      animation: pulseFast 1s infinite ease-in-out;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-boxBg text-gray-100 selection:bg-neonLime selection:text-black">

  <!-- ==================== HEADER FIXO ==================== -->
  <header class="sticky top-0 z-40 bg-boxBg/95 backdrop-blur-md border-b border-boxBorder">
    <div class="max-w-6xl mx-auto px-3 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-2">
      <!-- Logo / Título -->
      <div class="flex items-center gap-2.5">
        <div class="w-10 h-10 rounded-xl bg-neonLime text-black flex items-center justify-center font-black text-xl shadow-lg">
          <i class="fa-solid fa-dumbbell"></i>
        </div>
        <div>
          <h1 class="font-display text-2xl sm:text-3xl tracking-wide leading-none text-white uppercase">
            SELVA <span class="text-neonLime">&</span> <span class="text-neonOrange">HYROX</span>
          </h1>
          <p class="text-[11px] text-gray-400 font-medium tracking-wider uppercase">WOD Board & Timer Pro</p>
        </div>
      </div>

      <!-- Controles Principais do Topo: Manter Tela Ativa + Novo Treino -->
      <div class="flex items-center gap-2">
        <!-- BOTÃO MANTER TELA ATIVA (SCREEN WAKE LOCK) -->
        <button id="btnWakeLock" onclick="toggleWakeLock()"
          class="flex items-center gap-2 px-3.5 py-2.5 rounded-xl font-bold text-xs sm:text-sm transition-all duration-200 border border-boxBorder bg-boxCard text-gray-300 hover:border-neonLime/60 active:scale-95"
          title="Impede que a tela do celular apague durante o treino">
          <span id="wakeLockDot" class="w-2.5 h-2.5 rounded-full bg-gray-500"></span>
          <i id="wakeLockIcon" class="fa-solid fa-mobile-screen"></i>
          <span id="wakeLockText">MANTER TELA ATIVA</span>
        </button>

        <!-- BOTÃO + NOVO WOD -->
        <button onclick="openCreateModal()"
          class="flex items-center gap-1.5 px-3.5 py-2.5 rounded-xl font-extrabold text-xs sm:text-sm bg-neonLime text-black hover:bg-lime-300 transition-all active:scale-95 shadow-md">
          <i class="fa-solid fa-plus"></i>
          <span class="hidden sm:inline">NOVO TREINO</span>
          <span class="sm:hidden">WOD</span>
        </button>
      </div>
    </div>

    <!-- Banner de aviso sutil caso Wake Lock esteja ativo ou com fallback -->
    <div id="wakeLockBanner" class="hidden bg-neonLime/10 border-t border-neonLime/30 px-3 py-1.5 text-center text-xs text-neonLime font-medium">
      <i class="fa-solid fa-sun mr-1"></i>
      <span id="wakeLockBannerMsg">Tela ativa ativada! O celular não apagará enquanto esta aba estiver aberta.</span>
    </div>
  </header>

  <!-- ==================== ÁREA DE PESQUISA E CATEGORIAS ==================== -->
  <section class="max-w-6xl w-full mx-auto px-3 sm:px-6 pt-4 pb-2">
    <!-- Barra de Pesquisa + Botão Timer Livre -->
    <div class="flex flex-col sm:flex-row gap-2.5 mb-4">
      <div class="relative flex-1">
        <i class="fa-solid fa-magnifying-glass absolute left-4 top-1/2 -translate-y-1/2 text-gray-400"></i>
        <input id="searchInput" type="text" oninput="filterWods()"
          placeholder="Buscar WOD, exercício (Snatch, Wall Ball, Run, Dupla, Murph...)"
          class="w-full pl-11 pr-10 py-3.5 rounded-2xl bg-boxCard border border-boxBorder text-white placeholder-gray-400 focus:outline-none focus:border-neonLime text-sm sm:text-base transition-colors" />
        <button id="clearSearchBtn" onclick="clearSearch()" class="hidden absolute right-3.5 top-1/2 -translate-y-1/2 text-gray-400 hover:text-white p-1">
          <i class="fa-solid fa-circle-xmark"></i>
        </button>
      </div>

      <!-- Botão Abrir Cronômetro Rápido sem WOD específico -->
      <button onclick="openFreeTimer()"
        class="flex items-center justify-center gap-2 px-5 py-3.5 rounded-2xl bg-boxCard hover:bg-boxCardHover border border-neonOrange/50 text-neonOrange font-bold text-sm transition-all active:scale-95 shrink-0">
        <i class="fa-solid fa-stopwatch text-lg"></i>
        <span>CRONÔMETRO LIVRE</span>
      </button>
    </div>

    <!-- Abas de Categorias (Todas as 9 categorias solicitadas + Todos) -->
    <div class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-2" id="categoryTabs">
      <!-- Renderizado dinamicamente via JS -->
    </div>

    <!-- Contador de resultados e ação de restaurar padrões -->
    <div class="flex items-center justify-between mt-2 text-xs text-gray-400">
      <span id="resultsCount">Carregando treinos...</span>
      <button onclick="openResetConfirm()" class="text-gray-400 hover:text-neonLime underline transition-colors">
        Restaurar treinos originais
      </button>
    </div>
  </section>

  <!-- ==================== GRID DE WODs ==================== -->
  <main class="max-w-6xl w-full mx-auto px-3 sm:px-6 py-4 flex-1">
    <div id="wodsGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
      <!-- Cards de WODs renderizados aqui -->
    </div>

    <!-- Estado Vazio -->
    <div id="emptyState" class="hidden text-center py-16 px-4 bg-boxCard rounded-3xl border border-boxBorder mt-4">
      <div class="w-16 h-16 rounded-2xl bg-boxBg border border-boxBorder flex items-center justify-center mx-auto mb-4 text-gray-500 text-2xl">
        <i class="fa-solid fa-dumbbell"></i>
      </div>
      <h3 class="text-xl font-bold text-white mb-1">Nenhum treino encontrado</h3>
      <p class="text-sm text-gray-400 mb-5">Tente buscar por outro movimento ou crie um novo WOD personalizado.</p>
      <button onclick="openCreateModal()" class="px-5 py-3 rounded-xl bg-neonLime text-black font-extrabold text-sm">
        + CRIAR NOVO TREINO
      </button>
    </div>
  </main>

  <!-- ==================== FOOTER ==================== -->
  <footer class="border-t border-boxBorder py-6 px-4 text-center text-xs text-gray-500 mt-8">
    <p class="font-semibold text-gray-400">SELVA & HYROX WOD HUB — Disciplina Constrói Liberdade</p>
    <p class="mt-1">Dica: Clique em <span class="text-neonLime font-bold">MANTER TELA ATIVA</span> antes de iniciar seu treino para evitar o bloqueio do celular.</p>
  </footer>

  <!-- ==================== MODAL / TELA DE EXECUÇÃO DO WOD (TIMER MODE) ==================== -->
  <div id="timerModal" class="fixed inset-0 z-50 hidden bg-boxBg flex flex-col overflow-y-auto">
    <!-- Barra Superior do Timer -->
    <div class="sticky top-0 z-20 bg-boxBg/95 backdrop-blur-md border-b border-boxBorder px-4 py-3 flex items-center justify-between gap-2">
      <button onclick="closeTimerModal()" class="flex items-center gap-2 px-3.5 py-2 rounded-xl bg-boxCard hover:bg-boxCardHover text-gray-200 font-bold text-sm border border-boxBorder active:scale-95">
        <i class="fa-solid fa-arrow-left"></i>
        <span>VOLTAR</span>
      </button>

      <!-- Status / Toggle Manter Tela Ativa dentro do Modo Play -->
      <button id="modalWakeLockBtn" onclick="toggleWakeLock()"
        class="flex items-center gap-2 px-3.5 py-2 rounded-xl font-bold text-xs sm:text-sm border border-boxBorder bg-boxCard text-gray-300 transition-all active:scale-95">
        <span id="modalWakeLockDot" class="w-2.5 h-2.5 rounded-full bg-gray-500"></span>
        <i class="fa-solid fa-mobile-screen"></i>
        <span id="modalWakeLockText">TELA ATIVA: OFF</span>
      </button>
    </div>

    <!-- Conteúdo Principal do Modo Play -->
    <div class="max-w-4xl w-full mx-auto px-4 py-4 flex-1 flex flex-col gap-4">
      
      <!-- Seletor de Modo de Cronômetro -->
      <div class="grid grid-cols-4 gap-1.5 bg-boxCard p-1.5 rounded-2xl border border-boxBorder">
        <button onclick="setTimerMode('FORTIME')" id="modeBtn-FORTIME" class="timer-mode-btn py-2.5 rounded-xl font-extrabold text-xs sm:text-sm transition-all">
          FOR TIME
        </button>
        <button onclick="setTimerMode('AMRAP')" id="modeBtn-AMRAP" class="timer-mode-btn py-2.5 rounded-xl font-extrabold text-xs sm:text-sm transition-all">
          AMRAP
        </button>
        <button onclick="setTimerMode('EMOM')" id="modeBtn-EMOM" class="timer-mode-btn py-2.5 rounded-xl font-extrabold text-xs sm:text-sm transition-all">
          EMOM
        </button>
        <button onclick="setTimerMode('TABATA')" id="modeBtn-TABATA" class="timer-mode-btn py-2.5 rounded-xl font-extrabold text-xs sm:text-sm transition-all">
          TABATA
        </button>
      </div>

      <!-- Configuração rápida de tempo (Visível para AMRAP, EMOM ou Cap de For Time) -->
      <div id="timerConfigBar" class="flex flex-wrap items-center justify-between gap-3 bg-boxCard px-4 py-3 rounded-2xl border border-boxBorder">
        <div class="flex items-center gap-2">
          <span class="text-xs font-bold uppercase text-gray-400" id="configLabel">Tempo (Minutos):</span>
          <div class="flex items-center gap-1.5">
            <button onclick="adjustConfiguredMinutes(-1)" class="w-9 h-9 rounded-xl bg-boxBg border border-boxBorder text-white font-bold hover:border-neonLime active:scale-95">-1</button>
            <span id="configuredMinutesDisplay" class="w-12 text-center font-display text-2xl text-neonLime">20'</span>
            <button onclick="adjustConfiguredMinutes(1)" class="w-9 h-9 rounded-xl bg-boxBg border border-boxBorder text-white font-bold hover:border-neonLime active:scale-95">+1</button>
            <button onclick="adjustConfiguredMinutes(5)" class="px-2.5 h-9 rounded-xl bg-boxBg border border-boxBorder text-xs text-gray-300 font-bold hover:border-neonLime active:scale-95">+5'</button>
          </div>
        </div>

        <!-- Toggle Contagem Regressiva de 10s (3, 2, 1, GO!) -->
        <label class="flex items-center gap-2 cursor-pointer select-none text-xs font-bold text-gray-300">
          <input type="checkbox" id="prepCountdownToggle" checked class="w-4 h-4 accent-neonLime rounded">
          <span>Contagem 10s antes (3,2,1,GO)</span>
        </label>
      </div>

      <!-- DISPLAY GIGANTE DO CRONÔMETRO -->
      <div id="clockContainer" class="relative bg-boxCard rounded-3xl border-2 border-boxBorder p-5 sm:p-8 text-center shadow-2xl overflow-hidden">
        <!-- Badge de Status do Relógio -->
        <div class="flex items-center justify-between mb-2">
          <span id="timerPhaseBadge" class="px-3 py-1 rounded-full text-xs font-black uppercase tracking-wider bg-gray-800 text-gray-300">
            PRONTO PARA INICIAR
          </span>
          <span id="emomRoundIndicator" class="hidden px-3 py-1 rounded-full text-xs font-black uppercase tracking-wider bg-neonOrange/20 text-neonOrange border border-neonOrange/40">
            MINUTO 1 / 20
          </span>
        </div>

        <!-- Relógio Principal -->
        <div id="mainClockDisplay" class="tabular-timer text-[5.5rem] sm:text-[8.5rem] leading-none font-bold tracking-tight text-white my-2 select-none">
          00:00
        </div>

        <!-- Sub-informação (ex: Time Cap ou Tempo Decorrido) -->
        <div id="clockSubInfo" class="text-xs sm:text-sm text-gray-400 font-medium mb-5">
          Modo Stopwatch • Clique em PLAY para começar
        </div>

        <!-- Botões de Controle Gigantes (Touch Friendly) -->
        <div class="grid grid-cols-3 gap-2.5 sm:gap-4 max-w-xl mx-auto">
          <button id="btnStartPause" onclick="toggleTimerPlayPause()"
            class="col-span-2 py-4 sm:py-5 rounded-2xl bg-neonLime hover:bg-lime-300 text-black font-black text-lg sm:text-xl tracking-wide flex items-center justify-center gap-2.5 shadow-lg transition-all active:scale-95">
            <i id="startPauseIcon" class="fa-solid fa-play"></i>
            <span id="startPauseText">INICIAR</span>
          </button>

          <button onclick="resetTimer()"
            class="py-4 sm:py-5 rounded-2xl bg-boxBg hover:bg-gray-800 border border-boxBorder text-gray-200 font-extrabold text-base sm:text-lg flex items-center justify-center gap-2 transition-all active:scale-95">
            <i class="fa-solid fa-rotate-left"></i>
            <span>ZERAR</span>
          </button>
        </div>

        <!-- Contador de Rounds / Reps Interativo -->
        <div class="mt-5 pt-4 border-t border-boxBorder flex items-center justify-between max-w-xl mx-auto">
          <div class="text-left">
            <span class="text-[11px] uppercase tracking-wider text-gray-400 font-bold block">Contador de Rounds</span>
            <span id="roundCounterValue" class="font-display text-3xl text-neonCyan leading-none">0 ROUNDS</span>
          </div>
          <div class="flex items-center gap-2">
            <button onclick="changeRoundCount(-1)" class="w-12 h-12 rounded-xl bg-boxBg border border-boxBorder text-gray-300 font-black text-xl hover:border-gray-500 active:scale-95">-</button>
            <button onclick="changeRoundCount(1)" class="px-5 h-12 rounded-xl bg-neonCyan/20 border border-neonCyan/50 text-neonCyan font-black text-base hover:bg-neonCyan/30 active:scale-95">
              +1 ROUND
            </button>
          </div>
        </div>
      </div>

      <!-- QUADRO DO TREINO SELECIONADO (Para ler durante o WOD) -->
      <div id="activeWodBoard" class="bg-boxCard rounded-3xl border border-boxBorder p-5 sm:p-6 mb-6">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
          <span id="activeWodCategory" class="px-3 py-1 rounded-lg text-xs font-extrabold uppercase bg-neonOrange/20 text-neonOrange">
            TREINOS EM DUPLA
          </span>
          <span id="activeWodMeta" class="text-xs font-bold text-gray-400"></span>
        </div>
        <h2 id="activeWodTitle" class="font-display text-3xl sm:text-4xl text-white uppercase tracking-wide mb-3">
          Cronômetro Livre
        </h2>
        <div id="activeWodDescription" class="text-gray-200 text-base sm:text-lg leading-relaxed whitespace-pre-line font-medium bg-boxBg/60 p-4 rounded-2xl border border-boxBorder/60">
          Use os controles acima para marcar seu treino livre no modo For Time, AMRAP, EMOM ou Tabata.
        </div>
        <div id="activeWodLoads" class="hidden mt-3 p-3.5 rounded-2xl bg-neonLime/10 border border-neonLime/30 text-neonLime text-sm font-bold">
        </div>
        <div id="activeWodNotes" class="hidden mt-3 text-xs sm:text-sm text-gray-400 italic">
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL CRIAR / EDITAR TREINO ==================== -->
  <div id="createModal" class="fixed inset-0 z-50 hidden bg-black/80 backdrop-blur-sm flex items-center justify-center p-3 sm:p-4 overflow-y-auto">
    <div class="bg-boxCard border border-boxBorder rounded-3xl max-w-2xl w-full p-5 sm:p-6 my-auto shadow-2xl max-h-[92vh] overflow-y-auto">
      <div class="flex items-center justify-between pb-3 mb-4 border-b border-boxBorder">
        <h2 id="formModalTitle" class="font-display text-3xl text-white uppercase tracking-wide">
          <i class="fa-solid fa-plus-circle text-neonLime mr-1.5"></i> Adicionar Novo WOD
        </h2>
        <button onclick="closeCreateModal()" class="w-9 h-9 rounded-xl bg-boxBg text-gray-400 hover:text-white flex items-center justify-center">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <form id="wodForm" onsubmit="saveWodForm(event)" class="space-y-4">
        <input type="hidden" id="editWodId" value="">

        <!-- Título -->
        <div>
          <label class="block text-xs font-bold uppercase text-gray-300 mb-1.5">Nome do WOD / Treino *</label>
          <input id="wodTitle" type="text" required placeholder="Ex: Murph em Dupla, HYROX Simulation, WOD Sexta..."
            class="w-full px-4 py-3 rounded-xl bg-boxBg border border-boxBorder text-white focus:outline-none focus:border-neonLime text-sm">
        </div>

        <!-- Categoria Principal & Formato de Timer -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold uppercase text-gray-300 mb-1.5">Categoria Principal *</label>
            <select id="wodMainCategory" required
              class="w-full px-4 py-3 rounded-xl bg-boxBg border border-boxBorder text-white focus:outline-none focus:border-neonLime text-sm">
              <option value="Treinos em dupla">Treinos em dupla</option>
              <option value="CrossFit">CrossFit</option>
              <option value="HYROX">HYROX</option>
              <option value="AMRAP">AMRAP</option>
              <option value="EMOM">EMOM</option>
              <option value="FOR TIME">FOR TIME</option>
              <option value="Força">Força</option>
              <option value="Ginástica">Ginástica</option>
              <option value="Cardio">Cardio</option>
            </select>
          </div>

          <div class="grid grid-cols-2 gap-2">
            <div>
              <label class="block text-xs font-bold uppercase text-gray-300 mb-1.5">Timer Padrão</label>
              <select id="wodTimerType"
                class="w-full px-3 py-3 rounded-xl bg-boxBg border border-boxBorder text-white focus:outline-none focus:border-neonLime text-sm">
                <option value="FORTIME">FOR TIME</option>
                <option value="AMRAP">AMRAP</option>
                <option value="EMOM">EMOM</option>
                <option value="TABATA">TABATA</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-bold uppercase text-gray-300 mb-1.5">Tempo (Min)</label>
              <input id="wodDuration" type="number" min="1" max="120" value="20"
                class="w-full px-3 py-3 rounded-xl bg-boxBg border border-boxBorder text-white focus:outline-none focus:border-neonLime text-sm">
            </div>
          </div>
        </div>

        <!-- Categorias Secundárias / Tags -->
        <div>
          <label class="block text-xs font-bold uppercase text-gray-300 mb-1.5">Também exibir nas categorias:</label>
          <div class="flex flex-wrap gap-2" id="secondaryTagsContainer">
            <!-- Checkboxes gerados via JS -->
          </div>
        </div>

        <!-- Descrição dos Exercícios -->
        <div>
          <label class="block text-xs font-bold uppercase text-gray-300 mb-1.5">Descrição do Treino (Movimentos e Reps) *</label>
          <textarea id="wodDescription" rows="5" required
            placeholder="Ex:&#10;4 Rounds For Time:&#10;400m Run Sincronizado&#10;30 Wall Balls&#10;20 Pull-ups"
            class="w-full px-4 py-3 rounded-xl bg-boxBg border border-boxBorder text-white focus:outline-none focus:border-neonLime text-sm leading-relaxed"></textarea>
        </div>

        <!-- Cargas (RX / INT / SC) -->
        <div>
          <label class="block text-xs font-bold uppercase text-gray-300 mb-1.5">Cargas (RX / INT / SC) - Opcional</label>
          <input id="wodLoads" type="text" placeholder="Ex: RX: 135/95 lb | INT: 115/75 lb | SC: 95/65 lb"
            class="w-full px-4 py-3 rounded-xl bg-boxBg border border-boxBorder text-white focus:outline-none focus:border-neonLime text-sm">
        </div>

        <!-- Regras / Observações -->
        <div>
          <label class="block text-xs font-bold uppercase text-gray-300 mb-1.5">Regras / Estratégia - Opcional</label>
          <input id="wodNotes" type="text" placeholder="Ex: Dividam as reps como quiserem, corrida sincronizada."
            class="w-full px-4 py-3 rounded-xl bg-boxBg border border-boxBorder text-white focus:outline-none focus:border-neonLime text-sm">
        </div>

        <!-- Botões Salvar / Cancelar -->
        <div class="flex items-center justify-end gap-2.5 pt-3 border-t border-boxBorder">
          <button type="button" onclick="closeCreateModal()"
            class="px-5 py-3 rounded-xl bg-boxBg border border-boxBorder text-gray-300 font-bold text-sm hover:text-white">
            Cancelar
          </button>
          <button type="submit"
            class="px-6 py-3 rounded-xl bg-neonLime hover:bg-lime-300 text-black font-black text-sm shadow-lg">
            SALVAR TREINO
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== MODAL DE CONFIRMAÇÃO CUSTOMIZADO (Sem alert/confirm nativos) ==================== -->
  <div id="customConfirmModal" class="fixed inset-0 z-50 hidden bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-boxCard border border-boxBorder rounded-3xl max-w-md w-full p-6 text-center shadow-2xl">
      <div class="w-12 h-12 rounded-2xl bg-red-500/20 text-red-400 flex items-center justify-center mx-auto mb-3 text-xl">
        <i class="fa-solid fa-triangle-exclamation"></i>
      </div>
      <h3 id="confirmTitle" class="text-lg font-extrabold text-white mb-2">Confirmar Ação</h3>
      <p id="confirmMessage" class="text-sm text-gray-400 mb-6">Tem certeza que deseja continuar?</p>
      <div class="flex items-center justify-center gap-3">
        <button onclick="closeConfirmModal()" class="flex-1 py-3 rounded-xl bg-boxBg border border-boxBorder text-gray-300 font-bold text-sm">
          Cancelar
        </button>
        <button id="confirmActionBtn" class="flex-1 py-3 rounded-xl bg-red-600 hover:bg-red-500 text-white font-extrabold text-sm">
          Confirmar
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== TOAST NOTIFICATION ==================== -->
  <div id="toastNotification" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden px-5 py-3 rounded-2xl bg-gray-900 border border-neonLime text-white text-xs sm:text-sm font-bold shadow-2xl flex items-center gap-2.5">
    <i class="fa-solid fa-circle-check text-neonLime"></i>
    <span id="toastMessage">Ação concluída!</span>
  </div>

  <!-- ==================== JAVASCRIPT COMPLETO ==================== -->
  <script>
    // =========================================================================
    // 1. LISTA OFICIAL DE CATEGORIAS
    // =========================================================================
    const CATEGORIES = [
      'Todos',
      'Treinos em dupla',
      'CrossFit',
      'HYROX',
      'AMRAP',
      'EMOM',
      'FOR TIME',
      'Força',
      'Ginástica',
      'Cardio'
    ];

    // =========================================================================
    // 2. BANCO DE DADOS INICIAL DE WODs (17 DO PDF + TREINOS DE TODAS AS CATEGORIAS)
    // =========================================================================
    const DEFAULT_WODS = [
      // --- TREINOS EXTRAÍDOS DO PDF (TREINOS EM DUPLA E CORRELATOS) ---
      {
        id: 'pdf-1',
        title: 'M.M.C (Macho. Murph. Coelho)',
        mainCategory: 'Treinos em dupla',
        tags: ['Treinos em dupla', 'CrossFit', 'FOR TIME'],
        timerType: 'FORTIME',
        duration: 40,
        fromPdf: true,
        description: `10 ROUNDS (DUPLAS):
• 200m Run
• 10 Pull-up
• 20 Push-up
• 30 Air Squat
• 2 Macho Man (3 Power Clean + 3 Front Squat + 3 Shoulder to Overhead)`,
        loads: 'RX: 135/95 lb | INT: 115/75 lb | SC: 95/65 lb',
        notes: 'CrossFit Selva — Juntos somos mais fortes. Disciplina constrói liberdade.'
      },
      {
        id: 'pdf-2',
        title: 'Black Rabbit',
        mainCategory: 'Treinos em dupla',
        tags: ['Treinos em dupla', 'AMRAP', 'CrossFit'],
        timerType: 'AMRAP',
        duration: 35,
        fromPdf: true,
        description: `AMRAP 35' (DUPLAS):
Bloco 1 — 4 Rounds:
• 400m Run
• Box Jump
• 10 Power Snatch
• 8 Bar Muscle-Up
— REST 1' —

Bloco 2 — 30-24-18:
• Deadlift
• HSPU (Handstand Push-up)
— REST 1' —

Bloco 3:
• 15 Chest to Bar
• 30 KBS (Kettlebell Swing)
• 45 Air Squat Sync
• 50 Push-up Sync
— REST 1' —

Bloco 4:
• 45 Air Squat Sync
• 30 KBS
• 15 Chest to Bar

Final AMRAP (tempo restante):
• 6 Clean & Jerk
• 8 Wall Walk
• 10 Burpee Face Bar Sync`,
        loads: 'Carga padrão CrossFit Selva (RX / INT / SC)',
        notes: 'Com tudo! Atenção aos movimentos sincronizados (Sync).'
      },
      {
        id: 'pdf-3',
        title: 'Macaw On Fire (WOD Final)',
        mainCategory: 'Treinos em dupla',
        tags: ['Treinos em dupla', 'FOR TIME', 'CrossFit'],
        timerType: 'FORTIME',
        duration: 15,
        fromPdf: true,
        description: `FOR TIME 15 MINUTOS (PIRÂMIDE DUPLAS):
• 50 Wall Ball + Sync Air Squat (2)
• 40 Chest to Bar / Pull-up + Sync Lunge (3)
• 30 Wall Ball / Sync Lunge
• 20 HSPU (mín. 10) + Push-up e/ou 10 Sync Push-up
• 15 Complex (5+5+5): 1 Clean + 2 Front Squats + 1 Jerk
• 20 HSPU (mín. 10) + Push-up e/ou 10 Sync Push-up
• 30 Sync Lunge (3) + Chest to Bar / Pull-up
• 40 Wall Ball + Chest to Bar / Pull-up
• 50 Sync Air Squat (2)`,
        loads: 'WB: 20/16 lbs (M) / 14/10 lbs (F) | KTB: 24/20 kg (M) / 16/12 kg (F) | Barbell: 125/95 lbs (M) / 85/65 lbs (F)',
        notes: 'WOD Final Competição Interna Macaw CrossFit.'
      },
      {
        id: 'pdf-4',
        title: 'A Sombra e a Escuridão',
        mainCategory: 'Treinos em dupla',
        tags: ['Treinos em dupla', 'FOR TIME', 'CrossFit'],
        timerType: 'FORTIME',
        duration: 35,
        fromPdf: true,
        description: `FOR TIME — TIME CAP: 35' (Sequência de 22 reps):
• 22 Push-ups
• 22 Air Squats
• 22 Kettlebell Swings (53/35 lbs)
• 22 Pull-ups
• 22 Deadlifts (95/65 lbs)
• 22 Push Press (95/65 lbs)
• 22 Handstand Push-ups (HSPU)
• 22 Hand Release Push-ups
• 22 Kettlebell Goblet Squats (53/35 lbs)
• 22 Air Squats
• 22 Pull-ups
• 22 Hang Power Cleans (95/65 lbs)
• 22 Thrusters (95/65 lbs)
• 22 Chest to Bar
• 22 Hand Release Push-ups
• 22 Kettlebell High-Pulls (53/35 lbs)
• 22 Chest-to-Bar Pull-ups
• 22 Front Squats (95/65 lbs)
• 22 Burpees
• 22 Push-ups`,
        loads: 'Barbell: 95/65 lbs | Kettlebell: 53/35 lbs',
        notes: 'Duas forças, um só destino. Força, disciplina e resistência.'
      },
      {
        id: 'pdf-5',
        title: 'Princesa Isabel (Aulão de Feriado)',
        mainCategory: 'Treinos em dupla',
        tags: ['Treinos em dupla', 'FOR TIME', 'CrossFit'],
        timerType: 'FORTIME',
        duration: 28,
        fromPdf: true,
        description: `4 ROUNDS — CAP 28' (DUPLAS):
• 400m Run Sincronizado
• 40 DB Snatch (divide entre a dupla)
• 20 Push-up Sync
• 400m Run Sincronizado
• 40 Wall Ball
• 20 Pull-up Strict
• 100 Double Under`,
        loads: 'Dumbbell & Wall Ball padrão RX / Scale',
        notes: 'Aulão de Feriado Consciência Negra — Coach Coelho.'
      },
      {
        id: 'pdf-6',
        title: 'Dracarys (Rhaenyra Targaryen)',
        mainCategory: 'CrossFit',
        tags: ['CrossFit', 'FOR TIME', 'Treinos em dupla'],
        timerType: 'FORTIME',
        duration: 30,
        fromPdf: true,
        description: `FOR TIME — CAP 30':
• 21-15-9 Deadlift
• 20-20-20 KB Swing Russian
• 15-15-15 Burpees Over the Bar
• 15-9-3 Squat Clean
• 30-30-30 Sit-up
• 10-10-10 Burpee Pogo Over the Bar
• 9-6-3 Squat Clean & Jerk
• 7-7-7 Burpee BMU
• 5-5-5 Wall Walk`,
        loads: 'RX: 155/115 lb | INT: 135/95 lb | SC: 115/75 lb',
        notes: 'CrossFit Selva — Pode ser realizado individualmente ou dividindo em dupla.'
      },
      {
        id: 'pdf-7',
        title: 'HYROX 50% (Padrão Open Oficial)',
        mainCategory: 'HYROX',
        tags: ['HYROX', 'AMRAP', 'Cardio', 'Treinos em dupla'],
        timerType: 'AMRAP',
        duration: 30,
        fromPdf: true,
        description: `BUY-IN: 1.600m de Corrida
Depois, AMRAP 30':
1. 500m Corrida + 500m SkiErg
2. 500m Corrida + 25m Sled Push (152 kg)
3. 500m Corrida + 25m Sled Pull (103 kg)
4. 500m Corrida + 40m Burpee Broad Jumps
5. 500m Corrida + 500m Row
6. 500m Corrida + 100m Farmer's Carry (2x24 kg)
7. 500m Corrida + 50m Sandbag Lunges (20 kg)
8. 500m Corrida + 50 Wall Balls`,
        loads: 'Sled Push: 152 kg | Sled Pull: 103 kg | Farmer: 2x24 kg | Sandbag: 20 kg',
        notes: 'Treino pela metade (4 km corrida + 8 estações). Força + Resistência = HYROX!'
      },
      {
        id: 'pdf-8',
        title: 'HYROX 50% (Versão Adaptada Box)',
        mainCategory: 'HYROX',
        tags: ['HYROX', 'AMRAP', 'Cardio', 'Treinos em dupla'],
        timerType: 'AMRAP',
        duration: 30,
        fromPdf: true,
        description: `BUY-IN: 1.600m de Corrida
Depois, AMRAP 30':
1. 500m Corrida + 25 Remada no Ring Row
2. 500m Corrida + 40m Burpee Broad Jumps
3. 500m Corrida + 500m Row
4. 500m Corrida + 100m Farmer's Carry
5. 500m Corrida + 50m Sandbag Lunges
6. 500m Corrida + 50 Wall Balls
7. 500m Corrida + 50 Wall Balls`,
        loads: 'Cargas oficiais Padrão Open adaptadas para o Box',
        notes: 'Versão sem trenó (Sled) utilizando Ring Row e estações funcionais.'
      },
      {
        id: 'pdf-9',
        title: 'Crime e Castigo',
        mainCategory: 'Treinos em dupla',
        tags: ['Treinos em dupla', 'FOR TIME', 'CrossFit'],
        timerType: 'FORTIME',
        duration: 30,
        fromPdf: true,
        description: `FOR TIME — CAP 30' (DUPLAS):
• 96 Air Squat + 11 Pull-up (cada) + 200m Run Sinc
• 96 Front Squat + 27 Chest to Bar + 200m Run Sinc
• 96 Wall Ball + 11 Pull-up (cada) + 200m Run Sinc
• 96 Front Rack Lunges + 27 Chest to Bar + 200m Run Sinc
• 96 Medball Clean + 11 BMU (cada) + 200m Run Sinc`,
        loads: 'RX: 95/75 lb | INT: 75/55 lb | SC: 65/45 lb',
        notes: 'CrossFit Selva — Exercícios marcados com (CADA) são feitos por ambos os atletas.'
      },
      {
        id: 'pdf-10',
        title: 'Jessie',
        mainCategory: 'Treinos em dupla',
        tags: ['Treinos em dupla', 'CrossFit', 'AMRAP'],
        timerType: 'FORTIME',
        duration: 25,
        fromPdf: true,
        description: `PARTE 1 — 7-14-21-28:
• Shoulder to Overhead
• Box Jump
• Pogo Burpee Sync
• 800m Run
• 7 Wall Walk HSPU

— REST 2' —

PARTE 2 — AMRAP:
• 7 Toes to Bar
• 50 Double Unders (D.U.)
• 7 Chest to Bar
• 50 Single Cross Over
• 7 BMU (Bar Muscle-Up)
• 100 Single Under`,
        loads: 'RX: 155/115 lb | INT: 135/95 lb | SC: 95/65 lb',
        notes: 'CrossFit Selva — Pogo Burpee sincronizado na primeira parte.'
      },
      {
        id: 'pdf-11',
        title: 'O Cravo Brigou com a Rosa',
        mainCategory: 'CrossFit',
        tags: ['CrossFit', 'FOR TIME', 'Treinos em dupla'],
        timerType: 'FORTIME',
        duration: 22,
        fromPdf: true,
        description: `4 ROUNDS FOR TIME:
• 50 Double Unders (DUs)
• 10 Power Clean
• 15 Box Jump
• 40 Lunges
• 15 Box Jump
• 10 Power Clean
• 15 Pogo Burpee Over the Bar`,
        loads: 'Carga moderada para manter fluxo constante nos 4 rounds',
        notes: 'Excelente condicionamento metabólico e potência de quadril.'
      },
      {
        id: 'pdf-12',
        title: 'Pajé Híbrido',
        mainCategory: 'HYROX',
        tags: ['HYROX', 'AMRAP', 'Cardio', 'Treinos em dupla'],
        timerType: 'AMRAP',
        duration: 45,
        fromPdf: true,
        description: `AMRAP 45' (Endurance & Híbrido):
• 25 Burpees
• 200m de Corrida
• 40 Agachamentos (Air Squat)
• 200m de Corrida
• 30 Push-up Hand Release
• 200m de Corrida
• 40 Lunges
• 200m de Corrida
• 50 Sit-up`,
        loads: 'Peso Corporal (Bodyweight Endurance)',
        notes: 'CrossFit Aldeia — Na aldeia nós treinamos corpo, mente e espírito!'
      },
      {
        id: 'pdf-13',
        title: "Dupla AMRAP 30'",
        mainCategory: 'Treinos em dupla',
        tags: ['Treinos em dupla', 'AMRAP', 'CrossFit'],
        timerType: 'AMRAP',
        duration: 30,
        fromPdf: true,
        description: `AMRAP 30' EM DUPLA:
• 200m Run Syncro
• 12 C2B / 24 Pull-up
• 10 Squat Snatch
• 12 C2B / 24 Pull-up
• 100 DU / 200 SU
• 12 C2B / 24 Pull-up
• 10 Overhead Squat
• 12 C2B / 24 Pull-up`,
        loads: 'RX: 115/75 lb | Wall Ball 20 lb',
        notes: 'Corrida em dupla sincronizada. Dividam os demais movimentos como quiserem!'
      },
      {
        id: 'pdf-14',
        title: 'Eu Quero Doce, Eu Quero Bala',
        mainCategory: 'Treinos em dupla',
        tags: ['Treinos em dupla', 'EMOM', 'CrossFit'],
        timerType: 'EMOM',
        duration: 24,
        fromPdf: true,
        description: `5 ROUNDS EM DUPLA (A cada 4 min + 1 min Rest):
ATLETA A realiza:
• 30 Wall Ball
• 8 Devil Clusters
• 200m Run
• 7 BMU/RMU (ou 14 Pull-up)

ATLETA B (no tempo restante da janela de 4'):
• Rounds 1, 3 e 5: MAX Burpee Box Jump Over
• Rounds 2 e 4: MAX Box Jump Over
— REST 1' entre rounds —`,
        loads: 'Wall Ball & Dumbbells padrão RX / Scale',
        notes: 'Selva CrossFit WOD For Pairs — Alternem os papéis a cada round!'
      },
      {
        id: 'pdf-15',
        title: 'Need For Speed',
        mainCategory: 'Treinos em dupla',
        tags: ['Treinos em dupla', 'AMRAP', 'CrossFit'],
        timerType: 'AMRAP',
        duration: 27,
        fromPdf: true,
        description: `AMRAP 27' (Individual ou Dupla):
A CADA 3 MINUTOS:
• 200m Run

No tempo restante, avance no AMRAP:
• 30 Wall Balls
• 15 Chest to Bar
• 10 Ground to Overheads (155/105 lb)
• 15 Burpee Over the Bar
• 30 Double Under`,
        loads: 'RX: 155/105 lb',
        notes: 'Disciplina é o que te faz mais rápido. Fique atento ao relógio a cada 3 minutos!'
      },
      {
        id: 'pdf-16',
        title: 'Chora Não (2 Rounds Pitoco)',
        mainCategory: 'Treinos em dupla',
        tags: ['Treinos em dupla', 'AMRAP', 'CrossFit'],
        timerType: 'AMRAP',
        duration: 16,
        fromPdf: true,
        description: `3 BLOCOS AMRAP 4' (Rest 1' entre blocos):

BLOCO 1 — AMRAP 4':
• 20 Hang Snatch
• 20 Kipping Pull-up
• 100 Double Under (DU)
• 100m Run sincronizado
(Obs: Tempo restante = Máximo de Pull-up)

BLOCO 2 — AMRAP 4':
• 16 Power Snatch
• 16 Kipping C2B
• 16 Burpee Over the Bar
• 100m Run sincronizado
(Obs: Tempo restante = Máximo de Push-up sinc.)

BLOCO 3 — AMRAP 4':
• 12 Squat Snatch
• 12 BMU (Bar Muscle-Up)
• 100 Crossover DU
• 100m Run sincronizado
(Obs: Tempo restante = Máximo de Air Squat sinc.)`,
        loads: 'RX: 115/75 lb | INT: 95/65 lb | SC: 75/55 lb',
        notes: 'CrossFit Selva — Juntos somos mais fortes!'
      },
      {
        id: 'pdf-17',
        title: 'Os Eliminados',
        mainCategory: 'Treinos em dupla',
        tags: ['Treinos em dupla', 'FOR TIME', 'CrossFit', 'Cardio', 'Ginástica'],
        timerType: 'FORTIME',
        duration: 40,
        fromPdf: true,
        description: `6 ROUNDS FOR TIME — CAP 40' (DUPLAS):
• 15/12 Cal Row
• 8 Power Snatch (135/95 lb)
• 10 Toes to Bar
• 8 Synchro Burpee Over Bar
• 12 Box Jump Overs
• 8 Shoulder to Overhead (135/95 lb)
• 400m Run em Dupla`,
        loads: 'RX: 135/95 lb',
        notes: 'REGRAS: Dividam as reps como quiserem; Burpees e Corrida sincronizados; cada dupla termina junta a corrida.'
      },

      // --- TREINOS EXTRAS PARA TODAS AS OUTRAS CATEGORIAS ---
      {
        id: 'hyrox-full-1',
        title: 'HYROX Full Race Simulation',
        mainCategory: 'HYROX',
        tags: ['HYROX', 'FOR TIME', 'Cardio'],
        timerType: 'FORTIME',
        duration: 75,
        fromPdf: false,
        description: `FOR TIME (Simulação Completa Oficial):
• 1.000m Run + 1.000m SkiErg
• 1.000m Run + 50m Sled Push
• 1.000m Run + 50m Sled Pull
• 1.000m Run + 80m Burpee Broad Jumps
• 1.000m Run + 1.000m Row
• 1.000m Run + 200m Farmer's Carry
• 1.000m Run + 100m Sandbag Lunges
• 1.000m Run + 100 Wall Balls`,
        loads: 'Open: Sled Push 152/102kg | Pull 103/78kg | Farmer 2x24/16kg | Sandbag 20/10kg | WB 6/4kg',
        notes: 'Gerencie o pace nas corridas de 1km para não quebrar nas estações de perna.'
      },
      {
        id: 'hyrox-erg-2',
        title: 'HYROX Engine & Grip',
        mainCategory: 'HYROX',
        tags: ['HYROX', 'FOR TIME', 'Cardio'],
        timerType: 'FORTIME',
        duration: 28,
        fromPdf: false,
        description: `4 ROUNDS FOR TIME (Cap 28'):
• 1.000m SkiErg (ou Row)
• 40m Burpee Broad Jump
• 100m Farmer's Carry Pesado
• 30 Wall Balls`,
        loads: 'Farmer Carry: 2x32/24 kg | Wall Ball: 9/6 kg',
        notes: 'Foco em resistência de pegada e transição rápida para os Wall Balls.'
      },
      {
        id: 'forca-1',
        title: 'Força — LPO Clean Complex & Squat',
        mainCategory: 'Força',
        tags: ['Força', 'CrossFit', 'EMOM'],
        timerType: 'EMOM',
        duration: 25,
        fromPdf: false,
        description: `PARTE A — Every 2' x 6 Sets (12 min):
• 1 Power Clean
• 1 Hang Squat Clean
• 2 Front Squats
(Progredir carga de 70% até 85% do 1RM)

PARTE B — Back Squat:
• 5 Sets x 5 Reps @ 80% 1RM (Descanso 2' entre séries)

PARTE C — Core Acessório (3 Sets):
• 45s Weighted Plank + 15 GHD Sit-ups`,
        loads: '70% a 85% do 1RM de Clean / Back Squat',
        notes: 'Priorize postura de tronco firme e velocidade na entrada debaixo da barra.'
      },
      {
        id: 'forca-2',
        title: 'Força — Deadlift & Strict Press',
        mainCategory: 'Força',
        tags: ['Força'],
        timerType: 'FORTIME',
        duration: 30,
        fromPdf: false,
        description: `PARTE A — Deadlift (Levantamento Terra):
• Séries: 5 - 5 - 3 - 3 - 1 - 1
(Construir carga pesada até 90-92% 1RM com técnica perfeita)

PARTE B — Super-set Superior (4 Rounds):
• 6 Strict Press (Desenvolvimento Militar)
• 6 Weighted Strict Pull-ups (Barra fixa com carga)
• 90s Descanso entre rounds`,
        loads: 'Progressão pesada (RPE 8.5 - 9.5)',
        notes: 'Mantenha a barra colada nas canelas no Deadlift e glúteos contraídos no Strict Press.'
      },
      {
        id: 'emom-1',
        title: 'EMOM 20\' — Engine & Barbell',
        mainCategory: 'EMOM',
        tags: ['EMOM', 'CrossFit', 'Cardio'],
        timerType: 'EMOM',
        duration: 20,
        fromPdf: false,
        description: `EMOM 20 MINUTOS (4 Ciclos de 5 Minutos):
• Minuto 1: 15/12 Cal Assault / Echo Bike
• Minuto 2: 12 Thrusters (95/65 lb)
• Minuto 3: 15 Toes to Bar
• Minuto 4: 45 Double Unders
• Minuto 5: REST (Descanso ativo)`,
        loads: 'RX: 95/65 lb | SC: 65/45 lb',
        notes: 'Tente completar cada estação em até 40-45 segundos para garantir 15s de transição.'
      },
      {
        id: 'emom-2',
        title: 'EMOM 16\' — Ginástica & Core',
        mainCategory: 'EMOM',
        tags: ['EMOM', 'Ginástica', 'CrossFit'],
        timerType: 'EMOM',
        duration: 16,
        fromPdf: false,
        description: `EMOM 16 MINUTOS (4 Ciclos):
• Minuto 1: 4-6 Bar Muscle-Ups (ou 10 Chest-to-Bar)
• Minuto 2: 8-12 Handstand Push-ups (HSPU)
• Minuto 3: 15 V-Ups ou GHD Sit-ups
• Minuto 4: 45s Hollow Hold / Plank`,
        loads: 'Peso Corporal (Ginástica)',
        notes: 'Escolha um número de repetições que você consiga sustentar unbroken nos 4 rounds.'
      },
      {
        id: 'ginastica-1',
        title: 'Ginástica — Skill & Volume Strict',
        mainCategory: 'Ginástica',
        tags: ['Ginástica', 'CrossFit'],
        timerType: 'FORTIME',
        duration: 20,
        fromPdf: false,
        description: `5 ROUNDS FOR QUALITY (Sem pressa, foco técnico):
• 3 Wall Walks (com pausa de 2s na parede)
• 10 Strict Pull-ups (ou 6-8 Chest-to-Bar)
• 15 Strict Ring Dips (ou Push-ups com déficit)
• 30s L-Sit Hold nas paralelas ou argolas`,
        loads: 'Peso Corporal',
        notes: 'Controle total da fase excêntrica em todos os movimentos.'
      },
      {
        id: 'cardio-1',
        title: 'Cardio — Triple Threat Conditioning',
        mainCategory: 'Cardio',
        tags: ['Cardio', 'FOR TIME', 'HYROX'],
        timerType: 'FORTIME',
        duration: 30,
        fromPdf: false,
        description: `FOR TIME (Cap 30'):
• 1.500m Row (Remo)
• 3.000m Echo / Assault Bike
• 1.500m Run (Corrida)`,
        loads: 'Ergômetros & Corrida',
        notes: 'Mantenha ritmo forte e constante (Zona 4), acelerando nos últimos 400m de corrida.'
      },
      {
        id: 'cardio-2',
        title: 'Cardio — Intervalos Anaeróbios Ski & Row',
        mainCategory: 'Cardio',
        tags: ['Cardio', 'EMOM', 'HYROX'],
        timerType: 'EMOM',
        duration: 24,
        fromPdf: false,
        description: `8 ROUNDS (2 min ON / 1 min OFF = 24'):
Dentro da janela de 2 minutos:
• 250m SkiErg Sprint
• No tempo restante dos 2', MAX Calorias no Row (Remo)
• 1 minuto de descanso completo entre rounds`,
        loads: 'Damper 6-7 no SkiErg e Row',
        notes: 'Anote o total de calorias acumuladas nos 8 rounds.'
      },
      {
        id: 'crossfit-fran',
        title: 'Benchmark — FRAN',
        mainCategory: 'CrossFit',
        tags: ['CrossFit', 'FOR TIME'],
        timerType: 'FORTIME',
        duration: 10,
        fromPdf: false,
        description: `FOR TIME (21 - 15 - 9):
• Thrusters
• Pull-ups`,
        loads: 'RX: 95/65 lb | INT: 75/55 lb | SC: 65/45 lb',
        notes: 'O benchmark clássico mais famoso do CrossFit. Intensidade máxima!'
      },
      {
        id: 'crossfit-cindy',
        title: 'Benchmark — CINDY',
        mainCategory: 'AMRAP',
        tags: ['AMRAP', 'CrossFit', 'Ginástica'],
        timerType: 'AMRAP',
        duration: 20,
        fromPdf: false,
        description: `AMRAP 20 MINUTOS:
• 5 Pull-ups
• 10 Push-ups
• 15 Air Squats`,
        loads: 'Peso Corporal',
        notes: 'Meta avançada: 20+ rounds completos.'
      }
    ];

    // =========================================================================
    // 3. ESTADO GLOBAL DA APLICAÇÃO
    // =========================================================================
    const STORAGE_KEY = 'selva_hyrox_wods_v1';
    let wods = [];
    let selectedCategory = 'Todos';
    let searchQuery = '';

    // Estado do Screen Wake Lock (Manter Tela Ativa)
    let wakeLockSentinel = null;
    let isWakeLockDesired = false;

    // Estado do Cronômetro
    let timerInterval = null;
    let isTimerRunning = false;
    let timerMode = 'FORTIME'; // 'FORTIME', 'AMRAP', 'EMOM', 'TABATA'
    let configuredMinutes = 20;
    let elapsedSeconds = 0;
    let prepSecondsRemaining = 0; // Contagem de 10s antes de começar
    let roundCount = 0;
    let currentWod = null;

    // =========================================================================
    // 4. INICIALIZAÇÃO
    // =========================================================================
    window.onload = function () {
      loadWodsFromStorage();
      renderCategoryTabs();
      renderSecondaryCheckboxes();
      filterWods();
      updateWakeLockUI(false);

      // Reativar Wake Lock automaticamente se o usuário voltar para a aba
      document.addEventListener('visibilitychange', async () => {
        if (document.visibilityState === 'visible' && isWakeLockDesired) {
          await requestWakeLock(true);
        }
      });
    };

    function loadWodsFromStorage() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) {
          wods = JSON.parse(saved);
        } else {
          wods = [...DEFAULT_WODS];
          saveWodsToStorage();
        }
      } catch (e) {
        console.error('Erro ao ler localStorage:', e);
        wods = [...DEFAULT_WODS];
      }
    }

    function saveWodsToStorage() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(wods));
      } catch (e) {
        console.error('Erro ao salvar no localStorage:', e);
      }
    }

    // =========================================================================
    // 5. FUNÇÃO PRINCIPAL: MANTER TELA ATIVA (SCREEN WAKE LOCK API)
    // =========================================================================
    async function toggleWakeLock() {
      if (isWakeLockDesired) {
        await releaseWakeLock();
      } else {
        await requestWakeLock(false);
      }
    }

    async function requestWakeLock(silent = false) {
      isWakeLockDesired = true;
      const banner = document.getElementById('wakeLockBanner');
      const bannerMsg = document.getElementById('wakeLockBannerMsg');

      if ('wakeLock' in navigator) {
        try {
          wakeLockSentinel = await navigator.wakeLock.request('screen');
          updateWakeLockUI(true);

          wakeLockSentinel.addEventListener('release', () => {
            // Se foi liberado pelo sistema enquanto a aba estava oculta, a UI reflete,
            // mas isWakeLockDesired permanece true para reativar ao voltar.
            if (document.visibilityState !== 'visible') {
              updateWakeLockUI(false);
            }
          });

          banner.classList.remove('hidden');
          bannerMsg.textContent = 'TELA ATIVA LIGADA! Seu celular não apagará enquanto você acompanha o WOD.';
          if (!silent) showToast('Tela Ativa ativada! O celular não apagará.');
        } catch (err) {
          // Fallback caso o navegador ou iframe bloqueie a API de Wake Lock
          console.warn('Wake Lock bloqueado pelo ambiente/iframe:', err);
          updateWakeLockUI(true, true);
          banner.classList.remove('hidden');
          bannerMsg.textContent = 'Modo Tela Ativa (Simulado): Mantenha o navegador em primeiro plano durante o treino.';
          if (!silent) showToast('Modo Tela Ativa acionado!');
        }
      } else {
        // Navegador antigo sem suporte à API
        updateWakeLockUI(true, true);
        banner.classList.remove('hidden');
        bannerMsg.textContent = 'Seu navegador não suporta bloqueio nativo de tela. Mantenha o brilho ativo.';
        if (!silent) showToast('Modo Tela Ativa ativado!');
      }
    }

    async function releaseWakeLock() {
      isWakeLockDesired = false;
      if (wakeLockSentinel) {
        try {
          await wakeLockSentinel.release();
        } catch (e) {}
        wakeLockSentinel = null;
      }
      updateWakeLockUI(false);
      document.getElementById('wakeLockBanner').classList.add('hidden');
      showToast('Manter Tela Ativa desativado.');
    }

    function updateWakeLockUI(active, isFallback = false) {
      // Botão no Header
      const btn = document.getElementById('btnWakeLock');
      const dot = document.getElementById('wakeLockDot');
      const text = document.getElementById('wakeLockText');

      // Botão dentro do Modal do Cronômetro
      const mBtn = document.getElementById('modalWakeLockBtn');
      const mDot = document.getElementById('modalWakeLockDot');
      const mText = document.getElementById('modalWakeLockText');

      if (active) {
        btn.className = 'flex items-center gap-2 px-3.5 py-2.5 rounded-xl font-extrabold text-xs sm:text-sm transition-all duration-200 border border-neonLime bg-neonLime/15 text-neonLime wakelock-active-glow active:scale-95';
        dot.className = 'w-2.5 h-2.5 rounded-full bg-neonLime animate-ping';
        text.textContent = isFallback ? 'TELA ATIVA (ON)' : 'TELA ATIVA: ON';

        mBtn.className = 'flex items-center gap-2 px-3.5 py-2 rounded-xl font-extrabold text-xs sm:text-sm border border-neonLime bg-neonLime/15 text-neonLime transition-all active:scale-95';
        mDot.className = 'w-2.5 h-2.5 rounded-full bg-neonLime animate-pulse';
        mText.textContent = 'TELA ATIVA: ON';
      } else {
        btn.className = 'flex items-center gap-2 px-3.5 py-2.5 rounded-xl font-bold text-xs sm:text-sm transition-all duration-200 border border-boxBorder bg-boxCard text-gray-300 hover:border-neonLime/60 active:scale-95';
        dot.className = 'w-2.5 h-2.5 rounded-full bg-gray-500';
        text.textContent = 'MANTER TELA ATIVA';

        mBtn.className = 'flex items-center gap-2 px-3.5 py-2 rounded-xl font-bold text-xs sm:text-sm border border-boxBorder bg-boxCard text-gray-300 transition-all active:scale-95';
        mDot.className = 'w-2.5 h-2.5 rounded-full bg-gray-500';
        mText.textContent = 'TELA ATIVA: OFF';
      }
    }

    // =========================================================================
    // 6. RENDERIZAÇÃO DE CATEGORIAS, PESQUISA E CARDS DE WOD
    // =========================================================================
    function renderCategoryTabs() {
      const container = document.getElementById('categoryTabs');
      container.innerHTML = CATEGORIES.map(cat => {
        const isSelected = selectedCategory === cat;
        const count = cat === 'Todos'
          ? wods.length
          : wods.filter(w => w.mainCategory === cat || (w.tags && w.tags.includes(cat))).length;

        const baseClasses = 'shrink-0 px-4 py-2.5 rounded-xl font-bold text-xs sm:text-sm transition-all flex items-center gap-2 border cursor-pointer select-none active:scale-95';
        const activeClasses = isSelected
          ? 'bg-neonLime text-black border-neonLime shadow-md font-extrabold'
          : 'bg-boxCard text-gray-300 border-boxBorder hover:border-gray-500';

        return `
          <button onclick="selectCategory('${cat}')" class="${baseClasses} ${activeClasses}">
            <span>${cat}</span>
            <span class="px-1.5 py-0.5 rounded-md text-[11px] ${isSelected ? 'bg-black/20 text-black' : 'bg-boxBg text-gray-400'}">${count}</span>
          </button>
        `;
      }).join('');
    }

    function selectCategory(cat) {
      selectedCategory = cat;
      renderCategoryTabs();
      filterWods();
    }

    function clearSearch() {
      document.getElementById('searchInput').value = '';
      filterWods();
    }

    function filterWods() {
      const input = document.getElementById('searchInput');
      searchQuery = input.value.trim().toLowerCase();
      document.getElementById('clearSearchBtn').classList.toggle('hidden', searchQuery.length === 0);

      const filtered = wods.filter(wod => {
        const matchesCat = selectedCategory === 'Todos' ||
          wod.mainCategory === selectedCategory ||
          (wod.tags && wod.tags.includes(selectedCategory));

        const matchesSearch = !searchQuery ||
          wod.title.toLowerCase().includes(searchQuery) ||
          wod.description.toLowerCase().includes(searchQuery) ||
          (wod.loads && wod.loads.toLowerCase().includes(searchQuery)) ||
          (wod.notes && wod.notes.toLowerCase().includes(searchQuery)) ||
          wod.mainCategory.toLowerCase().includes(searchQuery);

        return matchesCat && matchesSearch;
      });

      document.getElementById('resultsCount').textContent =
        `Exibindo ${filtered.length} ${filtered.length === 1 ? 'treino' : 'treinos'} em "${selectedCategory}"`;

      renderWodsGrid(filtered);
    }

    function getCategoryBadgeStyle(cat) {
      switch (cat) {
        case 'Treinos em dupla': return 'bg-neonLime/15 text-neonLime border-neonLime/30';
        case 'HYROX': return 'bg-neonOrange/20 text-neonOrange border-neonOrange/40';
        case 'Força': return 'bg-purple-500/20 text-purple-300 border-purple-500/40';
        case 'EMOM': return 'bg-cyan-500/20 text-cyan-300 border-cyan-500/40';
        case 'AMRAP': return 'bg-emerald-500/20 text-emerald-300 border-emerald-500/40';
        case 'Ginástica': return 'bg-pink-500/20 text-pink-300 border-pink-500/40';
        case 'Cardio': return 'bg-blue-500/20 text-blue-300 border-blue-500/40';
        default: return 'bg-gray-800 text-gray-200 border-gray-700';
      }
    }

    function renderWodsGrid(list) {
      const grid = document.getElementById('wodsGrid');
      const empty = document.getElementById('emptyState');

      if (list.length === 0) {
        grid.innerHTML = '';
        empty.classList.remove('hidden');
        return;
      }

      empty.classList.add('hidden');
      grid.innerHTML = list.map(wod => {
        const badgeStyle = getCategoryBadgeStyle(wod.mainCategory);
        const timerBadge = `${wod.timerType} ${wod.duration ? wod.duration + "'" : ''}`;

        return `
          <article class="bg-boxCard hover:bg-boxCardHover border border-boxBorder rounded-3xl p-5 flex flex-col justify-between transition-all duration-200 shadow-lg">
            <div>
              <!-- Topo do Card: Categoria + Timer + Ações -->
              <div class="flex items-start justify-between gap-2 mb-3">
                <div class="flex flex-wrap items-center gap-1.5">
                  <span class="px-2.5 py-1 rounded-lg text-[11px] font-extrabold uppercase border ${badgeStyle}">
                    ${wod.mainCategory}
                  </span>
                  <span class="px-2.5 py-1 rounded-lg text-[11px] font-bold uppercase bg-boxBg text-gray-300 border border-boxBorder">
                    <i class="fa-regular fa-clock mr-1 text-neonLime"></i>${timerBadge}
                  </span>
                  ${wod.fromPdf ? `<span class="px-2 py-1 rounded-lg text-[10px] font-bold uppercase bg-white/5 text-gray-400" title="Importado do PDF"><i class="fa-solid fa-file-pdf text-red-400 mr-1"></i>PDF</span>` : ''}
                </div>

                <!-- Botões Editar e Excluir -->
                <div class="flex items-center gap-1 shrink-0">
                  <button onclick="openEditModal('${wod.id}')" class="w-8 h-8 rounded-lg bg-boxBg hover:bg-gray-800 text-gray-400 hover:text-white flex items-center justify-center transition-colors" title="Editar WOD">
                    <i class="fa-solid fa-pen text-xs"></i>
                  </button>
                  <button onclick="confirmDeleteWod('${wod.id}')" class="w-8 h-8 rounded-lg bg-boxBg hover:bg-red-950 text-gray-400 hover:text-red-400 flex items-center justify-center transition-colors" title="Excluir WOD">
                    <i class="fa-solid fa-trash text-xs"></i>
                  </button>
                </div>
              </div>

              <!-- Título do WOD -->
              <h3 class="font-display text-2xl sm:text-3xl text-white uppercase tracking-wide leading-tight mb-2.5">
                ${escapeHtml(wod.title)}
              </h3>

              <!-- Descrição dos Exercícios -->
              <div class="bg-boxBg/80 border border-boxBorder/70 rounded-2xl p-3.5 text-xs sm:text-sm text-gray-200 whitespace-pre-line leading-relaxed max-h-56 overflow-y-auto mb-3 font-medium">
                ${escapeHtml(wod.description)}
              </div>

              <!-- Cargas (se houver) -->
              ${wod.loads ? `
                <div class="mb-2.5 px-3 py-2 rounded-xl bg-neonLime/10 border border-neonLime/25 text-neonLime text-xs font-bold">
                  <i class="fa-solid fa-weight-hanging mr-1.5"></i>${escapeHtml(wod.loads)}
                </div>
              ` : ''}

              <!-- Observações (se houver) -->
              ${wod.notes ? `
                <p class="text-xs text-gray-400 italic mb-3 line-clamp-2">
                  <i class="fa-solid fa-circle-info mr-1 text-gray-500"></i>${escapeHtml(wod.notes)}
                </p>
              ` : ''}
            </div>

            <!-- Rodapé do Card: Tags + Botão Gigante DAR PLAY -->
            <div class="pt-3 border-t border-boxBorder/70 flex flex-col gap-3">
              <div class="flex flex-wrap gap-1">
                ${(wod.tags || []).map(t => `
                  <span class="text-[10px] font-semibold px-2 py-0.5 rounded bg-boxBg text-gray-400">#${t}</span>
                `).join('')}
              </div>

              <button onclick="startWodSession('${wod.id}')"
                class="w-full py-3.5 rounded-2xl bg-neonLime hover:bg-lime-300 text-black font-black text-sm tracking-wide flex items-center justify-center gap-2 shadow-md transition-all active:scale-95">
                <i class="fa-solid fa-play"></i>
                <span>DAR PLAY NO WOD</span>
              </button>
            </div>
          </article>
        `;
      }).join('');
    }

    // =========================================================================
    // 7. MOTOR DO CRONÔMETRO E ÁUDIO (WEB AUDIO API - SEM ARQUIVOS EXTERNOS)
    // =========================================================================
    let audioCtx = null;

    function playBeep(frequency = 880, durationMs = 180, type = 'sine') {
      try {
        if (!audioCtx) {
          audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        }
        if (audioCtx.state === 'suspended') {
          audioCtx.resume();
        }
        const oscillator = audioCtx.createOscillator();
        const gainNode = audioCtx.createGain();
        oscillator.type = type;
        oscillator.frequency.setValueAtTime(frequency, audioCtx.currentTime);
        gainNode.gain.setValueAtTime(0.25, audioCtx.currentTime);
        gainNode.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + durationMs / 1000);

        oscillator.connect(gainNode);
        gainNode.connect(audioCtx.destination);
        oscillator.start();
        oscillator.stop(audioCtx.currentTime + durationMs / 1000);
      } catch (e) {
        // Ignora caso áudio esteja bloqueado
      }
    }

    function startWodSession(wodId) {
      const wod = wods.find(w => w.id === wodId);
      if (!wod) return;
      currentWod = wod;

      // Preenche quadro do treino no modal
      document.getElementById('activeWodCategory').textContent = wod.mainCategory;
      document.getElementById('activeWodMeta').textContent = `${wod.timerType} • ${wod.duration || 20} MIN`;
      document.getElementById('activeWodTitle').textContent = wod.title;
      document.getElementById('activeWodDescription').textContent = wod.description;

      const loadsEl = document.getElementById('activeWodLoads');
      if (wod.loads) {
        loadsEl.textContent = `CARGAS: ${wod.loads}`;
        loadsEl.classList.remove('hidden');
      } else {
        loadsEl.classList.add('hidden');
      }

      const notesEl = document.getElementById('activeWodNotes');
      if (wod.notes) {
        notesEl.textContent = `Obs: ${wod.notes}`;
        notesEl.classList.remove('hidden');
      } else {
        notesEl.classList.add('hidden');
      }

      // Configura modo e duração do WOD
      configuredMinutes = wod.duration || 20;
      setTimerMode(wod.timerType || 'FORTIME');
      resetTimer();

      // Abre modal e ativa Wake Lock automaticamente para proteger a tela
      document.getElementById('timerModal').classList.remove('hidden');
      if (!isWakeLockDesired) {
        requestWakeLock(true);
      }
    }

    function openFreeTimer() {
      currentWod = null;
      document.getElementById('activeWodCategory').textContent = 'CRONÔMETRO LIVRE';
      document.getElementById('activeWodMeta').textContent = 'MODO MANUAL';
      document.getElementById('activeWodTitle').textContent = 'Treino Livre / Cronômetro';
      document.getElementById('activeWodDescription').textContent =
        'Selecione acima o formato desejado (FOR TIME, AMRAP, EMOM ou TABATA), ajuste o tempo e pressione INICIAR.';
      document.getElementById('activeWodLoads').classList.add('hidden');
      document.getElementById('activeWodNotes').classList.add('hidden');

      configuredMinutes = 20;
      setTimerMode('FORTIME');
      resetTimer();

      document.getElementById('timerModal').classList.remove('hidden');
      if (!isWakeLockDesired) {
        requestWakeLock(true);
      }
    }

    function closeTimerModal() {
      pauseTimer();
      document.getElementById('timerModal').classList.add('hidden');
    }

    function setTimerMode(mode) {
      pauseTimer();
      timerMode = mode;

      // Atualiza visual dos botões de modo
      ['FORTIME', 'AMRAP', 'EMOM', 'TABATA'].forEach(m => {
        const btn = document.getElementById(`modeBtn-${m}`);
        if (m === mode) {
          btn.className = 'timer-mode-btn py-2.5 rounded-xl font-black text-xs sm:text-sm bg-neonLime text-black shadow transition-all';
        } else {
          btn.className = 'timer-mode-btn py-2.5 rounded-xl font-bold text-xs sm:text-sm text-gray-400 hover:text-white transition-all';
        }
      });

      const configBar = document.getElementById('timerConfigBar');
      const configLabel = document.getElementById('configLabel');
      const emomBadge = document.getElementById('emomRoundIndicator');

      if (mode === 'TABATA') {
        configBar.classList.add('hidden');
        emomBadge.classList.remove('hidden');
        emomBadge.textContent = '8 ROUNDS (20s ON / 10s OFF)';
      } else {
        configBar.classList.remove('hidden');
        configLabel.textContent = mode === 'FORTIME' ? 'Time Cap (Min):' : 'Duração (Min):';
        emomBadge.classList.toggle('hidden', mode !== 'EMOM');
      }

      resetTimer();
    }

    function adjustConfiguredMinutes(delta) {
      if (isTimerRunning) return;
      configuredMinutes = Math.max(1, Math.min(120, configuredMinutes + delta));
      document.getElementById('configuredMinutesDisplay').textContent = `${configuredMinutes}'`;
      resetTimer();
    }

    function changeRoundCount(delta) {
      roundCount = Math.max(0, roundCount + delta);
      document.getElementById('roundCounterValue').textContent = `${roundCount} ${roundCount === 1 ? 'ROUND' : 'ROUNDS'}`;
    }

    function toggleTimerPlayPause() {
      if (isTimerRunning) {
        pauseTimer();
      } else {
        startTimer();
      }
    }

    function startTimer() {
      if (isTimerRunning) return;

      // Garante que a tela continue ativa ao dar play
      if (!isWakeLockDesired) {
        requestWakeLock(true);
      }

      const usePrep = document.getElementById('prepCountdownToggle').checked;
      if (elapsedSeconds === 0 && prepSecondsRemaining === 0 && usePrep) {
        prepSecondsRemaining = 10;
      }

      isTimerRunning = true;
      updatePlayPauseButton(true);
      renderClockDisplay();

      timerInterval = setInterval(() => {
        // Fase de contagem regressiva inicial (10 segundos)
        if (prepSecondsRemaining > 0) {
          if (prepSecondsRemaining <= 4 && prepSecondsRemaining > 1) {
            playBeep(660, 150);
          } else if (prepSecondsRemaining === 1) {
            playBeep(1046, 400); // Bipe agudo no GO!
          }
          prepSecondsRemaining--;
          renderClockDisplay();
          return;
        }

        // Avança 1 segundo do treino
        elapsedSeconds++;

        const totalTargetSeconds = configuredMinutes * 60;

        // Regras específicas de áudio e parada por modo
        if (timerMode === 'EMOM') {
          if (elapsedSeconds % 60 === 0 && elapsedSeconds < totalTargetSeconds) {
            playBeep(980, 300); // Bipe de virada de minuto no EMOM
          }
          if (elapsedSeconds >= totalTargetSeconds) {
            finishWorkoutTimer();
            return;
          }
        } else if (timerMode === 'AMRAP') {
          if (totalTargetSeconds - elapsedSeconds <= 3 && totalTargetSeconds - elapsedSeconds > 0) {
            playBeep(660, 150);
          }
          if (elapsedSeconds >= totalTargetSeconds) {
            finishWorkoutTimer();
            return;
          }
        } else if (timerMode === 'FORTIME') {
          if (elapsedSeconds >= totalTargetSeconds) {
            finishWorkoutTimer();
            return;
          }
        } else if (timerMode === 'TABATA') {
          const totalTabata = 8 * 30; // 4 minutos (8 rounds de 20s + 10s)
          const secInRound = elapsedSeconds % 30;
          if (secInRound === 20) {
            playBeep(520, 300); // Início do descanso (10s)
          } else if (secInRound === 0 && elapsedSeconds < totalTabata) {
            playBeep(1046, 300); // Início do estímulo (20s)
          }
          if (elapsedSeconds >= totalTabata) {
            finishWorkoutTimer();
            return;
          }
        }

        renderClockDisplay();
      }, 1000);
    }

    function pauseTimer() {
      isTimerRunning = false;
      if (timerInterval) {
        clearInterval(timerInterval);
        timerInterval = null;
      }
      updatePlayPauseButton(false);
    }

    function resetTimer() {
      pauseTimer();
      elapsedSeconds = 0;
      prepSecondsRemaining = 0;
      roundCount = 0;
      document.getElementById('roundCounterValue').textContent = '0 ROUNDS';
      document.getElementById('configuredMinutesDisplay').textContent = `${configuredMinutes}'`;
      renderClockDisplay();
    }

    function finishWorkoutTimer() {
      pauseTimer();
      playBeep(1046, 600);
      const badge = document.getElementById('timerPhaseBadge');
      badge.textContent = 'TEMPO ESGOTADO / WOD CONCLUÍDO!';
      badge.className = 'px-3 py-1 rounded-full text-xs font-black uppercase tracking-wider bg-neonLime text-black';
      document.getElementById('mainClockDisplay').classList.add('text-neonLime');
      showToast('Treino finalizado! Excelente trabalho!');
    }

    function updatePlayPauseButton(running) {
      const btn = document.getElementById('btnStartPause');
      const icon = document.getElementById('startPauseIcon');
      const text = document.getElementById('startPauseText');

      if (running) {
        btn.className = 'col-span-2 py-4 sm:py-5 rounded-2xl bg-neonOrange hover:bg-orange-500 text-white font-black text-lg sm:text-xl tracking-wide flex items-center justify-center gap-2.5 shadow-lg transition-all active:scale-95';
        icon.className = 'fa-solid fa-pause';
        text.textContent = 'PAUSAR';
      } else {
        btn.className = 'col-span-2 py-4 sm:py-5 rounded-2xl bg-neonLime hover:bg-lime-300 text-black font-black text-lg sm:text-xl tracking-wide flex items-center justify-center gap-2.5 shadow-lg transition-all active:scale-95';
        icon.className = 'fa-solid fa-play';
        text.textContent = elapsedSeconds > 0 ? 'CONTINUAR' : 'INICIAR';
      }
    }

    function formatMMSS(totalSeconds) {
      const safe = Math.max(0, totalSeconds);
      const mins = Math.floor(safe / 60);
      const secs = safe % 60;
      return `${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')}`;
    }

    function renderClockDisplay() {
      const display = document.getElementById('mainClockDisplay');
      const badge = document.getElementById('timerPhaseBadge');
      const subInfo = document.getElementById('clockSubInfo');
      const emomBadge = document.getElementById('emomRoundIndicator');

      // Se estiver na contagem regressiva de 10 segundos antes do treino
      if (prepSecondsRemaining > 0) {
        display.textContent = `00:${String(prepSecondsRemaining).padStart(2, '0')}`;
        display.className = 'tabular-timer text-[5.5rem] sm:text-[8.5rem] leading-none font-bold tracking-tight text-neonOrange my-2 select-none animate-pulse-fast';
        badge.textContent = 'PREPARE-SE (3, 2, 1...)';
        badge.className = 'px-3 py-1 rounded-full text-xs font-black uppercase tracking-wider bg-neonOrange/20 text-neonOrange';
        subInfo.textContent = 'O treino começará automaticamente ao zerar!';
        return;
      }

      display.className = 'tabular-timer text-[5.5rem] sm:text-[8.5rem] leading-none font-bold tracking-tight text-white my-2 select-none';
      const totalTarget = configuredMinutes * 60;

      if (timerMode === 'FORTIME') {
        display.textContent = formatMMSS(elapsedSeconds);
        badge.textContent = isTimerRunning ? 'EM ANDAMENTO • FOR TIME' : 'FOR TIME (CRONÔMETRO)';
        badge.className = isTimerRunning
          ? 'px-3 py-1 rounded-full text-xs font-black uppercase tracking-wider bg-neonLime/20 text-neonLime'
          : 'px-3 py-1 rounded-full text-xs font-black uppercase tracking-wider bg-gray-800 text-gray-300';
        subInfo.textContent = `Time Cap configurado: ${configuredMinutes}:00`;
      } else if (timerMode === 'AMRAP') {
        const remaining = totalTarget - elapsedSeconds;
        display.textContent = formatMMSS(remaining);
        if (remaining <= 10 && remaining > 0) display.classList.add('text-neonOrange');
        badge.textContent = isTimerRunning ? 'EM ANDAMENTO • AMRAP' : 'AMRAP (REGRESSIVO)';
        badge.className = isTimerRunning
          ? 'px-3 py-1 rounded-full text-xs font-black uppercase tracking-wider bg-emerald-500/20 text-emerald-300'
          : 'px-3 py-1 rounded-full text-xs font-black uppercase tracking-wider bg-gray-800 text-gray-300';
        subInfo.textContent = `Tempo decorrido: ${formatMMSS(elapsedSeconds)} / ${configuredMinutes}:00`;
      } else if (timerMode === 'EMOM') {
        const secLeftInMinute = 60 - (elapsedSeconds % 60);
        const currentMin = Math.min(configuredMinutes, Math.floor(elapsedSeconds / 60) + 1);
        display.textContent = formatMMSS(secLeftInMinute === 60 && elapsedSeconds === 0 ? 60 : secLeftInMinute);
        emomBadge.textContent = `MINUTO ${currentMin} / ${configuredMinutes}`;
        badge.textContent = isTimerRunning ? 'EMOM ATIVO' : 'EMOM (A CADA MINUTO)';
        badge.className = isTimerRunning
          ? 'px-3 py-1 rounded-full text-xs font-black uppercase tracking-wider bg-cyan-500/20 text-cyan-300'
          : 'px-3 py-1 rounded-full text-xs font-black uppercase tracking-wider bg-gray-800 text-gray-300';
        subInfo.textContent = `Total decorrido: ${formatMMSS(elapsedSeconds)}`;
      } else if (timerMode === 'TABATA') {
        const currentRound = Math.min(8, Math.floor(elapsedSeconds / 30) + 1);
        const secInRound = elapsedSeconds % 30;
        const isWork = secInRound < 20;
        const secLeft = isWork ? (20 - secInRound) : (30 - secInRound);

        display.textContent = formatMMSS(secLeft);
        display.classList.add(isWork ? 'text-neonLime' : 'text-neonOrange');
        emomBadge.textContent = `ROUND ${currentRound} / 8`;
        badge.textContent = isWork ? 'WORK! (20s MÁXIMO)' : 'REST (10s DESCANSO)';
        badge.className = isWork
          ? 'px-3 py-1 rounded-full text-xs font-black uppercase tracking-wider bg-neonLime text-black'
          : 'px-3 py-1 rounded-full text-xs font-black uppercase tracking-wider bg-neonOrange text-white';
        subInfo.textContent = 'Protocolo Tabata Clássico (8x 20s ON / 10s OFF)';
      }
    }

    // =========================================================================
    // 8. CRIAR, EDITAR E EXCLUIR TREINOS (CRUD + LOCALSTORAGE)
    // =========================================================================
    function renderSecondaryCheckboxes() {
      const container = document.getElementById('secondaryTagsContainer');
      const tagOptions = CATEGORIES.filter(c => c !== 'Todos');
      container.innerHTML = tagOptions.map(cat => `
        <label class="flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-boxBg border border-boxBorder text-xs font-semibold text-gray-300 cursor-pointer hover:border-neonLime/60 select-none">
          <input type="checkbox" name="secondaryTag" value="${cat}" class="accent-neonLime rounded">
          <span>${cat}</span>
        </label>
      `).join('');
    }

    function openCreateModal() {
      document.getElementById('formModalTitle').innerHTML = '<i class="fa-solid fa-plus-circle text-neonLime mr-1.5"></i> Adicionar Novo WOD';
      document.getElementById('editWodId').value = '';
      document.getElementById('wodForm').reset();

      // Pré-seleciona a categoria atual se não for "Todos"
      if (selectedCategory !== 'Todos') {
        document.getElementById('wodMainCategory').value = selectedCategory;
      }

      document.getElementById('createModal').classList.remove('hidden');
    }

    function openEditModal(id) {
      const wod = wods.find(w => w.id === id);
      if (!wod) return;

      document.getElementById('formModalTitle').innerHTML = '<i class="fa-solid fa-pen text-neonLime mr-1.5"></i> Editar WOD';
      document.getElementById('editWodId').value = wod.id;
      document.getElementById('wodTitle').value = wod.title;
      document.getElementById('wodMainCategory').value = wod.mainCategory;
      document.getElementById('wodTimerType').value = wod.timerType || 'FORTIME';
      document.getElementById('wodDuration').value = wod.duration || 20;
      document.getElementById('wodDescription').value = wod.description;
      document.getElementById('wodLoads').value = wod.loads || '';
      document.getElementById('wodNotes').value = wod.notes || '';

      // Marca checkboxes das tags
      document.querySelectorAll('input[name="secondaryTag"]').forEach(cb => {
        cb.checked = wod.tags && wod.tags.includes(cb.value);
      });

      document.getElementById('createModal').classList.remove('hidden');
    }

    function closeCreateModal() {
      document.getElementById('createModal').classList.add('hidden');
    }

    function saveWodForm(event) {
      event.preventDefault();
      const editId = document.getElementById('editWodId').value;
      const title = document.getElementById('wodTitle').value.trim();
      const mainCategory = document.getElementById('wodMainCategory').value;
      const timerType = document.getElementById('wodTimerType').value;
      const duration = parseInt(document.getElementById('wodDuration').value, 10) || 20;
      const description = document.getElementById('wodDescription').value.trim();
      const loads = document.getElementById('wodLoads').value.trim();
      const notes = document.getElementById('wodNotes').value.trim();

      const checkedTags = Array.from(document.querySelectorAll('input[name="secondaryTag"]:checked')).map(cb => cb.value);
      const tagsSet = new Set([mainCategory, ...checkedTags]);

      if (editId) {
        const index = wods.findIndex(w => w.id === editId);
        if (index !== -1) {
          wods[index] = {
            ...wods[index],
            title,
            mainCategory,
            tags: Array.from(tagsSet),
            timerType,
            duration,
            description,
            loads,
            notes
          };
          showToast('Treino atualizado com sucesso!');
        }
      } else {
        const newWod = {
          id: 'custom-' + Date.now(),
          title,
          mainCategory,
          tags: Array.from(tagsSet),
          timerType,
          duration,
          fromPdf: false,
          description,
          loads,
          notes
        };
        wods.unshift(newWod);
        showToast('Novo treino adicionado!');
      }

      saveWodsToStorage();
      closeCreateModal();
      renderCategoryTabs();
      filterWods();
    }

    // Modal de confirmação customizado (Substitui confirm() nativo)
    function confirmDeleteWod(id) {
      const wod = wods.find(w => w.id === id);
      if (!wod) return;

      document.getElementById('confirmTitle').textContent = 'Excluir Treino?';
      document.getElementById('confirmMessage').textContent = `Deseja realmente excluir "${wod.title}"?`;
      const btn = document.getElementById('confirmActionBtn');
      btn.onclick = () => {
        wods = wods.filter(w => w.id !== id);
        saveWodsToStorage();
        renderCategoryTabs();
        filterWods();
        closeConfirmModal();
        showToast('Treino removido.');
      };
      document.getElementById('customConfirmModal').classList.remove('hidden');
    }

    function openResetConfirm() {
      document.getElementById('confirmTitle').textContent = 'Restaurar Treinos Originais?';
      document.getElementById('confirmMessage').textContent = 'Isso irá restaurar todos os 17 WODs do PDF e os treinos padrão de HYROX, Força, EMOM, Ginástica e Cardio.';
      const btn = document.getElementById('confirmActionBtn');
      btn.onclick = () => {
        wods = [...DEFAULT_WODS];
        saveWodsToStorage();
        renderCategoryTabs();
        filterWods();
        closeConfirmModal();
        showToast('Todos os treinos originais foram restaurados!');
      };
      document.getElementById('customConfirmModal').classList.remove('hidden');
    }

    function closeConfirmModal() {
      document.getElementById('customConfirmModal').classList.add('hidden');
    }

    // =========================================================================
    // 9. UTILITÁRIOS (TOAST & ESCAPE HTML)
    // =========================================================================
    let toastTimeout = null;
    function showToast(msg) {
      const toast = document.getElementById('toastNotification');
      document.getElementById('toastMessage').textContent = msg;
      toast.classList.remove('hidden');
      if (toastTimeout) clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        toast.classList.add('hidden');
      }, 3000);
    }

    function escapeHtml(text) {
      if (!text) return '';
      return text
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }
  </script>
</body>
</html>
