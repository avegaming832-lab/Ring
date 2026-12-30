
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A Special Surprise 💍</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  height: 100vh;
  overflow: hidden;
  background: radial-gradient(circle at center, #241522, #080609 70%);
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: Georgia, serif;
  color: white;
}

.scene {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  perspective: 1000px;
}

.heading {
  font-size: 25px;
  letter-spacing: 3px;
  color: #f5d5b9;
  opacity: 0;
  animation: fade 2s 1s forwards;
}

.subtitle {
  margin-top: 12px;
  font-size: 12px;
  letter-spacing: 4px;
  color: #c8a5b7;
  opacity: 0;
  animation: fade 2s 2s forwards;
}

.box-area {
  position: relative;
  width: 220px;
  height: 230px;
  margin-top: 65px;
  animation: float 3s infinite ease-in-out;
}

.box-bottom {
  position: absolute;
  bottom: 10px;
  left: 25px;
  width: 170px;
  height: 115px;
  background: linear-gradient(135deg,#a80037,#410017);
  border: 2px solid #d6a0a9;
  border-radius: 8px 8px 18px 18px;
  box-shadow: 0 20px 50px #000;
}

.box-bottom::after {
  content: "";
  position: absolute;
  left: 75px;
  width: 18px;
  height: 100%;
  background: linear-gradient(90deg,#c9a05a,#ffe8ad,#a87836);
}

.lid {
  position: absolute;
  z-index: 3;
  left: 20px;
  top: 65px;
  width: 180px;
  height: 65px;
  border-radius: 12px;
  background: linear-gradient(135deg,#dc174f,#62001e);
  border: 2px solid #e7b5b9;
  transform-origin: bottom;
  animation: open 3s 2.5s forwards;
  box-shadow: 0 5px 20px #000;
}

.lid::after {
  content: "";
  position: absolute;
  left: 80px;
  height: 100%;
  width: 18px;
  background: linear-gradient(90deg,#c9a05a,#ffe8ad,#a87836);
}

.ring {
  position: absolute;
  z-index: 2;
  width: 75px;
  height: 75px;
  border: 10px solid #d9b66d;
  border-radius: 50%;
  left: 73px;
  top: 92px;
  transform: scale(0);
  box-shadow: 0 0 20px #f9d58b;
  animation: rise 2s 4s forwards;
}

.diamond {
  position: absolute;
  top: -21px;
  left: 17px;
  width: 25px;
  height: 25px;
  background: linear-gradient(135deg,white,#91e8ff,#fff);
  transform: rotate(45deg);
  box-shadow: 0 0 20px white;
}

.sparkle {
  position: absolute;
  color: #ffe6a4;
  font-size: 20px;
  animation: sparkle 2s infinite alternate;
}

.s1 {top: 20%;left: 15%}
.s2 {top: 35%;right: 15%}
.s3 {bottom: 25%;left: 20%}
.s4 {bottom: 20%;right: 20%}

.message {
  margin-top: 35px;
  font-size: 15px;
  letter-spacing: 2px;
  color: #f1c6d6;
  opacity: 0;
  animation: fade 2s 5s forwards;
}

@keyframes open {
  to { transform: rotateX(-115deg) translateY(-25px); }
}

@keyframes rise {
  to { transform: translateY(-55px) scale(1); }
}

@keyframes float {
  50% { transform: translateY(-10px); }
}

@keyframes fade {
  to { opacity: 1; }
}

@keyframes sparkle {
  from { opacity: .2; transform: scale(.6); }
  to { opacity: 1; transform: scale(1.5); }
}
</style>
</head>

<body>
<div class="scene">

  <div class="heading">A SPECIAL SURPRISE</div>
  <div class="subtitle">MADE WITH LOVE</div>

  <div class="box-area">
    <div class="box-bottom"></div>
    <div class="ring">
      <div class="diamond"></div>
    </div>
    <div class="lid"></div>
  </div>

  <div class="message">Something beautiful awaits you ✨</div>

  <div class="sparkle s1">✦</div>
  <div class="sparkle s2">✧</div>
  <div class="sparkle s3">✦</div>
  <div class="sparkle s4">✧</div>

</div>
</body>
</html>
