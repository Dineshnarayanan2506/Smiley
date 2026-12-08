# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 04.12.2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
smile.html

<html>
<head>
    <title>HTML 5 CANVAS</title>
</head>
<body bgcolor="black">

<canvas id="myCanvas" width="800" height="750">
</canvas>
<script>

var c = document.getElementById("myCanvas");
var ctx = c.getContext("2d");

ctx.beginPath();

ctx.arc(400, 300, 250, 0, 2*Math.PI);
ctx.fillStyle = "yellow";
ctx.fill();
ctx.lineWidth = 2;
ctx.strokeStyle = "black";
ctx.stroke();

ctx.beginPath();
ctx.arc(300, 240, 45, 0, 2*Math.PI);
ctx.fillStyle = "white";
ctx.fill();
ctx.strokeStyle = "black";
ctx.stroke();

ctx.beginPath();
ctx.arc(500, 240, 45, 0, 2*Math.PI);
ctx.fillStyle = "white";
ctx.fill();
ctx.strokeStyle = "black";
ctx.stroke();

ctx.beginPath();
ctx.arc(300, 240, 22, 0, 2*Math.PI);
ctx.fillStyle = "black";
ctx.fill();

ctx.beginPath();
ctx.arc(500, 240, 22, 0, 2*Math.PI);
ctx.fillStyle = "black";
ctx.fill();

ctx.beginPath();
ctx.moveTo(260, 380);
ctx.arc(400, 380, 140, 0, Math.PI);
ctx.lineTo(260, 380);
ctx.fillStyle = "red";
ctx.fill();
ctx.strokeStyle = "black";
ctx.stroke();
ctx.font = "bold 50px italic";
ctx.fillStyle = "white";
ctx.fillText("DINESH N (26019310)", 310, 650);


</script>

</body>
</html>



```



## OUTPUT

![alt text](<emoji/myapp/static/Screenshot (82).png>)
![alt text](<emoji/myapp/static/Screenshot (83).png>)



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
