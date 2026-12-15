# Ex.05 Complex Problem: Restaurant Website
## Date:2.12.2026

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
```
home.html

<html>
<head>
  <title>Restaurant</title>
  <link rel="stylesheet" href="home.css">
</head>
<body>
    <header>
    <div class="nav">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>
    </header>

    <h1>Alma Mexicana</h1>
    <h2>Welcome to our RESTAURANT</h2>
    <p class="quote"><b>come and have a taste of Mexico!</b></p>
    <p>Enjoy authentic mexican food like grandma made it</p>

    
    
        
    

    <footer>
    <p>Designed by Mohamed Aslam N - (26007392) &copy; 2026</p>
    </footer>
</body>
</html>


home.css


body 
{
    margin: 0;
    background-image: url("tacos.jpg");
    background-size: cover; 
    background-attachment: fixed;  
    color: red; 
}
.nav
{
    background-color: rgb(192, 226, 255);
    border: 5px;
    width: 100%;
    padding: 10px;
    display: flex;
    justify-content: flex-end;
    align-items: center;
}
.nav a
{ 
    color: rgb(139, 0, 32); 
    margin: 0 20px; 
}

footer
{
    background: black;
    color: white;
    text-align: center;
    right: 0;
    left: 0;
    bottom: 0;
    position: absolute;

}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin:25px; 
}
p 
{ 
    text-align: center; 
    font-size: 18px; 
}    



menu.html

menu.html

<html>
<head>
  <title>Menu</title>
  <link rel="stylesheet" href="menu.css">
</head>
<body>
  <div class="nav">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>
  <h1><i>MENU</i></h1>

  <div class="menu-items">
    <div class="card">
        <img src="burritos.jpg">
        <h2>Burritos</h2>
        <p>Rs.120</p>
    </div>
    <div class="card">
        <img src="tacos.jpg">
        <h2>Tacos</h2>
        <p>Rs.60</p>
    </div>
    <div class="card">
        <img src="tamales.jpg">
        <h2>Tamales</h2>
        <p>Rs.70</p>
    </div>
    <div class="card">
        <img src="churros.jpg">
        <h2>Churros</h2>
        <p>Rs. 60</p>
    </div>
    
<footer>
  <p>Designed by Mohamed Aslam N - (26007392) &copy; 2026</p>
</footer>
</body>
</html>

menu.css

body 
{
    margin: 0;
    background-image: url("tacos.jpg");
    background-size: cover;  
    color: rgb(0, 123, 255);
} 
.nav 
{  
    background-color: rgb(234, 237, 240);
    border: 5px;
    width: 100%;
    padding: 10px;
    display: flex;
    justify-content: flex-end;
    align-items: center;
}
.nav a 
{ 
    color: rgb(77, 226, 9); 
    margin: 0 20px; 
}
footer 
{
  background: black;
  color: white;
  text-align: center;
  right: 0;
  left: 0;
  bottom: 0;
  position: absolute;
}
h1 
{ 
    color: whitesmoke; 
    font-size: 80px; 
    margin: 80px 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin:25px;
}
p 
{ 
    text-align: center; 
    font-size: 18px;
}
.menu-items
{
    display: flex;;
    justify-content: space-around;
    gap: 30px;
    margin-top: 200px;
}
.card img
{
    width: 200px; 
    height: 100px; 
    margin: 20px;   
}
.card
{
    background-color: rgb(16, 15, 17);
    width: 200px;
    padding: 50px;
    text-align: center;
}

admin.html


<html>
<head>
  <title>Admin</title>
  <link rel="stylesheet" href="admin.css">
</head>
<body>
  <div class="nav">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>
<h1><i>Administration Team</i></h1>
  <div class="cards">
    <div class="card" align="center"><img src="Screenshot_20261202_185632_WhatsApp.jpg" ><h3>Mohamed Aslam N</h3><p>FOUNDER</p></div>
    <div class="card" align="center"><img src="Screenshot 2026-12-02 104222.png" ><h3>Messi</h3><p>chef</p></div>
    <div class="card" align="center"><img src="Cristiano Ronaldo Portugal Portrait.png" ><h3>Ronaldo</h3><p>Manager</p></div>
    <div class="card" align="center"><img src="Screenshot 2026-12-02 104306.png" ><h3>Mbappe</h3><p>Delivery guy</p></div>
    
  </div>
<footer>
  <p>Designed by Mohamed Aslam N - (26007392) &copy; 2026</p>
  <footer>

</body>
</html>

admin.css



body 
{
    margin: 0;
    background-image: url("tacos.jpg");
    background-size: cover; 
    background-attachment: fixed;  
    color: red; 
}
.nav 
{ 
    background-color: rgb(56, 151, 59); 
    border: 5px; 
    width: 100%; 
    padding: 10px; 
    display: flex;
    justify-content: flex-end; 
    top: 0;
}
.nav a 
{ 
    color: darkblue; 
    margin: 0 20px; 
}
footer 
{
  background: black;
  color: white;
  text-align: center;
  right: 0;
  left: 0;
  bottom: 0;
  position: absolute;
}
h1 
{ 
    color: whitesmoke; 
    font-size: 80px; 
    margin: 80 0 0 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin: 0 0 0 25px; 
}
p 
{ 
    text-align: center; 
    font-size: 18px; 
}
.cards {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 30px;
    padding-bottom: 60px;
}
.card {
    background: rgb(11, 12, 10);
    text-align: center;
    font-size: 18px;
    border-radius: 10px;
    padding: 20px;
    width: 150px;
    
}
.card img {
    width: 150px;
    height: 300px;
    object-fit: cover;
    border-radius: 10px;
}


contact.html


<html>
<head>
  <title>Contact</title>
  <link rel="stylesheet" href="contact.css">
</head>
<body>
  <div class="nav">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>
  <h1>CONTACT</h1>
  <div class="info">
    <h2>Visit us at:</h2>
    <p>719 durate,chalate<br>Colima</p>

    <h2>Phone:</h2>
    <p>+91 7367021773</p>

    <h2>Email ID:</h2>
    <p>alma@gmail.com</p>
  </div>
  <footer>

  <p>Designed by Mohamed Aslam N - (26007392) &copy; 2026</p>
  <footer>
</body>
</html>


contact.css


body 
{
    margin: 0;
    background-image: url("tacos.jpg");
    background-size: cover; 
    background-attachment: fixed;  
    color: rgb(232, 12, 12); 
}
.nav 
{ 
    background-color: rgb(122, 51, 51); 
    border: 5px; 
    width: 100%; 
    padding: 10px; 
    display: flex; 
    justify-content: flex-end;
    top: 0;
}
.nav a
{ 
    color: darkblue; 
    margin: 0 20px; 
}
footer 
{
  background: black;
  color: white;
  text-align: center;
  right: 0;
  left: 0;
  bottom: 0;
  position: absolute;
}


h1 
{ 
    color: rgb(74, 20, 20); 
    font-size: 80px; 
    margin: 80 0 0 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 45px; 
    margin: 25px; 
}
p 
{ 
    text-align: center; 
    font-size: 30px; 
}


```


## OUTPUT:
Home:
![alt text](image-5.png)



menu:
![alt text](image-6.png)


admin:
![alt text](image-7.png)


contact:
![alt text](image-8.png)


 

 

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
