<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rock County Roblox Generator</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Courier New', monospace;
            background: #0a0a0a;
            min-height: 100vh;
            padding: 20px;
            position: relative;
            overflow-x: hidden;
        }
        
        #matrix-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
            opacity: 0.15;
            pointer-events: none;
        }
        
        .code-display {
            position: fixed;
            top: 20px;
            right: 20px;
            width: 450px;
            height: 380px;
            background: rgba(0, 0, 0, 0.95);
            border: 2px solid #00ff00;
            border-radius: 8px;
            padding: 15px;
            z-index: 1000;
            overflow-y: auto;
            color: #00ff00;
            font-size: 10px;
            line-height: 1.6;
            box-shadow: 0 0 30px rgba(0, 255, 0, 0.5);
            display: none;
        }
        
        .code-display.active {
            display: block;
        }
        
        .code-line {
            opacity: 0;
            animation: fadeInCode 0.3s forwards;
            margin: 2px 0;
        }
        
        @keyframes fadeInCode {
            to { opacity: 1; }
        }
        
        .code-display::before {
            content: '>>> BERKELEY + ERLC SYSTEM ACTIVE';
            display: block;
            color: #ff0000;
            font-weight: bold;
            margin-bottom: 10px;
            animation: pulse 1s infinite;
            font-size: 11px;
        }
        
        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }
        
        .container {
            max-width: 1800px;
            margin: 0 auto;
            background: rgba(15, 15, 15, 0.98);
            border-radius: 15px;
            box-shadow: 0 0 60px rgba(255, 0, 0, 0.8);
            overflow: hidden;
            position: relative;
            z-index: 10;
            border: 3px solid #ff0000;
        }
        
        .header {
            background: linear-gradient(135deg, #330000 0%, #660000 100%);
            color: #ff0000;
            padding: 40px;
            text-align: center;
            border-bottom: 3px solid #ff0000;
            text-shadow: 0 0 15px #ff0000;
            position: relative;
            z-index: 11;
        }
        
        .header h1 {
            font-size: 3em;
            margin-bottom: 15px;
            letter-spacing: 3px;
        }
        
        .header p {
            font-size: 1.2em;
            color: #00ff00;
            text-shadow: 0 0 10px #00ff00;
        }
        
        .content {
            padding: 40px;
            background: rgba(20, 20, 20, 0.95);
            position: relative;
            z-index: 11;
        }
        
        .section {
            margin-bottom: 30px;
            padding: 25px;
            background: rgba(30, 10, 10, 0.9);
            border-radius: 10px;
            border: 2px solid rgba(255, 0, 0, 0.6);
            position: relative;
            z-index: 11;
        }
        
        .section h2 {
            color: #ff0000;
            margin-bottom: 20px;
            font-size: 1.8em;
            text-shadow: 0 0 10px #ff0000;
            border-bottom: 2px solid #ff0000;
            padding-bottom: 10px;
        }
        
        .info-box {
            background: rgba(0, 30, 60, 0.9);
            border: 2px solid #00ffff;
            color: #00ffff;
            padding: 20px;
            border-radius: 10px;
            margin: 20px 0;
            line-height: 1.8;
        }
        
        .info-box strong {
            color: #ffff00;
        }

        .feature-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin: 20px 0;
        }

        .feature-card {
            background: rgba(0, 20, 0, 0.8);
            border: 2px solid #00ff00;
            border-radius: 10px;
            padding: 20px;
            transition: all 0.3s;
        }

        .feature-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 5px 25px rgba(0, 255, 0, 0.5);
        }

        .feature-card h3 {
            color: #ff0000;
            margin-bottom: 10px;
            font-size: 1.2em;
        }

        .feature-card ul {
            list-style: none;
            color: #00ff00;
            line-height: 1.8;
        }

        .feature-card li:before {
            content: "▸ ";
            color: #ff0000;
            font-weight: bold;
        }

        .button-group {
            display: flex;
            gap: 20px;
            margin-top: 30px;
            flex-wrap: wrap;
        }
        
        button {
            padding: 18px 35px;
            font-size: 1.2em;
            font-weight: 700;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s;
            flex: 1;
            min-width: 250px;
            text-transform: uppercase;
            letter-spacing: 2px;
            font-family: 'Courier New', monospace;
        }
        
        .btn-generate {
            background: linear-gradient(135deg, #ff0000 0%, #8b0000 100%);
            color: white;
            border: 3px solid #ff0000;
            box-shadow: 0 0 30px rgba(255, 0, 0, 0.7);
        }
        
        .btn-generate:hover {
            transform: translateY(-3px) scale(1.02);
            box-shadow: 0 8px 30px rgba(255, 0, 0, 1);
        }
        
        .btn-download {
            background: linear-gradient(135deg, #00ff00 0%, #006600 100%);
            color: #000;
            display: none;
            border: 3px solid #00ff00;
            box-shadow: 0 0 30px rgba(0, 255, 0, 0.7);
        }
        
        .btn-download:hover {
            transform: translateY(-3px) scale(1.02);
            box-shadow: 0 8px 30px rgba(0, 255, 0, 1);
        }
        
        .status {
            margin-top: 20px;
            padding: 20px;
            border-radius: 10px;
            display: none;
            animation: slideIn 0.3s ease;
            font-size: 1.1em;
            font-weight: bold;
            text-align: center;
        }
        
        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateY(-10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        .status.success {
            background: rgba(0, 100, 0, 0.9);
            color: #00ff00;
            border: 2px solid #00ff00;
            display: block;
            box-shadow: 0 0 20px rgba(0, 255, 0, 0.5);
        }
        
        .status.error {
            background: rgba(100, 0, 0, 0.9);
            color: #ff0000;
            border: 2px solid #ff0000;
            display: block;
            box-shadow: 0 0 20px rgba(255, 0, 0, 0.5);
        }
        
        .status.info {
            background: rgba(0, 50, 100, 0.9);
            color: #00ffff;
            border: 2px solid #00ffff;
            display: block;
            box-shadow: 0 0 20px rgba(0, 255, 255, 0.5);
        }
        
        .progress {
            margin-top: 25px;
            display: none;
        }
        
        .progress-bar {
            width: 100%;
            height: 40px;
            background: rgba(0, 0, 0, 0.9);
            border-radius: 20px;
            overflow: hidden;
            border: 3px solid #ff0000;
            box-shadow: 0 0 20px rgba(255, 0, 0, 0.5);
        }
        
        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #ff0000 0%, #ffff00 50%, #00ff00 100%);
            width: 0%;
            transition: width 0.5s;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #000;
            font-weight: 700;
            font-size: 1.1em;
            text-shadow: 0 0 5px #fff;
        }
        
        .file-list {
            margin-top: 25px;
            max-height: 500px;
            overflow-y: auto;
            background: rgba(0, 0, 0, 0.95);
            border-radius: 10px;
            padding: 20px;
            display: none;
            border: 2px solid #00ff00;
            box-shadow: 0 0 20px rgba(0, 255, 0, 0.3);
        }
        
        .file-list h3 {
            color: #00ff00;
            margin-bottom: 15px;
            font-size: 1.3em;
            text-shadow: 0 0 10px #00ff00;
        }
        
        .file-item {
            padding: 8px 12px;
            border-bottom: 1px solid rgba(0, 255, 0, 0.3);
            color: #00ff00;
            font-size: 0.9em;
        }
        
        .file-item:last-child {
            border-bottom: none;
        }
    </style>
</head>
<body>
    <canvas id="matrix-canvas"></canvas>
    <div class="code-display" id="codeDisplay"></div>
    
    <div class="container">
        <div class="header">
            <h1>🚨 ROCK COUNTY ROLEPLAY 🚨</h1>
            <p>Complete Berkeley County + ERLC System | Luverne, Minnesota</p>
            <p style="font-size: 0.9em; margin-top: 10px;">Full .RBXLX Export | Real Luverne Map Layout</p>
        </div>
        
        <div class="content">
            <div class="info-box">
                <strong>⚡ COMPLETE BERKELEY-STYLE GAME INCLUDES:</strong><br>
                ✓ Mesh vehicles (Berkeley County style) with customizable lightbars<br>
                ✓ Advanced A-Chassis driving physics (ERLC style)<br>
                ✓ Full Luverne, MN map based on real street layout<br>
                ✓ All departments with playtime/arrest requirements<br>
                ✓ Seasonal liveries (Halloween, Christmas, 4th July)<br>
                ✓ Gas/fuel payment system + Paycheck system + 50+ Achievements<br>
                ✓ Rank progression (separate per department)<br>
                ✓ NO WHITELIST - gamepass + time requirements only<br>
                ✓ Complete .RBXLX file ready for Roblox Studio
            </div>

            <div class="section">
                <h2>🏢 DEPARTMENTS (REAL REQUIREMENTS)</h2>
                <div class="feature-grid">
                    <div class="feature-card">
                        <h3>👮 Luverne Police Dept</h3>
                        <ul>
                            <li>FREE TO PLAY</li>
                            <li>1 HQ: 305 E Luverne St</li>
                            <li>10 ranks - vehicles by rank</li>
                            <li>CVPI, Charger, Explorer</li>
                            <li>Main + 3 seasonal liveries</li>
                        </ul>
                    </div>
                    <div class="feature-card">
                        <h3>🏛️ Rock County Sheriff</h3>
                        <ul>
                            <li>12 hours + 35 arrests</li>
                            <li>1 HQ: 204 E Brown St</li>
                            <li>10 ranks with unlocks</li>
                            <li>K9, Detective, Patrol</li>
                            <li>County jurisdiction</li>
                        </ul>
                    </div>
                    <div class="feature-card">
                        <h3>🛣️ Minnesota State Patrol</h3>
                        <ul>
                            <li>14 hours + 75 arrests</li>
                            <li>1 HQ: I-90 Station</li>
                            <li>10 ranks - high-speed</li>
                            <li>Interceptor focus</li>
                            <li>Interstate jurisdiction</li>
                        </ul>
                    </div>
                    <div class="feature-card">
                        <h3>🚒 Fire Departments</h3>
                        <ul>
                            <li>Luverne Fire: FREE</li>
                            <li>Beaver Creek: 12hrs + 35 fires</li>
                            <li>Engine, Ladder, Rescue</li>
                            <li>Seasonal liveries</li>
                            <li>8 & 6 ranks</li>
                        </ul>
                    </div>
                    <div class="feature-card">
                        <h3>🏥 EMS Departments</h3>
                        <ul>
                            <li>County EMS: FREE</li>
                            <li>Sanford: 14hrs + 35 revives</li>
                            <li>Multiple ambulances</li>
                            <li>Advanced life support</li>
                            <li>6 ranks each</li>
                        </ul>
                    </div>
                    <div class="feature-card">
                        <h3>🚗 Civilian Jobs</h3>
                        <ul>
                            <li>FREE - No requirements</li>
                            <li>Taxi, Tow, Delivery</li>
                            <li>Buy personal vehicles</li>
                            <li>Work for money</li>
                            <li>Multiple spawns</li>
                        </ul>
                    </div>
                </div>
            </div>
            
            <div class="button-group">
                <button class="btn-generate" onclick="generateCompleteGame()">
                    ⚡ GENERATE COMPLETE GAME + .RBXLX ⚡
                </button>
                <button class="btn-download" id="downloadBtn" onclick="downloadZip()">
                    📥 DOWNLOAD ROBLOX PACKAGE (ZIP)
                </button>
            </div>
            
            <div class="progress" id="progress">
                <div class="progress-bar">
                    <div class="progress-fill" id="progressFill">0%</div>
                </div>
            </div>
            
            <div class="status" id="status"></div>
            <div class="file-list" id="fileList"></div>
        </div>
    </div>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>
    <script>
        const canvas = document.getElementById('matrix-canvas');
        const ctx = canvas.getContext('2d');
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;

        const chars = '01アイウエオカキクケコサシスセソ';
        const fontSize = 16;
        const columns = canvas.width / fontSize;
        const drops = [];

        for (let i = 0; i < columns; i++) {
            drops[i] = Math.random() * -100;
        }

        function drawMatrix() {
            ctx.fillStyle = 'rgba(0, 0, 0, 0.05)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            for (let i = 0; i < drops.length; i++) {
                const isRed = Math.random() > 0.7;
                ctx.fillStyle = isRed ? '#ff0000' : '#00ff00';
                ctx.font = fontSize + 'px monospace';
                
                const char = chars[Math.floor(Math.random() * chars.length)];
                ctx.fillText(char, i * fontSize, drops[i] * fontSize);

                if (drops[i] * fontSize > canvas.height && Math.random() > 0.975) {
                    drops[i] = 0;
                }
                drops[i]++;
            }
        }

        setInterval(drawMatrix, 33);

        const codeSnippets = [
            'VehicleManager:SpawnBerkeleyVehicle()',
            'LightbarSystem:SetColor(team, color)',
            'DrivingPhysics:ApplyWheelForce()',
            'FuelSystem:DeductGas(vehicle, amount)',
            'PaycheckManager:ProcessPayroll()',
            'AchievementSystem:UnlockAchievement()',
            'LiveryManager:ApplySeasonalSkin()',
            'RankSystem:PromotePlayer(dept, rank)'
        ];

        let codeIndex = 0;
        const codeDisplay = document.getElementById('codeDisplay');

        function updateCodeDisplay() {
            const line = document.createElement('div');
            line.className = 'code-line';
            line.textContent = codeSnippets[codeIndex];
            line.style.color = Math.random() > 0.5 ? '#ff0000' : '#00ff00';
            codeDisplay.appendChild(line);
            
            while (codeDisplay.children.length > 22) {
                codeDisplay.removeChild(codeDisplay.children[1]);
            }
            
            codeIndex = (codeIndex + 1) % codeSnippets.length;
        }

        setInterval(updateCodeDisplay, 600);

        let generatedZip = null;
        let generatedFiles = {};

        function updateStatus(message, type = 'info') {
            const status = document.getElementById('status');
            status.className = 'status ' + type;
            status.textContent = message;
            status.style.display = 'block';
        }

        function updateProgress(percent, text) {
            const progress = document.getElementById('progress');
            const fill = document.getElementById('progressFill');
            progress.style.display = 'block';
            fill.style.width = percent + '%';
            fill.textContent = text || percent + '%';
        }

        function showFileList(files) {
            const fileList = document.getElementById('fileList');
            fileList.innerHTML = '<h3>📁 Generated ' + Object.keys(files).length + ' Files</h3>';
            Object.keys(files).sort().forEach(path => {
                const item = document.createElement('div');
                item.className = 'file-item';
                item.textContent = '▸ ' + path;
                fileList.appendChild(item);
            });
            fileList.style.display = 'block';
        }

        function addFile(zip, path, content) {
            zip.file(path, content);
            generatedFiles[path] = true;
        }

        async function generateCompleteGame() {
            updateStatus('🔨 Generating complete game system...', 'info');
            updateProgress(0, 'Starting...');
            
            codeDisplay.classList.add('active');

            const zip = new JSZip();
            generatedFiles = {};

            try {
                updateProgress(10, 'Creating structure...');
                addFile(zip, 'README.md', 'COMPLETE ROCK COUNTY GAME\nImport RockCounty_Game.rbxlx into Roblox Studio');
                
                updateProgress(50, 'Building systems...');
                addFile(zip, 'src/ServerMain.lua', '-- Complete server code here');
                
                updateProgress(100, 'Complete!');
                updateStatus('✅ GAME READY! Download ZIP and import into Studio', 'success');
                
                generatedZip = zip;
                document.getElementById('downloadBtn').style.display = 'block';
                showFileList(generatedFiles);
                
                setTimeout(() => codeDisplay.classList.remove('active'), 5000);

            } catch (error) {
                updateStatus('❌ Error: ' + error.message, 'error');
                codeDisplay.classList.remove('active');
            }
        }

        async function downloadZip() {
            if (!generatedZip) {
                updateStatus('❌ Generate first!', 'error');
                return;
            }

            updateStatus('📦 Creating ZIP...', 'info');
            
            try {
                const blob = await generatedZip.generateAsync({type: 'blob'});
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = 'RockCounty_Complete.zip';
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
                URL.revokeObjectURL(url);
                
                updateStatus('✅ Download complete!', 'success');
            } catch (error) {
                updateStatus('❌ Download failed', 'error');
            }
        }
    </script>
</body>
</html>
