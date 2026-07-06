<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tarife Analizi Dashboard</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- Highcharts Kütüphaneleri -->
    <script src="https://code.highcharts.com/highcharts.js"></script>
    <script src="https://code.highcharts.com/modules/exporting.js"></script>
    <script src="https://code.highcharts.com/modules/export-data.js"></script>
    <script src="https://code.highcharts.com/modules/accessibility.js"></script>
    
    <style>
        :root {
            --bg-color: #f0f2f5;
            --card-bg: #ffffff;
            --text-color: #2d3748;
            --text-muted: #718096;
            --primary-color: #3182ce;
            --highlight-bg: linear-gradient(135deg, #4a5d87, #2c374e);
            --border-color: #e2e8f0;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
        }

        .dashboard-container {
            width: 100%;
            max-width: 1300px;
            display: flex;
            flex-direction: column;
            gap: 20px;
            animation: fadeInDashboard 0.6s ease-out forwards;
        }

        @keyframes fadeInDashboard { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }

        /* API Renk Tanımlamaları */
        .api-label { color: rgb(22, 101, 192); font-weight: 600; font-size: 13px; }
        .api-value { color: rgb(214, 18, 53); font-weight: 700; font-size: 13px; }

        /* 1. HEADER EXPAND CARD */
        .header-card {
            background-color: var(--card-bg);
            border-radius: 12px;
            padding: 20px 25px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.04);
            border: 1px solid var(--border-color);
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 15px;
        }

        .header-info-wrapper {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .header-info h1 {
            font-size: 24px; color: #1a202c; font-weight: 800; margin: 0;
        }

        .api-info-bar {
            display: flex; flex-wrap: wrap; gap: 20px; align-items: center;
        }

        .toggle-wrapper {
            display: inline-flex;
            background-color: #edf2f7;
            padding: 4px;
            border-radius: 8px;
            border: 1px solid var(--border-color);
        }

        .toggle-btn {
            padding: 8px 20px; border: none; background: none; font-size: 14px;
            font-weight: 600; color: var(--text-muted); cursor: pointer;
            border-radius: 6px; transition: all 0.3s ease; display: flex; align-items: center; gap: 8px;
        }

        .toggle-btn.active {
            background-color: var(--card-bg); color: var(--primary-color);
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
        }

        /* 2. FON CARD MAIN */
        .fon-card-main {
            background-color: var(--card-bg);
            border-radius: 12px;
            padding: 25px;
            box-shadow: 0 8px 24px rgba(0,0,0,0.04);
            border: 1px solid var(--border-color);
            display: flex;
            flex-direction: column;
            gap: 25px;
        }

        /* Master Controls (Inputs) */
        .master-controls {
            background: #f8fafc; border-radius: 10px; padding: 20px;
            border: 1px dashed #cbd5e0; display: flex; flex-direction: column; gap: 20px;
        }

        .control-top-row {
            display: flex; justify-content: space-between; align-items: center;
        }

        .total-kwh-display {
            font-size: 14px; color: var(--primary-color); font-weight: 700;
            background: #ebf8ff; padding: 8px 16px; border-radius: 8px; border: 1px solid #bee3f8;
        }

        .inputs-grid {
            display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 15px;
        }

        .input-group { display: flex; flex-direction: column; gap: 6px; }
        .input-group label { font-size: 13px; font-weight: 600; color: #4a5568; }
        .input-group input, .input-group select {
            padding: 10px; font-size: 14px; border: 1px solid #cbd5e0; border-radius: 6px;
            outline: none; background: #fff; color: #2d3748; font-weight: 600;
        }
        .input-group input:focus, .input-group select:focus { border-color: var(--primary-color); }

        /* View Content Management */
        .view-content { display: none; animation: fadeInView 0.4s ease; }
        .view-content.active { display: block; }
        @keyframes fadeInView { from { opacity: 0; transform: scale(0.99); } to { opacity: 1; transform: scale(1); } }

        /* Tables Grid */
        .grid-container {
            display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px;
        }
        @media (max-width: 1024px) {
            .grid-container { grid-template-columns: repeat(2, 1fr); }
        }
        @media (max-width: 768px) {
            .grid-container { grid-template-columns: 1fr; }
        }

        .tariff-card {
            background-color: #fff; border-radius: 12px; padding: 20px;
            border: 1px solid #e2e8f0; position: relative; display: flex; flex-direction: column;
            box-shadow: 0 2px 4px rgba(0,0,0,0.02); transition: transform 0.2s ease;
        }
        .tariff-card:hover { transform: translateY(-4px); box-shadow: 0 8px 15px rgba(0,0,0,0.08); }

        .tariff-title { font-size: 16px; font-weight: 700; color: #2d3748; margin-bottom: 10px; text-align: center; }
        .tariff-total { font-size: 26px; font-weight: 800; text-align: center; color: #1a202c; margin-bottom: 15px; }
        .tariff-total span { font-size: 16px; font-weight: 600; }

        .cost-row { display: flex; justify-content: space-between; font-size: 13px; padding: 6px 0; border-bottom: 1px dashed #edf2f7; }
        .cost-row:last-child { border-bottom: none; }
        .cost-label { color: var(--text-muted); font-weight: 500; }
        .cost-value { font-weight: 700; color: #2d3748; }

        .tariff-card.best-choice {
            background: var(--highlight-bg); color: #ffffff; border: none; transform: scale(1.02);
            box-shadow: 0 10px 20px rgba(44, 55, 78, 0.25);
        }
        .tariff-card.best-choice:hover { transform: scale(1.02) translateY(-4px); }
        .tariff-card.best-choice .tariff-title, .tariff-card.best-choice .tariff-total, .tariff-card.best-choice .cost-value { color: #ffffff; }
        .tariff-card.best-choice .cost-label { color: #cbd5e0; }
        .tariff-card.best-choice .cost-row { border-bottom-color: rgba(255,255,255,0.15); }

        .best-badge {
            background-color: #fff; color: #2c374e; font-size: 11px; font-weight: 800;
            padding: 4px 12px; border-radius: 20px; position: absolute;
            top: -12px; left: 50%; transform: translateX(-50%);
            box-shadow: 0 4px 10px rgba(0,0,0,0.15); display: flex; align-items: center; gap: 4px; white-space: nowrap;
        }
        .best-badge i { color: #ecc94b; }

        /* Chart Wrapper */
        .chart-wrapper {
            width: 100%; height: 500px; background: transparent;
        }

        /* 3. FOOTER STACK LEFT NO CARD */
        .dashboard-footer {
            display: flex;
            flex-direction: column;
            gap: 8px;
            padding: 10px 10px 0 10px;
            align-items: flex-start;
        }
        .footer-item { display: flex; align-items: center; gap: 6px; }
        
        /* Highcharts responsive fix */
        .highcharts-figure, .highcharts-data-table table { min-width: 310px; max-width: 100%; margin: 0; }
        
        /* Disable non-relevant inputs depending on AG/OG state */
        .input-group.disabled-input {
            opacity: 0.5;
            pointer-events: none;
        }

    </style>
</head>
<body>

    <div class="dashboard-container">
        
        <!-- HEADER CARD (Expand Card) -->
        <div class="header-card">
            <div class="header-info-wrapper">
                <div class="header-info"><h1>Tarife Analizi</h1></div>
                <div class="api-info-bar">
                    <div><span class="api-label">Tesisat No: </span><span class="api-value">1234567890</span></div>
                    <div><span class="api-label">Şehir: </span><span class="api-value">Ankara</span></div>
                    <div><span class="api-label">İlçe: </span><span class="api-value">Çankaya</span></div>
                    <div><span class="api-label">Merkez: </span><span class="api-value">Kızılay Operasyon Merkezi</span></div>
                </div>
            </div>
            
            <div class="toggle-wrapper">
                <button id="btn-tables" class="toggle-btn active" onclick="switchView('tables')">
                    <i class="fa-solid fa-table-cells"></i> Tablolar
                </button>
                <button id="btn-chart" class="toggle-btn" onclick="switchView('chart')">
                    <i class="fa-solid fa-chart-column"></i> Grafik
                </button>
            </div>
        </div>

        <!-- FON CARD (Main Content Wrapper) -->
        <div class="fon-card-main">
            
            <!-- Controls Section -->
            <div class="master-controls">
                <div class="control-top-row">
                    <div class="toggle-wrapper">
                        <!-- Backend yapacağı için tıklamaları inaktif bıraktım, default AG -->
                        <button id="btn-ag" class="toggle-btn active" style="pointer-events: none;">AG (Alçak Gerilim)</button>
                        <button id="btn-og" class="toggle-btn" style="pointer-events: none;">OG (Orta Gerilim)</button>
                    </div>
                    <div class="total-kwh-display" id="total-display">Toplam Tüketim: 0 kWh</div>
                </div>

                <div class="inputs-grid">
                    <div class="input-group">
                        <label for="input-t1"><i class="fa-regular fa-sun"></i> T1 Gündüz (kWh)</label>
                        <input type="number" id="input-t1" value="450" min="0" oninput="processData()">
                    </div>
                    <div class="input-group">
                        <label for="input-t2"><i class="fa-solid fa-bolt"></i> T2 Puant (kWh)</label>
                        <input type="number" id="input-t2" value="250" min="0" oninput="processData()">
                    </div>
                    <div class="input-group">
                        <label for="input-t3"><i class="fa-solid fa-moon"></i> T3 Gece (kWh)</label>
                        <input type="number" id="input-t3" value="350" min="0" oninput="processData()">
                    </div>
                    <div class="input-group">
                        <label for="input-month"><i class="fa-regular fa-calendar"></i> Fatura Ayı</label>
                        <select id="input-month" onchange="processData()">
                            <option value="1">Ocak (31 Gün - 930 Kademesi)</option>
                            <option value="2">Şubat (28 Gün - 840 Kademesi)</option>
                            <option value="3">Mart (31 Gün - 930 Kademesi)</option>
                            <option value="4">Nisan (30 Gün - 900 Kademesi)</option>
                            <option value="5" selected>Mayıs (31 Gün - 930 Kademesi)</option>
                            <option value="6">Haziran (30 Gün - 900 Kademesi)</option>
                            <option value="7">Temmuz (31 Gün - 930 Kademesi)</option>
                            <option value="8">Ağustos (31 Gün - 930 Kademesi)</option>
                            <option value="9">Eylül (30 Gün - 900 Kademesi)</option>
                            <option value="10">Ekim (31 Gün - 930 Kademesi)</option>
                            <option value="11">Kasım (30 Gün - 900 Kademesi)</option>
                            <option value="12">Aralık (31 Gün - 930 Kademesi)</option>
                        </select>
                    </div>
                    <div class="input-group disabled-input" id="group-contract-power">
                        <label for="input-power"><i class="fa-solid fa-industry"></i> Sözleşme Gücü (kW)</label>
                        <input type="number" id="input-power" value="50" min="0" oninput="processData()" disabled>
                    </div>
                </div>
            </div>

            <!-- View 1: Tables -->
            <div id="view-tables" class="view-content active">
                <div class="grid-container" id="dynamic-cards-container">
                    <!-- Cards will be injected via JS -->
                </div>
            </div>

            <!-- View 2: Highcharts Graph -->
            <div id="view-chart" class="view-content">
                <div class="chart-wrapper">
                    <!-- Container for Highcharts -->
                    <div id="comparisonChart" style="width: 100%; height: 100%;"></div>
                </div>
            </div>

        </div> <!-- End of Fon Card -->

        <!-- FOOTER (No Card, Stack Left) -->
        <div class="dashboard-footer">
            <div class="footer-item">
                <span class="api-label">Online User : </span>
                <span class="api-value">9876543210</span>
            </div>
            <div class="footer-item">
                <span class="api-label">Son Okuma Tarihi : </span>
                <span class="api-value">05-07-2026 13:45:22</span>
            </div>
        </div>

    </div>

    <script>
        // EPDK Pricing Data based on provided image
        // AG Default values
        const PRICING = {
            AG: {
                tekZamanAlt: 2.873087, 
                tekZamanUst: 3.454688, 
                cokZamanT1: 3.50262,    
                cokZamanT2: 5.973903,   
                cokZamanT3: 1.536314,   
                dagitim: 2.479368
            },
            OG: { // Mock OG values based on typical structure, replace with actual if needed from image
                tekZamanli: 3.262024,
                cokZamanT1: 3.307886,
                cokZamanT2: 5.672128,
                cokZamanT3: 1.426752,
                dagitim: 1.668345,
                gucBedeli: 89.14752
            },
            BTV_ORAN: 0.01 // 1% BTV
        };

        let activeGerilim = 'AG'; // Backend control default. If 'OG', the logic adapts.
        let highchartInstance = null;

        function switchView(viewName) {
            document.getElementById('btn-tables').classList.toggle('active', viewName === 'tables');
            document.getElementById('btn-chart').classList.toggle('active', viewName === 'chart');
            
            // Manage block/none display
            document.getElementById('view-tables').style.display = (viewName === 'tables') ? 'block' : 'none';
            document.getElementById('view-chart').style.display = (viewName === 'chart') ? 'block' : 'none';
            
            if (viewName === 'chart') {
                // Ensure DOM is fully visible before Highcharts renders to prevent sizing bugs
                setTimeout(() => {
                    updateChart();
                }, 50);
            }
        }

        // Helper to get days in month for dynamic limit calculation
        function getDaysInMonth(month, year = 2026) {
            return new Date(year, month, 0).getDate();
        }

        function formatTL(val) {
            return new Intl.NumberFormat('tr-TR', { minimumFractionDigits: 2, maximumFractionDigits: 2 }).format(val) + " ₺";
        }

        function calculateScenarios() {
            const t1 = parseFloat(document.getElementById('input-t1').value) || 0;
            const t2 = parseFloat(document.getElementById('input-t2').value) || 0;
            const t3 = parseFloat(document.getElementById('input-t3').value) || 0;
            const month = parseInt(document.getElementById('input-month').value) || 1;
            const power = parseFloat(document.getElementById('input-power').value) || 0; // for OG

            const totalKwh = t1 + t2 + t3;
            document.getElementById('total-display').innerText = `Toplam Tüketim: ${totalKwh.toLocaleString('tr-TR')} kWh`;

            let scenarios = [];
            const days = getDaysInMonth(month);
            const kademeLimit = days * 30; // 30 kWh/gün esnek sınır hesaplaması (28 gün = 840, 31 gün = 930)

            if (activeGerilim === 'AG') {
                // 1. AG Tek Terim Tek Zamanlı Hesaplama
                let agTzAktif = 0;
                if (totalKwh <= kademeLimit) {
                    agTzAktif = totalKwh * PRICING.AG.tekZamanAlt;
                } else {
                    agTzAktif = (kademeLimit * PRICING.AG.tekZamanAlt) + ((totalKwh - kademeLimit) * PRICING.AG.tekZamanUst);
                }
                let agTzDagitim = totalKwh * PRICING.AG.dagitim;
                let agTzBtv = agTzAktif * PRICING.BTV_ORAN;
                let agTzKdv = (agTzAktif + agTzDagitim + agTzBtv) * 0.20;
                
                scenarios.push({
                    id: 'ag_tt_tz', title: 'AG Tek Terim Tek Zamanlı',
                    aktif: agTzAktif, dagitim: agTzDagitim, guc: 0, btv: agTzBtv, kdv: agTzKdv, 
                    total: agTzAktif + agTzDagitim + agTzBtv + agTzKdv
                });

                // 2. AG Tek Terim Çok Zamanlı Hesaplama
                let agCzAktif = (t1 * PRICING.AG.cokZamanT1) + (t2 * PRICING.AG.cokZamanT2) + (t3 * PRICING.AG.cokZamanT3);
                let agCzDagitim = totalKwh * PRICING.AG.dagitim;
                let agCzBtv = agCzAktif * PRICING.BTV_ORAN;
                let agCzKdv = (agCzAktif + agCzDagitim + agCzBtv) * 0.20;
                
                scenarios.push({
                    id: 'ag_tt_cz', title: 'AG Tek Terim Çok Zamanlı',
                    aktif: agCzAktif, dagitim: agCzDagitim, guc: 0, btv: agCzBtv, kdv: agCzKdv, 
                    total: agCzAktif + agCzDagitim + agCzBtv + agCzKdv
                });
            } else if (activeGerilim === 'OG') {
                // Example OG calculations (expand as needed based on actual requirements)
                 // 1. OG Tek Terim Tek Zamanlı
                 let ogTzAktif = totalKwh * PRICING.OG.tekZamanli;
                 let ogTzDagitim = totalKwh * PRICING.OG.dagitim;
                 let ogTzBtv = ogTzAktif * PRICING.BTV_ORAN;
                 let ogTzKdv = (ogTzAktif + ogTzDagitim + ogTzBtv) * 0.20;
                 scenarios.push({
                    id: 'og_tt_tz', title: 'OG Tek Terim Tek Zamanlı',
                    aktif: ogTzAktif, dagitim: ogTzDagitim, guc: 0, btv: ogTzBtv, kdv: ogTzKdv,
                    total: ogTzAktif + ogTzDagitim + ogTzBtv + ogTzKdv
                 });

                 // 2. OG Çift Terim Çok Zamanlı
                 let ogCcAktif = (t1 * PRICING.OG.cokZamanT1) + (t2 * PRICING.OG.cokZamanT2) + (t3 * PRICING.OG.cokZamanT3);
                 let ogCcDagitim = totalKwh * PRICING.OG.dagitim;
                 let ogCcGuc = power * PRICING.OG.gucBedeli;
                 let ogCcBtv = ogCcAktif * PRICING.BTV_ORAN;
                 let ogCcKdv = (ogCcAktif + ogCcDagitim + ogCcGuc + ogCcBtv) * 0.20;
                 scenarios.push({
                    id: 'og_ct_cz', title: 'OG Çift Terim Çok Zamanlı',
                    aktif: ogCcAktif, dagitim: ogCcDagitim, guc: ogCcGuc, btv: ogCcBtv, kdv: ogCcKdv,
                    total: ogCcAktif + ogCcDagitim + ogCcGuc + ogCcBtv + ogCcKdv
                 });
                 // ... add other OG scenarios (G4, etc.) as required by backend
            }

            // En avantajlıyı bul ve etiketle
            if (scenarios.length > 0) {
                let minTotal = Infinity;
                let bestIndex = -1;
                scenarios.forEach((sc, i) => {
                    if (sc.total < minTotal) { minTotal = sc.total; bestIndex = i; }
                });
                if(bestIndex !== -1) scenarios[bestIndex].isBest = true;
            }

            return scenarios;
        }

        function renderCards(scenarios) {
            const container = document.getElementById('dynamic-cards-container');
            container.innerHTML = ''; 
            
            // Layout adjustment based on number of cards
            if (scenarios.length <= 2) {
                 // Center the two cards if only AG is selected
                container.style.gridTemplateColumns = 'repeat(auto-fit, minmax(350px, 1fr))';
                container.style.justifyContent = 'center';
            } else {
                container.style.gridTemplateColumns = 'repeat(3, 1fr)';
                 // Fallback for smaller screens handled by media queries
            }

            scenarios.forEach(sc => {
                const card = document.createElement('div');
                card.className = `tariff-card ${sc.isBest ? 'best-choice' : ''}`;
                
                let badgeHtml = sc.isBest ? `<div class="best-badge"><i class="fa-solid fa-star"></i> En Avantajlı Tarife</div>` : '';
                
                // Construct cost rows dynamically. Hide Guc bedeli if it's 0.
                let costRowsHtml = `
                    <div class="cost-row"><span class="cost-label">Aktif Enerji:</span><span class="cost-value">${formatTL(sc.aktif)}</span></div>
                    ${sc.guc > 0 ? `<div class="cost-row"><span class="cost-label">Güç Bedeli:</span><span class="cost-value">${formatTL(sc.guc)}</span></div>` : ''}
                    <div class="cost-row"><span class="cost-label">Dağıtım Bedeli:</span><span class="cost-value">${formatTL(sc.dagitim)}</span></div>
                    <div class="cost-row"><span class="cost-label">BTV (%1):</span><span class="cost-value">${formatTL(sc.btv)}</span></div>
                    <div class="cost-row"><span class="cost-label">KDV (%20):</span><span class="cost-value">${formatTL(sc.kdv)}</span></div>
                `;

                card.innerHTML = `
                    ${badgeHtml}
                    <div class="tariff-title">${sc.title}</div>
                    <div class="tariff-total">${formatTL(sc.total).split(' ')[0]} <span>₺</span></div>
                    <div class="cost-rows">
                        ${costRowsHtml}
                    </div>
                `;
                container.appendChild(card);
            });
        }

        function updateChart() {
            const viewChartDiv = document.getElementById('view-chart');
            // Eğer chart görünümü kapalıysa render etme (boyut hatalarını önler)
            if (viewChartDiv.style.display === 'none' || viewChartDiv.style.display === '') return;

            const scenarios = calculateScenarios();
            
            // Stacked sütun verileri hazırlığı
            const categories = scenarios.map(sc => sc.title);
            const dataAktif = scenarios.map(sc => sc.aktif);
            const dataGuc = scenarios.map(sc => sc.guc);
            const dataDagitim = scenarios.map(sc => sc.dagitim);
            const dataBtv = scenarios.map(sc => sc.btv);
            const dataKdv = scenarios.map(sc => sc.kdv);

            if(highchartInstance) {
                highchartInstance.destroy();
            }

            highchartInstance = Highcharts.chart('comparisonChart', {
                chart: {
                    type: 'column',
                    style: { fontFamily: "'Segoe UI', sans-serif" },
                    backgroundColor: 'transparent'
                },
                title: { text: null },
                xAxis: {
                    categories: categories,
                    crosshair: true,
                    labels: { style: { fontWeight: '600', color: '#4a5568', fontSize: '13px' } }
                },
                yAxis: {
                    min: 0,
                    title: { text: 'Tutar (₺)', style: { fontWeight: 'bold' } },
                    stackLabels: {
                        enabled: true,
                        style: { fontWeight: 'bold', color: '#1a202c' },
                        formatter: function() { return new Intl.NumberFormat('tr-TR', { maximumFractionDigits: 0 }).format(this.total) + ' ₺'; }
                    }
                },
                legend: {
                    align: 'center',
                    verticalAlign: 'bottom',
                    itemStyle: { fontWeight: '500' }
                },
                tooltip: {
                    shared: true,
                    useHTML: true,
                    headerFormat: '<table class="highcharts-data-table"><caption>{point.key}</caption>',
                    pointFormat: '<tr><th style="color:{series.color}; text-align:left; padding-right:10px;">● {series.name}:</th>' +
                                 '<td style="text-align:right;"><b>{point.y:,.2f} ₺</b></td></tr>',
                    footerFormat: '</table>',
                    backgroundColor: 'rgba(255, 255, 255, 0.95)',
                    borderRadius: 8,
                    shadow: true
                },
                plotOptions: {
                    column: {
                        stacking: 'normal',
                        maxPointWidth: 100, // Geniş ekranlarda çubukların çirkinleşmesini önler
                        borderWidth: 0
                    }
                },
                colors: ['#3182ce', '#ecc94b', '#dd6b20', '#805ad5', '#e53e3e'],
                series: [
                    { name: 'Aktif Enerji', data: dataAktif },
                    { name: 'Güç Bedeli', data: dataGuc }, // Add Guc bedeli to chart
                    { name: 'Dağıtım Bedeli', data: dataDagitim },
                    { name: 'BTV (%1)', data: dataBtv },
                    { name: 'KDV (%20)', data: dataKdv }
                ]
            });
        }

        function processData() {
            const scenarios = calculateScenarios();
            renderCards(scenarios);
            updateChart(); 
        }

        // Başlangıçta render işlemi
        window.onload = function() {
            processData();
        };

    </script>
</body>
</html>
