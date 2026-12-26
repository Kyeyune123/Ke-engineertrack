
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>KE EngineerTrack</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f1f5fb;color:#172746}
header{background:linear-gradient(120deg,#102b62,#075cff,#08a6a6);color:white;padding:25px 18px}
header h1{margin:0;font-size:25px}
header p{margin:7px 0 0}
main{max-width:1050px;margin:25px auto;padding:0 15px}
.card{background:white;padding:22px;border-radius:15px;box-shadow:0 4px 18px #102b6214;margin-bottom:18px}
h2{margin-top:0;color:#12366c}
input,select,button{width:100%;padding:13px;margin:7px 0;border:1px solid #d5deeb;border-radius:8px;font-size:15px}
button{background:#075cff;color:white;border:0;font-weight:bold;cursor:pointer}
button.secondary{background:#e8efff;color:#075cff}
button.danger{background:#b42318}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:15px}
.stat{background:#edf4ff;padding:18px;border-radius:12px}
.stat strong{font-size:23px;display:block;color:#075cff;margin-top:8px}
.hidden{display:none!important}
small{color:#64748b}
#message{padding:12px;border-radius:8px;background:#fff4d6;color:#704d00;margin:10px 0;display:none}
nav{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:15px}
nav button{width:auto;flex:1;min-width:100px}
footer{text-align:center;padding:25px;color:#64748b}
</style>
</head>
<body>

<header>
<h1>KE EngineerTrack</h1>
<p>Engineering Management • Projects • Accountability</p>
</header>

<main>
<div id="message"></div>

<section id="authArea" class="card">
<h2>Welcome to KE EngineerTrack</h2>
<p>Register your engineering workspace or sign in to continue.</p>

<div class="grid">
<div>
<h3>Create an account</h3>
<form id="registerForm">
<input id="regName" placeholder="Your full name" required>
<input id="regEmail" type="email" placeholder="Email address" required>
<input id="regPassword" type="password" placeholder="Create password (minimum 6 characters)" minlength="6" required>
<select id="accountType">
<option value="company">Engineering Company</option>
<option value="individual">Individual Engineer</option>
</select>
<input id="companyName" placeholder="Company name (if applicable)">
<button type="submit">Register – Start Free Trial</button>
</form>
</div>

<div>
<h3>Existing account</h3>
<form id="loginForm">
<input id="loginEmail" type="email" placeholder="Email address" required>
<input id="loginPassword" type="password" placeholder="Password" required>
<button type="submit">Login</button>
</form>
<button class="secondary" id="resetPassword">Forgot password?</button>
</div>
</div>
</section>

<section id="dashboard" class="hidden">
<div class="card">
<h2 id="welcome">Engineering Dashboard</h2>
<p id="accountInfo"></p>
<p id="trialInfo"></p>
<button class="secondary" id="logout">Log out</button>
</div>

<nav>
<button onclick="showSection('overview')">Overview</button>
<button onclick="showSection('projects')">Projects</button>
<button onclick="showSection('team')">Team</button>
<button onclick="showSection('finance')">Finance</button>
<button id="ownerButton" class="hidden" onclick="showSection('owner')">Owner Panel</button>
</nav>

<div id="overview" class="card">
<h2>Workspace Overview</h2>
<div class="grid">
<div class="stat">Active Projects<strong id="projectCount">0</strong></div>
<div class="stat">Team Members<strong>0</strong></div>
<div class="stat">Account Type<strong id="typeDisplay">-</strong></div>
</div>
<p>Welcome to your engineering management workspace.</p>
<p>Project records, team permissions, financial approvals and audit trails will be connected through the secure backend.</p>
</div>

<div id="projects" class="card hidden">
<h2>Projects</h2>
<p>Project management workspace.</p>
<p>Project creation and project records will be enabled after the secure backend is deployed.</p>
</div>

<div id="team" class="card hidden">
<h2>Team Management</h2>
<p>Team invitations, engineer roles and access permissions will be connected in the next development stage.</p>
</div>

<div id="finance" class="card hidden">
<h2>Finance and Accountability</h2>
<p>Project budgets, expenses, approvals and financial reports will be connected in the next development stage.</p>
</div>

<div id="owner" class="card hidden">
<h2>KE EngineerTrack Owner Panel</h2>
<p>Platform owner access is controlled by Firebase custom claims.</p>
<p>Owner management tools will appear after the trusted backend is deployed and your owner account is configured.</p>
</div>
</section>
</main>

<footer>KE EngineerTrack © 2026</footer>

<script src="https://www.gstatic.com/firebasejs/10.14.1/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.14.1/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.14.1/firebase-firestore-compat.js"></script>

<script>
const firebaseConfig = {
  apiKey: "AIzaSyDhT9PYw48d_BRdno4L_uj1CLqfWc5_NFk",
  authDomain: "ke-engineertrack.firebaseapp.com",
  projectId: "ke-engineertrack",
  storageBucket: "ke-engineertrack.firebasestorage.app",
  messagingSenderId: "685538472827",
  appId: "1:685538472827:web:c3ef6dec2edf05982843de"
};

firebase.initializeApp(firebaseConfig);
const auth = firebase.auth();
const db = firebase.firestore();

const $ = id => document.getElementById(id);

function message(text){
  $("message").textContent = text;
  $("message").style.display = "block";
  window.scrollTo({top:0,behavior:"smooth"});
}

function clearMessage(){
  $("message").style.display = "none";
}

function showSection(id){
  ["overview","projects","team","finance","owner"].forEach(section=>{
    $(section).classList.toggle("hidden",section!==id);
  });
}

$("registerForm").addEventListener("submit",async e=>{
  e.preventDefault();
  clearMessage();

  const name=$("regName").value.trim();
  const email=$("regEmail").value.trim();
  const password=$("regPassword").value;
  const type=$("accountType").value;
  const company=$("companyName").value.trim();

  if(type==="company" && !company){
    message("Please enter your company name.");
    return;
  }

  try{
    const result=await auth.createUserWithEmailAndPassword(email,password);
    const now=new Date();
    const trialEnd=new Date(now);
    trialEnd.setDate(trialEnd.getDate()+14);

    await db.collection("users").doc(result.user.uid).set({
      name:name,
      email:email,
      accountType:type,
      companyName:type==="company"?company:"",
      createdAt:firebase.firestore.FieldValue.serverTimestamp(),
      trialStartedAt:firebase.firestore.Timestamp.fromDate(now),
      trialEndsAt:firebase.firestore.Timestamp.fromDate(trialEnd),
      subscriptionStatus:"trial"
    });

    message("Your account has been created. Welcome to KE EngineerTrack!");
  }catch(error){
    message(error.message);
  }
});

$("loginForm").addEventListener("submit",async e=>{
  e.preventDefault();
  clearMessage();

  try{
    await auth.signInWithEmailAndPassword(
      $("loginEmail").value.trim(),
      $("loginPassword").value
    );
  }catch(error){
    message(error.message);
  }
});

$("resetPassword").addEventListener("click",async()=>{
  const email=$("loginEmail").value.trim();
  if(!email){
    message("Enter your email address in the login box first.");
    return;
  }
  try{
    await auth.sendPasswordResetEmail(email);
    message("Password reset email sent. Check your inbox.");
  }catch(error){
    message(error.message);
  }
});

$("logout").addEventListener("click",()=>auth.signOut());

auth.onAuthStateChanged(async user=>{
  clearMessage();

  if(!user){
    $("authArea").classList.remove("hidden");
    $("dashboard").classList.add("hidden");
    return;
  }

  try{
    const doc=await db.collection("users").doc(user.uid).get();

    if(!doc.exists){
      message("Your profile is not available. Please contact the platform administrator.");
      return;
    }

    const data=doc.data();

    $("authArea").classList.add("hidden");
    $("dashboard").classList.remove("hidden");
    $("welcome").textContent="Welcome, "+(data.name||"Engineer");
    $("accountInfo").textContent=
      (data.accountType==="company"?"Company: "+(data.companyName||"Not provided"):"Individual Engineer")+
      " • "+user.email;

    $("typeDisplay").textContent=data.accountType==="company"?"Company":"Individual";

    if(data.trialEndsAt){
      const end=data.trialEndsAt.toDate();
      const remaining=Math.ceil((end-new Date())/86400000);
      $("trialInfo").textContent=remaining>0
        ?"Trial period: "+remaining+" days remaining."
        :"Your trial period has ended. Please contact the platform administrator about subscription.";
    }else{
      $("trialInfo").textContent="Trial status will be checked by the platform backend.";
    }

    const token=await user.getIdTokenResult(true);
    $("ownerButton").classList.toggle("hidden",token.claims.platformOwner!==true);

    showSection("overview");

  }catch(error){
    message("Could not load your account: "+error.message);
  }
});
</script>
</body>
</html>
