<!DOCTYPE html><html><head><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Bole Boss</title><style>
*{box-sizing:border-box;font-family:Arial}body{margin:0;background:#120c07;color:#fff}
.hero{height:460px;background:linear-gradient(rgba(0,0,0,.25),rgba(0,0,0,.55)),url('https://blog.9jakitchen.com/wp-content/uploads/2025/08/Bole-Roasted-Plantain-With-Fish.png') center/cover;padding:28px 22px}
.logo{font-size:32px;font-weight:900;line-height:30px}.logo span,.orange{color:#ff8c00}
.small{font-size:9px;letter-spacing:2px}.badge{display:inline-block;background:#c65300;padding:7px 12px;border-radius:20px;font-size:11px;font-weight:bold;margin-top:75px}
.script{font-size:42px;font-style:italic;margin-top:8px}.hot{font-size:46px;font-weight:900;color:#ff7a00;margin-top:-12px}
.wa{display:block;background:#18b84b;color:#fff;text-align:center;text-decoration:none;padding:17px;margin:20px;border-radius:14px;font-size:18px;font-weight:900}
h2{padding:0 20px}.card{display:flex;align-items:center;gap:13px;background:#21160d;border:1px solid #4a2c12;border-radius:16px;padding:10px;margin:0 20px 12px}
.card img{width:92px;height:82px;object-fit:cover;border-radius:12px}.card p{color:#bbb;font-size:12px}
.price{color:#ff8c00;font-weight:900;font-size:17px}.plus{margin-left:auto;background:#ff7a00;color:#fff;border:0;width:38px;height:38px;border-radius:50%;font-size:24px}
.info{display:flex;gap:12px;padding:8px 20px}.box{flex:1;background:#21160d;border:1px solid #4a2c12;border-radius:16px;padding:15px;color:#bbb;font-size:12px}
footer{text-align:center;color:#ff8c00;font-weight:900;padding:28px}
</style></head><body>
<div class="hero"><div class="logo">🔥 BOLE<br><span>BOSS</span></div><div class="small">LAGOS HOT & FRESH</div>
<div class="badge">🔥 ROASTED OVER CHARCOAL</div><div class="script">Lagos</div><div class="hot">Hot & Fresh</div>
<p>Smoky bole, grilled fish & real Lagos flavour, straight from fire to your plate.</p>
<p>★ 4.9 ⭐⭐⭐⭐⭐ (200+ reviews) • Ready in 15 mins</p></div>
<a class="wa" id="wa" href="https://wa.me/2348000000000?text=Hello%20Bole%20Boss,%20I%20wan%20order%20bole.">💬 Order on WhatsApp →</a>
<h2><span class="orange">BOSS</span> MENU</h2><div id="menu"></div>
<div class="info"><div class="box"><b style="color:#fff">📍 Find Us</b><br><br>12 Admiralty Way,<br>Lekki Phase 1, Lagos</div>
<div class="box"><b style="color:#fff">🕐 Opening Time</b><br><br>Mon - Sun<br>11:00 AM - 10:00 PM<br><span style="color:#25D366">● Open Now</span></div></div>
<footer>🔥 BOLE BOSS<br>Hot. Smoky. Lagos.</footer>
<script>
const IMG='https://blog.9jakitchen.com/wp-content/uploads/2025/08/Bole-Roasted-Plantain-With-Fish.png';
const MENU=[['Bole + Fish','Smoky roasted plantain, grilled fish, pepper sauce & onions',2500],['Bole + Groundnut','Roasted plantain served with crunchy groundnuts',1500],['Boss Combo','⭐ BEST SELLER • Bole + Fish + Groundnut + Drink',3500]];
let qty=[0,0,0];
function render(){document.getElementById('menu').innerHTML=MENU.map((m,i)=>`<div class="card"><img src="${IMG}"><div><b>${m[0]} ${qty[i]?'x'+qty[i]:''}</b><p>${m[1]}</p><div class="price">₦${m[2].toLocaleString()}</div></div><button class="plus" onclick="add(${i})">+</button></div>`).join('');
let total=MENU.reduce((s,m,i)=>s+m[2]*qty[i],0);
let items=MENU.filter((m,i)=>qty[i]).map((m,i)=>m[0]+' x'+qty[i]).join(', ');
document.getElementById('wa').textContent=total?`💬 Order on WhatsApp • ₦${total.toLocaleString()} →`:'💬 Order on WhatsApp →';
document.getElementById('wa').href='https://wa.me/2348000000000?text='+encodeURIComponent(total?`Hello Bole Boss, I wan order: ${items}. Total ₦${total.toLocaleString()}`:'Hello Bole Boss, I wan order bole.');}
function add(i){qty[i]++;render()}render();
</script></body></html>
