# Ex08 Event Registration Web Application
## Date: 8.12.2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
image 1

index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><img class="whatsapp-image" src="img/whatsapp-image-2026-12-08-at-2-22-11-PM-1.png" />
<img class="logo" src="img/logo-1.png" />
<div class="cultural-event-day" > Cultural Event Day</div>
<div class="rectangle" ></div>
<div class="text-wrapper" >login</div>
<div class="div" ></div>
<div class="text-wrapper-2" >register</div></div>
</body>
</html>

globls.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Irish Grover-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Irish Grover-Regular";
  src: local("Irish Grover-Regular");
}

style.css

.iphone-pro {
  background-color: #ffffff;
  width: 100%;
  min-width: 462px;
  min-height: 1005px;
  position: relative;
}

.iphone-pro .whatsapp-image {
  position: absolute;
  top: 0;
  left: 0;
  width: 462px;
  height: 1005px;
  object-fit: cover;
}

.iphone-pro .logo {
  position: absolute;
  top: 291px;
  left: 99px;
  width: 241px;
  height: 212px;
  aspect-ratio: 1.14;
  object-fit: cover;
}

.iphone-pro .cultural-event-day {
  position: absolute;
  top: 520px;
  left: 82px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .rectangle {
  position: absolute;
  top: 602px;
  left: 73px;
  width: 315px;
  height: 58px;
  background-color: #5ebdf0f0;
}

.iphone-pro .text-wrapper {
  position: absolute;
  top: 611px;
  left: 184px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .div {
  position: absolute;
  top: 703px;
  left: 81px;
  width: 307px;
  height: 64px;
  background-color: #66bdee;
}

.iphone-pro .text-wrapper-2 {
  position: absolute;
  top: 712px;
  left: 160px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #0d0c0c;
  font-size: 32px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

image 2

index.html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><img class="whatsapp-image" src="img/whatsapp-image-2026-12-08-at-2-40-51-PM-1.png" />
<div class="text-wrapper" >Solo dance</div>
<div class="div" >Group dance</div>
<div class="text-wrapper-2" >Instrumental Musice</div>
<div class="text-wrapper-3" >Stand-up Comedy</div>
<div class="text-wrapper-4" >Ramp walk</div>
<div class="text-wrapper-5" >Beatboxing</div>
<div class="text-wrapper-6" >Battle of Voices</div>
<div class="rectangle" ></div>
<div class="text-wrapper-7" >Cultural day Events</div></div>
</body>
</html>

globals.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Irish Grover-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Irish Grover-Regular";
  src: local("Irish Grover-Regular");
}

style.css

.iphone-pro {
  background-color: #ffffff;
  width: 100%;
  min-width: 402px;
  min-height: 1005px;
  position: relative;
}

.iphone-pro .whatsapp-image {
  position: absolute;
  top: 0;
  left: 0;
  width: 402px;
  height: 1005px;
  aspect-ratio: 0.56;
  object-fit: cover;
}

.iphone-pro .text-wrapper {
  position: absolute;
  top: 313px;
  left: 109px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .div {
  position: absolute;
  top: 359px;
  left: 100px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-2 {
  position: absolute;
  top: 419px;
  left: 50px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-3 {
  position: absolute;
  top: 472px;
  left: 60px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-4 {
  position: absolute;
  top: 539px;
  left: 115px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-5 {
  position: absolute;
  top: 593px;
  left: 111px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-6 {
  position: absolute;
  top: 660px;
  left: 83px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .rectangle {
  position: absolute;
  top: 145px;
  left: 28px;
  width: 329px;
  height: 48px;
  background-color: #65bced;
}

.iphone-pro .text-wrapper-7 {
  position: absolute;
  top: 149px;
  left: 42px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

image 3

index.html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><img class="whatsapp-image" src="img/whatsapp-image-2026-12-08-at-7-31-08-PM-1.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >Event registration Form</div>
<div class="div" >Full name : _______</div>
<div class="text-wrapper-2" >Gender : _______</div>
<div class="text-wrapper-3" >Age : _______</div>
<div class="text-wrapper-4" >Register no : ______</div>
<div class="text-wrapper-5" >Department : ______</div>
<div class="text-wrapper-6" >Mobile no : _______</div>
<div class="text-wrapper-7" >Email id : _______</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-8" >Register</div></div>
</body>
</html>

globals.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");

* {
    -webkit-font-smoothing: antialiased;
    box-sizing: border-box;
}

html,
body {
    margin: 0px;
    min-height: 100%;
}

/* a blue color as a generic focus style */
button:focus-visible {
    outline: 2px solid #4a90e2 !important;
    outline: -webkit-focus-ring-color auto 5px !important;
}

a {
    text-decoration: none;
}

@font-face {
    font-family: "Irish Grover-Regular";
    src: local("Irish Grover-Regular");
}

style.css

.iphone-pro {
    background-color: #ffffff;
    width: 100%;
    min-width: 402px;
    min-height: 1005px;
    position: relative;
}

.iphone-pro .whatsapp-image {
    position: absolute;
    top: 0;
    left: 0;
    width: 402px;
    height: 1005px;
    aspect-ratio: 0.56;
    object-fit: cover;
}

.iphone-pro .rectangle {
    top: 127px;
    left: 24px;
    width: 360px;
    height: 59px;
    position: absolute;
    background-color: #65bced;
}

.iphone-pro .text-wrapper {
    position: absolute;
    top: 137px;
    left: 24px;
    width: 353px;
    font-family: "Irish Grover-Regular", Helvetica;
    font-weight: 400;
    color: #000000;
    font-size: 32px;
    letter-spacing: 0;
}

.iphone-pro .div {
    position: absolute;
    top: 281px;
    left: 54px;
    font-family: "Irish Grover-Regular", Helvetica;
    font-weight: 400;
    color: #000000;
    font-size: 24px;
    letter-spacing: 0;
    line-height: normal;
}

.iphone-pro .text-wrapper-2 {
    position: absolute;
    top: 333px;
    left: 54px;
    font-family: "Irish Grover-Regular", Helvetica;
    font-weight: 400;
    color: #000000;
    font-size: 24px;
    letter-spacing: 0;
    line-height: normal;
}

.iphone-pro .text-wrapper-3 {
    position: absolute;
    top: 385px;
    left: 62px;
    font-family: "Irish Grover-Regular", Helvetica;
    font-weight: 400;
    color: #000000;
    font-size: 24px;
    letter-spacing: 0;
    line-height: normal;
}

.iphone-pro .text-wrapper-4 {
    position: absolute;
    top: 437px;
    left: 52px;
    font-family: "Irish Grover-Regular", Helvetica;
    font-weight: 400;
    color: #000000;
    font-size: 24px;
    letter-spacing: 0;
    line-height: normal;
}

.iphone-pro .text-wrapper-5 {
    position: absolute;
    top: 489px;
    left: 39px;
    width: 284px;
    font-family: "Irish Grover-Regular", Helvetica;
    font-weight: 400;
}

.iphone-pro .text-wrapper-6 {
    position: absolute;
    top: 541px;
    left: 39px;
    font-family: "Irish Grover-Regular", Helvetica;
    font-weight: 400;
    color: #000000;
    font-size: 24px;
    letter-spacing: 0;
    line-height: normal;
}

.iphone-pro .text-wrapper-7 {
    position: absolute;
    top: 593px;
    left: 41px;
    font-family: "Irish Grover-Regular", Helvetica;
    font-weight: 400;
    color: #000000;
    font-size: 24px;
    letter-spacing: 0;
    line-height: normal;
}

.iphone-pro .rectangle-2 {
    top: 769px;
    left: 70px;
    width: 253px;
    height: 48px;
    position: absolute;
    background-color: #65bced;
}

.iphone-pro .text-wrapper-8 {
    position: absolute;
    top: 779px;
    left: 157px;
    font-family: "Irish Grover-Regular", Helvetica;
    font-weight: 400;
    color: #0f0e0e;
    font-size: 24px;
    letter-spacing: 0;
    line-height: normal;
}

image 4

index.css


  <!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1"/>
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css">
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="iphone-pro">
        <img class="whatsapp-image" src="img/whatsapp-image-2026-12-08-at-7-50-51-PM-1.png" />

        <p class="THANK-YOU-YOU-HAVE">
            THANK YOU<br/>
            YOU HAVE REGISTERED SUCCESSFULLY
            We are eagerly waiting for your participation in this cultural event
        </p>
    </div>
</body>
</html>


globals.css

html,
body {
    margin: 0px;
    min-height: 100%;
}

/* a blue color as a generic focus style */
button:focus-visible {
    outline: 2px solid #4a90e2 !important;
    outline: -webkit-focus-ring-color auto 5px !important;
}

a {
    text-decoration: none;
}

@font-face {
    font-family: "Irish Grover-Regular";
    src: local("Irish Grover-Regular");
}

style.css


.iphone-pro {
    background-color: #ffffff;
    overflow: hidden;
    width: 100%;
    min-width: 402px;
    min-height: 1005px;
    position: relative;
}

.iphone-pro .whatsapp-image {
    position: absolute;
    top: 1px;
    left: 0;
    width: 402px;
    height: 1003px;
    aspect-ratio: 0.56;
    object-fit: cover;
}

.iphone-pro .THANK-YOU-YOU-HAVE {
    position: absolute;
    top: 422px;
    left: 84px;
    width: 331px;
    font-family: "Irish Grover-Regular", Helvetica;
    font-weight: 400;
    color: #000000;
    font-size: 24px;
    letter-spacing: 0;
    line-height: normal;
}
```



## OUTPUT:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a5a19096-2bb6-44e7-97fb-adf49a2de72b" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
