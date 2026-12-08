
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TechNova | Software Solutions</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Arial, sans-serif;
    scroll-behavior: smooth;
}

body {
    background: #f8faff;
    color: #17213b;
}

/* Navigation */

header {
    background: #101a35;
    color: white;
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: sticky;
    top: 0;
    z-index: 100;
}

.logo {
    font-size: 27px;
    font-weight: bold;
    color: #61d5ff;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 25px;
    font-size: 15px;
    transition: 0.3s;
}

nav a:hover {
    color: #61d5ff;
}

/* Hero section */

.hero {
    min-height: 600px;
    padding: 100px 8%;
    display: flex;
    align-items: center;
    background:
    linear-gradient(90deg, rgba(10,20,48,.95),
    rgba(10,20,48,.55)),
    url("https://images.unsplash.com/photo-1498050108023-c5249f4df085?w=1600")
    center/cover;
    color: white;
}

.hero-content {
    max-width: 650px;
}

.hero h1 {
    font-size: 55px;
    line-height: 1.2;
    margin-bottom: 20px;
}

.hero h1 span {
    color: #61d5ff;
}

.hero p {
    font-size: 18px;
    line-height: 1.8;
    margin-bottom: 30px;
    color: #d7e1f5;
}

.btn {
    display: inline-block;
    padding: 14px 30px;
    background: #20b8e8;
    color: white;
    border-radius: 6px;
    text-decoration: none;
    font-weight: bold;
    transition: .3s;
}

.btn:hover {
    background: #087da9;
    transform: translateY(-3px);
}

/* Common section */

section {
    padding: 80px 8%;
}

.section-title {
    text-align: center;
    margin-bottom: 45px;
}

.section-title h2 {
    font-size: 36px;
    color: #101a35;
    margin-bottom: 12px;
}

.section-title p {
    color: #667085;
}

/* Services */

.services {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
}

.service-card {
    background: white;
    padding: 30px;
    border-radius: 12px;
    text-align: center;
    box-shadow: 0 5px 25px rgba(0,0,0,.07);
    transition: .3s;
}

.service-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 12px 30px rgba(0,0,0,.12);
}

.service-card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 8px;
    margin-bottom: 20px;
}

.service-card h3 {
    margin-bottom: 12px;
    color: #14254b;
}

.service-card p {
    color: #667085;
    line-height: 1.7;
}

/* About section */

.about {
    background: #eaf4ff;
    display: flex;
    align-items: center;
    gap: 50px;
}

.about img {
    width: 50%;
    border-radius: 15px;
}

.about-content {
    flex: 1;
}

.about-content h2 {
    font-size: 36px;
    margin-bottom: 20px;
}

.about-content p {
    color: #59677e;
    line-height: 1.8;
    margin-bottom: 20px;
}

/* Video section */

.video-section {
    text-align: center;
    background: #101a35;
    color: white;
}

.video-section h2 {
    font-size: 36px;
    margin-bottom: 15px;
}

.video-section p {
    color: #c6d4e9;
    margin-bottom: 30px;
}

.video-section video {
    width: 80%;
    max-height: 450px;
    border-radius: 12px;
    background: black;
}

/* Portfolio */

.projects {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
}

.project img {
    width: 100%;
    height: 220px;
    object-fit: cover;
    border-radius: 12px;
    transition: .3s;
}

.project img:hover {
    transform: scale(1.03);
}

.project h3 {
    margin-top: 12px;
}

/* Contact */

.contact {
    background: #eaf4ff;
}

.contact-container {
    max-width: 650px;
    margin: auto;
    background: white;
    padding: 35px;
    border-radius: 12px;
    box-shadow: 0 5px 20px rgba(0,0,0,.06);
}

.contact-container input,
.contact-container textarea {
    width: 100%;
    padding: 14px;
    margin-bottom: 18px;
    border: 1px solid #d5deeb;
    border-radius: 6px;
    font-size: 15px;
}

.contact-container textarea {
    height: 120px;
    resize: vertical;
}

.contact-container button {
    width: 100%;
    border: none;
    cursor: pointer;
    font-size: 16px;
}

/* Footer */

footer {
    background: #101a35;
    color: white;
    text-align: center;
    padding: 30px;
}

footer p {
    color: #b8c6db;
    margin-top: 10px;
}

/* Responsive design */

@media(max-width: 900px) {
    .services,
    .projects {
        grid-template-columns: repeat(2, 1fr);
    }

    .about {
        flex-direction: column;
    }

    .about img {
        width: 100%;
    }
}

@media(max-width: 600px) {
    header {
        flex-direction: column;
        gap: 18px;
    }

    nav {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        gap: 12px;
    }

    nav a {
        margin: 0;
        font-size: 13px;
    }

    .hero {
        min-height: 500px;
        padding: 70px 7%;
    }

    .hero h1 {
        font-size: 37px;
    }

    .services,
    .projects {
        grid-template-columns: 1fr;
    }

    .video-section video {
        width: 100%;
    }

    section {
        padding: 60px 6%;
    }

    .section-title h2,
    .about-content h2,
    .video-section h2 {
        font-size: 28px;
    }
}
</style>
</head>

<body>

<!-- Navigation -->
<header>
    <div class="logo">TechNova.</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#services">Services</a>
        <a href="#about">About</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<!-- Hero -->
<section class="hero" id="home">
    <div class="hero-content">
        <h1>
            Innovative Technology
            <span>For Your Business</span>
        </h1>

        <p>
            We build powerful software solutions,
            modern websites and innovative digital
            experiences to help your business grow.
        </p>

        <a href="#services" class="btn">
            Explore Our Services
        </a>
    </div>
</section>

<!-- Services -->
<section id="services">

    <div class="section-title">
        <h2>Our Services</h2>
        <p>Smart technology solutions for modern businesses.</p>
    </div>

    <div class="services">

        <div class="service-card">
            <img src="https://images.unsplash.com/photo-1547658719-da2b51169166?w=600">
            <h3>Web Development</h3>
            <p>
                We create responsive, attractive and
                user-friendly websites for businesses.
            </p>
        </div>

        <div class="service-card">
            <img src="https://images.unsplash.com/photo-1512941937669-90a1b58e7e9?w=600">
            <h3>Mobile Applications</h3>
            <p>
                Innovative Android and iOS applications
                designed for better customer experiences.
            </p>
        </div>

        <div class="service-card">
            <img src="https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=600">
            <h3>Cloud Solutions</h3>
            <p>
                Secure cloud infrastructure and
                scalable software solutions for companies.
            </p>
        </div>

        <div class="service-card">
            <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=600">
            <h3>Data Analytics</h3>
            <p>
                Transform business data into meaningful
                insights and better decisions.
            </p>
        </div>

        <div class="service-card">
            <img src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?w=600">
            <h3>UI/UX Design</h3>
            <p>
                Beautiful and intuitive user interfaces
                that improve digital experiences.
            </p>
        </div>

        <div class="service-card">
            <img src="https://images.unsplash.com/photo-1555949963-aa79dcee981c?w=600">
            <h3>Software Development</h3>
            <p>
                Custom software applications
                tailored to your business requirements.
            </p>
        </div>

    </div>
</section>

<!-- About -->
<section class="about" id="about">

    <img src="https://images.unsplash.com/photo-1521737711867-e3b97375f902?w=900">

    <div class="about-content">
        <h2>About TechNova</h2>

        <p>
            TechNova is a modern software development
            company committed to delivering innovative
            and reliable technology solutions.
        </p>

        <p>
            Our expert team combines creativity,
            technical knowledge and modern technologies
            to transform ideas into digital products.
        </p>

        <a href="#contact" class="btn">Contact Us</a>
    </div>

</section>

<!-- Video Advertisement -->
<section class="video-section">

    <h2>Discover Our Technology</h2>

    <p>
        Explore how technology can transform
        your business and create new opportunities.
    </p>

    <video controls poster="https://images.unsplash.com/photo-1519389950473-47ba0277781c?w=1200">
        <source
        src="https://videos.pexels.com/video-files/3141208/3141208-hd_1920_1080_25fps.mp4"
        type="video/mp4">

        Your browser does not support video.
    </video>

</section>

<!-- Projects -->
<section id="projects">

    <div class="section-title">
        <h2>Our Recent Projects</h2>
        <p>Explore some of our creative digital solutions.</p>
    </div>

    <div class="projects">

        <div class="project">
            <img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=700">
            <h3>Business Dashboard</h3>
        </div>

        <div class="project">
            <img src="https://images.unsplash.com/photo-1551650975-87deedd944c3?w=700">
            <h3>Mobile App Design</h3>
        </div>

        <div class="project">
            <img src="https://images.unsplash.com/photo-1553877522-43269d4ea984?w=700">
            <h3>Digital Business Platform</h3>
        </div>

    </div>
</section>

<!-- Contact -->
<section class="contact" id="contact">

    <div class="section-title">
        <h2>Get In Touch</h2>
        <p>Have a project in mind? Let's work together!</p>
    </div>

    <div class="contact-container">

        <form action="#" method="post">

            <input type="text"
            placeholder="Your Name" required>

            <input type="email"
            placeholder="Your Email" required>

            <input type="text"
            placeholder="Subject">

            <textarea
            placeholder="Write your message here..."
            required></textarea>

            <button type="submit" class="btn">
                Send Message
            </button>

        </form>

    </div>

</section>

<!-- Footer -->
<footer>

    <h2>TechNova.</h2>

    <p>
        Innovative Software Solutions for a Digital World.
    </p>

    <p>
        © 2026 TechNova. All Rights Reserved.
    </p>

</footer>

</body>
</html>
