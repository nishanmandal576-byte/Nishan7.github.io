index.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nishan Mandal | Developer</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <nav>
        <h2>NISHAN<span>.</span></h2>
        <div>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#skills">Skills</a>
            <a href="#contact">Contact</a>
        </div>
    </nav>

    <section id="home" class="hero">
        <p class="tag">WELCOME TO MY PORTFOLIO</p>
        <h1>Hi, I'm <span>Nishan Mandal</span></h1>
        <h2>Future Software Developer</h2>
        <p>Learning, Building and Creating Digital Experiences.</p>
        <a class="btn" href="#contact">Contact Me</a>
    </section>

    <section id="about">
        <h2>About Me</h2>
        <p>
            I am a BSc CSIT student passionate about technology,
            programming and software development.
            I love learning new skills and building creative projects.
        </p>
    </section>

    <section id="skills">
        <h2>My Skills</h2>
        <div class="skills">
            <div>HTML</div>
            <div>CSS</div>
            <div>JavaScript</div>
            <div>C Programming</div>
            <div>Problem Solving</div>
        </div>
    </section>

    <section id="contact">
        <h2>Let's Connect</h2>
        <p>Email: nishanmandal576@gmail.com</p>
        <p>Instagram: @nishan._20</p>
        <a class="btn" href="mailto:nishanmandal576@gmail.com">
            Send Email
        </a>
    </section>

    <footer>
        © 2026 Nishan Mandal | All Rights Reserved
    </footer>

    <script src="script.js"></script>
</body>
</html>

style.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    background: #080d13;
    color: white;
    font-family: Arial, sans-serif;
}

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 25px 8%;
    background: #101820;
}

nav h2 {
    color: #00e6a0;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 20px;
}

nav a:hover {
    color: #00e6a0;
}

.hero {
    min-height: 85vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 30px;
}

.tag {
    color: #00e6a0;
    letter-spacing: 4px;
    margin-bottom: 25px;
}

.hero h1 {
    font-size: 55px;
    margin-bottom: 15px;
}

.hero h1 span {
    color: #00e6a0;
}

.hero h2 {
    color: #aaa;
    margin-bottom: 20px;
}

.hero p {
    margin-bottom: 25px;
}

.btn {
    display: inline-block;
    background: #00e6a0;
    color: #07110e;
    padding: 13px 25px;
    border-radius: 30px;
    text-decoration: none;
    font-weight: bold;
}

section:not(.hero) {
    padding: 80px 10%;
    text-align: center;
}

section h2 {
    font-size: 35px;
    color: #00e6a0;
    margin-bottom: 25px;
}

section p {
    color: #bbb;
    line-height: 1.8;
}

.skills {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 15px;
}

.skills div {
    background: #17232d;
    padding: 20px 30px;
    border: 1px solid #00e6a0;
    border-radius: 10px;
}

footer {
    text-align: center;
    padding: 25px;
    background: #101820;
    color: #888;
}

@media(max-width: 600px) {
    nav {
        flex-direction: column;
        gap: 20px;
    }

    nav a {
        margin: 8px;
        font-size: 13px;
    }

    .hero h1 {
        font-size: 36px;
    }
}

script.js

window.addEventListener("load", function () {
    console.log("Welcome to Nishan's Portfolio!");
});
