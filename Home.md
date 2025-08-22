Welcome to the Delivery- wiki!
<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GCC Deliveries - App Simulation</title>
<style>
body { font-family: Arial, sans-serif; margin:0; padding:0; direction: rtl; background:#f8f8f8; }
header { background:#ff6f00; color:white; padding:20px; text-align:center; font-size:24px; font-weight:bold; }
nav { display:flex; justify-content:center; gap:5px; flex-wrap:wrap; margin:10px 0; }
nav button { padding:10px 12px; border:none; background:#ffcc80; cursor:pointer; border-radius:8px; font-weight:bold; transition:0.3s; font-size:14px; }
nav button:hover { background:#ffa726; }
.search-bar { display:flex; justify-content:center; margin:15px 0; }
.search-bar input { width:80%; padding:10px; border-radius:8px; border:1px solid #ccc; font-size:16px; }

/* Slider */
.slider { position:relative; width:95%; max-width:400px; margin:0 auto; overflow:hidden; border-radius:12px; margin-bottom:15px; }
.slides { display:flex; transition:transform 0.5s ease-in-out; }
.slide { min-width:100%; box-sizing:border-box; padding:30px 0; text-align:center; font-size:16px; font-weight:bold; background:#ffe0b2; border-radius:12px; }
.slide img { max-width:100%; border-radius:12px; }
.prev, .next { position:absolute; top:50%; transform:translateY(-50%); background:#ff6f00; color:white; padding:8px 12px; border-radius:50%; cursor:pointer; font-size:16px; }
.prev { left:5px; }
.next { right:5px; }

.section { margin:15px; }
.cards { display:flex; gap:10px; flex-wrap:wrap; justify-content:center; }
.card { background:white; border-radius:12px; width:150px; padding:10px; text-align:center; box-shadow:0 2px 5px rgba(0,0,0,0.1); transition:0.3s; }
.card:hover { transform:scale(1.05); }
.card img { width:100%; height:100px; object-fit:cover; border-radius:8px; }
.card button { margin-top:8px; padding:6px 10px; border:none; background:#ff6f00; color:white; cursor:pointer; border-radius:8px; font-size:12px; transition:0.3s; }
.card button:hover { background:#e65c00; }

/* Toast notifications */
.toast { position:fixed; top:20px; left:50%; transform:translateX(-50%); background:#ff6f00; color:white; padding:10px 20px; border-radius:8px; box-shadow:0 2px 5px rgba(0,0,0,0.2); opacity:0; transition:0.5s; z-index:100; }

/* صفحات */
.page { display:none; }
.page.active { display:block; }

/* الطلب */
.product { display:flex; justify-content:space-between; align-items:center; background:white; padding:10px; margin:8px 0; border-radius:8px; box-shadow:0 2px 5px rgba(0,0,0,0.1); font-size:14px; }
.product img { width:50px; height:50px; border-radius:6px; object-fit:cover; }
.cart { background:#fff3e0; padding:10px; border-radius:12px; margin-top:15px; font-size:14px; }
.cart h3 { margin-top:0; }
.cart button { margin-top:8px; padding:6px 10px; border:none; background:#ff6f00; color:white; cursor:pointer; border-radius:8px; font-size:14px; }

/* حساب المستخدم */
.account-section { background:white; padding:12px; margin:8px; border-radius:12px; box-shadow:0 2px 5px rgba(0,0,0,0.1); font-size:14px; }

@media (min-width:600px){
  .card { width:180px; }
  .slide { font-size:18px; padding:40px 0; }
  nav button { font-size:16px; padding:10px 15px; }
}
</style>
</head>
<body>

<header>GCC Deliveries</header>

<nav>
  <button onclick="showPage('home')">الرئيسية</button>
  <button onclick="showPage('order')">الطلب</button>
  <button onclick="showPage('account')">حساب المستخدم</button>
</nav>

<div id="home" class="page active">
  <div class="search-bar">
    <input type="text" placeholder="ابحث عن مطعم أو متجر...">
  </div>

  <div class="slider">
    <div class="slides">
      <div class="slide"><img src="https://images.unsplash.com/photo-1600891964599-f61ba0e24092?auto=format&fit=crop&w=400&q=80" alt="خصم"> 🌟 خصم 20% على الطلب الأول! 🌟</div>
      <div class="slide"><img src="https://images.unsplash.com/photo-1551218808-94e220e084d2?auto=format&fit=crop&w=400&q=80" alt="توصيل"> 🍔 توصيل مجاني اليوم! 🍟</div>
      <div class="slide"><img src="https://images.unsplash.com/photo-1556740749-887f6717d7e4?auto=format&fit=crop&w=400&q=80" alt="عروض"> 🥗 عروض خاصة على المأكولات الصحية! 🥙</div>
    </div>
    <div class="prev" onclick="prevSlide()">&#10094;</div>
    <div class="next" onclick="nextSlide()">&#10095;</div>
  </div>

  <div class="section">
    <h2 style="text-align:center;">أقسام الموقع</h2>
    <div class="cards">
      <div class="card">
        <h3>مطاعم</h3>
        <img src="https://images.unsplash.com/photo-1600891964599-f61ba0e24092?auto=format&fit=crop&w=200&q=80" alt="مطاعم">
        <button onclick="addToCart('مطعم البحرين', 15)">أضف للسلة</button>
      </div>
      <div class="card">
        <h3>متاجر</h3>
        <img src="https://images.unsplash.com/photo-1586190848861-99aa4a171e90?auto=format&fit=crop&w=200&q=80" alt="متاجر">
        <button onclick="addToCart('متجر المدينة', 10)">أضف للسلة</button>
      </div>
      <div class="card">
        <h3>عروض</h3>
        <img src="https://images.unsplash.com/photo-1556740749-887f6717d7e4?auto=format&fit=crop&w=200&q=80" alt="عروض">
        <button onclick="addToCart('عرض خاص', 5)">أضف للسلة</button>
      </div>
    </div>
  </div>
</div>

<div id="order" class="page">
  <h2 style="text-align:center;">سلة الطلبات</h2>
  <div id="cart-items" class="cart">
    <h3>لا يوجد منتجات في السلة</h3>
  </div>
</div>

<div id="account" class="page">
  <h2 style="text-align:center;">حساب المستخدم</h2>
  <div class="account-section">
    <h3>البيانات الشخصية</h3>
    <p>الاسم: محمد</p>
    <p>البريد الإلكتروني: example@mail.com</p>
    <p>رقم الهاتف: 12345678</p>
  </div>
  <div class="account-section">
    <h3>الطلبات السابقة</h3>
    <p>رقم الطلب: 001 | المنتجات: مطعم البحرين | الحالة: جاري التحضير</p>
    <p>رقم الطلب: 002 | المنتجات: متجر المدينة | الحالة: تم التوصيل</p>
  </div>
</div>

<div id="toast" class="toast"></div>

<footer style="text-align:center; background:#ff6f00; color:white; padding:12px; margin-top:15px;">
من نحن | تواصل معنا | سياسة الخصوصية
</footer>

<script>
function showPage(page){
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById(page).classList.add('active');
}

// السلة
let cart = [];
function addToCart(name, price){
  cart.push({name, price});
  renderCart();
  showToast(`${name} تم إضافته للسلة`);
}

function renderCart(){
  const cartDiv = document.getElementById('cart-items');
  if(cart.length===0){
    cartDiv.innerHTML='<h3>لا يوجد منتجات في السلة</h3>';
    return;
  }
  let html='<h3>المنتجات في السلة:</h3>';
  let total=0;
  cart.forEach((item,index)=>{
    html+=`<p>${item.name} - $${item.price} <button onclick="removeItem(${index})">إزالة</button></p>`;
    total+=item.price;
  });
  html+=`<h4>الإجمالي: $${total}</h4>`;
  html+='<button>إتمام الدفع</button>';
  cartDiv.innerHTML=html;
}

function removeItem(index){
  const removed=cart.splice(index,1);
  renderCart();
  showToast(`${removed[0].name} تم إزالته من السلة`);
}

// Toast notifications
function showToast(message){