
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calma | My Portfolio</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            background: #090510;
            color: white;
            font-family: Arial, sans-serif;
        }

        /* NAVIGATION */
        nav {
            display: flex;
            justify-content: center;
            gap: 30px;
            padding: 20px;
            background: #171024;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-size: 17px;
            transition: 0.3s;
        }

        nav a:hover {
            color: #bd83ff;
            text-shadow: 0 0 10px #a855f7;
        }

        /* HOME */
        .home {
            min-height: 650px;
            padding: 80px 7%;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 40px;
        }

        .hero {
            max-width: 55%;
        }

        .hero h1 {
            font-size: 50px;
            color: #bd83ff;
            text-shadow: 0 0 20px #a855f7;
            margin-bottom: 15px;
        }

        .hero h2 {
            font-size: 25px;
            margin-bottom: 15px;
        }

        .hero p {
            font-size: 18px;
            color: #d8c9e8;
            line-height: 1.7;
        }

        /* PROFILE */
        .profile {
            width: 380px;
            text-align: center;
        }

        .profile img {
            width: 100%;
            height: 450px;
            object-fit: cover;
            border: 4px solid #bd83ff;
            border-radius: 18px;
            box-shadow: 0 0 30px #a855f7;
        }

        .profile p {
            margin-top: 15px;
            font-size: 20px;
            font-weight: bold;
        }

        /* SECTIONS */
        section {
            padding: 75px 8%;
            text-align: center;
        }

        section h2 {
            color: #bd83ff;
            font-size: 35px;
            margin-bottom: 25px;
            text-shadow: 0 0 15px #a855f7;
        }

        section p {
            color: #d8c9e8;
            font-size: 17px;
            line-height: 1.7;
        }

        /* CARDS */
        .cards {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 25px;
            margin-top: 35px;
        }

        .card {
            background: #171024;
            border: 2px solid #8b4bd1;
            border-radius: 15px;
            width: 270px;
            padding: 25px;
            box-shadow: 0 0 15px #5b238c;
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-8px);
            box-shadow: 0 0 25px #a855f7;
        }

        .card h3 {
            color: #d6aaff;
            margin-bottom: 15px;
        }

        .card p {
            font-size: 15px;
        }

        /* ALTERNATE SECTION */
        .dark-section {
            background: #11091c;
        }

        /* FOOTER */
        footer {
            background: #171024;
            text-align: center;
            padding: 25px;
            color: #a98bc5;
        }

        /* MOBILE */
        @media (max-width: 800px) {
            nav {
                flex-wrap: wrap;
                gap: 15px;
            }

            .home {
                flex-direction: column;
                text-align: center;
            }

            .hero {
                max-width: 100%;
            }

            .hero h1 {
                font-size: 36px;
            }

            .profile {
                width: min(380px, 100%);
            }

            .profile img {
                height: 400px;
            }
        }

        @media (max-width: 450px) {
            nav a {
                font-size: 14px;
            }

            .hero h1 {
                font-size: 30px;
            }

            section h2 {
                font-size: 28px;
            }
        }
    </style>
</head>

<body>

    <!-- NAVIGATION -->
    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#learning">Learning</a>
        <a href="#midterm">Midterm</a>
        <a href="#final">Final</a>
    </nav>

    <!-- HOME SECTION -->
    <div class="home" id="home">

        <div class="hero">
            <h1>DOMAIN EXPANSION</h1>

            <h2>Welcome to My Portfolio!</h2>

            <p>
                Enter my domain and explore my learning journey,
                laboratory activities, and achievements.
                Discover my experiences and progress throughout
                this course.
            </p>
        </div>

        <div class="profile">
            <img src="profile.jpg" alt="My Profile Photo">
            <p>MY PERSONAL PORTFOLIO</p>
        </div>

    </div>

    <!-- ABOUT SECTION -->
    <section class="dark-section" id="about">

        <h2>ABOUT ME</h2>

        <p>
            Hello! Welcome to my personal portfolio.
            I am a student who enjoys learning new things,
            exploring technology, and developing new skills.
            This website showcases my activities, projects,
            and achievements.
        </p>

    </section>

    <!-- LEARNING SECTION -->
    <section id="learning">

        <h2>MY LEARNING JOURNEY</h2>

        <p>
            Here are the things I learned and experienced
            throughout this course.
        </p>

        <div class="cards">

            <div class="card">
                <h3>Lessons</h3>
                <p>
                    Different lessons and topics that
                    improved my knowledge.
                </p>
            </div>

            <div class="card">
                <h3>Activities</h3>
                <p>
                    Practical activities that helped me
                    develop my skills.
                </p>
            </div>

            <div class="card">
                <h3>Achievements</h3>
                <p>
                    My progress and accomplishments
                    throughout the course.
                </p>
            </div>

        </div>

    </section>

    <!-- MIDTERM SECTION -->
    <section class="dark-section" id="midterm">

        <h2>MIDTERM ACTIVITIES</h2>

        <p>
            This section contains my midterm activities,
            laboratory exercises, and projects.
        </p>

        <div class="cards">

            <div class="card">
                <h3>Activity 1</h3>
                <p>My first midterm laboratory activity.</p>
            </div>

            <div class="card">
                <h3>Activity 2</h3>
                <p>My second midterm laboratory activity.</p>
            </div>

            <div class="card">
                <h3>Midterm Project</h3>
                <p>My completed midterm project.</p>
            </div>

        </div>

    </section>

    <!-- FINAL SECTION -->
    <section id="final">

        <h2>FINAL ACTIVITIES</h2>

        <p>
            This section showcases my final activities,
            laboratory exercises, and projects.
        </p>

        <div class="cards">

            <div class="card">
                <h3>Activity 1</h3>
                <p>My first final laboratory activity.</p>
            </div>

            <div class="card">
                <h3>Activity 2</h3>
                <p>My second final laboratory activity.</p>
            </div>

            <div class="card">
                <h3>Final Project</h3>
                <p>My completed final project.</p>
            </div>

        </div>

    </section>

    <!-- FOOTER -->
    <footer>
        <p>© 2026 Calma | My Personal Portfolio</p>
        <p>DOMAIN EXPANSION</p>
    </footer>

</body>
</html>
