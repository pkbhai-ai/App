<!DOCTYPE html><html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TaskZen</title><style>
:root{
--primary:#4F46E5;
--secondary:#7C3AED;
--bg:#f8fafc;
--card:#ffffff;
--text:#0f172a;
--sub:#64748b;
}

body{
margin:0;
font-family:system-ui;
background:var(--bg);
}

.container{
max-width:500px;
margin:auto;
padding:16px;
}

.nav{
display:flex;
justify-content:space-around;
background:white;
padding:10px;
position:fixed;
bottom:0;
width:100%;
max-width:500px;
}

.nav div{
cursor:pointer;
}

.screen{
display:none;
}

.active{
display:block;
}

.card{
background:white;
padding:16px;
border-radius:16px;
margin:12px 0;
box-shadow:0 5px 15px rgba(0,0,0,0.05);
}

button{
background:var(--primary);
color:white;
border:none;
padding:10px;
border-radius:10px;
cursor:pointer;
}

input{
padding:10px;
width:70%;
border-radius:10px;
border:1px solid #ddd;
}

.task{
display:flex;
justify-content:space-between;
padding:10px;
border-bottom:1px solid #eee;
}

.task.done{
text-decoration:line-through;
opacity:0.6;
}

.timer{
font-size:32px;
text-align:center;
}
</style></head><body><div class="container"><!-- HOME --><div id="home" class="screen active">
<h2>TaskZen</h2>
<div class="card">
<p>🔥 Streak: <span id="streak">0</span></p>
<p>✅ Completed: <span id="doneCount">0</span></p>
</div>
</div><!-- TASK --><div id="tasks" class="screen">
<div class="card">
<input id="taskInput" placeholder="Add task...">
<button onclick="addTask()">Add</button>
</div><div class="card">
<div id="taskList"></div>
</div>
</div><!-- TIMER --><div id="focus" class="screen">
<div class="card">
<div class="timer" id="timer">25:00</div>
<button onclick="startTimer()">Start</button>
<button onclick="resetTimer()">Reset</button>
</div>
</div><!-- PROGRESS --><div id="progress" class="screen">
<div class="card">
<p>Total Tasks: <span id="totalTasks">0</span></p>
<p>Completed: <span id="doneTasks">0</span></p>
</div>
</div><!-- PROFILE --><div id="profile" class="screen">
<div class="card">
<p>TaskZen User</p>
<p>Stay focused 🚀</p>
</div>
</div></div><!-- NAV --><div class="nav">
<div onclick="show('home')">Home</div>
<div onclick="show('tasks')">Tasks</div>
<div onclick="show('focus')">Focus</div>
<div onclick="show('progress')">Progress</div>
<div onclick="show('profile')">Profile</div>
</div><script>
let tasks=JSON.parse(localStorage.getItem("tasks"))||[];
let streak=localStorage.getItem("streak")||0;

function save(){
localStorage.setItem("tasks",JSON.stringify(tasks));
localStorage.setItem("streak",streak);
}

function render(){
let list=document.getElementById("taskList");
list.innerHTML="";
let done=0;

tasks.forEach((t,i)=>{
let div=document.createElement("div");
div.className="task "+(t.done?"done":"");
div.innerHTML=`
<span onclick="toggle(${i})">${t.text}</span>
<button onclick="del(${i})">x</button>
`;
list.appendChild(div);
if(t.done) done++;
});

document.getElementById("doneCount").innerText=done;
document.getElementById("doneTasks").innerText=done;
document.getElementById("totalTasks").innerText=tasks.length;
document.getElementById("streak").innerText=streak;
}

function addTask(){
let input=document.getElementById("taskInput");
if(input.value==="") return;
tasks.push({text:input.value,done:false});
input.value="";
save();
render();
}

function toggle(i){
tasks[i].done=!tasks[i].done;
if(tasks[i].done) streak++;
save();
render();
}

function del(i){
tasks.splice(i,1);
save();
render();
}

render();

function show(id){
document.querySelectorAll(".screen").forEach(s=>s.classList.remove("active"));
document.getElementById(id).classList.add("active");
}

/* TIMER */
let time=1500;
let interval;

function startTimer(){
clearInterval(interval);
interval=setInterval(()=>{
if(time<=0){clearInterval(interval);return;}
time--;
updateTimer();
},1000);
}

function resetTimer(){
time=1500;
updateTimer();
}

function updateTimer(){
let m=Math.floor(time/60);
let s=time%60;
document.getElementById("timer").innerText=
`${m}:${s<10?"0":""}${s}`;
}
</script></body>
</html>
