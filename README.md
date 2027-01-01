<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy New Year 2027</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Playfair+Display:wght@600;700;800&display=swap');
:root{--gold:#f6cf62;--gold2:#ffe9a6;--purple:#8d62c7;--deep:#100c20;--ink:#211633}
*{box-sizing:border-box}html,body{margin:0;min-height:100%;font-family:'DM Sans',sans-serif;background:#100c20;color:#fff;overflow-x:hidden}
body{background:radial-gradient(ellipse at 50% 0%,#38234f 0%,#171027 46%,#090812 100%)}
button{font:inherit;cursor:pointer}
.slide{display:none;min-height:100vh;position:relative;padding:34px 6vw 100px;overflow:hidden}.slide.active{display:flex;flex-direction:column;align-items:center}
.topline{width:min(1100px,100%);display:flex;justify-content:space-between;align-items:center;color:#e9d8ff;font-size:12px;letter-spacing:3px;text-transform:uppercase}
.brand{color:var(--gold);font-weight:800}.counter{opacity:.65}
h1,h2{font-family:'Playfair Display',serif;margin:0;text-align:center}
h1{font-size:clamp(42px,8vw,88px);line-height:1.04;color:var(--gold2);text-shadow:0 5px 35px #f3c95b35}
h2{font-size:clamp(30px,5vw,54px);color:var(--gold2)}
.subtitle{color:#d8c9eb;text-align:center;max-width:700px;line-height:1.7;margin:15px auto 0}
.hero{margin:7vh auto 25px}
.eyebrow{color:#c9a6f4;letter-spacing:5px;font-size:12px;font-weight:700;text-align:center;margin-bottom:17px}
.panel{width:min(780px,100%);background:linear-gradient(135deg,#ffffff12,#ffffff07);border:1px solid #d7b7ff35;border-radius:24px;padding:clamp(20px,4vw,36px);box-shadow:0 20px 80px #0005;backdrop-filter:blur(12px)}
.fact-strip{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;max-width:760px;margin:24px auto 0}.fact-card{border:1px solid #e8c96d55;background:linear-gradient(135deg,#f6cf6218,#c69aff12);border-radius:16px;padding:15px 18px;text-align:center}.fact-card strong{display:block;color:#ffe9a6;font-size:clamp(21px,3vw,30px);font-family:"Playfair Display",serif}.fact-card span{display:block;color:#d8c9eb;font-size:12px;letter-spacing:.5px;margin-top:5px}.question-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:18px;color:#e6d8f7;font-size:13px}
.pill{border:1px solid #e8c96d66;border-radius:50px;padding:7px 12px;color:var(--gold2);font-size:11px;letter-spacing:1px}
.question{font-size:clamp(18px,2.7vw,24px);line-height:1.55;font-weight:700;margin:8px 0 20px}
.answers{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.answer{border:1px solid #c9a6f455;background:#ffffff0a;color:#fff;text-align:left;padding:14px 16px;border-radius:14px;transition:.2s}
.answer:hover{border-color:var(--gold);background:#f6cf621c;transform:translateY(-2px)}
.answer.correct{background:#3c9d6a33;border-color:#7ee0a7}.answer.wrong{background:#b64d5b33;border-color:#ef8790}
.feedback{min-height:48px;color:#f5d98d;line-height:1.5;margin-top:15px;font-size:14px}
.action{border:0;border-radius:50px;padding:13px 24px;font-weight:800;color:#211633;background:linear-gradient(135deg,#ffe9a6,#e7b93f);box-shadow:0 8px 30px #edc44b30;transition:.2s}
.action:hover{transform:translateY(-2px);filter:brightness(1.06)}.action:disabled{opacity:.45;cursor:not-allowed;transform:none}
.actions{display:flex;gap:12px;justify-content:center;flex-wrap:wrap;margin-top:18px}
.progress{height:5px;background:#ffffff18;border-radius:8px;overflow:hidden;margin:0 0 23px}.progress span{display:block;height:100%;width:20%;background:linear-gradient(90deg,var(--purple),var(--gold));transition:.3s}
.math-stage{width:min(1100px,100%);margin:45px auto 0;position:relative;display:flex;flex-direction:column;align-items:center;gap:24px}
.formula-title{font-family:'Playfair Display',serif;font-size:clamp(36px,7vw,78px);font-weight:800;letter-spacing:2px;text-align:center;color:#ffdf82;text-shadow:0 0 22px #f3c95b70,0 0 55px #9a68d566}
.formula-title .purple{color:#c69aff;text-shadow:0 0 24px #a66bea88}
.equations{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;width:100%}
.eq{background:#ffffff0a;border:1px solid #d6b4ff35;border-radius:15px;padding:15px;text-align:center;color:#f1e7ff;font-family:Georgia,serif;font-size:clamp(14px,2vw,19px);line-height:1.6}
.eq b{display:block;color:var(--gold2);font-family:'DM Sans',sans-serif;font-size:10px;letter-spacing:2px;margin-bottom:5px}
#sky{position:absolute;inset:0;width:100%;height:100%;pointer-events:none}
.firework-slide{background:radial-gradient(ellipse at 50% 5%,#32204c 0%,#110c20 60%,#07070d 100%)}
.firework-content{position:relative;z-index:2;width:min(1100px,100%);display:flex;flex-direction:column;align-items:center}
.symbol-intro{margin:10px auto 22px;text-align:center;color:#d9c8ed;line-height:1.6}
.symbol-grid{display:grid;grid-template-columns:repeat(5,1fr);gap:12px;width:min(850px,100%)}
.symbol{aspect-ratio:1;border:1px solid #e6c66c66;border-radius:18px;background:linear-gradient(145deg,#ffffff16,#8c5fc51c);color:var(--gold2);font-family:Georgia,serif;font-size:clamp(24px,4vw,42px);box-shadow:inset 0 0 22px #c89aff0b,0 8px 25px #0003;transition:.25s}
.symbol:nth-child(even){color:#d0aaff;border-color:#c59aff66}.symbol:hover{transform:translateY(-5px) scale(1.04);background:#d9b75b22}
.modal{position:fixed;inset:0;background:#07050bd9;display:none;align-items:center;justify-content:center;padding:20px;z-index:10;backdrop-filter:blur(8px)}.modal.show{display:flex}
.modal-card{width:min(680px,100%);max-height:86vh;overflow-y:auto;background:linear-gradient(145deg,#332147,#171025);border:1px solid #e7c86d88;border-radius:24px;padding:clamp(20px,4vw,30px);box-shadow:0 25px 100px #0009;position:relative}
.modal-symbol{font-family:Georgia,serif;font-size:42px;color:var(--gold);text-align:center}.verse{font-family:'DM Sans',sans-serif;font-size:clamp(15px,2.1vw,18px);line-height:1.75;color:#fff4d4;text-align:left;margin:14px 0 18px;white-space:pre-line}.reference{text-align:center;color:#c9a4f2;font-size:13px;font-weight:700;letter-spacing:1px}.hope{border-top:1px solid #ffffff20;margin-top:16px;padding-top:16px;color:#eee2f8;line-height:1.7;text-align:left;font-size:15px}.verse-label,.hope-label{display:block;color:#f6cf62;font-size:11px;font-weight:800;letter-spacing:1.5px;text-transform:uppercase;margin:0 0 8px}
.close{position:absolute;right:15px;top:12px;border:0;background:transparent;color:#fff;font-size:25px}
.nav{position:fixed;bottom:20px;left:0;right:0;display:flex;justify-content:center;gap:12px;z-index:5;pointer-events:none}.nav button{pointer-events:auto}
.dots{display:flex;gap:7px;align-items:center}.dot{width:7px;height:7px;border-radius:10px;background:#ffffff40}.dot.on{width:24px;background:var(--gold)}
.note{font-size:12px;color:#bdaed0;text-align:center;margin-top:17px}
@media(max-width:650px){.slide{padding:24px 18px 100px}.answers{grid-template-columns:1fr}.equations{grid-template-columns:1fr 1fr}.symbol-grid{grid-template-columns:repeat(4,1fr);gap:8px}.symbol{border-radius:13px}.hero{margin-top:5vh}.topline{font-size:10px;letter-spacing:2px}}

.video-frame{width:min(760px,92vw);margin:0 auto;background:linear-gradient(135deg,#e8c9ff,#f8df9b,#b6e5e8);padding:9px;border-radius:28px;box-shadow:0 22px 80px #0007}
.video-frame video{display:block;width:100%;max-height:68vh;object-fit:contain;background:#090812;border-radius:20px}
.final-firework-title{font-family:'Playfair Display',serif;font-size:clamp(34px,7vw,82px);font-weight:800;line-height:1.15;text-align:center;color:#fff4c9;letter-spacing:2px;text-shadow:0 0 12px #fff,0 0 28px #f6cf62,0 0 65px #d18cff;opacity:0;transform:scale(.65);transition:opacity 1.5s ease,transform 1.5s ease;margin:4vh auto 0}
.final-firework-title span{color:#ffd7f6;text-shadow:0 0 15px #fff,0 0 35px #f18bd5,0 0 75px #a56bff}
.final-firework-title.reveal{opacity:1;transform:scale(1)}
.finale-caption{opacity:0;transition:opacity 2s ease 1s}.finale-caption.reveal{opacity:1}
@media(max-width:650px){.video-frame{padding:6px;border-radius:20px}.video-frame video{max-height:60vh}.final-firework-title{letter-spacing:0}}
</style>
</head>
<body>
<audio id="bgMusic" src="./Tahun%20Baru%201.mp3" autoplay loop preload="auto"></audio>
<button id="musicToggle" class="action" style="position:fixed;top:14px;right:14px;z-index:20;padding:9px 14px;font-size:12px">♫ MUSIK</button>
<section class="slide active" id="slide1">
 <div class="topline"><span class="brand">✦ HELLO, 2027!</span><span class="counter">01 / 05</span></div>
 <div class="hero"><div class="eyebrow">FAKTA MATEMATIKA TAHUN 2027</div><h1>2027: Angka Prima,<br><span style="color:#c69aff">Awal yang Istimewa!</span></h1><p class="subtitle">Tahun 2027 punya fakta yang cukup unik: ia termasuk bilangan prima, jadi hanya bisa dibagi habis oleh 1 dan dirinya sendiri. Yuk, lihat dua fakta singkat ini sebelum mencoba teka-teki matematika yang berbeda-beda.</p>
 <div class="fact-strip"><div class="fact-card"><strong>PRIMA</strong><span>Faktornya hanya 1 dan 2027</span></div><div class="fact-card"><strong>365 HARI</strong><span>52 minggu + 1 hari</span></div></div></div>
 <div class="panel">
  <div class="progress"><span id="progress"></span></div>
  <div class="question-head"><span id="qnum">PERTANYAAN 1 DARI 5</span><span class="pill">LOGIKA MODE: ON</span></div>
  <div class="question" id="question"></div><div class="answers" id="answers"></div>
  <div class="feedback" id="feedback">Pilih satu jawaban yang paling tepat.</div>
  <div class="actions"><button class="action" id="next" disabled>LANJUTKAN →</button></div>
 </div><div class="note">Bacalah setiap pertanyaan dengan saksama sebelum memilih jawaban.</div>
</section>

<section class="slide" id="slide2">
 <div class="topline"><span class="brand">✦ A MOMENT TO REMEMBER</span><span class="counter">02 / 04</span></div>
 <div class="hero"><div class="eyebrow">A LITTLE MEMORY, A NEW CHAPTER</div><h2>Kenangan yang Dibawa,<br><span style="color:#c69aff">Harapan yang Dituju</span></h2>
 <p class="subtitle">Satu cuplikan untuk dikenang, dan banyak alasan untuk melangkah dengan sukacita.</p></div>
 <div class="video-frame">
  <video id="myVideo" controls playsinline preload="metadata">
   <source src="./Video_New_Year_BOSSS.mp4" type="video/mp4">
   Browser Anda tidak mendukung pemutaran video.
  </video>
 </div>
 <p class="note">Tekan tombol putar untuk menyaksikan video.</p>
</section>

<section class="slide firework-slide" id="slide3">
 <canvas id="sky"></canvas>
 <div class="topline" style="position:relative;z-index:2"><span class="brand">✦ A SKY FULL OF POSSIBILITIES</span><span class="counter">03 / 04</span></div>
 <div class="firework-content finale-content">
  <div class="final-firework-title" id="finalFireworkTitle">HAPPY NEW YEAR<br><span>BOSSS!</span></div>
  <p class="subtitle finale-caption">Biarkan setiap cahaya menjadi doa, dan setiap warna menjadi harapan untuk tahun yang baru.</p>
 </div>
</section>

<section class="slide" id="slide4">
 <div class="topline"><span class="brand">✦ A YEAR FULL OF GRACE</span><span class="counter">04 / 04</span></div>
 <div class="firework-content">
  <div class="hero" style="margin:5vh auto 10px">
   <div class="eyebrow">LOOK UP. DREAM BIG. TRUST GOD.</div>
   <h2>Selamat Tahun Baru<br><span style="color:#c69aff">BOSSS!</span></h2>
   <p class="subtitle">Ada 20 pesan firman dan pengharapan untuk menemani langkah di tahun yang baru. Pilih salah satu simbol untuk membacanya.</p>
  </div>
  <div class="symbol-grid" id="symbolGrid"></div>
  <div class="note">✦ Pilih simbol mana saja untuk membuka satu ayat dan harapan ✦</div>
 </div>
</section>
<div class="nav"><button class="action" id="prev" style="display:none">← KEMBALI</button><div class="dots"><span class="dot on"></span><span class="dot"></span><span class="dot"></span><span class="dot"></span></div><button class="action" id="navNext" style="display:none">SLIDE BERIKUTNYA →</button></div>
<div class="modal" id="modal"><div class="modal-card"><button class="close" id="close">×</button><div class="modal-symbol" id="mSymbol"></div><div class="reference" id="mRef"></div><div class="verse"><span class="verse-label">ISI AYAT ALKITAB · TERJEMAHAN BEBAS</span><span id="mVerse"></span></div><div class="hope"><span class="hope-label">PESAN RENUNGAN</span><span id="mHope"></span></div></div></div>
<script>
const questionBank=[
{q:"Sebuah toko memberi diskon 20% untuk barang seharga Rp150.000. Berapa harga setelah diskon?",a:["Rp100.000","Rp110.000","Rp120.000","Rp130.000"],c:2,why:"Diskonnya Rp30.000, jadi harga akhirnya Rp120.000."},
{q:"Angka berikutnya dalam pola 2, 6, 12, 20, 30, ... adalah?",a:["36","40","42","44"],c:2,why:"Selisihnya bertambah 2: +4, +6, +8, +10, lalu +12. Jadi jawabannya 42."},
{q:"Jika 3 mesin membuat 3 kue dalam 3 menit, berapa lama 6 mesin membuat 6 kue dengan kecepatan sama?",a:["3 menit","6 menit","9 menit","18 menit"],c:0,why:"Setiap mesin membuat satu kue dalam 3 menit. Enam mesin dapat membuat enam kue bersamaan."},
{q:"Sebuah persegi memiliki keliling 36 cm. Berapa luasnya?",a:["64 cm²","72 cm²","81 cm²","96 cm²"],c:2,why:"Panjang sisi 36 ÷ 4 = 9 cm. Luasnya 9 × 9 = 81 cm²."},
{q:"Berapa jumlah sudut dalam sebuah segitiga?",a:["90°","180°","270°","360°"],c:1,why:"Jumlah sudut dalam setiap segitiga adalah 180°."},
{q:"Ada 12 lilin menyala. Angin memadamkan 4 lilin. Berapa lilin yang masih menyala?",a:["4","8","12","16"],c:1,why:"Delapan lilin masih menyala; empat lainnya sudah padam."},
{q:"Satu keluarga terdiri dari dua orang tua dan tiga anak. Berapa jumlah jari tangan mereka seluruhnya?",a:["25","40","50","60"],c:2,why:"Ada lima orang, masing-masing memiliki 10 jari tangan. Totalnya 50."},
{q:"Jika hari ini Rabu, hari apakah 100 hari lagi?",a:["Kamis","Jumat","Sabtu","Minggu"],c:1,why:"100 dibagi 7 bersisa 2. Dua hari setelah Rabu adalah Jumat."},
{q:"Bilangan prima terkecil yang lebih besar dari 20 adalah ...",a:["21","22","23","25"],c:2,why:"23 hanya memiliki dua faktor positif, yaitu 1 dan 23."},
{q:"Sebuah angka dikalikan 4 lalu dikurangi 7 menghasilkan 21. Angka itu adalah ...",a:["5","6","7","8"],c:2,why:"4 × 7 − 7 = 21."},
{q:"Berapa banyak sisi pada tiga buah segitiga jika setiap segitiga berdiri sendiri?",a:["6","8","9","12"],c:2,why:"Setiap segitiga memiliki 3 sisi. Jadi 3 × 3 = 9 sisi."},
{q:"Rata-rata dari 6, 8, dan 10 adalah ...",a:["7","8","9","10"],c:1,why:"(6 + 8 + 10) ÷ 3 = 8."},
{q:"Sebuah jam terlambat 5 menit setiap jam. Dalam 4 jam, berapa menit keterlambatannya?",a:["10 menit","15 menit","20 menit","25 menit"],c:2,why:"5 menit × 4 jam = 20 menit."},
{q:"Jika setengah dari suatu bilangan adalah 18, berapa bilangan tersebut?",a:["9","18","36","54"],c:2,why:"Bilangan itu adalah 18 × 2 = 36."},
{q:"Ada 4 kotak. Setiap kotak berisi 6 bola, lalu 5 bola diambil. Berapa bola yang tersisa?",a:["19","20","24","29"],c:0,why:"Awalnya ada 24 bola. Setelah diambil 5, tersisa 19."},
{q:"Manakah yang nilainya paling besar?",a:["0,7","⅔","0,68","⅗"],c:0,why:"0,7 lebih besar daripada 0,68, ⅔ (sekitar 0,667), dan ⅗ (0,6)."},
{q:"Sebuah pola berulang: lingkaran, segitiga, persegi, lingkaran, segitiga, ... Bentuk berikutnya?",a:["Lingkaran","Segitiga","Persegi","Bintang"],c:2,why:"Urutannya berulang setiap tiga bentuk. Setelah segitiga, muncul persegi."},
{q:"Berapa hasil 15% dari 200?",a:["15","20","30","35"],c:2,why:"0,15 × 200 = 30."},
{q:"Dua bilangan berjumlah 25. Salah satunya 9. Bilangan lainnya adalah ...",a:["14","15","16","17"],c:2,why:"25 − 9 = 16."},
{q:"Sebuah mobil menempuh 60 km dalam 1 jam. Dengan kecepatan tetap, berapa jarak dalam 2,5 jam?",a:["120 km","130 km","150 km","180 km"],c:2,why:"60 × 2,5 = 150 km."}
];
let questions=[];
function newQuestionSet(){questions=[...questionBank].sort(()=>Math.random()-.5).slice(0,5);qi=0;score=0;renderQ();}

let qi=0,answered=false,score=0;
const $=id=>document.getElementById(id);
function renderQ(){let q=questions[qi];$('qnum').textContent=`PERTANYAAN ${qi+1} DARI 5`;$('question').textContent=q.q;$('answers').innerHTML='';$('feedback').textContent='Pilih satu jawaban yang paling tepat.';$('progress').style.width=((qi+1)*20)+'%';$('next').disabled=true;$('next').textContent=qi===4?'LIHAT HASIL →':'LANJUTKAN →';answered=false;q.a.forEach((v,i)=>{let b=document.createElement('button');b.className='answer';b.textContent=String.fromCharCode(65+i)+'. '+v;b.onclick=()=>choose(i,b);$('answers').appendChild(b)})}
function choose(i,b){if(answered)return;answered=true;let q=questions[qi];[...$('answers').children].forEach((x,j)=>{x.disabled=true;if(j===q.c)x.classList.add('correct')});if(i===q.c){score++;$('feedback').textContent='Tepat! '+q.why}else{b.classList.add('wrong');$('feedback').textContent='Belum tepat. '+q.why}$('next').disabled=false}
$('next').onclick=()=>{if(qi<4){qi++;renderQ()}else{$('question').textContent=`Skor kamu ${score} dari 5!`; $('answers').innerHTML='';$('feedback').textContent=score===5?'Sempurna! Logikamu siap menyambut 2027. ✨':'Terima kasih sudah mencoba! Tahun baru bukan soal selalu benar, tetapi terus belajar.';$('next').textContent='BUKA TAHUN 2027 →';$('next').onclick=()=>showSlide(1)}};
let slide=0,quizHasStarted=false;function showSlide(n){if(n===0&&quizHasStarted)newQuestionSet();if(n===0)quizHasStarted=true;slide=n;if(n===2){$('finalFireworkTitle').classList.remove('reveal');document.querySelector('.finale-caption').classList.remove('reveal');$('finalFireworkTitle').style.opacity='0';$('finalFireworkTitle').style.transform='scale(.65)';}document.querySelectorAll('.slide').forEach((s,i)=>s.classList.toggle('active',i===n));document.querySelectorAll('.dot').forEach((d,i)=>d.classList.toggle('on',i===n));$('prev').style.display=n?'block':'none';$('navNext').style.display=n<3?'block':'none';$('navNext').textContent=n===1?'LIHAT PERTUNJUKAN KEMBANG API →':(n===2?'BUKA PESAN UNTUK KAK NIA →':'SLIDE BERIKUTNYA →');if(n===2)startFireworks();if(n!==2){fwStarted=false}if(n!==1){$('myVideo').pause()}}
$('navNext').onclick=()=>showSlide(Math.min(3,slide+1));$('prev').onclick=()=>showSlide(Math.max(0,slide-1));
const blessings=[["Ayub 42:2","Aku tahu bahwa Engkau sanggup melakukan segala sesuatu, dan tidak ada satu pun rencana-Mu yang dapat digagalkan.","Tuhan berkuasa atas segala sesuatu. Apa yang telah direncanakan-Nya tidak dapat digagalkan oleh keadaan apa pun."],["Yesaya 55:8–9","Sebab rancangan-Ku bukanlah rancanganmu, dan jalanmu bukanlah jalan-Ku, demikianlah firman TUHAN. Seperti tingginya langit dari bumi, demikianlah tingginya jalan-Ku dari jalanmu dan rancangan-Ku dari rancanganmu.","Tidak semua hal akan berjalan sesuai pemikiran kita. Belajarlah mempercayai bahwa rancangan Tuhan lebih luas daripada yang dapat kita pahami."],["Mazmur 20:4","Kiranya Ia memberikan kepadamu apa yang diinginkan hatimu dan menjadikan segala rencanamu berhasil.","Bawalah setiap harapan dan kerinduan dalam doa. Biarlah Tuhan menuntun semuanya sesuai kehendak-Nya."],["Yesaya 41:10","Janganlah takut, sebab Aku menyertai engkau; janganlah bimbang, sebab Aku ini Allahmu. Aku akan meneguhkan engkau, bahkan menolong engkau; Aku akan memegang engkau dengan tangan kanan-Ku yang membawa kemenangan.","Jangan biarkan ketakutan menghalangi langkahmu. Tuhan memberikan kekuatan dan pertolongan dalam menghadapi setiap keadaan."],["Roma 15:13","Semoga Allah, sumber pengharapan, memenuhi kamu dengan segala sukacita dan damai sejahtera dalam iman, supaya oleh kekuatan Roh Kudus kamu berlimpah-limpah dalam pengharapan.","Pengharapan sejati bersumber dari Tuhan. Kiranya hidupmu dipenuhi sukacita dan damai sejahtera karena percaya kepada-Nya."],["Pengkhotbah 3:1","Untuk segala sesuatu ada waktunya, untuk apa pun di bawah langit ada saatnya.","Setiap hal memiliki waktunya. Tidak perlu terburu-buru, sebab ada proses yang perlu dijalani sebelum sesuatu terjadi."],["Amsal 3:5–6","Percayalah kepada TUHAN dengan segenap hatimu, dan janganlah bersandar pada pengertianmu sendiri. Akuilah Dia dalam segala lakumu, maka Ia akan meluruskan jalanmu.","Percayakan keputusan dan perjalanan hidupmu kepada Tuhan. Jangan hanya mengandalkan pemahaman sendiri."],["Yeremia 29:11","Sebab Aku ini mengetahui rancangan-rancangan yang ada pada-Ku mengenai kamu, demikianlah firman TUHAN, yaitu rancangan damai sejahtera dan bukan rancangan kecelakaan, untuk memberikan kepadamu hari depan yang penuh harapan.","Tuhan memiliki rancangan yang membawa pengharapan. Masa depan tidak harus dipandang dengan ketakutan."],["Filipi 4:13","Segala perkara dapat kutanggung di dalam Dia yang memberi kekuatan kepadaku.","Kekuatan untuk menghadapi berbagai keadaan berasal dari Kristus, bukan semata-mata dari kemampuan diri sendiri."],["Mazmur 37:4–5","Bergembiralah karena TUHAN, maka Ia akan memberikan kepadamu apa yang diinginkan hatimu. Serahkanlah hidupmu kepada TUHAN dan percayalah kepada-Nya, dan Ia akan bertindak.","Jadikan Tuhan sebagai pusat kehidupan. Serahkan rencana dan harapanmu kepada-Nya dengan penuh kepercayaan."],["Ratapan 3:22–23","Tak berkesudahan kasih setia TUHAN, tak habis-habisnya rahmat-Nya; selalu baru tiap pagi, besar kesetiaan-Mu!","Kegagalan kemarin tidak menghilangkan kesempatan untuk memulai kembali. Kasih setia Tuhan selalu tersedia setiap hari."],["Yosua 1:9","Bukankah telah Kuperintahkan kepadamu: kuatkan dan teguhkanlah hatimu? Janganlah takut dan janganlah tawar hati, sebab TUHAN, Allahmu, menyertai engkau ke mana pun engkau pergi.","Hadapilah hal-hal baru dengan keberanian. Tuhan menyertai perjalananmu, termasuk ketika keadaan terasa tidak mudah."],["Mazmur 23:1–3","TUHAN adalah gembalaku, takkan kekurangan aku. Ia membaringkan aku di padang yang berumput hijau, Ia membimbing aku ke air yang tenang; Ia menyegarkan jiwaku. Ia menuntun aku di jalan yang benar oleh karena nama-Nya.","Tuhan mengetahui kebutuhan umat-Nya dan memberikan tuntunan serta pemulihan dalam perjalanan hidup."],["2 Korintus 12:9","Tetapi jawab Tuhan kepadaku: Cukuplah kasih karunia-Ku bagimu, sebab justru dalam kelemahanlah kuasa-Ku menjadi sempurna. Sebab itu terlebih suka aku bermegah atas kelemahanku, supaya kuasa Kristus turun menaungi aku.","Tidak perlu merasa harus selalu kuat. Dalam keterbatasan manusia, kasih karunia Tuhan tetap mencukupi."],["Mazmur 121:7–8","TUHAN akan menjaga engkau terhadap segala kecelakaan; Ia akan menjaga nyawamu. TUHAN akan menjaga keluar masukmu, dari sekarang sampai selama-lamanya.","Tuhan menjaga kehidupan dan perjalananmu. Penyertaan-Nya tidak terbatas pada satu musim kehidupan."],["Filipi 1:6","Akan hal ini aku yakin sepenuhnya, yaitu Ia, yang memulai pekerjaan yang baik di antara kamu, akan meneruskannya sampai pada akhirnya pada hari Kristus Yesus.","Percayalah pada pekerjaan Tuhan yang masih berlangsung. Proses yang belum selesai bukan berarti Tuhan berhenti bekerja."],["Yesaya 40:31","Tetapi orang-orang yang menanti-nantikan TUHAN mendapat kekuatan baru: mereka seumpama rajawali yang naik terbang dengan kekuatan sayapnya; mereka berlari dan tidak menjadi lesu, mereka berjalan dan tidak menjadi lelah.","Orang yang berharap kepada Tuhan akan memperoleh kekuatan untuk terus bertahan dan melangkah."],["Roma 8:28","Kita tahu sekarang bahwa Allah turut bekerja dalam segala sesuatu untuk mendatangkan kebaikan bagi mereka yang mengasihi Dia, yaitu bagi mereka yang terpanggil sesuai dengan rencana Allah.","Tidak semua pengalaman terasa baik, tetapi Tuhan sanggup bekerja melalui setiap keadaan untuk mendatangkan kebaikan."],["Mazmur 46:2","Allah itu bagi kita tempat perlindungan dan kekuatan, sebagai penolong dalam kesesakan sangat terbukti.","Di tengah perubahan dan ketidakpastian, Tuhan tetap menjadi tempat perlindungan dan sumber pertolongan."],["Bilangan 6:24–26","TUHAN memberkati engkau dan melindungi engkau; TUHAN menyinari engkau dengan wajah-Nya dan memberi engkau kasih karunia; TUHAN menghadapkan wajah-Nya kepadamu dan memberi engkau damai sejahtera.","Kiranya tahun yang baru dijalani dalam perlindungan, kasih karunia, dan damai sejahtera dari Tuhan."]];
const symbols=['∮','∇','∂','∅','ℵ','⊗','⊕','⊥','∥','∴','∵','∀','∃','∈','∉','⊆','∪','∩','≅','↗'];
const grid=$('symbolGrid');symbols.forEach((s,i)=>{let b=document.createElement('button');b.className='symbol';b.textContent=s;b.setAttribute('aria-label','Buka ayat dan harapan '+(i+1));b.onclick=()=>{let x=blessings[i];$('mSymbol').textContent=s;$('mVerse').textContent=x[1];$('mRef').textContent=x[0];$('mHope').textContent=x[2];$('modal').classList.add('show')};grid.appendChild(b)});
$('close').onclick=()=>$('modal').classList.remove('show');$('modal').onclick=e=>{if(e.target===$('modal'))$('modal').classList.remove('show')};document.addEventListener('keydown',e=>{if(e.key==='Escape')$('modal').classList.remove('show')});
let fwStarted=false,particles=[],stars=[];const canvas=$('sky'),ctx=canvas.getContext('2d');function resize(){canvas.width=innerWidth*devicePixelRatio;canvas.height=innerHeight*devicePixelRatio;ctx.setTransform(devicePixelRatio,0,0,devicePixelRatio,0,0);stars=Array.from({length:110},()=>({x:Math.random()*innerWidth,y:Math.random()*innerHeight,r:Math.random()*1.5+.3,a:Math.random()}))}addEventListener('resize',resize);resize();
function burst(x,y){
 const palette=[38,48,58,185,195,205,275,295,315,335,345];
 const hue=palette[Math.floor(Math.random()*palette.length)];
 const shapes=['daisy','avocado','banana','heart','star','ring','spiral'];
 const shape=shapes[Math.floor(Math.random()*shapes.length)];
 const points=[];
 const add=(px,py)=>points.push([px,py]);
 if(shape==='daisy'){
   for(let petal=0;petal<10;petal++){
     const a=Math.PI*2*petal/10;
     const cx=Math.cos(a)*30,cy=Math.sin(a)*30;
     for(let j=0;j<13;j++){const q=Math.PI*2*j/13;add(cx+Math.cos(q)*12,cy+Math.sin(q)*12)}
   }
   for(let j=0;j<24;j++){const q=Math.PI*2*j/24;add(Math.cos(q)*10,Math.sin(q)*10)}
 }else if(shape==='avocado'){
   for(let j=0;j<95;j++){const a=Math.PI*2*j/95;add(Math.cos(a)*29,Math.sin(a)*39)}
   for(let j=0;j<38;j++){const a=Math.PI*2*j/38;add(Math.cos(a)*12,Math.sin(a)*15+5)}
 }else if(shape==='banana'){
   for(let j=0;j<65;j++){const t=j/64;add(-42+84*t, -17*Math.sin(Math.PI*t)-8*t)}
   for(let j=0;j<65;j++){const t=j/64;add(42-84*t, -17*Math.sin(Math.PI*t)-8*t+13)}
   add(-43,1);add(43,-8);
 }else if(shape==='heart'){
   for(let j=0;j<100;j++){const t=Math.PI*2*j/100;const px=16*Math.pow(Math.sin(t),3);const py=-(13*Math.cos(t)-5*Math.cos(2*t)-2*Math.cos(3*t)-Math.cos(4*t));add(px*2.2,py*2.2)}
 }else if(shape==='star'){
   for(let j=0;j<100;j++){const a=-Math.PI/2+Math.PI*2*j/100;const r=(j%20<10?43:19);add(Math.cos(a)*r,Math.sin(a)*r)}
 }else if(shape==='spiral'){
   for(let j=0;j<100;j++){const a=j*.23,r=2+j*.39;add(Math.cos(a)*r,Math.sin(a)*r)}
 }else{
   for(let j=0;j<90;j++){const a=Math.PI*2*j/90;add(Math.cos(a)*38,Math.sin(a)*38)}
 }
 const count=Math.max(105,points.length);
 for(let i=0;i<count;i++){
   const pt=points[i%points.length],jitter=(Math.random()-.5)*5;
   const tx=pt[0]+jitter,ty=pt[1]+jitter;
   particles.push({x,y,vx:tx*.045+(Math.random()-.5)*.35,vy:ty*.045+(Math.random()-.5)*.35,
     life:.9+Math.random()*.35,hue:hue+(Math.random()*24-12),size:Math.random()*3.2+1.2,
     shapeName:shape});
 }
}
let last=0;function animate(t){if(!fwStarted)return;requestAnimationFrame(animate);ctx.clearRect(0,0,innerWidth,innerHeight);stars.forEach(s=>{s.a+=.018;ctx.globalAlpha=.3+.7*Math.abs(Math.sin(s.a));ctx.fillStyle='#fff';ctx.beginPath();ctx.arc(s.x,s.y,s.r,0,Math.PI*2);ctx.fill()});ctx.globalAlpha=1;if(t-last>390){burst(70+Math.random()*(innerWidth-140),70+Math.random()*innerHeight*.58);playExplosionSound();if(Math.random()>.55){burst(70+Math.random()*(innerWidth-140),70+Math.random()*innerHeight*.52);setTimeout(playExplosionSound,110)}last=t}particles=particles.filter(p=>p.life>0);particles.forEach(p=>{p.px=p.x;p.py=p.y;p.x+=p.vx;p.y+=p.vy;p.vy+=.035;p.vx*=.987;p.life-=.009;const a=Math.max(0,p.life);ctx.globalAlpha=a*.72;ctx.strokeStyle=`hsl(${p.hue},100%,${68+p.life*18}%)`;ctx.lineWidth=Math.max(.7,p.size*.75);ctx.beginPath();ctx.moveTo(p.px,p.py);ctx.lineTo(p.x,p.y);ctx.stroke();ctx.globalAlpha=a;ctx.shadowBlur=12;ctx.shadowColor=`hsl(${p.hue},100%,70%)`;ctx.fillStyle=`hsl(${p.hue},100%,${72+p.life*15}%)`;ctx.beginPath();ctx.arc(p.x,p.y,p.size*.8,0,Math.PI*2);ctx.fill();ctx.shadowBlur=0});ctx.globalAlpha=1}
function startFireworks(){if(!fwStarted){bgMusic.pause();syncMusicButton();fwStarted=true;particles=[];last=0;requestAnimationFrame(animate);
 for(let i=0;i<28;i++){setTimeout(()=>burst(innerWidth*(.08+Math.random()*.84),innerHeight*(.12+Math.random()*.48)),i*420)}
 setTimeout(()=>{$('finalFireworkTitle').classList.add('reveal');$('finalFireworkTitle').style.opacity='1';$('finalFireworkTitle').style.transform='scale(1)';$('finalFireworkTitle').classList.add('reveal');document.querySelector('.finale-caption').classList.add('reveal')},7800)
}}
let fireworkAudioCtx=null;
function playExplosionSound(){
 try{
  const AC=window.AudioContext||window.webkitAudioContext;
  if(!AC)return;
  if(!fireworkAudioCtx)fireworkAudioCtx=new AC();
  if(fireworkAudioCtx.state==='suspended')fireworkAudioCtx.resume();
  const now=fireworkAudioCtx.currentTime;
  const master=fireworkAudioCtx.createGain();master.gain.setValueAtTime(.0001,now);master.gain.exponentialRampToValueAtTime(.42,now+.012);master.gain.exponentialRampToValueAtTime(.0001,now+.72);master.connect(fireworkAudioCtx.destination);
  const boom=fireworkAudioCtx.createOscillator(),boomGain=fireworkAudioCtx.createGain();
  boom.type='sine';boom.frequency.setValueAtTime(105+Math.random()*45,now);boom.frequency.exponentialRampToValueAtTime(38,now+.42);
  boomGain.gain.setValueAtTime(.8,now);boomGain.gain.exponentialRampToValueAtTime(.0001,now+.48);
  boom.connect(boomGain);boomGain.connect(master);boom.start(now);boom.stop(now+.5);
  const length=Math.floor(fireworkAudioCtx.sampleRate*.34),buffer=fireworkAudioCtx.createBuffer(1,length,fireworkAudioCtx.sampleRate),data=buffer.getChannelData(0);
  for(let i=0;i<length;i++){const fade=1-i/length;data[i]=(Math.random()*2-1)*fade*fade}
  const noise=fireworkAudioCtx.createBufferSource(),filter=fireworkAudioCtx.createBiquadFilter(),noiseGain=fireworkAudioCtx.createGain();
  noise.buffer=buffer;filter.type='lowpass';filter.frequency.setValueAtTime(2600,now);filter.frequency.exponentialRampToValueAtTime(420,now+.3);
  noiseGain.gain.setValueAtTime(.34,now);noiseGain.gain.exponentialRampToValueAtTime(.0001,now+.34);
  noise.connect(filter);filter.connect(noiseGain);noiseGain.connect(master);noise.start(now);noise.stop(now+.36);
 }catch(e){/* audio remains optional if the browser blocks it */}
}
const bgMusic=$('bgMusic'),musicToggle=$('musicToggle');
function syncMusicButton(){musicToggle.textContent=slide===2?'♫ MUSIK DIJEDA (KEMBANG API)':(bgMusic.paused?'♫ PUTAR MUSIK':'♫ MUSIK MENYALA')}
bgMusic.volume=0.55;
window.addEventListener('load',()=>{bgMusic.play().then(syncMusicButton).catch(syncMusicButton)});
musicToggle.onclick=()=>{if(slide===2){bgMusic.pause();syncMusicButton();return}if(bgMusic.paused){bgMusic.play().then(syncMusicButton).catch(syncMusicButton)}else{bgMusic.pause();syncMusicButton()}};
document.addEventListener('pointerdown',()=>{if(bgMusic.paused){bgMusic.play().then(syncMusicButton).catch(syncMusicButton)}},{once:true});
syncMusicButton();
newQuestionSet();
</script>
</body>
</html>
