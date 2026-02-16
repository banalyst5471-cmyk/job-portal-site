diff --git a/index.html b/index.html
new file mode 100644
index 0000000000000000000000000000000000000000..07fcffb215b4d0c4dcfcbca803d3d08bda2b4b42
--- /dev/null
+++ b/index.html
@@ -0,0 +1,336 @@
+<!DOCTYPE html>
+<html>
+<head>
+  <title>Job Portal Pro</title>
+  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
+  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
+
+  <style>
+    * { margin:0; padding:0; box-sizing:border-box; font-family:'Poppins',sans-serif; }
+
+    body {
+      background:
+        radial-gradient(circle at 15% 20%, #fde68a 0%, rgba(253,230,138,0) 35%),
+        radial-gradient(circle at 85% 10%, #bfdbfe 0%, rgba(191,219,254,0) 30%),
+        linear-gradient(135deg, #fdf2f8 0%, #eef2ff 45%, #ecfeff 100%);
+      min-height:100vh;
+      color:#1f2937;
+    }
+
+    .navbar {
+      display:flex;
+      justify-content:space-between;
+      align-items:center;
+      padding:16px 30px;
+      background:linear-gradient(90deg, #4f46e5, #0ea5e9, #14b8a6);
+      box-shadow:0 6px 24px rgba(15, 23, 42, 0.18);
+      color:white;
+    }
+
+    .navbar h2 {
+      color:white;
+      font-weight:700;
+      letter-spacing:0.4px;
+      text-shadow:0 2px 8px rgba(0,0,0,0.25);
+    }
+
+    .navbar a {
+      margin-left:14px;
+      cursor:pointer;
+      font-weight:600;
+      color:#ecfeff;
+      padding:6px 10px;
+      border-radius:8px;
+      transition:all .2s ease;
+    }
+
+    .navbar a:hover {
+      color:white;
+      background:rgba(255,255,255,0.18);
+    }
+
+    .container { padding:40px; }
+    .hidden { display:none; }
+
+    h1, h2, h3 { color:#0f172a; }
+
+    #home h1 {
+      background:linear-gradient(90deg, #7c3aed, #ec4899, #f97316);
+      -webkit-background-clip:text;
+      background-clip:text;
+      color:transparent;
+      font-size:clamp(1.9rem, 3vw, 2.8rem);
+      margin-bottom:10px;
+    }
+
+    #home p {
+      max-width:700px;
+      font-size:1.1rem;
+      color:#334155;
+    }
+
+    .card {
+      background:linear-gradient(155deg, rgba(255,255,255,0.95), rgba(255,255,255,0.82));
+      border:1px solid rgba(148,163,184,0.24);
+      backdrop-filter:blur(4px);
+      padding:25px;
+      border-radius:16px;
+      box-shadow:0 12px 28px rgba(30,41,59,0.12);
+      margin-bottom:20px;
+    }
+
+    input, select {
+      width:100%;
+      padding:12px;
+      margin-bottom:15px;
+      border-radius:8px;
+      border:1px solid #cbd5e1;
+      background:#ffffff;
+      color:#0f172a;
+    }
+
+    input:focus, select:focus {
+      border-color:#6366f1;
+      outline:none;
+      box-shadow:0 0 0 3px rgba(99,102,241,0.2);
+    }
+
+    button {
+      padding:12px 20px;
+      background:linear-gradient(90deg, #2563eb, #8b5cf6);
+      border:none;
+      color:white;
+      border-radius:8px;
+      cursor:pointer;
+      font-weight:600;
+      transition:transform .15s ease, box-shadow .15s ease;
+      box-shadow:0 8px 18px rgba(79,70,229,0.3);
+    }
+
+    button:hover {
+      transform:translateY(-1px);
+      box-shadow:0 10px 20px rgba(79,70,229,0.38);
+    }
+
+    .grid {
+      display:grid;
+      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
+      gap:20px;
+      margin-top:16px;
+    }
+
+    .danger {
+      background:linear-gradient(90deg, #ef4444, #dc2626);
+      box-shadow:0 8px 18px rgba(220,38,38,0.3);
+    }
+
+    .danger:hover {
+      box-shadow:0 10px 20px rgba(220,38,38,0.38);
+    }
+  </style>
+</head>
+
+<body>
+
+<!-- NAVBAR -->
+<div class="navbar">
+  <h2>JobPortal</h2>
+  <div id="navLinks">
+    <a onclick="showPage('home')">Home</a>
+    <a onclick="showPage('jobs')">Jobs</a>
+    <a onclick="showPage('login')">Login</a>
+  </div>
+</div>
+
+<!-- HOME -->
+<div id="home" class="container">
+  <h1>Welcome to Job Portal</h1>
+  <p>Find jobs or post jobs easily.</p>
+</div>
+
+<!-- LOGIN -->
+<div id="login" class="container hidden">
+  <div class="card">
+    <h2>Login / Signup</h2>
+    <input type="email" id="email" placeholder="Email">
+    <input type="password" id="password" placeholder="Password">
+    <select id="role">
+      <option value="user">User</option>
+      <option value="admin">Admin</option>
+    </select>
+    <br><br>
+    <button onclick="signup()">Signup</button>
+    <button onclick="login()">Login</button>
+  </div>
+</div>
+
+<!-- JOBS -->
+<div id="jobs" class="container hidden">
+  <h2>Available Jobs</h2>
+  <div id="jobList" class="grid"></div>
+</div>
+
+<!-- ADMIN DASHBOARD -->
+<div id="admin" class="container hidden">
+  <h2>Admin Dashboard</h2>
+
+  <div class="card">
+    <h3>Post Job</h3>
+    <input type="text" id="jobTitle" placeholder="Job Title">
+    <input type="text" id="companyName" placeholder="Company Name">
+    <button onclick="postJob()">Add Job</button>
+  </div>
+
+  <h3>Manage Jobs</h3>
+  <div id="adminJobList"></div>
+</div>
+
+<script>
+
+/* ================= USER SYSTEM ================= */
+
+function signup() {
+  const email = document.getElementById("email").value;
+  const password = document.getElementById("password").value;
+  const role = document.getElementById("role").value;
+
+  if(!email || !password) {
+    alert("Fill all fields");
+    return;
+  }
+
+  const users = JSON.parse(localStorage.getItem("users")) || [];
+
+  if(users.find(u => u.email === email)) {
+    alert("User already exists");
+    return;
+  }
+
+  users.push({ email, password, role });
+  localStorage.setItem("users", JSON.stringify(users));
+
+  alert("Signup successful");
+}
+
+function login() {
+  const email = document.getElementById("email").value;
+  const password = document.getElementById("password").value;
+
+  const users = JSON.parse(localStorage.getItem("users")) || [];
+  const user = users.find(u => u.email === email && u.password === password);
+
+  if(!user) {
+    alert("Invalid credentials");
+    return;
+  }
+
+  localStorage.setItem("loggedInUser", JSON.stringify(user));
+  updateNavbar();
+  redirectUser(user);
+}
+
+function logout() {
+  localStorage.removeItem("loggedInUser");
+  updateNavbar();
+  showPage("home");
+}
+
+function redirectUser(user) {
+  if(user.role === "admin") {
+    showPage("admin");
+    loadAdminJobs();
+  } else {
+    showPage("jobs");
+    loadJobs();
+  }
+}
+
+function updateNavbar() {
+  const user = JSON.parse(localStorage.getItem("loggedInUser"));
+  const nav = document.getElementById("navLinks");
+
+  if(user) {
+    nav.innerHTML = `
+      <a onclick="showPage('home')">Home</a>
+      <a onclick="showPage('jobs')">Jobs</a>
+      ${user.role === 'admin' ? '<a onclick="showPage(\\'admin\\')">Dashboard</a>' : ''}
+      <a onclick="logout()">Logout</a>
+    `;
+  }
+}
+
+/* ================= JOB SYSTEM ================= */
+
+function postJob() {
+  const title = document.getElementById("jobTitle").value;
+  const company = document.getElementById("companyName").value;
+
+  if(!title || !company) {
+    alert("Fill all fields");
+    return;
+  }
+
+  const jobs = JSON.parse(localStorage.getItem("jobs")) || [];
+  jobs.push({ id: Date.now(), title, company });
+  localStorage.setItem("jobs", JSON.stringify(jobs));
+
+  alert("Job Added");
+  loadAdminJobs();
+}
+
+function loadJobs() {
+  const jobList = document.getElementById("jobList");
+  jobList.innerHTML = "";
+
+  const jobs = JSON.parse(localStorage.getItem("jobs")) || [];
+
+  jobs.forEach(job => {
+    jobList.innerHTML += `
+      <div class="card">
+        <h3>${job.title}</h3>
+        <p>${job.company}</p>
+        <button onclick="alert('Applied Successfully')">Apply</button>
+      </div>
+    `;
+  });
+}
+
+function loadAdminJobs() {
+  const list = document.getElementById("adminJobList");
+  list.innerHTML = "";
+
+  const jobs = JSON.parse(localStorage.getItem("jobs")) || [];
+
+  jobs.forEach(job => {
+    list.innerHTML += `
+      <div class="card">
+        <h3>${job.title}</h3>
+        <p>${job.company}</p>
+        <button class="danger" onclick="deleteJob(${job.id})">Delete</button>
+      </div>
+    `;
+  });
+}
+
+function deleteJob(id) {
+  let jobs = JSON.parse(localStorage.getItem("jobs")) || [];
+  jobs = jobs.filter(job => job.id !== id);
+  localStorage.setItem("jobs", JSON.stringify(jobs));
+  loadAdminJobs();
+}
+
+/* ================= NAVIGATION ================= */
+
+function showPage(id) {
+  document.querySelectorAll(".container").forEach(p => p.classList.add("hidden"));
+  document.getElementById(id).classList.remove("hidden");
+}
+
+/* ================= INIT ================= */
+
+updateNavbar();
+
+</script>
+
+</body>
+</html>
