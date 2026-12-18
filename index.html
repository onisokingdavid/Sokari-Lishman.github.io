
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#071426">
<title>3D Conjunctions Laboratory 7.0</title>

<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/"
  }
}
</script>

<style>
:root {
  --bg:#071426;
  --panel:#10243c;
  --panel2:#16324f;
  --cyan:#35d9ff;
  --green:#55e6a5;
  --gold:#ffd166;
  --white:#eff7ff;
  --muted:#a8bdd1;
  --red:#ff7373;
}
* {box-sizing:border-box}
body {
  margin:0;
  background:var(--bg);
  color:var(--white);
  font-family:Arial,sans-serif;
}
button,select,input {font:inherit}
button {
  background:#17466a;
  color:white;
  border:1px solid #39739a;
  border-radius:10px;
  padding:11px 15px;
  cursor:pointer;
  min-height:44px;
}
button:hover {background:#23658d}
button:disabled {opacity:.4;cursor:not-allowed}
header {
  padding:14px 18px;
  background:#0b1b30;
  border-bottom:1px solid #24435e;
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:12px;
  flex-wrap:wrap;
}
header h1 {font-size:19px;margin:0;color:var(--cyan)}
.stats {display:flex;gap:10px;flex-wrap:wrap}
.stat {
  background:#142d48;
  padding:8px 12px;
  border-radius:9px;
  font-size:13px;
}
nav {
  display:flex;
  overflow-x:auto;
  gap:7px;
  padding:10px;
  background:#0a192b;
}
nav button {white-space:nowrap;font-size:13px}
nav button.active {background:#087fa3;border-color:var(--cyan)}
main {padding:14px;max-width:1500px;margin:auto}
.panel {
  background:var(--panel);
  border:1px solid #294761;
  border-radius:14px;
  padding:16px;
  margin-bottom:14px;
}
h2 {color:var(--cyan);margin-top:0}
h3 {color:var(--gold)}
p {line-height:1.55;color:#d3e2ef}
.small {font-size:13px;color:var(--muted)}
.hidden {display:none!important}
.grid {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(210px,1fr));
  gap:12px;
}
.station {
  background:var(--panel2);
  padding:15px;
  border:1px solid #315674;
  border-radius:12px;
}
.station button {width:100%;margin-top:8px}
#scene {
  width:100%;
  height:390px;
  display:block;
  border-radius:12px;
  background:#071426;
  touch-action:none;
}
.scene-wrap {position:relative}
.scene-hint {
  position:absolute;
  bottom:12px;
  left:12px;
  padding:8px;
  background:#061426dd;
  border-radius:8px;
  font-size:12px;
  pointer-events:none;
}
.word-block {
  display:inline-block;
  background:#174e73;
  border:1px solid var(--cyan);
  border-radius:9px;
  padding:12px;
  margin:5px;
  font-weight:bold;
}
.answer {
  background:#16324e;
  border:1px solid #3a607e;
  padding:12px;
  margin:7px 0;
  border-radius:9px;
  cursor:pointer;
  text-align:left;
  width:100%;
}
.answer.selected {border:2px solid var(--cyan)}
.answer.correct {border:2px solid var(--green)}
.answer.wrong {border:2px solid var(--red)}
input,select {
  background:#071b30;
  color:white;
  border:1px solid #47718e;
  padding:12px;
  border-radius:9px;
  max-width:100%;
}
input {width:100%}
.progress {
  height:12px;
  background:#263d52;
  border-radius:20px;
  overflow:hidden;
  margin:10px 0;
}
.progress div {
  height:100%;
  width:0;
  background:linear-gradient(90deg,#20c8f2,#55e6a5);
}
.feedback {
  padding:12px;
  border-radius:9px;
  margin-top:10px;
  background:#193b50;
}
.good {color:var(--green)}
.bad {color:var(--red)}
footer {
  text-align:center;
  padding:20px;
  color:var(--muted);
}
@media(max-width:600px) {
  #scene {height:300px}
  main {padding:9px}
  header h1 {font-size:16px}
  .panel {padding:12px}
}
</style>
</head>

<body>

<header>
  <h1>🔬 CONJUNCTIONS LAB 7.0</h1>
  <div class="stats">
    <div class="stat">⭐ XP: <b id="xp">0</b></div>
    <div class="stat">🪙 Coins: <b id="coins">0</b></div>
    <div class="stat">🏆 Level: <b id="rank">1</b></div>
  </div>
</header>

<nav id="navigation">
  <button class="active" data-page="home">🏠 Home</button>
  <button data-page="lessons">📚 Lessons</button>
  <button data-page="experiments">🧪 Experiments</button>
  <button data-page="quiz">📝 Quiz</button>
  <button data-page="missions">🚀 Missions</button>
  <button data-page="teacher">🤖 Teacher</button>
  <button data-page="progress">📊 Progress</button>
</nav>

<main>

<!-- HOME -->
<section id="home" class="page">
  <div class="panel">
    <h2>Welcome to the Virtual Grammar Laboratory</h2>
    <p>
      Discover conjunctions, connect words, combine sentences,
      explore clauses and become a Conjunction Master.
    </p>
    <div class="grid">
      <div class="station">
        <h3>📚 Learn</h3>
        <p>Discover the three main conjunction categories.</p>
        <button onclick="showPage('lessons')">Start learning</button>
      </div>
      <div class="station">
        <h3>🧪 Experiment</h3>
        <p>Explore interactive grammar experiments.</p>
        <button onclick="showPage('experiments')">Enter laboratory</button>
      </div>
      <div class="station">
        <h3>📝 Challenge</h3>
        <p>Test your grammar knowledge.</p>
        <button onclick="showPage('quiz')">Start quiz</button>
      </div>
      <div class="station">
        <h3>🚀 Missions</h3>
        <p>Complete learning missions and collect rewards.</p>
        <button onclick="showPage('missions')">View missions</button>
      </div>
    </div>
  </div>

  <div class="panel">
    <h2>🌐 Interactive 3D Grammar Laboratory</h2>
    <div class="scene-wrap">
      <canvas id="scene"></canvas>
      <div class="scene-hint">
        Drag to rotate • Scroll or pinch to zoom • Tap objects to explore
      </div>
    </div>
    <div class="grid">
      <button onclick="rotateScene()">🔄 Rotate view</button>
      <button onclick="zoomScene(1)">🔍 Zoom in</button>
      <button onclick="zoomScene(-1)">🔎 Zoom out</button>
      <button onclick="resetCamera()">Reset camera</button>
    </div>
    <div id="objectInfo" class="feedback">
      Select a 3D grammar station to discover its purpose.
    </div>
  </div>

  <div class="panel">
    <h2>Learning progress</h2>
    <div class="progress"><div id="homeProgress"></div></div>
    <p id="homeProgressText">0% completed</p>
  </div>
</section>

<!-- LESSONS -->
<section id="lessons" class="page hidden">
  <div class="panel">
    <h2>📚 Conjunction Learning Centre</h2>
    <p>Select a topic to explore its explanation and examples.</p>
    <div id="lessonCards" class="grid"></div>
    <div id="lessonContent" class="feedback">
      Choose a lesson to begin.
    </div>
  </div>
</section>

<!-- EXPERIMENTS -->
<section id="experiments" class="page hidden">
  <div class="panel">
    <h2>🧪 Grammar Experiment Centre</h2>
    <p>Practise connecting words and sentences.</p>
    <div class="grid">
      <div class="station">
        <h3>Experiment 1: Connect the Words</h3>
        <p>I like tea. I like coffee.</p>
        <select id="wordExperiment">
          <option value="">Select a conjunction</option>
          <option>and</option>
          <option>but</option>
          <option>because</option>
          <option>unless</option>
        </select>
        <button onclick="checkWordExperiment()">Test connection</button>
        <div id="wordResult"></div>
      </div>

      <div class="station">
        <h3>Experiment 2: Cause and Effect</h3>
        <p>We stayed indoors _____ it was raining.</p>
        <select id="causeExperiment">
          <option value="">Choose</option>
          <option>because</option>
          <option>or</option>
          <option>although</option>
        </select>
        <button onclick="checkCause()">Run experiment</button>
        <div id="causeResult"></div>
      </div>

      <div class="station">
        <h3>Experiment 3: Time Sequence</h3>
        <p>Wash your hands _____ you eat.</p>
        <select id="timeExperiment">
          <option value="">Choose</option>
          <option>before</option>
          <option>but</option>
          <option>nor</option>
        </select>
        <button onclick="checkTime()">Run experiment</button>
        <div id="timeResult"></div>
      </div>

      <div class="station">
        <h3>Experiment 4: Conditional Sentences</h3>
        <p>_____ you study, you will improve.</p>
        <select id="conditionExperiment">
          <option value="">Choose</option>
          <option>If</option>
          <option>Yet</option>
          <option>Nor</option>
        </select>
        <button onclick="checkCondition()">Test condition</button>
        <div id="conditionResult"></div>
      </div>
    </div>
  </div>

  <div class="panel">
    <h2>Sentence Construction Machine</h2>
    <p>Combine these two ideas using a suitable conjunction.</p>
    <p><b>Idea A:</b> The sun was shining.</p>
    <p><b>Idea B:</b> We went outside.</p>
    <select id="sentenceConnector">
      <option value="">Select connector</option>
      <option>and</option>
      <option>because</option>
      <option>although</option>
      <option>unless</option>
    </select>
    <button onclick="buildSentence()">Build sentence</button>
    <div id="sentenceResult" class="feedback"></div>
  </div>

  <div class="panel">
    <h2>Conjunction Sorting Machine</h2>
    <p>Classify the selected conjunction.</p>
    <select id="sortWord">
      <option>and</option>
      <option>because</option>
      <option>either...or</option>
      <option>although</option>
      <option>but</option>
      <option>both...and</option>
      <option>unless</option>
    </select>
    <select id="sortCategory">
      <option value="coordinating">Coordinating</option>
      <option value="subordinating">Subordinating</option>
      <option value="correlative">Correlative</option>
    </select>
    <button onclick="sortConjunction()">Classify</button>
    <div id="sortResult"></div>
  </div>
</section>

<!-- QUIZ -->
<section id="quiz" class="page hidden">
  <div class="panel">
    <h2>📝 Ultimate Conjunction Quiz</h2>
    <p>Choose a difficulty and test your knowledge.</p>
    <select id="difficulty" onchange="startQuiz()">
      <option value="beginner">Beginner</option>
      <option value="easy">Easy</option>
      <option value="elementary">Elementary</option>
      <option value="intermediate">Intermediate</option>
      <option value="upper">Upper Intermediate</option>
      <option value="advanced">Advanced</option>
      <option value="expert">Expert</option>
    </select>
    <div id="quizArea"></div>
  </div>
</section>

<!-- MISSIONS -->
<section id="missions" class="page hidden">
  <div class="panel">
    <h2>🚀 Mission Control Centre</h2>
    <p>Complete missions to earn XP and coins.</p>
    <div id="missionList" class="grid"></div>
  </div>
</section>

<!-- TEACHER -->
<section id="teacher" class="page hidden">
  <div class="panel">
    <h2>🤖 Virtual Grammar Teacher</h2>
    <p>
      Ask a grammar question or enter a topic.
      The local teaching assistant provides prepared explanations.
    </p>
    <input id="teacherQuestion"
      placeholder="Example: Explain coordinating conjunctions">
    <div class="grid">
      <button onclick="askTeacher()">Ask teacher</button>
      <button onclick="startVoice()">🎤 Speak</button>
      <button onclick="repeatTeacher()">🔊 Repeat</button>
      <button onclick="stopVoice()">Stop speech</button>
    </div>
    <div id="teacherAnswer" class="feedback">
      Hello! I am your virtual grammar teacher.
      Ask me about conjunctions.
    </div>
  </div>
</section>

<!-- PROGRESS -->
<section id="progress" class="page hidden">
  <div class="panel">
    <h2>📊 Learner Dashboard</h2>
    <div class="grid">
      <div class="station">⭐ XP <h2 id="totalXP">0</h2></div>
      <div class="station">🪙 Coins <h2 id="totalCoins">0</h2></div>
      <div class="station">📝 Correct answers <h2 id="totalCorrect">0</h2></div>
      <div class="station">🏆 Achievements <h2 id="totalAchievements">0</h2></div>
    </div>
    <h3>Learning level</h3>
    <div id="levelList"></div>
    <h3>Achievements</h3>
    <div id="achievements"></div>
    <button onclick="resetProgress()">Reset all progress</button>
  </div>
</section>

</main>

<footer>
  3D Conjunctions Laboratory Simulator 7.0 |
  Learn • Explore • Experiment • Master
</footer>

<script type="module">
import * as THREE from "three";
import { OrbitControls } from "three/addons/controls/OrbitControls.js";

/* ==========================================
   GAME DATA AND SAVE SYSTEM
========================================== */

const SAVE_KEY = "conjunctionLab70";

let state = {
  xp:0,
  coins:0,
  correct:0,
  completedMissions:[],
  completedLessons:[],
  achievements:[],
  quizBest:0
};

try {
  const saved = JSON.parse(localStorage.getItem(SAVE_KEY));
  if(saved && typeof saved === "object") {
    state = {...state,...saved};
  }
} catch(e) {
  console.warn("Could not load saved progress.",e);
}

function save() {
  try {
    localStorage.setItem(SAVE_KEY,JSON.stringify(state));
  } catch(e) {
    console.warn("Progress could not be saved.",e);
  }
  updateStats();
}

function award(xp,coins=0) {
  state.xp += xp;
  state.coins += coins;
  checkAchievements();
  save();
}

function updateStats() {
  document.getElementById("xp").textContent=state.xp;
  document.getElementById("coins").textContent=state.coins;
  const rank = Math.min(6,1+Math.floor(state.xp/150));
  document.getElementById("rank").textContent=rank;
  document.getElementById("totalXP").textContent=state.xp;
  document.getElementById("totalCoins").textContent=state.coins;
  document.getElementById("totalCorrect").textContent=state.correct;
  document.getElementById("totalAchievements").textContent=state.achievements.length;

  const progress=Math.min(100,Math.round(state.xp/900*100));
  document.getElementById("homeProgress").style.width=progress+"%";
  document.getElementById("homeProgressText").textContent=progress+"% completed";
}

function checkAchievements() {
  const checks=[
    [state.xp>=50,"First Steps"],
    [state.xp>=200,"Grammar Explorer"],
    [state.correct>=5,"Quiz Champion"],
    [state.completedLessons.length>=3,"Lesson Collector"],
    [state.completedMissions.length>=5,"Mission Master"],
    [state.xp>=900,"Conjunction Expert"]
  ];
  checks.forEach(([condition,name])=>{
    if(condition && !state.achievements.includes(name)) {
      state.achievements.push(name);
    }
  });
}

/* ==========================================
   NAVIGATION
========================================== */

window.showPage=function(page) {
  document.querySelectorAll(".page").forEach(el=>el.classList.add("hidden"));
  const target=document.getElementById(page);
  if(target) target.classList.remove("hidden");

  document.querySelectorAll("nav button").forEach(b=>{
    b.classList.toggle("active",b.dataset.page===page);
  });

  if(page==="progress") renderProgress();
  if(page==="missions") renderMissions();
  if(page==="lessons") renderLessons();
  if(page==="quiz" && !document.getElementById("quizArea").children.length) startQuiz();
};

document.querySelectorAll("nav button").forEach(button=>{
  button.addEventListener("click",()=>showPage(button.dataset.page));
});

/* ==========================================
   THREE.JS 3D LABORATORY
========================================== */

let scene,camera,renderer,controls,raycaster,mouse;
let objects=[];
let selectedObject=null;
let animationId=null;

const canvas=document.getElementById("scene");

try {
  scene=new THREE.Scene();
  scene.background=new THREE.Color(0x071426);
  scene.fog=new THREE.Fog(0x071426,12,35);

  camera=new THREE.PerspectiveCamera(50,1,0.1,100);
  camera.position.set(7,6,10);

  renderer=new THREE.WebGLRenderer({
    canvas,
    antialias:true,
    powerPreference:"high-performance"
  });
  renderer.setPixelRatio(Math.min(devicePixelRatio,1.5));
  renderer.shadowMap.enabled=true;
  renderer.shadowMap.type=THREE.PCFSoftShadowMap;

  controls=new OrbitControls(camera,renderer.domElement);
  controls.enableDamping=true;
  controls.minDistance=5;
  controls.maxDistance=20;
  controls.maxPolarAngle=Math.PI/2;

  scene.add(new THREE.HemisphereLight(0xaadfff,0x142238,2));

  const light=new THREE.DirectionalLight(0xffffff,3);
  light.position.set(5,10,6);
  light.castShadow=true;
  scene.add(light);

  const floor=new THREE.Mesh(
    new THREE.PlaneGeometry(30,30),
    new THREE.MeshStandardMaterial({color:0x102b43,roughness:0.8})
  );
  floor.rotation.x=-Math.PI/2;
  floor.position.y=-0.6;
  floor.receiveShadow=true;
  scene.add(floor);

  const grid=new THREE.GridHelper(30,30,0x2386a8,0x23435e);
  grid.position.y=-0.59;
  scene.add(grid);

  const stations=[
    {name:"FANBOYS Station",type:"coordinating",color:0x16bce5,x:-4,z:-2},
    {name:"Subordinate Lab",type:"subordinating",color:0x55d69a,x:0,z:-3},
    {name:"Correlative Lab",type:"correlative",color:0xffc857,x:4,z:-2},
    {name:"Sentence Machine",type:"sentence",color:0xa78bfa,x:-3,z:3},
    {name:"Clause Laboratory",type:"clauses",color:0xff8d8d,x:2,z:3}
  ];

  stations.forEach((item,index)=>{
    const group=new THREE.Group();
    group.position.set(item.x,0,item.z);

    const base=new THREE.Mesh(
      new THREE.CylinderGeometry(1.15,1.25,0.45,32),
      new THREE.MeshStandardMaterial({color:0x173b59,metalness:.4,roughness:.4})
    );
    base.castShadow=true;
    base.receiveShadow=true;
    group.add(base);

    const orb=new THREE.Mesh(
      new THREE.IcosahedronGeometry(.65,2),
      new THREE.MeshStandardMaterial({
        color:item.color,
        emissive:item.color,
        emissiveIntensity:.25,
        metalness:.5,
        roughness:.25
      })
    );
    orb.position.y=1;
    orb.castShadow=true;
    group.add(orb);

    const ring=new THREE.Mesh(
      new THREE.TorusGeometry(.85,.055,12,48),
      new THREE.MeshStandardMaterial({color:item.color})
    );
    ring.rotation.x=Math.PI/2;
    ring.position.y=.55;
    group.add(ring);

    group.userData=item;
    group.userData.orb=orb;
    scene.add(group);
    objects.push(group);
  });

  raycaster=new THREE.Raycaster();
  mouse=new THREE.Vector2();

  function resizeScene() {
    const w=canvas.clientWidth;
    const h=canvas.clientHeight;
    if(!w || !h) return;
    camera.aspect=w/h;
    camera.updateProjectionMatrix();
    renderer.setSize(w,h,false);
  }

  new ResizeObserver(resizeScene).observe(canvas);
  resizeScene();

  function animate(time) {
    animationId=requestAnimationFrame(animate);
    objects.forEach((obj,i)=>{
      obj.userData.orb.rotation.y+=.008;
      obj.userData.orb.position.y=1+Math.sin(time*.0015+i)*.12;
      obj.rotation.y+=.0015;
    });
    controls.update();
    renderer.render(scene,camera);
  }
  animate(0);

  canvas.addEventListener("pointerdown",event=>{
    const rect=canvas.getBoundingClientRect();
    mouse.x=((event.clientX-rect.left)/rect.width)*2-1;
    mouse.y=-((event.clientY-rect.top)/rect.height)*2+1;
    raycaster.setFromCamera(mouse,camera);
    const hits=raycaster.intersectObjects(objects,true);
    if(hits.length) {
      let obj=hits[0].object;
      while(obj.parent && !obj.userData.name) obj=obj.parent;
      if(obj.userData.name) {
        selectedObject=obj;
        const data=obj.userData;
        document.getElementById("objectInfo").innerHTML=
          "<b>"+data.name+"</b><br>"+stationExplanation(data.type);
      }
    }
  });

} catch(error) {
  console.error("3D initialisation error:",error);
  document.getElementById("objectInfo").textContent=
    "The 3D scene could not start. Check WebGL support and internet connection.";
}

function stationExplanation(type) {
  const explanations={
    coordinating:"Explore FANBOYS: for, and, nor, but, or, yet and so.",
    subordinating:"Explore dependent clauses, time, cause, conditions and contrast.",
    correlative:"Explore paired conjunctions such as either...or and both...and.",
    sentence:"C
