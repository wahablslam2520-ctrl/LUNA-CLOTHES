<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#fff8f6">
<title>Luna Closet | Women's Fashion</title>
<style>
:root{--ink:#292321;--muted:#786d69;--rose:#b85f70;--rose2:#f5dfe2;--cream:#fff8f6;--white:#fff;--line:#eee3e0}
*{box-sizing:border-box}body{margin:0;background:var(--cream);color:var(--ink);font-family:Arial,"Noto Sans Bengali",sans-serif}
header{position:sticky;top:0;z-index:5;background:#fffdfcdd;backdrop-filter:blur(12px);border-bottom:1px solid var(--line)}
.nav{max-width:1120px;margin:auto;padding:15px 22px;display:flex;align-items:center;justify-content:space-between;gap:16px}
.logo{font-family:Georgia,serif;font-size:25px;letter-spacing:1px;font-weight:bold}.logo span{color:var(--rose)}
nav{display:flex;gap:22px}nav a{color:var(--ink);text-decoration:none;font-size:14px}.cartbtn,.primary{border:0;background:var(--rose);color:white;padding:11px 17px;border-radius:30px;font-weight:bold;cursor:pointer}
.hero{max-width:1120px;margin:30px auto 22px;padding:0 22px}
.hero-inner{min-height:390px;border-radius:24px;overflow:hidden;background:linear-gradient(90deg,#f6e4e2 0%,#f6e4e2dd 45%,#f6e4e200 100%),url('https://images.unsplash.com/photo-1485230895905-ec40ba36b9bc?auto=format&fit=crop&w=1500&q=85') center/cover;display:flex;align-items:center;padding:55px}
.hero-copy{max-width:440px}.eyebrow{color:var(--rose);font-size:12px;letter-spacing:3px;font-weight:bold}.hero h1{font: bold clamp(38px,6vw,64px)/1.05 Georgia,serif;margin:15px 0}.hero p{color:#675b57;line-height:1.7;max-width:370px}.section{max-width:1120px;margin:50px auto;padding:0 22px}.section-head{display:flex;justify-content:space-between;align-items:end;margin-bottom:22px}.section h2{font: bold 32px Georgia,serif;margin:0 0 7px}.sub{color:var(--muted);font-size:14px}
.categories{display:grid;grid-template-columns:repeat(3,1fr);gap:15px}.cat{height:150px;border-radius:18px;display:flex;align-items:end;padding:18px;color:white;font: bold 23px Georgia,serif;background-size:cover;background-position:center;text-shadow:0 2px 10px #0008}
.products{display:grid;grid-template-columns:repeat(4,1fr);gap:18px}.product{background:white;border:1px solid var(--line);border-radius:17px;overflow:hidden}.product img{width:100%;height:245px;object-fit:cover;display:block;background:#f0e9e6}.pbody{padding:14px}.pname{font-weight:bold;margin:0 0 7px}.price{color:var(--rose);font-weight:bold}.old{color:#a99c98;text-decoration:line-through;font-size:13px;margin-left:7px}.pbody button{width:100%;margin-top:12px;background:#292321;color:#fff;border:0;border-radius:25px;padding:10px;cursor:pointer}
.about{display:grid;grid-template-columns:1fr 1fr;gap:30px;align-items:center;background:#f6e8e5;border-radius:22px;padding:28px}.about img{width:100%;height:260px;object-fit:cover;border-radius:16px}.about p{color:#675b57;line-height:1.8}
footer{background:#292321;color:white;padding:34px 22px;margin-top:55px}.foot{max-width:1120px;margin:auto;display:flex;justify-content:space-between;gap:20px;flex-wrap:wrap}.foot p{color:#d8cdca;font-size:14px}
.cartpanel{position:fixed;right:0;top:0;height:100%;width:min(390px,100%);background:white;z-index:10;box-shadow:-10px 0 40px #0002;padding:22px;transform:translateX(110%);transition:.25s;overflow:auto}.cartpanel.open{transform:translateX(0)}.carttop{display:flex;justify-content:space-between;align-items:center}.close{border:0;background:#f5eeee;border-radius:50%;width:35px;height:35px;font-size:20px;cursor:pointer}.cartitem{display:flex;justify-content:space-between;border-bottom:1px solid var(--line);padding:13px 0;gap:10px}.cartitem small{display:block;color:var(--muted);margin-top:5px}.total{font-size:19px;font-weight:bold;display:flex;justify-content:space-between;margin:22px 0}.checkout{width:100%;padding:13px;border:0;border-radius:12px;background:var(--rose);color:white;font-weight:bold;cursor:pointer}.empty{color:var(--muted);padding:30px 0;text-align:center}
.notice{font-size:12px;color:var(--muted);line-height:1.5;margin-top:12px}
@media(max-width:800px){.products{grid-template-columns:repeat(2,1fr)}.product img{height:220px}.hero-inner{padding:30px;min-height:350px;background-position:58% center}.categories{grid-template-columns:1fr 1fr}.about{grid-template-columns:1fr}}
@media(max-width:520px){nav{display:none}.nav{padding:13px 16px}.logo{font-size:22px}.hero{padding:0 14px;margin-top:16px}.hero-inner{min-height:390px;padding:24px;background:linear-gradient(90deg,#f6e4e2f2 0%,#f6e4e2d9 65%,#f6e4e277 100%),url('https://images.unsplash.com/photo-1485230895905-ec40ba36b9bc?auto=format&fit=crop&w=900&q=80') center/cover}.section{padding:0 14px;margin:38px auto}.section h2{font-size:27px}.products{gap:11px}.product img{height:190px}.pbody{padding:11px}.pname{font-size:14px}.categories{gap:10px}.cat{height:125px;font-size:19px;padding:13px}}
</style>
</head>
<body>
<header><div class="nav"><div class="logo">LUNA <span>CLOSET</span></div><nav><a href="#home">হোম</a><a href="#collection">কালেকশন</a><a href="#about">আমাদের সম্পর্কে</a><a href="#contact">যোগাযোগ</a></nav><button class="cartbtn" onclick="toggleCart()">কার্ট (<span id="count">0</span>)</button></div></header>
<main id="home">
<section class="hero"><div class="hero-inner"><div class="hero-copy"><div class="eyebrow">NEW SEASON • NEW STYLE</div><h1>নিজের স্টাইল,<br>নিজের গল্প।</h1><p>প্রতিদিনের সাজ থেকে বিশেষ মুহূর্ত—আপনার পছন্দের মেয়েদের পোশাক এক জায়গায়।</p><a href="#collection"><button class="primary">কালেকশন দেখুন</button></a></div></div></section>
<section class="section"><div class="section-head"><div><div class="eyebrow">SHOP BY STYLE</div><h2>ক্যাটাগরি</h2><div class="sub">আপনার পছন্দের স্টাইলটি বেছে নিন</div></div></div><div class="categories">
<div class="cat" style="background-image:linear-gradient(0deg,#0008,transparent),url('https://images.unsplash.com/photo-1610030469983-98e550d6193c?auto=format&fit=crop&w=700&q=80')">কুর্তি ও থ্রি-পিস</div>
<div class="cat" style="background-image:linear-gradient(0deg,#0008,transparent),url('https://images.unsplash.com/photo-1595777457583-95e059d581b8?auto=format&fit=crop&w=700&q=80')">ড্রেস</div>
<div class="cat" style="background-image:linear-gradient(0deg,#0008,transparent),url('https://images.unsplash.com/photo-1583391733956-6c78276477e8?auto=format&fit=crop&w=700&q=80')">শাড়ি ও অন্যান্য</div>
</div></section>
<section class="section" id="collection"><div class="section-head"><div><div class="eyebrow">OUR PICKS</div><h2>জনপ্রিয় কালেকশন</h2><div class="sub">নমুনা পণ্য ও মূল্য — নিজের পণ্য অনুযায়ী পরিবর্তন করুন</div></div></div><div class="products" id="products"></div></section>
<section class="section" id="about"><div class="about"><img src="https://images.unsplash.com/photo-1483985988355-763728e1935b?auto=format&fit=crop&w=900&q=85" alt="Fashion collection"><div><div class="eyebrow">ABOUT LUNA</div><h2>সৌন্দর্য থাকুক আপনার নিজস্বতায়</h2><p>Luna Closet-এ স্বাগতম। আরাম, রুচি ও আধুনিক স্টাইলকে গুরুত্ব দিয়ে সাজানো হয়েছে আমাদের মেয়েদের পোশাকের কালেকশন। আপনার প্রতিদিনের ফ্যাশনকে আরও সহজ ও সুন্দর করাই আমাদের লক্ষ্য।</p><a href="#collection"><button class="primary">শপিং শুরু করুন</button></a></div></div></section>
<section class="section" id="contact"><div class="section-head"><div><div class="eyebrow">WE'RE HERE TO HELP</div><h2>যোগাযোগ</h2><div class="sub">অর্ডার বা পণ্যের বিস্তারিত জানতে আমাদের সঙ্গে যোগাযোগ করুন।</div></div></div><p>📍 বাংলাদেশ</p><p>📩 আপনার ব্যবসার ইমেইল ও ফোন নম্বর এখানে যোগ করুন।</p></section>
</main>
<footer><div class="foot"><div><div class="logo">LUNA <span>CLOSET</span></div><p>মেয়েদের পোশাকে আপনার পছন্দের ঠিকানা।</p></div><div id="contact"><b>যোগাযোগ</b><p>ফোন: আপনার নম্বর যোগ করুন<br>Facebook: আপনার পেজের লিংক যোগ করুন</p></div><div><b>সেবা</b><p>অর্ডার • পণ্য • কাস্টমার সাপোর্ট</p></div></div></footer>
<aside class="cartpanel" id="cart"><div class="carttop"><h2>আপনার কার্ট</h2><button class="close" onclick="toggleCart()">×</button></div><div id="cartitems"></div><div class="total"><span>মোট</span><span id="total">৳0</span></div><button class="checkout" onclick="placeOrder()">অর্ডার সামারি তৈরি করুন</button><div class="notice">এটি একটি প্রাথমিক ডেমো। অর্ডার পাঠানোর আগে আপনার WhatsApp নম্বর, আসল পণ্যের ছবি, দাম ও যোগাযোগের তথ্য বসাতে হবে।</div></aside>
<script>
const items=[
 {name:"ফ্লোরাল কুর্তি",price:850,img:"https://images.unsplash.com/photo-1610030469983-98e550d6193c?auto=format&fit=crop&w=600&q=80"},
 {name:"এলিগ্যান্ট ড্রেস",price:1250,img:"https://images.unsplash.com/photo-1595777457583-95e059d581b8?auto=format&fit=crop&w=600&q=80"},
 {name:"ক্লাসিক শাড়ি",price:1650,img:"https://images.unsplash.com/photo-1583391733956-6c78276477e8?auto=format&fit=crop&w=600&q=80"},
 {name:"ক্যাজুয়াল আউটফিট",price:990,img:"https://images.unsplash.com/photo-1483985988355-763728e1935b?auto=format&fit=crop&w=600&q=80"}
];
const cart=[];
document.getElementById('products').innerHTML=items.map((p,i)=>`<article class="product"><img src="${p.img}" alt="${p.name}" onerror="this.src='https://images.unsplash.com/photo-1483985988355-763728e1935b?auto=format&fit=crop&w=600&q=80'"><div class="pbody"><p class="pname">${p.name}</p><span class="price">৳${p.price}</span><button onclick="add(${i})">কার্টে যোগ করুন</button></div></article>`).join('');
function add(i){cart.push(items[i]);renderCart();document.getElementById('count').textContent=cart.length}
function renderCart(){const el=document.getElementById('cartitems');el.innerHTML=cart.length?cart.map((p,i)=>`<div class="cartitem"><div><b>${p.name}</b><small>৳${p.price}</small></div><button class="close" onclick="removeItem(${i})">×</button></div>`).join(''):'<div class="empty">আপনার কার্ট এখনো খালি।</div>';document.getElementById('total').textContent='৳'+cart.reduce((s,p)=>s+p.price,0)}
function removeItem(i){cart.splice(i,1);document.getElementById('count').textContent=cart.length;renderCart()}
function toggleCart(){document.getElementById('cart').classList.toggle('open')}
function placeOrder(){if(!cart.length){alert('আগে কার্টে পণ্য যোগ করুন।');return}const lines=cart.map(p=>p.name+' — ৳'+p.price).join('\\n');const msg='Luna Closet অর্ডার:\\n'+lines+'\\nমোট: ৳'+cart.reduce((s,p)=>s+p.price,0);const w=window.open('','_blank');if(w){w.document.write('<pre style="white-space:pre-wrap;font:16px Arial;padding:20px">'+msg.replace(/</g,'&lt;')+'</pre><p style="font:14px Arial;padding:20px">এই অর্ডার সামারিটি কপি করে দোকানদারকে পাঠান।</p>')}else{alert(msg)}}
renderCart();
</script>
</body>
</html>
