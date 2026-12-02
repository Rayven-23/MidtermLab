
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calma | My Digital Portfolio</title>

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

        /* NAVIGATION BAR */
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 22px 8%;
            background: #11091c;
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 1px solid #48236b;
        }

        .logo {
            color: #bd83ff;
            font-size: 24px;
            font-weight: bold;
            text-shadow: 0 0 10px #a855f7;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 30px;
        }

        nav ul li a {
            color: white;
            text-decoration: none;
            font-size: 16px;
            transition: 0.3s;
        }

        nav ul li a:hover {
            color: #bd83ff;
            text-shadow: 0 0 10px #a855f7;
        }

        /* HOME */
        .home {
            min-height: 650px;
            padding: 100px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 40px;
        }

        .home-content {
            max-width: 600px;
        }

        .home-content h3 {
            color: #d6aaff;
            font-size: 22px;
            margin-bottom: 15px;
        }

        .home-content h1 {
            color: #bd83ff;
            font-size: 60px;
            margin-bottom: 20px;
            text-shadow: 0 0 20px #a855f7;
        }

        .home-content h2 {
            font-size: 28px;
            margin-bottom: 20px;
        }

        .home-content p {
            color: #d8c9e8;
            font-size: 18px;
            line-height: 1.8;
            margin-bottom: 30px;
        }

        .home-content button {
            background: #a855f7;
            color: white;
            border: none;
            padding: 14px 30px;
            border-radius: 30px;
            font-size: 16px;
            cursor: pointer;
            transition: 0.3s;
            box-shadow: 0 0 15px #a855f7;
        }

        .home-content button:hover {
            background: #bd83ff;
            transform: scale(1.05);
            box-shadow: 0 0 25px #bd83ff;
        }

        /* PROFILE IMAGE */
        .profile {
            width: 380px;
            flex-shrink: 0;
            text-align: center;
        }

        .profile img {
            width: 100%;
            height: 450px;
            object-fit: cover;
            border: 4px solid #bd83ff;
            border-radius: 25px;
            box-shadow: 0 0 35px #a855f7;
        }

        .profile h3 {
            margin-top: 20px;
            color: #d6aaff;
            font-size: 22px;
        }

        /* GENERAL SECTION */
        section {
            padding: 90px 8%;
            text-align: center;
        }

        .section-title {
            font-size: 38px;
            color: #bd83ff;
            margin-bottom: 20px;
            text-shadow: 0 0 15px #a855f7;
        }

        .section-description {
            color: #d8c9e8;
            font-size: 17px;
            line-height: 1.7;
            max-width: 750px;
            margin: 0 auto;
        }

        /* ABOUT */
        .about {
            background: #11091c;
        }

        /* CARDS */
        .card-container {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 25px;
            margin-top: 45px;
        }

        .card {
            width: 280px;
            padding: 30px 25px;
            background: #171024;
            border: 1px solid #8b4bd1;
            border-radius: 18px;
            box-shadow: 0 0 15px #5b238c;
            transition: 0.4s;
        }

        .card:hover {
            transform: translateY(-12px);
            border-color: #bd83ff;
            box-shadow: 0 0 30px #a855f7;
        }

        .card .number {
            font-size: 35px;
            color: #bd83ff;
            margin-bottom: 15px;
            font-weight: bold;
        }

        .card h3 {
            color: #d6aaff;
            margin-bottom: 15px;
            font-size: 21px;
        }

        .card p {
            color: #d8c9e8;
            font-size: 15px;
            line-height: 1.7;
        }

        /* SKILLS */
        .skills {
            background: #11091c;
        }

        .skill {
            max-width: 600px;
            margin: 25px auto;
            text-align: left;
        }

        .skill p {
            margin-bottom: 10px;
            color: #d6aaff;
        }

        .progress {
            height: 12px;
            background: #30203e;
            border-radius: 20px;
            overflow: hidden;
        }

        .progress-bar {
            height: 100%;
            background: linear-gradient(90deg, #8b4bd1, #d6aaff);
            border-radius: 20px;
        }

        /* CONTACT */
        .contact p {
            margin-top: 15px;
        }

        /* FOOTER */
        footer {
            background: #11091c;
            text-align: center;
            padding: 30px;
            color: #a98bc5;
            border-top: 1px solid #48236b;
        }

        /* MOBILE RESPONSIVE */
        @media (max-width: 850px) {
            nav {
                flex-direction: column;
                gap: 20px;
            }

            nav ul {
                flex-wrap: wrap;
                justify-content: center;
                gap: 15px;
            }

            .home {
                flex-direction: column;
                text-align: center;
                padding: 70px 7%;
            }

            .home-content h1 {
                font-size: 40px;
            }

            .profile {
                width: min(380px, 100%);
            }

            .profile img {
                height: 400px;
            }
        }

        @media (max-width: 480px) {
            .home-content h1 {
                font-size: 32px;
            }

            .home-content h2 {
                font-size: 22px;
            }

            .section-title {
                font-size: 30px;
            }

            section {
                padding: 65px 6%;
            }
        }
    </style>
</head>

<body>

    <!-- NAVIGATION -->
    <nav>
        <div class="logo">CALMA.</div>

        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#learning">Learning</a></li>
            <li><a href="#midterm">Midterm</a></li>
            <li><a href="#final">Final</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <!-- HOME SECTION -->
    <div class="home" id="home">

        <div class="home-content">
            <h3>WELCOME TO MY DIGITAL WORLD</h3>

            <h1>DOMAIN EXPANSION</h1>

            <h2>My Personal Portfolio</h2>

            <p>
                Explore my digital space where creativity,
                knowledge, and learning come together.
                Discover my activities, projects, experiences,
                and achievements throughout my academic journey.
            </p>

            <a href="#about">
                <button>Explore My Portfolio</button>
            </a>
        </div>

        <div class="profile">
            <img
                src="158f0f27-2a6c-42de-9146-f702ac19ffa4.jpg"
                alt="My Profile Picture"
            >

            <h3>MY PERSONAL PORTFOLIO</h3>
        </div>

    </div>

    <!-- ABOUT SECTION -->
    <section class="about" id="about">

        <h2 class="section-title">ABOUT ME</h2>

        <p class="section-description">
            Hello! I am a student who is passionate about
            learning new things, developing skills, and
            exploring technology. This portfolio serves
            as a collection of my academic experiences,
            activities, projects, and personal achievements.
        </p>

    </section>

    <!-- LEARNING SECTION -->
    <section id="learning">

        <h2 class="section-title">MY LEARNING JOURNEY</h2>

        <p class="section-description">
            Every experience is an opportunity to learn.
            Here are some of the things I have developed
            throughout my learning journey.
        </p>

        <div class="card-container">

            <div class="card">
                <div class="number">01</div>
                <h3>Knowledge</h3>
                <p>
                    Learning new concepts, theories,
                    and important lessons from my course.
                </p>
            </div>

            <div class="card">
                <div class="number">02</div>
                <h3>Experience</h3>
                <p>
                    Applying classroom knowledge through
                    practical activities and laboratory tasks.
                </p>
            </div>

            <div class="card">
                <div class="number">03</div>
                <h3>Development</h3>
                <p>
                    Improving my abilities, creativity,
                    problem-solving, and technical skills.
                </p>
            </div>

        </div>

    </section>

    <!-- MIDTERM SECTION -->
    <section class="about" id="midterm">

        <h2 class="section-title">MIDTERM PORTFOLIO</h2>

        <p class="section-description">
            This section contains the activities and
            projects I completed during the midterm period.
        </p>

        <div class="card-container">

            <div class="card">
                <div class="number">01</div>
                <h3>Laboratory Activity 1</h3>
                <p>
                    My first laboratory activity and
                    learning experience.
                </p>
            </div>

            <div class="card">
                <div class="number">02</div>
                <h3>Laboratory Activity 2</h3>
                <p>
                    My second activity demonstrating
                    the skills I learned.
                </p>
            </div>

            <div class="card">
                <div class="number">03</div>
                <h3>Midterm Project</h3>
                <p>
                    A collection of my midterm outputs
                    and completed projects.
                </p>
            </div>

        </div>

    </section>

    <!-- FINAL SECTION -->
    <section id="final">

        <h2 class="section-title">FINAL PORTFOLIO</h2>

        <p class="section-description">
            My final activities showcase the knowledge,
            skills, and experiences I gained throughout
            the entire course.
        </p>

        <div class="card-container">

            <div class="card">
                <div class="number">01</div>
                <h3>Final Activity 1</h3>
                <p>
                    My first final laboratory task.
                </p>
            </div>

            <div class="card">
                <div class="number">02</div>
                <h3>Final Activity 2</h3>
                <p>
                    My second final laboratory task.
                </p>
            </div>

            <div class="card">
                <div class="number">03</div>
                <h3>Final Project</h3>
                <p>
                    My final output and demonstration
                    of the skills I developed.
                </p>
            </div>

        </div>

    </section>

    <!-- SKILLS SECTION -->
    <section class="skills">

        <h2 class="section-title">MY SKILLS</h2>

        <p class="section-description">
            Skills and abilities I continue to develop
            through education and experience.
        </p>

        <div class="skill">
            <p>HTML</p>
            <div class="progress">
                <div class="progress-bar" style="width: 85%;"></div>
            </div>
        </div>

        <div class="skill">
            <p>CSS</p>
            <div class="progress">
                <div class="progress-bar" style="width: 75%;"></div>
            </div>
        </div>

        <div class="skill">
            <p>Problem Solving</p>
            <div class="progress">
                <div class="progress-bar" style="width: 80%;"></div>
            </div>
        </div>

    </section>

    <!-- CONTACT SECTION -->
    <section class="contact" id="contact">

        <h2 class="section-title">THANK YOU!</h2>

        <p class="section-description">
            Thank you for visiting my portfolio!
            This is only the beginning of my journey.
            I will continue learning, improving,
            and expanding my knowledge.
        </p>

    </section>

    <!-- FOOTER -->
    <footer>
        <p>&copy; 2026 Calma | Domain Expansion</p>
        <p>My Digital Portfolio. All Rights Reserved.</p>
    </footer>

</body>
</html>
