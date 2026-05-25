<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Horizon Monkpakpato - Élite Pro V31</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    
    <style>
        :root {
            --bg-principal: #f8fafc;
            --bg-carte: #ffffff;
            --texte-principal: #0f172a;
            --texte-secondaire: #64748b;
            --bordures: #e2e8f0;
            --input-bg: #ffffff;
            --shadow: 0 4px 15px rgba(0, 0, 0, 0.04);
            --primary: #ff5e00;
            --primary-hover: #e05300;
            --success: #22c55e;
            --accent-blue: #3b82f6;
            --purple: #8b5cf6;
        }

        [data-theme="dark"] {
            --bg-principal: #0f172a;
            --bg-carte: #1e293b;
            --texte-principal: #f8fafc;
            --texte-secondaire: #94a3b8;
            --bordures: #334155;
            --input-bg: #1e293b;
            --shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
        }

        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', system-ui, sans-serif; transition: background-color 0.3s, border-color 0.3s; }
        body { background-color: var(--bg-principal); color: var(--texte-principal); padding-bottom: 100px; }

        /* TOAST NOTIFICATION */
        #toastNotification {
            position: fixed; top: -100px; left: 50%; transform: translateX(-50%);
            background: #0f172a; color: #fff; padding: 12px 24px; border-radius: 30px;
            font-size: 13px; font-weight: 700; box-shadow: 0 10px 25px rgba(0,0,0,0.2);
            z-index: 9999; display: flex; align-items: center; gap: 8px;
            border: 1px solid var(--primary); transition: top 0.4s ease;
        }
        #toastNotification.show { top: 20px; }

        /* TOP BAR */
        .top-bar-actions { max-width: 600px; margin: 10px auto; padding: 0 15px; display: flex; justify-content: space-between; align-items: center; gap: 10px; }
        .right-actions { display: flex; gap: 8px; }
        .theme-btn, .sos-btn, .share-btn {
            background: var(--bg-carte); border: 1px solid var(--bordures); color: var(--texte-principal);
            padding: 8px 14px; border-radius: 20px; font-size: 12px; font-weight: bold; cursor: pointer;
            display: flex; align-items: center; gap: 6px; box-shadow: var(--shadow);
        }
        .sos-btn { background: #ef4444; color: white; border-color: #ef4444; }
        .share-btn { background: var(--success); color: white; border-color: var(--success); }
        .wallet-badge { background: linear-gradient(135deg, #1e293b, #0f172a); color: var(--success); border: 1px solid var(--success); padding: 8px 15px; border-radius: 20px; font-size: 12px; font-weight: 800; display: flex; align-items: center; gap: 6px; }

        /* BANNER ACCUEIL */
        .header-cover-only { max-width: 570px; margin: 12px auto; background: #0f172a center/cover no-repeat; border-radius: 16px; height: 170px; position: relative; overflow: hidden; box-shadow: var(--shadow); border: 1px solid var(--bordures); }
        .hero-overlay { position: absolute; top:0; left:0; width:100%; height:100%; background: rgba(255, 255, 255, 0.75); }
        [data-theme="dark"] .hero-overlay { background: rgba(15, 23, 42, 0.8); }
        .hero-content { position: relative; z-index: 2; padding: 30px 20px; height: 100%; display: flex; flex-direction: column; justify-content: center; }
        .hero-content h1 { font-size: 24px; font-weight: 900; text-transform: uppercase; color: var(--texte-principal); }
        .hero-content h1 span { color: var(--primary); }
        .hero-content p { color: var(--texte-secondaire); font-size: 13px; font-weight: 700; margin-top: 4px; }
        
        .network-status { display: flex; align-items: center; gap: 6px; font-size: 11px; font-weight: bold; color: var(--success); margin-top: 8px; }
        .pulse-dot { width: 8px; height: 8px; background-color: var(--success); border-radius: 50%; animation: dotPulse 1.5s infinite; }
        @keyframes dotPulse { 0% { opacity: 0.4; transform: scale(0.9); } 50% { opacity: 1; transform: scale(1.1); } 100% { opacity: 0.4; transform: scale(0.9); } }

        /* FIL INFO DÉFILANT */
        .ad-banner-container { max-width: 600px; margin: 12px auto; padding: 0 15px; }
        .ad-box-moving {
            background: linear-gradient(90deg, #0f172a, #1e293b); color: #f8fafc; border-radius: 14px; padding: 12px;
            display: flex; align-items: center; gap: 15px; border: 1.5px solid #eab308; overflow: hidden; box-shadow: var(--shadow);
        }
        .ad-static-badge { background: #eab308; color: #0f172a; font-size: 10px; font-weight: 900; padding: 4px 8px; border-radius: 6px; text-transform: uppercase; shrink: 0; }
        .ad-marquee-zone { flex-grow: 1; overflow: hidden; white-space: nowrap; }
        .ad-marquee-text { display: inline-block; padding-left: 100%; font-size: 13px; font-weight: 700; color: #f1f5f9; animation: marqueeEffect 22s linear infinite; }
        @keyframes marqueeEffect { 0% { transform: translate3d(0, 0, 0); } 100% { transform: translate3d(-100%, 0, 0); } }
        .ad-moving-link { background: #eab308; color: #0f172a; padding: 5px 12px; border-radius: 6px; text-decoration: none; font-size: 11px; font-weight: 700; shrink: 0; }

        /* TABS NAVIGATION */
        .main-navigation-tabs { max-width: 600px; margin: 15px auto; padding: 0 15px; display: flex; gap: 8px; }
        .nav-tab-btn { flex: 1; background: var(--bg-carte); border: 2px solid var(--bordures); padding: 12px 8px; border-radius: 14px; cursor: pointer; display: flex; flex-direction: column; align-items: center; gap: 6px; font-weight: 800; font-size: 12px; color: var(--texte-principal); box-shadow: var(--shadow); }
        .nav-tab-btn i { font-size: 18px; color: var(--texte-secondaire); }
        .nav-tab-btn.active { border-color: var(--primary); background: rgba(255, 94, 0, 0.03); }
        .nav-tab-btn.active i { color: var(--primary); }
        
        .app-section-panel { display: none; }
        .app-section-panel.active { display: block; }

        /* BOUTIQUES PARTENAIRES */
        .showcase-section { max-width: 600px; margin: 15px auto; padding: 0 15px; }
        .showcase-title { font-size: 13px; text-transform: uppercase; font-weight: 800; color: var(--primary); margin-bottom: 8px; display: flex; align-items: center; gap: 6px; }
        .showcase-grid { display: flex; gap: 12px; overflow-x: auto; padding-bottom: 10px; scrollbar-width: none; }
        .shop-card { min-width: 160px; max-width: 160px; background: var(--bg-carte); border: 1px solid var(--bordures); border-radius: 14px; padding: 12px; box-shadow: var(--shadow); text-align: center; }
        .shop-card img, .shop-card video { width: 100%; height: 90px; border-radius: 10px; object-fit: cover; margin-bottom: 6px; background: #000; }
        .shop-card h5 { font-size: 13px; font-weight: 700; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
        .shop-card p { font-size: 11px; color: var(--success); font-weight: 800; margin: 2px 0; }
        .shop-btn-group { display: flex; gap: 4px; margin-top: 6px; }
        .shop-btn-action { flex: 1; padding: 6px; border-radius: 6px; color: white; border: none; font-size: 10px; font-weight: bold; cursor: pointer; text-decoration: none; display: flex; align-items: center; justify-content: center; gap: 3px; }

        /* IMMOBILIER */
        .immo-grid { display: flex; flex-direction: column; gap: 14px; padding: 0 15px; max-width: 600px; margin: 0 auto; }
        .immo-card { background: var(--bg-carte); border-radius: 16px; border: 1px solid var(--bordures); overflow: hidden; box-shadow: var(--shadow); display: flex; flex-direction: column; }
        .immo-img-wrapper { height: 160px; width: 100%; background: #0f172a center/cover no-repeat; position: relative; }
        .immo-img-wrapper video { width: 100%; height: 100%; object-fit: cover; }
        .immo-price-badge { position: absolute; bottom: 10px; left: 10px; background: var(--primary); color: white; padding: 4px 10px; border-radius: 8px; font-size: 12px; font-weight: 800; z-index: 5; }
        .immo-type-badge { position: absolute; top: 10px; right: 10px; background: rgba(15, 23, 42, 0.75); backdrop-filter: blur(4px); color: white; padding: 4px 8px; border-radius: 6px; font-size: 10px; font-weight: bold; text-transform: uppercase; z-index: 5; }
        .immo-body { padding: 15px; }
        .immo-body h4 { font-size: 15px; font-weight: 800; margin-bottom: 4px; }
        .immo-details { font-size: 12px; color: var(--texte-secondaire); font-weight: 600; display: flex; flex-direction: column; gap: 2px; }

        /* PROFIL DIRECTION */
        .owner-profile-card { max-width: 600px; margin: 15px auto; padding: 0 15px; }
        .owner-box { background: linear-gradient(135deg, var(--primary), #ff4500); border-radius: 16px; padding: 15px; color: white; display: flex; align-items: center; justify-content: space-between; box-shadow: var(--shadow); }
        .owner-flex-left { display: flex; align-items: center; gap: 12px; }
        .owner-avatar-img { width: 52px; height: 52px; border-radius: 50%; object-fit: cover; border: 2px solid white; background: rgba(255,255,255,0.2); }
        .owner-info h2 { font-size: 16px; font-weight: 800; }
        .owner-info p { font-size: 11px; opacity: 0.9; font-weight: 600; text-transform: uppercase; }
        .btn-owner-wa { background: #fff; color: var(--primary); padding: 8px 14px; border-radius: 10px; text-decoration: none; font-size: 12px; font-weight: 800; display: flex; align-items: center; gap: 6px; box-shadow: 0 4px 10px rgba(0,0,0,0.1); }

        /* DIGITAL VCARD MODAL */
        .vcard-modal { display: none; background: rgba(15,23,42,0.85); position: fixed; top:0; left:0; width:100%; height:100%; z-index:10000; align-items:center; justify-content:center; padding:20px; backdrop-filter: blur(5px); }
        .vcard-box { background: var(--bg-carte); border-radius: 24px; padding: 25px; max-width: 350px; width:100%; box-shadow: var(--shadow); border: 2px solid var(--primary); text-align:center; position:relative; }
        .vcard-qr-mock { width: 140px; height: 140px; margin: 15px auto; background: #fff; padding: 10px; border: 2px dashed var(--texte-secondaire); display: flex; flex-wrap: wrap; gap: 4px; justify-content: center; align-content: center; }
        .vcard-qr-pixel { width:12px; height:12px; background:#0f172a; border-radius:2px; }
        .vcard-close-btn { background: #ef4444; color:white; border:none; padding:8px 16px; border-radius:12px; font-weight:bold; margin-top:15px; cursor:pointer; width:100%; }

        /* ESTIMATEUR */
        .tools-grid { max-width: 600px; margin: 15px auto; padding: 0 15px; }
        .tool-panel { background: var(--bg-carte); border: 1px solid var(--bordures); border-radius: 16px; padding: 15px; box-shadow: var(--shadow); margin-bottom: 12px; }
        .tool-panel h3 { font-size: 13px; margin-bottom: 10px; text-transform: uppercase; color: var(--primary); display: flex; align-items: center; gap: 6px; }
        .calc-row { display: flex; gap: 8px; }
        .calc-select, .calc-btn { padding: 11px; border-radius: 10px; border: 1px solid var(--bordures); background: var(--input-bg); color: var(--texte-principal); font-size: 12px; font-weight: 600; }
        .calc-select { flex: 2; outline: none; }
        .calc-btn { flex: 1; background: var(--primary); color: white; border: none; font-weight: bold; cursor: pointer; }
        .calc-result { background: var(--bg-principal); padding: 12px; border-radius: 10px; margin-top: 10px; text-align: center; font-size: 13px; font-weight: 700; border: 1px dashed var(--bordures); }
        
        /* SURGE PRICE */
        .surge-toggle-container { margin-top: 10px; display: flex; align-items: center; justify-content: space-between; background: rgba(255, 94, 0, 0.05); padding: 8px 12px; border-radius: 10px; border: 1px solid rgba(255, 94, 0, 0.15); }
        .surge-label { font-size: 11px; font-weight: bold; color: var(--primary); display: flex; align-items: center; gap: 5px; }
        .switch { position: relative; display: inline-block; width: 38px; height: 22px; }
        .switch input { opacity: 0; width: 0; height: 0; }
        .slider { position: absolute; cursor: pointer; top: 0; left: 0; right: 0; bottom: 0; background-color: #ccc; transition: .3s; border-radius: 34px; }
        .slider:before { position: absolute; content: ""; height: 16px; width: 16px; left: 3px; bottom: 3px; background-color: white; transition: .3s; border-radius: 50%; }
        input:checked + .slider { background-color: var(--primary); }
        input:checked + .slider:before { transform: translateX(16px); }

        .grid-prices-btn { background: none; border: none; color: var(--texte-secondaire); font-size: 11px; font-weight: bold; text-decoration: underline; cursor: pointer; margin-top: 10px; display: block; }
        .grid-prices-table { display: none; width: 100%; border-collapse: collapse; margin-top: 10px; font-size: 12px; }
        .grid-prices-table th, .grid-prices-table td { border: 1px solid var(--bordures); padding: 8px; text-align: left; }
        .grid-prices-table th { background: var(--bg-principal); color: var(--primary); font-weight: bold; }

        /* COMPTEURS LIVE */
        .stats-container { display: flex; gap: 10px; max-width: 600px; margin: 15px auto; padding: 0 15px; }
        .stat-card { flex: 1; background: var(--bg-carte); border: 1px solid var(--bordures); border-radius: 12px; padding: 12px; text-align: center; box-shadow: var(--shadow); }
        .stat-card h4 { font-size: 10px; color: var(--texte-secondaire); text-transform: uppercase; font-weight: 800; }
        .stat-card p { font-size: 20px; font-weight: 900; color: var(--primary); margin-top: 2px; }

        /* FILTRES */
        .type-tabs { max-width: 600px; margin: 15px auto 5px auto; padding: 0 15px; display: flex; gap: 6px; }
        .tab-btn { flex: 1; padding: 11px; background: var(--bg-carte); border: 1px solid var(--bordures); color: var(--texte-principal); border-radius: 12px; cursor: pointer; font-weight: 800; font-size: 12px; }
        .tab-btn.active { background: var(--primary); color: white; border-color: var(--primary); }
        
        .search-box { max-width: 600px; margin: 10px auto; padding: 0 15px; display: flex; gap: 8px; align-items: center; }
        .search-input { flex: 1.5; }
        .filter-select-wrapper { flex: 1; display: flex; gap: 4px; align-items: center; }
        .search-input, .filter-select { width: 100%; background: var(--input-bg); border: 1px solid var(--bordures); padding: 12px; border-radius: 12px; color: var(--texte-principal); font-size: 13px; font-weight: 600; outline: none; box-shadow: var(--shadow); }
        .geo-btn { background: var(--primary); color: white; border: none; padding: 12px; border-radius: 12px; cursor: pointer; display: flex; align-items: center; justify-content: center; box-shadow: var(--shadow); }

        /* PRESTATAIRES */
        .drivers-list { padding: 0 15px; display: flex; flex-direction: column; gap: 12px; max-width: 600px; margin: 0 auto; }
        .driver-card { background: var(--bg-carte); border-radius: 16px; padding: 15px; display: flex; align-items: center; justify-content: space-between; gap: 10px; border: 1px solid var(--bordures); box-shadow: var(--shadow); }
        .driver-avatar-img { width: 50px; height: 50px; border-radius: 50%; object-fit: cover; border: 2px solid var(--primary); shrink: 0; }
        .avatar-placeholder { width: 50px; height: 50px; border-radius: 50%; background: #fff7ed; border: 2px solid var(--primary); display: flex; align-items: center; justify-content: center; font-weight: bold; color: var(--primary); shrink: 0; }
        .driver-info { flex-grow: 1; margin-left: 5px; }
        .driver-info h3 { font-size: 15px; font-weight: 700; display: flex; align-items: center; gap: 5px; }
        .badge-elite { color: #eab308; font-size: 12px; }
        .driver-info .details { font-size: 11px; color: var(--texte-secondaire); margin: 2px 0; font-weight: 600; }
        
        .status-badge { display: inline-block; font-size: 9px; padding: 2px 6px; border-radius: 8px; font-weight: 800; text-transform: uppercase; margin-top: 3px; }
        .status-badge.online { background: #dcfce7; color: #15803d; animation: pulseGlow 2s infinite; }
        .status-badge.offline { background: #f1f5f9; color: #475569; }

        .action-group { display: flex; flex-direction: column; gap: 6px; shrink: 0; }
        .btn-action { padding: 8px 14px; border-radius: 8px; text-decoration: none; font-weight: 800; font-size: 11px; text-align: center; color: white; cursor: pointer; border: none; }
        .btn-w { background-color: var(--success); }
        .btn-c { background-color: var(--primary); }

        /* AVIS */
        .reviews-section { max-width: 600px; margin: 15px auto; padding: 0 15px; }
        .reviews-title { font-size: 12px; text-transform: uppercase; font-weight: 800; color: var(--success); margin-bottom: 6px; display: flex; align-items: center; gap: 6px; }
        .reviews-box { background: var(--bg-carte); border: 1px dashed var(--bordures); padding: 15px; border-radius: 12px; font-size: 12px; font-style: italic; font-weight: 600; text-align: center; color: var(--texte-secondaire); box-shadow: var(--shadow); line-height: 1.5; margin-bottom: 10px; }

        /* ADMIN STYLE SECURE */
        .admin-section { max-width: 600px; margin: 25px auto; padding: 0 15px; text-align: center; }
        .admin-toggle-btn { background: #0f172a; color: #fff; border: 1px solid #334155; padding: 12px; border-radius: 12px; width: 100%; font-size: 12px; font-weight: 800; cursor: pointer; box-shadow: var(--shadow); }
        .admin-panel { display: none; background: var(--bg-carte); border: 2px solid #ef4444; border-radius: 20px; padding: 20px; margin-top: 15px; text-align: left; box-shadow: var(--shadow); }
        .admin-panel h2 { font-size: 14px; font-weight: 900; text-transform: uppercase; color: #ef4444; margin-top: 20px; margin-bottom: 10px; border-bottom: 1px solid var(--bordures); padding-bottom: 4px; }
        .form-group { margin-bottom: 12px; }
        .form-control { width: 100%; padding: 11px; border-radius: 10px; border: 1px solid var(--bordures); background: var(--input-bg); color: var(--texte-principal); font-size: 13px; font-weight: 600; outline: none; }
        .btn-submit { background: var(--primary); color: white; border: none; padding: 12px; border-radius: 10px; font-weight: bold; cursor: pointer; width: 100%; font-size: 13px; box-shadow: 0 4px 10px rgba(0,0,0,0.05); }
        .log-box { background: #0f172a; color: #64748b; padding: 12px; border-radius: 10px; font-size: 11px; max-height: 150px; overflow-y: auto; line-height: 1.6; }
        .analytics-container { background: var(--bg-principal); border-radius: 12px; padding: 12px; margin-bottom: 15px; border: 1px solid var(--bordures); display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
        .analytics-card { background: var(--bg-carte); padding: 10px; border-radius: 8px; text-align: center; border: 1px solid var(--bordures); }
        .analytics-card h4 { font-size: 10px; color: var(--texte-secondaire); text-transform: uppercase; }
        .analytics-card p { font-size: 15px; font-weight: 800; color: var(--purple); margin-top: 2px; }
        
        /* TABLEAU DE SUPPRESSION EXCLUSIF DG */
        .admin-table-secure { width: 100%; border-collapse: collapse; font-size: 11px; margin-top: 8px; }
        .admin-table-secure th, .admin-table-secure td { border: 1px solid var(--bordures); padding: 6px; text-align: left; }
        .admin-table-secure th { background: #f1f5f9; font-weight: bold; color: var(--texte-principal); }
        .btn-del-secure { background: #ef4444; color: white; border: none; padding: 4px 8px; border-radius: 4px; font-weight: bold; cursor: pointer; font-size: 10px; }
    </style>
</head>
<body>

    <div id="toastNotification"><i class="fas fa-check-circle" style="color:var(--success);"></i> <span id="toastMessage">Action effectuée</span></div>

    <div class="vcard-modal" id="vcardModal">
        <div class="vcard-box">
            <h3 style="font-size:16px; font-weight:900; color:var(--primary)" id="vcName">Nom Directeur</h3>
            <p style="font-size:11px; color:var(--texte-secondaire);" id="vcTitle">Titre Officiel</p>
            <div class="vcard-qr-mock">
                <div class="vcard-qr-pixel"></div><div class="vcard-qr-pixel" style="background:transparent;"></div><div class="vcard-qr-pixel"></div><div class="vcard-qr-pixel"></div><div class="vcard-qr-pixel"></div>
                <div class="vcard-qr-pixel"></div><div class="vcard-qr-pixel"></div><div class="vcard-qr-pixel" style="background:transparent;"></div><div class="vcard-qr-pixel"></div><div class="vcard-qr-pixel"></div>
            </div>
            <p style="font-size:11px; font-weight:bold; color:var(--success);"><i class="fas fa-bolt"></i> Pass Horizon Valide</p>
            <button class="vcard-close-btn" onclick="closeVCard()">Fermer</button>
        </div>
    </div>

    <div class="top-bar-actions">
        <div class="wallet-badge"><i class="fas fa-shield-halved"></i> Horizon Monkpakpato</div>
        <div class="right-actions">
            <button class="share-btn" onclick="sharePlatform()"><i class="fas fa-share-alt"></i> Partager</button>
            <a href="tel:2290160619718" class="sos-btn"><i class="fas fa-phone-alt"></i> SOS</a>
            <button class="theme-btn" onclick="toggleTheme()">🌙 Mode</button>
        </div>
    </div>

    <div class="header-cover-only" id="mainHeroBanner">
        <div class="hero-overlay"></div>
        <div class="hero-content">
            <h1>Horizon <span>Monkpakpato</span></h1>
            <p>Réseau d'Élite Secrêt : Transports, Boutiques & Immobilier</p>
            <div class="network-status">
                <div class="pulse-dot"></div> Contrôle Exclusif DG Souverain Actif
            </div>
        </div>
    </div>

    <div class="ad-banner-container">
        <div class="ad-box-moving">
            <div class="ad-static-badge">Alerte Kpakpato</div>
            <div class="ad-marquee-zone"><div class="ad-marquee-text" id="adMovingContent">Système en ligne.</div></div>
            <a href="#" target="_blank" class="ad-moving-link" id="adMovingLink">Discuter</a>
        </div>
    </div>

    <div class="search-box" style="margin-top:5px; margin-bottom:5px;">
        <input type="text" id="globalUnifiedSearch" class="search-input" placeholder="🔍 Recherche globale (Quartier, commerce, villa, zem...)" oninput="triggerGlobalFilter()" style="border: 2px solid var(--primary); padding:14px;">
    </div>

    <div class="main-navigation-tabs">
        <button class="nav-tab-btn active" onclick="switchSection('transport', this)"><i class="fas fa-motorcycle"></i> Transport & Colis</button>
        <button class="nav-tab-btn" onclick="switchSection('immobilier', this)"><i class="fas fa-building"></i> Immobilier</button>
    </div>

    <div id="section-transport" class="app-section-panel active">
        <div class="showcase-section">
            <div class="showcase-title">🛒 Boutiques Partenaires & Commandes Directes</div>
            <div class="showcase-grid" id="showcaseContainer"></div>
        </div>

        <div class="owner-profile-card">
            <div class="owner-box" id="ownerBoxContainer"></div>
        </div>

        <div class="tools-grid">
            <div class="tool-panel">
                <h3>🧮 Estimateur Automatique de Tarifs</h3>
                <div class="calc-row">
                    <select id="calcType" class="calc-select">
                        <option value="500">🏍️ Déplacement urbain standard</option>
                        <option value="1200">🏍️ Trajet intercommunal</option>
                        <option value="1500">📦 Livraison colis standard</option>
                        <option value="3000">📦 Livraison fret lourd / urgent</option>
                    </select>
                    <button class="calc-btn" onclick="calculateFare()">Estimer</button>
                </div>
                
                <div class="surge-toggle-container">
                    <div class="surge-label"><i class="fas fa-cloud-bolt"></i> Heures de Pointe / Intempéries (+25%)</div>
                    <label class="switch">
                        <input type="checkbox" id="surgeSwitch" onchange="calculateFare()">
                        <span class="slider"></span>
                    </label>
                </div>

                <div class="calc-result" id="fareResult">Sélectionnez une option pour simuler le prix en FCFA.</div>
                
                <button class="grid-prices-btn" onclick="togglePricesTable()">📋 Voir la grille officielle</button>
                <table class="grid-prices-table" id="pricesTable">
                    <thead><tr><th>Prestation</th><th>Tarif Indicatif</th></tr></thead>
                    <tbody>
                        <tr><td>Urbain Standard</td><td>500 - 800 FCFA</td></tr>
                        <tr><td>Interurbain / Communes</td><td>1200 - 2000 FCFA</td></tr>
                        <tr><td>Livraison standard caisson</td><td>1500 FCFA</td></tr>
                        <tr><td>Livraison Colis Lourd</td><td>3000 FCFA</td></tr>
                    </tbody>
                </table>
            </div>
        </div>

        <div class="stats-container">
            <div class="stat-card"><h4>Conducteurs Zems</h4><p id="countZem">0</p></div>
            <div class="stat-card"><h4>Livreurs Actifs</h4><p id="countLiv">0</p></div>
        </div>

        <div class="type-tabs">
            <button class="tab-btn active" onclick="filterByType('all', this)">Tous</button>
            <button class="tab-btn" onclick="filterByType('moto', this)">Zems</button>
            <button class="tab-btn" onclick="filterByType('box', this)">Livreurs</button>
        </div>

        <div class="search-box">
            <input type="text" id="searchInput" class="search-input" placeholder="🔍 Filtrer par quartier, axe...">
            <div class="filter-select-wrapper">
                <select id="cityFilter" class="filter-select"></select>
                <button class="geo-btn" onclick="triggerGeoSim()"><i class="fas fa-crosshairs"></i></button>
            </div>
        </div>

        <div class="drivers-list" id="driversContainer"></div>
    </div>

    <div id="section-immobilier" class="app-section-panel">
        <div class="search-box">
            <input type="text" id="immoSearchInput" class="search-input" placeholder="🔍 Filtrer (Chambre, parcelle, boutique)..." oninput="renderImmo()">
            <select id="immoCityFilter" class="filter-select" onchange="renderImmo()"></select>
        </div>
        <div class="immo-grid" id="immoContainer"></div>
    </div>

    <div class="reviews-section">
        <div class="reviews-title"><i class="fas fa-star" style="color: #eab308;"></i> Évaluation & Avis de la Communauté</div>
        <div class="reviews-box" id="reviewsContainer">Chargement des avis...</div>
    </div>

    <div class="admin-section">
        <button class="admin-toggle-btn" onclick="openAdminPanel()">🔐 Administration Supérieure Globale (Contrôle Exclusif DG)</button>
        
        <div class="admin-panel" id="adminPanel">
            
            <h2>📊 Business Intelligence & Statistiques Financières</h2>
            <div class="analytics-container">
                <div class="analytics-card"><h4>Volume Simulations</h4><p id="statSimCount">0</p></div>
                <div class="analytics-card"><h4>Chiffre Estimé (FCFA)</h4><p id="statFinancialVolume" style="color:var(--success);">0</p></div>
            </div>

            <h2>📊 Suivi de Traçabilité Système</h2>
            <div class="log-box" id="logBoxContainer">Aucun log.</div>

            <h2>🖼️ Image d'En-tête de l'Application</h2>
            <div class="form-group" style="background:rgba(59,130,246,0.04); padding:12px; border-radius:10px; border:1px solid var(--bordures);">
                <label>1. Sélectionner la photo :</label>
                <input type="file" id="heroFileGallery" class="form-control" accept="image/*" style="margin-bottom:8px;">
                <button type="button" class="btn-submit" style="background:var(--success);" onclick="triggerConfirmHeroImage()">✅ Confirmer le déploiement de l'en-tête</button>
            </div>

            <h2>👑 Profil Direction Générale</h2>
            <div class="form-group" style="background:rgba(255,94,0,0.03); padding:12px; border-radius:10px;">
                <input type="text" id="cfgOwnerName" class="form-control" placeholder="Nom du Directeur" style="margin-bottom:6px;">
                <input type="text" id="cfgOwnerTitle" class="form-control" placeholder="Titre Officiel" style="margin-bottom:6px;">
                <label>Changer la photo DG :</label>
                <input type="file" id="ownerFileGallery" class="form-control" accept="image/*" style="margin-bottom:8px;">
                <button type="button" class="btn-submit" onclick="updateOwnerProfileCard()">✅ Enregistrer et Confirmer le profil DG</button>
            </div>

            <h2>📢 Message Défilant Principal</h2>
            <div class="form-group">
                <input type="text" id="cfgAdText" class="form-control" placeholder="Texte de l'alerte">
                <input type="text" id="cfgAdPhone" class="form-control" placeholder="WhatsApp Lié" style="margin-top:4px;">
                <button type="button" class="btn-submit" style="margin-top:6px;" onclick="saveMovingAd()">✅ Mettre à jour l'Info</button>
            </div>

            <h2>🛒 Ajouter une Boutique (Lourde Acceptée)</h2>
            <div class="form-group" style="background:rgba(59,130,246,0.03); padding:12px; border-radius:10px;">
                <input type="text" id="shopName" class="form-control" placeholder="Nom du Commerce" style="margin-bottom:5px;">
                <input type="text" id="shopPromo" class="form-control" placeholder="Offre / Spécialité (Ex: Vins Bio)" style="margin-bottom:5px;">
                <input type="text" id="shopPhone" class="form-control" placeholder="Numéro WhatsApp/Appel" style="margin-bottom:5px;">
                <label>Média (Image ou Vidéo lourde) :</label>
                <input type="file" id="shopFileGallery" class="form-control" accept="image/*,video/*" style="margin-bottom:8px;">
                <button type="button" class="btn-submit" style="background:var(--accent-blue);" onclick="addNewShopLocal()">✅ Confirmer le déploiement Boutique</button>
            </div>

            <h2>🏢 Publier une Annonce Immobilière</h2>
            <div class="form-group" style="background:rgba(34,197,94,0.03); padding:12px; border-radius:10px;">
                <input type="text" id="immoTitle" class="form-control" placeholder="Titre de l'annonce" style="margin-bottom:5px;">
                <input type="number" id="immoPrice" class="form-control" placeholder="Prix (FCFA)" style="margin-bottom:5px;">
                <input type="text" id="immoZone" class="form-control" placeholder="Quartier / Emplacement" style="margin-bottom:5px;">
                <select id="immoCity" class="form-control" style="margin-bottom:5px;"></select>
                <select id="immoType" class="form-control" style="margin-bottom:5px;">
                    <option value="location">Chambre / Appartement à Louer 🔑</option>
                    <option value="vente">Parcelle / Maison à Vendre 🏷️</option>
                    <option value="boutique">Boutique / Magasin à Louer 🏪</option>
                </select>
                <input type="text" id="immoPhone" class="form-control" placeholder="Numéro de contact du bien" style="margin-bottom:5px;">
                <label>Média du bien (Image ou Vidéo) :</label>
                <input type="file" id="immoFileGallery" class="form-control" accept="image/*,video/*" style="margin-bottom:8px;">
                <button type="button" class="btn-submit" style="background:var(--success);" onclick="addNewImmoLocal()">✅ Confirmer la publication Immo</button>
            </div>

            <h2>➕ Ajouter un Prestataire Terrain (Zem / Livreur)</h2>
            <div style="background:rgba(15,23,42,0.02); padding:12px; border-radius:10px; border:1px solid var(--bordures); margin-bottom: 20px;">
                <input type="text" id="dName" class="form-control" placeholder="Nom complet" style="margin-bottom:5px;">
                <input type="text" id="dPhone" class="form-control" placeholder="Numéro WhatsApp" style="margin-bottom:5px;">
                <input type="text" id="dZone" class="form-control" placeholder="Axe routier ou Quartier" style="margin-bottom:5px;">
                <select id="dCity" class="form-control" style="margin-bottom:5px;"></select>
                <select id="dType" class="form-control" style="margin-bottom:5px;"><option value="moto">Moto Taxi (Zem)</option><option value="box">Livreur avec Caisson</option></select>
                <select id="dStatus" class="form-control" style="margin-bottom:5px;"><option value="oui">Disponible Immédiatement 🟢</option><option value="non">Occupé / Hors ligne 🔴</option></select>
                <div class="checkbox-group" style="margin-bottom:10px;">
                    <input type="checkbox" id="dElite">
                    <label for="dElite" style="color:#eab308; font-weight:bold;">⭐ Badge Certifié Horizon Élite</label>
                </div>
                <label>Photo du prestataire :</label>
                <input type="file" id="driverFileGallery" class="form-control" accept="image/*" style="margin-bottom:8px;">
                <button type="button" class="btn-submit" onclick="saveDriverFormActionDirect()">✅ Confirmer l'enregistrement</button>
            </div>

            <h2>⭐ Injecter un Témoignage Client Réel (Kpakpato Feedback)</h2>
            <div class="form-group" style="background:rgba(139,92,246,0.04); padding:12px; border-radius:10px; border:1px dashed var(--purple);">
                <textarea id="newReviewText" class="form-control" rows="2" placeholder="Ex: 'Meilleur service sur l'axe Glazoué-Dassa...'"></textarea>
                <button type="button" class="btn-submit" style="background:var(--purple); margin-top:6px;" onclick="addReviewLocal()">✅ Publier l'Avis Client</button>
            </div>

            <h2 style="color: #ef4444;"><i class="fas fa-lock"></i> ZONE DE SUPPRESSION SOUVERAINE (DG UNIQUE)</h2>
            
            <p style="font-size: 11px; font-weight: bold; margin-top:10px;">🗑 Orographie des Boutiques :</p>
            <table class="admin-table-secure">
                <thead><tr><th>Nom</th><th>Action Exclusive DG</th></tr></thead>
                <tbody id="adminShopsList"></tbody>
            </table>

            <p style="font-size: 11px; font-weight: bold; margin-top:15px;">🗑️ Gestion du Parc Immobilier :</p>
            <table class="admin-table-secure">
                <thead><tr><th>Titre du Bien</th><th>Action Exclusive DG</th></tr></thead>
                <tbody id="adminImmoList"></tbody>
            </table>

            <p style="font-size: 11px; font-weight: bold; margin-top:15px;">🗑️ Gestion des Prestataires (Zems/Livreurs) :</p>
            <table class="admin-table-secure">
                <thead><tr><th>Nom</th><th>Action Exclusive DG</th></tr></thead>
                <tbody id="adminDriversList"></tbody>
            </table>

        </div>
    </div>

    <script>
        const DEFAULT_HERO = "https://images.unsplash.com/photo-1619642751034-765dfdf7c58e?auto=format&fit=crop&w=600&q=80";
        const DEFAULT_IMMO = "https://images.unsplash.com/photo-1564013799919-ab600027ffc6?auto=format&fit=crop&w=600&q=80";
        let currentTypeFilter = 'all';
        let citiesList = ["Bohicon", "Abomey", "Covè", "Zakpota", "Allada", "Dassa-Zoumé", "Glazoué", "Cotonou"];
        
        let totalSimulations = parseInt(localStorage.getItem('hz_stat_sims')) || 0;
        let totalFinancialVolume = parseInt(localStorage.getItem('hz_stat_money')) || 0;

        let ownerProfile = JSON.parse(localStorage.getItem('hz_ownerProfile')) || { name: "Aïmô Claude T.", title: "Direction Générale Horizon", phone: "0160619718", avatar: "" };
        let activeAd = JSON.parse(localStorage.getItem('hz_activeAd')) || { text: "✨ Réseau Horizon Monkpakpato sécurisé : Tarifs ultra compétitifs au Bénin !", phone: "0160619718" };
        let heroImageUrl = localStorage.getItem('hz_heroImageUrl') || DEFAULT_HERO;
        
        let dataset = JSON.parse(localStorage.getItem('hz_dataset')) || [
            { id: "l_1", name: "Koffi Mensah", phone: "0160619718", zone: "Gare Centrale", city: "Bohicon", type: "moto", status: "oui", isElite: true, avatar: "" }
        ];
        let shops = JSON.parse(localStorage.getItem('hz_shops')) || [
            { id: "s_1", name: "Vitrine Vins de Banane Bio", promo: "Production artisanale Bio", phone: "0160619718", img: "", isVideo: false }
        ];
        let realEstate = JSON.parse(localStorage.getItem('hz_immo')) || [
            { id: "i_1", title: "Appartement de standing meublé", price: "45000", zone: "Axe Dassa-Glazoué", city: "Dassa-Zoumé", type: "location", phone: "0160619718", img: "", isVideo: false }
        ];
        let clientReviews = JSON.parse(localStorage.getItem('hz_reviews')) || [
            '"Service ultra rapide sur l\'axe Bohicon-Dassa, je recommande fortement Horizon !" - Léa K.',
            '"Le système de livraison par caisson protège super bien les colis." - M. Géraud',
            '"J\'ai trouvé ma boutique à louer à Glazoué en 24h grâce au réseau Monkpakpato !" - Syntyche B.'
        ];
        let localLogs = JSON.parse(localStorage.getItem('hz_logs')) || [];

        function compressAndProcessFile(file, maxWidth, callback) {
            if (!file) { callback(""); return; }
            if (file.type.startsWith("video/")) {
                let videoUrl = URL.createObjectURL(file);
                callback(videoUrl, true);
                return;
            }
            const reader = new FileReader();
            reader.onload = function(e) {
                const img = new Image();
                img.onload = function() {
                    const canvas = document.createElement("canvas");
                    let width = img.width; let height = img.height;
                    if (width > maxWidth) { height = Math.round((height * maxWidth) / width); width = maxWidth; }
                    canvas.width = width; canvas.height = height;
                    const ctx = canvas.getContext("2d"); ctx.drawImage(img, 0, 0, width, height);
                    const compressedBase64 = canvas.toDataURL("image/jpeg", 0.7);
                    callback(compressedBase64, false);
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        }

        function showNotification(msg) {
            const toast = document.getElementById('toastNotification');
            document.getElementById('toastMessage').innerText = msg;
            toast.classList.add('show');
            setTimeout(() => { toast.classList.remove('show'); }, 3000);
        }

        function logAction(type, info) {
            let time = new Date().toLocaleTimeString('fr-FR');
            localLogs.unshift(`⏱️ <b>${time}</b> | 🏷️ <b>${type}</b> : ${info}`);
            if(localLogs.length > 15) localLogs.pop();
            localStorage.setItem('hz_logs', JSON.stringify(localLogs));
            renderLogs();
        }

        function renderLogs() {
            const box = document.getElementById('logBoxContainer');
            if(box) box.innerHTML = localLogs.length ? localLogs.join('') : "Aucun log.";
            if(document.getElementById('statSimCount')) document.getElementById('statSimCount').innerText = totalSimulations;
            if(document.getElementById('statFinancialVolume')) document.getElementById('statFinancialVolume').innerText = totalFinancialVolume.toLocaleString('fr-FR');
        }

        window.switchSection = function(sectionName, btn) {
            document.querySelectorAll('.main-navigation-tabs .nav-tab-btn').forEach(b => b.classList.remove('active'));
            document.querySelectorAll('.app-section-panel').forEach(p => p.classList.remove('active'));
            btn.classList.add('active');
            document.getElementById(`section-${sectionName}`).classList.add('active');
        }

        window.triggerGlobalFilter = function() {
            const query = document.getElementById('globalUnifiedSearch').value.toLowerCase();
            document.getElementById('searchInput').value = query;
            document.getElementById('immoSearchInput').value = query;
            render(); renderImmo();
        }

        window.openVCard = function(name, title) {
            document.getElementById('vcName').innerText = name;
            document.getElementById('vcTitle').innerText = title;
            document.getElementById('vcardModal').style.display = "flex";
        }
        window.closeVCard = function() { document.getElementById('vcardModal').style.display = "none"; }

        window.triggerConfirmHeroImage = function() {
            const fileCtrl = document.getElementById('heroFileGallery');
            if (fileCtrl.files && fileCtrl.files[0]) {
                compressAndProcessFile(fileCtrl.files[0], 800, function(compressedResult) {
                    heroImageUrl = compressedResult;
                    localStorage.setItem('hz_heroImageUrl', heroImageUrl);
                    document.getElementById('mainHeroBanner').style.backgroundImage = `url('${heroImageUrl}')`;
                    showNotification("Nouvel en-tête déployé avec succès !");
                    logAction("En-tête", "Le DG a confirmé et validé la nouvelle image de couverture.");
                    fileCtrl.value = "";
                });
            } else {
                alert("Erreur : Aucun fichier sélectionné ! Veuillez choisir un média d'abord.");
            }
        }

        function renderOwnerProfile() { 
            const container = document.getElementById('ownerBoxContainer');
            if(container) {
                let currentAvatar = ownerProfile.avatar ? `<img src="${ownerProfile.avatar}" class="owner-avatar-img" onclick="openVCard('${ownerProfile.name}','${ownerProfile.title}')" style="cursor:pointer;">` : `<div class="owner-avatar-img" onclick="openVCard('${ownerProfile.name}','${ownerProfile.title}')" style="display:flex; align-items:center; justify-content:center; color: var(--primary); background:white; font-weight:bold; cursor:pointer;"><i class="fas fa-user-tie"></i></div>`;
                container.innerHTML = `
                    <div class="owner-flex-left">
                        ${currentAvatar}
                        <div class="owner-info" onclick="openVCard('${ownerProfile.name}','${ownerProfile.title}')" style="cursor:pointer;">
                            <h2>${ownerProfile.name} <i class="fas fa-qrcode" style="font-size:12px; color:rgba(255,255,255,0.7);"></i></h2>
                            <p>${ownerProfile.title}</p>
                        </div>
                    </div>
                    <a href="https://wa.me/229${ownerProfile.phone}" target="_blank" class="btn-owner-wa"><i class="fab fa-whatsapp"></i> Contacter DG</a>`; 
            }
            if(document.getElementById('cfgOwnerName')) document.getElementById('cfgOwnerName').value = ownerProfile.name;
            if(document.getElementById('cfgOwnerTitle')) document.getElementById('cfgOwnerTitle').value = ownerProfile.title;
        }

        window.updateOwnerProfileCard = function() {
            ownerProfile.name = document.getElementById('cfgOwnerName').value.trim();
            ownerProfile.title = document.getElementById('cfgOwnerTitle').value.trim();
            const fileCtrl = document.getElementById('ownerFileGallery');
            if(fileCtrl.files && fileCtrl.files[0]) {
                compressAndProcessFile(fileCtrl.files[0], 200, function(compressedResult) {
                    ownerProfile.avatar = compressedResult;
                    localStorage.setItem('hz_ownerProfile', JSON.stringify(ownerProfile));
                    renderOwnerProfile(); showNotification("Profil DG validé !"); fileCtrl.value = "";
                });
            } else { 
                localStorage.setItem('hz_ownerProfile', JSON.stringify(ownerProfile));
                renderOwnerProfile(); showNotification("Profil DG mis à jour !");
            }
        }

        window.saveMovingAd = function() {
            activeAd.text = document.getElementById('cfgAdText').value.trim();
            activeAd.phone = document.getElementById('cfgAdPhone').value.trim();
            localStorage.setItem('hz_activeAd', JSON.stringify(activeAd)); 
            renderMovingAd(); showNotification("Alerte actualisée !");
        }
        function renderMovingAd() {
            document.getElementById('adMovingContent').innerText = activeAd.text;
            document.getElementById('adMovingLink').href = `https://wa.me/229${activeAd.phone}`;
        }

        window.addNewShopLocal = function() {
            const name = document.getElementById('shopName').value.trim();
            const promo = document.getElementById('shopPromo').value.trim();
            const phone = document.getElementById('shopPhone').value.trim();
            const fileCtrl = document.getElementById('shopFileGallery');
            if(!name || !promo || !phone) { showNotification("Fiche incomplète."); return; }

            let newShop = { id: "s_" + Date.now(), name, promo, phone, img: "", isVideo: false };
            if(fileCtrl.files && fileCtrl.files[0]) {
                compressAndProcessFile(fileCtrl.files[0], 500, function(processedMedia, isVideo) {
                    newShop.img = processedMedia; newShop.isVideo = isVideo;
                    shops.push(newShop); localStorage.setItem('hz_shops', JSON.stringify(shops));
                    renderShowcase(); renderAdminSecureControls(); clearShopInputs();
                });
            } else { 
                shops.push(newShop); localStorage.setItem('hz_shops', JSON.stringify(shops));
                renderShowcase(); renderAdminSecureControls(); clearShopInputs();
            }
        }

        function clearShopInputs() {
            document.getElementById('shopName').value = ''; document.getElementById('shopPromo').value = '';
            document.getElementById('shopPhone').value = ''; document.getElementById('shopFileGallery').value = '';
            showNotification("Boutique en ligne !");
        }

        window.removeShop = function(id) {
            shops = shops.filter(s => s.id !== id); localStorage.setItem('hz_shops', JSON.stringify(shops));
            renderShowcase(); renderAdminSecureControls(); showNotification("Boutique supprimée par le DG.");
        }

        function renderShowcase() {
            const box = document.getElementById('showcaseContainer'); box.innerHTML = '';
            shops.forEach(s => {
                let mediaElement = `<div style="height:90px; background:var(--bg-principal); border-radius:10px; margin-bottom:6px; display:flex; align-items:center; justify-content:center;"><i class="fas fa-store" style="color:var(--primary); font-size:22px;"></i></div>`;
                if (s.img) {
                    if (s.isVideo) { mediaElement = `<video src="${s.img}" autoplay loop muted playsinline></video>`; } 
                    else { mediaElement = `<img src="${s.img}">`; }
                }
                let div = document.createElement('div'); div.className = 'shop-card';
                div.innerHTML = `
                    ${mediaElement}
                    <h5>${s.name}</h5>
                    <p>${s.promo}</p>
                    <div class="shop-btn-group">
                        <button class="shop-btn-action btn-w" onclick="handleClientAction('${s.name}', 'Boutique WA', 'https://wa.me/229${s.phone}?text=Bonjour, je souhaite commander depuis la boutique ${encodeURIComponent(s.name)}')"><i class="fab fa-whatsapp"></i> Chat</button>
                        <button class="shop-btn-action btn-c" onclick="handleClientAction('${s.name}', 'Appel', 'tel:${s.phone}')"><i class="fas fa-phone-alt"></i> Appel</button>
                    </div>
                `; box.appendChild(div);
            });
        }

        window.addNewImmoLocal = function() {
            const title = document.getElementById('immoTitle').value.trim();
            const price = document.getElementById('immoPrice').value.trim();
            const zone = document.getElementById('immoZone').value.trim();
            const city = document.getElementById('immoCity').value;
            const type = document.getElementById('immoType').value;
            const phone = document.getElementById('immoPhone').value.trim();
            const fileCtrl = document.getElementById('immoFileGallery');

            if(!title || !price || !zone || !phone) { showNotification("Veuillez remplir toute la fiche immo."); return; }
            let item = { id: "i_" + Date.now(), title, price, zone, city, type, phone, img: "", isVideo: false };

            if(fileCtrl.files && fileCtrl.files[0]) {
                compressAndProcessFile(fileCtrl.files[0], 600, function(processedMedia, isVideo) {
                    item.img = processedMedia; item.isVideo = isVideo;
                    realEstate.push(item); localStorage.setItem('hz_immo', JSON.stringify(realEstate));
                    renderImmo(); renderAdminSecureControls(); clearImmoInputs();
                });
            } else { 
                realEstate.push(item); localStorage.setItem('hz_immo', JSON.stringify(realEstate));
                renderImmo(); renderAdminSecureControls(); clearImmoInputs();
            }
        }

        function clearImmoInputs() {
            document.getElementById('immoTitle').value = ''; document.getElementById('immoPrice').value = '';
            document.getElementById('immoZone').value = ''; document.getElementById('immoPhone').value = '';
            document.getElementById('immoFileGallery').value = ''; showNotification("Annonce immo en ligne !");
        }

        window.removeImmo = function(id) {
            realEstate = realEstate.filter(i => i.id !== id); localStorage.setItem('hz_immo', JSON.stringify(realEstate));
            renderImmo(); renderAdminSecureControls(); showNotification("Annonce retirée par le DG.");
        }

        function renderImmo() {
            const box = document.getElementById('immoContainer'); box.innerHTML = '';
            const search = document.getElementById('immoSearchInput').value.toLowerCase();
            const city = document.getElementById('immoCityFilter').value;

            const filtered = realEstate.filter(i => {
                const matchTxt = i.title.toLowerCase().includes(search) || i.zone.toLowerCase().includes(search);
                const matchCity = (city === 'all' || i.city === city);
                return matchTxt && matchCity;
            });

            filtered.forEach(i => {
                let mediaTag = `<div class="immo-img-wrapper" style="background-image: url('${DEFAULT_IMMO}')">`;
                if (i.img) {
                    if (i.isVideo) { mediaTag = `<div class="immo-img-wrapper"><video src="${i.img}" autoplay loop muted playsinline></video>`; } 
                    else { mediaTag = `<div class="immo-img-wrapper" style="background-image: url('${i.img}')">`; }
                }
                let div = document.createElement('div'); div.className = 'immo-card';
                div.innerHTML = `
                    ${mediaTag}
                        <span class="immo-price-badge">${parseInt(i.price).toLocaleString('fr-FR')} FCFA</span>
                        <span class="immo-type-badge">${i.type}</span>
                    </div>
                    <div class="immo-body">
                        <h4>${i.title}</h4>
                        <div class="immo-details">
                            <span>📍 Ville : <b>${i.city}</b></span>
                            <span>Quartier : ${i.zone}</span>
                        </div>
                        <div class="shop-btn-group" style="margin-top:10px;">
                            <button class="shop-btn-action btn-w" onclick="handleClientAction('${i.title}', 'Immo', 'https://wa.me/229${i.phone}?text=Bonjour, je suis intéressé par l\'annonce Immo : ${encodeURIComponent(i.title)}')"><i class="fab fa-whatsapp"></i> Intéressé</button>
                            <button class="shop-btn-action btn-c" onclick="handleClientAction('${i.title}', 'Immo', 'tel:${i.phone}')"><i class="fas fa-phone-alt"></i> Appeler</button>
                        </div>
                    </div>
                `; box.appendChild(div);
            });
        }

        window.saveDriverFormActionDirect = function() {
            const name = document.getElementById('dName').value.trim();
            const phone = document.getElementById('dPhone').value.trim();
            const zone = document.getElementById('dZone').value.trim();
            if(!name || !phone || !zone) { showNotification("Veuillez remplir les informations obligatoires."); return; }

            let d = {
                id: "l_" + Date.now(), name: name, phone: phone, zone: zone,
                city: document.getElementById('dCity').value, type: document.getElementById('dType').value,
                status: document.getElementById('dStatus').value, isElite: document.getElementById('dElite').checked, avatar: ""
            };
            
            const fileCtrl = document.getElementById('driverFileGallery');
            if(fileCtrl.files && fileCtrl.files[0]) {
                compressAndProcessFile(fileCtrl.files[0], 150, function(compressedResult) {
                    d.avatar = compressedResult; dataset.push(d);
                    localStorage.setItem('hz_dataset', JSON.stringify(dataset));
                    render(); renderAdminSecureControls(); clearDriverInputs();
                });
            } else { 
                dataset.push(d); localStorage.setItem('hz_dataset', JSON.stringify(dataset));
                render(); renderAdminSecureControls(); clearDriverInputs();
            }
        }

        function clearDriverInputs() {
            document.getElementById('dName').value = ''; document.getElementById('dPhone').value = '';
            document.getElementById('dZone').value = ''; document.getElementById('dElite').checked = false;
            document.getElementById('driverFileGallery').value = ''; showNotification("Prestataire enregistré !");
        }

        window.removeSecure = function(id) {
            dataset = dataset.filter(d => d.id !== id); localStorage.setItem('hz_dataset', JSON.stringify(dataset));
            render(); renderAdminSecureControls(); showNotification("Conducteur retiré par le DG.");
        }

        window.addReviewLocal = function() {
            const txt = document.getElementById('newReviewText').value.trim();
            if(!txt) { alert("Le champ témoignage est vide !"); return; }
            clientReviews.unshift(`"${txt}"`);
            localStorage.setItem('hz_reviews', JSON.stringify(clientReviews));
            document.getElementById('newReviewText').value = "";
            showNotification("Avis client ajouté au flux défilant !");
            logAction("Avis", "Nouveau témoignage client injecté.");
            cycleReviews();
        }

        function renderAdminSecureControls() {
            const tShops = document.getElementById('adminShopsList'); tShops.innerHTML = '';
            shops.forEach(s => {
                let tr = document.createElement('tr');
                tr.innerHTML = `<td><b>${s.name}</b></td><td><button class="btn-del-secure" onclick="removeShop('${s.id}')"><i class="fas fa-trash-alt"></i> Supprimer définitivement</button></td>`;
                tShops.appendChild(tr);
            });

            const tImmo = document.getElementById('adminImmoList'); tImmo.innerHTML = '';
            realEstate.forEach(i => {
                let tr = document.createElement('tr');
                tr.innerHTML = `<td><b>${i.title}</b></td><td><button class="btn-del-secure" onclick="removeImmo('${i.id}')"><i class="fas fa-trash-alt"></i> Supprimer définitivement</button></td>`;
                tImmo.appendChild(tr);
            });

            const tDrivers = document.getElementById('adminDriversList'); tDrivers.innerHTML = '';
            dataset.forEach(d => {
                let tr = document.createElement('tr');
                tr.innerHTML = `<td><b>${d.name}</b> (${d.type === 'moto' ? 'Zem':'Livreur'})</td><td><button class="btn-del-secure" onclick="removeSecure('${d.id}')"><i class="fas fa-trash-alt"></i> Retirer du terrain</button></td>`;
                tDrivers.appendChild(tr);
            });
        }

        window.handleClientAction = function(name, action, link) { window.open(link, '_blank'); }

        window.calculateFare = function() { 
            let basePrice = parseInt(document.getElementById('calcType').value);
            if(document.getElementById('surgeSwitch').checked) basePrice = Math.round(basePrice * 1.25);
            
            let commissionNetwork = Math.round(basePrice * 0.10);
            
            totalSimulations += 1; totalFinancialVolume += basePrice;
            localStorage.setItem('hz_stat_sims', totalSimulations); localStorage.setItem('hz_stat_money', totalFinancialVolume);
            
            document.getElementById('fareResult').innerHTML = `
                💵 Estimation Client : <strong>${basePrice} FCFA</strong><br>
                <span style="font-size:11px; color:var(--texte-secondaire); font-weight:normal;">
                    💼 Commission Réseau Réserve DG (10%) : <b style="color:var(--purple);">${commissionNetwork} FCFA</b>
                </span>`;
            renderLogs();
        }

        window.togglePricesTable = function() { const t = document.getElementById('pricesTable'); t.style.display = (t.style.display === "table") ? "none" : "table"; }
        
        window.openAdminPanel = function() { 
            if(prompt("🔑 Code Souverain Directeur Général :") === "2026") { 
                document.getElementById('adminPanel').style.display = "block"; 
                renderAdminSecureControls();
                showNotification("Accès DG Sécurisé Validé."); 
            } else {
                alert("Accès refusé ! Tentative bloquée.");
            }
        }
        
        window.toggleTheme = function() { const c = document.documentElement.getAttribute('data-theme'); document.documentElement.setAttribute('data-theme', c === 'dark' ? 'light' : 'dark'); }

        /* ================= AJUSTEMENT LIEN LIVE CODEPEN (SANS BANNIÈRE) ================= */
        window.sharePlatform = function() { 
            // Remplacement direct par le lien "/live/" qui saute l'alerte noire CodePen
            const lienPropre = "https://cdpn.io/Horizon-Monkpakpato/live/VYmzqBz";
            if(navigator.share) {
                navigator.share({ title: 'Horizon MonKpakpato', url: lienPropre });
            } else {
                showNotification("Lien officiel copié ! Partagez-le.");
                navigator.clipboard.writeText(lienPropre);
            }
        }

        window.filterByType = function(type, btn) { currentTypeFilter = type; document.querySelectorAll('.type-tabs .tab-btn').forEach(b => b.classList.remove('active')); btn.classList.add('active'); render(); }

        window.triggerGeoSim = function() {
            let city = citiesList[Math.floor(Math.random() * citiesList.length)]; document.getElementById('cityFilter').value = city; render();
            showNotification(`📍 GPS positionné : ${city}`);
        }

        function render() {
            const container = document.getElementById('driversContainer'); container.innerHTML = '';
            const search = document.getElementById('searchInput').value.toLowerCase();
            const citySelect = document.getElementById('cityFilter').value;

            const filtered = dataset.filter(item => {
                const matchesSearch = item.name.toLowerCase().includes(search) || item.zone.toLowerCase().includes(search);
                const matchesCity = (citySelect === 'all' || item.city === citySelect);
                const matchesType = (currentTypeFilter === 'all' || item.type === currentTypeFilter);
                return matchesSearch && matchesCity && matchesType;
            });

            document.getElementById('countZem').innerText = dataset.filter(d => d.type === 'moto').length;
            document.getElementById('countLiv').innerText = dataset.filter(d => d.type === 'box').length;

            filtered.forEach(item => {
                let av = item.avatar ? `<img src="${item.avatar}" class="driver-avatar-img">` : `<div class="avatar-placeholder">${item.name.charAt(0).toUpperCase()}</div>`;
                let card = document.createElement('div'); card.className = 'driver-card';
                card.innerHTML = `
                    ${av}
                    <div class="driver-info">
                        <h3>${item.name} ${item.isElite ? '<i class="fas fa-star badge-elite"></i>' : ''}</h3>
                        <p class="details">📍 ${item.zone} (<b>${item.city}</b>)</p>
                        <span class="status-badge ${item.status === 'oui' ? 'online' : 'offline'}">${item.status === 'oui' ? 'En ligne' : 'Occupé'}</span>
                    </div>
                    <div class="action-group">
                        <button class="btn-action btn-w" onclick="handleClientAction('${item.name}', 'WhatsApp', 'https://wa.me/229${item.phone}')"><i class="fab fa-whatsapp"></i> Chat</button>
                        <button class="btn-action btn-c" onclick="handleClientAction('${item.name}', 'Appel', 'tel:+229${item.phone}')"><i class="fas fa-phone-alt"></i> Appel</button>
                    </div>
                `; container.appendChild(card);
            });
        }

        let reviewIndex = 0;
        function cycleReviews() {
            const r = document.getElementById('reviewsContainer');
            if(r && clientReviews.length > 0) { r.innerText = clientReviews[reviewIndex]; reviewIndex = (reviewIndex + 1) % clientReviews.length; }
        }

        document.getElementById('searchInput').addEventListener('input', render);
        document.getElementById('cityFilter').addEventListener('change', render);
        
        const optionsHTML = citiesList.map(c => `<option value="${c}">${c}</option>`).join('');
        document.getElementById('cityFilter').innerHTML = '<option value="all">📍 Toutes les communes</option>' + optionsHTML;
        document.getElementById('immoCityFilter').innerHTML = '<option value="all">🏢 Toutes les communes</option>' + optionsHTML;
        document.getElementById('dCity').innerHTML = optionsHTML; document.getElementById('immoCity').innerHTML = optionsHTML;
        
        document.getElementById('mainHeroBanner').style.backgroundImage = `url('${heroImageUrl}')`;

        renderOwnerProfile(); renderMovingAd(); renderShowcase(); renderImmo(); renderLogs();
        setInterval(cycleReviews, 5000); cycleReviews(); render();
    </script>
</body>
</html>
