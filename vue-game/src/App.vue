<template>
  <div class="container">
    <h1 class="title">Rwandan Heritage Puzzle 🇷🇼</h1>

    <h2 class="subtitle">
      {{ currentImage.name }}
    </h2>

    <!-- Puzzle Grid -->
    <div class="grid">
      <div
        v-for="(tile, index) in tiles"
        :key="index"
        class="tile"
        :class="{ empty: tile === 0 }"
        @click="moveTile(index)"
        :style="tile !== 0 ? {
          backgroundImage: `url(${currentImage.src})`,
          backgroundSize: '300px 300px',
          backgroundPosition: `${(tile-1)%3 * -100}px ${Math.floor((tile-1)/3) * -100}px`
        } : {}"
      >
        <span v-if="tile !== 0">{{ tile }}</span>
      </div>
    </div>

    <!-- Buttons -->
    <div class="controls">
      <button @click="shuffleTiles">Try Again 🔄</button>
      <button @click="nextImage" :disabled="!won">Next Image ➡</button>
    </div>

    <!-- Result -->
    <div v-if="won" class="result">
      <h3>🎉 You Won!</h3>
      <p><strong>Score:</strong> {{ score }}</p>
      <p><strong>Fun Fact:</strong> {{ currentImage.fact }}</p>
      <p><strong>About:</strong> {{ currentImage.info }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";

/* ---------------- IMAGES ---------------- */
const images = ref([
  {
    name: "PRESIDENT",
    src: new URL('./assets/images/kagame.jpg', import.meta.url).href,
    fact: "He expanded Rwanda’s territory.",
    info: "A powerful king known for military strength."
  },
  {
    name: "INYAMBO",
    src: new URL('./assets/images/inyambo1.jpg', import.meta.url).href,
    fact: "He helped end colonial rule.",
    info: "He played a role in independence movements."
  },
  {
    name: "King Kigeli V Ndahindurwa",
    src: new URL('./assets/images/king3.jpg', import.meta.url).href,
    fact: "He was the last king of Rwanda.",
    info: "He ruled before monarchy ended."
  },
  {
    name: "Queen Mother Kanjogera",
    src: new URL('./assets/images/king4.jpg', import.meta.url).href,
    fact: "She influenced royal decisions.",
    info: "A strong political woman in history."
  },
  {
    name: "King Yuhi V Musinga",
    src: new URL('./assets/images/king5.jpg', import.meta.url).href,
    fact: "He resisted colonial influence.",
    info: "A controversial but important leader."
  },
  {
    name: "King Cyilima Rujugira",
    src: new URL('./assets/images/king6.jpg', import.meta.url).href,
    fact: "Expanded the kingdom greatly.",
    info: "One of Rwanda’s strongest rulers."
  },
  {
    name: "King Gihanga",
    src: new URL('./assets/images/king7.jpg', import.meta.url).href,
    fact: "Legendary founder of Rwanda.",
    info: "Cultural hero in Rwandan history."
  },
  {
    name: "King Rwabugiri",
    src: new URL('./assets/images/king8.jpg', import.meta.url).href,
    fact: "Centralized power strongly.",
    info: "Known for reforms and expansion."
  },
  {
    name: "Queen Nyirarumaga",
    src: new URL('./assets/images/king9.jpg', import.meta.url).href,
    fact: "Respected royal woman.",
    info: "Influential in royal family."
  },
  {
    name: "King Ruganzu Bwimba",
    src: new URL('./assets/images/king10.jpg', import.meta.url).href,
    fact: "Known for bravery.",
    info: "Symbol of sacrifice and heroism."
  }
]);

/* ---------------- STATE ---------------- */
const tiles = ref([]);
const emptyIndex = ref(0);
const won = ref(false);
const score = ref(0);
const currentIndex = ref(0);
const currentImage = ref(images.value[0]);

/* ---------------- SHUFFLE ---------------- */
function shuffleTiles() {
  let arr;
  do {
    arr = [...Array(9).keys()];
    arr.sort(() => Math.random() - 0.5);
  } while (!isSolvable(arr));

  tiles.value = arr;
  emptyIndex.value = arr.indexOf(0);
  won.value = false;
}

/* ---------------- SOLVABLE CHECK ---------------- */
function isSolvable(arr) {
  let inv = 0;
  let nums = arr.filter(n => n !== 0);

  for (let i = 0; i < nums.length; i++) {
    for (let j = i + 1; j < nums.length; j++) {
      if (nums[i] > nums[j]) inv++;
    }
  }
  return inv % 2 === 0;
}

/* ---------------- MOVE ---------------- */
function moveTile(index) {
  if (won.value) return;

  const validMoves = [
    emptyIndex.value - 1,
    emptyIndex.value + 1,
    emptyIndex.value - 3,
    emptyIndex.value + 3
  ];

  if (!validMoves.includes(index)) return;

  [tiles.value[index], tiles.value[emptyIndex.value]] =
    [tiles.value[emptyIndex.value], tiles.value[index]];

  emptyIndex.value = index;

  checkWin();
}

/* ---------------- WIN CHECK ---------------- */
function checkWin() {
  const correct = [1,2,3,4,5,6,7,8,0];

  if (JSON.stringify(tiles.value) === JSON.stringify(correct)) {
    won.value = true;
    score.value += 10;
    unlockNext();
  }
}

/* ---------------- NEXT IMAGE ---------------- */
function nextImage() {
  if (!won.value) return;

  currentIndex.value++;

  if (currentIndex.value >= images.value.length) {
    currentIndex.value = 0;
  }

  currentImage.value = images.value[currentIndex.value];
  shuffleTiles();
}

/* ---------------- UNLOCK SYSTEM ---------------- */
function unlockNext() {
  let unlocked = JSON.parse(localStorage.getItem("unlocked") || "1");

  if (currentIndex.value + 1 > unlocked) {
    localStorage.setItem("unlocked", currentIndex.value + 1);
  }
}

/* ---------------- INIT ---------------- */
onMounted(() => {
  shuffleTiles();
});
</script>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Trebuchet MS', sans-serif;
}

body{
background:
linear-gradient(135deg,#1b4332,#081c15);
}

/* MAIN PAGE */
.container{
max-width:1200px;
margin:auto;
min-height:100vh;
padding:40px 20px;
text-align:center;

background:
linear-gradient(
to bottom,
#f7f1dc,
#efe4c8
);

border-left:12px solid #9c6b30;
border-right:12px solid #9c6b30;
box-shadow:
0 0 30px rgba(0,0,0,.25);
}

/* TITLE */
.title{
font-size:52px;
font-weight:900;
letter-spacing:2px;
color:#6b3e1d;
margin-bottom:15px;
text-shadow:2px 2px 0 #d6b676;
}

.subtitle{
display:inline-block;
margin-bottom:30px;
padding:12px 30px;
background:#fff9ec;
border:3px solid #c49a57;
border-radius:40px;
font-size:28px;
font-weight:bold;
color:#7b3f00;
box-shadow:0 6px 15px rgba(0,0,0,.08);
}

/* GAME LAYOUT */
.grid{
display:grid;
grid-template-columns:repeat(3,110px);
gap:10px;
justify-content:center;

padding:20px;
width:max-content;
margin:30px auto;

background:#2d6a4f;
border:8px solid #d4af37;
border-radius:30px;

box-shadow:
0 14px 35px rgba(0,0,0,.25),
inset 0 0 18px rgba(255,255,255,.2);
}

/* PUZZLE TILES */
.tile{
width:110px;
height:110px;

border-radius:18px;
overflow:hidden;

display:flex;
justify-content:center;
align-items:center;

font-size:22px;
font-weight:900;
color:white;

cursor:pointer;

border:2px solid rgba(255,255,255,.25);

box-shadow:
0 6px 12px rgba(0,0,0,.2);

transition:.25s;
}

.tile:hover{
transform:
translateY(-6px)
scale(1.03);
box-shadow:
0 12px 20px rgba(0,0,0,.3);
}

.empty{
background:
linear-gradient(
145deg,
#d8ccb3,
#b7a98f
);
border:dashed 3px #8a7a63;
box-shadow:none;
}

/* CONTROL PANEL */
.controls{
display:flex;
justify-content:center;
flex-wrap:wrap;
gap:18px;
margin-top:30px;
}

/* BUTTONS COMPLETELY REDESIGNED */
.controls button{
padding:16px 34px;
font-size:18px;
font-weight:bold;

border:none;
border-radius:50px;

background:
linear-gradient(
135deg,
#b8860b,
#ffd166
);

color:#2d1b00;

cursor:pointer;

box-shadow:
0 8px 18px rgba(0,0,0,.2);

transition:.3s;
}

.controls button:hover{
transform:
translateY(-4px)
scale(1.03);
box-shadow:
0 14px 22px rgba(0,0,0,.28);
}

.controls button:active{
transform:scale(.97);
}

.controls button:disabled{
background:#999;
color:white;
cursor:not-allowed;
box-shadow:none;
}

/* WIN CARD (LOOKS LIKE EXHIBIT INFO CARD) */
.result{
margin:50px auto;
max-width:650px;

background:
linear-gradient(
to bottom,
#fffdf6,
#f7edd4
);

padding:35px;

border-radius:30px;
border:5px solid #d4af37;

box-shadow:
0 15px 35px rgba(0,0,0,.18);
}

.result h3{
font-size:38px;
margin-bottom:20px;
color:#8b5e00;
}

.result p{
font-size:20px;
line-height:1.7;
color:#3e2c18;
margin:10px 0;
}

/* OPTIONAL TILE NUMBER BADGE */
.tile span{
background:rgba(0,0,0,.35);
padding:6px 12px;
border-radius:20px;
}

/* MOBILE */
@media(max-width:700px){

.title{
font-size:34px;
}

.subtitle{
font-size:20px;
}

.grid{
grid-template-columns:repeat(3,90px);
}

.tile{
width:90px;
height:90px;
}

.controls{
flex-direction:column;
align-items:center;
}

.controls button{
width:250px;
}

}
</style>