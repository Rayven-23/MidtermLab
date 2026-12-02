
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Calma | My Portfolio</title>

    <style>
        /* BASIC DESIGN */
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
            background: #171024;
            padding: 20px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
            font-size: 17px;
        }

        nav a:hover {
            color: #bd83ff;
        }

        /* HOME */
        .home {
            display: flex;
            justify-content: space-around;
            align-items: center;
            padding: 80px 5%;
            min-height: 600px;
            flex-wrap: wrap;
            gap: 30px;
        }

        .home h1 {
            color: #bd83ff;
            font-size: 45px;
            margin-bottom: 15px;
            text-shadow: 0 0 15px #a855f7;
        }

        .home h2 {
            margin-bottom: 15px;
        }

        .home p {
            color: #d8c9e8;
            font-size: 18px;
            line-height: 1.6;
            max-width: 450px;
        }

        /* PROFILE */
        .profile img {
            width: 300px;
            height: 350px;
            object-fit: cover;
            border: 4px solid #bd83ff;
            border-radius: 15px;
            box-shadow: 0 0 20px #a855f7;
        }

        /* SECTIONS */
        section {
            padding: 60px 8%;
            text-align: center;
        }

        section h2 {
            color: #bd83ff;
            font-size: 32px;
            margin-bottom: 20px;
            text-shadow: 0 0 10px #a855f7;
        }

        section p {
            color: #d8c9e8;
            font-size: 17px;
            line-height: 1.6;
        }

        /* CARDS */
        .cards {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
            margin-top: 30px;
        }

        .card {
            background: #171024;
            border: 2px solid #8b4bd1;
            border-radius: 12px;
            padding: 25px;
            width: 250px;
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 0 20px #a855f7;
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
            background: #171024;
            padding: 20px;
            text-align: center;
            color: #a98bc5;
        }

        /* MOBILE */
        @media (max-width: 700px) {

            nav a {
                display: inline-block;
                margin: 8px;
                font-size: 15px;
            }

            .home {
                text-align: center;
            }

            .home h1 {
                font-size: 32px;
            }

            .profile img {
                width: 250px;
                height: 300px;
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

        <div>
            <h1>DOMAIN EXPANSION</h1>

            <h2>Welcome to My Portfolio!</h2>

            <p>
                Welcome to my personal portfolio.
                Explore my learning journey, laboratory
                activities, projects, and achievements.
            </p>
        </div>

        <div class="profile">
            <img src="158f0f27-2a6c-42de-9146-f702ac19ffa4.jpg"
                 alt="My Profile Photo">
        </div>

    </div>

    <!-- ABOUT -->
    <section id="about">

        <h2>About Me</h2>

        <p>
            Hello! I am a student who enjoys learning
            new things and exploring technology.
            This portfolio contains my activities,
            experiences, and achievements.
        </p>

    </section>

    <!-- LEARNING -->
    <section id="learning">

        <h2>My Learning Journey</h2>

        <p>
            Here are some of the things I learned
            throughout this course.
        </p>

        <div class="cards">

            <div class="card">
                <h3>Lessons</h3>
                <p>
                    Different lessons and topics
                    that improved my knowledge.
                </p>
            </div>

            <div class="card">
                <h3>Activities</h3>
                <p>
                    Practical activities that helped
                    me develop new skills.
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

    <!-- MIDTERM -->
    <section id="midterm">

        <h2>Midterm Activities</h2>

        <p>
            These are my activities and projects
            during the midterm period.
        </p>

        <div class="cards">

            <div class="card">
                <h3>Activity 1</h3>
                <p>My first midterm activity.</p>
            </div>

            <div class="card">
                <h3>Activity 2</h3>
                <p>My second midterm activity.</p>
            </div>

            <div class="card">
                <h3>Midterm Project</h3>
                <p>My completed midterm project.</p>
            </div>

        </div>

    </section>

    <!-- FINAL -->
    <section id="final">

        <h2>Final Activities</h2>

        <p>
            These are my activities and projects
            during the final period.
        </p>

        <div class="cards">

            <div class="card">
                <h3>Activity 1</h3>
                <p>My first final activity.</p>
            </div>

            <div class="card">
                <h3>Activity 2</h3>
                <p>My second final activity.</p>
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
    </footer>

</body>
</html>
