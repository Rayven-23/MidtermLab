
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
            gap: 25px;
            padding: 20px 5%;
            position: relative;
            z-index: 10;
            justify-content: center;
            flex-wrap: wrap;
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

        /* HOME SECTION */
        .home {
            min-height: 650px;
            padding: 100px 5%;
            position: relative;
            display: flex;
            align-items: center;
        }

        .hero {
            max-width: 55%;
        }

        .hero h1 {
            font-size: 55px;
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
            line-height: 1.6;
            color: #d8c9e8;
        }

        /* PROFILE PHOTO */
        .profile {
            position: absolute;
            top: 65px;
            right: 4%;
            width: 480px;
            text-align: center;
        }

        .profile img {
            display: block;
            width: 100%;
            height: 550px;
            object-fit: cover;
            background: #171024;
            border: 4px solid #bd83ff;
            border-radius: 18px;
            box-shadow: 0 0 30px #a855f7;
        }

        .profile p {
            color: #ffffff;
            font-size: 20px;
            font-weight: bold;
            margin-top: 15px;
        }

        /* GENERAL SECTIONS */
        section {
            padding: 80px 8%;
            text-align: center;
        }

        section h2 {
            font-size: 35px;
            color: #bd83ff;
            margin-bottom: 25px;
            text-shadow: 0 0 15px #a855f7;
        }

        section p {
            font-size: 18px;
            line-height: 1.7;
            color: #d8c9e8;
        }

        /* TASK CARDS */
        .cards {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 25px;
            margin-top: 30px;
        }

        .card {
            width: 280px;
            min-height: 150px;
            padding: 25px;
            background: #171024;
            border: 2px solid #8b4bd1;
            border-radius: 15px;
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

        /* FOOTER */
        footer {
            text-align: center;
            padding: 25px;
            color: #a98bc5;
        }

        /* MOBILE DISPLAY */
        @media (max-width: 900px) {
            .home {
                min-height: auto;
                padding: 60px 7%;
                flex-direction: column;
                gap: 40px;
            }

            .hero {
                max-width: 100%;
                text-align: center;
            }

            .hero h1 {
                font-size: 38px;
            }

            .profile {
                position: static;
                width: min(480px, 100%);
                margin: 0 auto;
            }

            .profile img {
                height: 450px;
            }

            section {
                padding: 60px 6%;
            }
        }

        @media (max-width: 480px) {
            nav {
                gap: 15px;
            }

            nav a {
                font-size: 15px;
            }

            .hero h1 {
                font-size: 30px;
            }

            .hero h2 {
                font-size: 21px;
            }

            .profile img {
                height: 350px;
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

    <!-- HOME -->
    <div class="home" id="home">

        <div class="hero">
            <h1>DOMAIN EXPANSION</h1>

            <h2>Welcome to My Portfolio!</h2>

            <p>
                Enter my domain and explore my learning journey,
                laboratory activities, and achievements.
            </p>
        </div>

        <!-- PROFILE PHOTO -->
        <div class="profile">
            <img
                src="158f0f27-2a6c-42de-9146-f702ac19ffa4.jpg"
                alt="My Profile Photo"
            >

            <p>MY PERSONAL PORTFOLIO</p>
        </div>

    </div>

    <!-- ABOUT SECTION -->
    <section id="about">
        <h2>About Me</h2>

        <p>
            Hello! Welcome to my personal portfolio.
            This website showcases my background, experiences,
            activities, and achievements throughout my learning journey.
            It represents my progress, creativity, and dedication
            to improving my knowledge and skills.
        </p>
    </section>

    <!-- LEARNING SECTION -->
    <section id="learning">
        <h2>My Learning Journey</h2>

        <p>
            Throughout this course, I gained new knowledge and
            developed different skills through lessons, activities,
            and laboratory exercises.
        </p>

        <div class="cards">

            <div class="card">
                <h3>Lessons</h3>
                <p>
                    Different topics and lessons that helped
                    improve my understanding and knowledge.
                </p>
            </div>

            <div class="card">
                <h3>Activities</h3>
                <p>
                    Practical activities that allowed me to
                    apply what I learned in class.
                </p>
            </div>

            <div class="card">
                <h3>Achievements</h3>
                <p>
                    My progress and accomplishments throughout
                    the learning process.
                </p>
            </div>

        </div>
    </section>

    <!-- MIDTERM SECTION -->
    <section id="midterm">
        <h2>Midterm Activities</h2>

        <p>
            This section contains my midterm laboratory activities,
            projects, exercises, and other academic outputs.
        </p>

        <div class="cards">

            <div class="card">
                <h3>Midterm Activity 1</h3>
                <p>
                    My first midterm laboratory activity.
                </p>
            </div>

            <div class="card">
                <h3>Midterm Activity 2</h3>
                <p>
                    My second midterm laboratory activity.
                </p>
            </div>

            <div class="card">
                <h3>Midterm Project</h3>
                <p>
                    My midterm project and practical application
                    of the lessons.
                </p>
            </div>

        </div>
    </section>

    <!-- FINAL SECTION -->
    <section id="final">
        <h2>Final Activities</h2>

        <p>
            This section showcases my final laboratory activities,
            projects, and accomplishments.
        </p>

        <div class="cards">

            <div class="card">
                <h3>Final Activity 1</h3>
                <p>
                    My first final laboratory activity.
                </p>
            </div>

            <div class="card">
                <h3>Final Activity 2</h3>
                <p>
                    My second final laboratory activity.
                </p>
            </div>

            <div class="card">
                <h3>Final Project</h3>
                <p>
                    My final project demonstrating the knowledge
                    and skills I developed.
                </p>
            </div>

        </div>
    </section>

    <!-- FOOTER -->
    <footer>
        <p>&copy; 2026 Calma | My Personal Portfolio</p>
        <p>DOMAIN EXPANSION - My Learning Journey</p>
    </footer>

</body>
</html>
