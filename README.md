
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rayven Calma | Digital Portfolio</title>

<style>
/* GENERAL */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    background: #08080e;
    color: white;
    font-family: Arial, sans-serif;
    overflow-x: hidden;
}

/* BACKGROUND EFFECT */
body::before {
    content: "";
    position: fixed;
    width: 450px;
    height: 450px;
    background: #713cff;
    filter: blur(180px);
    opacity: 0.18;
    top: -150px;
    left: -100px;
    z-index: -1;
    pointer-events: none;
}

body::after {
    content: "";
    position: fixed;
    width: 400px;
    height: 400px;
    background: #2768ff;
    filter: blur(180px);
    opacity: 0.13;
    bottom: -150px;
    right: -100px;
    z-index: -1;
    pointer-events: none;
}

/* NAVIGATION */
nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px 8%;
    background: rgba(8, 8, 14, 0.85);
    backdrop-filter: blur(15px);
    position: sticky;
    top: 0;
    z-index: 100;
    border-bottom: 1px solid rgba(160, 130, 255, 0.2);
}

.logo {
    font-size: 22px;
    font-weight: bold;
    color: #a88aff;
    letter-spacing: 2px;
}

.nav-links {
    display: flex;
    gap: 30px;
}

nav a {
    color: #ddd;
    text-decoration: none;
    font-size: 15px;
    transition: 0.3s;
}

nav a:hover {
    color: #a88aff;
}

/* HOME */
.home {
    min-height: 650px;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 100px 8%;
}

.hero {
    max-width: 850px;
    animation: appear 1.2s ease;
}

.hero .small-title {
    color: #a88aff;
    letter-spacing: 5px;
    font-size: 13px;
    margin-bottom: 25px;
}

.hero h1 {
    font-size: 65px;
    font-weight: 800;
    margin-bottom: 20px;
    background: linear-gradient(90deg, #ffffff, #a88aff, #ffffff);
    background-size: 200%;
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    animation: gradientMove 5s linear infinite;
}

.hero h2 {
    font-size: 25px;
    color: #c5b4ff;
    margin-bottom: 20px;
}

.hero p {
    color: #aaa9b8;
    font-size: 17px;
    line-height: 1.8;
    max-width: 650px;
    margin: auto;
}

/* HERO BUTTONS */
.hero-buttons {
    margin-top: 35px;
    display: flex;
    justify-content: center;
    gap: 15px;
    flex-wrap: wrap;
}

.hero-buttons a {
    padding: 13px 25px;
    border-radius: 30px;
    text-decoration: none;
    color: white;
    border: 1px solid #8b6cff;
    transition: 0.3s;
}

.hero-buttons a:hover {
    background: #8b6cff;
    box-shadow: 0 0 25px rgba(139,108,255,0.5);
    transform: translateY(-4px);
}

/* GENERAL SECTIONS */
section {
    padding: 90px 8%;
    text-align: center;
}

.section-label {
    color: #a88aff;
    letter-spacing: 4px;
    font-size: 12px;
    margin-bottom: 15px;
}

section h2 {
    font-size: 38px;
    margin-bottom: 25px;
    color: white;
}

.section-description {
    max-width: 700px;
    margin: auto;
    color: #aaa9b8;
    line-height: 1.8;
    font-size: 16px;
}

/* ABOUT SECTION */
.about-container {
    max-width: 850px;
    margin: 35px auto 0;
    padding: 40px;
    border: 1px solid rgba(168,138,255,0.3);
    border-radius: 20px;
    background: rgba(255,255,255,0.035);
    backdrop-filter: blur(10px);
    transition: 0.4s;
}

.about-container:hover {
    border-color: #a88aff;
    box-shadow: 0 0 30px rgba(139,108,255,0.12);
    transform: translateY(-5px);
}

.about-container p {
    color: #c2c0d0;
    line-height: 2;
    font-size: 16px;
}

/* ABOUT DETAILS */
.details {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 15px;
    margin-top: 25px;
}

.detail {
    padding: 12px 20px;
    border-radius: 30px;
    background: rgba(139,108,255,0.1);
    border: 1px solid rgba(168,138,255,0.3);
    color: #c5b4ff;
    font-size: 13px;
}

/* LABORATORY TASKS */
.task-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
    margin-top: 45px;
}

.task-card {
    width: 300px;
    min-height: 250px;
    padding: 30px;
    text-align: left;
    border-radius: 20px;
    background: linear-gradient(
        145deg,
        rgba(35,30,55,0.9),
        rgba(15,15,25,0.95)
    );
    border: 1px solid rgba(168,138,255,0.25);
    position: relative;
    overflow: hidden;
    transition: 0.4s;
}

.task-card::before {
    content: "";
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 3px;
    background: linear-gradient(
        90deg,
        transparent,
        #a88aff,
        transparent
    );
    transition: 0.5s;
}

.task-card:hover::before {
    left: 100%;
}

.task-card:hover {
    transform: translateY(-12px);
    border-color: #a88aff;
    box-shadow: 0 15px 40px rgba(139,108,255,0.15);
}

.task-number {
    font-size: 45px;
    font-weight: bold;
    color: rgba(168,138,255,0.35);
    margin-bottom: 15px;
}

.task-card h3 {
    color: #c5b4ff;
    font-size: 20px;
    margin-bottom: 15px;
}

.task-card p {
    color: #aaa9b8;
    font-size: 14px;
    line-height: 1.7;
    min-height: 45px;
}

.task-card a {
    display: inline-block;
    margin-top: 20px;
    padding: 10px 20px;
    border: 1px solid #8b6cff;
    border-radius: 25px;
    text-decoration: none;
    color: white;
    font-size: 13px;
    transition: 0.3s;
}

.task-card a:hover {
    background: #8b6cff;
    box-shadow: 0 0 20px rgba(139,108,255,0.4);
}

/* CONTACT */
.contact-container {
    max-width: 700px;
    margin: 40px auto 0;
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 20px;
}

.contact-card {
    width: 290px;
    padding: 25px;
    border-radius: 15px;
    border: 1px solid rgba(168,138,255,0.3);
    background: rgba(255,255,255,0.035);
    transition: 0.3s;
}

.contact-card:hover {
    transform: translateY(-7px);
    border-color: #a88aff;
}

.contact-card h3 {
    color: #a88aff;
    margin-bottom: 12px;
}

.contact-card a {
    color: #d0c6ff;
    text-decoration: none;
    font-size: 14px;
    overflow-wrap: anywhere;
}

.contact-card a:hover {
    color: white;
}

/* QUOTE */
.quote {
    padding: 70px 8%;
    text-align: center;
}

.quote p {
    font-size: 19px;
    color: #c5b4ff;
    font-style: italic;
    letter-spacing: 1px;
}

/* FOOTER */
footer {
    text-align: center;
    padding: 30px;
    border-top: 1px solid rgba(168,138,255,0.2);
    color: #77758a;
    background: rgba(8,8,14,0.8);
    font-size: 13px;
}

/* ANIMATIONS */
@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(35px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes gradientMove {
    0% {
        background-position: 0%;
    }
    100% {
        background-position: 200%;
    }
}

/* SCROLLING */
html {
    scroll-padding-top: 85px;
}

/* MOBILE */
@media(max-width: 750px) {
    nav {
        flex-direction: column;
        gap: 18px;
    }

    .nav-links {
        justify-content: center;
        flex-wrap: wrap;
        gap: 18px;
    }

    .hero h1 {
        font-size: 42px;
    }

    .hero h2 {
        font-size: 20px;
    }

    section {
        padding: 65px 6%;
    }

    section h2 {
        font-size: 30px;
    }

    .task-card {
        width: 100%;
        max-width: 350px;
    }

    .about-container {
        padding: 25px;
    }
}
</style>
</head>

<body>

<!-- NAVIGATION -->
<nav>
    <div class="logo">RAYVEN.</div>

    <div class="nav-links">
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#tasks">Laboratory Tasks</a>
        <a href="#contact">Contact</a>
    </div>
</nav>

<!-- HOME -->
<section class="home" id="home">
    <div class="hero">
        <div class="small-title">WELCOME TO MY DIGITAL WORLD</div>

        <h1>RAYVEN CALMA</h1>

        <h2>Welcome to My GitHub Profile</h2>

        <p>
            Dream Big | Stay Creative | Learning Something New Every Day.
            Explore my digital portfolio and discover my programming
            activities, laboratory tasks, and learning journey.
        </p>

        <div class="hero-buttons">
            <a href="#tasks">Explore My Tasks</a>
            <a href="#about">About Me</a>
        </div>
    </div>
</section>

<!-- ABOUT -->
<section id="about">
    <div class="section-label">GET TO KNOW ME</div>

    <h2>About Me</h2>

    <p class="section-description">
        A little introduction about myself and my journey in the world of technology.
    </p>

    <div class="about-container">
        <p>
            Hello! I'm <strong>Rayven Calma</strong>, and welcome to my digital
            portfolio. I enjoy learning new things and exploring the world
            of programming and technology. I am always looking for
            opportunities to improve my skills, gain knowledge, and develop
            my creativity through different activities and projects.
            This portfolio showcases my learning progress and laboratory tasks.
        </p>

        <div class="details">
            <div class="detail">Programming</div>
            <div class="detail">Technology</div>
            <div class="detail">Creative Learning</div>
            <div class="detail">Continuous Improvement</div>
        </div>
    </div>
</section>

<!-- LABORATORY TASKS -->
<section id="tasks">
    <div class="section-label">MY WORK AND ACTIVITIES</div>

    <h2>Laboratory Tasks</h2>

    <p class="section-description">
        Here are some of my programming laboratory activities and outputs.
        Click the buttons to view the files.
    </p>

    <div class="task-container">

        <!-- TASK 1 -->
        <div class="task-card">
            <div class="task-number">01</div>

            <h3>Laboratory Task 1</h3>

            <p>
                Using 2 Dimensional Arrays.
                An activity focused on understanding and applying
                two-dimensional arrays in programming.
            </p>

            <a href="LabTask1rayvencalma.pdf" target="_blank">
                View Task
            </a>
        </div>

        <!-- TASK 2 -->
        <div class="task-card">
            <div class="task-number">02</div>

            <h3>Laboratory Task 2</h3>

            <p>
                Using 3 Dimensional Arrays.
                An activity that explores the use of three-dimensional
                arrays and their applications.
            </p>

            <a href="LabTask_2.pdf" target="_blank">
                View Task
            </a>
        </div>

        <!-- TASK 3 -->
        <div class="task-card">
            <div class="task-number">03</div>

            <h3>Laboratory Task 3</h3>

            <p>
                Student Java Program.
                A programming activity demonstrating the use of
                Java through a student-related program.
            </p>

            <a href="Student.java" target="_blank">
                View Task
            </a>
        </div>

    </div>
</section>

<!-- CONTACT -->
<section id="contact">
    <div class="section-label">LET'S CONNECT</div>

    <h2>Contact Me</h2>

    <p class="section-description">
        Feel free to reach out or visit my GitHub profile.
    </p>

    <div class="contact-container">

        <div class="contact-card">
            <h3>Email</h3>

            <a href="mailto:calmarp@students.nu-clark.edu.ph">
                calmarp@students.nu-clark.edu.ph
            </a>
        </div>

        <div class="contact-card">
            <h3>GitHub</h3>

            <a href="https://github.com/yourusername" target="_blank">
                Visit My GitHub Profile
            </a>
        </div>

    </div>
</section>

<!-- QUOTE -->
<div class="quote">
    <p>
        "Keep learning, keep growing, and never stop dreaming."
    </p>
</div>

<!-- FOOTER -->
<footer>
    © 2026 Rayven Calma | Digital Portfolio
    <br><br>
    Designed with creativity and passion.
</footer>

</body>
</html>


