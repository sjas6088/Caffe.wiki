<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Caffeine & Teenage Heart Health - Capstone Project</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      max-width: 900px;
      margin: 0 auto;
      padding: 20px;
      background: #f9f9f9;
      color: #333;
    }
    header {
      text-align: center;
      padding-bottom: 10px;
      border-bottom: 2px solid #333;
    }
    h1 {
      margin-bottom: 0;
      color: #2c3e50;
    }
    section {
      margin: 30px 0;
      background: white;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 0 8px #ccc;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 15px;
    }
    th, td {
      border: 1px solid #ccc;
      padding: 6px 10px;
      text-align: center;
    }
    th {
      background-color: #2c3e50;
      color: white;
    }
    canvas {
      max-width: 100%;
      height: 300px;
      margin-top: 15px;
    }
    .quiz {
      margin-top: 20px;
    }
    button {
      background-color: #2c3e50;
      color: white;
      border: none;
      padding: 10px 18px;
      border-radius: 5px;
      cursor: pointer;
      font-size: 16px;
      margin-top: 10px;
    }
    button:hover {
      background-color: #34495e;
    }
  </style>
</head>
<body>

  <header>
    <h1>Caffeine & Teenage Heart Health</h1>
    <p><em>Capstone Passion Project by [Your Name]</em></p>
  </header>

  <section id="intro">
    <h2>Inquiry Question</h2>
    <p>How does caffeine consumption affect the human heart, specifically heart rate, blood pressure, and cardiovascular function in teenagers?</p>
  </section>

  <section id="career-interest">
    <h2>Career Interest & Passion</h2>
    <p>I want to become a cardiologist because I am fascinated by the heart and how it sustains life. Understanding cardiovascular health and everyday impacts like caffeine consumption helps me prepare to treat and educate patients.</p>
    <p>Besides science, I enjoy dancing and art, which help me express myself and relieve stress. This project lets me combine my love for science with my curiosity about health.</p>
  </section>

  <section id="literature-review">
    <h2>Literature Review Summary</h2>
    <p>Caffeine is a stimulant found in coffee, tea, soda, and energy drinks. It can temporarily increase heart rate and blood pressure by stimulating the nervous system. Most studies show moderate caffeine intake is safe for healthy teens but can cause jitteriness, anxiety, or heart palpitations in sensitive individuals.</p>
    <p>Monitoring heart rate and blood pressure before and after caffeine consumption helps us understand individual reactions and guide healthy habits.</p>
  </section>

  <section id="data-table">
    <h2>Observational Study Data</h2>
    <p>Below is the data collected from volunteer teens who recorded heart rate (HR) and blood pressure (BP) before and after consuming caffeine.</p>
    <table>
      <thead>
        <tr>
          <th>Name</th><th>Age</th><th>Gender</th><th>Caffeine Source</th><th>Caffeine (mg)</th>
          <th>Time Taken</th><th>HR Before</th><th>BP Before</th><th>HR After</th><th>BP After</th><th>Notes</th>
        </tr>
      </thead>
      <tbody id="data-rows">
        <!-- Data rows inserted by script -->
      </tbody>
    </table>
  </section>

  <section id="charts">
    <h2>Visualizing Heart Rate & Blood Pressure Changes</h2>
    <canvas id="hrChart"></canvas>
    <canvas id="bpChart"></canvas>
  </section>

  <section id="education">
    <h2>What You Should Know About Caffeine & Heart Health</h2>
    <ul>
      <li>Caffeine stimulates your heart and nervous system, causing faster heartbeat and sometimes raised blood pressure.</li>
      <li>Effects vary by person, caffeine amount, and source.</li>
      <li>Teens should limit caffeine to about 100 mg per day to avoid side effects.</li>
      <li>Pay attention to how your body feels after caffeine; if you experience jitters or rapid heartbeat, reduce intake.</li>
    </ul>
  </section>

  <section id="quiz" class="quiz">
    <h2>Quick Quiz: Test Your Caffeine Knowledge</h2>
    <p>How much caffeine is recommended per day for teens?</p>
    <button onclick="checkAnswer('a')">a) 100 mg</button>
    <button onclick="checkAnswer('b')">b) 300 mg</button>
    <button onclick="checkAnswer('c')">c) 500 mg</button>
    <p id="quizResult" style="font-weight: bold; margin-top: 10px;"></p>
  </section>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script>
  // Data from your study
  const studyData = [
    {Name: "Ava", Age:16, Gender:"Female", Source:"Coffee", Caffeine:95, Time:"8:00 AM", HRBefore:72, BPBefore:"110/70", HRAfter:88, BPAfter:"126/78", Notes:"Felt jittery in class"},
    {Name: "Liam", Age:17, Gender:"Male", Source:"Energy Drink", Caffeine:80, Time:"9:30 AM", HRBefore:68, BPBefore:"112/74", HRAfter:90, BPAfter:"130/82", Notes:"Reported alertness, mild headache"},
    {Name: "Sophia", Age:16, Gender:"Female", Source:"Iced Tea", Caffeine:30, Time:"10:15 AM", HRBefore:76, BPBefore:"108/68", HRAfter:82, BPAfter:"114/72", Notes:"Slight increase in focus"},
    {Name: "Noah", Age:15, Gender:"Male", Source:"Soda", Caffeine:40, Time:"3:45 PM", HRBefore:70, BPBefore:"112/74", HRAfter:78, BPAfter:"120/76", Notes:"No noticeable change"},
    {Name: "Emma", Age:17, Gender:"Female", Source:"Energy Drink", Caffeine:160, Time:"6:00 PM", HRBefore:74, BPBefore:"114/71", HRAfter:98, BPAfter:"138/84", Notes:"Felt shaky, hands trembled"},
    {Name: "Jackson", Age:16, Gender:"Male", Source:"Coffee", Caffeine:95, Time:"7:30 AM", HRBefore:67, BPBefore:"108/70", HRAfter:85, BPAfter:"124/76", Notes:"Jittery but energized"},
    {Name: "Olivia", Age:15, Gender:"Female", Source:"Soda", Caffeine:40, Time:"1:00 PM", HRBefore:73, BPBefore:"106/72", HRAfter:80, BPAfter:"116/75", Notes:"Slightly dizzy after 20 minutes"},
    {Name: "Lucas", Age:16, Gender:"Male", Source:"Energy Drink", Caffeine:80, Time:"10:30 AM", HRBefore:71, BPBefore:"110/73", HRAfter:89, BPAfter:"127/80", Notes:"More energy, no side effects"},
    {Name: "Mia", Age:15, Gender:"Female", Source:"Iced Tea", Caffeine:30, Time:"2:00 PM", HRBefore:75, BPBefore:"108/68", HRAfter:81, BPAfter:"115/72", Notes:"Mild boost in alertness"},
    {Name: "Ethan", Age:17, Gender:"Male", Source:"Energy Drink (Large)", Caffeine:160, Time:"5:15 PM", HRBefore:70, BPBefore:"111/70", HRAfter:95, BPAfter:"135/82", Notes:"Anxiety spike 30 mins later"},
    {Name: "Isabella", Age:16, Gender:"Female", Source:"Coffee", Caffeine:95, Time:"8:45 AM", HRBefore:69, BPBefore:"107/69", HRAfter:87, BPAfter:"125/76", Notes:"Felt awake and productive"},
    {Name: "Aiden", Age:15, Gender:"Male", Source:"Soda", Caffeine:40, Time:"12:30 PM", HRBefore:68, BPBefore:"110/72", HRAfter:74, BPAfter:"115/74", Notes:"No major changes"},
    {Name: "Chloe", Age:16, Gender:"Female", Source:"Iced Tea", Caffeine:30, Time:"3:00 PM", HRBefore:71, BPBefore:"106/70", HRAfter:76, BPAfter:"111/72", Notes:"Light focus improvement"},
    {Name: "Jayden", Age:17, Gender:"Male", Source:"Coffee", Caffeine:95, Time:"7:45 AM", HRBefore:66, BPBefore:"109/69", HRAfter:84, BPAfter:"123/75", Notes:"Boosted morning energy"},
    {Name: "Grace", Age:15, Gender:"Female", Source:"Energy Drink", Caffeine:80, Time:"9:00 AM", HRBefore:73, BPBefore:"113/72", HRAfter:89, BPAfter:"128/79", Notes:"Hands trembled slightly"}
  ];

  // Insert data rows into the table
  const tbody = document.getElementById('data-rows');
  studyData.forEach(person => {
    const row = document.createElement('tr');
    row.innerHTML = `
      <td>${person.Name}</td>
      <td>${person.Age}</td>
      <td>${person.Gender}</td>
      <td>${person.Source}</td>
      <td>${person.Caffeine}</td>
      <td>${person.Time}</td>
      <td>${person.HRBefore}</td>
      <td>${person.BPBefore}</td>
      <td>${person.HRAfter}</td>
      <td>${person.BPAfter}</td>
      <td>${person.Notes}</td>
    `;
    tbody.appendChild(row);
  });

  // Prepare data for charts
  const labels = studyData.map(p => p.Name);

  const hrBefore = studyData.map(p => p.HRBefore);
  const hrAfter = studyData.map(p => p.HRAfter);

  // Parse BP and get systolic (top number) only for simplicity
  function getSystolic(bp) {
    return parseInt(bp.split('/')[0]);
  }
  const bpBefore = studyData.map(p => getSystolic(p.BPBefore));
  const bpAfter = studyData.map(p => getSystolic(p.BPAfter));

  // Heart Rate Chart
  const ctxHR = document.getElementById('hrChart').getContext('2d');
  const hrChart = new Chart(ctxHR, {
    type: 'bar',
    data: {
      labels: labels,
      datasets: [
        {
          label: 'Heart Rate Before (bpm)',
          data: hrBefore,
          backgroundColor: 'rgba(54, 162, 235, 0.7)'
        },
        {
          label: 'Heart Rate After (bpm)',
          data: hrAfter,
          backgroundColor: 'rgba(255, 99, 132, 0.7)'
        }
      ]
    },
    options: {
      responsive: true,
      scales: {
        y: { beginAtZero: true }
      }
    }
  });

  // Blood Pressure Chart
  const ctxBP = document.getElementById('bpChart').getContext('2d');
  const bpChart = new Chart(ctxBP, {
    type: 'bar',
    data: {
      labels: labels,
      datasets: [
        {
          label: 'Systolic BP Before (mmHg)',
          data: bpBefore,
          backgroundColor: 'rgba(75, 192, 192, 0.7)'
        },
        {
          label: 'Systolic BP After (mmHg)',
          data: bpAfter,
          backgroundColor: 'rgba(255, 206, 86, 0.7)'
        }
      ]
    },
    options: {
      responsive: true,
      scales: {
        y: { beginAtZero: false }
      }
    }
  });

  // Quiz answer checking
  function checkAnswer(choice) {
    const result = document.getElementById('quizResult');
    if (choice === 'a') {
      result.textContent = "Correct! Teens should limit caffeine to about 100 mg per day.";
      result.style.color = 'green';
    } else {
      result.textContent = "Not quite. The recommended caffeine limit for teens is about 100 mg per day.";
      result.style.color = 'red';
    }
  }
</script>

</body>
</html>

