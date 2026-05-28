<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ton Niveau de Discipline - Test Révélateur</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:ital@0;1&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #ffd700;
            --dark: #0a0a0a;
            --dark-light: #1a1a2e;
            --accent: #0f3460;
            --text: #e0e0e0;
            --text-muted: #999;
            --border: rgba(255, 215, 0, 0.2);
            --success: #4ade80;
            --danger: #ff6464;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 50%, #0f3460 100%);
            font-family: 'Inter', sans-serif;
            color: var(--text);
            line-height: 1.6;
            min-height: 100vh;
            padding: 40px 20px;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
        }

        .header {
            text-align: center;
            margin-bottom: 60px;
            animation: fadeInDown 0.8s ease-out;
        }

        .header h1 {
            font-family: 'Playfair Display', serif;
            font-size: 3rem;
            font-weight: 900;
            text-transform: uppercase;
            letter-spacing: 0.08em;
            margin-bottom: 15px;
            background: linear-gradient(135deg, #ffd700 0%, #ffed4e 50%, #c9a961 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .header p {
            font-size: 1.1rem;
            color: var(--text-muted);
            margin-bottom: 10px;
        }

        .header-desc {
            font-size: 0.95rem;
            color: var(--text-muted);
            font-style: italic;
        }

        /* Quiz Section */
        .quiz-container {
            background: rgba(255, 255, 255, 0.02);
            border: 1px solid var(--border);
            padding: 50px;
            border-radius: 4px;
            margin-bottom: 30px;
        }

        .question-container {
            margin-bottom: 50px;
            animation: fadeIn 0.5s ease-out;
        }

        .question-container.hidden {
            display: none;
        }

        .question-number {
            font-family: 'JetBrains Mono', monospace;
            font-size: 0.8rem;
            color: var(--primary);
            text-transform: uppercase;
            letter-spacing: 0.2em;
            margin-bottom: 15px;
        }

        .question-text {
            font-size: 1.2rem;
            font-weight: 600;
            margin-bottom: 25px;
            color: var(--text);
        }

        .options {
            display: grid;
            grid-template-columns: 1fr;
            gap: 15px;
        }

        .option {
            background: rgba(255, 215, 0, 0.05);
            border: 2px solid rgba(255, 215, 0, 0.2);
            padding: 20px;
            border-radius: 4px;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .option:hover {
            background: rgba(255, 215, 0, 0.1);
            border-color: rgba(255, 215, 0, 0.4);
            transform: translateX(5px);
        }

        .option input[type="radio"] {
            position: absolute;
            opacity: 0;
            cursor: pointer;
        }

        .option input[type="radio"]:checked + .option-content {
            color: var(--primary);
            font-weight: 600;
        }

        .option.selected {
            background: rgba(255, 215, 0, 0.15);
            border-color: var(--primary);
            box-shadow: 0 0 20px rgba(255, 215, 0, 0.2);
        }

        .option-label {
            display: block;
            padding: 0;
            cursor: pointer;
        }

        .option-content {
            padding-left: 30px;
            transition: color 0.3s ease;
        }

        .option-content::before {
            content: '○';
            position: absolute;
            left: 20px;
            font-size: 1.3rem;
            color: var(--text-muted);
        }

        .option input[type="radio"]:checked + .option-content::before {
            content: '●';
            color: var(--primary);
        }

        .progress-bar {
            width: 100%;
            height: 6px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 3px;
            margin-bottom: 40px;
            overflow: hidden;
        }

        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, var(--primary), #ffed4e);
            width: 0%;
            transition: width 0.3s ease;
        }

        .button-group {
            display: flex;
            gap: 15px;
            justify-content: center;
            margin-top: 40px;
        }

        .btn {
            padding: 14px 35px;
            border: 2px solid var(--primary);
            background: transparent;
            color: var(--primary);
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            letter-spacing: 0.05em;
            font-size: 0.95rem;
        }

        .btn:hover {
            background: var(--primary);
            color: var(--dark);
        }

        .btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        .btn-secondary {
            border-color: var(--text-muted);
            color: var(--text-muted);
        }

        .btn-secondary:hover {
            background: var(--text-muted);
            color: var(--dark);
        }

        /* Results Section */
        .results-container {
            display: none;
            animation: fadeIn 0.8s ease-out;
        }

        .results-container.show {
            display: block;
        }

        .archetype-card {
            background: linear-gradient(135deg, rgba(255, 215, 0, 0.1), rgba(255, 215, 0, 0.02));
            border: 2px solid var(--primary);
            padding: 50px;
            border-radius: 4px;
            text-align: center;
            margin-bottom: 40px;
        }

        .archetype-icon {
            font-size: 4rem;
            margin-bottom: 20px;
        }

        .archetype-name {
            font-family: 'Playfair Display', serif;
            font-size: 2.2rem;
            font-weight: 900;
            text-transform: uppercase;
            letter-spacing: 0.08em;
            margin-bottom: 15px;
            color: var(--primary);
        }

        .archetype-subtitle {
            font-size: 1.1rem;
            color: var(--text-muted);
            margin-bottom: 25px;
            font-style: italic;
        }

        .score-display {
            font-size: 3rem;
            font-weight: 900;
            color: var(--primary);
            margin: 30px 0;
            font-family: 'JetBrains Mono', monospace;
        }

        .score-label {
            color: var(--text-muted);
            font-size: 0.95rem;
        }

        .archetype-description {
            background: rgba(255, 255, 255, 0.02);
            border-left: 4px solid var(--primary);
            padding: 25px;
            margin: 30px 0;
            border-radius: 2px;
            line-height: 1.8;
        }

        .strengths {
            background: rgba(74, 222, 128, 0.08);
            border: 2px solid rgba(74, 222, 128, 0.3);
            border-left: 4px solid #4ade80;
            padding: 25px;
            margin: 20px 0;
            border-radius: 2px;
        }

        .strengths h4 {
            color: #4ade80;
            margin-bottom: 15px;
            text-transform: uppercase;
            letter-spacing: 0.08em;
            font-size: 0.95rem;
        }

        .strengths ul {
            list-style: none;
            padding: 0;
        }

        .strengths li {
            margin-bottom: 10px;
            padding-left: 20px;
            position: relative;
        }

        .strengths li::before {
            content: '✓';
            position: absolute;
            left: 0;
            color: #4ade80;
            font-weight: bold;
        }

        .weaknesses {
            background: rgba(255, 100, 100, 0.08);
            border: 2px solid rgba(255, 100, 100, 0.3);
            border-left: 4px solid #ff6464;
            padding: 25px;
            margin: 20px 0;
            border-radius: 2px;
        }

        .weaknesses h4 {
            color: #ff6464;
            margin-bottom: 15px;
            text-transform: uppercase;
            letter-spacing: 0.08em;
            font-size: 0.95rem;
        }

        .weaknesses ul {
            list-style: none;
            padding: 0;
        }

        .weaknesses li {
            margin-bottom: 10px;
            padding-left: 20px;
            position: relative;
        }

        .weaknesses li::before {
            content: '⚠';
            position: absolute;
            left: 0;
            color: #ff6464;
        }

        .recommendations {
            background: rgba(79, 193, 233, 0.08);
            border: 2px solid rgba(79, 193, 233, 0.3);
            border-left: 4px solid #4fc1e9;
            padding: 25px;
            margin: 20px 0;
            border-radius: 2px;
        }

        .recommendations h4 {
            color: #4fc1e9;
            margin-bottom: 15px;
            text-transform: uppercase;
            letter-spacing: 0.08em;
            font-size: 0.95rem;
        }

        .recommendations ol {
            padding-left: 20px;
        }

        .recommendations li {
            margin-bottom: 12px;
            line-height: 1.6;
        }

        .challenge {
            background: rgba(255, 215, 0, 0.08);
            border: 2px dashed var(--primary);
            padding: 25px;
            margin: 20px 0;
            border-radius: 2px;
            text-align: center;
        }

        .challenge h4 {
            color: var(--primary);
            margin-bottom: 15px;
            text-transform: uppercase;
            letter-spacing: 0.08em;
            font-size: 0.95rem;
        }

        .challenge p {
            font-size: 1.05rem;
            margin-bottom: 10px;
        }

        .challenge-text {
            color: var(--primary);
            font-weight: 700;
            font-size: 1.1rem;
        }

        .retry-btn {
            margin-top: 40px;
            padding: 16px 40px;
            border: 2px solid var(--primary);
            background: var(--primary);
            color: var(--dark);
            font-weight: 700;
            cursor: pointer;
            font-size: 1rem;
            letter-spacing: 0.05em;
            transition: all 0.3s ease;
        }

        .retry-btn:hover {
            background: transparent;
            color: var(--primary);
        }

        .progress-text {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
            font-size: 0.9rem;
            color: var(--text-muted);
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @media (max-width: 768px) {
            .header h1 {
                font-size: 2rem;
            }
            
            .quiz-container {
                padding: 30px 20px;
            }

            .archetype-card {
                padding: 30px 20px;
            }

            .archetype-icon {
                font-size: 3rem;
            }

            .archetype-name {
                font-size: 1.6rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>Ton Niveau de Discipline</h1>
            <p>Test Révélateur d'Identité</p>
            <p class="header-desc">Découvre où tu es vraiment et comment progresser</p>
        </div>

        <!-- Quiz Section -->
        <div class="quiz-container" id="quizSection">
            <div class="progress-text">
                <span id="currentQuestion">Question 1</span>
                <span id="totalQuestions">sur 15</span>
            </div>

            <div class="progress-bar">
                <div class="progress-fill" id="progressFill"></div>
            </div>

            <!-- Questions will be inserted here by JavaScript -->
            <div id="questionsContainer"></div>

            <div class="button-group">
                <button class="btn btn-secondary" id="prevBtn" onclick="previousQuestion()" disabled>← Précédent</button>
                <button class="btn" id="nextBtn" onclick="nextQuestion()">Suivant →</button>
            </div>
        </div>

        <!-- Results Section -->
        <div class="results-container" id="resultsSection">
            <div class="archetype-card">
                <div class="archetype-icon" id="archetypeIcon"></div>
                <div class="archetype-name" id="archetypeName"></div>
                <div class="archetype-subtitle" id="archetypeSubtitle"></div>
                <div class="score-label">Ton Score</div>
                <div class="score-display" id="scoreDisplay"></div>
            </div>

            <div class="archetype-description" id="archetypeDescription"></div>

            <div class="strengths" id="strengthsSection"></div>
            <div class="weaknesses" id="weaknessesSection"></div>
            <div class="recommendations" id="recommendationsSection"></div>
            <div class="challenge" id="challengeSection"></div>

            <div style="text-align: center;">
                <button class="retry-btn" onclick="resetQuiz()">Reprendre le Test</button>
            </div>
        </div>
    </div>

    <script>
        // Questions
        const questions = [
            {
                question: "À quelle heure tu te réveilles normalement?",
                options: [
                    { text: "Avant 6h du matin (je contrôle mon matin)", points: 4 },
                    { text: "Entre 6h et 8h (assez tôt)", points: 3 },
                    { text: "Entre 8h et 10h (normal)", points: 2 },
                    { text: "Après 10h (je dors tard)", points: 1 }
                ]
            },
            {
                question: "Combien d'heures tu dors par nuit en moyenne?",
                options: [
                    { text: "7-9 heures (optimal)", points: 4 },
                    { text: "6-7 heures (correct)", points: 3 },
                    { text: "5-6 heures (pas assez)", points: 2 },
                    { text: "Moins de 5 heures (maudit)", points: 1 }
                ]
            },
            {
                question: "Avant de faire quelque chose d'important, tu fais quoi?",
                options: [
                    { text: "Je médite/prie et je me prépare mentalement", points: 4 },
                    { text: "Je bois de l'eau et j'organise mon space", points: 3 },
                    { text: "Je checke juste rapidement mon téléphone", points: 2 },
                    { text: "Je scroll TikTok pendant 30min avant de commencer", points: 1 }
                ]
            },
            {
                question: "Combien de temps tu peux te concentrer sans distraction?",
                options: [
                    { text: "2+ heures facilement", points: 4 },
                    { text: "1-2 heures sans problème", points: 3 },
                    { text: "30-60 minutes maximum", points: 2 },
                    { text: "Moins de 30 minutes", points: 1 }
                ]
            },
            {
                question: "Ton téléphone, combien de temps par jour?",
                options: [
                    { text: "Moins de 30 minutes (je le contrôle)", points: 4 },
                    { text: "30min-1h (correct)", points: 3 },
                    { text: "2-4 heures (beaucoup)", points: 2 },
                    { text: "5+ heures (c'est fou)", points: 1 }
                ]
            },
            {
                question: "Tu as une routine matinale régulière?",
                options: [
                    { text: "Oui, très strict (même chose chaque jour)", points: 4 },
                    { text: "Presque (85% du temps)", points: 3 },
                    { text: "Des fois (50% du temps)", points: 2 },
                    { text: "Non, j'improvise chaque jour", points: 1 }
                ]
            },
            {
                question: "Quand tu reçois une notification, tu fais quoi?",
                options: [
                    { text: "Je l'ignore jusqu'à que je finisse ce que je fais", points: 4 },
                    { text: "Généralement j'attends quelques minutes", points: 3 },
                    { text: "Je réponds assez vite", points: 2 },
                    { text: "Je réponds tout de suite (toujours)", points: 1 }
                ]
            },
            {
                question: "Tu finis ce que tu commences?",
                options: [
                    { text: "Presque toujours (90%+)", points: 4 },
                    { text: "La plupart du temps", points: 3 },
                    { text: "Parfois (50%)", points: 2 },
                    { text: "Rarement, j'abandonne souvent", points: 1 }
                ]
            },
            {
                question: "Tes projets/buts pour les 90 prochains jours?",
                options: [
                    { text: "Clairement définis avec plan d'action", points: 4 },
                    { text: "J'en ai une idée", points: 3 },
                    { text: "J'ai des idées vagues", points: 2 },
                    { text: "Aucune idée, j'improvise", points: 1 }
                ]
            },
            {
                question: "Tu vas à la gym/faire du sport combien?",
                options: [
                    { text: "4-7 fois par semaine", points: 4 },
                    { text: "2-3 fois par semaine", points: 3 },
                    { text: "1 fois par semaine", points: 2 },
                    { text: "Rarement ou jamais", points: 1 }
                ]
            },
            {
                question: "Quand les choses deviennent difficiles, tu fais quoi?",
                options: [
                    { text: "J'ajuste ma stratégie et je continue", points: 4 },
                    { text: "Je persiste mais c'est difficile", points: 3 },
                    { text: "Je ralentis beaucoup", points: 2 },
                    { text: "J'abandonne généralement", points: 1 }
                ]
            },
            {
                question: "Ton repas principal, tu le planifies?",
                options: [
                    { text: "Oui, j'ai un plan nutritionnel", points: 4 },
                    { text: "À peu près, j'essaie d'être équilibré", points: 3 },
                    { text: "C'est random, ce que je trouve", points: 2 },
                    { text: "Fast food, restauré, n'importe quoi", points: 1 }
                ]
            },
            {
                question: "Tu traques ton progrès comment?",
                options: [
                    { text: "Très précis (journal, app, tracking)", points: 4 },
                    { text: "J'ai une façon de suivre", points: 3 },
                    { text: "J'essaie de me souvenir", points: 2 },
                    { text: "Je ne track rien", points: 1 }
                ]
            },
            {
                question: "Avant de te coucher, tu fais quoi?",
                options: [
                    { text: "Je coupe écrans 1h avant, je relax", points: 4 },
                    { text: "Je coupe écrans 30min avant", points: 3 },
                    { text: "Je vais au lit avec mon téléphone", points: 2 },
                    { text: "Je scroll TikTok jusqu'à me s'endormir", points: 1 }
                ]
            },
            {
                question: "Quelqu'un t'a jamais dit que tu étais 'discipliné'?",
                options: [
                    { text: "Oui souvent (je le sais)", points: 4 },
                    { text: "Quelques fois", points: 3 },
                    { text: "Peut-être une fois", points: 2 },
                    { text: "Non jamais", points: 1 }
                ]
            }
        ];

        // Archetypes
        const archetypes = {
            dormeur: {
                name: "Le Dormeur",
                subtitle: "T'es en mode 'Je vais commencer demain'",
                icon: "😴",
                minScore: 15,
                maxScore: 35,
                description: "T'as du potentiel fou, mais tu ne l'utilises pas vraiment. C'est pas de ta faute – tu ne sais juste pas comment. Tu scrolles trop, tu dors pas assez, et tu finis rien. Mais voici la bonne nouvelle: tu es aussi le plus proche du changement. Parce que tu peux SENTIR que tu devrais faire mieux.",
                strengths: [
                    "Tu reconnais que tu dois changer (c'est déjà ça)",
                    "Tu as probablement des idées créatives",
                    "Tu as la capacité d'apprendre vite si tu te mets à le faire"
                ],
                weaknesses: [
                    "Zéro routine, zéro discipline",
                    "Ton téléphone contrôle ta vie",
                    "Tu abannonnes tout après 2 semaines",
                    "Pas de plan, juste du scrolling",
                    "Sommeil chaotique"
                ],
                recommendations: [
                    "DEMAIN: Supprime 50% des apps de ton téléphone",
                    "JOUR 2: Décide une heure de réveil (même heure pendant 7 jours)",
                    "SEMAINE 1: Cherche une routine matinale (même 30 min c'est good)",
                    "SEMAINE 2: Écris TA raison – pourquoi tu veux vraiment changer",
                    "SEMAINE 3: Commence quelque chose. N'importe quoi. Juste commence."
                ],
                challenge: "Le Challenge de 7 Jours: Suivis la routine matinale basique (réveil heure, bouger, créer 1 heure) pendant juste 7 jours. Après, tu va remarquer la différence."
            },
            scrolleur: {
                name: "Le Scrolleur",
                subtitle: "T'es entre deux mondes",
                icon: "📱",
                minScore: 36,
                maxScore: 50,
                description: "Tu as des jours de ouf et des jours mous. Parfois tu as un bon momentum, puis tout s'écroule. T'es pas vraiment accro à ton téléphone, mais tu fais pas un effort sérieux pour t'en détacher. Tu as une routine, mais elle est pas vraiment 'sacrée'.",
                strengths: [
                    "T'as un minimum de discipline établi",
                    "Tu peux maintenir une routine si tu veux vraiment",
                    "Tu finis la plupart des choses que tu commences"
                ],
                weaknesses: [
                    "C'est inconsistent – ça va et ça vient",
                    "Tu es distrait trop souvent",
                    "Tu procrastines avant de commencer",
                    "Pas assez de profondeur dans ton work"
                ],
                recommendations: [
                    "URGENT: La Règle 3-1-1 – 3 apps de création, 1 app réseau, 1 messages",
                    "Établis une routine 4h chaque matin – et respecte-la 30 jours sans exception",
                    "Trouve TON 'pourquoi' – écris-le sur un papier et mets-le sur ton mur",
                    "Track ton progrès chaque jour (oui/non pour 3 choses simples)",
                    "Réduis ton temps de réseaux à 30 min par jour max"
                ],
                challenge: "Le Défi 30 Jours: Crée quelque chose chaque jour pendant 30 jours. Peu importe la qualité. Juste la consistency. Au jour 30, tu vas avoir 30 créations."
            },
            guerrierEnDevenir: {
                name: "Le Guerrier En Devenir",
                subtitle: "T'es sur le chemin, continue",
                icon: "⚔️",
                minScore: 51,
                maxScore: 65,
                description: "Tu fais l'effort. Tu as une routine, tu essaies de focus, tu dis non au bullshit la plupart du temps. Mais tu es pas encore au level où tu peux créer quelque chose d'exceptionnel. Tu as la discipline, mais pas la profondeur. Pas encore.",
                strengths: [
                    "Tu as une vrai routine qui fonctionne",
                    "Tu peux maintenir ton focus quelques heures",
                    "Tu finis ce que tu commences (la plupart du temps)",
                    "Tu as un minimum de plan"
                ],
                weaknesses: [
                    "Parfois tu manques de motivation",
                    "Tes résultats sont bons mais pas 'wow'",
                    "Tu crashes encore un peu trop souvent",
                    "Pas assez de spiritualité/alignement"
                ],
                recommendations: [
                    "Profondis ta pratique de méditation/spiritualité (30 min par jour minimum)",
                    "Augmente ta profondeur: 2h de deep work au lieu de 1h",
                    "Commence à enseigner à quelqu'un d'autre ce que tu fais (ça booste ton niveau)",
                    "Augmente la qualité pas juste la quantité",
                    "Créé un support communauté – un groupe Discord ou groupe WhatsApp"
                ],
                challenge: "Le Défi 90 Jours: Crée quelque chose assez bon pour être fier au jour 90. Pas parfait, mais RÉEL et de bonne qualité."
            },
            creatriceDisciplinee: {
                name: "Le Créateur Discipliné",
                subtitle: "T'es un vrai pro maintenant",
                icon: "🎨",
                minScore: 66,
                maxScore: 75,
                description: "T'as établi un système qui marche. Tu crées régulièrement, tu as du focus profond, tu gères ta discipline sans effort parce que tu es aligné avec ce que tu fais. Tu produis du bon travail. Les gens remarquent.",
                strengths: [
                    "Discipline VRAIE (pas forcée)",
                    "Deep work régulier et de qualité",
                    "Tu gères bien ton énergie",
                    "Tu as un impact réel",
                    "Tu inspire les autres"
                ],
                weaknesses: [
                    "Parfois tu te contentes 'assez bon' au lieu de 'excellent'",
                    "Tu peux être trop strict (burn out risk)",
                    "Tu partages pas assez ce que tu fais"
                ],
                recommendations: [
                    "Pousse-toi: vise l'excellence pas juste 'bon'",
                    "Partage plus ton processus – enseigne aux autres ce que tu sais",
                    "Augmente ta visibilité – vends ce que tu crées",
                    "Assure-toi que tu te reposes assez (le crash existe même pour toi)",
                    "Pense à scaler: comment tes créations touchent plus de gens"
                ],
                challenge: "Le Défi Maître: Dans les 90 prochains jours, crée quelque chose qui va VRAIMENT impacter les gens autour de toi. Quelque chose d'exceptionnel."
            },
            maitre: {
                name: "Le Maître",
                subtitle: "T'es une inspiration",
                icon: "👑",
                minScore: 76,
                maxScore: 100,
                description: "Tu as cracked the code. T'es pas seulement discipliné – tu es LIBRE. Parce que ta discipline vient de ton alignement total. Tu crées des choses exceptionnelles, tu as du impact, et les gens veulent être comme toi. Sérieusement.",
                strengths: [
                    "Discipline automatique et naturelle",
                    "Créations d'exception régulières",
                    "Deep work profond (2h+ facile)",
                    "Énergie optimisée et gérée",
                    "Impact mesurable et réel",
                    "Tu inspires les autres par l'exemple",
                    "Tu sais que tu peux faire n'importe quoi"
                ],
                weaknesses: [
                    "Le seul risque: la stagnation (tu peux devenir complacent)",
                    "Tu peux isoler les autres (trop de standard haut)"
                ],
                recommendations: [
                    "DONNE: Enseigne ce que tu sais. Build une communauté.",
                    "CRÉE PLUS GRAND: Vise des projets qui touchent des milliers",
                    "INNOVE: Explore de nouvelles frontières",
                    "Reste humble: le plus fort jamais arrive de l'arrogance",
                    "Reste connecté à ton 'pourquoi' original"
                ],
                challenge: "Le Défi Légacy: Crée quelque chose qui va vivre bien après toi. Quelque chose qui va aider des milliers de personnes. C'est ton level maintenant."
            }
        };

        let currentQuestion = 0;
        let score = 0;
        const answers = new Array(questions.length).fill(null);

        // Initialize
        function initQuiz() {
            renderQuestions();
        }

        function renderQuestions() {
            const container = document.getElementById('questionsContainer');
            container.innerHTML = '';

            questions.forEach((q, index) => {
                const div = document.createElement('div');
                div.className = `question-container ${index === currentQuestion ? '' : 'hidden'}`;
                div.id = `question-${index}`;

                let optionsHTML = '';
                q.options.forEach((option, optionIndex) => {
                    const isChecked = answers[index] === optionIndex ? 'checked' : '';
                    optionsHTML += `
                        <label class="option ${answers[index] === optionIndex ? 'selected' : ''}">
                            <input type="radio" name="option-${index}" value="${optionIndex}" ${isChecked} onchange="selectOption(${index}, ${optionIndex})">
                            <span class="option-label">
                                <span class="option-content">${option.text}</span>
                            </span>
                        </label>
                    `;
                });

                div.innerHTML = `
                    <div class="question-number">Question ${index + 1}</div>
                    <div class="question-text">${q.question}</div>
                    <div class="options">
                        ${optionsHTML}
                    </div>
                `;

                container.appendChild(div);
            });

            updateProgress();
            updateButtons();
        }

        function selectOption(questionIndex, optionIndex) {
            answers[questionIndex] = optionIndex;
            renderQuestions();
        }

        function nextQuestion() {
            if (answers[currentQuestion] !== null) {
                if (currentQuestion < questions.length - 1) {
                    currentQuestion++;
                    renderQuestions();
                } else {
                    submitQuiz();
                }
            }
        }

        function previousQuestion() {
            if (currentQuestion > 0) {
                currentQuestion--;
                renderQuestions();
            }
        }

        function updateProgress() {
            const progress = ((currentQuestion + 1) / questions.length) * 100;
            document.getElementById('progressFill').style.width = progress + '%';
            document.getElementById('currentQuestion').textContent = `Question ${currentQuestion + 1}`;
        }

        function updateButtons() {
            document.getElementById('prevBtn').disabled = currentQuestion === 0;
            const nextBtn = document.getElementById('nextBtn');
            
            if (currentQuestion === questions.length - 1) {
                nextBtn.textContent = 'Voir Mon Résultat →';
            } else {
                nextBtn.textContent = 'Suivant →';
            }

            nextBtn.disabled = answers[currentQuestion] === null;
        }

        function submitQuiz() {
            // Calculate score
            score = 0;
            answers.forEach((answerIndex, questionIndex) => {
                if (answerIndex !== null) {
                    score += questions[questionIndex].options[answerIndex].points;
                }
            });

            // Find archetype
            let archetype;
            for (const [key, arch] of Object.entries(archetypes)) {
                if (score >= arch.minScore && score <= arch.maxScore) {
                    archetype = arch;
                    break;
                }
            }

            // Show results
            showResults(archetype);
        }

        function showResults(archetype) {
            document.getElementById('quizSection').style.display = 'none';
            document.getElementById('resultsSection').classList.add('show');

            document.getElementById('archetypeIcon').textContent = archetype.icon;
            document.getElementById('archetypeName').textContent = archetype.name;
            document.getElementById('archetypeSubtitle').textContent = archetype.subtitle;
            document.getElementById('scoreDisplay').textContent = `${score}/100`;
            document.getElementById('archetypeDescription').textContent = archetype.description;

            // Strengths
            let strengthsHTML = '<h4>Tes Forces</h4><ul>';
            archetype.strengths.forEach(s => {
                strengthsHTML += `<li>${s}</li>`;
            });
            strengthsHTML += '</ul>';
            document.getElementById('strengthsSection').innerHTML = strengthsHTML;

            // Weaknesses
            let weaknessesHTML = '<h4>À Travailler</h4><ul>';
            archetype.weaknesses.forEach(w => {
                weaknessesHTML += `<li>${w}</li>`;
            });
            weaknessesHTML += '</ul>';
            document.getElementById('weaknessesSection').innerHTML = weaknessesHTML;

            // Recommendations
            let recsHTML = '<h4>Ton Plan Immédiat</h4><ol>';
            archetype.recommendations.forEach(r => {
                recsHTML += `<li>${r}</li>`;
            });
            recsHTML += '</ol>';
            document.getElementById('recommendationsSection').innerHTML = recsHTML;

            // Challenge
            let challengeHTML = `<h4>⚡ Ton Challenge</h4><p>${archetype.challenge}</p><p class="challenge-text">COMMENCE DEMAIN</p>`;
            document.getElementById('challengeSection').innerHTML = challengeHTML;

            window.scrollTo(0, 0);
        }

        function resetQuiz() {
            currentQuestion = 0;
            score = 0;
            answers.fill(null);
            document.getElementById('quizSection').style.display = 'block';
            document.getElementById('resultsSection').classList.remove('show');
            renderQuestions();
            window.scrollTo(0, 0);
        }

        // Initialize on load
        window.addEventListener('load', initQuiz);
    </script>
</body>
</html>
