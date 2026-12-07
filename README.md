# Ex.07 Restaurant Website
## Date:7/12/2026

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
Publish the website in the given URL.

## PROGRAM:
home.html
```
<html>
<head>
    <title>SAKURA HOUSE</title>
    <meta charset="UTF-8">
    <link rel="stylesheet" href="home.css">
</head>
<body>
<div class="header">
    <div class="head-child1">
        SAKURA HOUSE
    </div>
    <div class="head-child2">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>
</div>
<div class="container">
    <div class="title">
        <h1>SAKURA HOUSE</h1>
    </div>
    <div class="quote-box">
        <p>"A Taste of Japan, A Moment of Bliss."</p>
    </div>
    <div class="offer-box">
        <h2>Japanese New Year Special</h2>
        <p>Celebrate Shogatsu with Sakura House!</p>
        <h3>15% OFF</h3>
        <p>Enjoy our special Japanese dishes on January 1, 2027.</p>
    </div>
    <div class="about">
        <h2>Welcome to Sakura House</h2>
        <p>
            Experience the authentic flavours of Japan at Sakura House.
            Enjoy delicious sushi, ramen, tempura and traditional
            Japanese desserts prepared with care and passion.
        </p>
    </div>
</div>
<footer>
    <p>&copy; 2026 Sakura House | BALSAM - 26014714</p>
</footer>
</body>
</html>
```
html.css
```
body {
    background-color: lavenderblush;
    background-image: url("background.png");
    color: maroon;
    font-size: 18px;
}
.header {
    background-color: pink;
    display: flex;
    justify-content: space-between;
    position: fixed;
    left: 0;
    top: 0;
    width: 97%;
    padding: 10px;
}
.header a {
    color: maroon;
    text-decoration: none;
    margin: 10px;
}
.head-child1 {
    text-align: left;
}
.head-child2 {
    text-align: right;
}
.container {
    margin-top: 80px;
}
.title {
    background-color: pink;
    color: maroon;
    text-align: center;
    padding: 25px;
    margin: 20px;
    border: 2px solid maroon;
}
.quote-box {
    color: moccasin;
    font-size: 22px;
    text-align: center;
    padding: 10px;
}
.offer-box {
    background-color: mistyrose;
    color: maroon;
    text-align: center;
    padding: 20px;
    margin: 20px;
    border: 2px solid pink;
}
.about {
    color: moccasin;
    text-align: center;
    padding: 20px;
}
h2 {
    color: maroon;
}
h3 {
    color: darkred;
}
footer {
    background-color: maroon;
    color: moccasin;
    text-align: center;
    padding: 10px;
}
```
menu.html
```
<html>
<head>
    <title>SAKURA HOUSE - MENU</title>
    <meta charset="UTF-8">
    <link rel="stylesheet" href="menu.css">
</head>
<body>
<div class="header">
    <div class="head-child1">
        SAKURA HOUSE
    </div>
    <div class="head-child2">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>
</div>
<div class="container">
    <div class="title">
        <h1>OUR MENU</h1>
        <p>Discover the flavours of Japan!</p>
    </div>
    <h2>Japanese Specialities</h2>
    <div class="menu-item">
        <h3>1. Sushi</h3>
        <img src="Sushi.jpg" width="200" height="150">
        <p>Japanese rice rolls filled with vegetables.</p>
        <p>Price: ₹299</p>
    </div>
    <div class="menu-item">
        <h3>2. Ramen</h3>
        <img src="Ramen.jpg" width="200" height="150">
        <p>Japanese noodles served in a flavourful broth.</p>
        <p>Price: ₹249</p>
    </div>
    <div class="menu-item">
        <h3>3. Tempura</h3>
        <img src="Tempura.jpg" width="200" height="150">
        <p>Lightly battered and fried vegetables.</p>
        <p>Price: ₹199</p>
    </div>
    <div class="menu-item">
        <h3>4. Onigiri</h3>
        <img src="Onigiri.jpg" width="200" height="150">
        <p>Japanese rice balls with delicious fillings.</p>
        <p>Price: ₹129</p>
    </div>
    <div class="menu-item">
        <h3>5. Takoyaki</h3>
        <img src="Takoyaki.jpg" width="200" height="150">
        <p>Japanese savoury balls with a crispy outside.</p>
        <p>Price: ₹179</p>
    </div>
    <div class="menu-item">
        <h3>6. Udon</h3>
        <img src="udon noodles.jpg" width="200" height="150">
        <p>Thick Japanese noodles served hot.</p>
        <p>Price: ₹299</p>
    </div>
    <div class="menu-item">
        <h3>7. Yakisoba</h3>
        <img src="Yakisoba.jpg" width="200" height="150">
        <p>Japanese stir-fried noodles with vegetables.</p>
        <p>Price: ₹219</p>
    </div>
    <div class="menu-item">
        <h3>8. Miso Soup</h3>
        <img src="Miso soup.jpg" width="200" height="150">
        <p>A traditional Japanese soup.</p>
        <p>Price: ₹199</p>
    </div>
    <div class="menu-item">
        <h3>9. Gyoza</h3>
        <img src="Gyoza.jpg" width="200" height="150">
        <p>Japanese dumplings with vegetable filling.</p>
        <p>Price: ₹189</p>
    </div>
    <div class="menu-item">
        <h3>10. Matcha Ice Cream</h3>
        <img src="Matcha icecream.jpg" width="200" height="150">
        <p>Refreshing green tea flavoured ice cream.</p>
        <p>Price: ₹149</p>
    </div>
    <div class="menu-item">
        <h3>11. Matcha redbean Dorayaki</h3>
        <img src="Matcha Red Bean Dorayaki Recipe.jpg" width="200" height="150">
        <p>Japanese pancakes with sweet filling.</p>
        <p>Price: ₹299</p>
    </div>
    <div class="menu-item">
        <h3>12. Mochi</h3>
        <img src="Mochis.jpg" width="200" height="150">
        <p>Soft Japanese rice cakes.</p>
        <p>Price: ₹159</p>
    </div>
</div>
<footer>
    <p>&copy; 2026 Sakura House | BALSAM - 26014714</p>
</footer>
</body>
</html>
```
menu.css
```
body {
    background-color: lavenderblush;
    background-image: url("background.png");
    color: maroon;
    font-size: 18px;
}
.header {
    background-color: pink;
    display: flex;
    justify-content: space-between;
    position: fixed;
    left: 0;
    top: 0;
    width: 97%;
    padding: 10px;
}
.header a {
    color: maroon;
    text-decoration: none;
    margin: 10px;
}
.head-child1 {
    text-align: left;
}
.head-child2 {
    text-align: right;
}
.container {
    margin-top: 80px;
}
.title {
    background-color: pink;
    color: maroon;
    text-align: center;
    padding: 20px;
}
h2 {
    color: darkred;
    text-align: center;
}
h3 {
    color: maroon;
    font-size: 22px;
    margin: 15px;
}
p {
    color: moccasin;
    font-size: 17px;
}
img {
    width: 150px;
    height: 120px;
    border: 2px solid pink;
    margin: 10px;
}
.menu-item {
    display: inline-block;
    width: 200px;
    margin: 15px;
    text-align: center;
}
footer {
    background-color: maroon;
    color: white;
    text-align: center;
    padding: 10px;
}
```
admin.html
```
<html>
<head>
    <title>SAKURA HOUSE - ADMIN</title>
    <meta charset="UTF-8">
    <link rel="stylesheet" href="admin.css">
</head>
<body>
<div class="header">
    <div class="head-child1">
        SAKURA HOUSE
    </div>
    <div class="head-child2">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>
</div>
<div class="container">
    <div class="title">
        <h1>MEET OUR TEAM</h1>
        <p>The people behind Sakura House</p>
    </div>
    <h2>Our Administration</h2>
    <div class="admin-item">
        <h3>1. Balsam</h3>
        <p>Restaurant Manager</p>
        <img src="Sam.jpeg" width="150">
    </div>
    <div class="admin-item">
        <h3>2. Rithish</h3>
        <p>Head Chef</p>
        <img src="rit.jpeg" width="150">
    </div>
    <div class="admin-item">
        <h3>3. Zhou Yiran</h3>
        <p>Assistant Chef</p>
        <img src="Zhou.jpg" width="150">
    </div>
    <div class="admin-item">
        <h3>4. Sai</h3>
        <p>Finance Manager</p>
        <img src="sai.jpg" width="150">
    </div>
    <div class="admin-item">
        <h3>5. Vijay</h3>
        <p>Customer Relations Manager</p>
        <img src="vijay.jpeg" width="150">
    </div>
    <div class="admin-item">
        <h3>6. Chen zheyuan</h3>
        <p>Operations Manager</p>
        <img src="chen.jpeg" width="150">
    </div>
</div>
<footer>
    <p>&copy; 2026 Sakura House | BALSAM - 26014714</p>
</footer>
</body>
</html>
```
admin.css
```
body {
    background-color: lavenderblush;
    background-image: url("background.png");
    color: maroon;
    font-size: 18px;
}
.header {
    background-color: pink;
    display: flex;
    justify-content: space-between;
    position: fixed;
    left: 0;
    top: 0;
    width: 97%;
    padding: 10px;
}
.header a {
    color: maroon;
    text-decoration: none;
    margin: 10px;
}
.head-child1 {
    text-align: left;
}
.head-child2 {
    text-align: right;
}
.container {
    margin-top: 80px;
}
.title {
    background-color: pink;
    color: maroon;
    text-align: center;
    padding: 20px;
}
h2 {
    color: darkred;
    text-align: center;
}
h3 {
    color: maroon;
    font-size: 22px;
    text-align: center;
}
p {
    color: white;
    font-size: 17px;
    text-align: center;
}
img {
    width: 150px;
    height: 150px;
    border: 2px solid pink;
    margin: 10px;
}
.admin-item {
    display: inline-block;
    width: 200px;
    margin: 15px;
    text-align: center;
}
footer {
    background-color: maroon;
    color: white;
    text-align: center;
    padding: 10px;
}
```
contact.html
```
<html>
<head>
    <title>SAKURA HOUSE - CONTACT</title>
    <meta charset="UTF-8">
    <link rel="stylesheet" href="contact.css">
</head>
<body>
<div class="header">
    <div class="head-child1">
        <a href="home.html">SAKURA HOUSE</a>
    </div>
    <div class="head-child2">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>
</div>
<div class="container">
    <div class="title">
        <h1>CONTACT US</h1>
        <p>We would love to hear from you!</p>
    </div>
    <h2>Get in Touch</h2>
    <h3>Our Address</h3>
    <p>12 Sakura Street, Tokyo, Japan.</p>
    <h3>Phone Number</h3>
    <p>+91 90 1234 5678</p>
    <h3>Email Address</h3>
    <p>sakurahouse@gmail.com</p>
    <h3>Opening Hours</h3>
    <p>Monday - Sunday</p>
    <p>10:00 AM - 10:00 PM</p>
</div>
<footer>
    <p>&copy; 2026 Sakura House | BALSAM - 26014714</p>
</footer>
</body>
</html>
```
contact.css
```
body {
    background-color: lavenderblush;
    background-image: url("background.png");
    color: maroon;
    font-size: 18px;
}
.header {
    background-color: pink;
    display: flex;
    justify-content: space-between;
    position: fixed;
    left: 0;
    top: 0;
    width: 97%;
    padding: 10px;
}
.header a {
    color: maroon;
    text-decoration: none;
    margin: 10px;
}
.head-child1 {
    text-align: left;
}
.head-child2 {
    text-align: right;
}
.container {
    margin-top: 80px;
}
.title {
    background-color: pink;
    color: maroon;
    text-align: center;
    padding: 25px;
}
h2 {
    color: white;
    text-align: center;
}
h3 {
    color: white;
    font-size: 22px;
    text-align: center;
}
p {
    color: moccasin;
    font-size: 18px;
    text-align: center;
    padding: 5px;
}
footer {
    background-color: maroon;
    color: white;
    text-align: center;
    padding: 10px;
}
```


## OUTPUT:
![alt text](image-3.png)
![alt text](image-4.png)
![alt text](image-5.png)
![alt text](image-6.png)


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
