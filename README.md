# Ex.06 Book Front Cover Page Design
## Date:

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
'''
<!DOCTYPE html>
<html>
<head>
    <title>Book Front Cover</title>

    <style>
        body {
            background-color: #e8e0d5;
            font-family: Georgia, serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }

        .book {
            width: 350px;
            height: 500px;
            background: linear-gradient(135deg, #123c45, #1c6470);
            color: white;
            text-align: center;
            padding: 25px;
            box-sizing: border-box;
            border: 8px solid #d4af70;
            box-shadow: 8px 10px 20px gray;
            position: relative;
        }

        .book h3 {
            color: #e8c982;
            letter-spacing: 4px;
            margin-top: 30px;
        }

        .book h1 {
            font-size: 38px;
            margin-top: 55px;
            text-transform: uppercase;
            line-height: 1.3;
        }

        .book img {
            width: 130px;
            height: 130px;
            object-fit: cover;
            border-radius: 50%;
            border: 4px solid #e8c982;
            margin-top: 15px;
        }

        .book p {
            font-size: 17px;
            color: #f5dfb0;
            margin-top: 20px;
        }

        .author {
            position: absolute;
            bottom: 30px;
            left: 0;
            right: 0;
            font-size: 18px;
            letter-spacing: 2px;
            color: #e8c982;
        }

        .line {
            width: 80px;
            height: 3px;
            background-color: #e8c982;
            margin: 15px auto;
        }
    </style>
</head>

<body>

    <div class="book">

        <h3>THE ART OF LIVING</h3>

        <div class="line"></div>

        <h1>Dream<br>Believe<br>Achieve</h1>

        <img src="book_cover.png"
     alt="The Art of Becoming">
        <p>Discover the Power Within You</p>

        <div class="author">
            BY KAVIYA JOTHI
        </div>

    </div>

</body>
</html>
'''

## OUTPUT:
<img width="1024" height="1536" alt="kavya-bookapp" src="https://github.com/user-attachments/assets/9b9373f0-5430-4e6d-a306-7164ab69886f" />


## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
