# arthur-github.io
pour un projet a long term
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Horeb TV - Bible & Quiz Interactif</title>
    <style>
        /* --- STYLE GLOBAL --- */
        html { scroll-padding-top: 80px; scroll-behavior: smooth; }
        body { font-family: 'Segoe UI', sans-serif; margin: 0; background: #f4f4f4; text-align: center; color: #333; }
        
        /* Menu Interactif */
        header { background: #1a1a1a; color: white; padding: 15px; position: sticky; top: 0; z-index: 1000; display: flex; justify-content: space-around; align-items: center; }
        header .logo { font-size: 1.5rem; font-weight: bold; color: #f1c40f; }
        nav a { color: white; text-decoration: none; margin: 0 15px; font-weight: bold; transition: 0.3s; }
        nav a:hover { color: #f1c40f; }

        main { padding: 20px; }
        section { margin-bottom: 50px; padding: 40px 20px; border-radius: 15px; background: white; max-width: 800px; margin: 20px auto; box-shadow: 0 4px 10px rgba(0,0,0,0.1); }

        /* --- JEU BIBLIQUE --- */
        .badge-niveau { background: #1a1a1a; color: #f1c40f; padding: 8px 20px; border-radius: 20px; font-weight: bold; margin-bottom: 20px; display: inline-block; }
        .question-box { font-size: 1.4rem; font-weight: bold; margin-bottom: 25px; color: #2c3e50; min-height: 80px; }
        .options-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; }
        
        /* Boutons de réponse */
        .option-btn { padding: 15px; border: 2px solid #ddd; border-radius: 12px; cursor: pointer; font-size: 1.1rem; background: #fff; transition: 0.2s; }
        .option-btn:hover:not(:disabled) { border-color: #3498db; background: #ebf5fb; }
        
        /* Approbation et Refus (Feedback visuel) */
        .correct { background: #2ecc71 !important; color: white; border-color: #27ae60 !important; }
        .wrong { background: #e74c3c !important; color: white; border-color: #c0392b !important; }

        /* Rubrique Résultats / Étoiles */
        #result-box { margin-top: 30px; padding: 25px; border-radius: 12px; display: none; background: #f9f9f9; border: 2px dashed #3498db; }
        .etoile { font-size: 4rem; color: #f1c40f; display: block; animation: bounce 1s infinite alternate; }
        @keyframes bounce { from { transform: scale(1); } to { transform: scale(1.1); } }
        .btn-action { background: #3498db; color: white; padding: 12px 25px; border: none; border-radius: 8px; cursor: pointer; margin: 10px; font-weight: bold; }
        
        #progress-bar { width: 100%; height: 8px; background: #eee; border-radius: 4px; margin-top: 20px; overflow: hidden; }
        #progress-fill { height: 100%; background: #3498db; width: 0%; transition: 0.4s; }
    </style>
</head>
<body>

<header>
    <div class="logo">HOREB TV</div>
    <nav>
        <a href="#accueil">ACCUEIL</a>
        <a href="#quiz-section">JEU BIBLIQUE</a>
    </nav>
</header>

<main>
    <section id="accueil">
        <h1>Jésus-Christ chez vous !</h1>
        <p>Retrouvez <strong>"Fraîche Rosée"</strong> tous les matins à 6:00 AM.</p>
    </section>

    <section id="quiz-section">
        <div class="badge-niveau" id="lvl-display">NIVEAU 1</div>
        
        <div id="quiz-game">
            <div class="question-box" id="question-text">Chargement...</div>
            <div class="options-grid" id="options-container">
                <!-- Les boutons de réponses s'affichent ici -->
            </div>
            <div id="progress-bar"><div id="progress-fill"></div></div>
        </div>

        <div id="result-box">
            <div id="result-content"></div>
            <button class="btn-action" onclick="retryLevel()">Réessayer le niveau</button>
            <button class="btn-action" id="next-lvl-btn" style="background:#27ae60; display:none;" onclick="nextLevel()">Passer au Niveau Suivant</button>
        </div>
    </section>
</main>

<script>
    const quizData = {
        1: [
            { q: "Qui a construit l'arche pour sauver sa famille du déluge ?", a: ["Moïse", "David", "Noé", "Abraham"], c: 2 },
            { q: "Quel est le premier livre de la Bible ?", a: ["Exode", "Genèse", "Psaumes", "Jean"], c: 1 },
            { q: "Qui a vaincu Goliath avec une fronde ?", a: ["Saül", "David", "Salomon", "Samson"], c: 1 },
            { q: "Combien de jours Dieu a-t-il mis pour créer le monde ?", a: [" jours", " jours", " jours", " jours"], c: 1 },
            { q: "Qui a été jeté dans la fosse aux lions ?", a: ["Paul", "Daniel", "Élie", "Joseph"], c: 1 },
            { q: "Quelle mer Moïse a-t-il séparée en deux ?", a: ["Mer Morte", "Mer Rouge", "Mer Noire", "Galilée"], c: 1 },
            { q: "Qui était le fils d'Abraham et Sarah ?", a: ["Isaac", "Jacob", "Ismaël", "Loth"], c: 0 },
            { q: "Qui a baptisé Jésus dans le Jourdain ?", a: ["Pierre", "Paul", "Jean-Baptiste", "André"], c: 2 },
            { q: "Quel roi était réputé pour sa grande sagesse ?", a: ["David", "Salomon", "Hérode", "Josias"], c: 1 },
            { q: "Lequel des douze disciples a trahi Jésus ?", a: ["Pierre", "Jean", "Judas", "Thomas"], c: 2 }
        ],
        2: [
            { q: "Combien de plaies ont frappé l'Égypte ?", a: ["", "", "", ""], c: 1 },
            { q: "Qui a succédé à Moïse pour entrer en Canaan ?", a: ["Aaron", "Caleb", "Josué", "Gédéon"], c: 2 },
            { q: "Où Jésus est-il né ?", a: ["Nazareth", "Jérusalem", "Bethléem", "Cana"], c: 2 },
            { q: "L'apôtre qui a marché sur l'eau vers Jésus ?", a: ["Jean", "Pierre", "André", "Jacques"], c: 1 },
            { q: "Le dernier livre de la Bible ?", a: ["Jean", "Actes", "Apocalypse", "Hébreux"], c: 2 },
            { q: "Qui a écrit la majorité des Épîtres ?", a: ["Pierre", "Jean", "Paul", "Luc"], c: 2 },
            { q: "Qui est le premier martyr chrétien ?", a: ["Pierre", "Étienne", "Jacques", "Paul"], c: 1 },
            { q: "Combien de pains pour nourrir les 5000 ?", a: ["", "", "", ""], c: 0 },
            { q: "Prophète enlevé au ciel dans un tourbillon ?", a: ["Élie", "Élisée", "Ésaïe", "Jérémie"], c: 0 },
            { q: "Nom de l'homme libéré à la place de Jésus ?", a: ["Barabbas", "Barnabas", "Silas", "Simon"], c: 0 }
        ]
    };

    let level = 1, index = 0, score = 0;

    // Affiche la question actuelle et les options
    function initQuiz() {
        document.getElementById('lvl-display').innerText = `NIVEAU ${level}`;
        document.getElementById('result-box').style.display = "none";
        document.getElementById('quiz-game').style.display = "block";
        
        const data = quizData[level][index];
        document.getElementById('question-text').innerText = `${index + 1}. ${data.q}`;
        
        const container = document.getElementById('options-container');
        container.innerHTML = "";
        
        data.a.forEach((opt, i) => {
            const btn = document.createElement('button');
            btn.className = "option-btn"; 
            btn.innerText = opt;
            btn.onclick = () => checkAnswer(btn, i);
            container.appendChild(btn);
        });
        document.getElementById('progress-fill').style.width = (index * 10) + "%";
    }

    // Vérifie la réponse et applique le feedback visuel (Approbation/Refus)
    function checkAnswer(btn, choice) {
        const correct = quizData[level][index].c;
        const btns = document.querySelectorAll('.option-btn');
        btns.forEach(b => b.disabled = true);
        
        if(choice === correct) { 
            btn.classList.add('correct'); // Approbation
            score++; 
        } else { 
            btn.classList.add('wrong'); // Refus
            btns[correct].classList.add('correct'); 
        }
        
        setTimeout(() => {
            index++;
            if(index < 10) initQuiz();
            else showFinalResults();
        }, 1500);
    }

    // Affiche la rubrique de fin avec étoile ou option de retry
    function showFinalResults() {
        document.getElementById('quiz-game').style.display = "none";
        const resBox = document.getElementById('result-box');
        const nextBtn = document.getElementById('next-lvl-btn');
        resBox.style.display = "block";
        
        if(score >= 7) {
            document.getElementById('result-content').innerHTML = `
                <span class="etoile">⭐</span>
                <h2>Niveau Réussi !</h2>
                <p>Excellent ! Score: ${score}/10. Vous débloquez la suite.</p>`;
            nextBtn.style.display = (quizData[level + ]) ? "inline-block" : "none";
        } else {
            document.getElementById('result-content').innerHTML = `
                <h2>Niveau Échoué</h2>
                <p>Score: ${score}/10. Obtenez au moins 7 pour gagner votre étoile.</p>`;
            nextBtn.style.display = "none";
        }
    }

    function retryLevel() { index = 0; score = 0; initQuiz(); }
    function nextLevel() { level++; index = 0; score = 0; initQuiz(); }

    // Démarrage automatique au chargement de la page
    initQuiz();
</script>
</body>
</html>
