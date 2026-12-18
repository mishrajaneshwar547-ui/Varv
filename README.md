# Varv
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Minutes</title>
<style>
*{box-sizing:border-box;margin:0}
body{font-family:system-ui,sans-serif;background:#f2f6f3;color:#17231c;padding-bottom:90px}
header{background:#0b6b3a;color:#fff;padding:16px;position:sticky;top:0;z-index:5}
header h1{font-size:22px}header p{font-size:13px;opacity:.85;margin:3px 0 12px}
input,textarea{width:100%;padding:12px;border-radius:10px;border:1px solid #d5ded8;font-size:16px}
.cats{display:flex;gap:8px;overflow-x:auto;padding:14px}
.cats button{border:0;border-radius:20px;padding:9px 15px;background:#fff;white-space:nowrap}
.cats button.on{background:#0b6b3a;color:#fff}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(145px,1fr));gap:12px;padding:0 14px}
.card{background:#fff;border-radius:14px;padding:12px}
.pic{font-size:54px;text-align:center;background:#f2f6f3;border-radius:10px;padding:14px}
.card h3{font-size:14px;margin-top:9px}.card small{color:#66736b}
.row{display:flex;justify-content:space-between;align-items:center;margin-top:9px}
.btn{background:#0b6b3a;color:#fff;border:0;border-radius:9px;padding:9px 13px;font-weight:600}
.qty{display:flex;align-items:center;gap:8px}.qty button{padding:7px 11px}
#bar{display:none;position:fixed;left:12px;right:12px;bottom:12px;padding:16px;font-size:16px}
#sheet{display:none;position:fixed;inset:0;background:#0007;z-index:10;align-items:flex-end}
.box{background:#fff;width:100%;max-width:520px;margin:auto auto 0;border-radius:20px 20px 0 0;padding:20px;max-height:90vh;overflow:auto}
.box input,.box textarea{margin-top:10px}.box .btn{width:100%;margin-top:12px;padding:14px}
.total{font-weight:700;border-top:1px solid #e5e5e5;margin-top:12px;padding-top:12px}
</style>
</head>
<body>
<header>
  <h1 id="shopName"></h1>
  <p id="tagline"></p>
  <input id="search" placeholder="Search milk, chips, atta...">
</header>
<div class="cats" id="cats"></div>
<div class="grid" id="grid"></div>
<button class="btn" id="bar"></button>
<div id="sheet"><div class="box">
  <div class="row"><h2>Aapka Cart</h2><button id="close" class="btn">✕ Band</button></div>
  <div id="items"></div>
  <div class="total" id="total"></div>
  <form id="form">
    <input id="name" placeholder="Naam" required>
    <input id="phone" type="tel" placeholder="Mobile number" required pattern="[0-9]{10}">
    <textarea id="addr" placeholder="Poora address" required></textarea>
    <button class="btn" style="width:100%">WhatsApp par order karein (COD)</button>
  </form>
</div></div>

<script>
// ====== YAHAN APNI DETAILS BADLEIN ======
const SHOP = {
  name: "⚡ My Minutes",
  tagline: "Ghar ka saamaan, minutes mein",
  whatsapp: "91XXXXXXXXXX", // 91 + aapka 10 digit number
  delivery: 25,
  freeAbove: 299
};
const PRODUCTS = [
  {id:1, name:"Doodh",   unit:"500 ml", price:30,  cat:"Dairy",     icon:"🥛"},
  {id:2, name:"Paneer",  unit:"200 g",  price:90,  cat:"Dairy",     icon:"🧀"},
  {id:3, name:"Aloo",    unit:"1 kg",   price:28,  cat:"Sabzi",     icon:"🥔"},
  {id:4, name:"Tamatar", unit:"1 kg",   price:40,  cat:"Sabzi",     icon:"🍅"},
  {id:5, name:"Kela",    unit:"6 pc",   price:50,  cat:"Fruits",    icon:"🍌"},
  {id:6, name:"Seb",     unit:"1 kg",   price:150, cat:"Fruits",    icon:"🍎"},
  {id:7, name:"Atta",    unit:"5 kg",   price:240, cat:"Grocery",   icon:"🌾"},
  {id:8, name:"Chawal",  unit:"1 kg",   price:70,  cat:"Grocery",   icon:"🍚"},
  {id:9, name:"Chips",   unit:"100 g",  price:40,  cat:"Snacks",    icon:"🍟"},
  {id:10,name:"Biscuit", unit:"250 g",  price:35,  cat:"Snacks",    icon:"🍪"},
  {id:11,name:"Juice",   unit:"1 L",    price:110, cat:"Drinks",    icon:"🧃"},
  {id:12,name:"Sabun",   unit:"4 pc",   price:120, cat:"Household", icon:"🧼"}
];
// =======================================

const $ = id => document.getElementById(id);
let cart = {}, cat = "All";
try {
  const saved = JSON.parse(localStorage.getItem("cart")) || {};
  PRODUCTS.forEach(p => { if (Number.isInteger(saved[p.id]) && saved[p.id] > 0) cart[p.id] = saved[p.id]; });
} catch(e) {}

$("shopName").textContent = SHOP.name;
$("tagline").textContent = SHOP.tagline;
document.title = SHOP.name;

const ctrl = p => cart[p.id]
  ? `<div class="qty"><button class="btn" data-id="${p.id}" data-d="-1">−</button>${cart[p.id]}<button class="btn" data-id="${p.id}" data-d="1">+</button></div>`
  : `<button class="btn" data-id="${p.id}" data-d="1">ADD</button>`;

function totals(){
  let count = 0, sub = 0;
  PRODUCTS.forEach(p => { const q = cart[p.id] || 0; count += q; sub += q * p.price; });
  const fee = !sub || sub >= SHOP.freeAbove ? 0 : SHOP.delivery;
  return {count, sub, fee, total: sub + fee};
}

function render(){
  const q = $("search").value.trim().toLowerCase();
  $("cats").innerHTML = ["All", ...new Set(PRODUCTS.map(p => p.cat))]
    .map(c => `<button data-cat="${c}" class="${c===cat?'on':''}">${c}</button>`).join("");
  const list = PRODUCTS.filter(p => (cat==="All" || p.cat===cat) && p.name.toLowerCase().includes(q));
  $("grid").innerHTML = list.map(p => `<div class="card"><div class="pic">${p.icon}</div>
    <h3>${p.name}</h3><small>${p.unit}</small>
    <div class="row"><b>₹${p.price}</b>${ctrl(p)}</div></div>`).join("") || "<p>Koi product nahi mila</p>";
  $("items").innerHTML = PRODUCTS.filter(p => cart[p.id])
    .map(p => `<div class="row"><span>${p.icon} ${p.name} (₹${p.price})</span>${ctrl(p)}</div>`).join("");
  const t = totals();
  $("total").textContent = `Items ₹${t.sub} + Delivery ₹${t.fee} = Total ₹${t.total}`;
  $("bar").style.display = t.count ? "block" : "none";
  $("bar").textContent = `🛒 ${t.count} items • ₹${t.total} • View Cart`;
  if (!t.count) $("sheet").style.display = "none";
  try { localStorage.setItem("cart", JSON.stringify(cart)); } catch(e) {}
}

document.addEventListener("click", e => {
  const b = e.target.closest("button"); if (!b) return;
  if (b.dataset.cat) { cat = b.dataset.cat; render(); }
  if (b.dataset.id) {
    const id = b.dataset.id;
    cart[id] = (cart[id] || 0) + +b.dataset.d;
    if (cart[id] <= 0) delete cart[id];
    render();
  }
});
$("search").oninput = render;
$("bar").onclick = () => $("sheet").style.display = "flex";
$("close").onclick = () => $("sheet").style.display = "none";
$("form").onsubmit = e => {
  e.preventDefault();
  if (!/^\d{10,15}$/.test(SHOP.whatsapp)) return alert("Pehle code mein apna WhatsApp number daalein");
  const t = totals();
  const lines = PRODUCTS.filter(p => cart[p.id]).map(p => `${p.name} (${p.unit}) x ${cart[p.id]} = ₹${p.price*cart[p.id]}`);
  const msg = `New Order\n${lines.join("\n")}\nDelivery: ₹${t.fee}\nTotal: ₹${t.total} (COD)\n\nNaam: ${$("name").value}\nMobile: ${$("phone").value}\nAddress: ${$("addr").value}`;
  location.href = `https://wa.me/${SHOP.whatsapp}?text=${encodeURIComponent(msg)}`;
};
render();
</script>
</body>
</html>
