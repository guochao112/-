<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>中国民族乐器分类挑战</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "Microsoft YaHei", "STKaiti", sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #8b1a1a 0%, #5c0f0f 100%);
            color: #f8e8c8;
            line-height: 1.6;
            min-height: 100vh;
            padding: 20px;
            background-image: url('https://www.transparenttextures.com/patterns/paper.png');
            position: relative;
        }
        
        body::before {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-image: url('https://www.transparenttextures.com/patterns/chinese-style.png');
            opacity: 0.1;
            pointer-events: none;
            z-index: -1;
        }
        
        header {
            text-align: center;
            margin-bottom: 30px;
            padding: 25px;
            background: rgba(92, 15, 15, 0.8);
            border-radius: 15px;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
            border: 2px solid #d4af37;
            position: relative;
        }
        
        header::before, header::after {
            content: "❖";
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            color: #d4af37;
            font-size: 1.5rem;
        }
        
        header::before {
            left: 20px;
        }
        
        header::after {
            right: 20px;
        }
        
        h1 {
            font-size: 3rem;
            margin-bottom: 10px;
            text-shadow: 3px 3px 5px rgba(0, 0, 0, 0.5);
            color: #f8e8c8;
            letter-spacing: 2px;
        }
        
        .subtitle {
            font-size: 1.3rem;
            opacity: 0.9;
            font-style: italic;
        }
        
        .game-info {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(92, 15, 15, 0.8);
            border-radius: 15px;
            padding: 15px 25px;
            margin-bottom: 30px;
            box-shadow: 0 6px 15px rgba(0, 0, 0, 0.2);
            border: 1px solid #d4af37;
        }
        
        .timer {
            font-size: 2.2rem;
            font-weight: bold;
            color: #f8e8c8;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
            background: rgba(139, 26, 26, 0.7);
            padding: 10px 20px;
            border-radius: 50px;
            border: 2px solid #d4af37;
        }
        
        .score {
            font-size: 1.8rem;
            color: #f8e8c8;
            background: rgba(139, 26, 26, 0.7);
            padding: 10px 20px;
            border-radius: 50px;
            border: 2px solid #d4af37;
        }
        
        .music-control {
            display: flex;
            align-items: center;
            background: rgba(139, 26, 26, 0.7);
            padding: 8px 15px;
            border-radius: 50px;
            border: 2px solid #d4af37;
        }
        
        .music-control i {
            font-size: 1.5rem;
            margin-right: 10px;
            color: #d4af37;
        }
        
        .volume-slider {
            width: 100px;
        }
        
        .game-container {
            display: flex;
            flex-wrap: wrap;
            gap: 30px;
            max-width: 1400px;
            margin: 0 auto;
        }
        
        .instrument-pool {
            flex: 1;
            min-width: 300px;
            background: rgba(139, 26, 26, 0.8);
            border-radius: 15px;
            padding: 20px;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
            border: 2px solid #d4af37;
        }
        
        .instrument-pool h2 {
            text-align: center;
            margin-bottom: 20px;
            color: #f8e8c8;
            border-bottom: 2px solid #d4af37;
            padding-bottom: 10px;
            font-size: 1.8rem;
        }
        
        .instruments-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
            gap: 15px;
        }
        
        .instrument {
            text-align: center;
            border-radius: 10px;
            padding: 10px;
            background: rgba(212, 175, 55, 0.2);
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
            cursor: grab;
            transition: transform 0.3s, box-shadow 0.3s;
            border: 1px solid #d4af37;
        }
        
        .instrument:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 15px rgba(0, 0, 0, 0.3);
            background: rgba(212, 175, 55, 0.3);
        }
        
        .instrument.dragging {
            opacity: 0.7;
            transform: scale(0.95);
        }
        
        .instrument-img {
            width: 100%;
            height: 120px;
            object-fit: cover;
            border-radius: 8px;
            margin-bottom: 8px;
            border: 2px solid #d4af37;
        }
        
        .instrument-name {
            font-weight: bold;
            color: #f8e8c8;
            font-size: 1.1rem;
        }
        
        .categories-container {
            flex: 1;
            min-width: 300px;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }
        
        .category {
            background: rgba(139, 26, 26, 0.8);
            border-radius: 15px;
            padding: 15px;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
            display: flex;
            flex-direction: column;
            transition: all 0.3s;
            border: 2px solid #d4af37;
        }
        
        .category-header {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 2px solid;
        }
        
        .category-icon {
            font-size: 2rem;
            margin-right: 10px;
        }
        
        .category-title {
            font-size: 1.6rem;
            font-weight: bold;
        }
        
        .category.drop-zone {
            min-height: 200px;
            border: 3px dashed #d4af37;
            background-color: rgba(212, 175, 55, 0.1);
        }
        
        .category.drop-zone.active {
            background-color: rgba(212, 175, 55, 0.2);
            border-color: #f8e8c8;
        }
        
        .category-items {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            flex-grow: 1;
        }
        
        .category-item {
            width: 80px;
            text-align: center;
        }
        
        .category-item img {
            width: 100%;
            height: 80px;
            object-fit: cover;
            border-radius: 8px;
            border: 2px solid #d4af37;
        }
        
        .category-item p {
            font-size: 0.8rem;
            margin-top: 5px;
            font-weight: bold;
            color: #f8e8c8;
        }
        
        .feedback {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            padding: 20px 40px;
            border-radius: 10px;
            font-size: 1.5rem;
            font-weight: bold;
            z-index: 100;
            opacity: 0;
            transition: opacity 0.3s;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
            border: 2px solid #d4af37;
        }
        
        .feedback.success {
            background-color: rgba(92, 15, 15, 0.95);
            color: #f8e8c8;
        }
        
        .feedback.error {
            background-color: rgba(139, 26, 26, 0.95);
            color: #f8e8c8;
        }
        
        .knowledge-card {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 80%;
            max-width: 600px;
            background: rgba(139, 26, 26, 0.95);
            border-radius: 15px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            z-index: 200;
            display: none;
            border: 3px solid #d4af37;
            color: #f8e8c8;
        }
        
        .knowledge-card h2 {
            text-align: center;
            margin-bottom: 20px;
            color: #d4af37;
            font-size: 2rem;
            border-bottom: 2px solid #d4af37;
            padding-bottom: 10px;
        }
        
        .knowledge-card p {
            margin-bottom: 15px;
            font-size: 1.2rem;
            line-height: 1.8;
        }
        
        .close-card {
            position: absolute;
            top: 15px;
            right: 20px;
            background: none;
            border: none;
            color: #d4af37;
            font-size: 1.5rem;
            cursor: pointer;
        }
        
        .completion-message {
            text-align: center;
            margin-top: 30px;
            padding: 30px;
            background: rgba(139, 26, 26, 0.9);
            border-radius: 15px;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
            display: none;
            border: 2px solid #d4af37;
        }
        
        .completion-message h2 {
            color: #d4af37;
            margin-bottom: 15px;
            font-size: 2.2rem;
        }
        
        .completion-message p {
            font-size: 1.3rem;
            margin-bottom: 20px;
        }
        
        .reset-btn {
            background: linear-gradient(to right, #8b1a1a, #5c0f0f);
            color: #f8e8c8;
            border: 2px solid #d4af37;
            padding: 12px 25px;
            border-radius: 30px;
            font-size: 1.2rem;
            cursor: pointer;
            margin-top: 20px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3);
            transition: transform 0.3s, box-shadow 0.3s;
        }
        
        .reset-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 15px rgba(0, 0, 0, 0.4);
            background: linear-gradient(to right, #5c0f0f, #8b1a1a);
        }
        
        .game-controls {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 30px;
        }
        
        .control-btn {
            background: linear-gradient(to right, #8b1a1a, #5c0f0f);
            color: #f8e8c8;
            border: 2px solid #d4af37;
            padding: 10px 20px;
            border-radius: 30px;
            font-size: 1.1rem;
            cursor: pointer;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3);
            transition: transform 0.3s, box-shadow 0.3s;
        }
        
        .control-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 15px rgba(0, 0, 0, 0.4);
            background: linear-gradient(to right, #5c0f0f, #8b1a1a);
        }
        
        @media (max-width: 768px) {
            .game-container {
                flex-direction: column;
            }
            
            .categories-container {
                grid-template-columns: 1fr;
            }
            
            h1 {
                font-size: 2.2rem;
            }
            
            .game-info {
                flex-direction: column;
                gap: 15px;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1>中国民族乐器分类挑战</h1>
        <p class="subtitle">传承中华音乐文化 · 挑战你的音乐知识</p>
    </header>
    
    <div class="game-info">
        <div class="timer" id="timer">90秒</div>
        <div class="score">正确分类: <span id="score">0</span> 个</div>
        <div class="music-control">
            <i class="fas fa-music"></i>
            <span>背景音乐:</span>
            <input type="range" min="0" max="100" value="50" class="volume-slider" id="volumeSlider">
        </div>
    </div>
    
    <div class="game-container">
        <div class="instrument-pool">
            <h2>请将乐器拖到正确分类</h2>
            <div class="instruments-container" id="instrumentPool">
                <!-- 乐器将通过JavaScript动态添加 -->
            </div>
        </div>
        
        <div class="categories-container">
            <div class="category" data-category="吹管">
                <div class="category-header" style="border-color: #d4af37; color: #f8e8c8;">
                    <div class="category-icon">🎵</div>
                    <h2 class="category-title">吹管乐器</h2>
                </div>
                <div class="category-items drop-zone" data-category="吹管">
                    <!-- 正确分类的乐器将出现在这里 -->
                </div>
            </div>
            
            <div class="category" data-category="拉弦">
                <div class="category-header" style="border-color: #d4af37; color: #f8e8c8;">
                    <div class="category-icon">🎻</div>
                    <h2 class="category-title">拉弦乐器</h2>
                </div>
                <div class="category-items drop-zone" data-category="拉弦">
                    <!-- 正确分类的乐器将出现在这里 -->
                </div>
            </div>
            
            <div class="category" data-category="弹拨">
                <div class="category-header" style="border-color: #d4af37; color: #f8e8c8;">
                    <div class="category-icon">🎸</div>
                    <h2 class="category-title">弹拨乐器</h2>
                </div>
                <div class="category-items drop-zone" data-category="弹拨">
                    <!-- 正确分类的乐器将出现在这里 -->
                </div>
            </div>
            
            <div class="category" data-category="打击">
                <div class="category-header" style="border-color: #d4af37; color: #f8e8c8;">
                    <div class="category-icon">🥁</div>
                    <h2 class="category-title">打击乐器</h2>
                </div>
                <div class="category-items drop-zone" data-category="打击">
                    <!-- 正确分类的乐器将出现在这里 -->
                </div>
            </div>
        </div>
    </div>
    
    <div class="game-controls">
        <button class="control-btn" id="startBtn">开始挑战</button>
        <button class="control-btn" id="resetBtn">重新开始</button>
    </div>
    
    <div class="completion-message" id="completionMessage">
        <h2>时间到！挑战结束</h2>
        <p>你在90秒内正确分类了 <span id="finalScore">0</span> 个乐器！</p>
        <button class="reset-btn" id="restartBtn">再试一次</button>
    </div>
    
    <div class="feedback" id="feedback"></div>

    <div class="knowledge-card" id="knowledgeCard">
        <button class="close-card" id="closeCard">&times;</button>
        <h2 id="cardTitle">乐器类别知识</h2>
        <div id="cardContent">
            <!-- 知识内容将通过JavaScript动态添加 -->
        </div>
    </div>

    <audio id="backgroundMusic" loop>
        <!-- 这里使用《春江花月夜》的音乐片段 -->
        <source src="https://www.bensound.com/bensound-music/bensound-anewbeginning.mp3" type="audio/mpeg">
        您的浏览器不支持音频元素。
    </audio>

    <script>
        // 乐器数据
        const instruments = [
            { name: "笛子", category: "吹管", image: "https://upload.wikimedia.org/wikipedia/commons/thumb/5/5e/Dizi.jpg/800px-Dizi.jpg" },
            { name: "唢呐", category: "吹管", image: "https://upload.wikimedia.org/wikipedia/commons/thumb/2/2a/Suona.jpg/800px-Suona.jpg" },
            { name: "笙", category: "吹管", image: "https://upload.wikimedia.org/wikipedia/commons/thumb/8/8c/Sheng.jpg/800px-Sheng.jpg" },
            { name: "箫", category: "吹管", image: "https://upload.wikimedia.org/wikipedia/commons/thumb/1/1b/Xiao_flute.jpg/800px-Xiao_flute.jpg" },
            { name: "二胡", category: "拉弦", image: "https://upload.wikimedia.org/wikipedia/commons/thumb/7/7d/Erhu1.jpg/800px-Erhu1.jpg" },
            { name: "高胡", category: "拉弦", image: "https://upload.wikimedia.org/wikipedia/commons/thumb/4/43/Gaohu1.jpg/800px-Gaohu1.jpg" },
            { name: "中胡", category: "拉弦", image: "https://upload.wikimedia.org/wikipedia/commons/thumb/7/7e/Zhonghu.jpg/800px-Zhonghu.jpg" },
            { name: "板胡", category: "拉弦", image: "https://upload.wikimedia.org/wikipedia/commons/thumb/6/6e/Banhu1.jpg/800px-Banhu1.jpg" },
            { name: "古筝", category: "弹拨", image: "https://upload.wikimedia.org/wikipedia/commons/thumb/5/5a/Guzheng2.jpg/800px-Guzheng2.jpg" },
            { name: "琵琶", category: "弹拨", image: "https://upload.wikimedia.org/wikipedia/commons/thumb/6/6c/Pipa.jpg/800px-Pipa.jpg" },
            { name: "扬琴", category: "弹拨", image: "https://upload.wikimedia.org/wikipedia/commons/thumb/3/33/Yangqin.jpg/800px-Yangqin.jpg" },
            { name: "阮", category: "弹拨", image: "https://upload.wikimedia.org/wikipedia/commons/thumb/3/3d/Ruan.jpg/800px-Ruan.jpg" },
            { name: "堂鼓", category: "打击", image: "https://upload.wikimedia.org/wikipedia/commons/thumb/1/1c/Tanggu.jpg/800px-Tanggu.jpg" },
            { name: "编钟", category: "打击", image: "https://upload.wikimedia.org/wikipedia/commons/thumb/4/47/Bianzhong2.jpg/800px-Bianzhong2.jpg" },
            { name: "钹", category: "打击", image: "https://upload.wikimedia.org/wikipedia/commons/thumb/8/8e/Chinese_cymbals.jpg/800px-Chinese_cymbals.jpg" },
            { name: "编磬", category: "打击", image: "https://upload.wikimedia.org/wikipedia/commons/thumb/4/4e/Bianqing.jpg/800px-Bianqing.jpg" }
        ];

        // 乐器类别知识
        const categoryKnowledge = {
            "吹管": {
                title: "吹管乐器",
                content: "<p>吹管乐器是中国民族乐器中通过气流振动发声的一类乐器，历史悠久，种类繁多。</p><p><strong>音色特点：</strong>吹管乐器音色明亮、悠扬，能够表现宽广的音乐情绪，从欢快活泼到深沉哀婉。</p><p><strong>在乐队中的作用：</strong>吹管乐器在民族乐队中常担任旋律声部，能够演奏主旋律或华彩乐段，是乐队中重要的色彩性乐器。</p><p><strong>代表作品：</strong>《百鸟朝凤》(唢呐)、《姑苏行》(笛子)、《凤凰展翅》(笙)等。</p>"
            },
            "拉弦": {
                title: "拉弦乐器",
                content: "<p>拉弦乐器是通过弓毛与琴弦摩擦产生振动而发声的乐器，在中国民族乐器中占有重要地位。</p><p><strong>音色特点：</strong>拉弦乐器音色柔美、富有歌唱性，尤其擅长表现细腻、深情的音乐情感。</p><p><strong>在乐队中的作用：</strong>拉弦乐器是民族乐队中的基础声部，常担任主旋律演奏，能够营造丰富的和声效果。</p><p><strong>代表作品：</strong>《二泉映月》(二胡)、《赛马》(二胡)、《江河水》(二胡)等。</p>"
            },
            "弹拨": {
                title: "弹拨乐器",
                content: "<p>弹拨乐器是通过手指或拨片弹拨琴弦发声的乐器，在中国有着悠久的历史。</p><p><strong>音色特点：</strong>弹拨乐器音色清脆明亮，颗粒感强，既有铿锵有力的表现力，也有细腻婉转的韵味。</p><p><strong>在乐队中的作用：</strong>弹拨乐器在乐队中既可以演奏旋律，也可以担任和声与节奏部分，是乐队中色彩丰富、表现力强的声部。</p><p><strong>代表作品：</strong>《十面埋伏》(琵琶)、《渔舟唱晚》(古筝)、《彝族舞曲》(琵琶)等。</p>"
            },
            "打击": {
                title: "打击乐器",
                content: "<p>打击乐器是通过敲击乐器本体使其振动发声的乐器，在中国传统音乐中具有重要地位。</p><p><strong>音色特点：</strong>打击乐器音色丰富多样，既有固定音高的旋律性打击乐，也有无固定音高的节奏性打击乐。</p><p><strong>在乐队中的作用：</strong>打击乐器主要控制音乐的节奏和气氛，能够增强音乐的节奏感和戏剧性，是乐队中不可或缺的节奏基础。</p><p><strong>代表作品：</strong>《龙腾虎跃》(鼓乐)、《丰收锣鼓》(打击乐合奏)等。</p>"
            }
        };

        // 游戏状态
        let score = 0;
        let timeLeft = 90;
        let timerInterval;
        let isGameActive = false;
        let currentInstruments = [];
        let consecutiveCorrect = {
            "吹管": 0,
            "拉弦": 0,
            "弹拨": 0,
            "打击": 0
        };
        
        // DOM元素
        const instrumentPool = document.getElementById('instrumentPool');
        const timerElement = document.getElementById('timer');
        const scoreElement = document.getElementById('score');
        const finalScoreElement = document.getElementById('finalScore');
        const completionMessage = document.getElementById('completionMessage');
        const feedback = document.getElementById('feedback');
        const knowledgeCard = document.getElementById('knowledgeCard');
        const cardTitle = document.getElementById('cardTitle');
        const cardContent = document.getElementById('cardContent');
        const closeCard = document.getElementById('closeCard');
        const startBtn = document.getElementById('startBtn');
        const resetBtn = document.getElementById('resetBtn');
        const restartBtn = document.getElementById('restartBtn');
        const backgroundMusic = document.getElementById('backgroundMusic');
        const volumeSlider = document.getElementById('volumeSlider');
        
        // 初始化游戏
        function initGame() {
            score = 0;
            timeLeft = 90;
            isGameActive = false;
            currentInstruments = [...instruments];
            consecutiveCorrect = {
                "吹管": 0,
                "拉弦": 0,
                "弹拨": 0,
                "打击": 0
            };
            
            updateScore();
            updateTimer();
            renderInstruments();
            
            // 清空分类区域
            document.querySelectorAll('.category-items').forEach(container => {
                container.innerHTML = '';
            });
            
            // 隐藏完成消息
            completionMessage.style.display = 'none';
            knowledgeCard.style.display = 'none';
            
            // 停止计时器
            clearInterval(timerInterval);
        }
        
        // 开始游戏
        function startGame() {
            if (isGameActive) return;
            
            isGameActive = true;
            startBtn.disabled = true;
            
            // 播放背景音乐
            backgroundMusic.volume = volumeSlider.value / 100;
            backgroundMusic.play().catch(e => {
                console.log("自动播放被阻止，请手动播放音乐");
            });
            
            // 开始计时
            timerInterval = setInterval(() => {
                timeLeft--;
                updateTimer();
                
                if (timeLeft <= 0) {
                    endGame();
                }
            }, 1000);
        }
        
        // 结束游戏
        function endGame() {
            isGameActive = false;
            clearInterval(timerInterval);
            finalScoreElement.textContent = score;
            completionMessage.style.display = 'block';
            startBtn.disabled = false;
        }
        
        // 更新计时器显示
        function updateTimer() {
            timerElement.textContent = `${timeLeft}秒`;
            
            // 时间不足时改变颜色
            if (timeLeft <= 10) {
                timerElement.style.color = '#ff6b6b';
                timerElement.style.animation = 'pulse 1s infinite';
            } else {
                timerElement.style.color = '#f8e8c8';
                timerElement.style.animation = 'none';
            }
        }
        
        // 更新分数显示
        function updateScore() {
            scoreElement.textContent = score;
        }
        
        // 渲染乐器到左侧区域
        function renderInstruments() {
            instrumentPool.innerHTML = '';
            
            // 随机排序乐器
            const shuffledInstruments = [...currentInstruments].sort(() => Math.random() - 0.5);
            
            shuffledInstruments.forEach(instrument => {
                const instrumentElement = document.createElement('div');
                instrumentElement.className = 'instrument';
                instrumentElement.draggable = true;
                instrumentElement.dataset.name = instrument.name;
                instrumentElement.dataset.category = instrument.category;
                
                instrumentElement.innerHTML = `
                    <img src="${instrument.image}" alt="${instrument.name}" class="instrument-img">
                    <p class="instrument-name">${instrument.name}</p>
                `;
                
                // 添加拖拽事件
                instrumentElement.addEventListener('dragstart', handleDragStart);
                
                instrumentPool.appendChild(instrumentElement);
            });
        }
        
        // 处理拖拽开始
        function handleDragStart(e) {
            if (!isGameActive) {
                e.preventDefault();
                return;
            }
            
            e.dataTransfer.setData('text/plain', e.target.dataset.name);
            e.target.classList.add('dragging');
            
            // 设置拖拽图片
            const dragImage = e.target.cloneNode(true);
            dragImage.style.width = '100px';
            dragImage.style.height = 'auto';
            document.body.appendChild(dragImage);
            e.dataTransfer.setDragImage(dragImage, 50, 50);
            
            setTimeout(() => {
                document.body.removeChild(dragImage);
            }, 0);
        }
        
        // 设置拖放区域
        document.querySelectorAll('.drop-zone').forEach(zone => {
            zone.addEventListener('dragover', e => {
                if (!isGameActive) {
                    e.preventDefault();
                    return;
                }
                
                e.preventDefault();
                zone.classList.add('active');
            });
            
            zone.addEventListener('dragleave', () => {
                zone.classList.remove('active');
            });
            
            zone.addEventListener('drop', e => {
                if (!isGameActive) {
                    e.preventDefault();
                    return;
                }
                
                e.preventDefault();
                zone.classList.remove('active');
                
                const instrumentName = e.dataTransfer.getData('text/plain');
                const instrument = instruments.find(inst => inst.name === instrumentName);
                
                if (instrument) {
                    const targetCategory = zone.dataset.category;
                    
                    if (instrument.category === targetCategory) {
                        // 正确分类
                        handleCorrectClassification(instrument, zone);
                    } else {
                        // 错误分类
                        handleIncorrectClassification(instrument);
                    }
                }
            });
        });
        
        // 处理正确分类
        function handleCorrectClassification(instrument, zone) {
            // 从当前乐器列表中移除
            currentInstruments = currentInstruments.filter(inst => inst.name !== instrument.name);
            
            // 添加到分类区域
            const instrumentElement = document.createElement('div');
            instrumentElement.className = 'category-item';
            instrumentElement.innerHTML = `
                <img src="${instrument.image}" alt="${instrument.name}">
                <p>${instrument.name}</p>
            `;
            zone.appendChild(instrumentElement);
            
            // 更新分数
            score++;
            updateScore();
            
            // 更新连续正确计数
            consecutiveCorrect[instrument.category]++;
            
            // 检查是否触发知识卡片
            if (consecutiveCorrect[instrument.category] === 3) {
                showKnowledgeCard(instrument.category);
                consecutiveCorrect[instrument.category] = 0; // 重置计数
            }
            
            // 显示成功反馈
            showFeedback('分类成功！', 'success');
            
            // 播放音效
            playInstrumentSound(instrument.name);
            
            // 如果所有乐器都分类完成
            if (currentInstruments.length === 0) {
                // 重新填充乐器池
                currentInstruments = [...instruments];
                renderInstruments();
            }
        }
        
        // 处理错误分类
        function handleIncorrectClassification(instrument) {
            // 显示错误反馈
            showFeedback('再想想，这个分类不对哦', 'error');
            
            // 重置该乐器的连续正确计数
            consecutiveCorrect[instrument.category] = 0;
            
            // 重新渲染乐器（让被拖拽的乐器回到原处）
            renderInstruments();
        }
        
        // 显示知识卡片
        function showKnowledgeCard(category) {
            const knowledge = categoryKnowledge[category];
            if (knowledge) {
                cardTitle.textContent = knowledge.title;
                cardContent.innerHTML = knowledge.content;
                knowledgeCard.style.display = 'block';
            }
        }
        
        // 显示反馈消息
        function showFeedback(message, type) {
            feedback.textContent = message;
            feedback.className = `feedback ${type}`;
            feedback.style.opacity = '1';
            
            setTimeout(() => {
                feedback.style.opacity = '0';
            }, 1500);
        }
        
        // 播放乐器音效
        function playInstrumentSound(instrumentName) {
            // 实际应用中，这里应该加载并播放对应乐器的音频文件
            console.log(`播放 ${instrumentName} 的音效`);
            
            // 示例：使用Web Audio API播放一个简单音效
            try {
                const audioContext = new (window.AudioContext || window.webkitAudioContext)();
                const oscillator = audioContext.createOscillator();
                const gainNode = audioContext.createGain();
                
                oscillator.connect(gainNode);
                gainNode.connect(audioContext.destination);
                
                // 根据乐器类型设置不同音高
                let frequency = 440; // A4
                if (instrumentName.includes('笛') || instrumentName.includes('唢')) {
                    frequency = 880; // 高音
                } else if (instrumentName.includes('胡')) {
                    frequency = 220; // 低音
                } else if (instrumentName.includes('古筝') || instrumentName.includes('琵琶')) {
                    frequency = 523.25; // C5
                } else if (instrumentName.includes('鼓') || instrumentName.includes('钟')) {
                    // 打击乐使用噪声
                    const bufferSize = audioContext.sampleRate;
                    const buffer = audioContext.createBuffer(1, bufferSize, audioContext.sampleRate);
                    const output = buffer.getChannelData(0);
                    
                    for (let i = 0; i < bufferSize; i++) {
                        output[i] = Math.random() * 2 - 1;
                    }
                    
                    const noise = audioContext.createBufferSource();
                    noise.buffer = buffer;
                    
                    const filter = audioContext.createBiquadFilter();
                    filter.type = 'bandpass';
                    filter.frequency.value = 800;
                    
                    noise.connect(filter);
                    filter.connect(gainNode);
                    
                    gainNode.gain.setValueAtTime(0.1, audioContext.currentTime);
                    gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.5);
                    
                    noise.start(audioContext.currentTime);
                    noise.stop(audioContext.currentTime + 0.5);
                    return;
                }
                
                oscillator.frequency.value = frequency;
                oscillator.type = 'sine';
                
                gainNode.gain.setValueAtTime(0.3, audioContext.currentTime);
                gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 1);
                
                oscillator.start(audioContext.currentTime);
                oscillator.stop(audioContext.currentTime + 1);
            } catch (e) {
                console.log('音频播放不支持');
            }
        }
        
        // 事件监听
        startBtn.addEventListener('click', startGame);
        resetBtn.addEventListener('click', initGame);
        restartBtn.addEventListener('click', initGame);
        closeCard.addEventListener('click', () => {
            knowledgeCard.style.display = 'none';
        });
        
        // 音量控制
        volumeSlider.addEventListener('input', () => {
            backgroundMusic.volume = volumeSlider.value / 100;
        });
        
        // 初始化游戏
        initGame();
    </script>
</body>
</html>
