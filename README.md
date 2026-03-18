<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>HYSACAM - Admin Pro</title>
    
    <script src="https://www.gstatic.com/firebasejs/9.15.0/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.15.0/firebase-database-compat.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;900&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --hysacam-red: #E31C29; --hysacam-dark: #1A1D20; --hysacam-bg: #F4F7F9; 
            --border-color: #E0E4E8; --white: #FFFFFF; --success: #10B981;
            --priority-high: #ef4444; --priority-med: #f59e0b; --priority-low: #3b82f6;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Inter', sans-serif; }
        body { background: var(--hysacam-bg); color: var(--hysacam-dark); }
        .hidden { display: none !important; }

        /* --- CONNEXION (IMAGE STYLE) --- */
        .login-screen { height:100vh; display:flex; align-items:center; justify-content:center; padding:20px; }
        .login-container { 
            background: white; width: 100%; max-width: 400px; padding: 40px 30px; 
            border-radius: 20px; text-align: center; box-shadow: 0 10px 25px rgba(0,0,0,0.05);
        }
        .login-container img { width: 140px; margin-bottom: 20px; }
        .login-container h2 { font-weight: 900; font-size: 1.8rem; margin-bottom: 30px; }
        .custom-input, .custom-select { 
            width: 100%; padding: 16px 20px; border: 1.5px solid #E5E7EB; 
            border-radius: 15px; font-size: 1rem; margin-bottom: 15px; outline: none;
        }
        .btn-login { 
            width: 100%; padding: 16px; border: none; border-radius: 15px; 
            background: var(--hysacam-red); color: white; font-weight: 700; cursor: pointer;
        }

        /* --- LAYOUT --- */
        .app-header {
            background: var(--white); padding: 10px; display: grid; grid-template-columns: 1fr auto 1fr; 
            align-items: center; border-bottom: 3px solid var(--hysacam-red); position: sticky; top: 0; z-index: 1000;
        }
        .btn-nav { background: #F1F3F5; border: 1px solid #DDE2E6; padding: 8px 12px; border-radius: 8px; font-size: 0.7rem; font-weight: 800; cursor: pointer; }
        .btn-nav.active { background: var(--hysacam-red); color: white; }

        .content-wrapper { max-width: 1000px; margin: 0 auto; padding: 15px; padding-bottom: 80px; }
        .m-card { background: white; border-radius: 15px; padding: 15px; margin-bottom: 15px; border: 1px solid var(--border-color); position: relative;}

        /* --- MODAL RAPPORT --- */
        #modal-report {
            position: fixed; inset: 0; background: rgba(0,0,0,0.7); z-index: 2000;
            display: flex; align-items: center; justify-content: center; padding: 20px;
        }
        .modal-content { background: white; padding: 25px; border-radius: 20px; width: 100%; max-width: 500px; max-height: 80vh; overflow-y: auto; }

        /* --- TABLES & BADGES --- */
        .table-container { background: white; border-radius: 12px; border: 1px solid var(--border-color); overflow-x: auto; margin-bottom: 20px; }
        table { width: 100%; border-collapse: collapse; font-size: 0.8rem; min-width: 700px; }
        th { background: #F8F9FA; padding: 12px; text-align: left; }
        td { padding: 12px; border-bottom: 1px solid #F1F3F5; }

        .badge { padding: 4px 8px; border-radius: 6px; font-size: 0.65rem; font-weight: 800; display: inline-block; }
        .prio-high { background: #fee2e2; color: #b91c1c; }
        .prio-med { background: #fef3c7; color: #92400e; }
        .prio-low { background: #dbeafe; color: #1e40af; }

        .prog-bar-bg { background: #E0E4E8; height: 8px; border-radius: 4px; width: 100%; overflow: hidden; }
        .prog-bar-fill { height: 100%; transition: width 0.3s; }
    </style>
</head>
<body>

    <div id="modal-report" class="hidden">
        <div class="modal-content">
            <h3 id="modal-title" style="margin-bottom:15px; color:var(--hysacam-red)">Détails du Rapport</h3>
            <div id="modal-body" style="font-size:0.9rem; line-height:1.6;"></div>
            <button class="btn-login" style="margin-top:20px;" onclick="closeModal()">FERMER</button>
        </div>
    </div>

    <div id="screen-login" class="login-screen">
        <div class="login-container">
            <img src="https://i.ibb.co/bgmMNxB7/image.jpg">
            <h2>CONNEXION</h2>
            <input type="text" id="login-user" class="custom-input" placeholder="Identifiant">
            <input type="password" id="login-pass" class="custom-input" placeholder="Mot de passe">
            <button class="btn-login" onclick="handleLogin()">SE CONNECTER</button>
            <p style="margin-top:15px; font-size:0.8rem;">Agent? <a href="#" onclick="promptCreateAccount()">Créer un compte</a></p>
        </div>
    </div>

    <div id="screen-user" class="hidden">
        <header class="app-header">
            <div class="nav-left"><button class="btn-nav active">🏠 MES MISSIONS</button></div>
            <img src="https://i.ibb.co/bgmMNxB7/image.jpg" height="28">
            <div class="nav-right" style="display:flex; gap:5px; justify-content:flex-end;">
                <button class="btn-nav" onclick="logout()">🔙 RETOUR</button>
            </div>
        </header>

        <div class="content-wrapper">
            <div id="feed-user"></div>
        </div>
    </div>

    <div id="screen-admin" class="hidden">
        <header class="app-header">
            <div class="nav-left">
                <button id="btn-tab-admin-dash" class="btn-nav active" onclick="toggleViewAdmin('dashboard')">👑 GESTION MISSIONS</button>
            </div>
            <img src="https://i.ibb.co/bgmMNxB7/image.jpg" height="28">
            <div class="nav-right" style="display:flex; gap:5px; justify-content:flex-end;">
                <button id="btn-tab-admin-stats" class="btn-nav" onclick="toggleViewAdmin('stats')">👁️ VUE GÉNÉRALE</button>
                <button class="btn-nav" onclick="logout()">🔙 RETOUR</button>
            </div>
        </header>

        <div id="view-admin-dashboard" class="content-wrapper">
            <div id="admin-zone" class="m-card">
                <h4 style="color:var(--hysacam-red); margin-bottom:10px;">CRÉER UNE MISSION</h4>
                <div style="display:grid; grid-template-columns: 1fr 1fr; gap:10px;">
                    <input type="text" id="m-agent" class="custom-input" placeholder="Agent">
                    <input type="text" id="m-loc" class="custom-input" placeholder="Zone">
                </div>
                <select id="m-prio" class="custom-select">
                    <option value="FAIBLE">Priorité : FAIBLE</option>
                    <option value="MOYENNE">Priorité : MOYENNE</option>
                    <option value="ELEVÉE">Priorité : ELEVÉE</option>
                </select>
                <textarea id="m-desc" class="custom-input" placeholder="Consignes..." style="height:60px;"></textarea>
                <button class="btn-login" onclick="sendMission()">DÉPLOYER</button>
            </div>
            
            <h4 style="margin:15px 0 10px 0; color:var(--hysacam-dark);">Toutes les missions</h4>
            <div id="feed-admin"></div>
        </div>

        <div id="view-admin-stats" class="content-wrapper hidden">
            <h3>VUE GÉNÉRALE & RAPPORTS</h3>
            <div style="display:grid; grid-template-columns: 1fr 1fr; gap:15px; margin:20px 0;">
                <div class="m-card" style="height:200px;"><canvas id="statusChart"></canvas></div>
                <div class="m-card" style="height:200px;"><canvas id="agentChart"></canvas></div>
            </div>

            <div class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th>Zone / Agent</th>
                            <th>Priorité</th>
                            <th>Progression</th>
                            <th>Statut</th>
                            <th>Rapports</th>
                        </tr>
                    </thead>
                    <tbody id="table-progression"></tbody>
                </table>
            </div>
        </div>
    </div>

<script>
    const firebaseConfig = {
        apiKey: "AIzaSyBPXxLqvtIZkJGltR2yaU3pQ6MiJR2-y-8",
        authDomain: "hysacam-tache.firebaseapp.com",
        databaseURL: "https://hysacam-tache-default-rtdb.firebaseio.com/",
        projectId: "hysacam-tache",
        storageBucket: "hysacam-tache.firebasestorage.app",
        messagingSenderId: "934025200708",
        appId: "1:934025200708:web:839502254285f24cd8a811"
    };

    firebase.initializeApp(firebaseConfig);
    const db = firebase.database();
    let currentSession = null, isAdmin = false, allData = null, chart1 = null, chart2 = null;

    function handleLogin() {
        const u = document.getElementById('login-user').value.toLowerCase().trim();
        const p = document.getElementById('login-pass').value.trim();
        if(u === 'admin' && p === '1234') startApp(u, true);
        else {
            db.ref('users/'+u).once('value', s => {
                if(s.exists() && s.val().password === p) startApp(u, false);
                else alert("Identifiants incorrects");
            });
        }
    }

    function startApp(u, admin) {
        currentSession = u; isAdmin = admin;
        document.getElementById('screen-login').classList.add('hidden');
        
        if(isAdmin) {
            document.getElementById('screen-admin').classList.remove('hidden');
            toggleViewAdmin('dashboard'); // Réinitialiser la vue admin
        } else {
            document.getElementById('screen-user').classList.remove('hidden');
        }
        
        loadData();
    }

    function logout() {
        currentSession = null; isAdmin = false;
        document.getElementById('screen-user').classList.add('hidden');
        document.getElementById('screen-admin').classList.add('hidden');
        document.getElementById('screen-login').classList.remove('hidden');
    }

    function toggleViewAdmin(v) {
        document.getElementById('view-admin-dashboard').classList.toggle('hidden', v !== 'dashboard');
        document.getElementById('view-admin-stats').classList.toggle('hidden', v !== 'stats');
        document.getElementById('btn-tab-admin-dash').classList.toggle('active', v === 'dashboard');
        document.getElementById('btn-tab-admin-stats').classList.toggle('active', v === 'stats');
        if(v === 'stats') setTimeout(updateAdminStats, 100);
    }

    function loadData() {
        db.ref('missions').on('value', snap => {
            allData = snap.val();
            renderDashboard();
            if(isAdmin && !document.getElementById('view-admin-stats').classList.contains('hidden')) {
                updateAdminStats();
            }
        });
    }

    function renderDashboard() {
        const feedUser = document.getElementById('feed-user');
        const feedAdmin = document.getElementById('feed-admin');
        
        if(feedUser) feedUser.innerHTML = "";
        if(feedAdmin) feedAdmin.innerHTML = "";
        
        if(!allData) return;
        
        Object.keys(allData).reverse().forEach(id => {
            const m = allData[id];
            const prioClass = m.priority === 'ELEVÉE' ? 'prio-high' : (m.priority === 'MOYENNE' ? 'prio-med' : 'prio-low');
            
            // On construit la carte une seule fois
            const cardHTML = `
                <div class="m-card">
                    <span class="badge ${prioClass}" style="position:absolute; top:15px; right:15px;">${m.priority || 'FAIBLE'}</span>
                    <b>📍 ${m.loc}</b>
                    <p style="font-size:0.75rem; color:gray; margin:5px 0;">Agent: ${m.agent.toUpperCase()}</p>
                    <p style="font-size:0.85rem; margin-bottom:10px;">${m.desc}</p>
                    <input type="range" value="${m.prog}" style="width:100%;" onchange="db.ref('missions/${id}').update({prog:this.value})">
                    <button class="btn-nav" style="width:100%; margin-top:10px;" onclick="addReport('${id}')">➕ AJOUTER UN RAPPORT</button>
                </div>`;

            // Injection ciblée selon le profil
            if (isAdmin) {
                if(feedAdmin) feedAdmin.innerHTML += cardHTML;
            } else if (m.agent === currentSession) {
                if(feedUser) feedUser.innerHTML += cardHTML;
            }
        });
    }

    function addReport(id) {
        const msg = prompt("Détails de l'action :");
        if(msg) db.ref(`missions/${id}/logs`).push({ note: msg, author: currentSession, time: new Date().toLocaleString() });
    }

    function updateAdminStats() {
        const progTbody = document.getElementById('table-progression');
        progTbody.innerHTML = "";
        let stats = { done:0, ongoing:0 }, agents = {};

        if(allData) {
            Object.keys(allData).forEach(id => {
                const m = allData[id];
                if(m.prog >= 100) stats.done++; else stats.ongoing++;
                agents[m.agent] = (agents[m.agent] || 0) + 1;

                const prioClass = m.priority === 'ELEVÉE' ? 'prio-high' : (m.priority === 'MOYENNE' ? 'prio-med' : 'prio-low');
                
                progTbody.innerHTML += `
                    <tr>
                        <td><b>${m.loc}</b><br><small>${m.agent}</small></td>
                        <td><span class="badge ${prioClass}">${m.priority || 'FAIBLE'}</span></td>
                        <td style="width:120px">
                            <div class="prog-bar-bg"><div class="prog-bar-fill" style="width:${m.prog}%; background:${m.prog>=100?'#10B981':'#E31C29'}"></div></div>
                        </td>
                        <td><span class="badge" style="background:${m.prog>=100?'#d1fae5':'#fef3c7'}">${m.prog>=100?'FINI':'COURS'}</span></td>
                        <td><button class="btn-nav" onclick="openFullReport('${id}')">📖 Lire (${m.logs ? Object.keys(m.logs).length : 0})</button></td>
                    </tr>`;
            });
        }
        drawCharts(stats, agents);
    }

    function openFullReport(id) {
        const m = allData[id];
        document.getElementById('modal-title').innerText = "Rapports : " + m.loc;
        let html = `<b>Consigne initiale :</b> ${m.desc}<hr style="margin:10px 0;">`;
        if(m.logs) {
            Object.values(m.logs).forEach(l => {
                html += `<div style="margin-bottom:10px;">
                    <small style="color:red;">[${l.time}]</small> <b>${l.author}:</b><br>${l.note}
                </div>`;
            });
        } else { html += "Aucun rapport envoyé pour le moment."; }
        document.getElementById('modal-body').innerHTML = html;
        document.getElementById('modal-report').classList.remove('hidden');
    }

    function closeModal() { document.getElementById('modal-report').classList.add('hidden'); }

    function sendMission() {
        const a = document.getElementById('m-agent').value.toLowerCase().trim();
        const l = document.getElementById('m-loc').value, d = document.getElementById('m-desc').value, p = document.getElementById('m-prio').value;
        if(!a || !l) return alert("Champs vides");
        db.ref('missions/'+Date.now()).set({ agent:a, loc:l, desc:d, priority:p, prog:0 });
        alert("Mission déployée !");
        
        // Vider les champs après envoi
        document.getElementById('m-agent').value = "";
        document.getElementById('m-loc').value = "";
        document.getElementById('m-desc').value = "";
    }

    function drawCharts(s, a) {
        if(chart1) chart1.destroy(); if(chart2) chart2.destroy();
        chart1 = new Chart(document.getElementById('statusChart'), {
            type: 'doughnut', data: { labels:['Fini','Cours'], datasets:[{data:[s.done, s.ongoing], backgroundColor:['#10B981','#F59E0B']}] },
            options: { maintainAspectRatio:false, plugins:{legend:{position:'bottom'}} }
        });
        chart2 = new Chart(document.getElementById('agentChart'), {
            type: 'bar', data: { labels:Object.keys(a), datasets:[{data:Object.values(a), backgroundColor:'#E31C29'}] },
            options: { maintainAspectRatio:false, plugins:{legend:{display:false}} }
        });
    }

    function promptCreateAccount() {
        const u = prompt("ID :"); const p = prompt("Pass :");
        if(u && p) db.ref('users/'+u.toLowerCase()).set({ password: p });
    }
</script>
</body>
</html>
