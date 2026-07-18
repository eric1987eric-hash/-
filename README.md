import os

html_content = """<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>北市大暑期地球科學課程計畫 - 地震學、地球物理與 AI／Agent 輔助教學實作</title>
    <style>
        :root {
            --primary: #2b4c7e;
            --primary-light: #eef4fc;
            --secondary: #4a7c59;
            --secondary-light: #f0f7f4;
            --accent: #d96b27;
            --text-dark: #2d3748;
            --text-light: #718096;
            --bg-main: #fafbfe;
            --card-bg: #ffffff;
            --border: #e2e8f0;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Microsoft JhengHei", sans-serif;
            background-color: var(--bg-main);
            color: var(--text-dark);
            line-height: 1.7;
            padding-bottom: 60px;
        }

        /* Hero Header */
        header {
            background: linear-gradient(135deg, #1e3a8a 0%, #2b4c7e 100%);
            color: white;
            padding: 60px 20px;
            text-align: center;
            box-shadow: 0 4px 20px rgba(0,0,0,0.08);
            position: relative;
            overflow: hidden;
        }

        header::after {
            content: "";
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            height: 8px;
            background: linear-gradient(90deg, var(--accent) 0%, #f59e0b 100%);
        }

        .header-container {
            max-width: 1000px;
            margin: 0 auto;
        }

        header h1 {
            font-size: 2.2rem;
            font-weight: 700;
            margin-bottom: 15px;
            letter-spacing: 1px;
            line-height: 1.3;
        }

        header p {
            font-size: 1.2rem;
            opacity: 0.9;
            margin-bottom: 25px;
            font-weight: 300;
        }

        .meta-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 20px;
            background: rgba(255, 255, 255, 0.1);
            padding: 15px;
            border-radius: 8px;
            backdrop-filter: blur(5px);
        }

        .meta-item {
            font-size: 0.95rem;
            text-align: center;
        }

        .meta-item strong {
            color: #fcd34d;
        }

        /* Container & Navigation Layout */
        .container {
            max-width: 1200px;
            margin: 40px auto;
            padding: 0 20px;
            display: grid;
            grid-template-columns: 280px 1fr;
            gap: 40px;
        }

        @media (max-width: 992px) {
            .container {
                grid-template-columns: 1fr;
                margin: 20px auto;
            }
            aside {
                position: static !important;
            }
        }

        /* Sidebar Navigation */
        aside {
            position: sticky;
            top: 20px;
            height: max-content;
        }

        .nav-card {
            background: var(--card-bg);
            padding: 24px;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.03);
            border: 1px solid var(--border);
        }

        .nav-card h3 {
            font-size: 1.1rem;
            margin-bottom: 15px;
            color: var(--primary);
            border-bottom: 2px solid var(--primary-light);
            padding-bottom: 8px;
        }

        .nav-list {
            list-style: none;
        }

        .nav-list li {
            margin-bottom: 8px;
        }

        .nav-list a {
            color: var(--text-dark);
            text-decoration: none;
            font-size: 0.95rem;
            display: block;
            padding: 8px 12px;
            border-radius: 6px;
            transition: all 0.2s;
        }

        .nav-list a:hover {
            background-color: var(--primary-light);
            color: var(--primary);
            padding-left: 18px;
        }

        /* Main Content */
        main {
            display: flex;
            flex-direction: column;
            gap: 35px;
        }

        section {
            background: var(--card-bg);
            padding: 35px;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.03);
            border: 1px solid var(--border);
            scroll-margin-top: 20px;
        }

        h2 {
            font-size: 1.5rem;
            color: var(--primary);
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            border-left: 5px solid var(--primary);
            padding-left: 12px;
        }

        p {
            margin-bottom: 15px;
            color: var(--text-dark);
        }

        /* Tables */
        .table-responsive {
            width: 100%;
            overflow-x: auto;
            margin: 20px 0;
            border-radius: 8px;
            border: 1px solid var(--border);
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
            font-size: 0.95rem;
        }

        th {
            background-color: var(--primary);
            color: white;
            padding: 12px 16px;
            font-weight: 500;
        }

        td {
            padding: 14px 16px;
            border-bottom: 1px solid var(--border);
            vertical-align: top;
        }

        tr:last-child td {
            border-bottom: none;
        }

        tr:nth-child(even) {
            background-color: #f8fafc;
        }

        /* Week Accordion / Blocks */
        .week-card {
            border: 1px solid var(--border);
            border-radius: 8px;
            margin-bottom: 20px;
            overflow: hidden;
            background: #fff;
            box-shadow: 0 2px 6px rgba(0,0,0,0.01);
        }

        .week-header {
            background-color: var(--primary-light);
            color: var(--primary);
            padding: 15px 20px;
            font-weight: 600;
            font-size: 1.1rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid var(--border);
        }

        .week-date {
            font-size: 0.9rem;
            background: rgba(43, 76, 126, 0.1);
            padding: 3px 10px;
            border-radius: 20px;
        }

        .week-body {
            padding: 20px;
        }

        .week-section-title {
            font-size: 1rem;
            font-weight: 600;
            color: var(--secondary);
            margin: 15px 0 8px 0;
            display: flex;
            align-items: center;
        }

        .week-section-title::before {
            content: "•";
            color: var(--secondary);
            font-size: 1.5rem;
            margin-right: 8px;
            line-height: 1;
        }

        ul, ol {
            padding-left: 20px;
            margin-bottom: 15px;
        }

        li {
            margin-bottom: 6px;
        }

        /* Task Block */
        .task-box {
            background-color: #fffaf0;
            border-left: 4px solid var(--accent);
            padding: 15px 20px;
            margin-top: 15px;
            border-radius: 0 8px 8px 0;
        }

        .task-title {
            font-weight: bold;
            color: #c25e1a;
            margin-bottom: 10px;
            font-size: 1.05rem;
        }

        /* Criteria Table Specifics */
        .criteria-table th {
            background-color: #5a6e85;
        }

        /* Summary Quote Block */
        .quote-box {
            background: linear-gradient(to right, var(--primary-light), #f0fdf4);
            border-radius: 12px;
            padding: 30px;
            text-align: center;
            font-size: 1.2rem;
            font-weight: 600;
            color: var(--primary);
            border: 1px solid var(--border);
            margin-top: 20px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.02);
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 30px;
            color: var(--text-light);
            font-size: 0.9rem;
            border-top: 1px solid var(--border);
            margin-top: 40px;
        }

        /* Badges */
        .badge {
            display: inline-block;
            padding: 2px 8px;
            font-size: 0.8rem;
            border-radius: 4px;
            font-weight: 600;
            background-color: #edf2f7;
            color: #4a5568;
            margin-right: 5px;
        }
        
        .badge-tool {
            background-color: #e0f2fe;
            color: #0369a1;
        }
    </style>
</head>
<body>

    <header>
        <div class="header-container">
            <h1>北市大暑期地球科學課程計畫</h1>
            <p>主題：地震學、地球物理與 AI／Agent 輔助教學實作</p>
            
            <div class="meta-grid">
                <div class="meta-item">📅 <strong>時間：</strong>2026/7/17 起，每週五上午 (6週)</div>
                <div class="meta-item">⏱️ <strong>時數：</strong>每次 4 小時，共 24 小時</div>
                <div class="meta-item">👥 <strong>對象：</strong>中小學現職教師</div>
                <div class="meta-item">✨ <strong>精神：</strong>教學相長、動手做、啟發創造力</div>
            </div>
        </div>
    </header>

    <div class="container">
        <aside>
            <div class="nav-card">
                <h3>課程導航</h3>
                <ul class="nav-list">
                    <li><a href="#positioning">一、課程定位</a></li>
                    <li><a href="#goals">二、課程核心目標</a></li>
                    <li><a href="#schedule-table">三、6週課程總表</a></li>
                    <li><a href="#daily-flow">四、每週固定流程</a></li>
                    <li><a href="#weekly-detail">五、每週詳細內容</a></li>
                    <li><a href="#university-map">六、大學課程銜接</a></li>
                    <li><a href="#grading">七、評量方式</a></li>
                </ul>
            </div>
        </aside>

        <main>
            <!-- 一、課程定位 -->
            <section id="positioning">
                <h2>一、課程定位</h2>
                <p>本課程是為中小學現職教師設計的暑期地球科學課程，內容以<strong>地震學與地球物理學</strong>為主軸，同時導入 AI／Agent 工具與雲端平台，讓教師能把地震學知識轉化為可帶回學校使用的教材、互動網頁、資料分析活動與教學專題。</p>
                <p>本課程也可作為開學後「地球物理學」課程的前導與素材庫。暑期課程偏重教師研習、動手做與教學轉化；開學後課程則可在相同素材基礎上加深理論、數學、資料分析與研究應用。</p>
            </section>

            <!-- 二、課程核心目標 -->
            <section id="goals">
                <h2>二、課程核心目標</h2>
                <ol style="padding-left: 20px; display: flex; flex-direction: column; gap: 8px;">
                    <li>建立中小學教師對地震學與地球物理學的基本理解。</li>
                    <li>學會使用真實地震資料進行簡單分析與教學設計。</li>
                    <li>練習將地震學概念轉化成中小學可理解的活動。</li>
                    <li>熟悉 <span class="badge badge-tool">opencode</span> <span class="badge badge-tool">Antigravity CLI</span> <span class="badge badge-tool">Hermes agent</span> <span class="badge badge-tool">GitHub</span> <span class="badge badge-tool">Hugging Face</span> <span class="badge badge-tool">Vercel</span> <span class="badge badge-tool">Google GAS</span> <span class="badge badge-tool">Google GWS</span> 等工具。</li>
                    <li>透過 Google GWS 與 GAS 建立教學自動化、資料收集與成果展示流程。</li>
                    <li>每週完成一個可檢核的作業。</li>
                    <li>安排一次野外實驗或簡易地震儀觀測活動。</li>
                    <li>最後產出一份可帶回學校使用的地震教學作品。</li>
                </ol>
            </section>

            <!-- 三、6 週課程總表與可檢核作業 -->
            <section id="schedule-table">
                <h2>三、6 週課程總表與可檢核作業</h2>
                <div class="table-responsive">
                    <table>
                        <thead>
                            <tr>
                                <th style="width: 10%;">週次</th>
                                <th style="width: 12%;">日期</th>
                                <th style="width: 25%;">主題</th>
                                <th style="width: 23%;">工具／案例</th>
                                <th style="width: 30%;">可檢核作業與標準</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td><strong>Week 1</strong></td>
                                <td>7/17</td>
                                <td>課程介紹、帳號申請、軟體安裝、工作流程建立</td>
                                <td>Google GWS, GitHub, Hugging Face, Vercel, GAS, opencode, Antigravity CLI, Hermes agent</td>
                                <td><strong>作業 1：完成個人數位學習工作區</strong><br><small style="color:var(--text-light)">標準：繳交帳號清單、GitHub repo 連結、GAS 測試成功等</small></td>
                            </tr>
                            <tr>
                                <td><strong>Week 2</strong></td>
                                <td>7/24</td>
                                <td>地震儀、加速度、地震動與震度</td>
                                <td>手機感測器、Google Sheets、GAS、IRIS ground-shaking activity</td>
                                <td><strong>作業 2：完成簡易震動觀測活動</strong><br><small style="color:var(--text-light)">標準：繳交一筆震動資料、圖表、學生學習單與教學說明</small></td>
                            </tr>
                            <tr>
                                <td><strong>Week 3</strong></td>
                                <td>7/31</td>
                                <td>P-S 到時差、旅行時間曲線與震央定位</td>
                                <td>IRIS 震央定位活動、Python、opencode、GitHub</td>
                                <td><strong>作業 3：完成震央定位教學範例</strong><br><small style="color:var(--text-light)">標準：繳交 P/S 到時表、三測站定位圖、程式或試算表連結</small></td>
                            </tr>
                            <tr>
                                <td><strong>Week 4</strong></td>
                                <td>8/7</td>
                                <td>課本第 4 章精讀與真實地震波形資料</td>
                                <td>Introduction to Earthquake Seismology 第 4 章、jAmaSeis、Hugging Face Dataset</td>
                                <td><strong>作業 4：完成第 4 章導讀與波形分析小報告</strong><br><small style="color:var(--text-light)">標準：繳交一頁中文導讀、波形圖標記、三個教學重點與反思</small></td>
                            </tr>
                            <tr>
                                <td><strong>Week 5</strong></td>
                                <td>8/14</td>
                                <td>規模、震度、場址效應與建物反應</td>
                                <td>IRIS Magnitude/Intensity, Buildings in Earthquakes, Vercel, GAS</td>
                                <td><strong>作業 5：完成地震防災互動網頁初版</strong><br><small style="color:var(--text-light)">標準：繳交網頁連結、規模 vs 震度說明、場址效應與互動題</small></td>
                            </tr>
                            <tr>
                                <td><strong>Week 6</strong></td>
                                <td>8/21</td>
                                <td>野外實驗、成果整合與教案發表</td>
                                <td>地震儀或手機感測器、Teachable Moments、Hermes agent、GitHub Pages</td>
                                <td><strong>作業 6：完成期末教學作品與 5–7 分鐘發表</strong><br><small style="color:var(--text-light)">標準：繳交完整教案、學習單、數位作品連結與成果簡報</small></td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </section>

            <!-- 四、每週 4 小時固定流程 -->
            <section id="daily-flow">
                <h2>四、每週 4 小時固定流程</h2>
                <div class="table-responsive" style="max-width: 600px;">
                    <table>
                        <thead>
                            <tr>
                                <th style="width: 30%;">時間分配</th>
                                <th style="width: 70%;">活動內容</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td><strong>0:00–0:20</strong></td>
                                <td>本週導入：台灣地震案例、新聞、課程目標</td>
                            </tr>
                            <tr>
                                <td><strong>0:20–1:10</strong></td>
                                <td>地震學／地球物理核心概念</td>
                            </tr>
                            <tr>
                                <td><strong>1:10–2:00</strong></td>
                                <td>IRIS 案例、真實資料或教學活動操作</td>
                            </tr>
                            <tr>
                                <td><strong>2:00–3:20</strong></td>
                                <td>數位工具實作與教材製作</td>
                            </tr>
                            <tr>
                                <td><strong>3:20–4:00</strong></td>
                                <td>作業說明、小組分享、作品整理、下週任務</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <p style="font-size: 0.9rem; color: var(--text-light); font-style: italic;">💡 註：第一週因需要建立環境，調整為「介紹與安裝工作坊」，不進行正式 IRIS 活動實作。</p>
            </section>

            <!-- 五、每週詳細內容 -->
            <section id="weekly-detail">
                <h2>五、每週課程詳細內容</h2>

                <!-- Week 1 -->
                <div class="week-card">
                    <div class="week-header">
                        <span>Week 1：課程介紹、帳號申請、軟體安裝與工作流程建立</span>
                        <span class="week-date">2026/7/17</span>
                    </div>
                    <div class="week-body">
                        <p><strong>本週定位：</strong>讓所有教師都能建立後續 5 週會使用的基本環境，不安排 Human Wave Demo。</p>
                        <div class="week-section-title">本週內容</div>
                        <ul>
                            <li>課程總覽與學習目標說明、建立 Google Drive 課程資料夾</li>
                            <li>建立 GitHub, Hugging Face, Vercel 帳號與個人 repo</li>
                            <li>測試 Google Forms, Sheets, Apps Script (GAS)</li>
                            <li>安裝環境確認：Git, VS Code, Python, Node.js, Java</li>
                            <li>導覽與安裝工具：opencode, Antigravity CLI, Hermes agent</li>
                            <li>瀏覽 IRIS InClass 地震學教學資源並撰寫個人學習目標</li>
                        </ul>
                        <div class="task-box">
                            <div class="task-title">📝 作業 1：完成個人數位學習工作區</div>
                            <p><strong>繳交內容：</strong>雲端資料夾與帳號截圖、GitHub repo 連結、GAS 測試成功截圖、軟體安裝檢查表、100–200字學習目標。</p>
                            <div class="table-responsive">
                                <table class="criteria-table">
                                    <thead>
                                        <tr><th style="width: 30%;">項目</th><th>通過標準</th></tr>
                                    </thead>
                                    <tbody>
                                        <tr><td><strong>帳號與 GitHub</strong></td><td>Google, GitHub, Hugging Face, Vercel 達3項；repo 含 README.md</td></tr>
                                        <tr><td><strong>GAS 與安裝</strong></td><td>成功執行測試程式；Git, VS Code, Python 至少完成 2 項</td></tr>
                                    </tbody>
                                </table>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Week 2 -->
                <div class="week-card">
                    <div class="week-header">
                        <span>Week 2：地震儀、加速度、地震動與震度</span>
                        <span class="week-date">2026/7/24</span>
                    </div>
                    <div class="week-body">
                        <p><strong>本週主題：</strong>地震儀到底記錄了什麼？地面搖晃如何被量化？震度和加速度有什麼關係？</p>
                        <div class="week-section-title">教學活動</div>
                        <p>使用 IRIS 的 ground-shaking 類活動，讓學生透過三分量加速度計、手機、筆電或 USB 感測器理解地面搖晃與加速度測量。</p>
                        <div class="task-box">
                            <div class="task-title">📝 作業 2：完成簡易震動觀測活動</div>
                            <p><strong>繳交內容：</strong>手機或感測器震動紀錄一筆、Google Sheets 圖表、學生版學習單、教師版教學說明、200字說明活動如何幫助理解震度。</p>
                            <div class="table-responsive">
                                <table class="criteria-table">
                                    <thead>
                                        <tr><th style="width: 30%;">項目</th><th>通過標準</th></tr>
                                    </thead>
                                    <tbody>
                                        <tr><td><strong>資料與圖表</strong></td><td>至少有一筆實測或模擬震動資料，且能呈現震動強弱變化</td></tr>
                                        <tr><td><strong>教學設計</strong></td><td>學習單至少 3 題；教學說明能清楚區分「感覺到的搖晃」與「儀器量測」</td></tr>
                                    </tbody>
                                </table>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Week 3 -->
                <div class="week-card">
                    <div class="week-header">
                        <span>Week 3：P-S 到時差、旅行時間曲線與震央定位</span>
                        <span class="week-date">2026/7/31</span>
                    </div>
                    <div class="week-body">
                        <p><strong>本週主題：</strong>只靠幾個測站的地震波紀錄，如何知道地震發生在哪裡？</p>
                        <div class="week-section-title">教學活動</div>
                        <p>使用 IRIS 的震央定位活動。學生從三分量地震紀錄中辨識 P 波與 S 波，量測 P-S 到時差，再用旅行時間曲線估算震央距，最後進行震央定位。</p>
                        <div class="task-box">
                            <div class="task-title">📝 作業 3：完成震央定位教學範例</div>
                            <p><strong>繳交內容：</strong>三測站 P/S 到時與到時差計算表、震央距估算結果、三測站定位圖、GitHub 程式或 Google Sheets 連結、學生提問設計。</p>
                            <div class="table-responsive">
                                <table class="criteria-table">
                                    <thead>
                                        <tr><th style="width: 30%;">項目</th><th>通過標準</th></tr>
                                    </thead>
                                    <tbody>
                                        <tr><td><strong>定位與數據</strong></td><td>正確標示至少三個測站資料，並由 P-S 到時差推估距離畫出定位圓</td></tr>
                                        <tr><td><strong>教學設計</strong></td><td>能透過問題設計解釋為什麼定位至少需要三個測站</td></tr>
                                    </tbody>
                                </table>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Week 4 -->
                <div class="week-card">
                    <div class="week-header">
                        <span>Week 4：課本第 4 章精讀與真實地震波形資料</span>
                        <span class="week-date">2026/8/7</span>
                    </div>
                    <div class="week-body">
                        <p><strong>本週主題：</strong>精讀 <i>Introduction to Earthquake Seismology</i> 第 4 章。作為理論深化週，連結前幾週的地震觀測、地震波與定位概念。</p>
                        <div class="week-section-title">教學活動</div>
                        <p>使用 jAmaSeis 或其他即時地震波形工具，搭配真實地震事件資料，進行波形觀察、P/S 波辨識與教學轉化。</p>
                        <div class="task-box">
                            <div class="task-title">📝 作業 4：完成第 4 章導讀與波形分析小報告</div>
                            <p><strong>繳交內容：</strong>一頁第 4 章中文導讀、真實波形圖（標示 P/S 波或其他重要波相）、三個教學重點、200字中小學 vs 大學地球物理學適用性反思。</p>
                            <div class="table-responsive">
                                <table class="criteria-table">
                                    <thead>
                                        <tr><th style="width: 30%;">項目</th><th>通過標準</th></tr>
                                    </thead>
                                    <tbody>
                                        <tr><td><strong>導讀與波形</strong></td><td>用教師能懂的語言整理重點；含真實波形圖並標出至少一個特徵</td></tr>
                                        <tr><td><strong>教學轉化</strong></td><td>能清楚區分「中小學版本」與「大學地球物理學版本」的核心差異</td></tr>
                                    </tbody>
                                </table>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Week 5 -->
                <div class="week-card">
                    <div class="week-header">
                        <span>Week 5：規模、震度、場址效應與建物反應</span>
                        <span class="week-date">2026/8/14</span>
                    </div>
                    <div class="week-body">
                        <p><strong>本週主題：</strong>解答最混淆、最貼近防災的核心問題：規模與震度不同點？同場地震為何各地搖晃不同？建物地盤的影響？</p>
                        <div class="week-section-title">教學活動</div>
                        <p>使用 IRIS 的 Magnitude and Intensity 類資源，並搭配建物反應與場址效應案例。</p>
                        <div class="task-box">
                            <div class="task-title">📝 作業 5：完成地震防災互動網頁初版</div>
                            <p><strong>繳交內容：</strong>網頁連結（GitHub Pages/Vercel）、「規模 vs 震度」比較圖、場址效應說明、學生互動問題、教師教學提醒與 200字防災應用說明。</p>
                            <div class="table-responsive">
                                <table class="criteria-table">
                                    <thead>
                                        <tr><th style="width: 30%;">項目</th><th>通過標準</th></tr>
                                    </thead>
                                    <tbody>
                                        <tr><td><strong>網頁與概念</strong></td><td>網頁可公開或內部開啟；能清楚區分規模與震度並說明場址效應</td></tr>
                                        <tr><td><strong>互動設計</strong></td><td>設計出至少一題可供學生回答的互動問題</td></tr>
                                    </tbody>
                                </table>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Week 6 -->
                <div class="week-card">
                    <div class="week-header">
                        <span>Week 6：野外實驗、成果整合與教案發表</span>
                        <span class="week-date">2026/8/21</span>
                    </div>
                    <div class="week-body">
                        <p><strong>本週主題：</strong>成果整合與教案發表。若借用順利，安排野外或校園微動觀測；亦可改用手機感測器、公開測站資料或 IRIS 即時資料。</p>
                        <div class="week-section-title">教學活動</div>
                        <p>搭配 IRIS Teachable Moments 或近期地震案例，進行教案改寫成果發表與展示。</p>
                        <div class="task-box">
                            <div class="task-title">📝 作業 6：完成期末教學作品與 5–7 分鐘發表</div>
                            <p><strong>繳交內容：</strong>完整教案、學生學習單、教師說明、數位作品連結、成果簡報、300字課程反思、參與口頭發表。</p>
                            <div class="table-responsive">
                                <table class="criteria-table">
                                    <thead>
                                        <tr><th style="width: 30%;">項目</th><th>通過標準</th></tr>
                                    </thead>
                                    <tbody>
                                        <tr><td><strong>科學與活動</strong></td><td>含明確地震學/地球物理概念；活動中小學生可操作，數位作品可開</td></tr>
                                        <tr><td><strong>發表與反思</strong></td><td>能說明設計理念、操作流程、教學價值，以及如何啟發興趣與創造力</td></tr>
                                    </tbody>
                                </table>
                            </div>
                        </div>
                    </div>
                </div>

            </section>

            <!-- 六、開學後「地球物理學」課程共用方式 -->
            <section id="university-map">
                <h2>六、開學後「地球物理學」課程共用方式</h2>
                <p>本暑期課程與開學後的正式大學部「地球物理學」緊密相連，下表為延伸與加深方向：</p>
                <div class="table-responsive">
                    <table>
                        <thead>
                            <tr>
                                <th style="width: 40%;">暑期課程內容 (教師研習/動手做)</th>
                                <th style="width: 60%;">開學後地球物理學可延伸方向 (理論/研究)</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td><strong>Week 1 工具環境</strong></td>
                                <td>進階 GitHub 工作流與大數據專業資料分析環境建立</td>
                            </tr>
                            <tr>
                                <td><strong>Week 2 地震動與震度</strong></td>
                                <td>地震動參數計算、PGA/PGV 理論、新舊震度換算與頻譜分析</td>
                            </tr>
                            <tr>
                                <td><strong>Week 3 震央定位</strong></td>
                                <td>走時走時反演、走時表公式、定位不確定性與誤差橢圓分析</td>
                            </tr>
                            <tr>
                                <td><strong>Week 4 第 4 章精讀</strong></td>
                                <td>波動方程推導、波相識別、震源機制解理論深化</td>
                            </tr>
                            <tr>
                                <td><strong>Week 5 場址效應</strong></td>
                                <td>淺層地球物理探勘、H/V 譜比法、地震工程與結構反應分析</td>
                            </tr>
                            <tr>
                                <td><strong>Week 6 野外實驗</strong></td>
                                <td>專業儀器密集陣列觀測、實際地震資料庫訊號處理與專題研究報告</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </section>

            <!-- 七、評量方式 -->
            <section id="grading">
                <h2>七、評量方式</h2>
                <div class="table-responsive" style="max-width: 500px;">
                    <table>
                        <thead>
                            <tr>
                                <th>評量項目</th>
                                <th style="text-align: right;">比例</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td>每週可檢核作業 (共 6 週，每週 10%)</td>
                                <td style="text-align: right; font-weight: bold; color: var(--accent);">60%</td>
                            </tr>
                            <tr>
                                <td>課堂參與與討論 (含工具實作、教學轉化)</td>
                                <td style="text-align: right; font-weight: bold; color: var(--accent);">20%</td>
                            </tr>
                            <tr>
                                <td>期末成果發表 (第 6 週作品與口頭發表)</td>
                                <td style="text-align: right; font-weight: bold; color: var(--accent);">20%</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </section>

            <!-- 課程一句話總結 -->
            <div class="quote-box">
                🎯 課程核心：這門課的目標不是只教地震學，而是讓中小學教師親手把地震學、地球物理、真實資料、AI agent、雲端平台與互動教材整合起來，做出能帶回學校、啟發學生興趣與創造力的地球科學教學作品。
            </div>
        </main>
    </div>

    <footer>
        <p>© 2026 北市大暑期地球科學課程教學團隊 - 地震學、地球物理與 AI／Agent 輔助教學實作</p>
    </footer>

</body>
</html>
"""

with open("index.html", "w", encoding="utf-8") as f:
    f.write(html_content)

print("index.html generated successfully.")
