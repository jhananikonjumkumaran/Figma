# Ex08 Event Registration Web Application
## Date:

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
```



## OUTPUT:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a5a19096-2bb6-44e7-97fb-adf49a2de72b" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
