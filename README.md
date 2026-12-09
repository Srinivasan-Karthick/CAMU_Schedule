# Ex08 CAMU Schedule using Bootstrap
## Date:

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :

<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>CAMU Schedule</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
  <header class="bg-primary text-white text-center p-3">
    <h2>CAMU Schedule - Your Name (Reg No)</h2>
  </header>

  <div class="container my-4 table-responsive">
    <table class="table table-bordered table-striped table-hover text-center">
      <thead class="table-dark">
        <tr>
          <th>Day / Time</th><th>8-10</th><th>10-12</th>
          <th>12-1</th><th>1-3</th><th>3-5</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th>Monday</th><td>Maths</td><td>FWAD</td>
          <td rowspan="5" class="align-middle">LUNCH</td>
          <td>AI</td><td>Free</td>
        </tr>
        <tr><th>Tuesday</th><td>AI</td><td>Maths</td><td>FWAD</td><td>Free</td></tr>
        <tr><th>Wednesday</th><td>FWAD</td><td>Free</td><td>Maths</td><td>AI</td></tr>
        <tr><th>Thursday</th><td>Free</td><td>AI</td><td>FWAD</td><td>Maths</td></tr>
        <tr><th>Friday</th><td>Maths</td><td>FWAD</td><td>Free</td><td>AI</td></tr>
      </tbody>
    </table>
  </div>

  <footer class="bg-dark text-white text-center p-3">
    &copy; 2026 Your Name. All rights reserved.
  </footer>
</body>
</html>

## OUTPUT:

<img width="1920" height="1080" alt="Screenshot (19)" src="https://github.com/user-attachments/assets/e7cb1839-16eb-4f45-ab7a-e577662010b2" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
