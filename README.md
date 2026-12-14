

<!DOCTYPE html>
<html>
<head>
    <title>Rayven Calma | My Portfolio</title>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #100b1c;
            color: white;
        }

        /* HEADER */
        header {
            background-color: #241438;
            padding: 20px;
            text-align: center;
        }

        header h1 {
            color: #c99aff;
            margin-bottom: 10px;
        }

        nav {
            margin-top: 15px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 10px;
            font-size: 14px;
        }

        nav a:hover {
            color: #c99aff;
        }

        /* HOME */
        .home {
            min-height: 450px;
            padding: 70px 10%;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 30px;
        }

        .home-text {
            max-width: 600px;
        }

        .home-text h2 {
            font-size: 45px;
            color: #c99aff;
            margin-bottom: 15px;
        }

        .home-text p {
            line-height: 1.8;
            color: #ddd;
        }

        .home-text a {
            display: inline-block;
            margin-top: 20px;
            padding: 12px 22px;
            background-color: #813fc0;
            color: white;
            text-decoration: none;
            border-radius: 5px;
        }

        .home-text a:hover {
            background-color: #a66bd8;
        }

        /* PROFILE */
        .profile {
            width: 280px;
            height: 330px;
            border: 3px solid #a66bd8;
            border-radius: 10px;
            overflow: hidden;
            flex-shrink: 0;
        }

        .profile img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        /* SECTIONS */
        section {
            padding: 60px 10%;
        }

        section h2 {
            text-align: center;
            color: #c99aff;
            margin-bottom: 30px;
            font-size: 30px;
        }

        /* ABOUT */
        .about {
            background-color: #1b1429;
            text-align: center;
            line-height: 1.8;
            padding: 30px;
            border-radius: 10px;
            color: #ddd;
        }

        /* LEARNING */
        .learning {
            max-width: 800px;
            margin: auto;
        }

        .learning p {
            background-color: #241438;
            padding: 18px;
            margin-bottom: 12px;
            border-left: 4px solid #a66bd8;
            border-radius: 5px;
        }

        /* TASKS */
        .cards {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 20px;
        }

        .card {
            background-color: #241438;
            padding: 25px;
            width: 250px;
            border-radius: 8px;
            border: 1px solid #593779;
        }

        .card h3 {
            color: #c99aff;
            margin-bottom: 15px;
        }

        .card p {
            color: #ddd;
            line-height: 1.6;
            margin-bottom: 20px;
        }

        .card a {
            color: #c99aff;
            text-decoration: none;
        }

        .card a:hover {
            color: white;
        }

        /* CONTACT */
        .contact {
            text-align: center;
            line-height: 2;
        }

        .contact a {
            color: #c99aff;
            text-decoration: none;
        }

        /* FOOTER */
        footer {
            background-color: #241438;
            text-align: center;
            padding: 20px;
            color: #aaa;
        }

        /* MOBILE */
        @media screen and (max-width: 700px) {
            .home {
                flex-direction: column-reverse;
                text-align: center;
            }

            .home-text h2 {
                font-size: 35px;
            }

            nav a {
                display: inline-block;
                margin: 5px;
            }

            .profile {
                width: 230px;
                height: 280px;
            }

            section {
                padding: 45px 7%;
            }
        }
    </style>
</head>

<body>

    <!-- HEADER -->
    <header>
        <h1>RAYVEN CALMA</h1>
        <p>My Personal Digital Portfolio</p>

        <nav>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#learning">Learning</a>
            <a href="#midterm">Midterm</a>
            <a href="#final">Final</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <!-- HOME -->
    <div class="home" id="home">

        <div class="home-text">
            <h2>Welcome to My Portfolio!</h2>

            <p>
                Hello! I am Rayven Calma. This website showcases
                my academic activities, laboratory tasks, projects,
                and learning experiences throughout my studies.
            </p>

            <a href="#about">Learn More</a>
        </div>

        <div class="profile">
            <img src="profile.jpg" alt="My Profile Picture">
        </div>

    </div>

    <!-- ABOUT -->
    <section id="about">
        <h2>About Me</h2>

        <div class="about">
            Hello! I am Rayven Calma. I created this digital portfolio
            to showcase my activities, projects, and progress as a
            student. This portfolio contains my academic work and
            the skills I have developed throughout my learning journey.
        </div>
    </section>

    <!-- LEARNING -->
    <section id="learning">
        <h2>My Learning Journey</h2>

        <div class="learning">
            <p>Learning the basics of HTML and website structure.</p>
            <p>Understanding CSS and how to design web pages.</p>
            <p>Developing programming and problem-solving skills.</p>
            <p>Creating and organizing website content.</p>
            <p>Applying what I learned through laboratory activities.</p>
        </div>
    </section>

    <!-- MIDTERM TASKS -->
    <section id="midterm">
        <h2>Midterm Laboratory Tasks</h2>

        <div class="cards">

            <div class="card">
                <h3>Laboratory Task 1</h3>
                <p>My first laboratory activity.</p>
                <a href="LabTask1rayvencalma.pdf">View Task</a>
            </div>

            <div class="card">
                <h3>Laboratory Task 2</h3>
                <p>My second laboratory activity.</p>
                <a href="LabTask_2.pdf">View Task</a>
            </div>

        </div>
    </section>

    <!-- FINAL TASKS -->
    <section id="final">
        <h2>Final Laboratory Tasks</h2>

        <div class="cards">

            <div class="card">
                <h3>Laboratory Task 3</h3>
                <p>My third laboratory activity.</p>
                <a href="Student.java">View Task</a>
            </div>

            <div class="card">
                <h3>Laboratory Task 4</h3>
                <p>My fourth laboratory activity.</p>
                <a href="#">Add Task File</a>
            </div>

        </div>
    </section>

    <!-- CONTACT -->
    <section id="contact">
        <h2>Contact Me</h2>

        <div class="contact">
            <p>Email:
                <a href="mailto:calmarp@students.nu-clark.edu.ph">
                    calmarp@students.nu-clark.edu.ph
                </a>
            </p>

            <p>GitHub:
                <a href="https://github.com/Rayven-23">
                    Rayven-23
                </a>
            </p>
        </div>
    </section>

    <!-- FOOTER -->
    <footer>
        <p>© 2026 Rayven Calma | My Digital Portfolio</p>
    </footer>

</body>
</html>
