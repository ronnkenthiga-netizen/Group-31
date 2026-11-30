# Group-31
Front end web development for group 31
<!DOCTYPE html>
<html>
<head>
<title>Student Club - Dedan Kimathi University of Technology</title>
<style>
  body {
    font-family: Arial, sans-serif;
    margin: 0;
    background-color: #f2f2f2;
  }

  header {
    background-color: darkgreen;
    color: white;
    text-align: center;
    padding: 20px;
  }

  nav {
    background-color: green;
    text-align: center;
    padding: 10px;
  }

  nav a {
    color: white;
    margin: 0 15px;
    text-decoration: none;
  }

  section {
    padding: 20px;
    margin: 10px 40px;
    background-color: white;
  }

  h2 {
    color: darkgreen;
  }

  /* Activities gallery */
  .gallery {
    display: flex;
    flex-wrap: wrap;
  }

  .activity {
    width: 200px;
    margin: 10px;
    padding: 10px;
    border: 1px solid gray;
    text-align: center;
  }

  /* Events */
  .past {
    color: gray;
    text-decoration: line-through;
  }

  .upcoming {
    color: green;
    font-weight: bold;
  }

  /* Members table */
  table {
    width: 100%;
    border-collapse: collapse;
  }

  th, td {
    border: 1px solid gray;
    padding: 8px;
    text-align: left;
  }

  th {
    background-color: green;
    color: white;
  }

  .details {
    display: none;
    background-color: #e6ffe6;
  }

  /* Form */
  input, select {
    width: 250px;
    padding: 5px;
    margin-bottom: 5px;
  }

  .error {
    color: red;
  }

  footer {
    background-color: darkgreen;
    color: white;
    text-align: center;
    padding: 15px;
  }
</style>
</head>

<body>

<header>
  <h1>Tech and Nature Club</h1>
  <p>Dedan Kimathi University of Technology</p>
</header>

<nav>
  <a href="#activities">Activities</a>
  <a href="#events">Events</a>
  <a href="#members">Members</a>
  <a href="#join">Join</a>
</nav>

<!-- ACTIVITIES -->
<section id="activities">
  <h2>Our Activities</h2>
  <div class="gallery">
    <div class="activity">
      <h3>Tree Planting</h3>
      <p>We plant trees on campus every month.</p>
    </div>
    <div class="activity">
      <h3>Code Nights</h3>
      <p>We learn HTML, CSS and JavaScript together.</p>
    </div>
    <div class="activity">
      <h3>Hiking</h3>
      <p>We go hiking on weekends.</p>
    </div>
    <div class="activity">
      <h3>Guest Talks</h3>
      <p>Speakers come to talk to students.</p>
    </div>
  </div>
</section>

<!-- EVENTS -->
<section id="events">
  <h2>Event Calendar</h2>
  <ul id="eventList"></ul>
</section>

<!-- MEMBERS -->
<section id="members">
  <h2>Our Members</h2>
  <table>
    <tr>
      <th>Name</th>
      <th>Role</th>
      <th>Course</th>
      <th>Details</th>
    </tr>

    <tr>
      <td>Amina Wanjiru</td>
      <td>Chairperson</td>
      <td>Computer Science</td>
      <td><button onclick="toggleDetails('d1')">Show/Hide</button></td>
    </tr>
    <tr class="details" id="d1">
      <td colspan="4">Email: amina@gmail.com, Joined: January 2024</td>
    </tr>

    <tr>
      <td>Brian Otieno</td>
      <td>Secretary</td>
      <td>Information Technology</td>
      <td><button onclick="toggleDetails('d2')">Show/Hide</button></td>
    </tr>
    <tr class="details" id="d2">
      <td colspan="4">Email: brian@gmail.com, Joined: February 2024</td>
    </tr>

    <tr>
      <td>Faith Mutua</td>
      <td>Treasurer</td>
      <td>Accounting</td>
      <td><button onclick="toggleDetails('d3')">Show/Hide</button></td>
    </tr>
    <tr class="details" id="d3">
      <td colspan="4">Email: faith@gmail.com, Joined: September 2024</td>
    </tr>
  </table>
</section>

<!-- JOIN FORM -->
<section id="join">
  <h2>Join the Club</h2>
  <form onsubmit="return checkForm()">
    Full Name:<br>
    <input type="text" id="name">
    <span class="error" id="nameError"></span><br>

    Email:<br>
    <input type="text" id="email">
    <span class="error" id="emailError"></span><br>

    Phone:<br>
    <input type="text" id="phone">
    <span class="error" id="phoneError"></span><br>

    Interest:<br>
    <select id="interest">
      <option value="">Choose</option>
      <option>Coding</option>
      <option>Tree Planting</option>
      <option>Hiking</option>
    </select>
    <span class="error" id="interestError"></span><br><br>

    <button type="submit">Join Now</button>
  </form>
  <p id="message"></p>
</section>

<footer>
  <p>Tech and Nature Club - Dedan Kimathi University of Technology</p>
</footer>

<script>
  // ---------- EVENTS: mark past events ----------
  var events = [
    { name: "Orientation Day", date: "2026-09-10" },
    { name: "Tree Planting", date: "2026-10-18" },
    { name: "JavaScript Night", date: "2026-11-12" },
    { name: "Hiking Trip", date: "2026-12-06" },
    { name: "Career Talk", date: "2026-12-14" },
    { name: "Hackathon", date: "2027-01-22" }
  ];

  var today = new Date();
  var list = document.getElementById("eventList");

  for (var i = 0; i < events.length; i++) {
    var eventDate = new Date(events[i].date);
    var item = document.createElement("li");

    if (eventDate < today) {
      item.className = "past";
      item.innerHTML = events[i].name + " - " + events[i].date + " (Past)";
    } else {
      item.className = "upcoming";
      item.innerHTML = events[i].name + " - " + events[i].date + " (Upcoming)";
    }

    list.appendChild(item);
  }

  // ---------- MEMBERS: show or hide details ----------
  function toggleDetails(id) {
    var row = document.getElementById(id);
    if (row.style.display == "table-row") {
      row.style.display = "none";
    } else {
      row.style.display = "table-row";
    }
  }

  // ---------- JOIN FORM: validation ----------
  function checkForm() {
    var name = document.getElementById("name").value;
    var email = document.getElementById("email").value;
    var phone = document.getElementById("phone").value;
    var interest = document.getElementById("interest").value;
    var valid = true;

    // clear old errors
    document.getElementById("nameError").innerHTML = "";
    document.getElementById("emailError").innerHTML = "";
    document.getElementById("phoneError").innerHTML = "";
    document.getElementById("interestError").innerHTML = "";
    document.getElementById("message").innerHTML = "";

    if (name == "") {
      document.getElementById("nameError").innerHTML = "Please enter your name";
      valid = false;
    }

    if (email == "" || email.indexOf("@") == -1 || email.indexOf(".") == -1) {
      document.getElementById("emailError").innerHTML = "Please enter a valid email";
      valid = false;
    }

    if (phone.length != 10 || isNaN(phone)) {
      document.getElementById("phoneError").innerHTML = "Phone must be 10 digits";
      valid = false;
    }

    if (interest == "") {
      document.getElementById("interestError").innerHTML = "Please choose an interest";
      valid = false;
    }

    if (valid == true) {
      document.getElementById("message").innerHTML = "Thank you " + name + ", you have joined the club!";
    }

    return false; // stops the page from reloading
  }
</script>

</body>
</html>
