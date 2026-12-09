# Ex08 CAMU Schedule using Bootstrap
## Date: 30/11/26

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
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dribbble Clone</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

    <!-- Navigation Bar -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark py-3">
        <div class="container">
            <a class="navbar-brand fw-bold fst-italic fs-3" href="#">dribbble</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbar">
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse" id="navbar">
                <ul class="navbar-nav me-auto">
                    <li class="nav-item"><a class="nav-link active" href="#">Inspiration</a></li>
                    <li class="nav-item"><a class="nav-link" href="#">Find Work</a></li>
                    <li class="nav-item"><a class="nav-link" href="#">Learn Design</a></li>
                    <li class="nav-item"><a class="nav-link" href="#">Go Pro</a></li>
                </ul>
                <a href="#" class="nav-link text-white">Sign In</a>
                <a href="#" class="nav-link text-white">Sign Up</a>
            </div>
        </div>
    </nav>

    <!-- Headline Banner -->
    <section class="text-bg-secondary py-5 text-center">
        <div class="container">
            <h1 class="fw-bold">What are you working on?</h1>
            <p class="fs-5">Dribbble is show and tell for designers.</p>

            <form class="d-flex justify-content-center my-4">
                <input type="text" class="form-control w-50" placeholder="Search">
                <button class="btn btn-light ms-2">Search</button>
            </form>

            <a href="#" class="btn btn-light me-2">Learn more</a>
            <a href="#" class="btn btn-danger">Sign up</a>
        </div>
    </section>

    <!-- Filter Bar -->
    <section class="bg-white border-bottom py-3">
        <div class="container d-flex justify-content-end gap-2">
            <select class="form-select w-auto">
                <option>Popular</option>
                <option>Recent</option>
            </select>
            <select class="form-select w-auto">
                <option>Shots</option>
                <option>Designers</option>
            </select>
            <select class="form-select w-auto">
                <option>Now</option>
                <option>This week</option>
                <option>This month</option>
            </select>
        </div>
    </section>

    <!-- Design Cards -->
    <section class="container my-4">
        <div class="row row-cols-1 row-cols-sm-2 row-cols-lg-4 g-4">

            <script>
                const designers = [
                    ["Famous", "4,044", "14", "290"],
                    ["Balkan Brothers", "2,404", "13", "236"],
                    ["Jan Losert", "3,985", "17", "264"],
                    ["Mattias Johansson", "2,602", "23", "186"],
                    ["Aarav Mehta", "1,841", "6", "158"],
                    ["Sofia Alvarez", "2,179", "4", "158"],
                    ["Liam Chen", "1,872", "8", "148"],
                    ["Priya Nair", "2,167", "9", "134"]
                ];

                designers.forEach((designer, i) => {
                    document.write(`
                        <div class="col">
                            <div class="card border-0 shadow-sm">
                                <div class="p-2">
                                    <img src="https://picsum.photos/seed/shot${i+1}/600/450"
                                         class="img-fluid rounded w-100"
                                         alt="Design shot">

                                    <div class="d-flex justify-content-between small text-secondary mt-2">
                                        <span>🔗</span>
                                        <span>
                                            👁 ${designer[1]}
                                            &nbsp; 💬 ${designer[2]}
                                            &nbsp; ♥ ${designer[3]}
                                        </span>
                                    </div>
                                </div>
                            </div>

                            <div class="d-flex align-items-center gap-2 mt-2">
                                <img src="https://picsum.photos/seed/av${i+1}/40/40"
                                     class="rounded-circle"
                                     width="24" height="24" alt="">

                                <a href="#" class="text-decoration-none fw-semibold">
                                    ${designer[0]}
                                </a>
                            </div>
                        </div>
                    `);
                });
            </script>

        </div>
    </section>

    <!-- Call To Action -->
    <section class="container my-5">
        <div class="bg-dark text-white rounded-3 p-5 text-center">
            <h2 class="fw-bold">Find your next design inspiration</h2>
            <p>Join a community of millions of designers sharing their work.</p>
            <a href="#" class="btn btn-danger btn-lg me-2">Join Dribbble</a>
            <a href="#" class="btn btn-outline-light btn-lg">Explore</a>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-dark text-white text-center py-4">
        <p class="fw-semibold mb-1">HARSH DATTATRAY MORE</p>
        <p class="text-secondary mb-0">Register Number: 26009045</p>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>

## OUTPUT:

<img width="617" height="681" alt="image" src="https://github.com/user-attachments/assets/5cd63af8-5301-4c27-84a3-c1efab028889" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
