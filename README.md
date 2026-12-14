



<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rayven Calma | Digital Portfolio</title>

<style>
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

/* BACKGROUND GLOW */
body::before {
    content: "";
    position: fixed;
    width: 450px;
    height: 450px;
    background: #7928ca;
    filter: blur(180px);
    opacity: 0.25;
    top: -100px;
    left: -100px;
    z-index: -1;
}

body::after {
    content: "";
    position: fixed;
    width: 450px;
    height: 450px;
    background: #263cff;
    filter: blur(180px);
    opacity: 0.2;
    bottom: -100px;
    right: -100px;
    z-index: -1;
}

/* NAVIGATION */
nav {
    width: 100%;
    padding: 22px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: fixed;
    top: 0;
    left: 0;
    z-index: 1000;
    background: rgba(8, 8, 14, 0.85);
    backdrop-filter: blur(15px);
    border-bottom: 1px solid rgba(255,255,255,0.08);
}

.logo {
    font-size: 22px;
    font-weight: bold;
    color: #b983ff;
    letter-spacing: 2px;
}

nav ul {
    display: flex;
    gap: 28px;
    list-style: none;
}

nav a {
    color: white;
    text-decoration: none;
    font-size: 14px;
    transition: 0.3s;
}

nav a:hover {
    color: #bd8cff;
}

/* HERO */
.hero {
    min-height: 100vh;
    padding: 130px 10% 70px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 50px;
}

.hero-text {
    max-width: 650px;
}

.hero-text h3 {
    color: #b983ff;
    letter-spacing: 4px;
    margin-bottom: 20px;
}

.hero-text h1 {
    font-size: clamp(45px, 7vw, 85px);
    line-height: 1.1;
    margin-bottom: 20px;
    background: linear-gradient(90deg, #ffffff, #b983ff, #6d8cff);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

.hero-text p {
    color: #b8b8c8;
    font-size: 17px;
    line-height: 1.8;
    margin-bottom: 30px;
}

.hero-button {
    display: inline-block;
    padding: 14px 28px;
    background: linear-gradient(90deg, #7928ca, #4b5cff);
    color: white;
    text-decoration: none;
    border-radius: 30px;
    transition: 0.3s;
    box-shadow: 0 0 20px rgba(121,40,202,0.4);
}

.hero-button:hover {
    transform: translateY(-5px);
    box-shadow: 0 0 30px rgba(121,40,202,0.8);
}

/* PROFILE IMAGE */
.profile-box {
    width: 330px;
    height: 400px;
    flex-shrink: 0;
    border: 2px solid #a66cff;
    border-radius: 25px;
    overflow: hidden;
    box-shadow: 0 0 35px rgba(121,40,202,0.4);
    transition: 0.4s;
}

.profile-box:hover {
    transform: scale(1.04);
    box-shadow: 0 0 55px rgba(121,40,202,0.7);
}

.profile-box img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.profile-placeholder {
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: #aaa;
    background: linear-gradient(135deg, #211438, #11182f);
    padding: 20px;
}

/* SECTIONS */
section {
    padding: 100px 10%;
}

.section-title {
    text-align: center;
    font-size: 38px;
    margin-bottom: 50px;
    color: #c59aff;
}

.section-description {
    color: #b8b8c8;
    text-align: center;
    line-height: 1.8;
    max-width: 800px;
    margin: 0 auto;
}

/* ABOUT */
.about-container {
    max-width: 850px;
    margin: auto;
    padding: 35px;
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(185,131,255,0.2);
    border-radius: 20px;
    line-height: 1.9;
    color: #c5c5d0;
    text-align: center;
}

/* LEARNING */
.learning-list {
    max-width: 800px;
    margin: auto;
}

.learning-item {
    padding: 22px;
    margin-bottom: 18px;
    background: rgba(255,255,255,0.04);
    border-left: 4px solid #9b59ff;
    border-radius: 10px;
    transition: 0.3s;
    color: #ddd;
}

.learning-item:hover {
    transform: translateX(10px);
    background: rgba(155,89,255,0.12);
}

/* TASK CARDS */
.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: 25px;
}

.card {
    padding: 30px;
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(185,131,255,0.2);
    border-radius: 18px;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-10px);
    border-color: #b983ff;
    box-shadow: 0 10px 30px rgba(121,40,202,0.2);
}

.card h3 {
    color: #c59aff;
    margin-bottom: 15px;
}

.card p {
    color: #aaa;
    line-height: 1.6;
    margin-bottom: 20px;
}

.card a {
    color: #b983ff;
    text-decoration: none;
    font-weight: bold;
}

.card a:hover {
    color: white;
}

/* CONTACT */
.contact-box {
    text-align: center;
    line-height: 2.2;
    color: #c5c5d0;
}

.contact-box a {
    color: #bd8cff;
    text-decoration: none;
}

/* FOOTER */
footer {
    padding: 25px;
    text-align: center;
    color: #777;
    border-top: 1px solid rgba(255,255,255,0.08);
}

/* PARTICLES */
.particle {
    position: fixed;
    width: 4px;
    height: 4px;
    background: #b983ff;
    border-radius: 50%;
    opacity: 0.5;
    pointer-events: none;
    z-index: -1;
    animation: float 8s infinite ease-in-out;
}

@keyframes float {
    0%, 100% {
        transform: translateY(0);
        opacity: 0.2;
    }
    50% {
        transform: translateY(-80px);
        opacity: 0.8;
    }
}

/* MOBILE */
@media (max-width: 800px) {
    nav {
        padding: 18px 5%;
        flex-wrap: wrap;
        gap: 15px;
    }

    nav ul {
        gap: 12px;
        flex-wrap: wrap;
    }

    nav a {
        font-size: 12px;
    }

    .hero {
        flex-direction: column-reverse;
        text-align: center;
        padding-top: 150px;
    }

    .profile-box {
        width: 260px;
        height: 310px;
    }

    section {
        padding: 75px 7%;
    }
}
</style>
</head>

<body>

<nav>
    <div class="logo">RAYVEN.</div>
    <ul>
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#learning">Learning</a></li>
        <li><a href="#midterm">Midterm</a></li>
        <li><a href="#final">Final</a></li>
        <li><a href="#contact">Contact</a></li>
    </ul>
</nav>

<!-- HOME -->
<section class="hero" id="home">

    <div class="hero-text">
        <h3>WELCOME TO MY DIGITAL PORTFOLIO</h3>
        <h1>RAYVEN<br>CALMA</h1>
        <p>
            Welcome to my personal digital portfolio.
            Explore my activities, laboratory tasks, learning experiences,
            and achievements throughout my academic journey.
        </p>
        <a href="#about" class="hero-button">Explore Portfolio</a>
    </div>

    <div class="profile-box">
        <!-- Change profile.jpg to your actual image filename -->
        <img src="profile.jpg" alt="Rayven Calma"
             onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';">

        <div class="profile-placeholder" style="display:none;">
            Add your picture here<br>
            Upload profile.jpg to your repository
        </div>
    </div>

</section>

<!-- ABOUT -->
<section id="about">
    <h2 class="section-title">About Me</h2>

    <div class="about-container">
        <p>
            Hello! I am Rayven Calma. This digital portfolio showcases
            my academic journey, personal development, and experiences
            as a student. It contains my laboratory activities,
            projects, and the knowledge I have gained throughout
            my studies.
        </p>
    </div>
</section>

<!-- LEARNING -->
<section id="learning">
    <h2 class="section-title">My Learning Journey</h2>

    <p class="section-description">
        These are some of the lessons and skills I developed
        throughout my learning experience.
    </p>

    <br><br>

    <div class="learning-list">
        <div class="learning-item">
            Learning how to create and structure web pages using HTML.
        </div>

        <div class="learning-item">
            Understanding how CSS improves the design and appearance
            of a website.
        </div>

        <div class="learning-item">
            Developing interactive web elements using JavaScript.
        </div>

        <div class="learning-item">
            Improving my problem-solving and programming skills
            through laboratory activities.
        </div>

        <div class="learning-item">
            Applying creativity and technical knowledge in creating
            my own digital portfolio.
        </div>
    </div>
</section>

<!-- MIDTERM TASKS -->
<section id="midterm">
    <h2 class="section-title">Midterm Laboratory Tasks</h2>

    <div class="cards">

        <div class="card">
            <h3>Laboratory Task 1</h3>
            <p>My first laboratory activity and programming output.</p>
            <a href="LabTask1rayvencalma.pdf" target="_blank">
                View Task →
            </a>
        </div>

        <div class="card">
            <h3>Laboratory Task 2</h3>
            <p>My second laboratory activity and programming output.</p>
            <a href="LabTask_2.pdf" target="_blank">
                View Task →
            </a>
        </div>

    </div>
</section>

<!-- FINAL TASKS -->
<section id="final">
    <h2 class="section-title">Final Laboratory Tasks</h2>

    <div class="cards">

        <div class="card">
            <h3>Laboratory Task 3</h3>
            <p>Final laboratory activity and programming output.</p>
            <a href="Student.java" target="_blank">
                View Task →
            </a>
        </div>

        <div class="card">
            <h3>Laboratory Task 4</h3>
            <p>Add your fourth laboratory task description here.</p>
            <a href="#" target="_blank">
                Add Task 4 File →
            </a>
        </div>

    </div>
</section>

<!-- CONTACT -->
<section id="contact">
    <h2 class="section-title">Contact Me</h2>

    <div class="contact-box">
        <p>Email:
            <a href="mailto:calmarp@students.nu-clark.edu.ph">
                calmarp@students.nu-clark.edu.ph
            </a>
        </p>

        <p>GitHub:
            <a href="https://github.com/Rayven-23" target="_blank">
                github.com/Rayven-23
            </a>
        </p>
    </div>
</section>

<footer>
    © 2026 Rayven Calma | Digital Portfolio
</footer>

<script>
/* CREATE FLOATING PARTICLES */
for (let i = 0; i < 45; i++) {
    const particle = document.createElement("div");
    particle.className = "particle";

    particle.style.left = Math.random() * 100 + "vw";
    particle.style.top = Math.random() * 100 + "vh";
    particle.style.animationDelay = Math.random() * 8 + "s";
    particle.style.animationDuration = (5 + Math.random() * 8) + "s";

    document.body.appendChild(particle);
}
</script>

</body>
</html>
