# ONLINE-COURSE-REGISTRATION
<!DOCTYPE html>
<!-- saved from url=(0071)file:///C:/Users/Thamizhmozhi%20L/SEMESTER%20COURSE%20REGISTRATION.html -->
<html lang="en"><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CourseEnroll+ | Online Course Registration</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background-color: #f4f7f6;
      color: #333;
      display: flex;
      justify-content: center;
      padding: 40px 20px;
    }

    /* Main Container using CSS Grid */
    .container {
      background: #ffffff;
      max-width: 700px;
      width: 100%;
      padding: 30px;
      border-radius: 10px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
      display: grid;
      gap: 20px;
    }

    header {
      border-bottom: 2px solid #0056b3;
      padding-bottom: 10px;
    }

    header h1 {
      color: #0056b3;
    }

    /* Form Layout using CSS Grid */
    form {
      display: grid;
      gap: 20px;
    }

    .student-info {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 15px;
    }

    .form-group {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    label {
      font-weight: 600;
      font-size: 0.95rem;
    }

    input[type="text"],
    input[type="email"],
    select {
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 5px;
      font-size: 1rem;
    }

    /* Course List using Flexbox */
    .course-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
      background: #f9fbfd;
      padding: 15px;
      border-radius: 6px;
      border: 1px solid #e1e8ed;
    }

    .course-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 8px;
      border-bottom: 1px solid #eee;
    }

    .course-item:last-child {
      border-bottom: none;
    }

    .course-item label {
      font-weight: normal;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .credit-badge {
      background: #e0ecff;
      color: #0056b3;
      padding: 4px 10px;
      border-radius: 12px;
      font-size: 0.85rem;
      font-weight: bold;
    }

    /* Summary Bar using Flexbox */
    .summary-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #eef4fa;
      padding: 15px;
      border-radius: 6px;
      font-size: 1.1rem;
      font-weight: bold;
    }

    button {
      background-color: #0056b3;
      color: white;
      border: none;
      padding: 12px 24px;
      font-size: 1rem;
      font-weight: bold;
      border-radius: 6px;
      cursor: pointer;
      transition: background 0.2s;
    }

    button:hover {
      background-color: #004494;
    }

    /* Messages */
    .error {
      color: #d93025;
      font-size: 0.9rem;
      display: none;
    }

    .confirmation {
      background-color: #e6f4ea;
      border: 1px solid #34a853;
      color: #1e8e3e;
      padding: 15px;
      border-radius: 6px;
      display: none;
      line-height: 1.5;
    }

    @media (max-width: 600px) {
      .student-info {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>

  <div class="container">
    <header>
      <h1>CourseEnroll+</h1>
      <p>Online Course Registration Portal</p>
    </header>

    <form id="registrationForm" novalidate="">
      <!-- Student Details -->
      <div class="student-info">
        <div class="form-group">
          <label for="studentName">Full Name *</label>
          <input type="text" id="studentName" placeholder="Enter your name" required="">
        </div>
        <div class="form-group">
          <label for="studentId">Student ID *</label>
          <input type="text" id="studentId" placeholder="e.g., 23CS101" required="">
        </div>
      </div>

      <!-- Schedule Selection -->
      <div class="form-group">
        <label for="schedule">Preferred Class Schedule *</label>
        <select id="schedule" required="">
          <option value="">-- Select a Schedule --</option>
          <option value="Morning (9:00 AM - 12:00 PM)">Morning (9:00 AM - 12:00 PM)</option>
          <option value="Afternoon (1:00 PM - 4:00 PM)">Afternoon (1:00 PM - 4:00 PM)</option>
          <option value="Evening (5:00 PM - 8:00 PM)">Evening (5:00 PM - 8:00 PM)</option>
        </select>
      </div>

      <!-- Subject Selection -->
      <div class="form-group">
        <label>Select Subjects (Max 15 Credits) *</label>
        <div class="course-list">
          <div class="course-item">
            <label>
              <input type="checkbox" class="course-checkbox" value="Web Technologies" data-credits="4">
              CS301 - Web Technologies
            </label>
            <span class="credit-badge">4 Credits</span>
          </div>
          <div class="course-item">
            <label>
              <input type="checkbox" class="course-checkbox" value="Database Management Systems" data-credits="4">
              CS302 - Database Management Systems
            </label>
            <span class="credit-badge">4 Credits</span>
          </div>
          <div class="course-item">
            <label>
              <input type="checkbox" class="course-checkbox" value="Data Structures &amp; Algorithms" data-credits="3">
              CS303 - Data Structures &amp; Algorithms
            </label>
            <span class="credit-badge">3 Credits</span>
          </div>
          <div class="course-item">
            <label>
              <input type="checkbox" class="course-checkbox" value="Operating Systems" data-credits="3">
              CS304 - Operating Systems
            </label>
            <span class="credit-badge">3 Credits</span>
          </div>
          <div class="course-item">
            <label>
              <input type="checkbox" class="course-checkbox" value="Soft Skills &amp; Aptitude" data-credits="2">
              HS305 - Soft Skills &amp; Aptitude
            </label>
            <span class="credit-badge">2 Credits</span>
          </div>
        </div>
      </div>

      <!-- Dynamic Credit Calculation -->
      <div class="summary-bar">
        <span>Total Selected Credits:</span>
        <span id="totalCredits">0</span>
      </div>

      <p class="error" id="errorMessage"></p>

      <button type="submit">Submit Registration</button>
    </form>

    <!-- Confirmation Message -->
    <div class="confirmation" id="confirmationMessage"></div>
  </div>

  <script>
    const form = document.getElementById('registrationForm');
    const checkboxes = document.querySelectorAll('.course-checkbox');
    const totalCreditsDisplay = document.getElementById('totalCredits');
    const errorMessage = document.getElementById('errorMessage');
    const confirmationMessage = document.getElementById('confirmationMessage');

    let totalCredits = 0;

    // 1. Calculate total credit hours dynamically
    checkboxes.forEach(box => {
      box.addEventListener('change', () => {
        totalCredits = 0;
        checkboxes.forEach(item => {
          if (item.checked) {
            totalCredits += parseInt(item.getAttribute('data-credits'));
          }
        });
        totalCreditsDisplay.textContent = totalCredits;
      });
    });

    // 2. Validate form and show confirmation message on submission
    form.addEventListener('submit', (e) => {
      e.preventDefault();
      errorMessage.style.display = 'none';
      confirmationMessage.style.display = 'none';

      const name = document.getElementById('studentName').value.trim();
      const studentId = document.getElementById('studentId').value.trim();
      const schedule = document.getElementById('schedule').value;

      const selectedCourses = [];
      checkboxes.forEach(item => {
        if (item.checked) {
          selectedCourses.push(item.value);
        }
      });

      // Validation checks
      if (!name || !studentId) {
        showError('Please enter both your Full Name and Student ID.');
        return;
      }
      if (!schedule) {
        showError('Please select a preferred class schedule.');
        return;
      }
      if (selectedCourses.length === 0) {
        showError('Please select at least one subject to register.');
        return;
      }
      if (totalCredits > 15) {
        showError('You cannot exceed the maximum limit of 15 credit hours.');
        return;
      }

      // Show confirmation message
      confirmationMessage.innerHTML = `
        <strong>Registration Confirmed!</strong><br>
        <strong>Student:</strong> ${name} (${studentId})<br>
        <strong>Schedule:</strong> ${schedule}<br>
        <strong>Enrolled Courses:</strong> ${selectedCourses.join(', ')}<br>
        <strong>Total Credit Hours:</strong> ${totalCredits}
      `;
      confirmationMessage.style.display = 'block';
    });

    function showError(msg) {
      errorMessage.textContent = msg;
      errorMessage.style.display = 'block';
    }
  </script>




                </body></html>
