# Ex09 Event Registration Web Application
## Date:15-12-2026
## REG NO:26014588
## NAME  : S DHARSHA

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
~~~
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>TechFest 2026 - Event Registration</title>
  <style>
    :root {
      --primary: #4f46e5;
      --primary-hover: #4338ca;
      --bg-gradient: linear-gradient(135deg, #eef2ff 0%, #e0e7ff 100%);
      --card-bg: #ffffff;
      --text-main: #1e293b;
      --text-muted: #64748b;
      --border: #cbd5e1;
      --success: #10b981;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background: var(--bg-gradient);
      color: var(--text-main);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    /* Navigation Bar */
    header {
      background: #ffffff;
      padding: 1rem 5%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
    }

    .logo {
      font-size: 1.4rem;
      font-weight: 700;
      color: var(--primary);
    }

    nav a {
      text-decoration: none;
      color: var(--text-main);
      margin-left: 1.5rem;
      font-weight: 500;
      transition: color 0.2s;
    }

    nav a:hover {
      color: var(--primary);
    }

    /* Main Container */
    main {
      flex: 1;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 2rem 1rem;
    }

    .container {
      background: var(--card-bg);
      max-width: 850px;
      width: 100%;
      border-radius: 16px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.08);
      overflow: hidden;
      display: grid;
      grid-template-columns: 1fr 1.3fr;
    }

    /* Left Banner Section */
    .event-banner {
      background: linear-gradient(160deg, #4f46e5, #7c3aed);
      color: #ffffff;
      padding: 2.5rem 2rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .event-banner h1 {
      font-size: 1.8rem;
      margin-bottom: 0.75rem;
    }

    .event-banner p {
      font-size: 0.95rem;
      line-height: 1.5;
      opacity: 0.9;
    }

    .event-details {
      margin-top: 2rem;
      list-style: none;
    }

    .event-details li {
      margin-bottom: 0.85rem;
      font-size: 0.9rem;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    /* Right Form Section */
    .form-section {
      padding: 2.5rem 2rem;
    }

    .form-section h2 {
      font-size: 1.5rem;
      margin-bottom: 0.25rem;
    }

    .subtitle {
      color: var(--text-muted);
      font-size: 0.9rem;
      margin-bottom: 1.5rem;
    }

    .form-group {
      margin-bottom: 1.1rem;
    }

    label {
      display: block;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 0.4rem;
    }

    input, select {
      width: 100%;
      padding: 0.7rem 0.9rem;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-size: 0.95rem;
      outline: none;
      transition: border-color 0.2s;
    }

    input:focus, select:focus {
      border-color: var(--primary);
    }

    .row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1rem;
    }

    button {
      width: 100%;
      padding: 0.85rem;
      background: var(--primary);
      color: #ffffff;
      border: none;
      border-radius: 8px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      margin-top: 0.5rem;
      transition: background 0.2s;
    }

    button:hover {
      background: var(--primary-hover);
    }

    /* Confirmation View */
    .confirmation {
      display: none;
      text-align: center;
      padding: 2rem 1rem;
    }

    .badge {
      display: inline-block;
      background: #d1fae5;
      color: #065f46;
      padding: 0.4rem 1rem;
      border-radius: 20px;
      font-weight: 600;
      font-size: 0.85rem;
      margin-bottom: 1rem;
    }

    .ticket-box {
      background: #f8fafc;
      border: 1px dashed var(--border);
      border-radius: 10px;
      padding: 1.2rem;
      margin: 1.5rem 0;
      text-align: left;
      font-size: 0.9rem;
      line-height: 1.7;
    }

    footer {
      text-align: center;
      padding: 1rem;
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    @media (max-width: 720px) {
      .container {
        grid-template-columns: 1fr;
      }
      .row {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="logo">TechFest 2026</div>
    <nav>
      <a href="#register">Register</a>
      <a href="#schedule">Schedule</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main id="register">
    <div class="container">
      <!-- Event Info Panel -->
      <aside class="event-banner">
        <div>
          <h1>Annual Tech Symposium</h1>
          <p>Join developers, designers, and innovators for a full day of coding challenges, workshops, and keynote talks.</p>
          <ul class="event-details">
            <li>📅 Date: October 24, 2026</li>
            <li>⏰ Time: 9:30 AM – 4:30 PM</li>
            <li>📍 Venue: Main Auditorium, Block A</li>
            <li>🎟️ Entry: Free for Students</li>
          </ul>
        </div>
        <p style="font-size: 0.8rem; opacity: 0.8;">* Limited seats available. Register early to secure your pass.</p>
      </aside>

      <!-- Registration Form Panel -->
      <section class="form-section">
        <div id="formContainer">
          <h2>Event Registration</h2>
          <p class="subtitle">Fill in your details below to book your spot.</p>

          <form id="registrationForm">
            <div class="form-group">
              <label for="fullName">Full Name</label>
              <input type="text" id="fullName" placeholder="Enter your full name" required>
            </div>

            <div class="row">
              <div class="form-group">
                <label for="email">Email Address</label>
                <input type="email" id="email" placeholder="you@example.com" required>
              </div>
              <div class="form-group">
                <label for="phone">Phone Number</label>
                <input type="tel" id="phone" placeholder="10-digit mobile number" pattern="[0-9]{10}" required>
              </div>
            </div>

            <div class="row">
              <div class="form-group">
                <label for="department">Department</label>
                <select id="department" required>
                  <option value="" disabled selected>Select Department</option>
                  <option value="CSE">Computer Science (CSE)</option>
                  <option value="IT">Information Technology (IT)</option>
                  <option value="ECE">Electronics (ECE)</option>
                  <option value="EEE">Electrical (EEE)</option>
                  <option value="MECH">Mechanical (MECH)</option>
                </select>
              </div>

              <div class="form-group">
                <label for="eventTrack">Select Event</label>
                <select id="eventTrack" required>
                  <option value="" disabled selected>Choose an Event</option>
                  <option value="Hackathon">24-Hr Mini Hackathon</option>
                  <option value="UI/UX Design">Figma UI/UX Challenge</option>
                  <option value="Web Dev">Full-Stack Web Sprint</option>
                  <option value="Paper Presentation">Tech Paper Presentation</option>
                </select>
              </div>
            </div>

            <div class="form-group">
              <label for="ticketType">Participation Mode</label>
              <select id="ticketType" required>
                <option value="Individual">Individual Participant</option>
                <option value="Team (2-4 Members)">Team (2–4 Members)</option>
              </select>
            </div>

            <button type="submit">Complete Registration</button>
          </form>
        </div>

        <!-- Success Ticket Summary -->
        <div id="confirmationContainer" class="confirmation">
          <span class="badge">✓ Registration Confirmed</span>
          <h2>You're Registered!</h2>
          <p class="subtitle">Show this digital pass at the venue entrance.</p>

          <div class="ticket-box" id="ticketDetails"></div>

          <button type="button" onclick="resetForm()">Register Another Participant</button>
        </div>
      </section>
    </div>
  </main>

  <footer id="contact">
    &copy; 2026 TechFest Organizing Committee | Validated HTML5 &amp; CSS3 Web Application
  </footer>

  <script>
    const form = document.getElementById('registrationForm');
    const formContainer = document.getElementById('formContainer');
    const confirmationContainer = document.getElementById('confirmationContainer');
    const ticketDetails = document.getElementById('ticketDetails');

    form.addEventListener('submit', function(event) {
      event.preventDefault();

      const name = document.getElementById('fullName').value;
      const email = document.getElementById('email').value;
      const dept = document.getElementById('department').value;
      const eventTrack = document.getElementById('eventTrack').value;
      const mode = document.getElementById('ticketType').value;
      const regId = 'TF26-' + Math.floor(1000 + Math.random() * 9000);

      ticketDetails.innerHTML = `
        <strong>Registration ID:</strong> ${regId}<br>
        <strong>Participant:</strong> ${name} (${dept})<br>
        <strong>Email:</strong> ${email}<br>
        <strong>Selected Event:</strong> ${eventTrack}<br>
        <strong>Mode:</strong> ${mode}
      `;

      formContainer.style.display = 'none';
      confirmationContainer.style.display = 'block';
    });

    function resetForm() {
      form.reset();


~~~

## OUTPUT:
![alt text](<Screenshot 2026-12-19 081627.png>)


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
