index.html
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>検査アプリ</title>

<link rel="manifest" href="manifest.json">

<style>
body{
  font-family: -apple-system;
  background:#f5f5f5;
  margin:0;
  padding:20px;
}

.container{
  max-width:420px;
  margin:auto;
}

.card{
  background:#fff;
  border-radius:12px;
  padding:20px;
  margin-bottom:15px;
}

h2{
  margin-top:0;
}

.item{
  display:flex;
  justify-content:space-between;
  margin:10px 0;
}

input[type="text"], input[type="date"]{
  width:100%;
  padding:10px;
  margin-top:5px;
  border-radius:8px;
  border:1px solid #ccc;
}

button{
  width:100%;
  padding:15px;
  border:none;
  border-radius:10px;
  font-size:16px;
}

#startBtn{
  background:#ccc;
  color:#fff;
}

#startBtn.active{
  background:#007aff;
}
</style>
</head>

<body>
<div class="container">

<div class="card">
<h2>情報入力</h2>

<label>名前</label>
<input type="text" id="name">

<label>生年月日</label>
<input type="date" id="birth">

</div>

<div class="card">
<h2>サービス</h2>

<div class="item">Google <input type="checkbox" checked></div>
<div class="item">Apple <input type="checkbox" checked></div>
<div class="item">LINE <input type="checkbox" checked></div>
<div class="item">Yahoo! JAPAN <input type="checkbox" checked></div>
<div class="item">Amazon <input type="checkbox" checked></div>

</div>

<div class="card">
<label>
<input type="checkbox" id="agree">
上記の内容で実施します
</label>
</div>

<button id="startBtn">検査を開始する</button>

</div>

<script>
const agree = document.getElementById("agree");
const startBtn = document.getElementById("startBtn");
const nameInput = document.getElementById("name");
const birthInput = document.getElementById("birth");

function check(){
  if(agree.checked && nameInput.value && birthInput.value){
    startBtn.classList.add("active");
    startBtn.style.transform = "scale(1.05)";
  }else{
    startBtn.classList.remove("active");
    startBtn.style.transform = "scale(1)";
  }
}

agree.addEventListener("change", check);
nameInput.addEventListener("input", check);
birthInput.addEventListener("input", check);

startBtn.addEventListener("click", ()=>{
  if(!startBtn.classList.contains("active")){
    alert("入力してください");
    return;
  }
  alert("検査開始");
});

if("serviceWorker" in navigator){
  navigator.serviceWorker.register("sw.js");
}
</script>

</body>
</html>