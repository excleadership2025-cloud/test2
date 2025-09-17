# test2
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DISC 행동유형 진단</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Noto Sans KR', sans-serif;
        }
        /* 간단한 페이드인/아웃 효과 */
        .fade-in {
            animation: fadeIn 0.5s ease-in-out;
        }
        .fade-out {
            animation: fadeOut 0.5s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @keyframes fadeOut {
            from { opacity: 1; transform: translateY(0); }
            to { opacity: 0; transform: translateY(-10px); }
        }
    </style>
</head>
<body class="bg-gray-100 flex items-center justify-center min-h-screen">

    <div class="w-full max-w-2xl mx-auto">
        <!-- 시작 화면 -->
        <div id="start-screen" class="bg-white p-8 rounded-xl shadow-lg text-center fade-in">
            <h1 class="text-3xl font-bold text-gray-800 mb-4">DISC 행동유형 진단</h1>
            <p class="text-gray-600 mb-8">
                간단한 질문을 통해 자신의 행동 유형과 평가 성향을 알아보세요.<br>
                각 문항을 읽고 자신에게 가장 가깝다고 생각되는 것을 선택해 주세요.
            </p>
            <button id="start-btn" class="w-full bg-indigo-600 text-white font-bold py-3 px-6 rounded-lg hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-offset-2 transition-all duration-300 transform hover:scale-105">
                진단 시작하기
            </button>
        </div>

        <!-- 진단 질문 화면 -->
        <div id="quiz-screen" class="hidden bg-white p-8 rounded-xl shadow-lg fade-in">
            <div class="mb-6">
                <div class="flex justify-between items-center mb-2">
                    <span class="text-sm font-medium text-indigo-700">진행도</span>
                    <span id="progress-text" class="text-sm font-medium text-gray-500"></span>
                </div>
                <div class="w-full bg-gray-200 rounded-full h-2.5">
                    <div id="progress-bar" class="bg-indigo-600 h-2.5 rounded-full transition-all duration-500"></div>
                </div>
            </div>
            <h2 id="question-text" class="text-2xl font-bold text-gray-800 mb-6 text-center"></h2>
            <div id="answers-container" class="space-y-4">
                <!-- 답변 버튼들이 동적으로 추가될 영역 -->
            </div>
        </div>

        <!-- 결과 화면 -->
        <div id="result-screen" class="hidden bg-white p-8 rounded-xl shadow-lg fade-in">
            <div class="text-center">
                <p class="text-gray-600 mb-2">당신의 유형은...</p>
                <h1 id="result-type" class="text-4xl font-bold text-indigo-600 mb-4"></h1>
                <p id="result-description" class="text-gray-700 mb-8 max-w-lg mx-auto"></p>
            </div>
            
            <div class="bg-gray-50 p-6 rounded-lg">
                <h2 class="text-xl font-bold text-gray-800 mb-4 text-center">나의 평가 성향</h2>
                <div class="grid md:grid-cols-2 gap-6">
                    <div>
                        <h3 class="text-lg font-semibold text-green-600 mb-2">👍 강점</h3>
                        <p id="result-strength" class="text-gray-600 text-sm leading-relaxed"></p>
                    </div>
                    <div>
                        <h3 class="text-lg font-semibold text-amber-600 mb-2">💡 보완점</h3>
                        <p id="result-weakness" class="text-gray-600 text-sm leading-relaxed"></p>
                    </div>
                </div>
            </div>

            <button id="restart-btn" class="w-full mt-8 bg-indigo-600 text-white font-bold py-3 px-6 rounded-lg hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-offset-2 transition-all duration-300 transform hover:scale-105">
                다시 진단하기
            </button>
        </div>
    </div>

    <script>
        // DOM 요소 가져오기
        const startScreen = document.getElementById('start-screen');
        const quizScreen = document.getElementById('quiz-screen');
        const resultScreen = document.getElementById('result-screen');
        const startBtn = document.getElementById('start-btn');
        const restartBtn = document.getElementById('restart-btn');

        const questionText = document.getElementById('question-text');
        const answersContainer = document.getElementById('answers-container');
        const progressBar = document.getElementById('progress-bar');
        const progressText = document.getElementById('progress-text');

        const resultType = document.getElementById('result-type');
        const resultDescription = document.getElementById('result-description');
        const resultStrength = document.getElementById('result-strength');
        const resultWeakness = document.getElementById('result-weakness');

        // 진단 질문 데이터
        const questions = [
            {
                question: "팀 프로젝트에서 당신은 주로 어떤 역할을 맡나요?",
                answers: [
                    { text: "목표를 설정하고 팀을 이끌어 나간다.", type: "D" },
                    { text: "팀원들과 활발하게 소통하며 분위기를 주도한다.", type: "I" },
                    { text: "팀원들의 의견을 조율하고 협력적인 분위기를 만든다.", type: "S" },
                    { text: "자료를 분석하고 계획을 세워 완성도를 높인다.", type: "C" }
                ]
            },
            {
                question: "새로운 사람들을 만나는 자리에서 당신은 어떻게 행동하나요?",
                answers: [
                    { text: "먼저 다가가 말을 걸고 대화를 주도한다.", type: "I" },
                    { text: "신중하게 사람들을 관찰하며 천천히 다가간다.", type: "C" },
                    { text: "편안한 분위기에서 소수의 사람들과 깊은 대화를 나눈다.", type: "S" },
                    { text: "명확한 목적이 있을 때 적극적으로 자신을 어필한다.", type: "D" }
                ]
            },
            {
                question: "업무를 처리할 때 가장 중요하게 생각하는 것은 무엇인가요?",
                answers: [
                    { text: "신속하고 효율적인 결과 도출", type: "D" },
                    { text: "긍정적이고 즐거운 업무 분위기", type: "I" },
                    { text: "안정적이고 예측 가능한 업무 환경", type: "S" },
                    { text: "정확하고 논리적인 데이터에 기반한 처리", type: "C" }
                ]
            },
            {
                question: "예상치 못한 문제가 발생했을 때, 당신의 첫 반응은?",
                answers: [
                    { text: "즉시 문제 해결을 위한 행동에 나선다.", type: "D" },
                    { text: "주변 사람들과 상황을 공유하고 함께 해결책을 찾는다.", type: "I" },
                    { text: "침착하게 상황을 받아들이고, 주변의 변화를 살핀다.", type: "S" },
                    { text: "문제의 원인을 분석하고 체계적인 해결 방안을 모색한다.", type: "C" }
                ]
            },
            {
                question: "다른 사람에게 피드백을 줄 때, 어떤 점을 강조하나요?",
                answers: [
                    { text: "결과와 성과 중심의 객관적인 사실", type: "D" },
                    { text: "긍정적인 부분과 성장 가능성에 대한 격려", type: "I" },
                    { text: "상대방의 감정을 고려한 부드럽고 우회적인 표현", type: "S" },
                    { text: "구체적인 데이터와 논리적 근거에 기반한 정확한 분석", type: "C" }
                ]
            },
            {
                question: "당신은 어떤 업무 환경을 가장 선호하나요?",
                answers: [
                    { text: "경쟁을 통해 성과를 낼 수 있는 도전적인 환경", type: "D" },
                    { text: "자유롭게 아이디어를 공유하고 소통하는 사교적인 환경", type: "I" },
                    { text: "안정적이고 예측 가능하며, 팀워크를 중시하는 조화로운 환경", type: "S" },
                    { text: "체계적이고 질서 있으며, 전문성을 발휘할 수 있는 환경", type: "C" }
                ]
            },
            {
                question: "의사 결정을 해야 할 때, 당신의 스타일은?",
                answers: [
                    { text: "직관과 경험에 따라 빠르고 단호하게 결정한다.", type: "D" },
                    { text: "주변 사람들의 의견이나 반응을 중요하게 고려한다.", type: "I" },
                    { text: "모두의 의견을 듣고 합의점을 찾을 때까지 신중하게 기다린다.", type: "S" },
                    { text: "충분한 정보와 데이터를 분석한 후 논리적으로 결정한다.", type: "C" }
                ]
            },
            {
                question: "스트레스를 받거나 압박감을 느낄 때, 어떻게 반응하나요?",
                answers: [
                    { text: "더욱 단호해지고 목표에 집중하여 상황을 통제하려 한다.", type: "D" },
                    { text: "말이 많아지거나 감정 표현이 활발해지며, 사람들과 이야기하려 한다.", type: "I" },
                    { text: "변화를 최소화하고 안정을 찾으려 하며, 혼자만의 시간을 가지려 한다.", type: "S" },
                    { text: "평소보다 더 비판적이 되거나 사소한 것에 대해 걱정이 많아진다.", type: "C" }
                ]
            },
            {
                question: "당신에게 가장 큰 동기부여가 되는 것은 무엇인가요?",
                answers: [
                    { text: "새로운 목표를 달성하고 결과를 성취하는 것", type: "D" },
                    { text: "다른 사람들로부터 인정과 칭찬을 받는 것", type: "I" },
                    { text: "팀에 기여하고 안정적인 관계를 유지하는 것", type: "S" },
                    { text: "지식을 쌓고 전문성을 통해 완벽하게 일을 처리하는 것", type: "C" }
                ]
            },
            {
                question: "다른 사람과 갈등이 생겼을 때, 당신은 어떻게 대처하나요?",
                answers: [
                    { text: "문제를 정면으로 마주하고 직접적으로 해결하려고 한다.", type: "D" },
                    { text: "분위기를 바꾸거나 유머를 사용해 갈등을 완화하려고 한다.", type: "I" },
                    { text: "직접적인 대립을 피하고 중재자 역할을 하거나 상황이 나아지길 기다린다.", type: "S" },
                    { text: "감정보단 사실에 근거하여 잘잘못을 논리적으로 따지려고 한다.", type: "C" }
                ]
            },
            {
                question: "당신의 대화 스타일은 어디에 가장 가깝나요?",
                answers: [
                    { text: "핵심만 간결하게 말하는 직접적인 스타일", type: "D" },
                    { text: "이야기를 주도하며 열정적이고 표현이 풍부한 스타일", type: "I" },
                    { text: "주로 상대방의 이야기를 들어주는 수용적인 스타일", type: "S" },
                    { text: "질문을 통해 정보를 얻고 사실에 기반해 말하는 논리적인 스타일", type: "C" }
                ]
            },
            {
                question: "당신이 일을 할 때의 일반적인 속도는 어떤가요?",
                answers: [
                    { text: "빠르고 결단력 있게 처리한다.", type: "D" },
                    { text: "활기차고 열정적으로, 때로는 즉흥적으로 처리한다.", type: "I" },
                    { text: "꾸준하고 안정적인 속도를 유지하며 처리한다.", type: "S" },
                    { text: "꼼꼼하고 신중하게, 정확성을 기하며 처리한다.", type: "C" }
                ]
            }
        ];

        // 유형별 설명 데이터
        const typeInfos = {
            D: {
                title: "D (주도형)",
                description: "목표 지향적이고 도전적이며, 강한 추진력을 가지고 있습니다. 결과를 중요하게 생각하고, 신속한 결정과 행동을 선호합니다.",
                strength: "명확한 기준을 가지고 신속하게 평가하며, 결과와 성과를 중요하게 생각합니다. 문제의 핵심을 파악하고 직접적인 피드백을 제공하는 데 능숙합니다.",
                weakness: "과정보다는 결과를 중시하여 팀원의 노력을 간과할 수 있습니다. 직설적인 피드백이 상대방에게 상처를 줄 수 있으므로, 표현 방식에 대한 고민이 필요합니다."
            },
            I: {
                title: "I (사교형)",
                description: "사교적이고 낙천적이며, 사람들과의 관계를 통해 에너지를 얻습니다. 긍정적인 분위기를 만들고, 열정적으로 다른 사람들을 설득하고 동기를 부여합니다.",
                strength: "긍정적인 분위기 속에서 칭찬과 격려를 통해 상대방의 성장을 돕습니다. 팀의 사기를 높이고 동기를 부여하는 데 탁월한 능력을 보입니다.",
                weakness: "객관적인 평가보다는 개인적인 감정이나 관계에 치우칠 수 있습니다. 구체적인 데이터나 논리적 근거가 부족한 평가를 할 수 있으므로, 객관성을 높이려는 노력이 필요합니다."
            },
            S: {
                title: "S (안정형)",
                description: "신중하고 인내심이 강하며, 안정적이고 예측 가능한 환경을 선호합니다. 다른 사람들을 꾸준히 지원하고 협력적인 관계를 중요하게 생각합니다.",
                strength: "상대방의 감정을 깊이 배려하며, 조심스럽고 부드럽게 피드백합니다. 팀의 화합을 중요하게 생각하며, 갈등을 최소화하는 방식으로 의견을 전달합니다.",
                weakness: "명확한 피드백을 주저하여 상대방이 문제점을 정확하게 인지하지 못할 수 있습니다. 갈등을 피하려는 성향 때문에 필요한 비판을 하지 못하는 경우가 있습니다."
            },
            C: {
                title: "C (신중형)",
                description: "논리적이고 분석적이며, 정확성과 완벽을 추구합니다. 데이터를 기반으로 신중하게 의사결정을 하고, 체계적인 절차와 규칙을 중요하게 여깁니다.",
                strength: "구체적인 데이터와 논리적 근거를 바탕으로 정확하고 상세하게 평가합니다. 원칙과 기준에 따라 공정하게 평가하려는 경향이 강합니다.",
                weakness: "지나치게 세부적인 사항에 집중하여 전체적인 맥락을 놓칠 수 있습니다. 감정적인 부분에 대한 고려가 부족하여 차갑고 비판적으로 보일 수 있습니다."
            }
        };

        let currentQuestionIndex = 0;
        let scores = { D: 0, I: 0, S: 0, C: 0 };

        // 진단 시작
        startBtn.addEventListener('click', startQuiz);
        // 다시 시작
        restartBtn.addEventListener('click', restartQuiz);
        
        function startQuiz() {
            currentQuestionIndex = 0;
            scores = { D: 0, I: 0, S: 0, C: 0 };
            switchScreen(startScreen, quizScreen);
            showQuestion();
        }

        function restartQuiz() {
            switchScreen(resultScreen, startScreen);
        }

        // 화면 전환 함수
        function switchScreen(from, to) {
            from.classList.add('fade-out');
            setTimeout(() => {
                from.classList.add('hidden');
                from.classList.remove('fade-out');
                to.classList.remove('hidden');
                to.classList.add('fade-in');
            }, 300);
        }

        // 질문 보여주기
        function showQuestion() {
            const currentQuestion = questions[currentQuestionIndex];
            questionText.textContent = currentQuestion.question;
            answersContainer.innerHTML = '';

            currentQuestion.answers.forEach(answer => {
                const button = document.createElement('button');
                button.textContent = answer.text;
                button.className = "w-full bg-white border border-gray-300 text-gray-700 font-medium py-3 px-4 rounded-lg hover:bg-gray-100 focus:outline-none focus:ring-2 focus:ring-indigo-500 transition-colors duration-200 text-left";
                button.onclick = () => selectAnswer(answer.type);
                answersContainer.appendChild(button);
            });

            // 진행도 업데이트
            const progress = ((currentQuestionIndex + 1) / questions.length) * 100;
            progressBar.style.width = `${progress}%`;
            progressText.textContent = `${currentQuestionIndex + 1} / ${questions.length}`;
        }
        
        // 답변 선택
        function selectAnswer(type) {
            scores[type]++;
            currentQuestionIndex++;

            if (currentQuestionIndex < questions.length) {
                showQuestion();
            } else {
                showResult();
            }
        }
        
        // 결과 보여주기
        function showResult() {
            // 가장 높은 점수를 받은 유형 찾기
            const finalType = Object.keys(scores).reduce((a, b) => scores[a] > scores[b] ? a : b);
            const info = typeInfos[finalType];

            resultType.textContent = info.title;
            resultDescription.textContent = info.description;
            resultStrength.innerHTML = info.strength.replace(/\n/g, '<br>');
            resultWeakness.innerHTML = info.weakness.replace(/\n/g, '<br>');

            switchScreen(quizScreen, resultScreen);
        }

    </script>
</body>
</html>

