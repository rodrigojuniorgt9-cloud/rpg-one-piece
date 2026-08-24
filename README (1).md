<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>One Piece RPG - Ficha de Personagem & Painel do Mestre</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts: Cinzel & Pirata One Style -->
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;700;900&family=Pirata+One&family=MedievalSharp&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        parchment: '#f4ebd0',
                        parchmentDark: '#e3d2a3',
                        pirateBrown: '#2c1e11',
                        pirateGold: '#c59b27',
                        pirateRed: '#8b0000',
                        parchmentBorder: '#d4c291'
                    },
                    fontFamily: {
                        pirate: ['"Pirata One"', 'cursive'],
                        cinzel: ['Cinzel', 'serif'],
                        medieval: ['MedievalSharp', 'cursive'],
                        sans: ['Inter', 'sans-serif']
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #1a120b;
            background-image: radial-gradient(circle, #2c1e11 0%, #120b07 100%);
            color: #2c1e11;
        }
        .parchment-bg {
            background-color: #f4ebd0;
            background-image: url("data:image/svg+xml,%3Csvg width='100' height='100' viewBox='0 0 100 100' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.8' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.08'/%3E%3C/svg%3E");
        }
        .wanted-border {
            border: 8px solid #3d2612;
            box-shadow: 0 10px 25px rgba(0,0,0,0.7), inset 0 0 15px rgba(100,60,20,0.3);
            position: relative;
        }
        .wanted-border::after {
            content: '';
            position: absolute;
            top: 4px; left: 4px; right: 4px; bottom: 4px;
            border: 2px dashed #8b5a2b;
            pointer-events: none;
        }
        .wood-panel {
            background: linear-gradient(135deg, #3d2612 0%, #24160a 100%);
            border: 3px solid #8b5a2b;
        }
        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 8px; height: 8px; }
        ::-webkit-scrollbar-track { background: #24160a; }
        ::-webkit-scrollbar-thumb { background: #8b5a2b; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #c59b27; }
    </style>
</head>
<body class="min-h-screen font-sans antialiased text-pirateBrown flex flex-col justify-between selection:bg-pirateGold selection:text-white">

    <header class="wood-panel text-parchment py-3 px-6 shadow-xl sticky top-0 z-50 border-b-4 border-pirateGold">
        <div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between items-center gap-4">
            <div class="flex items-center gap-3">
                <i class="fa-solid fa-skull-crossbones text-3xl text-pirateGold animate-pulse"></i>
                <div>
                    <h1 class="font-pirate text-3xl md:text-4xl tracking-wider text-amber-100 drop-shadow-md">Grand Line RPG</h1>
                    <p class="text-xs font-cinzel text-amber-200/80 tracking-widest uppercase">Sistema Oficial de Fichas & Mestre</p>
                </div>
            </div>
            
            <div class="flex flex-wrap items-center gap-3">
                <button onclick="switchTab('sheet')" id="nav-sheet-btn" class="px-4 py-2 bg-amber-900/85 hover:bg-amber-800 text-parchment font-cinzel font-bold text-sm rounded border border-pirateGold transition shadow flex items-center gap-2">
                    <i class="fa-solid fa-id-card"></i> Ficha do Personagem
                </button>
                <button onclick="switchTab('haki')" id="nav-haki-btn" class="px-4 py-2 bg-stone-900/65 hover:bg-stone-800 text-parchment font-cinzel text-sm rounded border border-stone-700 transition shadow flex items-center gap-2">
                    <i class="fa-solid fa-fire-flame-curved"></i> Haki & Akuma No Mi
                </button>
                <button onclick="switchTab('dice')" id="nav-dice-btn" class="px-4 py-2 bg-stone-900/65 hover:bg-stone-800 text-parchment font-cinzel text-sm rounded border border-stone-700 transition shadow flex items-center gap-2">
                    <i class="fa-solid fa-dice"></i> Mesa de Dados
                </button>
                <button onclick="switchTab('master')" id="nav-master-btn" class="px-4 py-2 bg-stone-900/65 hover:bg-stone-800 text-parchment font-cinzel text-sm rounded border border-stone-700 transition shadow flex items-center gap-2">
                    <i class="fa-solid fa-chess-rook"></i> Painel do Mestre <span id="master-badge" class="ml-1 px-1.5 py-0.5 text-[10px] bg-red-700 rounded-full text-white hidden">0</span>
                </button>
                <button onclick="openModal('export-modal')" class="px-3 py-2 bg-amber-700 hover:bg-amber-600 text-white text-sm rounded border border-amber-500 transition shadow" title="Exportar/Importar Ficha">
                    <i class="fa-solid fa-file-export"></i>
                </button>
            </div>
        </div>
    </header>

    <main class="flex-grow max-w-7xl w-full mx-auto p-4 md:p-6">

        <!-- ================= TAB 1: FICHA DE PERSONAGEM ================= -->
        <div id="tab-sheet" class="tab-content space-y-6">
            
            <!-- Alerta de Notificações / Logs Recentes -->
            <div id="character-alerts" class="hidden bg-amber-900/35 border-2 border-pirateGold rounded-lg p-3 text-parchment flex items-center justify-between shadow-lg">
                <div class="flex items-center gap-3">
                    <i class="fa-solid fa-bell text-pirateGold text-xl animate-bounce"></i>
                    <div>
                        <strong class="font-cinzel text-amber-200">Aviso do Mestre:</strong>
                        <span id="latest-log-text" class="text-sm ml-2">Sua ficha foi atualizada recentemente.</span>
                    </div>
                </div>
                <button onclick="dismissAlert()" class="text-xs bg-amber-800 hover:bg-amber-700 px-2.5 py-1 rounded text-parchment font-cinzel">OK</button>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                
                <!-- COLUNA ESQUERDA: Identificação & Wanted Poster (4 colunas) -->
                <div class="lg:col-span-4 space-y-6">
                    <div class="parchment-bg wanted-border p-5 rounded-lg shadow-2xl">
                        <div class="text-center border-b-2 border-pirateBrown/30 pb-3 mb-4">
                            <h2 class="font-pirate text-4xl tracking-widest text-pirateRed drop-shadow-sm">WANTED</h2>
                            <p class="font-cinzel text-xs font-extrabold tracking-[0.25em] text-pirateBrown uppercase">DEAD OR ALIVE</p>
                        </div>

                        <!-- Foto do Personagem -->
                        <div class="relative group mb-4">
                            <div id="photo-container" class="w-full h-64 bg-stone-300 border-4 border-dashed border-pirateBrown/50 rounded overflow-hidden flex items-center justify-center relative shadow-inner">
                                <img id="character-img" src="https://placehold.co/300x400/2c1e11/f4ebd0?text=Sem+Foto" alt="Foto do Personagem" class="w-full h-full object-cover" onerror="this.src='https://placehold.co/300x400/2c1e11/f4ebd0?text=Erro+Imagem'">
                                <div class="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
                                    <label for="upload-photo" class="cursor-pointer bg-pirateBrown text-parchment px-3 py-1.5 rounded font-cinzel text-xs shadow hover:bg-black transition flex items-center gap-2">
                                        <i class="fa-solid fa-camera"></i> Enviar Foto
                                    </label>
                                </div>
                            </div>
                            <input type="file" id="upload-photo" accept="image/*" class="hidden" onchange="handleImageUpload(event)">
                        </div>

                        <!-- Nome & Facção -->
                        <div class="space-y-3 font-cinzel">
                            <div>
                                <label class="block text-xs font-bold text-pirateBrown/80 mb-1">Nome do Pirata / Marinheiro:</label>
                                <input type="text" id="char-name" value="Monkey D. Luffy" oninput="saveCharacterData()" class="w-full bg-parchmentDark/50 border border-pirateBrown/40 rounded px-3 py-1.5 font-bold text-pirateBrown text-lg focus:outline-none focus:ring-2 focus:ring-pirateRed">
                            </div>

                            <div>
                                <label class="block text-xs font-bold text-pirateBrown/80 mb-1">Facção:</label>
                                <select id="char-faction" onchange="saveCharacterData()" class="w-full bg-parchmentDark/50 border border-pirateBrown/40 rounded px-3 py-1.5 text-sm font-bold text-pirateBrown focus:outline-none focus:ring-2 focus:ring-pirateRed">
                                    <option value="Piratas">Piratas</option>
                                    <option value="Marinha">Marinha</option>
                                    <option value="Exército Revolucionário">Exército Revolucionário</option>
                                    <option value="Governo Mundial">Governo Mundial</option>
                                    <option value="Bounty Hunter">Bounty Hunter (Caçador)</option>
                                    <option value="Civil">Civil</option>
                                </select>
                            </div>

                            <div>
                                <label class="block text-xs font-bold text-pirateBrown/80 mb-1">Alcunha / Título:</label>
                                <input type="text" id="char-title" value="O Chapéu de Palha" oninput="saveCharacterData()" class="w-full bg-parchmentDark/50 border border-pirateBrown/40 rounded px-3 py-1.5 text-sm text-pirateBrown focus:outline-none focus:ring-2 focus:ring-pirateRed">
                            </div>

                            <!-- Recompensa / Belly -->
                            <div class="pt-2 text-center border-t border-pirateBrown/20">
                                <span class="text-xs font-bold tracking-widest text-pirateBrown/70 block">RECOMPENSA / SALÁRIO</span>
                                <div class="flex items-center justify-center gap-1 mt-1">
                                    <span class="font-pirate text-2xl text-pirateRed">฿</span>
                                    <input type="text" id="char-bounty" value="3.000.000.000" oninput="saveCharacterData()" class="w-40 text-center font-pirate text-2xl bg-transparent border-b border-dashed border-pirateBrown/60 text-pirateRed font-bold focus:outline-none">
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- COLUNA DIREITA: Vitalidade, Status & Rolagens (8 colunas) -->
                <div class="lg:col-span-8 space-y-6">
                    
                    <!-- BARRAS DE VITALIDADE DINÂMICAS -->
                    <div class="parchment-bg wanted-border p-5 rounded-lg shadow-xl">
                        <div class="flex items-center justify-between border-b-2 border-pirateBrown/30 pb-2 mb-4">
                            <h3 class="font-pirate text-2xl text-pirateBrown tracking-wider flex items-center gap-2">
                                <i class="fa-solid fa-heart-pulse text-pirateRed"></i> Barras de Vitalidade
                            </h3>
                            <span class="text-xs font-cinzel bg-pirateBrown text-parchment px-2.5 py-1 rounded">Gerenciamento Dinâmico</span>
                        </div>

                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <!-- HP -->
                            <div class="bg-parchmentDark/40 p-3.5 rounded border border-pirateBrown/30 shadow-sm">
                                <div class="flex justify-between items-center mb-1">
                                    <span class="font-cinzel font-bold text-sm text-pirateBrown flex items-center gap-2">
                                        <i class="fa-solid fa-heart text-red-600"></i> HP (Vida)
                                    </span>
                                    <div class="flex items-center gap-1 font-mono font-bold text-sm">
                                        <input type="number" id="hp-current" value="100" oninput="updateVitalBars(); saveCharacterData();" onchange="updateVitalBars(); saveCharacterData();" class="w-14 text-right bg-parchment border border-pirateBrown/50 rounded px-1 text-red-700">
                                        <span>/</span>
                                        <input type="number" id="hp-max" value="100" oninput="updateVitalBars(); saveCharacterData();" onchange="updateVitalBars(); saveCharacterData();" class="w-14 bg-parchment border border-pirateBrown/50 rounded px-1">
                                    </div>
                                </div>
                                <div class="w-full bg-stone-300 h-3 rounded-full overflow-hidden border border-pirateBrown/20">
                                    <div id="hp-bar-fill" class="bg-red-600 h-full transition-all duration-300" style="width: 100%;"></div>
                                </div>
                                <div class="flex gap-2 mt-2">
                                    <button onclick="modifyStat('hp-current', -10)" class="flex-1 bg-red-900/80 hover:bg-red-900 text-white text-xs py-1 rounded font-cinzel">-10 HP</button>
                                    <button onclick="modifyStat('hp-current', 10)" class="flex-1 bg-emerald-800 hover:bg-emerald-700 text-white text-xs py-1 rounded font-cinzel">+10 HP</button>
                                </div>
                            </div>

                            <!-- Energia -->
                            <div class="bg-parchmentDark/40 p-3.5 rounded border border-pirateBrown/30 shadow-sm">
                                <div class="flex justify-between items-center mb-1">
                                    <span class="font-cinzel font-bold text-sm text-pirateBrown flex items-center gap-2">
                                        <i class="fa-solid fa-bolt text-amber-500"></i> Energia (Stamina)
                                    </span>
                                    <div class="flex items-center gap-1 font-mono font-bold text-sm">
                                        <input type="number" id="energy-current" value="80" oninput="updateVitalBars(); saveCharacterData();" onchange="updateVitalBars(); saveCharacterData();" class="w-14 text-right bg-parchment border border-pirateBrown/50 rounded px-1 text-amber-700">
                                        <span>/</span>
                                        <input type="number" id="energy-max" value="80" oninput="updateVitalBars(); saveCharacterData();" onchange="updateVitalBars(); saveCharacterData();" class="w-14 bg-parchment border border-pirateBrown/50 rounded px-1">
                                    </div>
                                </div>
                                <div class="w-full bg-stone-300 h-3 rounded-full overflow-hidden border border-pirateBrown/20">
                                    <div id="energy-bar-fill" class="bg-amber-500 h-full transition-all duration-300" style="width: 100%;"></div>
                                </div>
                                <div class="flex gap-2 mt-2">
                                    <button onclick="modifyStat('energy-current', -15)" class="flex-1 bg-amber-900/80 hover:bg-amber-900 text-white text-xs py-1 rounded font-cinzel">-15 Energia</button>
                                    <button onclick="modifyStat('energy-current', 15)" class="flex-1 bg-emerald-800 hover:bg-emerald-700 text-white text-xs py-1 rounded font-cinzel">+15 Energia</button>
                                </div>
                            </div>

                            <!-- Fome -->
                            <div class="bg-parchmentDark/40 p-3.5 rounded border border-pirateBrown/30 shadow-sm">
                                <div class="flex justify-between items-center mb-1">
                                    <span class="font-cinzel font-bold text-sm text-pirateBrown flex items-center gap-2">
                                        <i class="fa-solid fa-utensils text-orange-600"></i> Fome (Comida)
                                    </span>
                                    <div class="flex items-center gap-1 font-mono font-bold text-sm">
                                        <input type="number" id="hunger-current" value="50" oninput="updateVitalBars(); saveCharacterData();" onchange="updateVitalBars(); saveCharacterData();" class="w-14 text-right bg-parchment border border-pirateBrown/50 rounded px-1 text-orange-700">
                                        <span>/</span>
                                        <input type="number" id="hunger-max" value="100" oninput="updateVitalBars(); saveCharacterData();" onchange="updateVitalBars(); saveCharacterData();" class="w-14 bg-parchment border border-pirateBrown/50 rounded px-1">
                                    </div>
                                </div>
                                <div class="w-full bg-stone-300 h-3 rounded-full overflow-hidden border border-pirateBrown/20">
                                    <div id="hunger-bar-fill" class="bg-orange-600 h-full transition-all duration-300" style="width: 50%;"></div>
                                </div>
                                <div class="flex gap-2 mt-2">
                                    <button onclick="consumeFood(20)" class="flex-1 bg-emerald-800 hover:bg-emerald-700 text-white text-xs py-1 rounded font-cinzel flex items-center justify-center gap-1"><i class="fa-solid fa-drumstick-bite"></i> Comer (+HP)</button>
                                    <button onclick="modifyStat('hunger-current', -10)" class="flex-1 bg-orange-900/80 hover:bg-orange-900 text-white text-xs py-1 rounded font-cinzel">Gastar Fome</button>
                                </div>
                                <p class="text-[10px] text-pirateBrown/80 mt-1 italic text-center">*Comer consome Fome e regenera HP do personagem!</p>
                            </div>

                            <!-- Sono -->
                            <div class="bg-parchmentDark/40 p-3.5 rounded border border-pirateBrown/30 shadow-sm">
                                <div class="flex justify-between items-center mb-1">
                                    <span class="font-cinzel font-bold text-sm text-pirateBrown flex items-center gap-2">
                                        <i class="fa-solid fa-moon text-indigo-700"></i> Sono (Descanso)
                                    </span>
                                    <div class="flex items-center gap-1 font-mono font-bold text-sm">
                                        <input type="number" id="sleep-current" value="20" oninput="updateVitalBars(); saveCharacterData();" onchange="updateVitalBars(); saveCharacterData();" class="w-14 text-right bg-parchment border border-pirateBrown/50 rounded px-1 text-indigo-900">
                                        <span>/ 100</span>
                                    </div>
                                </div>
                                <div class="w-full bg-stone-300 h-3 rounded-full overflow-hidden border border-pirateBrown/20">
                                    <div id="sleep-bar-fill" class="bg-indigo-700 h-full transition-all duration-300" style="width: 20%;"></div>
                                </div>
                                <div class="flex gap-2 mt-2">
                                    <button onclick="modifyStat('sleep-current', -15)" class="flex-1 bg-emerald-800 hover:bg-emerald-700 text-white text-xs py-1 rounded font-cinzel">Dormir (-15)</button>
                                    <button onclick="modifyStat('sleep-current', 15)" class="flex-1 bg-indigo-900/80 hover:bg-indigo-900 text-white text-xs py-1 rounded font-cinzel">Fadiga (+15)</button>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- SISTEMA DE STATUS -->
                    <div class="parchment-bg wanted-border p-5 rounded-lg shadow-xl">
                        <div class="flex items-center justify-between border-b-2 border-pirateBrown/30 pb-2 mb-4">
                            <h3 class="font-pirate text-2xl text-pirateBrown tracking-wider flex items-center gap-2">
                                <i class="fa-solid fa-shield-halved text-pirateBrown"></i> Atributos & Status
                            </h3>
                            <span class="text-xs font-cinzel bg-pirateBrown text-parchment px-2.5 py-1 rounded">Rolagem de Perícia</span>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-3">
                            <div class="bg-parchmentDark/40 p-3 rounded border border-pirateBrown/30 flex items-center justify-between">
                                <div>
                                    <span class="font-cinzel font-bold text-xs text-pirateBrown block">Vontade</span>
                                    <span class="text-[10px] text-pirateBrown/70">Base para Haki</span>
                                </div>
                                <div class="flex items-center gap-2">
                                    <input type="number" id="stat-vontade" value="15" oninput="saveCharacterData()" onchange="saveCharacterData()" class="w-14 text-center bg-parchment border border-pirateBrown/50 rounded font-bold text-sm">
                                    <button onclick="rollAttribute('Vontade', 'stat-vontade')" class="px-2 py-1 bg-pirateBrown text-parchment text-xs rounded hover:bg-black"><i class="fa-solid fa-dice-d20"></i></button>
                                </div>
                            </div>

                            <div class="bg-parchmentDark/40 p-3 rounded border border-pirateBrown/30 flex items-center justify-between">
                                <div>
                                    <span class="font-cinzel font-bold text-xs text-pirateBrown block">Carisma</span>
                                    <span class="text-[10px] text-pirateBrown/70">Intimidação / Negociação</span>
                                </div>
                                <div class="flex items-center gap-2">
                                    <input type="number" id="stat-carisma" value="12" oninput="saveCharacterData()" onchange="saveCharacterData()" class="w-14 text-center bg-parchment border border-pirateBrown/50 rounded font-bold text-sm">
                                    <button onclick="rollAttribute('Carisma', 'stat-carisma')" class="px-2 py-1 bg-pirateBrown text-parchment text-xs rounded hover:bg-black"><i class="fa-solid fa-dice-d20"></i></button>
                                </div>
                            </div>

                            <div class="bg-parchmentDark/40 p-3 rounded border border-pirateBrown/30 flex items-center justify-between">
                                <div>
                                    <span class="font-cinzel font-bold text-xs text-pirateBrown block">Ataque Normal</span>
                                    <span class="text-[10px] text-pirateBrown/70">Dano corpo a corpo</span>
                                </div>
                                <div class="flex items-center gap-2">
                                    <input type="number" id="stat-ataquenormal" value="25" oninput="saveCharacterData()" onchange="saveCharacterData()" class="w-14 text-center bg-parchment border border-pirateBrown/50 rounded font-bold text-sm">
                                    <button onclick="rollAttribute('Ataque Normal', 'stat-ataquenormal')" class="px-2 py-1 bg-pirateBrown text-parchment text-xs rounded hover:bg-black"><i class="fa-solid fa-dice-d20"></i></button>
                                </div>
                            </div>

                            <div class="bg-parchmentDark/40 p-3 rounded border border-pirateBrown/30 flex items-center justify-between">
                                <div>
                                    <span class="font-cinzel font-bold text-xs text-pirateBrown block">Espada</span>
                                    <span class="text-[10px] text-pirateBrown/70">Dano com lâminas</span>
                                </div>
                                <div class="flex items-center gap-2">
                                    <input type="number" id="stat-espada" value="35" oninput="saveCharacterData()" onchange="saveCharacterData()" class="w-14 text-center bg-parchment border border-pirateBrown/50 rounded font-bold text-sm">
                                    <button onclick="rollAttribute('Espada', 'stat-espada')" class="px-2 py-1 bg-pirateBrown text-parchment text-xs rounded hover:bg-black"><i class="fa-solid fa-dice-d20"></i></button>
                                </div>
                            </div>

                            <div class="bg-parchmentDark/40 p-3 rounded border border-pirateBrown/30 flex items-center justify-between">
                                <div>
                                    <span class="font-cinzel font-bold text-xs text-pirateBrown block">Defesa</span>
                                    <span class="text-[10px] text-pirateBrown/70">Redução de dano</span>
                                </div>
                                <div class="flex items-center gap-2">
                                    <input type="number" id="stat-defesa" value="18" oninput="saveCharacterData()" onchange="saveCharacterData()" class="w-14 text-center bg-parchment border border-pirateBrown/50 rounded font-bold text-sm">
                                    <button onclick="rollAttribute('Defesa', 'stat-defesa')" class="px-2 py-1 bg-pirateBrown text-parchment text-xs rounded hover:bg-black"><i class="fa-solid fa-dice-d20"></i></button>
                                </div>
                            </div>

                            <div class="bg-parchmentDark/40 p-3 rounded border border-pirateBrown/30 flex items-center justify-between">
                                <div>
                                    <span class="font-cinzel font-bold text-xs text-pirateBrown block">Velocidade</span>
                                    <span class="text-[10px] text-pirateBrown/70">Esquiva e turno</span>
                                </div>
                                <div class="flex items-center gap-2">
                                    <input type="number" id="stat-velocidade" value="22" oninput="saveCharacterData()" onchange="saveCharacterData()" class="w-14 text-center bg-parchment border border-pirateBrown/50 rounded font-bold text-sm">
                                    <button onclick="rollAttribute('Velocidade', 'stat-velocidade')" class="px-2 py-1 bg-pirateBrown text-parchment text-xs rounded hover:bg-black"><i class="fa-solid fa-dice-d20"></i></button>
                                </div>
                            </div>
                        </div>
                        <div class="mt-3">
                            <div class="bg-parchmentDark/40 p-3 rounded border border-pirateBrown/30 flex items-center justify-between">
                                <div>
                                    <span class="font-cinzel font-bold text-xs text-pirateBrown block">Corrida</span>
                                    <span class="text-[10px] text-pirateBrown/70">Modificador de perseguição e custo de energia</span>
                                </div>
                                <div class="flex items-center gap-2">
                                    <input type="number" id="stat-corrida" value="14" oninput="saveCharacterData()" onchange="saveCharacterData()" class="w-14 text-center bg-parchment border border-pirateBrown/50 rounded font-bold text-sm">
                                    <button onclick="rollAttribute('Corrida', 'stat-corrida')" class="px-2 py-1 bg-pirateBrown text-parchment text-xs rounded hover:bg-black"><i class="fa-solid fa-dice-d20"></i></button>
                                </div>
                            </div>
                        </div>
                    </div>

                </div>

            </div>
        </div>

        <!-- ================= TAB 2: HAKI & AKUMA NO MI ================= -->
        <div id="tab-haki" class="tab-content hidden space-y-6">
            
            <!-- SISTEMA DE HAKI -->
            <div class="parchment-bg wanted-border p-5 rounded-lg shadow-2xl">
                <div class="flex flex-col md:flex-row justify-between items-start md:items-center border-b-2 border-pirateBrown/30 pb-3 mb-6 gap-3">
                    <div>
                        <h2 class="font-pirate text-3xl text-pirateBrown tracking-wider flex items-center gap-2">
                            <i class="fa-solid fa-fire-flame-curved text-pirateRed"></i> Domínio de Haki
                        </h2>
                        <p class="font-cinzel text-xs text-pirateBrown/80">Evolua seus níveis de Haki para obter vantagens extraordinárias em combate na Grand Line.</p>
                    </div>
                    <button onclick="rollAttribute('Haki (Geral)', 'stat-vontade')" class="px-4 py-2 bg-pirateBrown hover:bg-black text-parchment text-xs font-cinzel rounded shadow flex items-center gap-2">
                        <i class="fa-solid fa-dice-d20"></i> Testar Haki (Base Vontade)
                    </button>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
                    
                    <!-- Kenbunshoku Haki (Observação) -->
                    <div class="bg-parchmentDark/50 p-4 rounded-lg border-2 border-pirateBrown/40 flex flex-col justify-between shadow">
                        <div class="space-y-3">
                            <div class="flex justify-between items-center border-b border-pirateBrown/20 pb-2">
                                <h3 class="font-cinzel font-bold text-pirateBrown text-lg">Kenbunshoku (Observação)</h3>
                                <select id="haki-obs-level" onchange="saveCharacterData()" class="bg-parchment border border-pirateBrown/50 rounded px-2 py-1 text-xs font-bold text-pirateBrown">
                                    <option value="0">Desativado / Nível 0</option>
                                    <option value="1">Nível 1 (Presença Básica)</option>
                                    <option value="2" selected>Nível 2 (Previsão de Movimento)</option>
                                    <option value="3">Nível 3 (Visão do Futuro)</option>
                                </select>
                            </div>
                            <div class="text-xs font-sans text-pirateBrown space-y-1.5">
                                <p><strong class="font-cinzel">Vantagem:</strong> Permite sentir a presença de seres vivos, intenções assassinas e prever ataques com extrema precisão.</p>
                                <p><strong class="font-cinzel">Bônus Mecânico:</strong> +Velocidade de Esquiva e impede ataques surpresa.</p>
                            </div>
                        </div>
                        <div class="mt-4 pt-2 border-t border-pirateBrown/20 flex items-center justify-between">
                            <span class="text-xs font-cinzel font-bold text-pirateBrown">Custo Uso: 10 Energia</span>
                            <button onclick="useHakiSkill('Kenbunshoku Haki', 10, 0)" class="px-3 py-1 bg-pirateBrown hover:bg-black text-parchment text-xs font-cinzel rounded">Ativar</button>
                        </div>
                    </div>

                    <!-- Busoshoku Haki (Armamento) -->
                    <div class="bg-parchmentDark/50 p-4 rounded-lg border-2 border-pirateBrown/40 flex flex-col justify-between shadow">
                        <div class="space-y-3">
                            <div class="flex justify-between items-center border-b border-pirateBrown/20 pb-2">
                                <h3 class="font-cinzel font-bold text-pirateBrown text-lg">Busoshoku (Armamento)</h3>
                                <select id="haki-arm-level" onchange="saveCharacterData()" class="bg-parchment border border-pirateBrown/50 rounded px-2 py-1 text-xs font-bold text-pirateBrown">
                                    <option value="0">Desativado / Nível 0</option>
                                    <option value="1">Nível 1 (Revestimento Duro)</option>
                                    <option value="2" selected>Nível 2 (Emissão Avançada)</option>
                                    <option value="3">Nível 3 (Destruição Interna)</option>
                                </select>
                            </div>
                            <div class="text-xs font-sans text-pirateBrown space-y-1.5">
                                <p><strong class="font-cinzel">Vantagem:</strong> Cria uma armadura invisível ou negra, permitindo tocar diretamente na forma verdadeira de usuários de Logia.</p>
                                <p><strong class="font-cinzel">Bônus Mecânico:</strong> +Ataque Normal e ignora defesas físicas comuns.</p>
                            </div>
                        </div>
                        <div class="mt-4 pt-2 border-t border-pirateBrown/20 flex items-center justify-between">
                            <span class="text-xs font-cinzel font-bold text-pirateBrown">Custo Uso: 15 Energia</span>
                            <button onclick="useHakiSkill('Busoshoku Haki', 15, 0)" class="px-3 py-1 bg-pirateBrown hover:bg-black text-parchment text-xs font-cinzel rounded">Ativar</button>
                        </div>
                    </div>

                    <!-- Haoshoku Haki (Rei / Conquistador) -->
                    <div class="bg-parchmentDark/50 p-4 rounded-lg border-2 border-pirateBrown/40 flex flex-col justify-between shadow">
                        <div class="space-y-3">
                            <div class="flex justify-between items-center border-b border-pirateBrown/20 pb-2">
                                <h3 class="font-cinzel font-bold text-pirateBrown text-lg">Haoshoku (Rei)</h3>
                                <select id="haki-con-level" onchange="saveCharacterData()" class="bg-parchment border border-pirateBrown/50 rounded px-2 py-1 text-xs font-bold text-pirateBrown">
                                    <option value="0">Sem Haoshoku</option>
                                    <option value="1">Nível 1 (Intimidação de Massa)</option>
                                    <option value="2" selected>Nível 2 (Revestimento Supremo)</option>
                                </select>
                            </div>
                            <div class="text-xs font-sans text-pirateBrown space-y-1.5">
                                <p><strong class="font-cinzel">Vantagem:</strong> A disposição de um verdadeiro rei. Pode desmaiar oponentes fracos instantaneamente e revestir golpes com relâmpagos negros.</p>
                                <p><strong class="font-cinzel">Bônus Mecânico:</strong> Multiplicador massivo de dano e terror em testes de Carisma.</p>
                            </div>
                        </div>
                        <div class="mt-4 pt-2 border-t border-pirateBrown/20 flex items-center justify-between">
                            <span class="text-xs font-cinzel font-bold text-pirateBrown">Custo Uso: 25 Energia</span>
                            <button onclick="useHakiSkill('Haoshoku Haki', 25, 0)" class="px-3 py-1 bg-pirateBrown hover:bg-black text-parchment text-xs font-cinzel rounded">Ativar</button>
                        </div>
                    </div>

                </div>
            </div>

            <!-- NOVA SEÇÃO: NOTAS EXTRAS E ITENS ESPECIAIS DO PERSONAGEM -->
            <div class="parchment-bg wanted-border p-5 rounded-lg shadow-2xl">
                <div class="flex items-center justify-between border-b-2 border-pirateBrown/30 pb-2 mb-4">
                    <h3 class="font-pirate text-2xl text-pirateBrown tracking-wider flex items-center gap-2">
                        <i class="fa-solid fa-scroll text-amber-700"></i> Notas e Itens Especiais da Jornada
                    </h3>
                    <span class="text-xs font-cinzel bg-pirateBrown text-parchment px-2.5 py-1 rounded">Inventário & Diário de Bordo</span>
                </div>
                <div class="space-y-3 font-cinzel">
                    <p class="text-xs text-pirateBrown/80">Anote aqui itens raros encontrados nos mares (como Poneglyphs, tesouros, Logposes Especiais) ou anotações importantes da tripulação:</p>
                    <textarea id="char-notes" oninput="saveCharacterData()" placeholder="Ex: Possui um Logpose para Raftel, um Eternal Pose de Alabasta e 3 sacos de carne guardados no estoque..." class="w-full h-32 bg-parchmentDark/40 border border-pirateBrown/40 rounded p-3 text-xs font-sans text-pirateBrown focus:outline-none focus:ring-2 focus:ring-pirateRed"></textarea>
                </div>
            </div>

            <!-- SISTEMA DE AKUMA NO MI -->
            <div class="parchment-bg wanted-border p-5 rounded-lg shadow-2xl">
                <div class="flex flex-col md:flex-row justify-between items-start md:items-center border-b-2 border-pirateBrown/30 pb-3 mb-6 gap-3">
                    <div>
                        <h2 class="font-pirate text-3xl text-pirateBrown tracking-wider flex items-center gap-2">
                            <i class="fa-solid fa-lemon text-amber-600"></i> Akuma No Mi (Fruta do Diabo)
                        </h2>
                        <p class="font-cinzel text-xs text-pirateBrown/80">Configure sua Fruta do Diabo, espécie e os custos de energia, fome e dano de cada técnica especial.</p>
                    </div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-5 mb-6">
                    <div class="space-y-1 font-cinzel">
                        <label class="block text-xs font-bold text-pirateBrown">Nome da Akuma No Mi:</label>
                        <input type="text" id="df-name" value="Gomu Gomu no Mi (Hito Hito no Mi: Modelo Nika)" oninput="saveCharacterData()" class="w-full bg-parchmentDark/50 border border-pirateBrown/40 rounded px-3 py-2 font-bold text-pirateBrown text-sm">
                    </div>
                    <div class="space-y-1 font-cinzel">
                        <label class="block text-xs font-bold text-pirateBrown">Espécie / Tipo:</label>
                        <select id="df-type" onchange="saveCharacterData()" class="w-full bg-parchmentDark/50 border border-pirateBrown/40 rounded px-3 py-2 font-bold text-pirateBrown text-sm">
                            <option value="Paramecia" selected>Paramecia (Superpoder / Modificação Corporal)</option>
                            <option value="Zoan">Zoan (Transformação em Animal / Mitológica)</option>
                            <option value="Logia">Logia (Elementar / Intangibilidade)</option>
                        </select>
                    </div>
                    <div class="space-y-1 font-cinzel">
                        <label class="block text-xs font-bold text-pirateBrown">Estágio de Despertar:</label>
                        <select id="df-awakening" onchange="saveCharacterData()" class="w-full bg-parchmentDark/50 border border-pirateBrown/40 rounded px-3 py-2 font-bold text-pirateBrown text-sm">
                            <option value="Normal">Não Despertada</option>
                            <option value="Despertada" selected>Despertada (Poderes Supremos)</option>
                        </select>
                    </div>
                </div>

                <!-- Técnicas Especiais da Akuma No Mi com Custos de Energia, Fome e Dano -->
                <div class="bg-parchmentDark/40 p-4 rounded-lg border border-pirateBrown/30 space-y-4">
                    <div class="flex justify-between items-center border-b border-pirateBrown/20 pb-2">
                        <h3 class="font-cinzel font-bold text-pirateBrown text-base">Habilidades & Técnicas da Akuma No Mi</h3>
                        <button onclick="addDevilFruitTech()" class="px-3 py-1 bg-pirateBrown hover:bg-black text-parchment text-xs font-cinzel rounded shadow flex items-center gap-1">
                            <i class="fa-solid fa-plus"></i> Adicionar Habilidade
                        </button>
                    </div>

                    <div class="space-y-3" id="df-techniques-list">
                        <!-- Gerado dinamicamente pelo JS -->
                    </div>
                </div>
            </div>

        </div>

        <!-- ================= TAB 3: MESA DE DADOS ================= -->
        <div id="tab-dice" class="tab-content hidden space-y-6">
            <div class="wood-panel p-6 rounded-lg text-parchment shadow-2xl border-4 border-pirateGold">
                <div class="text-center mb-6">
                    <h2 class="font-pirate text-4xl text-pirateGold tracking-widest">Mesa de Rolagem de Dados</h2>
                    <p class="font-cinzel text-xs text-amber-200/80">Gire dados para testes de Haki, combate, navegação ou sorte na Grand Line!</p>
                </div>

                <!-- Painel de Seleção de Dados -->
                <div class="grid grid-cols-2 sm:grid-cols-4 md:grid-cols-6 gap-3 mb-6">
                    <button onclick="selectDice(4)" class="dice-btn bg-stone-800 hover:bg-stone-700 border-2 border-pirateGold p-4 rounded-lg text-center transition group shadow-md">
                        <i class="fa-solid fa-dice-three text-3xl text-pirateGold mb-1 group-hover:scale-110 transition-transform"></i>
                        <span class="block font-pirate text-xl">D4</span>
                    </button>
                    <button onclick="selectDice(6)" class="dice-btn bg-stone-800 hover:bg-stone-700 border-2 border-pirateGold p-4 rounded-lg text-center transition group shadow-md">
                        <i class="fa-solid fa-dice-six text-3xl text-pirateGold mb-1 group-hover:scale-110 transition-transform"></i>
                        <span class="block font-pirate text-xl">D6</span>
                    </button>
                    <button onclick="selectDice(8)" class="dice-btn bg-stone-800 hover:bg-stone-700 border-2 border-pirateGold p-4 rounded-lg text-center transition group shadow-md">
                        <i class="fa-solid fa-dice-d6 text-3xl text-pirateGold mb-1 group-hover:scale-110 transition-transform"></i>
                        <span class="block font-pirate text-xl">D8</span>
                    </button>
                    <button onclick="selectDice(10)" class="dice-btn bg-stone-800 hover:bg-stone-700 border-2 border-pirateGold p-4 rounded-lg text-center transition group shadow-md">
                        <i class="fa-solid fa-dice-five text-3xl text-pirateGold mb-1 group-hover:scale-110 transition-transform"></i>
                        <span class="block font-pirate text-xl">D10</span>
                    </button>
                    <button onclick="selectDice(12)" class="dice-btn bg-stone-800 hover:bg-stone-700 border-2 border-pirateGold p-4 rounded-lg text-center transition group shadow-md">
                        <i class="fa-solid fa-dice-d20 text-3xl text-pirateGold mb-1 group-hover:scale-110 transition-transform"></i>
                        <span class="block font-pirate text-xl">D12</span>
                    </button>
                    <button onclick="selectDice(20)" class="dice-btn bg-amber-900 border-2 border-pirateGold p-4 rounded-lg text-center transition group shadow-md ring-2 ring-pirateGold" id="default-dice-btn">
                        <i class="fa-solid fa-dice-d20 text-3xl text-pirateGold mb-1 group-hover:scale-110 transition-transform"></i>
                        <span class="block font-pirate text-xl">D20</span>
                    </button>
                </div>

                <!-- Controles de Quantidade e Modificador -->
                <div class="bg-stone-900/80 p-4 rounded-lg border border-stone-700 flex flex-wrap items-center justify-between gap-4 mb-6">
                    <div class="flex items-center gap-4">
                        <div>
                            <label class="block font-cinzel text-xs text-amber-200 mb-1">Qtd de Dados:</label>
                            <input type="number" id="dice-count" value="1" min="1" max="10" class="w-20 bg-stone-800 border border-stone-600 rounded px-2 py-1 text-center font-bold text-parchment">
                        </div>
                        <div>
                            <label class="block font-cinzel text-xs text-amber-200 mb-1">Modificador (+/-):</label>
                            <input type="number" id="dice-modifier" value="0" class="w-20 bg-stone-800 border border-stone-600 rounded px-2 py-1 text-center font-bold text-parchment">
                        </div>
                        <div>
                            <label class="block font-cinzel text-xs text-amber-200 mb-1">Dado Selecionado:</label>
                            <div class="font-pirate text-2xl text-pirateGold px-3 py-0.5 bg-stone-800 rounded border border-stone-700 text-center" id="current-dice-display">D20</div>
                        </div>
                    </div>
                    <button onclick="executeCustomRoll()" class="w-full sm:w-auto px-8 py-3 bg-gradient-to-r from-amber-600 to-amber-700 hover:from-amber-500 hover:to-amber-600 text-white font-cinzel font-bold rounded-lg shadow-lg border border-amber-400 transition flex items-center justify-center gap-2">
                        <i class="fa-solid fa-dice text-xl animate-spin-slow"></i> GIRAR DADOS!
                    </button>
                </div>

                <!-- Resultado dos Dados -->
                <div id="dice-result-container" class="bg-stone-950 p-6 rounded-lg border-2 border-pirateGold/60 text-center min-h-[160px] flex flex-col items-center justify-center">
                    <i class="fa-solid fa-compass text-4xl text-amber-600/40 mb-2"></i>
                    <p class="font-cinzel text-stone-400">Escolha os dados e clique em Girar Dados para ver o resultado da sua rolagem aqui.</p>
                </div>

                <!-- Histórico de Rolagens -->
                <div class="mt-6">
                    <h3 class="font-cinzel text-lg text-amber-200 mb-2 flex items-center justify-between">
                        <span><i class="fa-solid fa-history mr-2"></i> Histórico de Rolagens na Mesa</span>
                        <button onclick="clearDiceHistory()" class="text-xs bg-stone-800 hover:bg-stone-700 px-2 py-1 rounded text-stone-300">Limpar</button>
                    </h3>
                    <div id="dice-history" class="space-y-2 max-h-48 overflow-y-auto bg-stone-900/60 p-3 rounded border border-stone-800 text-sm font-mono">
                        <div class="text-stone-500 italic">Nenhuma rolagem recente.</div>
                    </div>
                </div>
            </div>
        </div>

        <!-- ================= TAB 3: PAINEL DO MESTRE ================= -->
        <div id="tab-master" class="tab-content hidden space-y-6">
            <div class="wood-panel p-6 rounded-lg text-parchment shadow-2xl border-4 border-amber-600">
                <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-4 mb-6 border-b border-amber-800 pb-4">
                    <div>
                        <h2 class="font-pirate text-3xl text-amber-400 tracking-wider flex items-center gap-2">
                            <i class="fa-solid fa-chess-rook"></i> Painel de Controle do Mestre (Game Master)
                        </h2>
                        <p class="font-cinzel text-xs text-amber-200/80">Área restrita do Mestre para gerenciamento em tempo real, edição remota e logs de campanha.</p>
                    </div>
                    <div class="flex items-center gap-3">
                        <span class="px-3 py-1 bg-emerald-900/80 text-emerald-200 font-cinzel text-xs rounded border border-emerald-600 flex items-center gap-1.5">
                            <i class="fa-solid fa-circle text-[8px] animate-pulse text-emerald-400"></i> Servidor Ativo (Local)
                        </span>
                    </div>
                </div>

                <!-- Tabs do Painel do Mestre -->
                <div class="flex border-b border-amber-800 mb-6 gap-2">
                    <button onclick="switchMasterTab('players')" id="master-tab-players-btn" class="px-4 py-2 bg-amber-900 text-amber-200 font-cinzel font-bold text-sm rounded-t border-t border-x border-amber-700">
                        <i class="fa-solid fa-users mr-1"></i> Fichas dos Jogadores
                    </button>
                    <button onclick="switchMasterTab('logs')" id="master-tab-logs-btn" class="px-4 py-2 bg-stone-900 text-stone-400 font-cinzel text-sm rounded-t border-t border-x border-stone-800">
                        <i class="fa-solid fa-list-check mr-1"></i> Logs de Alteração (<span id="log-count-badge">0</span>)
                    </button>
                </div>

                <!-- SUB-TAB 1: PLAYERS MANAGEMENT -->
                <div id="master-sub-players" class="space-y-6">
                    <div class="bg-stone-900/90 p-4 rounded-lg border border-amber-700/50 flex justify-between items-center">
                        <div>
                            <h3 class="font-cinzel font-bold text-amber-300">Personagens Registrados na Sessão</h3>
                            <p class="text-xs text-stone-400">Modifique HP, Energia ou Atributos instantaneamente. As alterações são sincronizadas ao vivo.</p>
                        </div>
                        <button onclick="loadMasterPlayers()" class="px-3 py-1.5 bg-amber-800 hover:bg-amber-700 text-parchment text-xs font-cinzel rounded border border-amber-600 shadow">
                            <i class="fa-solid fa-rotate-right mr-1"></i> Atualizar Lista
                        </button>
                    </div>

                    <!-- Lista de Jogadores -->
                    <div id="master-players-list" class="space-y-4">
                        <!-- Gerado via JavaScript -->
                    </div>
                </div>

                <!-- SUB-TAB 2: LOGS DE ALTERAÇÃO -->
                <div id="master-sub-logs" class="space-y-4 hidden">
                    <div class="bg-stone-900/90 p-4 rounded-lg border border-amber-700/50 flex justify-between items-center">
                        <div>
                            <h3 class="font-cinzel font-bold text-amber-300">Histórico de Auditoria e Alterações (Logs)</h3>
                            <p class="text-xs text-stone-400">Registro completo de todas as edições feitas pelo Mestre ou pelos Jogadores.</p>
                        </div>
                        <button onclick="clearMasterLogs()" class="px-3 py-1.5 bg-red-900/80 hover:bg-red-900 text-white text-xs font-cinzel rounded border border-red-700 shadow">
                            <i class="fa-solid fa-trash mr-1"></i> Limpar Logs
                        </button>
                    </div>

                    <div id="master-logs-list" class="space-y-2 max-h-96 overflow-y-auto bg-stone-950 p-4 rounded border border-stone-800 font-mono text-sm">
                        <!-- Gerado via JavaScript -->
                    </div>
                </div>

            </div>
        </div>

    </main>

    <!-- MODAL DE EXPORTAR / IMPORTAR -->
    <div id="export-modal" class="fixed inset-0 bg-black/80 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
        <div class="parchment-bg wanted-border max-w-lg w-full p-6 rounded-lg shadow-2xl relative space-y-4">
            <div class="flex justify-between items-center border-b border-pirateBrown/30 pb-2">
                <h3 class="font-pirate text-2xl text-pirateBrown">Exportar / Importar Ficha</h3>
                <button onclick="closeModal('export-modal')" class="text-pirateBrown hover:text-pirateRed text-xl font-bold"><i class="fa-solid fa-xmark"></i></button>
            </div>
            <p class="text-xs font-cinzel text-pirateBrown/80">Copie o código JSON da sua ficha para salvar em arquivo ou cole para restaurar.</p>
            <textarea id="export-json-area" class="w-full h-40 bg-parchmentDark/45 border border-pirateBrown/40 rounded p-2 text-xs font-mono text-pirateBrown focus:outline-none"></textarea>
            <div class="flex gap-3 pt-2">
                <button onclick="copyCharacterJSON()" class="flex-1 bg-pirateBrown hover:bg-black text-parchment py-2 rounded font-cinzel text-sm shadow">
                    <i class="fa-solid fa-copy mr-1"></i> Copiar Código
                </button>
                <button onclick="importCharacterJSON()" class="flex-1 bg-amber-800 hover:bg-amber-700 text-white py-2 rounded font-cinzel text-sm shadow">
                    <i class="fa-solid fa-file-import mr-1"></i> Importar Ficha
                </button>
            </div>
        </div>
    </div>

    <!-- Rodapé -->
    <footer class="wood-panel text-parchment py-4 px-6 text-center text-xs font-cinzel border-t-2 border-pirateGold">
        <p>Grand Line RPG System &bull; Desenvolvido para Mestres e Capitães Piratas &bull; One Piece inspired</p>
    </footer>

    <!-- ================= JAVASCRIPT LOGIC ================= -->
    <script>
        let activeDice = 20;
        let diceHistory = [];
        let masterLogs = [];
        let unreadLogsCount = 0;

        // Estrutura padrão da Ficha do Personagem Atualizada
        let character = {
            id: 'char-monkey-luffy-01',
            name: 'Monkey D. Luffy',
            title: 'O Chapéu de Palha',
            faction: 'Piratas',
            bounty: '3.000.000.000',
            hp: { current: 100, max: 100 },
            energy: { current: 80, max: 80 },
            hunger: { current: 50, max: 100 },
            sleep: { current: 20, max: 100 },
            notes: 'Possui o Chapéu de Palha de Shanks, um Logpose Grand Line e muita vontade de se tornar o Rei dos Piratas!',
            stats: {
                vontade: 15,
                carisma: 12,
                ataquenormal: 25,
                espada: 35,
                defesa: 18,
                velocidade: 22,
                corrida: 14
            },
            haki: {
                obsLevel: '2',
                armLevel: '2',
                conLevel: '2'
            },
            devilFruit: {
                name: 'Gomu Gomu no Mi (Hito Hito no Mi: Modelo Nika)',
                type: 'Paramecia',
                awakening: 'Despertada',
                techniques: [
                    { name: 'Gomu Gomu no Gigant Pistol', damage: 45, energyCost: 20, hungerCost: 15, desc: 'Infla os ossos para desferir um soco colossal de pura destruição.' },
                    { name: 'Gomu Gomu no Bajrang Gun', damage: 90, energyCost: 45, hungerCost: 30, desc: 'Punho gigantesco revestido com Busoshoku e Haoshoku avançados.' }
                ]
            },
            photo: 'https://placehold.co/300x400/2c1e11/f4ebd0?text=Luffy'
        };

        // Carregar do localStorage ao iniciar
        window.addEventListener('DOMContentLoaded', () => {
            loadCharacterData();
            loadMasterData();
            updateVitalBars();
            loadMasterPlayers();
            renderLogs();
        });

        // Alternância de Abas Principais
        function switchTab(tabId) {
            document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
            
            const btnSheet = document.getElementById('nav-sheet-btn');
            const btnHaki = document.getElementById('nav-haki-btn');
            const btnDice = document.getElementById('nav-dice-btn');
            const btnMaster = document.getElementById('nav-master-btn');

            if(btnSheet) btnSheet.className = "px-4 py-2 bg-stone-900/65 hover:bg-stone-800 text-parchment font-cinzel text-sm rounded border border-stone-700 transition shadow flex items-center gap-2";
            if(btnHaki) btnHaki.className = "px-4 py-2 bg-stone-900/65 hover:bg-stone-800 text-parchment font-cinzel text-sm rounded border border-stone-700 transition shadow flex items-center gap-2";
            if(btnDice) btnDice.className = "px-4 py-2 bg-stone-900/65 hover:bg-stone-800 text-parchment font-cinzel text-sm rounded border border-stone-700 transition shadow flex items-center gap-2";
            if(btnMaster) btnMaster.className = "px-4 py-2 bg-stone-900/65 hover:bg-stone-800 text-parchment font-cinzel text-sm rounded border border-stone-700 transition shadow flex items-center gap-2";

            const targetTab = document.getElementById('tab-' + tabId);
            if(targetTab) targetTab.classList.remove('hidden');
            
            if(tabId === 'sheet' && btnSheet) {
                btnSheet.className = "px-4 py-2 bg-amber-900/85 hover:bg-amber-800 text-parchment font-cinzel font-bold text-sm rounded border border-pirateGold transition shadow flex items-center gap-2";
            } else if(tabId === 'haki' && btnHaki) {
                btnHaki.className = "px-4 py-2 bg-amber-900/85 hover:bg-amber-800 text-parchment font-cinzel font-bold text-sm rounded border border-pirateGold transition shadow flex items-center gap-2";
            } else if(tabId === 'dice' && btnDice) {
                btnDice.className = "px-4 py-2 bg-amber-900/85 hover:bg-amber-800 text-parchment font-cinzel font-bold text-sm rounded border border-pirateGold transition shadow flex items-center gap-2";
            } else if(tabId === 'master' && btnMaster) {
                btnMaster.className = "px-4 py-2 bg-amber-900/85 hover:bg-amber-800 text-parchment font-cinzel font-bold text-sm rounded border border-pirateGold transition shadow flex items-center gap-2";
                unreadLogsCount = 0;
                const badge = document.getElementById('master-badge');
                if(badge) badge.classList.add('hidden');
                loadMasterPlayers();
            }
        }

        function saveCharacterData(isMasterEdit = false, editDesc = '') {
            const setVal = (id, prop, isNum = true) => {
                const el = document.getElementById(id);
                if(el) {
                    if(isNum) character[prop] = parseInt(el.value) || 0;
                    else character[prop] = el.value;
                }
            };

            setVal('char-name', 'name', false);
            setVal('char-title', 'title', false);
            setVal('char-faction', 'faction', false);
            setVal('char-bounty', 'bounty', false);
            setVal('char-notes', 'notes', false);

            const hpCur = document.getElementById('hp-current');
            const hpMax = document.getElementById('hp-max');
            if(hpCur) character.hp.current = parseInt(hpCur.value) || 0;
            if(hpMax) character.hp.max = parseInt(hpMax.value) || 100;

            const enCur = document.getElementById('energy-current');
            const enMax = document.getElementById('energy-max');
            if(enCur) character.energy.current = parseInt(enCur.value) || 0;
            if(enMax) character.energy.max = parseInt(enMax.value) || 100;

            const hunCur = document.getElementById('hunger-current');
            const hunMax = document.getElementById('hunger-max');
            if(hunCur) character.hunger.current = parseInt(hunCur.value) || 0;
            if(hunMax) character.hunger.max = parseInt(hunMax.value) || 100;

            const slpCur = document.getElementById('sleep-current');
            if(slpCur) character.sleep.current = parseInt(slpCur.value) || 0;

            const stV = document.getElementById('stat-vontade');
            if(stV) character.stats.vontade = parseInt(stV.value) || 0;
            const stC = document.getElementById('stat-carisma');
            if(stC) character.stats.carisma = parseInt(stC.value) || 0;
            const stAN = document.getElementById('stat-ataquenormal');
            if(stAN) character.stats.ataquenormal = parseInt(stAN.value) || 0;
            const stE = document.getElementById('stat-espada');
            if(stE) character.stats.espada = parseInt(stE.value) || 0;
            const stD = document.getElementById('stat-defesa');
            if(stD) character.stats.defesa = parseInt(stD.value) || 0;
            const stVelo = document.getElementById('stat-velocidade');
            if(stVelo) character.stats.velocidade = parseInt(stVelo.value) || 0;
            const stCorr = document.getElementById('stat-corrida');
            if(stCorr) character.stats.corrida = parseInt(stCorr.value) || 0;

            const hkObs = document.getElementById('haki-obs-level');
            if(hkObs) character.haki.obsLevel = hkObs.value;
            const hkArm = document.getElementById('haki-arm-level');
            if(hkArm) character.haki.armLevel = hkArm.value;
            const hkCon = document.getElementById('haki-con-level');
            if(hkCon) character.haki.conLevel = hkCon.value;

            const dfName = document.getElementById('df-name');
            if(dfName) character.devilFruit.name = dfName.value;
            const dfType = document.getElementById('df-type');
            if(dfType) character.devilFruit.type = dfType.value;
            const dfAwak = document.getElementById('df-awakening');
            if(dfAwak) character.devilFruit.awakening = dfAwak.value;

            // Salvar técnicas dinâmicas da Akuma No Mi
            if(character.devilFruit.techniques && character.devilFruit.techniques.length > 0) {
                character.devilFruit.techniques.forEach((tech, index) => {
                    const nameEl = document.getElementById(`tech-${index}-name`);
                    const descEl = document.getElementById(`tech-${index}-desc`);
                    const dmgEl = document.getElementById(`tech-${index}-dmg`);
                    const enEl = document.getElementById(`tech-${index}-en`);
                    const hunEl = document.getElementById(`tech-${index}-hun`);

                    if(nameEl) tech.name = nameEl.value;
                    if(descEl) tech.desc = descEl.value;
                    if(dmgEl) tech.damage = parseInt(dmgEl.value) || 0;
                    if(enEl) tech.energyCost = parseInt(enEl.value) || 0;
                    if(hunEl) tech.hungerCost = parseInt(hunEl.value) || 0;
                });
            }

            localStorage.setItem('onepiece_rpg_char', JSON.stringify(character));
            updateVitalBars();

            if(isMasterEdit && editDesc) {
                addMasterLog(`Mestre alterou: ${editDesc} no personagem ${character.name}`);
            }
        }

        function loadCharacterData() {
            const saved = localStorage.getItem('onepiece_rpg_char');
            if(saved) {
                try {
                    character = JSON.parse(saved);
                    if(!character.devilFruit.techniques && character.devilFruit.tech1) {
                        character.devilFruit.techniques = [
                            { name: character.devilFruit.tech1.name || 'Técnica 1', damage: 30, energyCost: character.devilFruit.tech1.energyCost || 20, hungerCost: character.devilFruit.tech1.hungerCost || 15, desc: 'Técnica especial da fruta' }
                        ];
                    }
                } catch(e) { console.error(e); }
            }

            const setEl = (id, val) => {
                const el = document.getElementById(id);
                if(el && val !== undefined && val !== null) el.value = val;
            };

            setEl('char-name', character.name);
            setEl('char-title', character.title);
            setEl('char-faction', character.faction);
            setEl('char-bounty', character.bounty);
            setEl('char-notes', character.notes || '');

            if(character.hp) {
                setEl('hp-current', character.hp.current);
                setEl('hp-max', character.hp.max);
            }
            if(character.energy) {
                setEl('energy-current', character.energy.current);
                setEl('energy-max', character.energy.max);
            }
            if(character.hunger) {
                setEl('hunger-current', character.hunger.current);
                setEl('hunger-max', character.hunger.max || 100);
            }
            if(character.sleep) {
                setEl('sleep-current', character.sleep.current);
            }

            if(character.stats) {
                setEl('stat-vontade', character.stats.vontade);
                setEl('stat-carisma', character.stats.carisma);
                setEl('stat-ataquenormal', character.stats.ataquenormal);
                setEl('stat-espada', character.stats.espada);
                setEl('stat-defesa', character.stats.defesa);
                setEl('stat-velocidade', character.stats.velocidade);
                setEl('stat-corrida', character.stats.corrida);
            }

            if(character.haki) {
                setEl('haki-obs-level', character.haki.obsLevel || '0');
                setEl('haki-arm-level', character.haki.armLevel || '0');
                setEl('haki-con-level', character.haki.conLevel || '0');
            }

            if(character.devilFruit) {
                setEl('df-name', character.devilFruit.name || '');
                setEl('df-type', character.devilFruit.type || 'Paramecia');
                setEl('df-awakening', character.devilFruit.awakening || 'Normal');
                renderDevilFruitTechniques();
            }

            if(character.photo) {
                const imgEl = document.getElementById('character-img');
                if(imgEl) imgEl.src = character.photo;
            }
        }

        function updateVitalBars() {
            const hpCur = parseInt(document.getElementById('hp-current').value) || 0;
            const hpMax = parseInt(document.getElementById('hp-max').value) || 100;
            const hpFill = document.getElementById('hp-bar-fill');
            if(hpFill) hpFill.style.width = Math.max(0, Math.min(100, (hpCur / hpMax) * 100)) + '%';

            const enCur = parseInt(document.getElementById('energy-current').value) || 0;
            const enMax = parseInt(document.getElementById('energy-max').value) || 100;
            const enFill = document.getElementById('energy-bar-fill');
            if(enFill) enFill.style.width = Math.max(0, Math.min(100, (enCur / enMax) * 100)) + '%';

            const hunCur = parseInt(document.getElementById('hunger-current').value) || 0;
            const hunMax = parseInt(document.getElementById('hunger-max').value) || 100;
            const hunFill = document.getElementById('hunger-bar-fill');
            if(hunFill) hunFill.style.width = Math.max(0, Math.min(100, (hunCur / hunMax) * 100)) + '%';

            const slpCur = parseInt(document.getElementById('sleep-current').value) || 0;
            const slpFill = document.getElementById('sleep-bar-fill');
            if(slpFill) slpFill.style.width = Math.max(0, Math.min(100, slpCur)) + '%';
        }

        function modifyStat(elementId, amount) {
            const el = document.getElementById(elementId);
            if(el) {
                let current = parseInt(el.value) || 0;
                let newVal = current + amount;
                if(elementId === 'hp-current') {
                    let max = parseInt(document.getElementById('hp-max').value) || 100;
                    newVal = Math.max(0, Math.min(max, newVal));
                } else if(elementId === 'energy-current') {
                    let max = parseInt(document.getElementById('energy-max').value) || 100;
                    newVal = Math.max(0, Math.min(max, newVal));
                } else if(elementId === 'hunger-current') {
                    let max = parseInt(document.getElementById('hunger-max').value) || 100;
                    newVal = Math.max(0, Math.min(max, newVal));
                } else if(elementId === 'sleep-current') {
                    newVal = Math.max(0, Math.min(100, newVal));
                }
                el.value = newVal;
                updateVitalBars();
                saveCharacterData();
            }
        }

        function consumeFood(foodValue) {
            const hunEl = document.getElementById('hunger-current');
            const hpEl = document.getElementById('hp-current');
            const hpMaxEl = document.getElementById('hp-max');
            
            if(hunEl && hpEl && hpMaxEl) {
                let hun = parseInt(hunEl.value) || 0;
                let hp = parseInt(hpEl.value) || 0;
                let hpMax = parseInt(hpMaxEl.value) || 100;

                let newHun = Math.min(100, hun + foodValue);
                let newHp = Math.min(hpMax, hp + 20); // Comer restaura 20 HP

                hunEl.value = newHun;
                hpEl.value = newHp;
                updateVitalBars();
                saveCharacterData();
                showAlertNotification("Você comeu carne/comida saborosa! Fome aumentada e HP regenerado (+20).");
            }
        }

        function useHakiSkill(skillName, energyCost, extraDmg) {
            const enCurEl = document.getElementById('energy-current');
            if(enCurEl) {
                let enCur = parseInt(enCurEl.value) || 0;
                if(enCur < energyCost) {
                    alert("Energia insuficiente para ativar " + skillName + "!");
                    return;
                }
                enCurEl.value = enCur - energyCost;
                updateVitalBars();
                saveCharacterData();
                showAlertNotification(`Haki Ativado: ${skillName} (-${energyCost} Energia). Prontidão para o combate!`);
                switchTab('sheet');
            }
        }

        function renderDevilFruitTechniques() {
            const listContainer = document.getElementById('df-techniques-list');
            if(!listContainer) return;

            if(!character.devilFruit.techniques) {
                character.devilFruit.techniques = [];
            }

            if(character.devilFruit.techniques.length === 0) {
                listContainer.innerHTML = `<div class="text-xs text-pirateBrown/70 italic text-center py-2">Nenhuma técnica cadastrada. Clique em "Adicionar Habilidade".</div>`;
                return;
            }

            listContainer.innerHTML = character.devilFruit.techniques.map((tech, index) => `
                <div class="bg-parchment p-3 rounded border border-pirateBrown/30 space-y-2">
                    <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-2">
                        <div class="flex-1 w-full space-y-1">
                            <input type="text" id="tech-${index}-name" value="${tech.name}" oninput="saveCharacterData()" placeholder="Nome da Técnica" class="w-full bg-parchmentDark/40 border border-pirateBrown/40 rounded px-2 py-1 font-cinzel font-bold text-sm text-pirateBrown">
                            <input type="text" id="tech-${index}-desc" value="${tech.desc || ''}" oninput="saveCharacterData()" placeholder="Descrição breve da habilidade" class="w-full bg-parchmentDark/30 border border-pirateBrown/30 rounded px-2 py-0.5 text-xs text-pirateBrown/90">
                        </div>
                        <button onclick="removeDevilFruitTech(${index})" class="text-red-700 hover:text-red-900 text-xs px-2 py-1 rounded border border-red-300" title="Remover Habilidade"><i class="fa-solid fa-trash"></i></button>
                    </div>

                    <div class="flex flex-wrap items-center justify-between gap-3 pt-2 border-t border-pirateBrown/20">
                        <div class="flex items-center gap-3">
                            <div class="text-left">
                                <span class="text-[10px] font-cinzel text-red-800 block font-bold">Dano Base</span>
                                <input type="number" id="tech-${index}-dmg" value="${tech.damage || 0}" oninput="saveCharacterData()" onchange="saveCharacterData()" class="w-16 text-center bg-parchmentDark/50 border border-pirateBrown/40 rounded py-1 font-mono text-xs font-bold text-red-900">
                            </div>
                            <div class="text-left">
                                <span class="text-[10px] font-cinzel text-amber-800 block font-bold">Custo Energia</span>
                                <input type="number" id="tech-${index}-en" value="${tech.energyCost || 0}" oninput="saveCharacterData()" onchange="saveCharacterData()" class="w-16 text-center bg-parchmentDark/50 border border-pirateBrown/40 rounded py-1 font-mono text-xs font-bold">
                            </div>
                            <div class="text-left">
                                <span class="text-[10px] font-cinzel text-orange-800 block font-bold">Custo Fome</span>
                                <input type="number" id="tech-${index}-hun" value="${tech.hungerCost || 0}" oninput="saveCharacterData()" onchange="saveCharacterData()" class="w-16 text-center bg-parchmentDark/50 border border-pirateBrown/40 rounded py-1 font-mono text-xs font-bold">
                            </div>
                        </div>

                        <div class="flex items-center gap-2">
                            <button onclick="rollTechDamage('${tech.name}', ${tech.damage || 0})" class="px-3 py-1.5 bg-stone-800 hover:bg-stone-700 text-amber-300 text-xs font-cinzel rounded shadow">
                                <i class="fa-solid fa-dice-d20 mr-1"></i> Rolar Dano
                            </button>
                            <button onclick="useDevilFruitTech(${index})" class="px-3 py-1.5 bg-pirateBrown hover:bg-black text-parchment text-xs font-cinzel rounded font-bold shadow">
                                <i class="fa-solid fa-bolt mr-1"></i> Usar
                            </button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function addDevilFruitTech() {
            saveCharacterData();
            if(!character.devilFruit.techniques) character.devilFruit.techniques = [];
            character.devilFruit.techniques.push({
                name: 'Nova Técnica',
                damage: 30,
                energyCost: 15,
                hungerCost: 10,
                desc: 'Efeito especial da nova técnica.'
            });
            saveCharacterData();
            renderDevilFruitTechniques();
        }

        function removeDevilFruitTech(index) {
            saveCharacterData();
            if(character.devilFruit.techniques) {
                character.devilFruit.techniques.splice(index, 1);
                saveCharacterData();
                renderDevilFruitTechniques();
            }
        }

        function rollTechDamage(techName, baseDamage) {
            let d20 = Math.floor(Math.random() * 20) + 1;
            let totalDmg = baseDamage + d20;

            let resultHtml = `
                <div class="space-y-2">
                    <span class="text-xs font-cinzel text-amber-400 uppercase tracking-widest">Ataque: ${techName}</span>
                    <div class="font-pirate text-5xl text-pirateGold drop-shadow">${totalDmg} Dano</div>
                    <div class="text-xs text-stone-300 font-mono">Dano Base: ${baseDamage} + Dado D20: [${d20}]</div>
                </div>
            `;
            switchTab('dice');
            const container = document.getElementById('dice-result-container');
            if(container) container.innerHTML = resultHtml;

            let historyItem = `[${new Date().toLocaleTimeString()}] Ataque ${techName} ➔ <strong class="text-amber-400">${totalDmg} Dano</strong> (Base: ${baseDamage} + D20: ${d20})`;
            diceHistory.unshift(historyItem);
            renderDiceHistory();
        }

        function useDevilFruitTech(index) {
            saveCharacterData();
            const tech = character.devilFruit.techniques[index];
            if(!tech) return;

            const enCurEl = document.getElementById('energy-current');
            const hunCurEl = document.getElementById('hunger-current');

            if(enCurEl && hunCurEl) {
                let enCur = parseInt(enCurEl.value) || 0;
                let hunCur = parseInt(hunCurEl.value) || 0;

                if(enCur < tech.energyCost) {
                    alert("Energia insuficiente para usar a técnica " + tech.name + "!");
                    return;
                }
                if(hunCur < tech.hungerCost) {
                    alert("Você está com muita fome e sem energia suficiente para esta técnica! Coma algo.");
                    return;
                }

                enCurEl.value = enCur - tech.energyCost;
                hunCurEl.value = hunCur - tech.hungerCost;
                updateVitalBars();
                saveCharacterData();

                showAlertNotification(`Técnica usada: ${tech.name} (-${tech.energyCost} Energia, -${tech.hungerCost} Fome). Dano base: ${tech.damage}!`);
                switchTab('sheet');
            }
        }

        function handleImageUpload(event) {
            const file = event.target.files[0];
            if(file) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    character.photo = e.target.result;
                    const imgEl = document.getElementById('character-img');
                    if(imgEl) imgEl.src = character.photo;
                    saveCharacterData();
                }
                reader.readAsDataURL(file);
            }
        }

        function selectDice(sides) {
            activeDice = sides;
            const display = document.getElementById('current-dice-display');
            if(display) display.innerText = 'D' + sides;
        }

        function executeCustomRoll() {
            const countEl = document.getElementById('dice-count');
            const modEl = document.getElementById('dice-modifier');
            const count = countEl ? parseInt(countEl.value) || 1 : 1;
            const mod = modEl ? parseInt(modEl.value) || 0 : 0;
            
            let rolls = [];
            let total = 0;
            for(let i = 0; i < count; i++) {
                let r = Math.floor(Math.random() * activeDice) + 1;
                rolls.push(r);
                total += r;
            }
            let finalResult = total + mod;

            let resultHtml = `
                <div class="space-y-2">
                    <span class="text-xs font-cinzel text-amber-400 uppercase tracking-widest">Resultado da Rolagem (${count}D${activeDice} ${mod >= 0 ? '+' : ''}${mod})</span>
                    <div class="font-pirate text-5xl text-pirateGold drop-shadow">${finalResult}</div>
                    <div class="text-xs text-stone-300 font-mono">Dados: [${rolls.join(', ')}] ${mod !== 0 ? (mod > 0 ? '+ ' + mod : '- ' + Math.abs(mod)) : ''}</div>
                </div>
            `;
            const container = document.getElementById('dice-result-container');
            if(container) container.innerHTML = resultHtml;

            let historyItem = `[${new Date().toLocaleTimeString()}] Rolou ${count}D${activeDice}${mod !== 0 ? (mod > 0 ? '+' + mod : mod) : ''} ➔ Resultado: <strong class="text-amber-400">${finalResult}</strong> (Sorteio: ${rolls.join(', ')})`;
            diceHistory.unshift(historyItem);
            if(diceHistory.length > 20) diceHistory.pop();
            renderDiceHistory();
        }

        function rollAttribute(attrName, elementId) {
            const attrEl = document.getElementById(elementId);
            const attrVal = attrEl ? parseInt(attrEl.value) || 0 : 0;
            let d20 = Math.floor(Math.random() * 20) + 1;
            let total = d20 + attrVal;

            let resultHtml = `
                <div class="space-y-2">
                    <span class="text-xs font-cinzel text-amber-400 uppercase tracking-widest">Teste de ${attrName} (D20 + ${attrVal})</span>
                    <div class="font-pirate text-5xl text-pirateGold drop-shadow">${total}</div>
                    <div class="text-xs text-stone-300 font-mono">Dado D20: [${d20}] + Atributo: ${attrVal}</div>
                </div>
            `;
            switchTab('dice');
            const container = document.getElementById('dice-result-container');
            if(container) container.innerHTML = resultHtml;

            let historyItem = `[${new Date().toLocaleTimeString()}] Teste de ${attrName} ➔ <strong class="text-amber-400">${total}</strong> (D20: ${d20} + ${attrVal})`;
            diceHistory.unshift(historyItem);
            renderDiceHistory();
        }

        function renderDiceHistory() {
            const container = document.getElementById('dice-history');
            if(container) {
                if(diceHistory.length === 0) {
                    container.innerHTML = `<div class="text-stone-500 italic">Nenhuma rolagem recente.</div>`;
                    return;
                }
                container.innerHTML = diceHistory.map(item => `<div class="border-b border-stone-800 pb-1">${item}</div>`).join('');
            }
        }

        function clearDiceHistory() {
            diceHistory = [];
            renderDiceHistory();
        }

        function switchMasterTab(subTab) {
            const subPlayers = document.getElementById('master-sub-players');
            const subLogs = document.getElementById('master-sub-logs');
            const btnPlayers = document.getElementById('master-tab-players-btn');
            const btnLogs = document.getElementById('master-tab-logs-btn');

            if(subPlayers) subPlayers.classList.add('hidden');
            if(subLogs) subLogs.classList.add('hidden');
            if(btnPlayers) btnPlayers.className = "px-4 py-2 bg-stone-900 text-stone-400 font-cinzel text-sm rounded-t border-t border-x border-stone-800";
            if(btnLogs) btnLogs.className = "px-4 py-2 bg-stone-900 text-stone-400 font-cinzel text-sm rounded-t border-t border-x border-stone-800";

            if(subTab === 'players' && subPlayers && btnPlayers) {
                subPlayers.classList.remove('hidden');
                btnPlayers.className = "px-4 py-2 bg-amber-900 text-amber-200 font-cinzel font-bold text-sm rounded-t border-t border-x border-amber-700";
            } else if(subTab === 'logs' && subLogs && btnLogs) {
                subLogs.classList.remove('hidden');
                btnLogs.className = "px-4 py-2 bg-amber-900 text-amber-200 font-cinzel font-bold text-sm rounded-t border-t border-x border-amber-700";
            }
        }

        function loadMasterPlayers() {
            const container = document.getElementById('master-players-list');
            if(container) {
                container.innerHTML = `
                    <div class="bg-stone-900 p-4 rounded-lg border border-amber-700/60 shadow-md space-y-4">
                        <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-3 border-b border-stone-800 pb-3">
                            <div class="flex items-center gap-3">
                                <img src="${character.photo}" class="w-12 h-12 rounded object-cover border border-amber-600" onerror="this.src='https://placehold.co/100x100/2c1e11/f4ebd0?text=P'">
                                <div>
                                    <h4 class="font-cinzel font-bold text-lg text-amber-300">${character.name} <span class="text-xs font-normal text-stone-400">(${character.faction})</span></h4>
                                    <p class="text-xs text-amber-200/70 font-mono">Título: ${character.title} | Akuma No Mi: ${character.devilFruit.name}</p>
                                </div>
                            </div>
                            <div class="flex items-center gap-2">
                                <span class="px-2 py-1 bg-amber-950 text-amber-400 font-mono text-xs rounded border border-amber-800">ID: ${character.id}</span>
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-3 text-xs">
                            <div class="bg-stone-950 p-3 rounded border border-stone-800">
                                <span class="font-cinzel text-red-400 font-bold block mb-1">HP Atual: ${character.hp.current} / ${character.hp.max}</span>
                                <div class="flex gap-1 mt-2">
                                    <button onclick="masterModifyStat('hp', -10)" class="flex-1 bg-red-900 hover:bg-red-800 text-white py-1 rounded">-10</button>
                                    <button onclick="masterModifyStat('hp', 10)" class="flex-1 bg-emerald-800 hover:bg-emerald-700 text-white py-1 rounded">+10</button>
                                </div>
                            </div>

                            <div class="bg-stone-950 p-3 rounded border border-stone-800">
                                <span class="font-cinzel text-amber-400 font-bold block mb-1">Energia: ${character.energy.current} / ${character.energy.max}</span>
                                <div class="flex gap-1 mt-2">
                                    <button onclick="masterModifyStat('energy', -15)" class="flex-1 bg-amber-900 hover:bg-amber-800 text-white py-1 rounded">-15</button>
                                    <button onclick="masterModifyStat('energy', 15)" class="flex-1 bg-emerald-800 hover:bg-emerald-700 text-white py-1 rounded">+15</button>
                                </div>
                            </div>

                            <div class="bg-stone-950 p-3 rounded border border-stone-800">
                                <span class="font-cinzel text-orange-400 font-bold block mb-1">Fome: ${character.hunger.current}</span>
                                <div class="flex gap-1 mt-2">
                                    <button onclick="masterModifyStat('hunger', -10)" class="flex-1 bg-emerald-800 hover:bg-emerald-700 text-white py-1 rounded">-10</button>
                                    <button onclick="masterModifyStat('hunger', 10)" class="flex-1 bg-orange-900 hover:bg-orange-800 text-white py-1 rounded">+10</button>
                                </div>
                            </div>

                            <div class="bg-stone-950 p-3 rounded border border-stone-800">
                                <span class="font-cinzel text-indigo-400 font-bold block mb-1">Sono: ${character.sleep.current}</span>
                                <div class="flex gap-1 mt-2">
                                    <button onclick="masterModifyStat('sleep', -15)" class="flex-1 bg-emerald-800 hover:bg-emerald-700 text-white py-1 rounded">-15</button>
                                    <button onclick="masterModifyStat('sleep', 15)" class="flex-1 bg-indigo-900 hover:bg-indigo-800 text-white py-1 rounded">+15</button>
                                </div>
                            </div>
                        </div>
                    </div>
                `;
            }
        }

        function masterModifyStat(type, amount) {
            if(type === 'hp') {
                character.hp.current = Math.max(0, Math.min(character.hp.max, character.hp.current + amount));
                const hpEl = document.getElementById('hp-current');
                if(hpEl) hpEl.value = character.hp.current;
                saveCharacterData(true, `HP de ${character.name} alterado em ${amount > 0 ? '+' + amount : amount}`);
            } else if(type === 'energy') {
                character.energy.current = Math.max(0, Math.min(character.energy.max, character.energy.current + amount));
                const enEl = document.getElementById('energy-current');
                if(enEl) enEl.value = character.energy.current;
                saveCharacterData(true, `Energia de ${character.name} alterada em ${amount > 0 ? '+' + amount : amount}`);
            } else if(type === 'hunger') {
                character.hunger.current = Math.max(0, Math.min(100, character.hunger.current + amount));
                const hunEl = document.getElementById('hunger-current');
                if(hunEl) hunEl.value = character.hunger.current;
                saveCharacterData(true, `Fome de ${character.name} alterada em ${amount > 0 ? '+' + amount : amount}`);
            } else if(type === 'sleep') {
                character.sleep.current = Math.max(0, Math.min(100, character.sleep.current + amount));
                const slpEl = document.getElementById('sleep-current');
                if(slpEl) slpEl.value = character.sleep.current;
                saveCharacterData(true, `Sono de ${character.name} alterado em ${amount > 0 ? '+' + amount : amount}`);
            }

            loadMasterPlayers();
            showAlertNotification("Mestre alterou estatística de " + character.name);
        }

        function addMasterLog(text) {
            const timestamp = new Date().toLocaleTimeString();
            const logEntry = `[${timestamp}] ${text}`;
            masterLogs.unshift(logEntry);
            if(masterLogs.length > 50) masterLogs.pop();
            
            saveMasterData();
            renderLogs();

            unreadLogsCount++;
            const badge = document.getElementById('master-badge');
            if(badge) {
                badge.innerText = unreadLogsCount;
                badge.classList.remove('hidden');
            }
        }

        function renderLogs() {
            const container = document.getElementById('master-logs-list');
            const countBadge = document.getElementById('log-count-badge');
            if(countBadge) countBadge.innerText = masterLogs.length;

            if(container) {
                if(masterLogs.length === 0) {
                    container.innerHTML = `<div class="text-stone-500 italic">Nenhum registro de alteração recente.</div>`;
                    return;
                }
                container.innerHTML = masterLogs.map(log => `<div class="border-b border-stone-900 pb-1 text-amber-200/90">${log}</div>`).join('');
            }
        }

        function clearMasterLogs() {
            masterLogs = [];
            saveMasterData();
            renderLogs();
        }

        function saveMasterData() {
            localStorage.setItem('onepiece_rpg_logs', JSON.stringify(masterLogs));
        }

        function loadMasterData() {
            const savedLogs = localStorage.getItem('onepiece_rpg_logs');
            if(savedLogs) {
                try {
                    masterLogs = JSON.parse(savedLogs);
                } catch(e) {}
            }
            renderLogs();
        }

        function showAlertNotification(msg) {
            const alertBox = document.getElementById('character-alerts');
            const latestLog = document.getElementById('latest-log-text');
            if(alertBox && latestLog) {
                latestLog.innerText = msg;
                alertBox.classList.remove('hidden');
            }
        }

        function dismissAlert() {
            const alertBox = document.getElementById('character-alerts');
            if(alertBox) alertBox.classList.add('hidden');
        }

        function openModal(id) {
            if(id === 'export-modal') {
                const area = document.getElementById('export-json-area');
                if(area) area.value = JSON.stringify(character, null, 2);
            }
            const modal = document.getElementById(id);
            if(modal) modal.classList.remove('hidden');
        }

        function closeModal(id) {
            const modal = document.getElementById(id);
            if(modal) modal.classList.add('hidden');
        }

        function copyCharacterJSON() {
            const area = document.getElementById('export-json-area');
            if(area) {
                area.select();
                document.execCommand('copy');
                alert("Código JSON da ficha copiado com sucesso!");
            }
        }

        function importCharacterJSON() {
            const area = document.getElementById('export-json-area');
            if(area) {
                try {
                    const parsed = JSON.parse(area.value);
                    character = parsed;
                    localStorage.setItem('onepiece_rpg_char', JSON.stringify(character));
                    loadCharacterData();
                    closeModal('export-modal');
                    alert("Ficha importada com sucesso!");
                } catch(e) {
                    alert("Erro ao importar JSON. Verifique a formatação do código.");
                }
            }
        }
    </script>
</body>
</html>
