# Ex.05 Complex Problem: Restaurant Website
## Date:

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:

<html>
<head>
    
    <title>Spice Corner - Home</title>
    <link rel="stylesheet" href="home.css">
</head>
<body>
    <header>
        <h1>Spice Corner</h1>
        <p>Indian Restaurant</p>
    </header>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <main>
        <div class="banner">
            <img src="banner2.jpeg" alt="Spice Corner restaurant banner">
            <h2>Welcome to Spice Corner</h2>
            <p>Enjoy fresh and tasty Indian food with your family and friends.</p>
            <a href="menu.html">View Our Menu</a>
        </div>
        <h2>Our Services</h2>
        <p>Dine In | Takeaway | Home Delivery</p>
    </main>

    <footer>

        <p>Spice Corner Restaurant</p>
        <p>Designed by JEROFIN RENNET J</p>
    </footer>
</body>
</html>

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #fff5e6;
    color: #333333;
    text-align: center;
}

header {
    background-color: #fff5e6;
    color: #713f2a;
    padding: 15px;
}

header h1 {
    margin: 5px;
}

nav {
    background-color: #713f2a;
    padding: 15px;
}

nav a {
    color: white;
    text-decoration: none;
    display: inline-block;
    margin: 5px 20px;
}

nav a:hover {
    color: #ffd29a;
}

main {
    padding: 25px 10px;
}

h2 {
    color: #713f2a;
}

footer {
    background-color: #713f2a;
    color: white;
    padding: 12px;
    margin-top: 20px;
}

.banner {
    background-image: url(banner1.jpeg);
    background-size: cover;
    background-position: center;
    background-color: #333333;
    color: white;
    padding: 120px 15px;
    margin: 0 auto;
    max-width: 1100px;
}

.banner h2 {
    color: white;
    font-size: 32px;
}

.banner a {
    background-color: #b85c24;
    color: white;
    padding: 12px 20px;
    display: inline-block;
    text-decoration: none;
}
<html>
<head>
    <title>Spice Corner - Menu</title>
    <link rel="stylesheet" href="menu.css">
</head>
<body>
    <header>
        <h1>Spice Corner</h1>
        <p>Indian Restaurant</p>
    </header>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <main>
        <h2>Our Menu</h2>
        <p>Fresh food at reasonable prices.</p>

        <h3>Starters</h3>
        <div class="food">
            <img src="manchurian.jpeg" alt="Gobi Manchurian">
            <h4>Gobi Manchurian</h4>
            <p>Rs. 100</p>
        </div>
        <div class="food">
            <img src="samosa.jpeg" alt="Veg Samosa">
            <h4>Veg Samosa</h4>
            <p>Rs. 30</p>
        </div>
        <div class="food">>
            <img src="paneer.jpg" alt="Paneer Tikka">
            <h4>Paneer Tikka</h4>
            <p>Rs. 150</p>
        </div>

        <h3>Main Course</h3>
        <div class="food">
            <img src="fried rice.jpeg" alt="Veg Fried Rice">
            <h4>Veg Fried Rice</h4>
            <p>Rs. 120</p>
        </div>
        <div class="food">
            <img src="chicken biriyani.jpeg" alt="Chicken Biryani">
            <h4>Chicken Biryani</h4>
            <p>Rs. 180</p>
        </div>
        <div class="food">
            <img src="Veg-Hakka-Noodles-2-3.jpg" alt="Veg Noodles">
            <h4>Veg Noodles</h4>
            <p>Rs. 110</p>
        </div>

        <h3>Indian Breads</h3>
        <div class="food">
                <img src="chapathi.jpeg" alt="Chapati with Kurma">
                <h4>Chapati with Kurma</h4>
            <p>Rs. 60</p>
        </div>
        
        <h3>Desserts</h3>
        <div class="food">
            <img src="icecream.jpeg" alt="Chocolate Ice Cream">
            <h4>Chocolate Ice Cream</h4>
            <p>Rs. 80</p>
        </div>
        <div class="food">
            <img src="gulabjamun.jpeg" alt="Gulab Jamun">
            <h4>Gulab Jamun</h4>
            <p>Rs. 60</p>
        </div>
        
    <footer>
        <p>Spice Corner Restaurant</p>
        <p>Designed by JEROFIN RENNET J</p>
    </footer>
</body>
</html>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #fff5e6;
    color: #333333;
    text-align: center;
}

header {
    background-color: #fff5e6;
    color: #713f2a;
    padding: 15px;
}

header h1 {
    margin: 5px;
}

nav {
    background-color: #713f2a;
    padding: 15px;
}

nav a {
    color: white;
    text-decoration: none;
    display: inline-block;
    margin: 5px 20px;
}

nav a:hover {
    color: #ffd29a;
}

main {
    padding: 25px 10px;
}

h2 {
    color: #713f2a;
}

footer {
    background-color: #713f2a;
    color: white;
    padding: 12px;
    margin-top: 20px;
}

.food {
    display: inline-block;
    width: 220px;
    background-color: white;
    border: 1px solid #d8b99c;
    padding: 10px;
    margin: 10px;
    vertical-align: top;
}

.food img {
    width: 100%;
    height: 150px;
    object-fit: cover;
}



h3 {
    color: #713f2a;
    margin-top: 30px;
}

<html>
<head>
    
    <title>Spice Corner - Administration</title>
    <link rel="stylesheet" href="administration.css">
</head>
<body>
    <header>
        <h1>Spice Corner</h1>
        <p>Indian Restaurant</p>
    </header>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <main>
       
        <h2>Our Administration</h2>
        <p>Meet our fictional restaurant team.</p>
        <div class="team">
            <div class="person">
                <img src="bheem.jpeg" alt="Bheem">
                <h3>Bheem</h3>
                <p>General Manager</p>
            </div>
            <div class="person">
                <img src="indhumathi.jpeg" alt="Indhumathi">
                <h3>Indhumathi</h3>
                <p>Operations Manager</p>
            </div>
            <div class="person">
                <img src="raju.jpeg" alt="Raju">
                <h3>Raju</h3>
                <p>Head Chef</p>
            </div>
            <div class="person">
                <img src="kalia.jpeg" alt="Kalia">
                <h3>Kalia</h3>
                <p>Finance Manager</p>
            </div>
            <div class="person">
                <img src="dolu.jpeg" alt="Dholu bholu">
                <h3>Dholu bholu</h3>
                <p>Service Managers</p>
            </div>
            <div class="person">
                <img src="jagu.jpeg" alt="Jagu">
                <h3>Jagu</h3>
                <p>Customer Relations Manager</p>
            </div>
        </div>
    </main>

    <footer>
        <p>Spice Corner Restaurant</p>
        <p>Designed by JEROFIN RENNET J</p>
    </footer>
</body>
</html>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #fff5e6;
    color: #333333;
    text-align: center;
}

header {
    background-color: #fff5e6;
    color: #713f2a;
    padding: 15px;
}

header h1 {
    margin: 5px;
}

nav {
    background-color: #713f2a;
    padding: 15px;
}

nav a {
    color: white;
    text-decoration: none;
    display: inline-block;
    margin: 5px 20px;
}

nav a:hover {
    color: #ffd29a;
}

main {
    
    padding: 25px 10px;
}

h2 {
    color: #713f2a;
}

footer {
    background-color: #713f2a;
    color: white;
    padding: 12px;
    margin-top: 20px;
}

.team {
    max-width: 900px;
    margin: auto;
}

.person {
    display: inline-block;
    width: 230px;
    background-color: white;
    border: 1px solid #d8b99c;
    padding: 15px;
    margin: 10px;
    vertical-align: top;
}

.person img {
    width: 150px;
    height: 150px;
    object-fit: contain;
}

<html>
<head>
    <title>Spice Corner - Contact Us</title>
    <link rel="stylesheet" href="contact.css">
</head>
<body>
    <header>
        <h1>Spice Corner</h1>
        <p>Indian Restaurant</p>
    </header>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <main>
        <h2>Contact Us</h2>
        <div class="bg-image">
        <div class="contact">
            <p><b>Address:</b> 10, Main Road, Anna Nagar, Chennai, Tamil Nadu.</p>
            <p><b>Phone:</b> +91 XXXXX XXXXX</p>
            <p><b>Email:</b> spicecorner@example.com</p>
            <p><b>Opening Hours:</b> 11 AM to 10 PM</p>
            <p>These are sample contact details for the assignment.</p>
        </div>
    </main>

    <footer>
        <p>Spice Corner Restaurant</p>
        <p>Designed by JEROFIN RENNET J</p>
    </footer>
</div>
</body>
</html>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #fff5e6;
    color: #333333;
    text-align: center;
}

header {
    background-color: #fff5e6;
    color: #713f2a;
    padding: 15px;
}

header h1 {
    margin: 5px;
}

nav {
    background-color: #713f2a;
    padding: 15px;
}

nav a {
    color: white;
    text-decoration: none;
    display: inline-block;
    margin: 5px 20px;
}

nav a:hover {
    color: #ffd29a;
}

main {
    padding: 25px 10px;
}

h2 {
    color: #713f2a;
}

footer {
    background-color: #713f2a;
    color: white;
    padding: 12px;
    margin-top: 20px;
}

.contact {
    max-width: 500px;
    margin: 20px auto;
    padding: 20px;
    border: 1px solid #d8b99c;
    text-align: left;
}

.bg-image {
    background-image: url(banner4.jpeg);
    background-size: cover;
    background-position: center;
    background-color: #333333;
    color: white;
    padding: 120px 15px;
    margin: 0 auto;
    max-width: 1100px;
}

## OUTPUT:
<img width="1920" height="1080" alt="5a" src="https://github.com/user-attachments/assets/c399ee52-37e2-4079-be89-f2c572ff7eca" />
<img width="1920" height="1080" alt="5b" src="https://github.com/user-attachments/assets/7c1de9cb-33e5-4b6d-93c8-ec03c7e64a3c" />
<img width="1920" height="1080" alt="Untitled design (1)" src="https://github.com/user-attachments/assets/d89a6d7a-050b-4ff2-a4c8-aa98d44d7efa" />
![Uploading Untitled design (3).png…]()


## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
