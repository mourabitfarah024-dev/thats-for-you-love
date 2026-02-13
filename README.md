<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>For Sata ❤️</title>
<style>
body {
  margin: 0;
  background: radial-gradient(circle, #000 0%, #111 100%);
  color: white;
  font-family: 'Arial', sans-serif;
  text-align: center;
  overflow: hidden;
}

#countdown {
  font-size: 80px;
  margin-top: 100px;
}

.cake {
  font-size: 120px;
  cursor: pointer;
  display: none;
  transition: transform 0.3s;
}

.cake:hover {
  transform: scale(1.2);
}

#photo {
  width: 180px;
  height: 180px;
  border-radius: 50%;
  position: absolute;
  left: 50%;
  top: 35%;
  transform: translate(-50%, -50%);
  display: none;
  border: 4px solid white;
}

#message {
  margin-top: 20px;
  font-size: 26px;
  width: 80%;
  margin-left: auto;
  margin-right: auto;
  line-height: 1.5;
  white-space: pre-line;
}

.fire {
  position: absolute;
  font-size: 25px;
  animation: firework 1.5s forwards;
}

@keyframes firework {
  from {opacity:1; transform: translate(0,0);}
  to {opacity:0; transform: translate(var(--x), var(--y));}
}

/* Heart orbit path for text */
.orbit-container {
  position: absolute;
  bottom: 50px;
  left: 50%;
  width: 400px;
  height: 400px;
  transform: translateX(-50%);
  pointer-events: none;
}

.orbit-container span {
  position: absolute;
  font-size: 24px;
  color: #ff4d6d;
}

/* Animation will be handled by JS using setInterval to follow heart path */
</style>
</head>
<body>

<div id="countdown">3</div>
<div class="cake" onclick="startMagic()">🎂</div>

<img id="photo" src="PUT_IMAGE_HERE" alt="Sata">

<div id="message"></div>

<div class="orbit-container" id="orbitContainer"></div>

<audio id="music" loop>
  <source src="https://www.mfiles.co.uk/mp3-downloads/Happy-Birthday-Song.mp3" type="audio/mpeg">
</audio>

<script>
// Countdown
let c = 3;
let counter = setInterval(() => {
  c--;
  document.getElementById("countdown").innerHTML = c > 0 ? c : '';
  if(c == 0){
    clearInterval(counter);
    document.getElementById("countdown").style.display = "none";
    document.querySelector(".cake").style.display = "block";
  }
}, 1000);

// Typing text slowly
let text = "Happy Birthday Sata ❤️\nYou are one of the most beautiful parts of my life.\nMay your days always shine with happiness and love ✨🎂";
let i = 0;
function typeText(){
  if(i < text.length){
    document.getElementById("message").innerHTML += text.charAt(i);
    i++;
    setTimeout(typeText, 100); // slower typing
  }
}

// Fireworks
function fireworks(){
  for(let i=0;i<60;i++){
    let f=document.createElement("div");
    f.className="fire";
    f.innerHTML="✨";

    f.style.left=window.innerWidth/2+"px";
    f.style.top=window.innerHeight/2+"px";

    f.style.setProperty('--x',(Math.random()*800-400)+"px");
    f.style.setProperty('--y',(Math.random()*800-400)+"px");

    document.body.appendChild(f);
    setTimeout(()=>f.remove(),1500);
  }
}

// Heart path text
function startOrbitText() {
  const container = document.getElementById("orbitContainer");
  const text = "I LOVE YOU ".repeat(5); // repeat to fill path
  const letters = text.split("");
  
  letters.forEach((letter, index) => {
    const span = document.createElement("span");
    span.innerText = letter;
    container.appendChild(span);
  });

  let angle = 0;
  setInterval(() => {
    const spans = container.children;
    for(let i=0;i<spans.length;i++){
      const t = (i*20 + angle)*Math.PI/180;
      // Heart parametric equation
      const x = 160 * Math.pow(Math.sin(t),3);
      const y = - (130 * Math.cos(t) - 50 * Math.cos(2*t) - 20 * Math.cos(3*t) - 10 * Math.cos(4*t));
      spans[i].style.left = 200 + x + "px";
      spans[i].style.top = 200 + y + "px";
    }
    angle += 2;
  }, 50);
}

// Start magic on cake click
function startMagic(){
  document.getElementById("music").play();
  document.querySelector(".cake").style.display="none";
  document.getElementById("photo").style.display="block";

  fireworks();
  typeText();
  startOrbitText();
}
</script>

</body>
</html>
