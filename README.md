# calistenia-militar-
<!-- Chosen Palette: Warm Gray, White, Bright Teal -->
<!-- Application Structure Plan: Dashboard/Planner View with Thematic Navigation. The structure is built around three main tabs: 1) Resumen General (Key stats, rules), 2) Mi Calendario (The core interactive daily planner, allowing users to click a day to see the full routine, sets, and reps), and 3) Análisis de Progresión (Visualizations of training volume and split). This structure is chosen because the primary user goal is action ("What do I do today?"), which is best served by the interactive calendar, followed by contextual data analysis for understanding the program's intensity. -->
<!-- Visualization & Content Choices: Summary Stats (HTML Cards) for quick consumption; Weekly Schedule (HTML Grid/Buttons) for organization, interaction: click-to-show-details; Doughnut Chart (Chart.js Canvas) for comparing the training split (Push/Pull/Legs/Core); Line Chart (Chart.js Canvas) for showing the 4-week Progressive Overload (Change/Trend). All charts are responsive and constrained to specific container dimensions (max-width/height) to ensure stability and no overflow. NO SVG graphics used. NO Mermaid JS used. -->
<!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Operación Fuego Cruzado: Tu Plan de Calistenia</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.2/dist/chart.umd.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-color: #00bcd4; /* Bright Teal */
            --text-color: #1f2937; /* Dark Gray */
            --bg-color: #f7f7f7; /* Warm Gray */
        }
        body { font-family: 'Inter', sans-serif; background-color: var(--bg-color); color: var(--text-color); }
        .chart-container { position: relative; width: 100%; max-width: 650px; margin-left: auto; margin-right: auto; height: 320px; max-height: 400px; padding: 10px; }
        @media (min-width: 768px) { .chart-container { height: 350px; } }
        .tab-button.active { background-color: var(--primary-color); color: white; }
        .tab-button:not(.active):hover { background-color: #e0f7fa; }
        .nav-link.active { border-left: 4px solid var(--primary-color); color: var(--primary-color); font-weight: 600; }
        .daily-card:hover { transform: translateY(-3px); box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -2px rgba(0, 0, 0, 0.06); }
        .exercise-list li { margin-bottom: 8px; padding-left: 10px; border-left: 3px solid #e2e8f0; }
    </style>
</head>
<body class="min-h-screen antialiased">

    <!-- Mobile Navigation Toggle -->
    <div id="mobile-menu-toggle" class="md:hidden p-4 bg-white shadow-lg fixed top-0 left-0 z-50 w-full flex justify-between items-center rounded-b-xl">
        <h1 class="text-xl font-extrabold text-cyan-600">Fuego Cruzado</h1>
        <button class="text-gray-800 focus:outline-none">
            <span class="text-2xl">&#x2261;</span>
        </button>
    </div>

    <div class="flex pt-16 md:pt-0">
        
        <!-- Sidebar Navigation (Hidden on mobile by default) -->
        <aside id="sidebar" class="fixed inset-y-0 left-0 transform -translate-x-full md:translate-x-0 transition-transform duration-200 ease-in-out bg-white w-64 p-6 shadow-2xl md:shadow-none z-40 flex flex-col rounded-r-2xl md:rounded-r-none">
            <h2 class="text-3xl font-extrabold text-cyan-500 mb-8 mt-4 hidden md:block">Operación Fuego Cruzado</h2>
            
            <div class="flex flex-col space-y-2">
                <a href="#" class="nav-link p-3 rounded-lg text-gray-600 hover:bg-gray-100 transition duration-150" data-section="resumen">
                    &#x1F4CB; Resumen General
                </a>
                <a href="#" class="nav-link p-3 rounded-lg text-gray-600 hover:bg-gray-100 transition duration-150 active" data-section="calendario">
                    &#x1F4C5; Mi Calendario Diario
                </a>
                <a href="#" class="nav-link p-3 rounded-lg text-gray-600 hover:bg-gray-100 transition duration-150" data-section="analisis">
                    &#x1F4CA; Análisis de Progresión
                </a>
            </div>
            
            <div class="mt-auto pt-6 border-t border-gray-100">
                <p class="text-xs text-gray-500">Objetivo: -10kg Grasa / +Músculo</p>
                <p class="text-xs text-gray-500 mt-1">Duración: 30 Días (4 Semanas)</p>
            </div>
        </aside>

        <!-- Main Content Area -->
        <main class="flex-1 md:ml-64 p-4 md:p-10 transition-all duration-200">
            <div class="max-w-6xl mx-auto">

                <!-- Dynamic Today Banner (Hidden on mobile due to fixed header) -->
                <div class="hidden md:flex justify-between items-center mb-8 bg-white p-6 rounded-xl shadow-md border-b-4 border-cyan-500">
                    <div>
                        <h1 class="text-3xl font-bold">¡Bienvenido, Cadete!</h1>
                        <p id="daily-status" class="text-gray-600 mt-1">Hoy es el **Día de la Semana**, y tu enfoque es **Día X de 30**.</p>
                    </div>
                    <span class="text-5xl text-cyan-500">&#x26A1;</span>
                </div>

                <!-- Resumen General Section -->
                <section id="resumen" class="content-section hidden">
                    <h2 class="text-3xl font-extrabold mb-4 text-gray-800">1. Resumen General del Plan</h2>
                    <p class="text-gray-600 mb-8">Esta sección resume la filosofía, las métricas clave y las reglas inquebrantables de la "Operación Fuego Cruzado". Comprender estos puntos es crucial para el éxito del programa de 30 días.</p>
                    
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
                        <div class="bg-white p-6 rounded-xl shadow-lg border-b-2 border-green-500">
                            <p class="text-sm font-medium text-gray-500">Días de Entrenamiento</p>
                            <p class="text-4xl font-extrabold mt-1 text-gray-800">6 / Semana</p>
                            <p class="text-xs text-gray-400">Alta frecuencia para impacto metabólico.</p>
                        </div>
                        <div class="bg-white p-6 rounded-xl shadow-lg border-b-2 border-yellow-500">
                            <p class="text-sm font-medium text-gray-500">Días de Descanso Activo</p>
                            <p class="text-4xl font-extrabold mt-1 text-gray-800">2 / Semana</p>
                            <p class="text-xs text-gray-400">Mejora la recuperación y quema de grasa.</p>
                        </div>
                        <div class="bg-white p-6 rounded-xl shadow-lg border-b-2 border-red-500">
                            <p class="text-sm font-medium text-gray-500">Ritmo Clave (Control)</p>
                            <p class="text-4xl font-extrabold mt-1 text-gray-800">3 Segundos</p>
                            <p class="text-xs text-gray-400">Fase de descenso lenta (Sentadillas/Zancadas).</p>
                        </div>
                    </div>

                    <div class="bg-white p-8 rounded-xl shadow-lg">
                        <h3 class="text-2xl font-bold mb-4 text-cyan-600">&#x1F6A9; Reglas Inquebrantables para el Éxito</h3>
                        <ul class="space-y-4 text-gray-700">
                            <li class="flex items-start">
                                <span class="text-cyan-500 font-bold mr-3 text-xl">&#x2714;</span>
                                <div>
                                    <p class="font-semibold">Progresión Constante:</p>
                                    <p class="text-sm">Cada semana aumenta la intensidad o el volumen (más sets, más reps o menos descanso). **¡Nunca te estanques!**</p>
                                </div>
                            </li>
                            <li class="flex items-start">
                                <span class="text-cyan-500 font-bold mr-3 text-xl">&#x2714;</span>
                                <div>
                                    <p class="font-semibold">Forma Perfecta (3 Segundos):</p>
                                    <p class="text-sm">En ejercicios de tren inferior, el descenso debe ser de 3 segundos para maximizar el tiempo bajo tensión y prevenir lesiones.</p>
                                </div>
                            </li>
                            <li class="flex items-start">
                                <span class="text-cyan-500 font-bold mr-3 text-xl">&#x2714;</span>
                                <div>
                                    <p class="font-semibold">Recuperación Sagrada:</p>
                                    <p class="text-sm">El Día 7 es Descanso Completo. El sueño y la nutrición son tan importantes como el entrenamiento. Respeta los descansos entre sets.</p>
                                </div>
                            </li>
                        </ul>
                    </div>

                </section>

                <!-- Calendario Diario Section -->
                <section id="calendario" class="content-section">
                    <h2 class="text-3xl font-extrabold mb-4 text-gray-800">2. Mi Calendario Diario (Semana 4)</h2>
                    <p class="text-gray-600 mb-8">Haz clic en cualquier día para cargar la rutina completa, incluyendo los objetivos de sets, repeticiones y tiempo. **Estas son las progresiones de la Semana 4 (Máxima Intensidad).**</p>

                    <!-- Day Selector (Interactive Grid) -->
                    <div class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-7 gap-3 mb-8">
                        <button class="daily-card bg-white p-4 rounded-xl shadow-md text-center border-t-4 border-cyan-500 transition duration-200" data-day-index="0">
                            <p class="font-bold">DÍA 1</p>
                            <p class="text-sm text-gray-500">Fuerza Superior</p>
                        </button>
                        <button class="daily-card bg-white p-4 rounded-xl shadow-md text-center border-t-4 border-cyan-500 transition duration-200" data-day-index="1">
                            <p class="font-bold">DÍA 2</p>
                            <p class="text-sm text-gray-500">Metabólico (HIIT)</p>
                        </button>
                        <button class="daily-card bg-white p-4 rounded-xl shadow-md text-center border-t-4 border-green-500 transition duration-200" data-day-index="2">
                            <p class="font-bold">DÍA 3</p>
                            <p class="text-sm text-gray-500">Descanso Activo</p>
                        </button>
                        <button class="daily-card bg-white p-4 rounded-xl shadow-md text-center border-t-4 border-cyan-500 transition duration-200" data-day-index="3">
                            <p class="font-bold">DÍA 4</p>
                            <p class="text-sm text-gray-500">Fuerza Inferior</p>
                        </button>
                        <button class="daily-card bg-white p-4 rounded-xl shadow-md text-center border-t-4 border-green-500 transition duration-200" data-day-index="4">
                            <p class="font-bold">DÍA 5</p>
                            <p class="text-sm text-gray-500">Descanso Activo</p>
                        </button>
                        <button class="daily-card bg-white p-4 rounded-xl shadow-md text-center border-t-4 border-cyan-500 transition duration-200" data-day-index="5">
                            <p class="font-bold">DÍA 6</p>
                            <p class="text-sm text-gray-500">Resistencia Total</p>
                        </button>
                        <button class="daily-card bg-white p-4 rounded-xl shadow-md text-center border-t-4 border-red-500 transition duration-200" data-day-index="6">
                            <p class="font-bold">DÍA 7</p>
                            <p class="text-sm text-gray-500">Descanso Completo</p>
                        </button>
                    </div>

                    <!-- Dynamic Workout Display -->
                    <div id="workout-details" class="bg-white p-8 rounded-xl shadow-2xl transition duration-300">
                        <h3 id="day-title" class="text-3xl font-extrabold mb-3 text-cyan-600">Selecciona un Día para ver la Rutina</h3>
                        <p id="day-focus" class="text-xl font-semibold mb-6 text-gray-700"></p>
                        <ul id="exercise-list" class="exercise-list space-y-4">
                            <li class="text-gray-500">Aquí aparecerá el entrenamiento completo de la Semana 4.</li>
                            <li class="text-gray-500">Elige un día de la semana arriba.</li>
                        </ul>
                    </div>
                </section>

                <!-- Análisis de Progresión Section -->
                <section id="analisis" class="content-section hidden">
                    <h2 class="text-3xl font-extrabold mb-4 text-gray-800">3. Análisis de Progresión y Volumen</h2>
                    <p class="text-gray-600 mb-8">Explora cómo el plan "Fuego Cruzado" distribuye el volumen de entrenamiento entre los grupos musculares y cómo se aplica la sobrecarga progresiva a lo largo de las cuatro semanas.</p>

                    <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                        
                        <!-- Chart 1: Training Split (Volume Distribution) -->
                        <div class="bg-white p-6 rounded-xl shadow-lg flex flex-col items-center">
                            <h3 class="text-xl font-bold mb-4 text-gray-800">Distribución de Foco Muscular (Volumen)</h3>
                            <div class="chart-container">
                                <canvas id="splitChart"></canvas>
                            </div>
                            <p class="text-sm text-gray-500 mt-4 text-center">El plan prioriza un equilibrio de Tren Superior, con énfasis en el Core y las Piernas, para una composición corporal uniforme.</p>
                        </div>
                        
                        <!-- Chart 2: Progressive Overload (Intensity Trend) -->
                        <div class="bg-white p-6 rounded-xl shadow-lg flex flex-col items-center">
                            <h3 class="text-xl font-bold mb-4 text-gray-800">Sobrecarga Progresiva (Sets Totales de Fuerza)</h3>
                            <div class="chart-container">
                                <canvas id="progressionChart"></canvas>
                            </div>
                            <p class="text-sm text-gray-500 mt-4 text-center">Se observa un aumento constante en el número de sets por semana para forzar la adaptación y el crecimiento muscular.</p>
                        </div>

                    </div>
                </section>

            </div>
        </main>
    </div>

    <script>
        const navLinks = document.querySelectorAll('.nav-link');
        const contentSections = document.querySelectorAll('.content-section');
        const dailyCards = document.querySelectorAll('.daily-card');
        const workoutDetails = document.getElementById('workout-details');
        const dayTitle = document.getElementById('day-title');
        const dayFocus = document.getElementById('day-focus');
        const exerciseList = document.getElementById('exercise-list');
        const mobileMenuToggle = document.getElementById('mobile-menu-toggle');
        const sidebar = document.getElementById('sidebar');

        // --- DATA MODEL (SEMANA 4 - MÁXIMA INTENSIDAD) ---
        const trainingData = [
            {
                day: 'DÍA 1',
                focus: 'Fuerza Bruta (Tren Superior)',
                description: 'Foco: Aumento de Fuerza | Descanso: 90 segundos entre sets',
                exercises: [
                    'Flexiones Estándar: 5 sets x 12 repeticiones',
                    'Remadas Invertidas: 5 sets x MÁXIMAS repeticiones',
                    'Flexiones en Pica (Hombros): 5 sets x 10 repeticiones',
                    'Tríceps en Silla/Suelo: 4 sets x 18 repeticiones',
                    'Plancha Alta Dinámica (Core): 4 sets x 75 segundos'
                ]
            },
            {
                day: 'DÍA 2',
                focus: 'Acondicionamiento Metabólico (HIIT)',
                description: 'Foco: Quema de Grasa | Circuito (7 Rondas Totales) | Descanso: 15s entre ejercicios, 60s entre rondas',
                exercises: [
                    'Burpees (Sin flexión): 40 segundos',
                    'Sentadilla con Salto: 40 segundos',
                    'Fondos de Core (V-Ups): 40 segundos',
                    'Escaladores: 40 segundos',
                    'Marcha del Soldado (Alta Rodilla): 40 segundos'
                ]
            },
            {
                day: 'DÍA 3',
                focus: 'Descanso Activo',
                description: '¡Recuperación es la clave! | Actividades Recomendadas:',
                exercises: [
                    'Caminata Rápida (30-45 minutos)',
                    'Estiramiento Ligero o Yoga (20 minutos)',
                    'Movilidad Articular Focalizada'
                ]
            },
            {
                day: 'DÍA 4',
                focus: 'Fuerza Bruta (Tren Inferior y Core)',
                description: 'Foco: Máximo Volumen/Estabilidad | Descanso: 60 segundos entre sets | **Ritmo 3s en descenso**',
                exercises: [
                    'Sentadilla Búlgara (por pierna): 4 sets x 12 repeticiones',
                    'Zancadas Caminando (total): 5 sets x 24 pasos',
                    'Puente de Glúteos (1 pierna): 4 sets x 20 repeticiones',
                    'Superman (Espalda Baja): 4 sets x 15 repeticiones',
                    'Abdominales Bicicleta (Core): 5 sets x 25 repeticiones'
                ]
            },
            {
                day: 'DÍA 5',
                focus: 'Descanso Activo',
                description: '¡Mantén el cuerpo en movimiento, pero sin estrés!',
                exercises: [
                    'Movilidad Articular (20 minutos)',
                    'Yoga Ligero o Foam Rolling',
                    'Paseo al Aire Libre'
                ]
            },
            {
                day: 'DÍA 6',
                focus: 'Circuito de Resistencia Total (El "Infierno")',
                description: 'Foco: Fondo Físico Militar | Formato: AMRAP (Máximas Rondas Posibles) en 15 minutos | Descanso: Máx. 45 segundos entre rondas',
                exercises: [
                    'Flexiones de Brazos: 10 repeticiones',
                    'Sentadillas: 20 repeticiones',
                    'Plancha con Toques de Hombros: 10 por brazo',
                    'Remadas Invertidas: 10 repeticiones',
                    'Burpees: 5 repeticiones'
                ]
            },
            {
                day: 'DÍA 7',
                focus: 'Descanso Completo',
                description: 'Objetivo: Recuperación total del Sistema Nervioso Central (SNC).',
                exercises: [
                    'Dormir 8+ horas.',
                    'Nutrición y rehidratación adecuadas.',
                    'CERO entrenamiento de fuerza o cardio intenso.'
                ]
            }
        ];

        // Chart Data
        const chartData = {
            split: {
                labels: ['Empuje (Pecho/Tríceps/Hombros)', 'Tracción (Espalda/Bíceps)', 'Tren Inferior', 'Core Específico', 'Metabólico (HIIT)'],
                data: [25, 15, 20, 15, 25], // % del volumen semanal total
                colors: ['#00bcd4', '#4db6ac', '#81c784', '#ffb74d', '#ff8a65']
            },
            progression: {
                labels: ['Semana 1', 'Semana 2', 'Semana 3', 'Semana 4'],
                sets: [40, 50, 65, 80], // Mock data for total strength sets (D1, D4, D6)
            }
        };

        // --- CORE FUNCTIONS ---

        function showSection(sectionId) {
            contentSections.forEach(section => {
                section.classList.add('hidden');
            });
            document.getElementById(sectionId).classList.remove('hidden');

            navLinks.forEach(link => {
                link.classList.remove('active');
            });
            document.querySelector(`.nav-link[data-section="${sectionId}"]`).classList.add('active');

            if (sectionId === 'calendario' && !document.querySelector('.daily-card.active')) {
                showDailyWorkout(0); // Show Day 1 by default when entering the calendar
            }
        }

        function showDailyWorkout(index) {
            const data = trainingData[index];
            const now = new Date();
            const dayOfWeek = ['Domingo', 'Lunes', 'Martes', 'Miércoles', 'Jueves', 'Viernes', 'Sábado'][now.getDay()];
            
            dayTitle.textContent = `${data.day}: ${data.focus}`;
            dayFocus.textContent = data.description;
            
            const listContent = data.exercises.map((item, i) => 
                `<li><span class="font-semibold text-cyan-600">${i + 1}.</span> ${item}</li>`
            ).join('');

            exerciseList.innerHTML = listContent;

            dailyCards.forEach(card => {
                card.classList.remove('active', 'border-4', 'shadow-2xl');
                card.classList.add('shadow-md');
            });
            dailyCards[index].classList.add('active', 'border-4', 'shadow-2xl');
            dailyCards[index].classList.remove('shadow-md');
            
            // Update daily status banner on desktop
            const currentDayDisplay = index + 1;
            document.getElementById('daily-status').innerHTML = `Hoy es **${dayOfWeek}**, y estás consultando el **Día ${currentDayDisplay} de 7** de la rutina.`;
        }

        function initSplitChart() {
            const ctx = document.getElementById('splitChart').getContext('2d');
            new Chart(ctx, {
                type: 'doughnut',
                data: {
                    labels: chartData.split.labels.map(l => l.match(/.{1,16}(\s|$)/g).map(s => s.trim())),
                    datasets: [{
                        label: 'Volumen (%)',
                        data: chartData.split.data,
                        backgroundColor: chartData.split.colors,
                        hoverOffset: 10
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { position: 'bottom' },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    let label = context.label || '';
                                    if (label) { label += ': '; }
                                    if (context.parsed !== null) { label += context.parsed + '%'; }
                                    return label;
                                }
                            }
                        }
                    }
                }
            });
        }

        function initProgressionChart() {
            const ctx = document.getElementById('progressionChart').getContext('2d');
            new Chart(ctx, {
                type: 'line',
                data: {
                    labels: chartData.progression.labels,
                    datasets: [{
                        label: 'Sets Totales de Fuerza (Días 1, 4, 6)',
                        data: chartData.progression.sets,
                        borderColor: '#00bcd4',
                        backgroundColor: 'rgba(0, 188, 212, 0.2)',
                        tension: 0.4,
                        fill: true,
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        y: {
                            beginAtZero: true,
                            title: { display: true, text: 'Sets Totales' }
                        },
                        x: {
                            grid: { display: false }
                        }
                    },
                    plugins: {
                        legend: { display: false },
                        tooltip: { mode: 'index', intersect: false }
                    }
                }
            });
        }

        // --- EVENT LISTENERS ---

        document.addEventListener('DOMContentLoaded', () => {
            // Initial setup
            showSection('calendario'); // Start on the most interactive section
            
            // Sidebar Navigation
            navLinks.forEach(link => {
                link.addEventListener('click', (e) => {
                    e.preventDefault();
                    const section = e.currentTarget.getAttribute('data-section');
                    showSection(section);
                });
            });

            // Daily Workout Selector
            dailyCards.forEach((card, index) => {
                card.addEventListener('click', () => {
                    showDailyWorkout(index);
                });
            });

            // Mobile Menu Toggle
            mobileMenuToggle.addEventListener('click', () => {
                sidebar.classList.toggle('-translate-x-full');
            });
            
            // Delay chart initialization until the canvas is mounted (when the tab is clicked)
            // Since we start on 'calendario', we only initialize the charts when 'analisis' is clicked.
            document.querySelector('.nav-link[data-section="analisis"]').addEventListener('click', () => {
                // Initialize charts only once
                if (!window.splitChartInitialized) {
                    initSplitChart();
                    initProgressionChart();
                    window.splitChartInitialized = true;
                }
            }, { once: true });
        });
    </script>

</body>
</html>
