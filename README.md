# Ex01 Portfolio
## Date: 27.10.2026

## AIM
To create a Portfolio using HTML and CSS.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for introduction, about, projects, and contact details.

### STEP 5
Define global styles for fonts, colors, and layout.

### STEP 6
Style the header, navigation bar, and sections.

### STEP 7
Use Flexbox or CSS Grid for layout design.

### STEP 8
Add hover effects and transitions for interactivity.

### STEP 9
Add Images and Media.

### STEP 10
Use optimized images for a professional look.

### STEP 11
Open the HTML file in a browser to check layout and functionality.

### STEP 12
Fix styling issues and refine content placement.

### STEP 13
Deploy the Portfolio.

### STEP 14
Upload to GitHub Pages for free hosting.

## PROGRAM
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hitheshhwaran AR | Portfolio</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Fixed Profile Sidebar -->
    <aside class="sidebar">
        <img src="myphoto.jpeg"
             alt="Hitheshhwaran AR"
             class="profile-photo">

        <h2>Hitheshhwaran AR</h2>
        <p class="role">Computer Science Engineering Student</p>

        <hr>

        <h3>Contact Details</h3>
        <p>Chennai, Tamil Nadu</p>
        <p>
            <a href="mailto:hitheshh2006@gmail.com">
                Email Me
            </a>
        </p>

        <nav>
            <a href="#home">Home</a>
            <a href="#about">About Me</a>
            <a href="#education">Education</a>
            <a href="#skills">Skills</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
        </nav>

        <p class="sidebar-footer">My Personal Portfolio</p>
    </aside>

    <!-- Main Content -->
    <main class="main-content">

        <!-- Home -->
        <header id="home" class="hero">
            <p class="eyebrow">WELCOME TO MY PORTFOLIO</p>
            <h1>Hello, I'm <span>Hitheshhwaran</span></h1>
            <h2>Computer Science Engineering Student</h2>
            <p>
                Exploring programming, web development,
                artificial intelligence, and innovative technology.
            </p>
            <a href="#projects" class="button">Explore My Projects</a>
        </header>

        <!-- About -->
        <section id="about" class="section">
            <p class="eyebrow">INTRODUCTION</p>
            <h2>About Me</h2>
            <p>
                I am Hitheshhwaran AR, a B.E. Computer Science
                Engineering student at Saveetha Engineering College,
                Chennai. I enjoy learning programming, developing
                web applications, and exploring artificial intelligence.
            </p>
            <p>
                My goal is to strengthen my technical knowledge
                through practical projects and continuous learning.
                I enjoy solving problems and exploring new technologies.
            </p>
        </section>

        <!-- Education -->
        <section id="education" class="section">
            <p class="eyebrow">MY ACADEMIC JOURNEY</p>
            <h2>Education</h2>

            <div class="card">
                <h3>B.E. Computer Science Engineering</h3>
                <p>Saveetha Engineering College</p>
                <p>Currently Pursuing</p>
            </div>
        </section>

        <!-- Skills -->
        <section id="skills" class="section">
            <p class="eyebrow">WHAT I AM LEARNING</p>
            <h2>Technical Skills</h2>

            <div class="skills-grid">
                <div class="card">HTML</div>
                <div class="card">CSS</div>
                <div class="card">C Programming</div>
                <div class="card">Python</div>
                <div class="card">JavaScript</div>
                <div class="card">Django</div>
                <div class="card">Data Structures</div>
                <div class="card">Problem Solving</div>
            </div>
        </section>

        <!-- Projects -->
        <section id="projects" class="section">
            <p class="eyebrow">MY WORK</p>
            <h2>Projects</h2>

            <div class="projects-grid">

                <article class="card project-card">
                    <h3>01. Jarvis AI Voice Assistant</h3>
                    <p>
                        A Python-based voice assistant designed
                        to recognize voice commands, answer questions,
                        and perform basic computer automation tasks.
                    </p>
                    <p class="tag">Python · AI · Automation</p>
                </article>

                <article class="card project-card">
                    <h3>02. Cough Sound Analysis</h3>
                    <p>
                        A project exploring cough audio analysis
                        and machine learning methods for classifying
                        cough sounds.
                    </p>
                    <p class="tag">Python · Audio · Machine Learning</p>
                </article>

                <article class="card project-card">
                    <h3>03. NearMe Web Application</h3>
                    <p>
                        A Django-based web application designed
                        to help users explore location-related
                        information and nearby places.
                    </p>
                    <p class="tag">Python · Django · Web Development</p>
                </article>

            </div>
            <p class="note">
                Note: Update these descriptions to reflect the
                actual features and completion status of each project.
            </p>
        </section>

        <!-- Career Objective -->
        <section id="objective" class="section">
            <p class="eyebrow">MY FUTURE GOAL</p>
            <h2>Career Objective</h2>
            <p>
                My objective is to become a skilled software developer
                by improving my programming abilities, gaining practical
                experience, and creating useful technology solutions.
            </p>
        </section>

        <!-- Contact -->
        <section id="contact" class="section">
            <p class="eyebrow">LET'S CONNECT</p>
            <h2>Contact Me</h2>
            <p>Feel free to contact me regarding projects and learning.</p>

            <div class="card">
                <p>
                    <strong>Email:</strong>
                    <a href="mailto:hitheshh2006@gmail.com">
                        hitheshh2006@gmail.com
                    </a>
                </p>
                <p>
                    <strong>GitHub:</strong>
                    <a href="https://github.com/HitheshhwaranAR" target="_blank"
                       rel="noopener noreferrer">
                        Visit GitHub
                    </a>
                </p>
                <p>
                    <strong>LinkedIn:</strong>
                    <a href="https://www.linkedin.com/in/hitheshhwaran-a-r-9592a932a/?isSelfProfile=true" target="_blank"
                       rel="noopener noreferrer">
                        Visit LinkedIn
                    </a>
                </p>
            </div>
        </section>

        <footer>
            <p>&copy; 2026 Hitheshhwaran AR | Personal Portfolio</p>
        </footer>

    </main>

</body>
</html>

```

## OUTPUT
<img width="1365" height="601" alt="image" src="https://github.com/user-attachments/assets/acad2405-b2b3-479a-9a23-9b3da7a102ca" />


## RESULT
The program for creating Portfolio using HTML and CSS is executed successfully.
