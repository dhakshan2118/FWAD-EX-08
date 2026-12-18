EX-08 Student Slot Schedule using Bootstrap

AIM:

Design a responsive, visually appealing student slot Timetable/Schedule using Bootstrap.

DESIGN STEPS:

Step 1:
Clone the repository from GitHub.

Step 2:
Create a Django project.

Step 3:
Create a New App under the Django project.

Step 4:
Add the Bootstrap CDN link inside the <head> section.

Step 5:
Insert a table element with Bootstrap table classes.

Step 6:
Construct the complete table.

Step 7:
Add a header/footer displaying copyright information.

Step 8:
Publish the website on localhost.

PROGRAM :
```
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CAMU Schedule</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light d-flex flex-column min-vh-100">

  <!-- Navigation Bar -->
  <nav class="navbar navbar-expand-lg navbar-dark bg-primary shadow-sm">
    <div class="container">
      <a class="navbar-brand fw-bold" href="#">CAMU Schedule</a>
    </div>
  </nav>

  <!-- Main Content -->
  <main class="container my-5 flex-grow-1">
    <div class="card shadow-sm border-0">
      <div class="card-body p-4">
        <h2 class="text-center text-primary fw-bold mb-4">Daily Class Timetable</h2>

        <div class="table-responsive">
          <table class="table table-bordered table-striped table-hover align-middle text-center mb-0">
            <thead class="table-dark">
              <tr>
                <th>Time</th>
                <th>Course Code</th>
                <th>Subject</th>
                <th>Faculty</th>
                <th>Room</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td class="fw-semibold">09:00 AM - 10:00 AM</td>
                <td>CS301</td>
                <td>Data Structures &amp; Algorithms</td>
                <td>Dr. A. Sharma</td>
                <td>LH-101</td>
              </tr>
              <tr>
                <td class="fw-semibold">10:15 AM - 11:15 AM</td>
                <td>CS302</td>
                <td>Database Management Systems</td>
                <td>Prof. R. Verma</td>
                <td>LH-104</td>
              </tr>
              <tr>
                <td class="fw-semibold">11:30 AM - 12:30 PM</td>
                <td>CS303</td>
                <td>Operating Systems</td>
                <td>Dr. S. Nair</td>
                <td>LH-202</td>
              </tr>
              <tr class="table-warning">
                <td class="fw-semibold">12:30 PM - 01:30 PM</td>
                <td colspan="4" class="fw-bold">Lunch Break</td>
              </tr>
              <tr>
                <td class="fw-semibold">01:30 PM - 02:30 PM</td>
                <td>CS304</td>
                <td>Computer Networks</td>
                <td>Prof. K. Iyer</td>
                <td>LH-105</td>
              </tr>
              <tr>
                <td class="fw-semibold">02:45 PM - 04:45 PM</td>
                <td>CS305L</td>
                <td>Web Technologies Lab</td>
                <td>Dr. M. Patel</td>
                <td>Lab-3</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </main>

  <!-- Footer -->
  <footer class="bg-dark text-white text-center py-3 mt-auto">
    <div class="container">
      <small>Created by: [Your Name]</small>
    </div>
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>

```



OUTPUT:
<img width="1024" height="829" alt="731889680-01309b21-fa53-4bbf-ba43-168dbc512ba3" src="https://github.com/user-attachments/assets/44c51a06-48d6-4012-93cf-8ea460664e53" />


RESULT:
A responsive, visually appealing student slot Timetable/Schedule web page using Bootstrap was designed successfully.
