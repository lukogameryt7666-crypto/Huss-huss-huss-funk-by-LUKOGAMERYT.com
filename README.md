
<body>
<div style="text-align:center;color:orange;font-size:22px;
font-weight:bold;margin:20px;">
  MADE BY LUKO GAMER YT
</div>

<div class="player">
  <h1>😂 MRME HUSS HUSS</h1>
  <h2>🔥 HUSS HUSS HUSS 🔥</h2>

  <audio id="sound" src="huss.mp3"></audio>

  <button class="play" onclick="playSound()">▶ PLAY</button>
  <button onclick="pauseSound()">⏸ PAUSE</button>
  <button class="stop" onclick="stopSound()">⏹ STOP</button>

  <p>Volume</p>
  <input type="range" min="0" max="1"
  step="0.01" value="0.8" id="volume">

  <p id="status">Ready to Huss 😂</p>
</div>

<div style="text-align:center;color:orange;
font-size:22px;font-weight:bold;margin:30px;">
  MADE BY LUKO GAMER YT
</div>

<script>
const sound = document.getElementById("sound");
const volume = document.getElementById("volume");

sound.volume = volume.value;
volume.oninput = () => sound.volume = volume.value;

function playSound() {
  sound.play();
  document.getElementById("status").innerText =
  "HUSS HUSS HUSS 🔥";
}

function pauseSound() {
  sound.pause();
}

function stopSound() {
  sound.pause();
  sound.currentTime = 0;
}
</script>
</body>
