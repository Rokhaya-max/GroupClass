<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>GroupSort — Matières & Groupes</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: #F8F9FA;
      color: #202124;
    }
    .fade-in {
      animation: fadeIn 0.2s ease-out forwards;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body class="bg-[#F8F9FA] text-[#202124] min-h-screen flex flex-col">

  <!-- Conteneur de notifications non bloquantes (Toast) -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

  <!-- Modale de confirmation personnalisée -->
  <div id="confirm-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-[#202124]/40 p-4">
    <div class="bg-white rounded-xl shadow-lg max-w-md w-full p-6 fade-in border border-[#DADCE0]">
      <h3 id="confirm-title" class="text-base font-semibold text-[#202124] mb-2">Confirmation</h3>
      <p id="confirm-message" class="text-sm text-[#5F6368] mb-6 leading-relaxed"></p>
      <div class="flex justify-end gap-2.5">
        <button id="confirm-cancel" type="button" class="px-4 py-2 rounded-lg text-sm font-medium text-[#202124] bg-white hover:bg-[#F8F9FA] border border-[#DADCE0] transition">
          Annuler
        </button>
        <button id="confirm-ok" type="button" class="px-4 py-2 rounded-lg text-sm font-medium text-white bg-[#1A73E8] hover:bg-[#1557B0] transition">
          Confirmer
        </button>
      </div>
    </div>
  </div>

  <!-- En-tête principal avec navigation à 3 onglets -->
  <header class="bg-white border-b border-[#DADCE0] sticky top-0 z-30">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-3 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3">
      <div class="flex items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <div class="w-9 h-9 rounded-lg bg-[#E8F0FE] text-[#1A73E8] border border-[#D2E3FC] flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/>
            </svg>
          </div>
          <div>
            <h1 class="text-base sm:text-lg font-semibold text-[#202124] tracking-tight">GroupSort — Matières & Groupes</h1>
            <p class="text-xs text-[#5F6368]">Sondage étudiant, tirage des groupes & liste partagée</p>
          </div>
        </div>

        <button onclick="handleLoadSample()" type="button" class="lg:hidden px-3 py-1.5 rounded-lg text-xs font-medium bg-white text-[#202124] border border-[#DADCE0] hover:bg-[#F8F9FA] transition shrink-0">
          Charger un exemple
        </button>
      </div>

      <div class="flex items-center justify-between lg:justify-end gap-2.5">
        <nav class="flex bg-[#F1F3F4] p-1 rounded-lg w-full lg:w-auto border border-[#DADCE0]/70 overflow-x-auto" role="tablist" aria-label="Navigation principale">
          <button id="tab-survey" onclick="switchTab('survey')" role="tab" aria-selected="true" type="button"
            class="flex-1 lg:flex-initial px-3 py-1.5 rounded-md text-xs sm:text-sm font-medium transition flex items-center justify-center gap-1.5 whitespace-nowrap bg-white text-[#1A73E8] shadow-xs">
            <span>1. Sondage Étudiant</span>
          </button>
          <button id="tab-draw" onclick="switchTab('draw')" role="tab" aria-selected="false" type="button"
            class="flex-1 lg:flex-initial px-3 py-1.5 rounded-md text-xs sm:text-sm font-medium transition flex items-center justify-center gap-1.5 whitespace-nowrap text-[#5F6368] hover:text-[#202124]">
            <span>2. Tirage & Groupes</span>
          </button>
          <button id="tab-list" onclick="switchTab('list')" role="tab" aria-selected="false" type="button"
            class="flex-1 lg:flex-initial px-3 py-1.5 rounded-md text-xs sm:text-sm font-medium transition flex items-center justify-center gap-1.5 whitespace-nowrap text-[#5F6368] hover:text-[#202124]">
            <span>3. Liste & Partage</span>
            <span id="nav-student-count" class="px-2 py-0.5 text-xs font-semibold rounded-full bg-[#E8F0FE] text-[#1A73E8]">0</span>
          </button>
        </nav>

        <button onclick="handleLoadSample()" type="button"
          class="hidden lg:inline-flex items-center gap-1.5 px-3.5 py-2 rounded-lg text-xs font-medium bg-white text-[#202124] border border-[#DADCE0] hover:bg-[#F8F9FA] transition shrink-0">
          Charger un exemple
        </button>
      </div>
    </div>
  </header>

  <!-- Zone de contenu principale -->
  <main class="flex-1 max-w-6xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">

    <!-- =====================================================================
         ONGLET 1 : 1. SONDAGE ÉTUDIANT
         ===================================================================== -->
    <section id="view-survey" class="fade-in max-w-xl mx-auto space-y-4">
      <div class="bg-white rounded-xl px-4 py-3 border border-[#DADCE0] flex items-center justify-between">
        <span class="text-xs sm:text-sm font-medium text-[#5F6368] flex items-center gap-2">
          <span class="w-2 h-2 rounded-full bg-[#1E8E3E]"></span>
          Réponses enregistrées
        </span>
        <span class="px-2.5 py-0.5 rounded-full text-xs font-medium bg-[#F1F3F4] text-[#202124]">
          <span id="survey-count-badge">0</span> étudiant(s)
        </span>
      </div>

      <div class="bg-white rounded-xl border border-[#DADCE0] overflow-hidden">
        <div class="px-6 py-5 border-b border-[#DADCE0] bg-[#F8F9FA]">
          <h2 class="text-lg font-semibold text-[#202124]">Sondage des matières</h2>
          <p class="text-xs sm:text-sm text-[#5F6368] mt-1">
            Renseignez vos informations pour participer au sondage et consulter ensuite la liste partagée.
          </p>
        </div>

        <form id="survey-form" class="p-6 space-y-5">
          <!-- 1. Nom et Prénom -->
          <div>
            <label for="input-nom" class="block text-sm font-medium text-[#202124] mb-1.5">
              Nom et Prénom <span class="text-[#D93025]">*</span>
            </label>
            <input type="text" id="input-nom" required autocomplete="off"
              placeholder="Ex : Traoré Moussa"
              class="w-full px-3.5 py-2.5 rounded-lg border border-[#DADCE0] bg-white text-[#202124] placeholder-[#80868B] focus:ring-2 focus:ring-[#1A73E8]/20 focus:border-[#1A73E8] outline-none transition text-sm" />
          </div>

          <!-- 2. Filière / Classe -->
          <div>
            <span class="block text-sm font-medium text-[#202124] mb-1.5">
              Filière / Classe <span class="text-[#D93025]">*</span>
            </span>
            <div class="grid grid-cols-2 gap-3">
              <label class="cursor-pointer">
                <input type="radio" name="survey-filiere" value="M1 IABD" class="peer sr-only" checked />
                <div class="px-4 py-2.5 rounded-lg border border-[#DADCE0] bg-white peer-checked:border-[#1A73E8] peer-checked:bg-[#E8F0FE]/60 peer-checked:text-[#1A73E8] hover:bg-[#F8F9FA] text-center text-sm font-medium text-[#202124] transition">
                  M1 IABD
                </div>
              </label>
              <label class="cursor-pointer">
                <input type="radio" name="survey-filiere" value="M1 SSI" class="peer sr-only" />
                <div class="px-4 py-2.5 rounded-lg border border-[#DADCE0] bg-white peer-checked:border-[#1A73E8] peer-checked:bg-[#E8F0FE]/60 peer-checked:text-[#1A73E8] hover:bg-[#F8F9FA] text-center text-sm font-medium text-[#202124] transition">
                  M1 SSI
                </div>
              </label>
            </div>
          </div>

          <!-- 3. Profil à l'école -->
          <div>
            <span class="block text-sm font-medium text-[#202124] mb-1.5">
              Profil à l'école <span class="text-[#D93025]">*</span>
            </span>
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
              <label class="cursor-pointer">
                <input type="radio" name="survey-profil" value="Nouveau dans l'école" class="peer sr-only" checked />
                <div class="px-3 py-2.5 rounded-lg border border-[#DADCE0] bg-white peer-checked:border-[#1A73E8] peer-checked:bg-[#E8F0FE]/60 peer-checked:text-[#1A73E8] hover:bg-[#F8F9FA] text-center text-xs sm:text-sm font-medium text-[#202124] transition">
                  Nouveau dans l'école
                </div>
              </label>
              <label class="cursor-pointer">
                <input type="radio" name="survey-profil" value="Vient de l'école — SRT" class="peer sr-only" />
                <div class="px-3 py-2.5 rounded-lg border border-[#DADCE0] bg-white peer-checked:border-[#1A73E8] peer-checked:bg-[#E8F0FE]/60 peer-checked:text-[#1A73E8] hover:bg-[#F8F9FA] text-center text-xs sm:text-sm font-medium text-[#202124] transition">
                  Vient de l'école — SRT
                </div>
              </label>
              <label class="cursor-pointer">
                <input type="radio" name="survey-profil" value="Vient de l'école — GLSI" class="peer sr-only" />
                <div class="px-3 py-2.5 rounded-lg border border-[#DADCE0] bg-white peer-checked:border-[#1A73E8] peer-checked:bg-[#E8F0FE]/60 peer-checked:text-[#1A73E8] hover:bg-[#F8F9FA] text-center text-xs sm:text-sm font-medium text-[#202124] transition">
                  Vient de l'école — GLSI
                </div>
              </label>
            </div>
          </div>

          <!-- 4. Nom de la matière (champ texte libre unique) -->
          <div>
            <label for="input-matiere" class="block text-sm font-medium text-[#202124] mb-1.5">
              Nom de la matière <span class="text-[#D93025]">*</span>
            </label>
            <input type="text" id="input-matiere" required autocomplete="off"
              placeholder="Nom de la matière"
              class="w-full px-3.5 py-2.5 rounded-lg border border-[#DADCE0] bg-white text-[#202124] placeholder-[#80868B] focus:ring-2 focus:ring-[#1A73E8]/20 focus:border-[#1A73E8] outline-none transition text-sm" />
          </div>

          <button type="submit"
            class="w-full py-2.5 px-5 rounded-lg bg-[#1A73E8] hover:bg-[#1557B0] active:scale-[0.99] text-white font-medium text-sm transition flex items-center justify-center gap-2">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
            </svg>
            Enregistrer ma réponse
          </button>
        </form>

        <!-- Écran de confirmation après soumission -->
        <div id="survey-success" class="hidden p-7 text-center space-y-4 fade-in">
          <div class="w-12 h-12 rounded-full bg-[#E6F4EA] text-[#1E8E3E] flex items-center justify-center mx-auto">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 13l4 4L19 7"/>
            </svg>
          </div>
          <h3 class="text-base font-semibold text-[#202124]">Réponse enregistrée</h3>
          <p id="survey-success-text" class="text-sm text-[#5F6368] leading-relaxed max-w-md mx-auto"></p>
          <div class="pt-2 flex flex-col sm:flex-row items-center justify-center gap-2.5">
            <button onclick="resetSurveyForm()" type="button" class="w-full sm:w-auto px-4 py-2 rounded-lg bg-[#1A73E8] hover:bg-[#1557B0] text-white text-sm font-medium transition">
              Nouvelle réponse
            </button>
            <button onclick="switchTab('list')" type="button" class="w-full sm:w-auto px-4 py-2 rounded-lg bg-white hover:bg-[#F8F9FA] text-[#202124] border border-[#DADCE0] text-sm font-medium transition">
              3. Liste & Partage →
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         ONGLET 2 : 2. TIRAGE & GROUPES (ESPACE ORGANISATEUR)
         ===================================================================== -->
    <section id="view-draw" class="hidden fade-in space-y-6">

      <!-- Contrôle du tirage au sort par l'organisateur -->
      <div class="bg-white rounded-xl p-5 sm:p-6 border border-[#DADCE0] space-y-5">
        <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-4">
          <div>
            <span class="inline-block px-2.5 py-0.5 rounded-full text-xs font-medium bg-[#F1F3F4] text-[#5F6368] mb-1.5">
              Espace organisateur
            </span>
            <h2 class="text-lg font-semibold text-[#202124]">Formation des groupes par filière et matière</h2>
            <p class="text-xs sm:text-sm text-[#5F6368] mt-0.5">
              Lancez le tirage au sort manuellement après collecte des réponses.
            </p>
          </div>

          <div class="flex flex-wrap items-center gap-3 bg-[#F8F9FA] px-3.5 py-2.5 rounded-lg border border-[#DADCE0] self-start md:self-auto">
            <label for="group-size" class="text-xs font-medium text-[#5F6368]">
              Taille du groupe :
            </label>
            <select id="group-size" class="px-2.5 py-1 rounded-md border border-[#DADCE0] bg-white font-medium text-[#202124] text-sm focus:ring-2 focus:ring-[#1A73E8]/20 focus:border-[#1A73E8] outline-none">
              <option value="2">2 étudiants</option>
              <option value="3">3 étudiants</option>
              <option value="4" selected>4 étudiants</option>
              <option value="5">5 étudiants</option>
              <option value="6">6 étudiants</option>
            </select>
          </div>
        </div>

        <!-- Option de répartition -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <label class="cursor-pointer">
            <input type="radio" name="draw-strategy" value="balance" class="peer sr-only" checked />
            <div class="p-3.5 rounded-lg border border-[#DADCE0] bg-white peer-checked:border-[#1A73E8] peer-checked:bg-[#E8F0FE]/50 hover:bg-[#F8F9FA] transition">
              <p class="text-sm font-medium text-[#202124]">Équilibrer les profils (Nouveau / SRT / GLSI)</p>
              <p class="text-xs text-[#5F6368] mt-0.5">Répartit les profils de manière équilibrée au sein de chaque matière et groupe.</p>
            </div>
          </label>
          <label class="cursor-pointer">
            <input type="radio" name="draw-strategy" value="free" class="peer sr-only" />
            <div class="p-3.5 rounded-lg border border-[#DADCE0] bg-white peer-checked:border-[#1A73E8] peer-checked:bg-[#E8F0FE]/50 hover:bg-[#F8F9FA] transition">
              <p class="text-sm font-medium text-[#202124]">Regrouper librement avec tirage au sort</p>
              <p class="text-xs text-[#5F6368] mt-0.5">Regroupe par filière/matière et complète les places au hasard.</p>
            </div>
          </label>
        </div>

        <div class="flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-3 pt-4 border-t border-[#DADCE0]">
          <div class="text-xs text-[#5F6368]">
            <strong id="draw-total-students" class="text-[#202124] font-semibold">0</strong> étudiant(s) inscrit(s).
          </div>

          <div class="flex flex-wrap items-center gap-2.5">
            <button id="btn-launch-draw" onclick="startDrawWithAnimation()" type="button"
              class="flex-1 sm:flex-initial px-5 py-2.5 rounded-lg bg-[#1A73E8] hover:bg-[#1557B0] active:scale-[0.99] text-white font-medium text-sm transition flex items-center justify-center gap-2">
              <span>🎲</span>
              <span>Lancer le tirage au sort</span>
            </button>

            <button onclick="openQuickAddModal()" type="button"
              class="px-4 py-2.5 rounded-lg bg-white hover:bg-[#F8F9FA] text-[#202124] border border-[#DADCE0] font-medium text-xs sm:text-sm transition">
              + Ajouter un étudiant
            </button>

            <button onclick="handleResetAll()" type="button"
              class="px-3.5 py-2.5 rounded-lg text-[#D93025] hover:bg-[#FCE8E6]/60 font-medium text-xs sm:text-sm transition">
              Réinitialiser
            </button>
          </div>
        </div>
      </div>

      <!-- Animation de brassage -->
      <div id="shuffle-animation" class="hidden bg-white rounded-xl p-7 border border-[#DADCE0] text-center space-y-3 fade-in">
        <div class="text-2xl animate-bounce">🎲</div>
        <h3 class="text-base font-semibold text-[#202124]">Tirage au sort en cours...</h3>
        <p id="shuffle-ticker" class="font-mono text-xs sm:text-sm text-[#1A73E8] bg-[#F8F9FA] border border-[#DADCE0] inline-block px-4 py-2 rounded-lg">
          Brassage des étudiants et répartition des groupes...
        </p>
      </div>

      <!-- Groupes formés -->
      <div id="groups-output" class="hidden space-y-5 fade-in">
        <div class="bg-white rounded-xl p-4 sm:p-5 border border-[#DADCE0] flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
          <div>
            <div class="flex flex-wrap items-center gap-2">
              <h3 class="text-base sm:text-lg font-semibold text-[#202124]">Groupes formés</h3>
              <span id="groups-count-pill" class="px-2.5 py-0.5 rounded-full text-xs font-medium bg-[#E8F0FE] text-[#1A73E8]"></span>
            </div>
            <p id="groups-meta-text" class="text-xs text-[#5F6368] mt-1"></p>
          </div>

          <div class="flex flex-wrap items-center gap-2.5 self-start sm:self-auto">
            <button onclick="exportGroupsExcel()" type="button"
              class="px-4 py-2 rounded-lg bg-[#1A73E8] hover:bg-[#1557B0] text-white text-xs sm:text-sm font-medium transition flex items-center justify-center gap-2">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/>
              </svg>
              Exporter Excel (.xls)
            </button>
            <button onclick="exportGroupsCSV()" type="button"
              class="px-4 py-2 rounded-lg bg-white hover:bg-[#F8F9FA] text-[#202124] border border-[#DADCE0] text-xs sm:text-sm font-medium transition flex items-center justify-center gap-2">
              <span>Exporter CSV</span>
            </button>
          </div>
        </div>

        <div id="groups-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
      </div>

      <!-- Tableau récapitulatif des participants inscrits -->
      <div class="bg-white rounded-xl border border-[#DADCE0] overflow-hidden">
        <div class="px-5 py-4 border-b border-[#DADCE0] flex items-center justify-between">
          <h3 class="text-base font-semibold text-[#202124]">Participants inscrits</h3>
          <span id="table-count-label" class="text-xs font-medium text-[#5F6368]">0 inscrit</span>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-[#F8F9FA] border-b border-[#DADCE0] text-xs font-medium text-[#5F6368]">
                <th class="py-3 px-4">Nom et Prénom</th>
                <th class="py-3 px-4">Filière</th>
                <th class="py-3 px-4">Profil à l'école</th>
                <th class="py-3 px-4">Nom de la matière</th>
                <th class="py-3 px-4 text-right">Action</th>
              </tr>
            </thead>
            <tbody id="participants-tbody" class="divide-y divide-[#DADCE0]/70 text-sm"></tbody>
          </table>
        </div>

        <div id="empty-participants" class="hidden py-10 px-4 text-center">
          <p class="text-sm font-medium text-[#202124]">Aucun étudiant inscrit pour le moment.</p>
          <p class="text-xs text-[#5F6368] mt-1 mb-4">Ajoutez des réponses dans l'onglet 1 ou chargez un exemple.</p>
          <button onclick="handleLoadSample()" type="button" class="px-4 py-2 rounded-lg bg-white hover:bg-[#F8F9FA] text-[#1A73E8] border border-[#DADCE0] text-xs font-medium transition">
            Charger un exemple
          </button>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         ONGLET 3 : 3. LISTE & PARTAGE (VUE OUVERTE À TOUS APRÈS LE SONDAGE)
         ===================================================================== -->
    <section id="view-list" class="hidden fade-in space-y-6">

      <!-- Barre d'actions de partage et d'export Excel -->
      <div class="bg-white rounded-xl p-5 sm:p-6 border border-[#DADCE0] space-y-4">
        <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
          <div>
            <span class="inline-block px-2.5 py-0.5 rounded-full text-xs font-medium bg-[#E6F4EA] text-[#1E8E3E] mb-1.5">
              Accès partagé à tous
            </span>
            <h2 class="text-lg font-semibold text-[#202124]">Liste complète des élèves & Partage</h2>
            <p class="text-xs sm:text-sm text-[#5F6368] mt-0.5">
              Consultez tous les élèves inscrits, copiez un résumé de partage ou téléchargez le fichier Excel (.xls).
            </p>
          </div>

          <div class="flex flex-wrap items-center gap-2.5">
            <button onclick="copyShareSummary()" type="button"
              class="px-3.5 py-2 rounded-lg bg-white hover:bg-[#F8F9FA] text-[#202124] border border-[#DADCE0] text-xs sm:text-sm font-medium transition flex items-center gap-2">
              <svg class="w-4 h-4 text-[#5F6368]" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"/>
              </svg>
              <span>Copier le lien / résumé</span>
            </button>

            <button onclick="exportAllStudentsExcel()" type="button"
              class="px-4 py-2 rounded-lg bg-[#1A73E8] hover:bg-[#1557B0] text-white text-xs sm:text-sm font-medium transition flex items-center gap-2">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/>
              </svg>
              <span>Télécharger la liste complète (Excel .xls)</span>
            </button>

            <button id="btn-export-groups-excel-tab3" onclick="exportGroupsExcel()" type="button"
              class="px-3.5 py-2 rounded-lg bg-white hover:bg-[#F8F9FA] text-[#1A73E8] border border-[#DADCE0] text-xs sm:text-sm font-medium transition flex items-center gap-2 disabled:opacity-40 disabled:pointer-events-none">
              <span>Exporter les groupes (Excel .xls)</span>
            </button>
          </div>
        </div>

        <!-- Statistiques rapides -->
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
          <div class="p-3.5 rounded-lg bg-[#F8F9FA] border border-[#DADCE0]">
            <p class="text-xs text-[#5F6368]">Total inscrits</p>
            <p id="stat-total-all" class="text-xl font-semibold text-[#202124] mt-0.5">0</p>
          </div>
          <div class="p-3.5 rounded-lg bg-[#F8F9FA] border border-[#DADCE0]">
            <p class="text-xs text-[#5F6368]">M1 IABD</p>
            <p id="stat-iabd-all" class="text-xl font-semibold text-[#202124] mt-0.5">0</p>
          </div>
          <div class="p-3.5 rounded-lg bg-[#F8F9FA] border border-[#DADCE0]">
            <p class="text-xs text-[#5F6368]">M1 SSI</p>
            <p id="stat-ssi-all" class="text-xl font-semibold text-[#202124] mt-0.5">0</p>
          </div>
          <div class="p-3.5 rounded-lg bg-[#F8F9FA] border border-[#DADCE0]">
            <p class="text-xs text-[#5F6368]">Groupes formés</p>
            <p id="stat-groups-all" class="text-xl font-semibold text-[#1A73E8] mt-0.5">0</p>
          </div>
        </div>
      </div>

      <!-- Liste complète de tous les élèves avec recherche et filtre par filière -->
      <div class="bg-white rounded-xl border border-[#DADCE0] overflow-hidden">
        <div class="px-5 py-4 border-b border-[#DADCE0] flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
          <div class="flex flex-wrap items-center gap-2">
            <h3 class="text-base font-semibold text-[#202124] mr-1">Tous les élèves inscrits</h3>
            <div class="inline-flex bg-[#F1F3F4] p-1 rounded-lg text-xs font-medium border border-[#DADCE0]/60">
              <button onclick="setPublicFilter('ALL')" id="pub-filter-ALL" type="button"
                class="px-3 py-1 rounded-md bg-white text-[#1A73E8] shadow-xs transition">
                Tous
              </button>
              <button onclick="setPublicFilter('M1 IABD')" id="pub-filter-M1-IABD" type="button"
                class="px-3 py-1 rounded-md text-[#5F6368] hover:text-[#202124] transition">
                M1 IABD
              </button>
              <button onclick="setPublicFilter('M1 SSI')" id="pub-filter-M1-SSI" type="button"
                class="px-3 py-1 rounded-md text-[#5F6368] hover:text-[#202124] transition">
                M1 SSI
              </button>
            </div>
          </div>

          <div class="relative w-full sm:w-64">
            <input type="text" id="public-search-input" oninput="renderPublicStudentsTable()"
              placeholder="Rechercher un élève ou matière..."
              class="w-full pl-9 pr-3 py-2 rounded-lg border border-[#DADCE0] bg-white text-xs sm:text-sm text-[#202124] placeholder-[#80868B] focus:ring-2 focus:ring-[#1A73E8]/20 focus:border-[#1A73E8] outline-none" />
            <svg class="w-4 h-4 text-[#80868B] absolute left-3 top-2.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/>
            </svg>
          </div>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-[#F8F9FA] border-b border-[#DADCE0] text-xs font-medium text-[#5F6368]">
                <th class="py-3 px-4">#</th>
                <th class="py-3 px-4">Nom et Prénom</th>
                <th class="py-3 px-4">Filière</th>
                <th class="py-3 px-4">Profil à l'école</th>
                <th class="py-3 px-4">Nom de la matière</th>
                <th class="py-3 px-4">Groupe attribué</th>
              </tr>
            </thead>
            <tbody id="public-students-tbody" class="divide-y divide-[#DADCE0]/70 text-sm"></tbody>
          </table>
        </div>

        <div id="empty-public-students" class="hidden py-10 px-4 text-center">
          <p class="text-sm font-medium text-[#202124]">Aucun élève ne correspond à ce filtre.</p>
          <p class="text-xs text-[#5F6368] mt-1 mb-4">Remplissez le sondage dans l'onglet 1 ou chargez un exemple.</p>
          <button onclick="handleLoadSample()" type="button" class="px-4 py-2 rounded-lg bg-white hover:bg-[#F8F9FA] text-[#1A73E8] border border-[#DADCE0] text-xs font-medium transition">
            Charger un exemple
          </button>
        </div>
      </div>

      <!-- Aperçu des groupes formés dans la vue partagée -->
      <div id="public-groups-preview" class="hidden space-y-4">
        <div class="flex items-center justify-between">
          <h3 class="text-base font-semibold text-[#202124]">Groupes actuellement formés</h3>
          <span id="public-groups-badge" class="px-2.5 py-0.5 rounded-full text-xs font-medium bg-[#E8F0FE] text-[#1A73E8]"></span>
        </div>
        <div id="public-groups-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
      </div>
    </section>

  </main>

  <!-- Modale d'ajout rapide d'un étudiant -->
  <div id="quick-add-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-[#202124]/40 p-4">
    <div class="bg-white rounded-xl shadow-lg max-w-md w-full p-6 fade-in border border-[#DADCE0]">
      <div class="flex items-center justify-between mb-4">
        <h3 class="text-base font-semibold text-[#202124]">Ajouter un étudiant</h3>
        <button onclick="closeQuickAddModal()" type="button" class="p-1.5 rounded-lg text-[#5F6368] hover:text-[#202124] hover:bg-[#F1F3F4] transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
          </svg>
        </button>
      </div>
      <form id="quick-add-form" class="space-y-4">
        <div>
          <label for="quick-nom" class="block text-xs font-medium text-[#5F6368] mb-1">Nom et Prénom *</label>
          <input type="text" id="quick-nom" required autocomplete="off" placeholder="Ex : Koné Aïcha"
            class="w-full px-3.5 py-2 rounded-lg border border-[#DADCE0] text-sm text-[#202124] focus:ring-2 focus:ring-[#1A73E8]/20 focus:border-[#1A73E8] outline-none" />
        </div>
        <div>
          <label for="quick-filiere" class="block text-xs font-medium text-[#5F6368] mb-1">Filière / Classe *</label>
          <select id="quick-filiere"
            class="w-full px-3.5 py-2 rounded-lg border border-[#DADCE0] bg-white text-sm font-medium text-[#202124] focus:ring-2 focus:ring-[#1A73E8]/20 outline-none">
            <option value="M1 IABD">M1 IABD</option>
            <option value="M1 SSI">M1 SSI</option>
          </select>
        </div>
        <div>
          <label for="quick-profil" class="block text-xs font-medium text-[#5F6368] mb-1">Profil à l'école *</label>
          <select id="quick-profil"
            class="w-full px-3.5 py-2 rounded-lg border border-[#DADCE0] bg-white text-sm font-medium text-[#202124] focus:ring-2 focus:ring-[#1A73E8]/20 outline-none">
            <option value="Nouveau dans l'école">Nouveau dans l'école</option>
            <option value="Vient de l'école — SRT">Vient de l'école — SRT</option>
            <option value="Vient de l'école — GLSI">Vient de l'école — GLSI</option>
          </select>
        </div>
        <div>
          <label for="quick-matiere" class="block text-xs font-medium text-[#5F6368] mb-1">Nom de la matière *</label>
          <input type="text" id="quick-matiere" required autocomplete="off" placeholder="Nom de la matière"
            class="w-full px-3.5 py-2 rounded-lg border border-[#DADCE0] text-sm text-[#202124] focus:ring-2 focus:ring-[#1A73E8]/20 focus:border-[#1A73E8] outline-none" />
        </div>
        <div class="flex justify-end gap-2.5 pt-2">
          <button onclick="closeQuickAddModal()" type="button" class="px-4 py-2 rounded-lg text-xs font-medium text-[#202124] bg-white hover:bg-[#F8F9FA] border border-[#DADCE0] transition">
            Annuler
          </button>
          <button type="submit" class="px-4 py-2 rounded-lg text-xs font-medium text-white bg-[#1A73E8] hover:bg-[#1557B0] transition">
            Ajouter
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- Pied de page -->
  <footer class="bg-white border-t border-[#DADCE0] py-4 mt-8">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-[#5F6368]">
      <span>GroupSort — Matières & Groupes</span>
      <span>Sauvegarde automatique dans le navigateur • Export Excel (.xls) & CSV</span>
    </div>
  </footer>

  <script>
    const STORAGE_STUDENTS = 'groupsort_subjects_students_v5';
    const STORAGE_GROUPS = 'groupsort_subjects_groups_v5';

    const PROFILES = {
      NEW: "Nouveau dans l'école",
      SRT: "Vient de l'école — SRT",
      GLSI: "Vient de l'école — GLSI"
    };

    let students = [];
    let formedGroups = null;
    let isShuffling = false;
    let publicClassFilter = 'ALL';

    window.addEventListener('DOMContentLoaded', () => {
      loadState();
      refreshUI();
    });

    function getSelectedSurveyFiliere() {
      return document.querySelector('input[name="survey-filiere"]:checked')?.value || 'M1 IABD';
    }

    function getSelectedSurveyProfil() {
      return document.querySelector('input[name="survey-profil"]:checked')?.value || PROFILES.NEW;
    }

    function getSelectedDrawStrategy() {
      return document.querySelector('input[name="draw-strategy"]:checked')?.value || 'balance';
    }

    function getProfileBadge(profil) {
      const label = profil || PROFILES.NEW;
      if (label.includes('SRT')) {
        return `<span class="px-2 py-0.5 rounded text-[11px] font-medium bg-[#FEF7E0] text-[#B06000]">${escapeHtml(label)}</span>`;
      }
      if (label.includes('GLSI')) {
        return `<span class="px-2 py-0.5 rounded text-[11px] font-medium bg-[#E6F4EA] text-[#1E8E3E]">${escapeHtml(label)}</span>`;
      }
      return `<span class="px-2 py-0.5 rounded text-[11px] font-medium bg-[#F1F3F4] text-[#5F6368]">${escapeHtml(label)}</span>`;
    }

    // 12 étudiants réalistes répartis entre M1 IABD et M1 SSI, les 3 profils et les matières S1 2026-2027
    function getSampleStudents() {
      const items = [
        { nom: "Diallo Amadou", filiere: "M1 SSI", profil: PROFILES.NEW, matiere: "Introduction à la sécurité des SI" },
        { nom: "Sow Fatou", filiere: "M1 SSI", profil: PROFILES.SRT, matiere: "Réseaux avancés" },
        { nom: "Ndiaye Cheikh", filiere: "M1 SSI", profil: PROFILES.GLSI, matiere: "Cryptographie et cryptanalyse" },
        { nom: "Ba Mariama", filiere: "M1 SSI", profil: PROFILES.NEW, matiere: "Bases de données avancées (SGBD avancé)" },
        { nom: "Gueye Aissatou", filiere: "M1 IABD", profil: PROFILES.GLSI, matiere: "Introduction au big data" },
        { nom: "Fall Ousmane", filiere: "M1 IABD", profil: PROFILES.SRT, matiere: "Introduction au big data" },
        { nom: "Sy Ibrahima", filiere: "M1 IABD", profil: PROFILES.NEW, matiere: "Bases de données avancées (SGBD avancé)" },
        { nom: "Kane Abdoulaye", filiere: "M1 IABD", profil: PROFILES.GLSI, matiere: "Algorithmique et programmation avancées" },
        { nom: "Cisse Khadija", filiere: "M1 SSI", profil: PROFILES.GLSI, matiere: "Algorithmique et programmation avancées" },
        { nom: "Faye Ndeye", filiere: "M1 IABD", profil: PROFILES.SRT, matiere: "Réseaux avancés" },
        { nom: "Thiam Omar", filiere: "M1 SSI", profil: PROFILES.SRT, matiere: "Cryptographie et cryptanalyse" },
        { nom: "Sarr Mamadou", filiere: "M1 IABD", profil: PROFILES.NEW, matiere: "Introduction à la sécurité des SI" }
      ];
      return items.map((item, index) => ({
        id: 'sample_' + Date.now() + '_' + index,
        ...item
      }));
    }

    function handleLoadSample() {
      const applySample = () => {
        students = getSampleStudents();
        formedGroups = null;
        saveState();
        refreshUI();
        switchTab('list');
        showToast("Exemple de 12 étudiants chargé (M1 IABD & M1 SSI).", "success");
      };

      if (students.length > 0) {
        openConfirmModal(
          "Charger un exemple ?",
          "La liste actuelle sera remplacée par 12 étudiants d'exemple (M1 IABD et M1 SSI, profils variés).",
          applySample
        );
      } else {
        applySample();
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_STUDENTS, JSON.stringify(students));
        if (formedGroups) {
          localStorage.setItem(STORAGE_GROUPS, JSON.stringify(formedGroups));
        } else {
          localStorage.removeItem(STORAGE_GROUPS);
        }
      } catch (err) {
        console.error("Erreur localStorage:", err);
      }
    }

    function loadState() {
      try {
        const rawStudents = localStorage.getItem(STORAGE_STUDENTS);
        if (rawStudents) students = JSON.parse(rawStudents);
        const rawGroups = localStorage.getItem(STORAGE_GROUPS);
        if (rawGroups) formedGroups = JSON.parse(rawGroups);
      } catch (err) {
        console.error("Erreur lecture localStorage:", err);
      }
    }

    function switchTab(tab) {
      const views = {
        survey: document.getElementById('view-survey'),
        draw: document.getElementById('view-draw'),
        list: document.getElementById('view-list')
      };
      const tabs = {
        survey: document.getElementById('tab-survey'),
        draw: document.getElementById('tab-draw'),
        list: document.getElementById('tab-list')
      };

      Object.keys(views).forEach(key => {
        const isActive = key === tab;
        views[key].classList.toggle('hidden', !isActive);
        tabs[key].setAttribute('aria-selected', String(isActive));
        tabs[key].className = isActive
          ? "flex-1 lg:flex-initial px-3 py-1.5 rounded-md text-xs sm:text-sm font-medium transition flex items-center justify-center gap-1.5 whitespace-nowrap bg-white text-[#1A73E8] shadow-xs"
          : "flex-1 lg:flex-initial px-3 py-1.5 rounded-md text-xs sm:text-sm font-medium transition flex items-center justify-center gap-1.5 whitespace-nowrap text-[#5F6368] hover:text-[#202124]";
      });

      refreshUI();
    }

    document.getElementById('survey-form').addEventListener('submit', (e) => {
      e.preventDefault();

      const nom = document.getElementById('input-nom').value.trim();
      const filiere = getSelectedSurveyFiliere();
      const profil = getSelectedSurveyProfil();
      const matiere = document.getElementById('input-matiere').value.trim();

      if (!nom || !filiere || !profil || !matiere) {
        showToast("Veuillez remplir tous les champs obligatoires.", "error");
        return;
      }

      addOrUpdateStudent({ nom, filiere, profil, matiere });

      document.getElementById('survey-form').classList.add('hidden');
      const successBox = document.getElementById('survey-success');
      document.getElementById('survey-success-text').innerHTML = `
        <strong class="text-[#202124]">${escapeHtml(nom)}</strong> (${escapeHtml(filiere)})<br/>
        Profil : <span class="font-medium text-[#202124]">${escapeHtml(profil)}</span><br/>
        Matière : <span class="font-medium text-[#1A73E8]">${escapeHtml(matiere)}</span>
      `;
      successBox.classList.remove('hidden');
      showToast("Réponse enregistrée.", "success");
    });

    function resetSurveyForm() {
      document.getElementById('survey-form').reset();
      document.getElementById('survey-form').classList.remove('hidden');
      document.getElementById('survey-success').classList.add('hidden');
    }

    function addOrUpdateStudent({ nom, filiere, profil, matiere }) {
      const existingIdx = students.findIndex(s => normalizeText(s.nom) === normalizeText(nom));
      if (existingIdx !== -1) {
        students[existingIdx] = {
          ...students[existingIdx],
          nom,
          filiere: filiere || students[existingIdx].filiere || 'M1 IABD',
          profil: profil || students[existingIdx].profil || PROFILES.NEW,
          matiere
        };
      } else {
        students.push({
          id: 'std_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
          nom,
          filiere: filiere || 'M1 IABD',
          profil: profil || PROFILES.NEW,
          matiere
        });
      }
      saveState();
      refreshUI();
    }

    function deleteStudent(id) {
      const target = students.find(s => s.id === id);
      if (!target) return;
      students = students.filter(s => s.id !== id);
      saveState();
      refreshUI();
      showToast(`${target.nom} retiré(e).`, "info");
    }

    function handleResetAll() {
      if (students.length === 0 && !formedGroups) return;
      openConfirmModal(
        "Tout réinitialiser ?",
        "Toutes les réponses des étudiants et les groupes formés seront supprimés.",
        () => {
          students = [];
          formedGroups = null;
          saveState();
          refreshUI();
          showToast("Données réinitialisées.", "info");
        }
      );
    }

    function openQuickAddModal() {
      document.getElementById('quick-add-form').reset();
      document.getElementById('quick-filiere').value = getSelectedSurveyFiliere();
      document.getElementById('quick-profil').value = getSelectedSurveyProfil();
      const modal = document.getElementById('quick-add-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeQuickAddModal() {
      const modal = document.getElementById('quick-add-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    document.getElementById('quick-add-form').addEventListener('submit', (e) => {
      e.preventDefault();
      const nom = document.getElementById('quick-nom').value.trim();
      const filiere = document.getElementById('quick-filiere').value || 'M1 IABD';
      const profil = document.getElementById('quick-profil').value || PROFILES.NEW;
      const matiere = document.getElementById('quick-matiere').value.trim();
      if (!nom || !matiere) return;

      addOrUpdateStudent({ nom, filiere, profil, matiere });
      closeQuickAddModal();
      showToast(`${nom} ajouté(e).`, "success");
    });

    function startDrawWithAnimation() {
      if (isShuffling) return;
      if (students.length === 0) {
        showToast("Ajoutez au moins un étudiant avant de lancer le tirage.", "error");
        return;
      }

      isShuffling = true;
      const btn = document.getElementById('btn-launch-draw');
      const animBox = document.getElementById('shuffle-animation');
      const outputBox = document.getElementById('groups-output');
      const ticker = document.getElementById('shuffle-ticker');

      btn.disabled = true;
      outputBox.classList.add('hidden');
      animBox.classList.remove('hidden');

      let step = 0;
      const timer = setInterval(() => {
        const s = students[Math.floor(Math.random() * students.length)];
        ticker.textContent = `🎲 ${s.nom} [${s.filiere || 'M1 IABD'}] • ${s.matiere}`;
        step++;
        if (step >= 12) {
          clearInterval(timer);
          animBox.classList.add('hidden');
          btn.disabled = false;
          isShuffling = false;
          computeGroupsBySubjects();
        }
      }, 75);
    }

    function normalizeText(str) {
      return (str || "")
        .toString()
        .trim()
        .toLowerCase()
        .normalize("NFD")
        .replace(/[\u0300-\u036f]/g, "");
    }

    function shuffleArray(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function computeGroupsBySubjects() {
      const groupSize = parseInt(document.getElementById('group-size').value, 10) || 4;
      const strategy = getSelectedDrawStrategy();
      const balanceProfiles = strategy === 'balance';
      const totalStudents = students.length;
      const numGroups = Math.max(1, Math.ceil(totalStudents / groupSize));

      const buckets = Array.from({ length: numGroups }, () => []);

      const byFiliereAndSubject = new Map();
      shuffleArray(students).forEach(st => {
        const fKey = normalizeText(st.filiere || 'm1');
        const sKey = normalizeText(st.matiere || 'autre');
        const comboKey = `${fKey}__${sKey}`;
        if (!byFiliereAndSubject.has(comboKey)) byFiliereAndSubject.set(comboKey, []);
        byFiliereAndSubject.get(comboKey).push(st);
      });

      const orderedBuckets = shuffleArray(Array.from(byFiliereAndSubject.values())).map(list => {
        if (!balanceProfiles) return shuffleArray(list);

        const byProfile = new Map();
        shuffleArray(list).forEach(item => {
          const pKey = item.profil || PROFILES.NEW;
          if (!byProfile.has(pKey)) byProfile.set(pKey, []);
          byProfile.get(pKey).push(item);
        });

        const profileQueues = shuffleArray(Array.from(byProfile.values()));
        const interleaved = [];
        let added = true;
        let idx = 0;
        while (added) {
          added = false;
          for (const q of profileQueues) {
            if (idx < q.length) {
              interleaved.push(q[idx]);
              added = true;
            }
          }
          idx++;
        }
        return interleaved;
      });

      const orderedPool = orderedBuckets.flat();
      orderedPool.forEach((student, idx) => {
        buckets[idx % numGroups].push(student);
      });

      const groups = buckets.map((members, index) => {
        const subjectCounts = {};
        const filiereCounts = {};
        members.forEach(m => {
          const sub = m.matiere.trim();
          const fil = (m.filiere || 'M1 IABD').trim();
          subjectCounts[sub] = (subjectCounts[sub] || 0) + 1;
          filiereCounts[fil] = (filiereCounts[fil] || 0) + 1;
        });

        const dominantTarget = Object.entries(subjectCounts).sort((a, b) => b[1] - a[1])[0]?.[0] || "Matière variée";
        const dominantFiliere = Object.entries(filiereCounts).sort((a, b) => b[1] - a[1])[0]?.[0] || "M1";

        const annotatedMembers = members.map(m => {
          const sameSubjectCount = members.filter(x => normalizeText(x.matiere) === normalizeText(m.matiere)).length;
          const mode = sameSubjectCount > 1 ? "Même matière" : "Hasard";
          return {
            ...m,
            filiere: m.filiere || 'M1 IABD',
            profil: m.profil || PROFILES.NEW,
            mode
          };
        });

        return {
          number: index + 1,
          dominantTarget,
          dominantFiliere,
          members: annotatedMembers
        };
      });

      formedGroups = {
        groupSize,
        balanceProfiles,
        generatedAt: new Date().toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' }),
        groups
      };

      saveState();
      renderGroups();
      renderPublicStudentsTable();
      updateStats();
      showToast(`${groups.length} groupe(s) formé(s).`, "success");
    }

    function getAssignedGroupMap() {
      const map = new Map();
      if (!formedGroups || !formedGroups.groups) return map;
      formedGroups.groups.forEach(g => {
        g.members.forEach(m => {
          map.set(normalizeText(m.nom), `Groupe ${g.number}`);
        });
      });
      return map;
    }

    function buildGroupCardsHTML(groups) {
      return groups.map(g => {
        const membersHtml = g.members.map(m => {
          const badgeStyle = m.mode === "Même matière"
            ? "bg-[#E6F4EA] text-[#1E8E3E]"
            : "bg-[#F1F3F4] text-[#5F6368]";

          return `
            <li class="py-3 px-4 space-y-2 hover:bg-[#F8F9FA] transition">
              <div class="flex items-center justify-between gap-2">
                <div class="flex flex-wrap items-center gap-1.5 min-w-0">
                  <span class="font-medium text-sm text-[#202124] truncate">${escapeHtml(m.nom)}</span>
                  <span class="px-2 py-0.5 rounded text-[11px] font-medium bg-[#F1F3F4] text-[#5F6368]">${escapeHtml(m.filiere)}</span>
                </div>
                <span class="px-2 py-0.5 rounded text-[11px] font-medium ${badgeStyle} shrink-0">${escapeHtml(m.mode)}</span>
              </div>
              <div class="flex flex-wrap items-center gap-1.5 text-xs">
                ${getProfileBadge(m.profil)}
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-md bg-[#E8F0FE] text-[#1A73E8] font-medium">
                  ${escapeHtml(m.matiere)}
                </span>
              </div>
            </li>
          `;
        }).join('');

        return `
          <div class="bg-white rounded-xl border border-[#DADCE0] overflow-hidden flex flex-col">
            <div class="px-4 py-3 bg-[#F8F9FA] border-b border-[#DADCE0] flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <h4 class="font-semibold text-sm text-[#202124] shrink-0">Groupe ${g.number}</h4>
                <span class="px-2 py-0.5 rounded text-[11px] font-medium bg-[#F1F3F4] text-[#5F6368] shrink-0">${escapeHtml(g.dominantFiliere)}</span>
              </div>
              <span class="px-2.5 py-0.5 rounded-full text-xs font-medium bg-[#E8F0FE] text-[#1A73E8] truncate max-w-[165px]" title="${escapeHtml(g.dominantTarget)}">
                ${escapeHtml(g.dominantTarget)}
              </span>
            </div>
            <ul class="divide-y divide-[#DADCE0]/70 flex-1">
              ${membersHtml}
            </ul>
            <div class="px-4 py-2 bg-[#F8F9FA] border-t border-[#DADCE0] text-xs text-[#5F6368] flex items-center justify-between">
              <span>${g.members.length} membre${g.members.length > 1 ? 's' : ''}</span>
              <span class="font-medium text-[#202124] truncate max-w-[160px]">${escapeHtml(g.dominantTarget)}</span>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderGroups() {
      const outputBox = document.getElementById('groups-output');
      const grid = document.getElementById('groups-grid');
      const publicPreview = document.getElementById('public-groups-preview');
      const publicGrid = document.getElementById('public-groups-grid');
      const btnExcelTab3 = document.getElementById('btn-export-groups-excel-tab3');

      if (!formedGroups || !formedGroups.groups || formedGroups.groups.length === 0) {
        outputBox.classList.add('hidden');
        publicPreview.classList.add('hidden');
        if (btnExcelTab3) btnExcelTab3.disabled = true;
        return;
      }

      if (btnExcelTab3) btnExcelTab3.disabled = false;
      outputBox.classList.remove('hidden');
      publicPreview.classList.remove('hidden');

      const groups = formedGroups.groups;
      document.getElementById('groups-count-pill').textContent = `${groups.length} groupe${groups.length > 1 ? 's' : ''}`;
      document.getElementById('public-groups-badge').textContent = `${groups.length} groupe${groups.length > 1 ? 's' : ''}`;

      const totalMembers = groups.reduce((acc, g) => acc + g.members.length, 0);
      const strategyLabel = formedGroups.balanceProfiles ? "Profils équilibrés" : "Tirage libre";
      document.getElementById('groups-meta-text').textContent =
        `Tirage à ${formedGroups.generatedAt} • ${totalMembers} étudiant(s) répartis • ${strategyLabel} (taille max : ${formedGroups.groupSize})`;

      const cardsHTML = buildGroupCardsHTML(groups);
      grid.innerHTML = cardsHTML;
      publicGrid.innerHTML = cardsHTML;
    }

    function renderParticipantsTable() {
      const tbody = document.getElementById('participants-tbody');
      const emptyBox = document.getElementById('empty-participants');

      if (students.length === 0) {
        tbody.innerHTML = '';
        emptyBox.classList.remove('hidden');
        return;
      }

      emptyBox.classList.add('hidden');
      tbody.innerHTML = students.map(s => `
        <tr class="hover:bg-[#F8F9FA] transition">
          <td class="py-3 px-4 font-medium text-[#202124]">${escapeHtml(s.nom)}</td>
          <td class="py-3 px-4">
            <span class="px-2 py-0.5 rounded text-xs font-medium bg-[#F1F3F4] text-[#202124]">
              ${escapeHtml(s.filiere || 'M1 IABD')}
            </span>
          </td>
          <td class="py-3 px-4">
            ${getProfileBadge(s.profil)}
          </td>
          <td class="py-3 px-4">
            <span class="px-2.5 py-0.5 rounded-full text-xs font-medium bg-[#E8F0FE] text-[#1A73E8]">
              ${escapeHtml(s.matiere)}
            </span>
          </td>
          <td class="py-3 px-4 text-right">
            <button onclick="deleteStudent('${s.id}')" type="button" class="px-2.5 py-1 rounded-lg text-xs font-medium text-[#D93025] hover:bg-[#FCE8E6]/60 transition">
              Supprimer
            </button>
          </td>
        </tr>
      `).join('');
    }

    function setPublicFilter(filter) {
      publicClassFilter = filter;
      const mapIds = {
        'ALL': 'pub-filter-ALL',
        'M1 IABD': 'pub-filter-M1-IABD',
        'M1 SSI': 'pub-filter-M1-SSI'
      };
      Object.entries(mapIds).forEach(([key, btnId]) => {
        const btn = document.getElementById(btnId);
        if (!btn) return;
        btn.className = key === filter
          ? "px-3 py-1 rounded-md bg-white text-[#1A73E8] shadow-xs transition"
          : "px-3 py-1 rounded-md text-[#5F6368] hover:text-[#202124] transition";
      });
      renderPublicStudentsTable();
    }

    function renderPublicStudentsTable() {
      const tbody = document.getElementById('public-students-tbody');
      const emptyBox = document.getElementById('empty-public-students');
      const query = normalizeText(document.getElementById('public-search-input')?.value || '');
      const assignedMap = getAssignedGroupMap();

      const filtered = students.filter(s => {
        const matchesClass = publicClassFilter === 'ALL' || (s.filiere || 'M1 IABD') === publicClassFilter;
        if (!matchesClass) return false;
        if (!query) return true;
        return (
          normalizeText(s.nom).includes(query) ||
          normalizeText(s.filiere).includes(query) ||
          normalizeText(s.profil).includes(query) ||
          normalizeText(s.matiere).includes(query) ||
          normalizeText(assignedMap.get(normalizeText(s.nom)) || '').includes(query)
        );
      });

      if (filtered.length === 0) {
        tbody.innerHTML = '';
        emptyBox.classList.remove('hidden');
        return;
      }

      emptyBox.classList.add('hidden');
      tbody.innerHTML = filtered.map((s, index) => {
        const groupLabel = assignedMap.get(normalizeText(s.nom));
        const groupCell = groupLabel
          ? `<span class="px-2.5 py-0.5 rounded-full text-xs font-medium bg-[#E6F4EA] text-[#1E8E3E]">${escapeHtml(groupLabel)}</span>`
          : `<span class="text-xs text-[#80868B]">En attente du tirage</span>`;

        return `
          <tr class="hover:bg-[#F8F9FA] transition">
            <td class="py-3 px-4 text-xs text-[#5F6368] font-medium">${index + 1}</td>
            <td class="py-3 px-4 font-medium text-[#202124]">${escapeHtml(s.nom)}</td>
            <td class="py-3 px-4">
              <span class="px-2 py-0.5 rounded text-xs font-medium bg-[#F1F3F4] text-[#202124]">
                ${escapeHtml(s.filiere || 'M1 IABD')}
              </span>
            </td>
            <td class="py-3 px-4">
              ${getProfileBadge(s.profil)}
            </td>
            <td class="py-3 px-4">
              <span class="px-2.5 py-0.5 rounded-full text-xs font-medium bg-[#E8F0FE] text-[#1A73E8]">
                ${escapeHtml(s.matiere)}
              </span>
            </td>
            <td class="py-3 px-4">${groupCell}</td>
          </tr>
        `;
      }).join('');
    }

    function updateStats() {
      const total = students.length;
      const iabd = students.filter(s => (s.filiere || 'M1 IABD') === 'M1 IABD').length;
      const ssi = students.filter(s => (s.filiere || 'M1 IABD') === 'M1 SSI').length;
      const groupsCount = formedGroups && formedGroups.groups ? formedGroups.groups.length : 0;

      document.getElementById('nav-student-count').textContent = total;
      document.getElementById('survey-count-badge').textContent = total;
      document.getElementById('draw-total-students').textContent = total;
      document.getElementById('table-count-label').textContent = `${total} inscrit${total > 1 ? 's' : ''}`;

      document.getElementById('stat-total-all').textContent = total;
      document.getElementById('stat-iabd-all').textContent = iabd;
      document.getElementById('stat-ssi-all').textContent = ssi;
      document.getElementById('stat-groups-all').textContent = groupsCount;
    }

    function refreshUI() {
      updateStats();
      renderParticipantsTable();
      renderPublicStudentsTable();
      renderGroups();
    }

    // Génère un fichier .xls compatible Microsoft Excel, Google Sheets et LibreOffice Calc
    function downloadExcelWorkbook(filename, sheetTitle, headers, rows) {
      const headerCells = headers.map(h =>
        `<th style="background-color:#F1F3F4;color:#202124;font-weight:600;border:1px solid #DADCE0;padding:8px 12px;text-align:left;">${escapeHtml(h)}</th>`
      ).join('');

      const bodyRows = rows.map(r =>
        `<tr>${r.map(cell =>
          `<td style="border:1px solid #DADCE0;padding:7px 12px;color:#202124;">${escapeHtml(cell ?? '')}</td>`
        ).join('')}</tr>`
      ).join('');

      const htmlDoc = `
        <html xmlns:o="urn:schemas-microsoft-com:office:office"
              xmlns:x="urn:schemas-microsoft-com:office:excel"
              xmlns="http://www.w3.org/TR/REC-html40">
        <head>
          <meta charset="UTF-8" />
          <!--[if gte mso 9]><xml><x:ExcelWorkbook><x:ExcelWorksheets><x:ExcelWorksheet>
          <x:Name>${escapeHtml(sheetTitle.slice(0, 31))}</x:Name>
          <x:WorksheetOptions><x:DisplayGridlines/></x:WorksheetOptions>
          </x:ExcelWorksheet></x:ExcelWorksheets></x:ExcelWorkbook></xml><![endif]-->
        </head>
        <body>
          <table>
            <thead><tr>${headerCells}</tr></thead>
            <tbody>${bodyRows}</tbody>
          </table>
        </body>
        </html>
      `.trim();

      const blob = new Blob(["\uFEFF", htmlDoc], { type: "application/vnd.ms-excel;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
    }

    function exportAllStudentsExcel() {
      if (students.length === 0) {
        showToast("Aucun élève inscrit à exporter.", "error");
        return;
      }

      const assignedMap = getAssignedGroupMap();
      const headers = ["N°", "Nom et Prénom", "Filière", "Profil à l'école", "Nom de la matière", "Groupe attribué"];
      const rows = students.map((s, idx) => [
        idx + 1,
        s.nom,
        s.filiere || "M1 IABD",
        s.profil || PROFILES.NEW,
        s.matiere,
        assignedMap.get(normalizeText(s.nom)) || "En attente du tirage"
      ]);

      downloadExcelWorkbook(
        `Liste_Eleves_GroupSort_${new Date().toISOString().slice(0, 10)}.xls`,
        "Liste des élèves",
        headers,
        rows
      );
      showToast("Liste complète téléchargée au format Excel (.xls).", "success");
    }

    function exportGroupsExcel() {
      if (!formedGroups || !formedGroups.groups || formedGroups.groups.length === 0) {
        showToast("Aucun groupe formé à exporter.", "error");
        return;
      }

      const headers = ["Groupe", "Matière dominante", "Nom et Prénom", "Filière", "Profil à l'école", "Nom de la matière", "Type d'affectation"];
      const rows = [];

      formedGroups.groups.forEach(g => {
        g.members.forEach(m => {
          rows.push([
            `Groupe ${g.number}`,
            g.dominantTarget,
            m.nom,
            m.filiere || "",
            m.profil || PROFILES.NEW,
            m.matiere,
            m.mode
          ]);
        });
      });

      downloadExcelWorkbook(
        `Groupes_Matieres_${new Date().toISOString().slice(0, 10)}.xls`,
        "Groupes formés",
        headers,
        rows
      );
      showToast("Groupes exportés au format Excel (.xls).", "success");
    }

    function exportGroupsCSV() {
      if (!formedGroups || !formedGroups.groups) return;

      const rows = [["Groupe", "Nom et Prénom", "Filière", "Profil à l'école", "Nom de la matière", "Type d'affectation"]];
      formedGroups.groups.forEach(g => {
        g.members.forEach(m => {
          rows.push([
            `Groupe ${g.number}`,
            m.nom,
            m.filiere || "",
            m.profil || PROFILES.NEW,
            m.matiere,
            m.mode
          ]);
        });
      });

      const csv = "\uFEFF" + rows.map(r => r.map(cell => `"${String(cell).replace(/"/g, '""')}"`).join(";")).join("\n");
      const blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `Groupes_Matieres_${new Date().toISOString().slice(0, 10)}.csv`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast("Export CSV téléchargé.", "success");
    }

    function copyShareSummary() {
      const assignedMap = getAssignedGroupMap();
      const lines = [
        "GroupSort — Matières & Groupes",
        `Accès : ${window.location.href}`,
        `Élèves inscrits : ${students.length}`,
        ""
      ];

      if (students.length > 0) {
        lines.push("Liste des élèves :");
        students.forEach((s, idx) => {
          const grp = assignedMap.get(normalizeText(s.nom)) || "En attente";
          lines.push(`${idx + 1}. ${s.nom} — ${s.filiere || "M1 IABD"} (${s.profil || PROFILES.NEW}) | Matière : ${s.matiere} | ${grp}`);
        });
      } else {
        lines.push("Aucun élève inscrit pour le moment.");
      }

      if (formedGroups && formedGroups.groups && formedGroups.groups.length > 0) {
        lines.push("", "Groupes formés :");
        formedGroups.groups.forEach(g => {
          const membres = g.members.map(m => `${m.nom} (${m.filiere}, ${m.matiere})`).join(", ");
          lines.push(`- Groupe ${g.number} [${g.dominantTarget}] : ${membres}`);
        });
      }

      const text = lines.join("\n");
      const textarea = document.createElement("textarea");
      textarea.value = text;
      textarea.style.position = "fixed";
      textarea.style.opacity = "0";
      document.body.appendChild(textarea);
      textarea.select();

      try {
        document.execCommand('copy');
        showToast("Lien et résumé copiés dans le presse-papiers.", "success");
      } catch (err) {
        showToast("Impossible de copier automatiquement.", "error");
      }
      document.body.removeChild(textarea);
    }

    function showToast(message, type = "info") {
      const container = document.getElementById('toast-container');
      const el = document.createElement('div');
      const colorMap = {
        success: "bg-[#202124] text-white border-[#1E8E3E]",
        error: "bg-[#D93025] text-white border-[#D93025]",
        info: "bg-[#202124] text-white border-[#1A73E8]"
      };
      el.className = `pointer-events-auto px-4 py-3 rounded-lg shadow-md border-l-4 text-xs sm:text-sm font-medium fade-in ${colorMap[type] || colorMap.info}`;
      el.textContent = message;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transition = 'opacity 0.25s ease';
        setTimeout(() => el.remove(), 250);
      }, 3000);
    }

    function openConfirmModal(title, message, onConfirm) {
      const modal = document.getElementById('confirm-modal');
      document.getElementById('confirm-title').textContent = title;
      document.getElementById('confirm-message').textContent = message;
      const btnOk = document.getElementById('confirm-ok');
      const btnCancel = document.getElementById('confirm-cancel');

      const close = () => {
        modal.classList.add('hidden');
        modal.classList.remove('flex');
        btnOk.onclick = null;
        btnCancel.onclick = null;
      };

      btnOk.onclick = () => {
        close();
        onConfirm();
      };
      btnCancel.onclick = close;

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function escapeHtml(str) {
      if (str === null || str === undefined) return '';
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;");
    }
  </script>
</body>
</html>
