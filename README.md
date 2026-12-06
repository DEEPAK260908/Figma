# Figma
Ex08 Event Registration Web Application
Date:
AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

UI DESIGN TOOL:
Figma

DESIGN STEPS:
Step 1:
Use frames to represent screens or sections.

Step 2:
Add column grids for consistent spacing and alignment.

Step 3:
Insert shapes, text, buttons, and icons.

Step 4:
Use Auto Layout for flexible, responsive design.

Step 5:
Define color, text, and effect styles globally for consistency.

Step 6:
Name layers logically and group related elements.

Step 6:
Link frames to show navigation or interactions.

Step 7:
Select the specific frame while generating code using Anima plugin.

CODE:
HTML CODE:
```

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="box" ><img class="event-registration" src="img/event-registration.svg" /></div>
</body>
</html>
```
GLOBAL.CSS:
```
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

```
STYLE.CSS:
```
.box {
  display: flex;
  align-items: flex-start;
  min-width: 1280px;
}

.box .event-registration {
  position: fixed;
  width: 1280px;
  height: 1080px;
  z-index: 1;
}

```

OUTPUT:

<img width="1912" height="1072" alt="image" src="https://github.com/user-attachments/assets/3b3a8ac6-dcbe-4ae3-af5e-e7afdaf0efa4" />


RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
