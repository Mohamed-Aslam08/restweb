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
        <title>Alma Mexicana</title>
        <link rel="stylesheet" href="home.css">
    </head>
    <body>
        <div class="menu-item">
            
               <a href="home.html">Home</a>
               <a href="menu.html">admin</a>
               <a href="admin.html">menu</a>
               <a href="contact.html">contact</a>
        </div>     
        
                           >
              <h1>Alma Mexicana</h1>
              <p>
                Modern mexican cuisine where vibrant heritage
                meets seasonal ingredients and unforgettable plates
              </p>
            
        
        <footer>
            <p>Dsigned by Mohamed Aslam N - (26007392) &copy; 2026</p>
        </footer>     
    </body>
</html>

home.css

body 
{
  margin: 0;
  background-image: url('tacos.jpg');
  background-size: cover;
  background-repeat: no-repeat;
}
.menu-item
{
  text-align: right;
  padding: 20px 100px;
  font-size: 30px;
}
.menu-item a
{
  margin-left: 30px;
  color: white;
}
h1
{
  font-size: 100px;
  color: white;
  margin: 0 40px;
}
h2
{
  font-size: 50px;
  color: white;
  margin: 0 40px;
}
h3
{
  font-size: 30px;
  font-style: oblique;
  text-align: center;
  color: white;
}
p
{
  font-size: 24px;
  text-align: center;
  color: white;
}
.photos
{
  display: flex;
  justify-content: center;
  gap: 80px;
  padding: 20px;
}
.photos img
{
  width: 500px;
  height: 300px;
  object-fit: cover;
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




menu.html

<html>
<head>
  <title>Menu</title>
  <link href="menu.css" rel="stylesheet">
</head>
<body>
  <div class="menu-item">
    <a href="home.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="admin.html">Admin</a>
    <a href="contact.html">Contact</a>
  </div>
  <h1>Menu</h1>
 <div class="dish">
    <div class="dish-num"><img src="tamales.jpg" alt="tamales"><h3>Tamales</h3><p>Rs. 200</p></div>
    <div class="dish-num"><img src="burritos.jpg" alt="burritos"><h3>Burritos</h3><p>Rs. 250</p></div>
    <div class="dish-num"><img src="loaded nachos.jpg" alt="loaded nachos"><h3>Loaded Nachos</h3><p>Rs. 100</p></div>
    <div class="dish-num"><img src="tacos.jpg" alt="tacos"><h3>Tacos</h3><p>Rs. 120</p></div>
    <div class="dish-num"><img src="churros.jpg" alt="churros"><h3>Churros</h3><p>Rs. 150</p></div>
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
  background-image: url('tacos.jpg');
  background-size: cover;
  background-repeat: no-repeat;
  background-position: center;
}
.menu-item
{
  text-align: right;
  padding: 30px 100px;
  font-size: 25px;
}
 .menu-item a
{
  margin-left: 35px;
  color: white;
}
h1 
{
  font-size: 100px;
  font-weight: bold;
  font-style: oblique;
  text-align: left;
  line-height: 1.5;
  color: white;
  margin: 0 40px;
}

.dish 
{
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  padding: 20px;
  color: white;
}
.dish-num
{
   background: gold;
    text-align: center;
    font-size: 18px;
    border-radius: 12px;
    padding: 20px;
    width: 140px;
    border: 3px solid gold;
 
}  
 .dish-num img
{
  width: 100%;
  height: 160px;
  object-fit: cover;
  border-radius: 10px;
}
.dish-num h3 
{
   margin: 15px 0 8px; font-size: 20px;
}
.dish-num p 
{
   margin: 0; font-weight: bold; 
}
footer
{
    background: black;
    color: white;
    bottom: 0;
    text-align: center;
    right: 0;
    left: 0;
    bottom: 0;
    position: absolute;
}

admin.html

<html>
<head>
  <title>Admin</title>
  <link href="admin.css" rel="stylesheet">
</head>
<body>
  <div class="menu-item">
    <a href="home.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="admin.html">Admin</a>
    <a href="contact.html">Contact</a>
  </div>
  <h1>Administration Team</h1>
  <div class="crew">
    <div class="c1">
      <img src="Screenshot_20261202_185632_WhatsApp.jpg" alt="Aslam">
      <h3>Mohamed Aslam N</h3>
      <p>CEO</p>
    </div>
    <div class="c1">
      
      <img src="cristiano Ronaldo Portugal Portrait.png" alt="ronaldo">
      <h3>Ronaldo</h3>
      <p>Head chef</p>
    </div>
    <div class="c1">
      <img src="Screenshot 2026-12-02 104222.png" alt="messi">
      <h3>Messi</h3>
      <p>Manager</p>
    </div>
    <div class="c1">
      <img src="Screenshot 2026-12-02 104306.png" alt="mbappe">
      <h3>Mbappe</h3>
      <p>Delivery man</p>
    </div>
  </div>
  <footer>
    <p>Designed by Mohamed Aslam N - (26007392) &copy; 2026</p>
  </footer>
</body>
</html>

admin.css


body 
{
  margin: 0;
  background-image: url('tacos.jpg');
  background-size: cover;
  background-repeat: no-repeat;
  background-position: center;
}
.menu-item 
{
  text-align: right;
  padding: 20px 100px;
  font-size: 30px;
}
.menu-item a 
{
  margin-left: 30px;
  color: white;
}
h1 
{
  font-size: 100px;
  font-weight: bold;
  font-style: oblique;
  text-align: left;
  line-height: 1.5;
  color: white;
  margin: 0 40px;
}
.crew 
{
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  gap: 15px;
  justify-content: center;
  padding: 40px 20px;
}
.c1 
{
  flex: 1;
  min-width: 120px;
  background: black;
  border-radius: 12px;
  padding: 12px;
  text-align: center;
}
.c1 img 
{
  width: 100%;
  height: 180px;
  object-fit: cover;
  border-radius: 12px;
}
.c1 h3 
{
  margin: 10px 0 4px;
  color: white;
}
.c1 p
{
  margin: 0;
  font-size: 14px;
  color: white;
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

contact.html


<html>
<head>
  <title>Contact</title>
  <link href="contact.css" rel="stylesheet">
</head>
<body>
  <div class="menu-item">
    <a href="home.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="admin.html">Admin</a>
    <a href="contact.html">Contact</a>
  </div>
  <h1>Contact</h1>
  <h2 id="1">Visit us at:</h2>
  <h3 id="2">
    7190 Durate chalet,<br>
    Burlington,colima<br>
    95342,Mexico
    
  </h3>
  <h2 id="3">Phone:</h2>
  <h3 id="4">7385041663</h3>
  <h2 id="5">Email ID:</h2>
  <h3 id="6">Alma.restaurant@gmail.com</h3>
  <footer>
    <p>Dsigned by Mohamed Aslam N - (26007392) &copy; 2026</p>
  </footer>
</body>
</html>

contact.css

body 
{
  margin: 0;
  background-image: url('tacos.jpg');
  background-size: cover;
  background-repeat: no-repeat;
  background-position: center;
}
.menu-item
{
  text-align: right;
  padding: 20px 100px;
  font-size: 40px;
}
.menu-item a
{
  margin-left: 30px;
  color: white;
}
h1
{
  font-size: 160px;
  font-weight: bold;
  font-style: oblique;
  text-align: left;
  line-height: 2;
  color: white;
  margin: 0 40px;
}
h2
{
  font-size: 60px;
  font-weight: bold;
  font-style: oblique;
  text-align: left;
  line-height: 2;
  color: black;
  margin: 0 40px;
}
h3
{
  font-size: 40px;
  font-weight: bold;
  font-style: oblique;
  text-align: left;
  line-height: 2;
  color: white;
  margin: 0 40px;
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

```


## OUTPUT:
Home
![alt text](image.png)


menu
![alt text](image-1.png)

admin
![alt text](image-2.png)

contact
![alt text](image-3.png)
 

 

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
