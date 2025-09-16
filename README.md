# INDEX.HTML
SAMKIT BLOG
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Samkit S Shah | Personal Portfolio</title>
    <style>
        body {
            font-family: 'Segoe UI', Arial, sans-serif;
            background: linear-gradient(135deg, #232526 0%, #4b2c63 70%, #B9935A 100%);
            min-height: 100vh;
            margin: 0;
            padding: 0;
        }
        .container {
            max-width: 900px;
            margin: 50px auto;
            background: rgba(35, 37, 38, 0.97);
            border-radius: 18px;
            border: 3px solid #bfa047;
            box-shadow: 0 8px 32px 0 rgba(63, 51, 20, 0.25);
            padding: 48px 36px;
        }
        .profile-img {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            object-fit: cover;
            border: 4px solid #bfa047;
            margin-bottom: 18px;
            box-shadow: 0 2px 12px rgba(191, 160, 71, 0.2);
        }
        h1 {
            color: #bfa047;
            margin-bottom: 8px;
            letter-spacing: 1.5px;
        }
        h2 {
            color: #e7c888;
            border-bottom: 1px solid #bfa047;
            padding-bottom: 4px;
            margin-top: 36px;
            letter-spacing: 1px;
        }
        .about, .emotion, .skills, .projects, .photos, .contact {
            margin-bottom: 28px;
            text-align: center;
            color: #f4ecd1;
        }
        .skills-list, .languages-list {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 10px;
            margin: 10px 0;
            padding: 0;
            list-style: none;
        }
        .skills-list li, .languages-list li {
            background: linear-gradient(90deg, #bfa047 60%, #e7c888 100%);
            color: #232526;
            padding: 7px 18px;
            border-radius: 20px;
            font-size: 1em;
            font-weight: bold;
            box-shadow: 0 2px 8px rgba(191,160,71,0.10);
            border: 1px solid #e7c888;
        }
        .project-item {
            margin: 18px 0;
            background: rgba(71, 51, 20, 0.13);
            border-radius: 10px;
            padding: 14px 0;
            border-left: 4px solid #bfa047;
            color: #f4ecd1;
        }
        .project-title {
            color: #e7c888;
            font-weight: bold;
            letter-spacing: 0.5px;
        }
        .button, a {
            display: inline-block;
            margin-top: 12px;
            padding: 8px 22px;
            background: linear-gradient(90deg, #bfa047 50%, #e7c888 100%);
            color: #232526 !important;
            border-radius: 6px;
            text-decoration: none;
            font-size: 1.05em;
            font-weight: bold;
            transition: background 0.2s, color 0.2s;
            border: none;
            box-shadow: 0 2px 8px rgba(191,160,71,0.13);
        }
        .button:hover, a:hover {
            background: linear-gradient(90deg, #e7c888 50%, #bfa047 100%);
            color: #4b2c63 !important;
        }
        .photo-gallery {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 18px;
            margin-top: 16px;
        }
        .photo-gallery img {
            width: 170px;
            height: 170px;
            object-fit: cover;
            border-radius: 14px;
            border: 3px solid #bfa047;
            box-shadow: 0 2px 12px rgba(191, 160, 71, 0.18);
        }
        @media (max-width: 700px) {
            .container { padding: 16px 3px; }
            .photo-gallery img { width: 110px; height: 110px; }
        }
    </style>
</head>
<body>
    <div class="container">
        <img class="profile-img" src="https://avatars.githubusercontent.com/u/16014524?v=4" alt="Samkit S Shah">
        <h1>Samkit sanjay shah / call me bittu</h1>
        <div class="about">
            <p>
                Hi! I'm Samkit, on your screen!<br>
                Proud Indian, living life true inside out all at one time.
            </p>
        </div>

        <h2>Explore Sense Connect Grow together</h2>
        <div class="emotion">
            <p>
                I am a bit thoughtful, creative presenter, verbally and visually proficient,<br>
                tech-savvy, foodie, learner, traitful introvert-extrovert, moody, married,<br>
                Surati Jain, fun-loving, polite, graduate, simple joyous person as a whole.
            </p>
        </div>

        <h2>Languages</h2>
        <div class="languages">
            <ul class="languages-list">
                <li>Gujarati</li>
                <li>Hindi</li>
                <li>English</li>
                <li>Diamonds</li>
                <li>Computer</li>
                <li>Social & Cultural</li>
            </ul>
        </div>

        <h2>Projects</h2>
        <div class="projects">
            <div class="project-item">
                <span class="project-title">Personal Profile Page</span><br>
                A clean, modern webpage to showcase my skills, projects, and contact info. <br>
                0091-8905284176.<br>
                <a href="https://www.instagram.com:traverse8012023?igsh=MTF1MTQ0NnlyM310eA==" target="_blank" class="button">View on Instagram</a>
            </div>
            <!-- Add more projects below as you build them! -->
     

        <h2>Contact</h2>
        <div class="contact">
            <p>
                <a href="mailto:samkitbittu801@gmail.com">samkitbittu801@gmail.com</a><br>
            </p>
        </div>
    </div>
</body>
</html>
