# MY-FIRST-REPO<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Abdullah | Portfolio</title>
  <style>
    /* General Reset */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: Arial, sans-serif;
      background: #f9f9f9;
      color: #333;
      line-height: 1.6;
    }

    /* Header */
    header {
      background: #222;
      color: white;
      padding: 20px;
      text-align: center;
    }

    nav {
      margin-top: 10px;
    }

    nav a {
      color: white;
      margin: 0 10px;
      text-decoration: none;
      font-weight: bold;
      transition: color 0.3s;
    }

    nav a:hover {
      color: #ff9800;
    }

    /* Sections */
    section {
      padding: 50px 20px;
      max-width: 1000px;
      margin: auto;
    }

    h1, h2 {
      color: #222;
      margin-bottom: 15px;
    }

    p {
      margin-bottom: 20px;
    }

    /* Projects */
    .projects {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 20px;
    }

    .card {
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 3px 8px rgba(0,0,0,0.1);
      transition: transform 0.3s;
    }

    .card:hover {
      transform: translateY(-5px);
    }

    button {
      padding: 10px 20px;
      background: #222;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      transition: background 0.3s;
    }

    button:hover {
      background: #444;
    }

    /* Footer */
    footer {
      text-align: center;
      padding: 20px;
      background: #222;
      color: white;
      margin-top: 40px;
    }

    /* Responsive */
    @media (max-width: 600px) {
      header h1 {
        font-size: 22px;
      }
      nav {
        display: flex;
        flex-direction: column;
      }
      nav a {
        margin: 5px 0;
      }
      section {
        padding: 30px 15px;
      }
    }
  </style>
</head>
<body>
  <header>
    <h1>Abdullah Ahmed Chowdhury</h1>
    <p>Software QA | Automation Learner | Tech Enthusiast</p>
    <nav>
      <a href="#about">About</a>
      <a href="#projects">Projects</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section id="about">
    <h2>About Me</h2>
    <p>
      Hi, I’m Abdullah 👋 I am passionate about software quality assurance, 
      automation testing, and building professional digital solutions. 
      I love learning new technologies and applying them in real-world projects.
    </p>
  </section>

  <section id="projects">
    <h2>Projects</h2>
    <div class="projects">
      <div class="card">
        <h3>Portfolio Website</h3>
        <p>This personal website showcasing my skills and projects.</p>
        <button>View Project</button>
      </div>
      <div class="card">
        <h3>Automation Test Scripts</h3>
        <p>Basic Selenium test automation scripts for practice.</p>
        <button>View Project</button>
      </div>
    </div>
  </section>

  <section id="contact">
    <h2>Contact Me</h2>
    <p>Email: <a href="mailto:your.email@example.com">your.email@example.com</a></p>
    <p>GitHub: <a href="https://github.com/" target="_blank">github.com/yourname</a></p>
    <p>LinkedIn: <a href="https://linkedin.com/" target="_blank">linkedin.com/in/yourname</a></p>
  </section>

  <footer>
    <p>© 2025 Abdullah Ahmed Chowdhury. All Rights Reserved.</p>
  </footer>
</body>
</html>
