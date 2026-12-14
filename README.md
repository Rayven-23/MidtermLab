
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rayven Calma | Digital Portfolio</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;600;700;900&family=Poppins:wght@300;400;500;600;700&display=swap');

:root {
    --purple: #a855f7;
    --blue: #6366f1;
    --light: #d8b4fe;
    --background: #070510;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    background: var(--background);
    color: white;
    font-family: 'Poppins', sans-serif;
    overflow-x: hidden;
}

/* ANIMATED BACKGROUND */

.background {
    position: fixed;
    inset: 0;
    z-index: -5;
    background:
        radial-gradient(circle at 20% 20%, rgba(126,34,206,.25), transparent 35%),
        radial-gradient(circle at 80% 70%, rgba(67,56,202,.22), transparent 35%),
        #070510;
}

.grid {
    position: fixed;
    inset: 0;
    z-index: -4;
    background-image:
        linear-gradient(rgba(168,85,247,.07) 1px, transparent 1px),
        linear-gradient(90deg, rgba(168,85,247,.07) 1px, transparent 1px);
    background-size: 50px 50px;
    mask-image: linear-gradient(to bottom, black, transparent 90%);
}

.orb {
    position: fixed;
    width: 350px;
    height: 350px;
    border-radius: 50%;
    filter: blur(100px);
    opacity: .25;
    z-index: -3;
    animation: moveOrb 12s infinite alternate ease-in-out;
}

.orb.one {
    background: #9333ea;
    top: 10%;
    left: -150px;
}

.orb.two {
    background: #4338ca;
    bottom: 0;
    right: -150px;
    animation-delay: 3s;
}

@keyframes moveOrb {
    from { transform: translate(0,0); }
    to { transform: translate(100px,80px); }
}

/* PARTICLES */

.particle {
    position: fixed;
    width: 3px;
    height: 3px;
    background: #d8b4fe;
    border-radius: 50%;
    box-shadow: 0 0 12px #a855f7;
    z-index: -2;
    pointer-events: none;
    animation: rise linear infinite;
}

@keyframes rise {
    from {
        transform: translateY(110vh);
        opacity: 0;
    }
    20% { opacity: .8; }
    to {
        transform: translateY(-10vh);
        opacity: 0;
    }
}

/* NAVBAR */

nav {
    position: fixed;
    top: 0;
    width: 100%;
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: rgba(7,5,16,.8);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid rgba(168,85,247,.2);
    z-index: 1000;
}

.logo {
    font-family: 'Orbitron', sans-serif;
    font-size: 20px;
    font-weight: 900;
    color: var(--light);
    letter-spacing: 3px;
}

nav ul {
    display: flex;
    list-style: none;
    gap: 28px;
}

nav a {
    text-decoration: none;
    color: #ccc;
    font-size: 13px;
    transition: .3s;
}

nav a:hover {
    color: white;
    text-shadow: 0 0 15px var(--purple);
}

/* HERO */

.hero {
    min-height: 100vh;
    padding: 140px 10% 80px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 60px;
}

.hero-content {
    max-width: 650px;
}

.tag {
    display: inline-block;
    color: var(--light);
    border: 1px solid rgba(168,85,247,.5);
    background: rgba(168,85,247,.1);
    padding: 9px 18px;
    border-radius: 30px;
    font-size: 11px;
    letter-spacing: 3px;
    margin-bottom: 25px;
}

.hero h1 {
    font-family: 'Orbitron', sans-serif;
    font-size: clamp(45px, 7vw, 85px);
    line-height: 1.15;
    margin-bottom: 25px;
    background: linear-gradient(90deg, white, #c084fc, #818cf8);
    background-clip: text;
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

.hero h2 {
    font-size: 21px;
    color: #c4b5fd;
    margin-bottom: 18px;
    font-weight: 400;
}

.hero p {
    color: #aaa5bd;
    line-height: 1.9;
    margin-bottom: 32px;
    font-size: 15px;
}

.main-btn {
    display: inline-block;
    padding: 15px 30px;
    color: white;
    text-decoration: none;
    border-radius: 40px;
    background: linear-gradient(100deg, #9333ea, #4f46e5);
    box-shadow: 0 0 25px rgba(147,51,234,.35);
    transition: .3s;
}

.main-btn:hover {
    transform: translateY(-5px);
    box-shadow: 0 0 35px rgba(168,85,247,.7);
}

/* PROFILE */

.profile-area {
    position: relative;
    width: 350px;
    height: 440px;
    flex-shrink: 0;
}

.profile-border {
    position: absolute;
    inset: -10px;
    border: 2px solid transparent;
    border-radius: 30px;
    background: linear-gradient(135deg,#a855f7,#4f46e5,#a855f7) border-box;
    -webkit-mask: linear-gradient(#fff 0 0) padding-box, linear-gradient(#fff 0 0);
    -webkit-mask-composite: xor;
    mask-composite: exclude;
    animation: glow 3s infinite alternate;
}

@keyframes glow {
    from { filter: drop-shadow(0 0 5px #9333ea); }
    to { filter: drop-shadow(0 0 20px #6366f1); }
}

.profile-area img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 25px;
    border: 1px solid rgba(255,255,255,.2);
}

.profile-fallback {
    width: 100%;
    height: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 25px;
    border-radius: 25px;
    background: linear-gradient(135deg,#25113d,#10102a);
    color: #c4b5fd;
}

/* GENERAL SECTIONS */

section {
    padding: 100px 10%;
}

.section-heading {
    text-align: center;
    margin-bottom: 55px;
}

.section-heading span {
    color: var(--purple);
    font-size: 12px;
    letter-spacing: 5px;
}

.section-heading h2 {
    font-family: 'Orbitron', sans-serif;
    font-size: clamp(25px,4vw,38px);
    color: #e9d5ff;
    margin-top: 15px;
}

.section-heading p {
    color: #9993aa;
    margin-top: 15px;
}

/* ABOUT */

.about-card {
    max-width: 900px;
    margin: auto;
    padding: 45px;
    text-align: center;
    line-height: 2;
    color: #bbb5cb;
    background: rgba(255,255,255,.035);
    border: 1px solid rgba(168,85,247,.25);
    border-radius: 25px;
    backdrop-filter: blur(15px);
    transition: .3s;
}

.about-card:hover {
    border-color: #a855f7;
    box-shadow: 0 0 35px rgba(168,85,247,.12);
}

/* LEARNING */

.learning-list {
    max-width: 850px;
    margin: auto;
}

.learning-item {
    display: flex;
    align-items: center;
    gap: 20px;
    padding: 22px 25px;
    margin-bottom: 18px;
    border: 1px solid rgba(168,85,247,.2);
    border-radius: 15px;
    background: rgba(255,255,255,.035);
    color: #ccc5d8;
    transition: .3s;
}

.learning-item:hover {
    transform: translateX(10px);
    border-color: var(--purple);
    background: rgba(168,85,247,.1);
}

.learning-number {
    font-family: 'Orbitron', sans-serif;
    color: #c084fc;
    font-size: 20px;
}

/* TASK CARDS */

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(240px,1fr));
    gap: 25px;
}

.card {
    position: relative;
    padding: 30px;
    min-height: 230px;
    border-radius: 20px;
    background: linear-gradient(145deg,rgba(168,85,247,.1),rgba(255,255,255,.025));
    border: 1px solid rgba(168,85,247,.25);
    transition: .35s;
    overflow: hidden;
}

.card::before {
    content: "";
    position: absolute;
    width: 150px;
    height: 150px;
    background: #9333ea;
    filter: blur(90px);
    opacity: 0;
    right: -50px;
    bottom: -50px;
    transition: .35s;
}

.card:hover {
    transform: translateY(-10px);
    border-color: #c084fc;
    box-shadow: 0 15px 35px rgba(147,51,234,.15);
}

.card:hover::before {
    opacity: .5;
}

.card h3 {
    color: #d8b4fe;
    font-size: 20px;
    margin-bottom: 15px;
}

.card p {
    color: #aaa5bd;
    line-height: 1.8;
    font-size: 13px;
    margin-bottom: 25px;
}

.card a {
    display: inline-block;
    color: white;
    text-decoration: none;
    font-size: 13px;
    padding: 10px 18px;
    border-radius: 25px;
    background: rgba(168,85,247,.2);
    border: 1px solid rgba(168,85,247,.5);
    transition: .3s;
}

.card a:hover {
    background: #9333ea;
}

/* CONTACT */

.contact-card {
    max-width: 700px;
    margin: auto;
    padding: 40px;
    text-align: center;
    border-radius: 25px;
    border: 1px solid rgba(168,85,247,.25);
    background: rgba(255,255,255,.035);
}

.contact-card p {
    color: #bbb5cb;
    margin: 15px 0;
}

.contact-card a {
    color: #c084fc;
    text-decoration: none;
}

/* FOOTER */

footer {
    text-align: center;
    padding: 30px;
    border-top: 1px solid rgba(168,85,247,.2);
    color: #77718a;
    font-size: 12px;
}

/* RESPONSIVE */

@media(max-width:850px) {
    nav {
        flex-direction: column;
        gap: 15px;
    }

    nav ul {
        gap: 13px;
        flex-wrap: wrap;
        justify-content: center;
    }

    nav a {
        font-size: 11px;
    }

    .hero {
        flex-direction: column-reverse;
        text-align: center;
        padding-top: 180px;
    }

    .profile-area {
        width: 270px;
        height: 340px;
    }

    section {
        padding: 80px 7%;
    }
}

@media(max-width:450px) {
    .profile-area {
        width: 230px;
        height: 290px;
    }

    .learning-item {
        font-size: 13px;
    }

    .about-card {
        padding: 25px;
    }
}
</style>
</head>

<body>

<div class="background"></div>
<div class="grid"></div>
<div class="orb one"></div>
<div class="orb two"></div>

<nav>
    <div class="logo">RAYVEN.</div>
    <ul>
        <li><a href="#home">HOME</a></li>
        <li><a href="#about">ABOUT</a></li>
        <li><a href="#learning">LEARNING</a></li>
        <li><a href="#midterm">MIDTERM</a></li>
        <li><a href="#final">FINAL</a></li>
        <li><a href="#contact">CONTACT</a></li>
    </ul>
</nav>

<!-- HOME -->

<section class="hero" id="home">

    <div class="hero-content">
        <div class="tag">MY DIGITAL PORTFOLIO</div>

        <h1>RAYVEN<br>CALMA</h1>

        <h2>Welcome to My Digital World.</h2>

        <p>
            A collection of my academic journey, programming activities,
            laboratory tasks, and learning experiences.
            Explore my work and discover what I have accomplished.
        </p>

        <a href="#about" class="main-btn">EXPLORE PORTFOLIO ↗</a>
    </div>

    <div class="profile-area">
        <div class="profile-border"></div>

        <img src="profile.jpg" alt="Rayven Calma"
        onerror="this.style.display='none';this.nextElementSibling.style.display='flex';">

        <div class="profile-fallback" style="display:none;">
            UPLOAD YOUR PHOTO<br><br>
            Rename your image to profile.jpg
        </div>
    </div>

</section>

<!-- ABOUT -->

<section id="about">
    <div class="section-heading">
        <span>01 / INTRODUCTION</span>
        <h2>ABOUT ME</h2>
        <p>Get to know the person behind this portfolio.</p>
    </div>

    <div class="about-card">
        Hello! I am Rayven Calma. Welcome to my digital portfolio.
        This website represents my academic journey, creativity,
        and development as a student. Through my activities and
        projects, I continue to improve my knowledge, technical
        abilities, and problem-solving skills. This portfolio
        contains my laboratory tasks, learning experiences,
        and accomplishments.
    </div>
</section>

<!-- LEARNING -->

<section id="learning">
    <div class="section-heading">
        <span>02 / DEVELOPMENT</span>
        <h2>MY LEARNING JOURNEY</h2>
        <p>Skills and knowledge gained throughout my studies.</p>
    </div>

    <div class="learning-list">

        <div class="learning-item">
            <div class="learning-number">01</div>
            <div>Understanding the fundamentals of HTML and website structure.</div>
        </div>

        <div class="learning-item">
            <div class="learning-number">02</div>
            <div>Learning CSS to design creative and responsive websites.</div>
        </div>

        <div class="learning-item">
            <div class="learning-number">03</div>
            <div>Exploring JavaScript and interactive website functions.</div>
        </div>

        <div class="learning-item">
            <div class="learning-number">04</div>
            <div>Improving logical thinking and programming problem-solving skills.</div>
        </div>

        <div class="learning-item">
            <div class="learning-number">05</div>
            <div>Applying creativity and technical knowledge through projects.</div>
        </div>

    </div>
</section>

<!-- MIDTERM -->

<section id="midterm">
    <div class="section-heading">
        <span>03 / ACADEMIC WORK</span>
        <h2>MIDTERM LABORATORY TASKS</h2>
        <p>My activities and outputs from the midterm period.</p>
    </div>

    <div class="cards">

        <div class="card">
            <h3>LABORATORY TASK 01</h3>
            <p>My first laboratory activity and programming output.</p>
            <a href="LabTask1rayvencalma.pdf" target="_blank">VIEW TASK ↗</a>
        </div>

        <div class="card">
            <h3>LABORATORY TASK 02</h3>
            <p>My second laboratory activity and programming output.</p>
            <a href="LabTask_2.pdf" target="_blank">VIEW TASK ↗</a>
        </div>

    </div>
</section>

<!-- FINAL -->

<section id="final">
    <div class="section-heading">
        <span>04 / ACADEMIC WORK</span>
        <h2>FINAL LABORATORY TASKS</h2>
        <p>My final activities and programming outputs.</p>
    </div>

    <div class="cards">

        <div class="card">
            <h3>LABORATORY TASK 03</h3>
            <p>My third laboratory activity and programming output.</p>
            <a href="Student.java" target="_blank">VIEW TASK ↗</a>
        </div>

        <div class="card">
            <h3>LABORATORY TASK 04</h3>
            <p>My fourth laboratory activity and programming output.</p>
            <a href="#" target="_blank">ADD TASK FILE ↗</a>
        </div>

    </div>
</section>

<!-- CONTACT -->

<section id="contact">
    <div class="section-heading">
        <span>05 / GET IN TOUCH</span>
        <h2>CONTACT ME</h2>
        <p>Connect with me through the following platforms.</p>
    </div>

    <div class="contact-card">
        <p>EMAIL:
            <a href="mailto:calmarp@students.nu-clark.edu.ph">
                calmarp@students.nu-clark.edu.ph
            </a>
        </p>

        <p>GITHUB:
            <a href="https://github.com/Rayven-23" target="_blank">
                github.com/Rayven-23
            </a>
        </p>
    </div>
</section>

<footer>
    © 2026 RAYVEN CALMA | DIGITAL PORTFOLIO
</footer>

<script>
/* CREATE ANIMATED PARTICLES */

for (let i = 0; i < 55; i++) {
    const particle = document.createElement("div");

    particle.className = "particle";
    particle.style.left = Math.random() * 100 + "vw";
    particle.style.animationDuration = (5 + Math.random() * 10) + "s";
    particle.style.animationDelay = Math.random() * 10 + "s";

    document.body.appendChild(particle);
}
</script>

</body>
</html>
