
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mon Daily</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f1f4f9;
    color: #202b40;
    display: flex;
    min-height: 100vh;
    transition: .3s;
}

.sidebar {
    width: 240px;
    background: #17243b;
    color: white;
    padding: 30px 20px;
    display: flex;
    flex-direction: column;
    gap: 30px;
    flex-shrink: 0;
}

.sidebar h2 {
    font-size: 23px;
}

nav {
    display: flex;
    flex-direction: column;
    gap: 12px;
}

button {
    border: none;
    padding: 13px;
    border-radius: 9px;
    background: #4169e1;
    color: white;
    cursor: pointer;
    font-size: 14px;
    transition: .2s;
}

button:hover {
    background: #284fc4;
}

nav button, .theme-btn {
    background: #263650;
    text-align: left;
}

main {
    padding: 40px;
    width: 100%;
    max-width: 1300px;
    margin: auto;
}

.page {
    display: none;
}

.page.active {
    display: block;
}

h1 {
    margin-bottom: 12px;
    font-size: 32px;
}

.subtitle {
    color: #778398;
    margin-bottom: 25px;
}

.clock-card {
    margin-top: 30px;
    background: linear-gradient(135deg,#263f70,#4169e1);
    color: white;
    border-radius: 20px;
    padding: 40px;
    text-align: center;
}

#clock {
    font-size: clamp(45px,8vw,85px);
    font-weight: bold;
    margin: 20px 0;
}

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
    gap: 20px;
    margin-top: 25px;
}

.card, .news-item {
    background: white;
    border-radius: 16px;
    padding: 25px;
    box-shadow: 0 5px 20px #0000000a;
    margin-bottom: 15px;
}

.card h3 {
    margin-bottom: 15px;
}

.card p {
    margin-bottom: 15px;
}

input[type="time"] {
    display: block;
    margin: 15px 0;
    padding: 12px;
    font-size: 22px;
    border: 1px solid #ccc;
    border-radius: 8px;
}

.check {
    display: block;
    margin: 20px 0;
}

.secondary {
    background: #596579;
}

#alarm-message {
    margin-top: 20px;
}

.categories {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin: 25px 0;
}

.news-item h3 {
    margin-bottom: 12px;
}

.news-item p {
    line-height: 1.6;
}

.news-item a {
    display: inline-block;
    margin-top: 12px;
    color: #4169e1;
    text-decoration: none;
    font-weight: bold;
}

.news-date {
    color: #8994a5;
    font-size: 12px;
    margin-bottom: 10px;
}

body.dark {
    background: #101827;
    color: #f1f5f9;
}

body.dark .card,
body.dark .news-item {
    background: #202e43;
    color: white;
}

body.dark input {
    background: #263650;
    color: white;
}

@media(max-width:700px) {
    body {
        flex-direction: column;
    }

    .sidebar {
        width: 100%;
        padding: 18px;
        gap: 15px;
    }

    nav {
        flex-direction: row;
        flex-wrap: wrap;
    }

    nav button {
        flex: 1;
        text-align: center;
    }

    main {
        padding: 20px;
    }

    .clock-card {
        padding: 25px 10px;
    }
}
</style>
</head>

<body>

<aside class="sidebar">
    <h2>☀ MON DAILY</h2>

    <nav>
        <button onclick="showPage('accueil')">🏠 Accueil</button>
        <button onclick="showPage('reveil')">⏰ Réveil</button>
        <button onclick="showPage('journal')">📰 Journal</button>
    </nav>

    <button class="theme-btn" onclick="toggleTheme()">
        🌙 Changer le thème
    </button>
</aside>

<main>

<!-- ACCUEIL -->

<section id="accueil" class="page active">

    <h1>Bonjour ! 👋</h1>
    <p class="subtitle">Bienvenue dans ton espace quotidien.</p>

    <div class="clock-card">
        <p id="date"></p>
        <div id="clock">00:00:00</div>
        <p>Profite de ta journée !</p>
    </div>

    <div class="cards">

        <div class="card">
            <h3>⏰ Mon réveil</h3>
            <p id="alarm-status">Aucun réveil programmé</p>
            <button onclick="showPage('reveil')">
                Régler mon réveil
            </button>
        </div>

        <div class="card">
            <h3>📰 Actualités</h3>
            <p>Découvre les dernières nouvelles.</p>
            <button onclick="showPage('journal')">
                Lire le journal
            </button>
        </div>

    </div>
</section>


<!-- REVEIL -->

<section id="reveil" class="page">

    <h1>⏰ Mon réveil</h1>
    <p class="subtitle">Configure ton réveil.</p>

    <div class="card">

        <label for="alarm-time">Choisis une heure :</label>

        <input type="time" id="alarm-time" value="07:00">

        <label class="check">
            <input type="checkbox" id="alarm-enabled">
            Activer le réveil
        </label>

        <button onclick="saveAlarm()">Enregistrer</button>

        <button class="secondary" onclick="stopAlarm()">
            Arrêter la sonnerie
        </button>

        <p id="alarm-message">Réveil désactivé</p>

    </div>
</section>


<!-- JOURNAL -->

<section id="journal" class="page">

    <h1>📰 Le journal du jour</h1>
    <p class="subtitle">Les actualités du moment.</p>

    <div class="categories">
        <button onclick="loadNews('general')">À la une</button>
        <button onclick="loadNews('technology')">Technologie</button>
        <button onclick="loadNews('business')">Économie</button>
        <button onclick="loadNews('sports')">Sport</button>
        <button onclick="loadNews('science')">Science</button>
    </div>

    <div id="news-container">
        Chargement des actualités...
    </div>

</section>

</main>

<script>

// NAVIGATION

function showPage(page) {
    document.querySelectorAll(".page").forEach(section => {
        section.classList.remove("active");
    });

    document.getElementById(page).classList.add("active");

    if(page === "journal") {
        loadNews("general");
    }
}


// HORLOGE

function updateClock() {
    const now = new Date();

    document.getElementById("clock").textContent =
        now.toLocaleTimeString("fr-FR");

    document.getElementById("date").textContent =
        now.toLocaleDateString("fr-FR", {
            weekday: "long",
            day: "numeric",
            month: "long",
            year: "numeric"
        });
}

setInterval(updateClock, 1000);
updateClock();


// MODE SOMBRE

function toggleTheme() {
    document.body.classList.toggle("dark");
}


// REVEIL

let alarmTime = "";
let alarmEnabled = false;
let alarmRinging = false;
let audioContext = null;
let alarmTimer = null;

function saveAlarm() {

    alarmTime = document.getElementById("alarm-time").value;

    alarmEnabled = document.getElementById("alarm-enabled").checked;

    if(!alarmTime) {
        alert("Choisis une heure !");
        return;
    }

    document.getElementById("alarm-status").textContent =
        alarmEnabled ? "Réveil à " + alarmTime : "Réveil désactivé";

    document.getElementById("alarm-message").textContent =
        alarmEnabled ? "Réveil programmé à " + alarmTime : "Réveil désactivé";

    if(alarmEnabled) {
        audioContext = audioContext || new (
            window.AudioContext || window.webkitAudioContext
        )();

        audioContext.resume();
    }

    if(alarmRinging) stopAlarm();
}

function ringAlarm() {

    if(!audioContext || alarmRinging) return;

    alarmRinging = true;

    document.getElementById("alarm-message").textContent =
        "🔔 C'EST L'HEURE DE SE RÉVEILLER !";

    function beep() {

        if(!alarmRinging) return;

        const oscillator = audioContext.createOscillator();
        const gain = audioContext.createGain();

        oscillator.frequency.value = 880;
        gain.gain.value = 0.15;

        oscillator.connect(gain);
        gain.connect(audioContext.destination);

        oscillator.start();

        gain.gain.exponentialRampToValueAtTime(
            0.001,
            audioContext.currentTime + 0.6
        );

        oscillator.stop(audioContext.currentTime + 0.6);
    }

    beep();
    alarmTimer = setInterval(beep,1000);
}

function stopAlarm() {

    alarmRinging = false;
    clearInterval(alarmTimer);

    document.getElementById("alarm-message").textContent =
        "Sonnerie arrêtée.";
}

let lastAlarmMinute = "";

function checkAlarm() {

    if(!alarmEnabled || !alarmTime || alarmRinging) return;

    const now = new Date();

    const current =
        String(now.getHours()).padStart(2,"0") + ":" +
        String(now.getMinutes()).padStart(2,"0");

    const minuteKey = now.toDateString() + " " + current;

    if(current === alarmTime && lastAlarmMinute !== minuteKey) {
        lastAlarmMinute = minuteKey;
        ringAlarm();
    }
}

setInterval(checkAlarm,1000);


// ACTUALITES

const feeds = {

    general: "https://www.france24.com/fr/rss",

    technology: "https://www.france24.com/fr/technologies/rss",

    business: "https://www.france24.com/fr/%C3%A9co-tech/rss",

    sports: "https://www.france24.com/fr/sports/rss",

    science: "https://www.france24.com/fr/sciences/rss"

};

async function loadNews(category) {

    const container = document.getElementById("news-container");

    container.innerHTML = "<p>Chargement des actualités...</p>";

    try {

        const response = await fetch(
            "https://api.rss2json.com/v1/api.json?rss_url=" +
            encodeURIComponent(feeds[category] || feeds.general)
        );

        if(!response.ok) throw new Error("Erreur réseau");

        const data = await response.json();

        if(!data.items || data.items.length === 0) {
            throw new Error("Aucun article disponible");
        }

        container.innerHTML = "";

        data.items.slice(0,12).forEach(article => {

            const item = document.createElement("article");
            item.className = "news-item";

            const title = document.createElement("h3");
            title.textContent = article.title;

            const description = document.createElement("p");

            description.textContent = article.description
                ? article.description.replace(/<[^>]*>/g,"").slice(0,350)
                : "Lire l'article complet.";

            const link = document.createElement("a");
            link.href = article.link;
            link.target = "_blank";
            link.rel = "noopener noreferrer";
            link.textContent = "Lire l'article →";

            const date = document.createElement("p");
            date.className = "news-date";
            date.textContent = article.pubDate
                ? new Date(article.pubDate).toLocaleDateString("fr-FR")
                : "";

            item.append(date,title,description,link);

            container.appendChild(item);

        });

    } catch(error) {

        container.innerHTML = `
            <article class="news-item">
                <h3>Impossible de charger les actualités.</h3>
                <p>Vérifie ta connexion Internet ou réessaie.</p>
                <button onclick="loadNews('${category}')">
                    Réessayer
                </button>
            </article>
        `;

    }
}


// CHARGEMENT INITIAL

loadNews("general");

</script>

</body>
</html>
