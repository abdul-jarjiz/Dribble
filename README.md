# Case Study: Dribble Clone
## Date:

## AIM:
To create a simplified clone of Dribbble (https://dribbble.com/) landing page.


## DESIGN STEPS:

Step 1: Project Title

Simplified Dribbble Landing Page Clone.

Step 2: Description

To design and develop a simplified clone of the Dribbble landing page using HTML, CSS, and JavaScript. The website displays creative designs, designer profiles, search options, and popular categories.

Step 3: Objectives
1. To create a Dribbble-inspired website.
2. To display creative design ideas.
3. To provide search functionality.
4. To display popular design categories.
5. To create an attractive user interface.
Step 4: Technologies Used
1. HTML
2. CSS
3. JavaScript
Step 5: Features
1. Navigation Bar.
2. Search Bar.
3. Design Gallery.
4. Popular Categories.
5. Designer Profiles.
6. Login and Sign-up Buttons.
Step 6: Categories
1. Web Design
2. UI/UX Design
3. Mobile App Design
4. Branding
5. Illustration
6. Animation
Step 7: Expected Output

A modern and attractive webpage inspired by Dribbble, displaying creative design cards, search options, categories, and navigation links

## PROGRAM :

<!DOCTYPE html>
<html>
<head>
    <title>Dribbble Clone</title>

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #f8f8f8;
        }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 40px;
            background: white;
        }

        .logo {
            color: #ea4c89;
            font-size: 28px;
            font-weight: bold;
        }

        nav a {
            text-decoration: none;
            color: #333;
            margin: 10px;
            font-weight: bold;
        }

        .login {
            background: #ea4c89;
            color: white;
            padding: 10px 18px;
            border-radius: 20px;
        }

        .hero {
            text-align: center;
            padding: 60px 20px;
        }

        .hero h1 {
            font-size: 40px;
            color: #222;
        }

        .hero p {
            color: #666;
        }

        input {
            padding: 15px;
            width: 300px;
            border: 1px solid #ddd;
            border-radius: 25px;
        }

        button {
            padding: 15px 20px;
            background: #ea4c89;
            color: white;
            border: none;
            border-radius: 25px;
            cursor: pointer;
        }

        .gallery {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            padding: 30px;
        }

        .card {
            background: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 2px 8px #ddd;
            text-align: center;
        }

        .card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .card h3 {
            padding: 10px;
        }

        footer {
            text-align: center;
            padding: 20px;
            background: #222;
            color: white;
        }

        @media(max-width: 700px) {
            .gallery {
                grid-template-columns: 1fr;
            }

            header {
                flex-wrap: wrap;
                gap: 15px;
            }
        }
    </style>
</head>

<body>

<header>
    <div class="logo">Dribbble</div>

    <nav>
        <a href="#">Explore</a>
        <a href="#">Inspiration</a>
        <a href="#">Find Work</a>
        <a href="#">Learn Design</a>
    </nav>

    <a href="#" class="login">Sign Up</a>
</header>

<section class="hero">

    <h1>Discover the World's Top Designers</h1>

    <p>Explore creative designs and get inspired.</p>

    <input type="text" id="search"
        placeholder="Search creative designs...">

    <button onclick="searchDesign()">Search</button>

</section>

<section class="gallery" id="gallery">

    <div class="card">
        <img src="https://images.unsplash.com/photo-1558655146-9f40138edfeb?w=600" alt="Creative graphic design">
        <h3>Creative Graphic Design</h3>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1559028006-448665bd7c7f?w=600" alt="Website UI design">
        <h3>Website UI Design</h3>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1550745165-9bc0b252726f?w=600" alt="Digital illustration">
        <h3>Digital Illustration</h3>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=600" alt="Dashboard design">
        <h3>Dashboard Design</h3>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1557683316-973673baf926?w=600" alt="Colorful design">
        <h3>Creative Branding</h3>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1559028012-481c04fa702d?w=600" alt="Mobile app design">
        <h3>Mobile App Design</h3>
    </div>

</section>

<footer>
    <p>© 2026 Dribbble Clone | Created by Abdul Jarjiz M</p>
</footer>

<script>
    function searchDesign() {
        let input = document.getElementById("search")
            .value.toLowerCase();

        let cards = document.querySelectorAll(".card");

        cards.forEach(function(card) {
            let title = card.querySelector("h3")
                .innerText.toLowerCase();

            card.style.display =
                title.includes(input) ? "block" : "none";
        });
    }
</script>

</body>
</html>


## OUTPUT:
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/7228cd40-7bf2-4b54-a8a3-a3b83cb89907" />


## RESULT:
The project for responsive web design in creating a clone of dribble.com is completed successfully.
