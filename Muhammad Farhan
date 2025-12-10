<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>TaskMoney</title>
<style>
body{font-family:Arial;background:#f2f2f2;margin:0}
header{background:#00b894;color:#fff;padding:15px;text-align:center}
.card{background:#fff;margin:15px;padding:15px;border-radius:8px}
button{background:#00b894;color:#fff;border:none;padding:10px;border-radius:5px;width:100%}
input,select{width:100%;padding:10px;margin:5px 0}
.hidden{display:none}
</style>
</head>

<body>

<header>
<h2>💰 TaskMoney</h2>
<p>Kerjakan misi, dapatkan uang</p>
</header>

<div class="card" id="login">
<h3>Login</h3>
<input id="username" placeholder="Username">
<button onclick="login()">Masuk</button>
</div>

<div class="card hidden" id="dashboard">
<h3>Halo, <span id="user"></span> 👋</h3>
<p>Poin: <b><span id="poin"></span></b></p>
<button onclick="logout()">Logout</button>
</div>

<div class="card hidden" id="mission">
<h3>📌 Misi</h3>
<button onclick="misi(500)">Follow Instagram (+500)</button><br><br>
<button onclick="misi(300)">Join Telegram (+300)</button><br><br>
<button onclick="misi(200)">Like YouTube (+200)</button>
</div>

<div class="card hidden" id="wd">
<h3>💳 Tarik Saldo</h3>
<p>Minimal 1.000 poin</p>

<select id="metode">
<option value="">Pilih Metode</option>
<option>DANA</option>
<option>OVO</option>
<option>ShopeePay</option>
</select>

<input id="nomor" placeholder="Nomor E-Wallet">
<button onclick="withdraw()">Request WD</button>

<p id="status"></p>
</div>

<script>
let user = localStorage.getItem("user");
let poin = localStorage.getItem("poin") || 0;

if(user){ tampil(); }

function login(){
  let u = document.getElementById("username").value;
  if(u==""){ alert("Isi username"); return; }
  localStorage.setItem("user",u);
  localStorage.setItem("poin",0);
  tampil();
}

function logout(){
  localStorage.clear();
  location.reload();
}

function tampil(){
  document.getElementById("login").classList.add("hidden");
  document.getElementById("dashboard").classList.remove("hidden");
  document.getElementById("mission").classList.remove("hidden");
  document.getElementById("wd").classList.remove("hidden");
  document.getElementById("user").innerText=localStorage.getItem("user");
  document.getElementById("poin").innerText=poin;
}

function misi(n){
  poin = parseInt(poin)+n;
  localStorage.setItem("poin",poin);
  document.getElementById("poin").innerText=poin;
  alert("✅ Misi selesai +" + n + " poin");
}

function withdraw(){
  let metode = document.getElementById("metode").value;
  let nomor = document.getElementById("nomor").value;

  if(poin < 1000){ alert("Poin belum cukup"); return; }
  if(metode=="" || nomor==""){ alert("Lengkapi data WD"); return; }

  let data = {
    user:user,
    metode:metode,
    nomor:nomor,
    poin:poin,
    waktu:new Date().toLocaleString()
  };

  localStorage.setItem("WD_"+Date.now(),JSON.stringify(data));

  document.getElementById("status").innerHTML =
  "✅ Request WD berhasil<br>Menunggu transfer admin";

  poin=0;
  localStorage.setItem("poin",0);
  document.getElementById("poin").innerText=0;
}
</script>

</body>
</html>
