<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Restaurant Vocabulary Game</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family: Arial, sans-serif;
    }

    body{
      background: linear-gradient(135deg,#fef3c7,#fde68a);
      min-height:100vh;
      display:flex;
      justify-content:center;
      align-items:center;
      padding:20px;
    }

    .container{
      width:900px;
      max-width:100%;
      background:white;
      border-radius:20px;
      padding:30px;
      box-shadow:0 10px 25px rgba(0,0,0,0.2);
      text-align:center;
    }

    h1{
      color:#d97706;
      margin-bottom:10px;
      font-size:40px;
    }

    .subtitle{
      color:#555;
      margin-bottom:25px;
    }

    .emoji{
      font-size:80px;
      margin-bottom:15px;
    }

    .question-box{
      background:#fff7ed;
      padding:25px;
      border-radius:15px;
      margin-bottom:20px;
    }

    .question{
      font-size:28px;
      color:#92400e;
      margin-bottom:20px;
    }

    .choices{
      display:grid;
      grid-template-columns:1fr 1fr;
      gap:15px;
    }

    button{
      padding:15px;
      border:none;
      border-radius:12px;
      background:#f59e0b;
      color:white;
      font-size:18px;
      cursor:pointer;
      transition:0.3s;
    }

    button:hover{
      background:#d97706;
      transform:scale(1.05);
    }

    .result{
      margin-top:20px;
      font-size:24px;
      min-height:30px;
      font-weight:bold;
    }

    .score{
      margin-top:20px;
      font-size:22px;
      color:#111827;
    }

    .next-btn{
      margin-top:25px;
      background:#10b981;
      display:none;
    }

    .next-btn:hover{
      background:#059669;
    }

    .footer{
      margin-top:30px;
      color:#777;
      font-size:14px;
    }

    @media(max-width:600px){
      .choices{
        grid-template-columns:1fr;
      }

      h1{
        font-size:28px;
      }

      .question{
        font-size:22px;
      }
    }
  </style>
</head>

<body>

  <div class="container">

    <div class="emoji">🍔🍟🥤</div>

    <h1>Restaurant Vocabulary Game</h1>

    <p class="subtitle">
      เกมคำศัพท์ภาษาอังกฤษเกี่ยวกับร้านอาหาร
    </p>

    <div class="question-box">

      <div class="question" id="question">
        What is the English word for "ข้าว" ?
      </div>

      <div class="choices" id="choices"></div>

    </div>

    <div class="result" id="result"></div>

    <div class="score">
      คะแนน: <span id="score">0</span>
    </div>

    <button class="next-btn" id="nextBtn" onclick="nextQuestion()">
      ข้อต่อไป
    </button>

    <div class="footer">
      English Classroom Project 🎮
    </div>

  </div>

  <script>

    const questions = [
      {
        question: 'What is the English word for "ข้าว" ?',
        choices: ['Rice','Soup','Chicken','Milk'],
        answer: 'Rice'
      },

      {
        question: 'What is the English word for "น้ำ" ?',
        choices: ['Coffee','Water','Juice','Tea'],
        answer: 'Water'
      },

      {
        question: 'What is the English word for "ไก่" ?',
        choices: ['Fish','Chicken','Egg','Bread'],
        answer: 'Chicken'
      },

      {
        question: 'What is the English word for "ช้อน" ?',
        choices: ['Fork','Knife','Plate','Spoon'],
        answer: 'Spoon'
      },

      {
        question: 'What is the English word for "ร้านอาหาร" ?',
        choices: ['School','Hospital','Restaurant','Library'],
        answer: 'Restaurant'
      }
    ];

    let currentQuestion = 0;
    let score = 0;

    const questionElement = document.getElementById("question");
    const choicesElement = document.getElementById("choices");
    const resultElement = document.getElementById("result");
    const scoreElement = document.getElementById("score");
    const nextBtn = document.getElementById("nextBtn");

    function loadQuestion(){

      let q = questions[currentQuestion];

      questionElement.innerHTML = q.question;

      choicesElement.innerHTML = "";

      q.choices.forEach(choice => {

        const button = document.createElement("button");

        button.innerHTML = choice;

        button.onclick = () => checkAnswer(choice);

        choicesElement.appendChild(button);

      });

      resultElement.innerHTML = "";
      nextBtn.style.display = "none";
    }

    function checkAnswer(choice){

      const correct = questions[currentQuestion].answer;

      if(choice === correct){

        resultElement.innerHTML = "✅ Correct!";
        resultElement.style.color = "green";

        score++;

      } else {

        resultElement.innerHTML =
          "❌ Wrong! Correct answer: " + correct;

        resultElement.style.color = "red";
      }

      scoreElement.innerHTML = score;

      nextBtn.style.display = "inline-block";

      const buttons = choicesElement.querySelectorAll("button");

      buttons.forEach(btn => {
        btn.disabled = true;
      });
    }

    function nextQuestion(){

      currentQuestion++;

      if(currentQuestion < questions.length){

        loadQuestion();

      } else {

        questionElement.innerHTML =
          "🎉 จบเกมแล้ว";

        choicesElement.innerHTML = "";

        resultElement.innerHTML =
          "คุณได้คะแนน " + score + " / " + questions.length;

        nextBtn.style.display = "none";
      }
    }

    loadQuestion();

  </script>

</body>
</html>
