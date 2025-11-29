<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Shakil Islam | Software Engineer & Education Specialist | Portfolio</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&family=Roboto+Slab:wght@400;700&display=swap" rel="stylesheet">
    <style>
        /* Base Styling */
        :root {
            --primary-color: #007ACC; /* Azure Blue (Tech Focus) */
            --secondary-color: #E3F2FD; /* Very Light Blue */
            --accent-color: #FFD700; /* Gold/Yellow (Vibrant Accent) */
            --dark-bg: #1C2833; /* Dark Charcoal (Deep Contrast) */
            --light-text: white;
            --shadow-light: 0 4px 10px rgba(0, 0, 0, 0.15);
            --shadow-hover: 0 8px 20px rgba(0, 0, 0, 0.25);
            --project-link-dark: #34495e;
        }

        body {
            margin: 0;
            font-family: 'Poppins', Arial, sans-serif;
            color: #333;
            /* Enhanced gradient with more colors for a 'colorful' feel */
            background: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 30%, var(--accent-color) 70%, #d4e7f8 100%);
            animation: gradientBG 20s ease infinite alternate; /* Slower, alternating animation */
            background-size: 400% 400%;
            line-height: 1.7; 
            min-height: 100vh;
        }

        @keyframes gradientBG {
            0% {background-position: 0% 50%;}
            100% {background-position: 100% 50%;}
        }

        /* Header & Profile */
        header {
            text-align: center;
            padding: 60px 20px 40px;
            background: var(--dark-bg);
            color: var(--light-text);
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
        }
        
        header h1 {
            font-family: 'Roboto Slab', serif; 
            font-size: 3em; 
            margin-bottom: 0.2em;
            letter-spacing: 1px;
            /* Added text shadow for depth */
            text-shadow: 2px 2px 5px rgba(0, 0, 0, 0.4);
            transition: color 0.3s;
        }
        
        header h1:hover {
            color: var(--accent-color); /* Name lights up on hover */
        }
        
        header p {
            font-size: 1.2em; 
            font-weight: 300;
            color: rgba(255, 255, 255, 0.9);
        }

        .profile-img {
            width: 180px; 
            height: 180px;
            border-radius: 50%;
            object-fit: cover;
            border: 7px solid var(--accent-color); 
            box-shadow: 0 0 0 0 rgba(255, 215, 0, 0.5); /* Initial glow effect setup */
            transition: transform 0.3s ease, box-shadow 0.5s ease;
            margin-bottom: 20px;
        }
        
        .profile-img:hover {
            transform: scale(1.08) rotate(3deg); 
            /* Added a pulsating shadow (glow) effect */
            box-shadow: 0 0 20px 5px var(--accent-color); 
        }

        /* Navigation (No major changes here, already good) */
        nav {
            text-align: center;
            background: var(--primary-color);
            padding: 18px 0; 
            box-shadow: 0 2px 8px rgba(0,0,0,0.25);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        nav a {
            color: var(--light-text);
            font-weight: 600;
            margin: 0 18px; 
            padding: 8px 15px; 
            text-decoration: none;
            transition: color 0.3s;
            position: relative;
            font-size: 1.05em;
        }

        nav a:hover {
            color: var(--accent-color);
        }
        
        nav a::after {
            content: '';
            position: absolute;
            width: 0;
            height: 3px; 
            display: block;
            background: var(--accent-color);
            transition: width 0.3s ease;
            bottom: -5px; 
            left: 50%; 
            transform: translateX(-50%); 
        }
        
        nav a:hover::after {
            width: 100%;
            transform: translateX(-50%); 
        }

        /* Sections */
        section {
            background: var(--light-text);
            max-width: 950px; 
            margin: 40px auto; 
            padding: 50px; 
            border-radius: 15px;
            box-shadow: var(--shadow-light);
            transition: box-shadow 0.3s ease;
            box-sizing: border-box; 
        }
        
        section:hover {
             box-shadow: var(--shadow-hover);
        }

        h2 {
            font-family: 'Roboto Slab', serif; 
            color: var(--primary-color);
            /* Added a slight text shadow to H2 for more pop */
            text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.1);
            border-bottom: 3px solid var(--secondary-color);
            padding-bottom: 12px;
            margin-top: 0;
            font-weight: 700; 
            letter-spacing: 1px; 
            font-size: 2em;
        }

        /* Skills Styling (No changes needed, already colorful) */
        .skills {
            display: flex;
            flex-wrap: wrap;
            gap: 12px; 
            margin-top: 25px;
        }

        .skills span {
            background: var(--secondary-color);
            color: var(--primary-color);
            padding: 10px 18px; 
            border-radius: 25px; 
            font-weight: 600;
            transition: background 0.3s, transform 0.3s, color 0.3s;
            cursor: default;
            box-shadow: 0 2px 5px rgba(0,0,0,0.08);
            user-select: none;
        }
        
        .skills span:hover {
            background: var(--primary-color); 
            color: var(--light-text); 
            transform: translateY(-3px) scale(1.02); 
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
        }

        /* Projects Styling */
        .projects {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); 
            gap: 25px; 
            margin-top: 25px;
        }
        
        .projects div {
            background: #fdfdfd; 
            padding: 25px; 
            border-radius: 12px; 
            /* Subtle Initial Border for definition */
            border: 1px solid #eee; 
            box-shadow: 0 3px 8px rgba(0,0,0,0.1);
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden; /* Important for border-top effect */
        }
        
        .projects div::before {
             /* Added a colorful top border bar */
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 6px;
            background-color: var(--primary-color);
            transition: background-color 0.3s ease;
        }
        
        .projects div:hover {
            background: var(--secondary-color);
            transform: translateY(-7px) scale(1.01); 
            box-shadow: var(--shadow-hover);
            border-color: var(--primary-color); /* Darker border on hover */
        }
        
        .projects div:hover::before {
            background-color: var(--accent-color); /* Top bar changes accent color on hover */
        }
        
        .projects h3 {
            color: var(--primary-color); 
            margin-top: 0;
            font-size: 1.35em; 
            font-family: 'Roboto Slab', serif;
            letter-spacing: 0.5px;
        }

        /* Project Links (New Colorful Buttons) */
        .project-links {
            margin-top: 20px;
            padding-top: 15px;
            border-top: 1px dashed rgba(0, 122, 204, 0.2); /* Separator line */
            display: flex;
            gap: 10px; 
            flex-wrap: wrap;
        }

        .project-btn {
            text-decoration: none;
            font-weight: 600;
            padding: 8px 15px;
            border-radius: 5px; /* Less rounded for a sharper look */
            transition: background-color 0.3s, transform 0.2s, box-shadow 0.2s, color 0.3s;
            font-size: 0.9em;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
        }

        .project-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
        }

        .code-btn {
            background-color: var(--dark-bg); 
            color: var(--light-text);
        }

        .code-btn:hover {
            background-color: var(--primary-color); /* Code link changes to primary blue */
            color: var(--accent-color);
        }

        .demo-btn {
            background-color: var(--accent-color); /* Demo button uses bright accent color */
            color: var(--dark-bg);
            border: 1px solid var(--accent-color);
        }

        .demo-btn:hover {
            background-color: var(--primary-color); /* Demo button changes to primary blue on hover */
            color: var(--accent-color);
        }


        /* Contact Section Specifics (No changes needed) */
        .contact-list {
            list-style: none;
            padding: 0;
            margin-top: 25px;
            display: flex; 
            gap: 40px;
        }
        
        .contact-list li {
            font-size: 1.1em;
            display: flex;
            align-items: center;
        }
        
        .contact-list li strong {
            margin-right: 10px;
            color: var(--dark-bg);
            display: flex;
            align-items: center;
        }

        .contact-list li a {
            color: var(--primary-color);
            text-decoration: none;
            transition: color 0.3s;
            word-break: break-all;
        }
        
        .contact-list li a:hover {
            color: var(--accent-color);
            text-decoration: underline;
        }

        /* Footer */
        footer {
            background: var(--dark-bg);
            text-align: center;
            padding: 25px; 
            color: var(--light-text);
            margin-top: 60px;
            font-size: 0.95em;
            box-shadow: 0 -2px 10px rgba(0,0,0,0.2);
        }

        /* Responsiveness (No changes needed) */
        @media (max-width: 768px) {
            /* ... (Responsive styles remain the same) ... */
            .contact-list { flex-direction: column; gap: 15px; }
        }
    </style>
</head>
<body>

<header>
    <img src="https://scontent.fdac80-1.fna.fbcdn.net/v/t39.30808-1/529331363_730224769907209_4384603700180110234_n.jpg?stp=dst-jpg_s200x200_tt6&_nc_cat=109&ccb=1-7&_nc_sid=1d2534&_nc_eui2=AeGgNuBj6eutDXyVuXTxTQ4m2oXfSxMwgY3ahd9LEzCBjeOu0LYXYRbEhXLrmRUJxz5jmfC31LfYl_JgInT5Qpud&_nc_ohc=QGja7d7HKpwQ7kNvwHIfqOW&_nc_oc=Admh4slkWq0ZA62MZEvxLvvVksXGBLXhG6Zp-ULpxgYnptJaGPgVTb_TcLCDabcJVxU&_nc_zt=24&_nc_ht=scontent.fdac80-1.fna&_nc_gid=3eOVZCpNkXs0LskPYPuyiQ&oh=00_AfjX3MkVwdr2IH9-7J0FtIwlp6mzrjK1Y6zaXi9-0ELQnA&oe=693061AA" alt="Shakil Islam Professional Portrait" class="profile-img">
    <h1>Shakil Islam</h1>
    <p>Educator &amp; **Software Engineer** | Bridging Technology and Teaching</p>
</header>

<nav>
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
</nav>

<section id="about">
    <h2>👋 About Me</h2>
    <p>Hello! I am **Shakil Islam**, a passionate professional with a dual career path as a **Software Engineer** and an **English Medium School Teacher**. This unique combination allows me to bring a **structured, problem-solving mindset to education** and a patient, clear communication style to software development.</p>
    <p>My core mission is to **build robust, user-centric software solutions** while leveraging my teaching experience to simplify complex technical concepts. My portfolio highlights my experience, creativity, and dedication to both fields, showcasing an ability to deliver on technical projects and mentor teams or students effectively.</p>
</section>

<section id="skills">
    <h2>🛠️ Technical Skills</h2>
    <div class="skills">
        <span>HTML5 & CSS3</span>
        <span>JavaScript (ES6+)</span>
        <span>React.js (Front-End)</span>
        <span>PHP (Back-End)</span>
        <span>SQL & Database Management</span>
        <span>Version Control (Git/GitHub)</span>
        <span>Responsive Design</span>
        <span>Problem Solving & Algorithms</span>
        <span>Curriculum Development & Mentoring</span>
    </div>
</section>

<section id="projects">
    <h2>💡 Projects Showcase</h2>
    <div class="projects">
        
        <div>
            <h3>Online Jutar Hat (E-commerce Platform)</h3>
            <p>A complete **e-commerce shoe selling platform** built using modern web technologies. **Key features:** Robust shopping cart functionality, user authentication, and secure payment gateway integration. *(Showcasing full-stack capability)*</p>
            <div class="project-links">
                <a href="#" target="_blank" class="project-btn code-btn">
                    GitHub Code 👨‍💻
                </a>
                <a href="#" target="_blank" class="project-btn demo-btn">
                    Live Demo 🚀
                </a>
            </div>
        </div>

        <div>
            <h3>Hotel Booking Database Management System (DBMS)</h3>
            <p>A comprehensive full-stack database solution for hotel management. **Key features:** Modules for centralized **booking management**, customer records, room allocation logic, and an admin control panel. *(Highlighting PHP/Database proficiency)*</p>
            <div class="project-links">
                <a href="#" target="_blank" class="project-btn code-btn">
                    GitHub Code 👨‍💻
                </a>
                <a href="#" target="_blank" class="project-btn demo-btn">
                    Live Demo 🚀
                </a>
            </div>
        </div>
        
        <div>
            <h3>Rain Detector (IoT/Hardware Integration)</h3>
            <p>A smart, **sensor-based Internet of Things (IoT) system** designed for automation. It utilizes microcontrollers to detect rainfall and automatically trigger external devices (e.g., alert system or window closing mechanism). *(Demonstrating hardware/software integration)*</p>
            <div class="project-links">
                <a href="#" target="_blank" class="project-btn code-btn">
                    GitHub Code 👨‍💻
                </a>
                <a href="#" target="_blank" class="project-btn demo-btn">
                    Live Demo 🚀
                </a>
            </div>
        </div>
        
        <div>
            <h3>7-Segment Display & Digital Logic Simulator</h3>
            <p>A hardware and software project demonstrating **digital logic design** principles and number representation using an array of LED segments. *(Core computer science fundamentals)*</p>
            <div class="project-links">
                <a href="#" target="_blank" class="project-btn code-btn">
                    GitHub Code 👨‍💻
                </a>
                <a href="#" target="_blank" class="project-btn demo-btn">
                    Live Demo 🚀
                </a>
            </div>
        </div>
        
    </div>
</section>

<section id="contact">
    <h2>📞 Get In Touch</h2>
    <p>I am currently open to collaborations and new opportunities in software engineering or educational technology. Feel free to connect!</p>
    <ul class="contact-list">
        <li>
            <strong>📱 Phone:</strong> <a href="tel:01868867680">+880 1868867680</a>
        </li>
        <li>
            <strong>📧 Email:</strong> <a href="mailto:093221510011@zums.edu.bd">093221510011@zums.edu.bd</a>
        </li>
        </ul>
</section>

<footer>
    &copy; 2025 Shakil Islam | Built with Passion and Purpose.
</footer>

</body>
</html>
