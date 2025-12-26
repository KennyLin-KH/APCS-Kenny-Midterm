# APCS-Kenny-Midterm

let pigCoors = [250,400];
let hailCoors = [];
let legAngle = 0;
let VelX = 0;
let VelY = 0;
let a = 0;
let c = 0;
function setup() {
  createCanvas(800, 800);
  frameRate(60);
  angleMode(DEGREES);
}

function draw() {
  if (a == 61) {
    a = 0;
  }
  background(106, 46, 46);
  fill('lightblue');
  rect(401,-1,400,802);
  bodyMove();
  fill('pink');
  acceleration();
  gravity();
  movement();
  borders();
  push()
  translate(pigCoors[0],pigCoors[1])
  drawLeg1(legAngle);
  drawLeg2(legAngle);
  drawTail();
  drawBody();
  drawEars();
  drawHead();
  drawNose();
  fill(255,255,255);
  drawEyes();
  fill('black');
  drawNostrils();
  pop()
  legAngle = 0;
  hail();
}
function drawEyes() {
  circle(-3,-8,3);
  circle(3,-8,3);
}
function drawNose() {
  ellipse(0,5,25,17);
}
function drawNostrils() {
  circle(-5,5,5);
  circle(5,5,5);
}
function drawBody() {
  ellipse(60,0,120,70);
}
function drawHead() {
  circle(0,0,45);
}
function drawEars() {
  triangle(-15,-30,-35,-5,-5,-10);
  triangle(15,-30,35,-5,5,-10);
}
function drawLeg1(x) {
if (keyIsPressed) {
  push();
  translate(25, 21);
  rotate(x);
  if (a >= 30) {
    rect(0,0,15,34);
  }
  else {
  rect(0,0,15,29);
  }
  pop();
}
else {
  rect(25,21,15,31);
}
}
function drawLeg2(x) {
  if (keyIsPressed) {
  push();
  translate(75, 21);
  rotate(x);
  if (a >= 30) {
    rect (0,0,15,34);
  }
  else {
  rect(0,0,15,29);
  }
  pop();
  }
  else {
  rect (75,21,15,31);
  }
}
function drawTail() {
  triangle(115,-10,140,-5,115,0);
}
function gravity() {
  if (pigCoors[0] >= 326) {
    VelY += 0.4;
  }
  else {
  VelY += 0.2;
  }
}
function keyPressed() {
  if( key === DOWN_ARROW ) {
    if( pigCoors[0] >= 401 ) {
      pigCoors[1] += 1;
    } else {
      pigCoors[1] += 1
    }
  }
}
function acceleration() {
  if (keyIsDown (UP_ARROW) === true) {
    VelY -= 0.5;
  }
  if (keyIsDown (DOWN_ARROW) === true) {
    VelY += 0.5;
  }
  if (keyIsDown (LEFT_ARROW) === true) {
    VelX -= 0.5;
  }
  if (keyIsDown (RIGHT_ARROW) === true) {
    VelX += 0.5;
  }
}
function movement() {
if (pigCoors[0] >= 326) {
 pigCoors[0] += VelX/2;
 pigCoors[1] += VelY/2;
}
else {
  pigCoors[0] += VelX;
  pigCoors[1] += VelY;
}
}
function bodyMove() 
{
  if (keyIsPressed) {
    legAngle = 30;
    a++;
    if (a >= 30) {
      legAngle = 330;
    }
  }
}
function borders() {
  if (pigCoors[0] > 660) {
    pigCoors[0] = 660;
    VelX *= -0.3;
  }
  if (pigCoors[0] < 35 ) {
    pigCoors[0] = 35;
    VelX *= -0.3;
  }
  if (pigCoors[1] > 748) {
    pigCoors[1] = 748;
    VelY *= -0.3;
  }
  if (pigCoors[1] < 35) {
    pigCoors[1] = 35;
    VelY *= -0.3;
  }
}
function hail() {
if (c < 1) {
  for (let x = 0; x < 10; x++) {
  let y = random(0,255);
  let z = random(0,255);
  let b = random(0,255);
  hailCoors.push(y);
  hailCoors.push(z);
  hailCoors.push(b);
  fill(y,z,b);
  circle(y*3,z*3,b/2);
  }
  c++;
}
else {
  for (let x = 0; x < 10; x++) {
    let y, z, b;
    y = hailCoors[x*3];
    z = hailCoors[x*3+1];
    b = hailCoors[x*3+2];
    fill(y,z,b)
    circle(y*3,z*3,b/2);
  }
}
}
