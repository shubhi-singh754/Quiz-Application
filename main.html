<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Quiz Master - Quiz Application</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #17143d, #48318c, #17143d);
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
    color: white;
}

.container {
    width: 100%;
    max-width: 600px;
    background: rgba(255,255,255,0.10);
    border: 1px solid rgba(255,255,255,0.2);
    border-radius: 22px;
    padding: 30px;
    box-shadow: 0 15px 40px rgba(0,0,0,0.3);
    backdrop-filter: blur(15px);
}

.header {
    text-align: center;
    margin-bottom: 25px;
}

.header h1 {
    color: #e0c3ff;
    font-size: 30px;
}

.header p {
    color: #d1c7ec;
    margin-top: 8px;
}

#startScreen {
    text-align: center;
    padding: 25px 5px;
}

.quiz-icon {
    font-size: 65px;
    margin-bottom: 15px;
}

#startScreen h2 {
    margin-bottom: 12px;
    font-size: 25px;
}

#startScreen p {
    color: #d1c7ec;
    line-height: 1.6;
    margin-bottom: 25px;
}

button {
    border: none;
    cursor: pointer;
    border-radius: 10px;
    padding: 13px 20px;
    font-size: 15px;
    font-weight: bold;
    transition: 0.3s;
}

.start-btn, .next-btn, .restart-btn {
    background: linear-gradient(135deg, #a78bfa, #7c3aed);
    color: white;
}

button:hover {
    transform: translateY(-2px);
    filter: brightness(1.1);
}

#quizScreen {
    display: none;
}

.quiz-info {
    display: flex;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 15px;
    font-size: 14px;
}

.timer {
    color: #fcd34d;
    font-weight: bold;
}

.progress-bg {
    height: 9px;
    background: rgba(255,255,255,0.2);
    border-radius: 10px;
    overflow: hidden;
    margin-bottom: 25px;
}

.progress {
    height: 100%;
    width: 0%;
    background: #c4b5fd;
    transition: width 0.3s;
}

#question {
    font-size: 21px;
    line-height: 1.5;
    margin-bottom: 22px;
}

.options {
    display: grid;
    gap: 12px;
}

.option {
    background: rgba(255,255,255,0.10);
    color: white;
    text-align: left;
    border: 1px solid rgba(255,255,255,0.2);
    width: 100%;
}

.option:hover:not(:disabled) {
    background: rgba(167,139,250,0.3);
}

.option:disabled {
    cursor: default;
    opacity: 1;
}

.correct {
    background: #15803d !important;
    border-color: #4ade80;
}

.wrong {
    background: #b91c1c !important;
    border-color: #f87171;
}

#feedback {
    margin-top: 18px;
    font-weight: bold;
    min-height: 25px;
}

.next-area {
    text-align: right;
    margin-top: 20px;
}

#nextBtn {
    display: none;
}

#resultScreen {
    display: none;
    text-align: center;
    padding: 20px 5px;
}

.result-icon {
    font-size: 65px;
    margin-bottom: 15px;
}

#resultScreen h2 {
    color: #e0c3ff;
    margin-bottom: 15px;
}

.score {
    font-size: 55px;
    font-weight: bold;
    color: #fcd34d;
    margin: 20px 0;
}

#resultMessage {
    color: #ddd6fe;
    margin-bottom: 25px;
    line-height: 1.6;
}

.footer {
    text-align: center;
    font-size: 12px;
    color: #c4b5fd;
    margin-top: 25px;
    letter-spacing: 2px;
}

@media(max-width: 450px) {
    .container {
        padding: 20px;
    }

    #question {
        font-size: 18px;
    }
}
</style>
</head>

<body>

<div class="container">

    <div class="header">
        <h1>🎯 Quiz Master</h1>
        <p>Test Your Knowledge!</p>
    </div>

    <!-- START SCREEN -->

    <div id="startScreen">

        <div class="quiz-icon">🧠</div>

        <h2>Welcome to Quiz Master</h2>

        <p>
            Challenge yourself with 10 exciting questions.
            Select the correct answers and test your knowledge!
        </p>

        <button class="start-btn" onclick="startQuiz()">
            Start Quiz 🚀
        </button>

    </div>

    <!-- QUIZ SCREEN -->

    <div id="quizScreen">

        <div class="quiz-info">

            <span id="questionCount">
                Question 1/10
            </span>

            <span class="timer" id="timer">
                ⏱ 15s
            </span>

        </div>

        <div class="progress-bg">
            <div class="progress" id="progress"></div>
        </div>

        <h2 id="question">
            Question appears here
        </h2>

        <div class="options" id="options"></div>

        <div id="feedback"></div>

        <div class="next-area">

            <button class="next-btn" id="nextBtn"
            onclick="nextQuestion()">
                Next Question →
            </button>

        </div>

    </div>

    <!-- RESULT SCREEN -->

    <div id="resultScreen">

        <div class="result-icon">🏆</div>

        <h2>Quiz Completed!</h2>

        <p>Your Final Score</p>

        <div class="score" id="score">
            0/10
        </div>

        <p id="resultMessage"></p>

        <button class="restart-btn" onclick="restartQuiz()">
            🔄 Play Again
        </button>

    </div>

    <div class="footer">
        QUIZ MASTER • LEARN & GROW
    </div>

</div>

<script>

// QUIZ QUESTIONS

const questions = [

{
    question: "What does HTML stand for?",
    options: [
        "Hyper Text Markup Language",
        "High Text Machine Language",
        "Hyper Tool Multi Language",
        "Home Text Markup Language"
    ],
    answer: 0
},

{
    question: "Which language is used for styling web pages?",
    options: [
        "Python",
        "CSS",
        "Java",
        "C++"
    ],
    answer: 1
},

{
    question: "Which language makes websites interactive?",
    options: [
        "HTML",
        "CSS",
        "JavaScript",
        "SQL"
    ],
    answer: 2
},

{
    question: "What does CSS stand for?",
    options: [
        "Computer Style Sheets",
        "Creative Style System",
        "Cascading Style Sheets",
        "Colorful Style Sheets"
    ],
    answer: 2
},

{
    question: "Which tag is used to create a hyperlink in HTML?",
    options: [
        "<link>",
        "<a>",
        "<href>",
        "<url>"
    ],
    answer: 1
},

{
    question: "Which symbol is used for an ID selector in CSS?",
    options: [
        ".",
        "#",
        "*",
        "@"
    ],
    answer: 1
},

{
    question: "Which company developed JavaScript?",
    options: [
        "Microsoft",
        "Netscape",
        "Google",
        "Apple"
    ],
    answer: 1
},

{
    question: "Which HTML tag creates a paragraph?",
    options: [
        "<h1>",
        "<div>",
        "<p>",
        "<span>"
    ],
    answer: 2
},

{
    question: "Which method displays a message box in JavaScript?",
    options: [
        "alert()",
        "print()",
        "message()",
        "show()"
    ],
    answer: 0
},

{
    question: "Which property changes text color in CSS?",
    options: [
        "background",
        "font-size",
        "color",
        "text-style"
    ],
    answer: 2
}

];

// VARIABLES

let currentQuestion = 0;
let score = 0;
let timeLeft = 15;
let timerInterval;
let answered = false;

// START QUIZ

function startQuiz() {

    document.getElementById("startScreen").style.display = "none";

    document.getElementById("quizScreen").style.display = "block";

    currentQuestion = 0;
    score = 0;

    showQuestion();
}

// SHOW QUESTION

function showQuestion() {

    clearInterval(timerInterval);

    answered = false;
    timeLeft = 15;

    let q = questions[currentQuestion];

    document.getElementById("questionCount").textContent =
        "Question " + (currentQuestion + 1) + "/" + questions.length;

    document.getElementById("question").textContent =
        q.question;

    document.getElementById("feedback").textContent = "";

    document.getElementById("nextBtn").style.display = "none";

    document.getElementById("progress").style.width =
        ((currentQuestion + 1) / questions.length * 100) + "%";

    let optionsHTML = "";

    q.options.forEach(function(option, index) {

        optionsHTML += `
            <button class="option"
            onclick="selectAnswer(${index})">
            ${option}
            </button>
        `;

    });

    document.getElementById("options").innerHTML = optionsHTML;

    updateTimer();
}

// TIMER

function updateTimer() {

    document.getElementById("timer").textContent =
        "⏱ " + timeLeft + "s";

    timerInterval = setInterval(function() {

        timeLeft--;

        document.getElementById("timer").textContent =
            "⏱ " + timeLeft + "s";

        if (timeLeft <= 0) {

            clearInterval(timerInterval);

            if (!answered) {
                selectAnswer(-1);
            }

        }

    }, 1000);
}

// CHECK ANSWER

function selectAnswer(selected) {

    if (answered) return;

    answered = true;

    clearInterval(timerInterval);

    let correctAnswer = questions[currentQuestion].answer;

    let buttons = document.querySelectorAll(".option");

    buttons.forEach(function(button, index) {

        button.disabled = true;

        if (index === correctAnswer) {
            button.classList.add("correct");
        }

        if (index === selected && selected !== correctAnswer) {
            button.classList.add("wrong");
        }

    });

    if (selected === correctAnswer) {

        score++;

        document.getElementById("feedback").textContent =
            "✅ Correct Answer!";

    } else if (selected === -1) {

        document.getElementById("feedback").textContent =
            "⏰ Time Up! Correct answer is highlighted.";

    } else {

        document.getElementById("feedback").textContent =
            "❌ Wrong Answer! Try the next one.";

    }

    document.getElementById("nextBtn").style.display =
        "inline-block";

}

// NEXT QUESTION

function nextQuestion() {

    currentQuestion++;

    if (currentQuestion < questions.length) {

        showQuestion();

    } else {

        showResult();

    }
}

// RESULT SCREEN

function showResult() {

    clearInterval(timerInterval);

    document.getElementById("quizScreen").style.display = "none";

    document.getElementById("resultScreen").style.display = "block";

    document.getElementById("score").textContent =
        score + "/" + questions.length;

    let percentage = (score / questions.length) * 100;

    let message;

    if (percentage >= 80) {
        message = "Excellent! You are a Quiz Champion! 🏆";
    }
    else if (percentage >= 50) {
        message = "Good Job! Keep Learning! 🌟";
    }
    else {
        message = "Keep Practicing! You can do better! 💪";
    }

    document.getElementById("resultMessage").textContent =
        message + " Your accuracy is " + percentage + "%.";
}

// RESTART QUIZ

function restartQuiz() {

    document.getElementById("resultScreen").style.display = "none";

    document.getElementById("startScreen").style.display = "block";

}

</script>

</body>
</html>
