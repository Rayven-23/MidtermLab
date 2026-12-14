

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rayven Calma | My Portfolio</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #100b1c;
            color: white;
        }

        /* HEADER */
        header {
            background-color: #241438;
            padding: 25px;
            text-align: center;
        }

        header h1 {
            color: #c99aff;
            margin-bottom: 10px;
        }

        nav {
            margin-top: 18px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 12px;
            font-size: 14px;
            display: inline-block;
            transition: color 0.3s ease;
        }

        nav a:hover {
            color: #c99aff;
        }

        /* HOME */
        .home {
            min-height: 400px;
            padding: 100px 10%;
            text-align: center;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .home h2 {
            color: #c99aff;
            font-size: 45px;
            margin-bottom: 20px;
        }

        .home p {
            color: #ddd;
            line-height: 1.8;
            max-width: 650px;
        }

        .home a {
            display: inline-block;
            margin-top: 25px;
            padding: 13px 25px;
            background-color: #813fc0;
            color: white;
            text-decoration: none;
            border-radius: 5px;
            transition: background-color 0.3s ease,
                        transform 0.3s ease;
        }

        .home a:hover {
            background-color: #a66bd8;
            transform: translateY(-4px);
        }

        /* SECTIONS */
        section {
            padding: 65px 10%;
            scroll-margin-top: 20px;
        }

        section h2 {
            text-align: center;
            color: #c99aff;
            margin-bottom: 35px;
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
            transition: background-color 0.3s ease;
        }

        .about:hover {
            background-color: #2a1c40;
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
            transition: transform 0.3s ease,
                        background-color 0.3s ease;
        }

        .learning p:hover {
            transform: translateX(8px);
            background-color: #382052;
        }

        /* TASK CARDS */
        .cards {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 25px;
        }

        .card {
            background-color: #241438;
            padding: 28px;
            width: 250px;
            border-radius: 8px;
            border: 1px solid #593779;
            transition: transform 0.3s ease,
                        border-color 0.3s ease,
                        box-shadow 0.3s ease;
        }

        .card:hover {
            transform: translateY(-8px);
            border-color: #c99aff;
            box-shadow: 0 8px 20px rgba(166, 107, 216, 0.2);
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
            display: inline-block;
            color: white;
            background-color: #813fc0;
            padding: 10px 18px;
            border-radius: 5px;
            text-decoration: none;
            transition: background-color 0.3s ease,
                        transform 0.3s ease;
        }

        .card a:hover {
            background-color: #a66bd8;
            transform: translateY(-3px);
        }

        /* CONTACT */
        .contact {
            text-align: center;
            line-height: 2.2;
        }

        .contact a {
            color: #c99aff;
            text-decoration: none;
            transition: color 0.3s ease;
        }

        .contact a:hover {
            color: white;
        }

        /* FOOTER */
        footer {
            background-color: #241438;
            text-align: center;
            padding: 22px;
            color: #aaa;
        }

        /* MOBILE */
        @media screen and (max-width: 700px) {
            .home h2 {
                font-size: 32px;
            }

            nav a {
                margin: 7px;
            }

            section {
                padding: 45px 7%;
            }

            .card {
                width: 100%;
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
        <h2>Welcome to My Portfolio!</h2>

        <p>
            Hello! I am Rayven Calma. This website showcases my academic
            activities, laboratory tasks, projects, and learning
            experiences throughout my studies.
        </p>

        <a href="#about">Learn More</a>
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
                <p>My first laboratory activity and output.</p>
                <a href="LabTask1rayvencalma.pdf" target="_blank">View Task</a>
            </div>

            <div class="card">
                <h3>Laboratory Task 2</h3>
                <p>My second laboratory activity and output.</p>
                <a href="LabTask_2.pdf" target="_blank">View Task</a>
            </div>

            <div class="card">
                <h3>Laboratory Task 3</h3>
                <p>My third laboratory activity and programming output.</p>
                <a href="Student.java" target="_blank">View Task</a>
            </div>

            <div class="card">
                <h3>Laboratory Task 4</h3>
                <p>My fourth laboratory activity and programming output.</p>
                <a href="Lab Task 4_Rayven.pdf" target="_blank">View Task</a>
            </div>

        </div>
    </section>

    <!-- FINAL TASKS -->
    <section id="final">
        <h2>Final Laboratory Tasks</h2>

        <div class="cards">
            <div class="card">
                <h3>Coming Soon</h3>
                <p>New laboratory activities and outputs will be added here soon.</p>
            </div>
        </div>
    </section>


    <!-- CONTACT -->
    <section id="contact">
        <h2>Contact Me</h2>

        <div class="contact">
            <p>
                Email:
                <a href="mailto:calmarp@students.nu-clark.edu.ph">
                    calmarp@students.nu-clark.edu.ph
                </a>
            </p>

            <p>
                GitHub:
                <a href="https://github.com/Rayven-23" target="_blank">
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
