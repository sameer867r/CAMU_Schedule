# Ex08 CAMU Schedule using Bootstrap
## Date:10.12.2026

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
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Schedule</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
          rel="stylesheet">
</head>

<body class="bg-light">

    <!-- Navigation Bar -->
    <nav class="navbar navbar-dark bg-primary">
        <div class="container-fluid">
            <span class="navbar-brand mb-0 h1">
                📚 CAMU Schedule
            </span>
        </div>
    </nav>

    <!-- Main Content -->
    <div class="container my-5">

        <!-- Heading -->
        <div class="text-center mb-4">
            <h2 class="text-primary fw-bold">
                Class Timetable
            </h2>
            <p class="text-secondary">
                Department of Artificial Intelligence and Machine Learning
            </p>
            <span class="badge bg-success fs-6">Academic Schedule</span>
        </div>

        <!-- Timetable -->
        <div class="table-responsive shadow rounded">

            <table class="table table-bordered table-striped table-hover 
                          text-center align-middle mb-0">

                <thead class="table-primary">
                    <tr>
                        <th>Day / Time</th>
                        <th>9:00 - 10:00</th>
                        <th>10:00 - 11:00</th>
                        <th>11:00 - 12:00</th>
                        <th>12:00 - 1:00</th>
                        <th>1:00 - 2:00</th>
                        <th>2:00 - 3:00</th>
                        <th>3:00 - 4:00</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <th class="table-secondary">Monday</th>
                        <td>Mathematics</td>
                        <td>Python Programming</td>
                        <td>Digital Electronics</td>
                        <td>English</td>
                        <td rowspan="5" class="table-warning fw-bold">
                            LUNCH
                        </td>
                        <td>Physics</td>
                        <td>Lab</td>
                    </tr>

                    <tr>
                        <th class="table-secondary">Tuesday</th>
                        <td>English</td>
                        <td>Mathematics</td>
                        <td>Web Technology</td>
                        <td>Python Programming</td>
                        <td>Digital Electronics</td>
                        <td>Library</td>
                    </tr>

                    <tr>
                        <th class="table-secondary">Wednesday</th>
                        <td>Digital Electronics</td>
                        <td>Physics</td>
                        <td>Mathematics</td>
                        <td>English</td>
                        <td colspan="2" class="table-info">Python Programming Lab</td>
                    </tr>

                    <tr>
                        <th class="table-secondary">Thursday</th>
                        <td>Python Programming</td>
                        <td>Web Technology</td>
                        <td>English</td>
                        <td>Mathematics</td>
                        <td>Physics</td>
                        <td>Sports</td>
                    </tr>

                    <tr>
                        <th class="table-secondary">Friday</th>
                        <td>Mathematics</td>
                        <td>Digital Electronics</td>
                        <td>Python Programming</td>
                        <td>Web Technology</td>
                        <td colspan="2" class="table-info">Project Work</td>
                    </tr>
                </tbody>

            </table>
        </div>

        <!-- Note -->
        <div class="alert alert-info mt-4 text-center">
            <strong>Note:</strong> Please follow the timetable regularly.
        </div>

    </div>

    <!-- Footer -->
    <footer class="bg-primary text-white text-center py-3">
        <p class="mb-1">Designed by <strong>Mohamed Sameer B</strong></p>
        <small>Department of AIML | CAMU Schedule</small>
    </footer>

    <!-- Bootstrap JavaScript -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js">
    </script>

</body>
</html>
```

## OUTPUT:
![alt text](<Screenshot 2026-12-10 212245.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
