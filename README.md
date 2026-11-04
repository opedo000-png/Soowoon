# Soowoon
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>바둑 리그전 & 실시간 공유 매니저</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Firebase SDK (Modular CDN) -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-app.js";
        import { getDatabase, ref, set, onValue, update } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-database.js";

        // Firebase 설정 (공개 테스트용 기본 설정 - 필요시 본인 Firebase 정보로 교체 가능)
        const firebaseConfig = {
            databaseURL: "https://baduk-league-default-rtdb.firebaseio.com/"
        };

        const app = initializeApp(firebaseConfig);
        const db = getDatabase(app);
        
        // 전역으로 내보내기
        window.firebaseDB = { db, ref, set, onValue, update };
    </script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Pretendard:wght@300;400;500;600;700&display=swap');
        body { font-family: 'Pretendard', sans-serif; }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen flex flex-col">

    <!-- 상단 헤더 -->
    <header class="bg-slate-900 text-white shadow-md">
        <div class="max-w-4xl mx-auto px-4 py-4 flex flex-col sm:flex-row justify-between items-center gap-4">
            <div class="flex items-center gap-2">
                <span class="text-2xl">⚫⚪</span>
                <h1 class="text-xl font-bold tracking-tight">바둑 리그전 클라우드 매니저</h1>
            </div>
            <div class="flex items-center gap-2 w-full sm:w-auto justify-end">
                <select id="seasonSelect" class="bg-slate-800 text-white border border-slate-700 px-3 py-1.5 rounded-lg text-sm font-medium focus:outline-none focus:ring-2 focus:ring-indigo-500">
                    <!-- 월별 옵션 동적 생성 -->
                </select>
                <button onclick="app.openSeasonModal()" class="bg-indigo-600 hover:bg-indigo-500 text-white px-3 py-1.5 rounded-lg text-sm font-medium transition shadow-sm">
                    + 월 추가
                </button>
            </div>
        </div>
    </header>

    <!-- 메인 컨테이너 -->
    <main class="max-w-4xl w-full mx-auto p-4 flex-grow space-y-6">

        <!-- 상태 알림 바 -->
        <div id="connectionStatus" class="bg-amber-50 border border-amber-200 text-amber-800 px-4 py-2.5 rounded-xl text-sm flex items-center justify-between">
            <div class="flex items-center gap-2">
                <span class="w-2.5 h-2.5 rounded-full bg-amber-500 animate-pulse"></span>
                <span id="statusText">클라우드 서버에 연결 중입니다...</span>
            </div>
            <span class="text-xs text-amber-600 font-medium">실시간 동기화 활성화됨</span>
        </div>

        <!-- 탭 메뉴 -->
        <div class="flex border-b border-slate-200 bg-white rounded-xl p-1 shadow-sm">
            <button onclick="app.switchTab('players')" id="tabBtn-players" class="flex-1 py-2.5 text-sm font-semibold rounded-lg transition text-indigo-600 bg-indigo-50">
                👤 선수 명단
            </button>
            <button onclick="app.switchTab('matches')" id="tabBtn-matches" class="flex-1 py-2.5 text-sm font-semibold rounded-lg transition text-slate-500 hover:text-slate-800">
                ⚔️ 대진표 및 결과
            </button>
            <button onclick="app.switchTab('ranking')" id="tabBtn-ranking" class="flex-1 py-2.5 text-sm font-semibold rounded-lg transition text-slate-500 hover:text-slate-800">
                🏆 실시간 순위
            </button>
        </div>

        <!-- 1. 선수 명단 탭 -->
        <section id="tab-players" class="space-y-4">
            <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-100">
                <h2 class="text-base font-bold text-slate-900 mb-3">새 선수 등록</h2>
                <form onsubmit="app.addPlayer(event)" class="flex gap-2">
                    <input type="text" id="playerNameInput" placeholder="선수 이름 입력 (예: 이세돌)" required
                        class="flex-grow px-4 py-2.5 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-indigo-500 text-sm">
                    <button type="submit" class="bg-indigo-600 hover:bg-indigo-500 text-white px-5 py-2.5 rounded-xl text-sm font-semibold transition shadow-sm">
                        등록하기
                    </button>
                </form>
            </div>

            <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-100">
                <div class="flex justify-between items-center mb-4">
                    <h2 class="text-base font-bold text-slate-900">현재 월 참가 선수 (<span id="playerCount">0</span>명)</h2>
                    <span class="text-xs text-slate-400">최소 3명 이상 등록 시 대진표 생성 가능</span>
                </div>
                <div id="playerListContainer" class="divide-y divide-slate-100">
                    <!-- 선수 목록이 동적으로 들어감 -->
                </div>
            </div>
        </section>

        <!-- 2. 대진표 탭 -->
        <section id="tab-matches" class="hidden space-y-4">
            <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-100 flex flex-col sm:flex-row justify-between items-center gap-4">
                <div>
                    <h2 class="text-base font-bold text-slate-900">리그 대진표 관리</h2>
                    <p class="text-xs text-slate-500 mt-0.5">라운드별로 경기를 진행하고 승부를 기록하세요.</p>
                </div>
                <div class="flex gap-2 w-full sm:w-auto">
                    <button onclick="app.generateMatches()" class="flex-1 sm:flex-none bg-indigo-600 hover:bg-indigo-500 text-white px-4 py-2 rounded-xl text-sm font-semibold transition shadow-sm">
                        🔄 대진표 자동 생성/재설정
                    </button>
                    <button onclick="app.shareKakaoText()" class="flex-1 sm:flex-none bg-amber-500 hover:bg-amber-400 text-white px-4 py-2 rounded-xl text-sm font-semibold transition shadow-sm">
                        📤 카톡 공유 텍스트 복사
                    </button>
                </div>
            </div>

            <div id="matchesContainer" class="space-y-4">
                <!-- 라운드별 대진이 동적으로 들어감 -->
            </div>
        </section>

        <!-- 3. 실시간 순위 탭 -->
        <section id="tab-ranking" class="hidden space-y-4">
            <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-100">
                <div class="flex justify-between items-center mb-4">
                    <h2 class="text-base font-bold text-slate-900">🏆 실시간 순위표</h2>
                    <span class="text-xs text-slate-400">승수 〉 승률 〉 등록순 정렬</span>
                </div>
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="border-b border-slate-200 text-slate-400 text-xs uppercase tracking-wider">
                                <th class="py-3 px-3 font-semibold">순위</th>
                                <th class="py-3 px-3 font-semibold">선수명</th>
                                <th class="py-3 px-3 font-semibold text-center">전적 (승-패)</th>
                                <th class="py-3 px-3 font-semibold text-center">승률</th>
                            </tr>
                        </thead>
                        <tbody id="rankingTableBody" class="divide-y divide-slate-100 text-sm">
                            <!-- 순위 데이터 동적 생성 -->
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

    </main>

    <!-- 월 추가 모달 -->
    <div id="seasonModal" class="fixed inset-0 bg-black/50 backdrop-blur-sm hidden items-center justify-center p-4 z-50">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 space-y-4 shadow-xl">
            <h3 class="text-lg font-bold text-slate-900">새로운 월(시즌) 추가</h3>
            <p class="text-xs text-slate-500">예: 2026년 3월, 4월 리그 등 원하는 이름을 입력하세요.</p>
            <input type="text" id="newSeasonInput" placeholder="예: 2026년 3월 리그" 
                class="w-full px-4 py-2.5 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-indigo-500 text-sm">
            <div class="flex justify-end gap-2 pt-2">
                <button onclick="app.closeSeasonModal()" class="px-4 py-2 text-sm font-medium text-slate-600 hover:bg-slate-100 rounded-xl transition">취소</button>
                <button onclick="app.createSeason()" class="px-5 py-2 text-sm font-semibold bg-indigo-600 text-white rounded-xl hover:bg-indigo-500 transition">추가하기</button>
            </div>
        </div>
    </div>

    <!-- 앱 로직 스크립트 -->
    <script type="module">
        class BadukLeagueApp {
            constructor() {
                this.currentSeason = '2026년 3월 리그';
                this.seasonsData = {};
                this.dbRef = null;
                this.initApp();
            }

            async initApp() {
                // Firebase 로딩 대기 후 연결
                const checkInterval = setInterval(() => {
                    if (window.firebaseDB) {
                        clearInterval(checkInterval);
                        this.setupFirebase();
                    }
                }, 100);
            }

            setupFirebase() {
                const { db, ref, onValue } = window.firebaseDB;
                this.dbRef = ref(db, 'badukLeagueData');

                onValue(this.dbRef, (snapshot) => {
                    const data = snapshot.val();
                    if (data) {
                        this.seasonsData = data;
                        document.getElementById('statusText').innerText = "클라우드 서버와 실시간 연결되었습니다.";
                        document.getElementById('connectionStatus').className = "bg-emerald-50 border border-emerald-200 text-emerald-800 px-4 py-2.5 rounded-xl text-sm flex items-center justify-between";
                    } else {
                        // 초기 데이터 세팅
                        this.seasonsData = {
                            [this.currentSeason]: { players: [], matches: [] }
                        };
                        this.saveData();
                    }
                    this.updateSeasonSelect();
                    this.renderAll();
                }, (error) => {
                    document.getElementById('statusText').innerText = "클라우드 연결 실패 (로컬 모드로 동작합니다)";
                    document.getElementById('connectionStatus').className = "bg-rose-50 border border-rose-200 text-rose-800 px-4 py-2.5 rounded-xl text-sm flex items-center justify-between";
                });
            }

            saveData() {
                if (window.firebaseDB) {
                    const { db, ref, set } = window.firebaseDB;
                    set(ref(db, 'badukLeagueData'), this.seasonsData).catch(err => console.error(err));
                }
            }

            switchTab(tabName) {
                ['players', 'matches', 'ranking'].forEach(t => {
                    document.getElementById(`tab-${t}`).classList.add('hidden');
                    document.getElementById(`tabBtn-${t}`).className = "flex-1 py-2.5 text-sm font-semibold rounded-lg transition text-slate-500 hover:text-slate-800";
                });
                document.getElementById(`tab-${tabName}`).classList.remove('hidden');
                document.getElementById(`tabBtn-${tabName}`).className = "flex-1 py-2.5 text-sm font-semibold rounded-lg transition text-indigo-600 bg-indigo-50 shadow-sm";
            }

            openSeasonModal() {
                document.getElementById('seasonModal').classList.remove('hidden');
                document.getElementById('seasonModal').classList.add('flex');
            }

            closeSeasonModal() {
                document.getElementById('seasonModal').classList.add('hidden');
                document.getElementById('seasonModal').classList.remove('flex');
                document.getElementById('newSeasonInput').value = '';
            }

            createSeason() {
                const input = document.getElementById('newSeasonInput');
                const name = input.value.trim();
                if (!name) return alert('시즌 이름을 입력해주세요.');
                if (this.seasonsData[name]) return alert('이미 존재하는 시즌 이름입니다.');

                this.seasonsData[name] = { players: [], matches: [] };
                this.currentSeason = name;
                this.saveData();
                this.closeSeasonModal();
                this.updateSeasonSelect();
                this.renderAll();
            }

            updateSeasonSelect() {
                const select = document.getElementById('seasonSelect');
                select.innerHTML = '';
                Object.keys(this.seasonsData).forEach(season => {
                    const opt = document.createElement('option');
                    opt.value = season;
                    opt.innerText = season;
                    if (season === this.currentSeason) opt.selected = true;
                    select.appendChild(opt);
                });
                select.onchange = (e) => {
                    this.currentSeason = e.target.value;
                    this.renderAll();
                };
            }

            addPlayer(e) {
                e.preventDefault();
                const input = document.getElementById('playerNameInput');
                const name = input.value.trim();
                if (!name) return;

                const currentData = this.seasonsData[this.currentSeason] || { players: [], matches: [] };
                if (currentData.players.some(p => p.name === name)) {
                    alert('이미 등록된 선수 이름입니다.');
                    return;
                }

                currentData.players.push({ id: 'p_' + Date.now() + Math.random().toString(36).substr(2, 4), name });
                input.value = '';
                this.saveData();
                this.renderAll();
            }

            removePlayer(id) {
                if (!confirm('정말 이 선수를 삭제하시겠습니까?')) return;
                const currentData = this.seasonsData[this.currentSeason];
                currentData.players = currentData.players.p_filter ? currentData.players.filter(p => p.id !== id) : currentData.players.filter(p => p.id !== id);
                currentData.matches = []; // 선수 변경 시 대진표 초기화
                this.saveData();
                this.renderAll();
            }

            generateMatches() {
                const currentData = this.seasonsData[this.currentSeason];
                const players = currentData.players;
                if (players.length < 3) {
                    alert('리그전을 진행하려면 최소 3명 이상의 선수가 필요합니다.');
                    return;
                }

                // 풀리그(Round-Robin) 대진 생성 알고리즘
                let list = [...players];
                if (list.length % 2 !== 0) {
                    list.push({ id: 'bye', name: '부전승(휴식)' });
                }

                const numRounds = list.length - 1;
                const half = list.length / 2;
                let matches = [];

                let scheduleList = [...list];
                for (let r = 0; r < numRounds; r++) {
                    let roundMatches = [];
                    for (let i = 0; i < half; i++) {
                        let p1 = scheduleList[i];
                        let p2 = scheduleList[scheduleList.length - 1 - i];

                        if (p1.id !== 'bye' && p2.id !== 'bye') {
                            roundMatches.push({
                                id: `m_${r}_${i}_${Date.now()}`,
                                round: r + 1,
                                p1: p1.id,
                                p1Name: p1.name,
                                p2: p2.id,
                                p2Name: p2.name,
                                winner: null // null: 미진행, p1: p1승, p2: p2승, draw: 무승부
                            });
                        }
                    }
                    matches.push({ round: r + 1, matches: roundMatches });
                    // 회전식 리그 배열 변동
                    let temp = scheduleList.splice(1, 1)[0];
                    scheduleList.splice(scheduleList.length - 1, 0, temp);
                }

                currentData.matches = matches;
                this.saveData();
                this.renderAll();
                alert('대진표가 성공적으로 생성되었습니다!');
            }

            setWinner(roundIdx, matchId, winner) {
                const currentData = this.seasonsData[this.currentSeason];
                const roundObj = currentData.matches.find(r => r.round === roundIdx);
                if (roundObj) {
                    const match = roundObj.matches.find(m => m.id === matchId);
                    if (match) {
                        match.winner = winner;
                        this.saveData();
                        this.renderAll();
                    }
                }
            }

            renderAll() {
                const currentData = this.seasonsData[this.currentSeason] || { players: [], matches: [] };
                
                // 1. 선수 명단 렌더링
                document.getElementById('playerCount').innerText = currentData.players.length;
                const playerContainer = document.getElementById('playerListContainer');
                if (currentData.players.length === 0) {
                    playerContainer.innerHTML = `<p class="text-sm text-slate-400 py-4 text-center">등록된 선수가 없습니다.</p>`;
                } else {
                    playerContainer.innerHTML = currentData.players.map((p, idx) => `
                        <div class="py-3 flex justify-between items-center">
                            <span class="text-sm font-medium text-slate-700">${idx + 1}. ${p.name}</span>
                            <button onclick="app.removePlayer('${p.id}')" class="text-xs text-rose-500 hover:text-rose-700 font-medium">삭제</button>
                        </div>
                    `).join('');
                }

                // 2. 대진표 렌더링
                const matchesContainer = document.getElementById('matchesContainer');
                if (currentData.matches.length === 0) {
                    matchesContainer.innerHTML = `
                        <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 text-center space-y-3">
                            <p class="text-sm text-slate-500">아직 생성된 대진표가 없습니다.</p>
                            <button onclick="app.generateMatches()" class="bg-indigo-600 hover:bg-indigo-500 text-white px-5 py-2.5 rounded-xl text-sm font-semibold transition shadow-sm">
                                대진표 자동 생성하기
                            </button>
                        </div>
                    `;
                } else {
                    matchesContainer.innerHTML = currentData.matches.map(r => `
                        <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-100 space-y-3">
                            <h3 class="text-sm font-bold text-slate-900 border-b border-slate-100 pb-2">제 ${r.round} 라운드</h3>
                            <div class="space-y-2">
                                ${r.matches.map(m => `
                                    <div class="flex flex-col sm:flex-row items-center justify-between bg-slate-50 p-3 rounded-xl gap-3">
                                        <div class="flex items-center justify-center gap-2 w-full sm:w-auto">
                                            <span class="font-semibold text-sm ${m.winner === 'p1' ? 'text-indigo-600 font-bold' : 'text-slate-700'}">⚪ ${m.p1Name}</span>
                                            <span class="text-xs text-slate-400">vs</span>
                                            <span class="font-semibold text-sm ${m.winner === 'p2' ? 'text-indigo-600 font-bold' : 'text-slate-700'}">⚫ ${m.p2Name}</span>
                                        </div>
                                        <div class="flex items-center gap-1.5 w-full sm:w-auto justify-center">
                                            <button onclick="app.setWinner(${r.round}, '${m.id}', 'p1')" class="px-3 py-1.5 rounded-lg text-xs font-semibold transition ${m.winner === 'p1' ? 'bg-indigo-600 text-white shadow-sm' : 'bg-white border border-slate-200 text-slate-600 hover:bg-slate-100'}">
                                                ${m.p1Name} 승
                                            </button>
                                            <button onclick="app.setWinner(${r.round}, '${m.id}', 'draw')" class="px-2.5 py-1.5 rounded-lg text-xs font-semibold transition ${m.winner === 'draw' ? 'bg-amber-500 text-white shadow-sm' : 'bg-white border border-slate-200 text-slate-600 hover:bg-slate-100'}">
                                                무승부
                                            </button>
                                            <button onclick="app.setWinner(${r.round}, '${m.id}', 'p2')" class="px-3 py-1.5 rounded-lg text-xs font-semibold transition ${m.winner === 'p2' ? 'bg-indigo-600 text-white shadow-sm' : 'bg-white border border-slate-200 text-slate-600 hover:bg-slate-100'}">
                                                ${m.p2Name} 승
                                            </button>
                                        </div>
                                    </div>
                                `).join('')}
                            </div>
                        </div>
                    `).join('');
                }

                // 3. 순위 산출 및 렌더링
                const stats = {};
                currentData.players.forEach(p => {
                    stats[p.id] = { name: p.name, wins: 0, losses: 0, draws: 0, matchesPlayed: 0 };
                });

                currentData.matches.forEach(r => {
                    r.matches.forEach(m => {
                        if (m.winner === 'p1') {
                            if (stats[m.p1]) stats[m.p1].wins++;
                            if (stats[m.p2]) stats[m.p2].losses++;
                        } else if (m.winner === 'p2') {
                            if (stats[m.p2]) stats[m.p2].wins++;
                            if (stats[m.p1]) stats[m.p1].losses++;
                        } else if (m.winner === 'draw') {
                            if (stats[m.p1]) stats[m.p1].draws++;
                            if (stats[m.p2]) stats[m.p2].draws++;
                        }
                    });
                });

                const rankingList = Object.values(stats).map(s => {
                    s.matchesPlayed = s.wins + s.losses + s.draws;
                    s.winRate = s.matchesPlayed > 0 ? (s.wins / s.matchesPlayed) : 0;
                    return s;
                }).sort((a, b) => {
                    if (b.wins !== a.wins) return b.wins - a.wins;
                    if (b.winRate !== a.winRate) return b.winRate - a.winRate;
                    return 0;
                });

                const rankingBody = document.getElementById('rankingTableBody');
                if (rankingList.length === 0) {
                    rankingBody.innerHTML = `<tr><td colspan="4" class="py-4 text-center text-slate-400">등록된 선수가 없습니다.</td></tr>`;
                } else {
                    rankingBody.innerHTML = rankingList.map((s, idx) => `
                        <tr class="hover:bg-slate-50 transition">
                            <td class="py-3 px-3 font-bold text-slate-900">${idx + 1}위</td>
                            <td class="py-3 px-3 font-medium text-slate-800">${s.name}</td>
                            <td class="py-3 px-3 text-center text-slate-600">${s.wins}승 ${s.draws ? s.draws + '무 ' : ''}${s.losses}패</td>
                            <td class="py-3 px-3 text-center text-indigo-600 font-semibold">${(s.winRate * 100).toFixed(0)}%</td>
                        </tr>
                    `).join('');
                }
            }

            shareKakaoText() {
                const currentData = this.seasonsData[this.currentSeason] || { players: [], matches: [] };
                let text = `[${this.currentSeason} 바둑 리그전 현황]\n\n`;
                text += `👥 참가 선수 (${currentData.players.length}명):\n`;
                currentData.players.forEach((p, i) => { text += `${i+1}. ${p.name}\n`; });
                text += `\n🔗 링크를 통해 실시간으로 결과를 확인하세요!`;
                
                navigator.clipboard.writeText(text).then(() => {
                    alert('카카오톡에 바로 붙여넣기 좋은 공유 텍스트가 복사되었습니다!');
                }).catch(() => {
                    alert('복사에 실패했습니다. 브라우저 권한을 확인해주세요.');
                });
            }
        }

        const app = new BadukLeagueApp();
        window.app = app;
    </script>
</body>
</html>
