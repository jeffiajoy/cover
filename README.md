# Ex.06 Book Front Cover Page Design
## Date:10/12/26

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Educational Book Cover</title>

<style>
* {
    box-sizing: border-box;
}

body {
    background: #dce2e8;
    font-family: 'Georgia', serif;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    margin: 0;
}

.book {
    width: 380px;
    min-height: 570px;
    background: #10263e;
    color: white;
    padding: 30px;
    text-align: center;
    position: relative;
    overflow: hidden;
    box-shadow: 8px 10px 25px #777;
    border: 5px solid #d6bd8b;
}

.top {
    color: #d6bd8b;
    font-size: 13px;
    letter-spacing: 4px;
    margin-top: 10px;
}

h1 {
    font-size: 38px;
    line-height: 1.2;
    margin: 25px 0 10px;
    color: #f5e9cf;
    letter-spacing: 2px;
}

.subtitle {
    color: #c6d3df;
    font-size: 14px;
    letter-spacing: 1px;
}

.photo-frame {
    width: 190px;
    height: 210px;
    margin: 25px auto 15px;
    padding: 5px;
    background: #d6bd8b;
    border-radius: 5px;
}

.photo-frame img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
}

.quote {
    font-size: 15px;
    color: #d6bd8b;
    font-style: italic;
    margin-top: 18px;
}

.divider {
    width: 90px;
    border-top: 2px solid #d6bd8b;
    margin: 18px auto;
}

.author {
    font-size: 17px;
    letter-spacing: 3px;
    color: white;
    margin-top: 15px;
}

.footer {
    font-size: 11px;
    color: #b6c4d1;
    letter-spacing: 2px;
    margin-top: 15px;
}
</style>
</head>

<body>

<div class="book">

    <div class="top">THE WORLD OF LEARNING</div>

    <h1>THE POWER<br>OF KNOWLEDGE</h1>

    <p class="subtitle">
        Learn • Explore • Discover
    </p>

    <div class="photo-frame">
        <img src="myphoto.jpeg" alt="Author Photograph">
    </div>

    <p class="quote">
        "Education is the key to a brighter future."
    </p>

    <div class="divider"></div>

    <p class="author">JEFFIA JOY</p>

    <div class="footer">
        KNOWLEDGE • CREATIVITY • SUCCESS
    </div>

</div>

</body>
</html>
```

## OUTPUT:
![alt text](<Screenshot 2026-12-19 230012.png>)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
