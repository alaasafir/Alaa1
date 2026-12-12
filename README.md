# Alaa1
Yw
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>دوّزها — سوق المستعمل فالمغرب</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap');

    :root {
      --ink: #17231e;
      --muted: #718078;
      --green: #167a57;
      --lime: #d8f278;
      --paper: #f6f7f1;
      --white: #fff;
      --line: #e7eae3;
      --shadow: 0 18px 55px #163d2812;
    }

    * { box-sizing: border-box }
    body {
      margin: 0;
      font-family: "Cairo", sans-serif;
      background: var(--paper);
      color: var(--ink);
    }
    button, input, textarea, select { font: inherit }
    button { cursor: pointer }
    .wrap { width: min(1160px, 92%); margin: auto }

    header {
      position: sticky; top: 0; z-index: 10;
      background: #f6f7f1eF; backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--line);
    }
    .nav {
      min-height: 74px; display: flex; align-items: center;
      justify-content: space-between; gap: 20px;
    }
    .logo { font-size: 25px; font-weight: 800; color: var(--green) }
    .logo span { color: var(--ink) }
    nav { display: flex; gap: 8px; flex-wrap: wrap }
    nav button, .icon-btn {
      border: 0; background: transparent; color: var(--ink);
      padding: 9px 13px; border-radius: 12px;
    }
    nav button:hover, nav button.active { background: #e9efdf }
    .sell-btn, .primary {
      border: 0; background: var(--green); color: white;
      padding: 11px 18px; border-radius: 13px; font-weight: 700;
    }
    main { min-height: 75vh }
    .page { display: none; padding: 42px 0 75px; animation: rise .35s ease }
    .page.active { display: block }
    @keyframes rise { from {opacity:0;transform:translateY(10px)} to {opacity:1;transform:none} }

    .hero {
      min-height: 375px; border-radius: 30px; padding: 48px;
      display: grid; grid-template-columns: 1.2fr .8fr; align-items: center;
      background: radial-gradient(circle at 75% 40%, #d8f278 0 12%, transparent 13%),
                  linear-gradient(125deg, #e4f1d4, #f4f1df 60%, #d5eadc);
      overflow: hidden; box-shadow: var(--shadow);
    }
    .hero h1 { font-size: clamp(34px, 5vw, 58px); line-height: 1.25; margin: 0 0 12px }
    .hero p { color: var(--muted); max-width: 530px; line-height: 1.9 }
    .hero-art { font-size: 145px; text-align: center; transform: rotate(-8deg); filter: drop-shadow(14px 24px 10px #193c2925); animation: float 4s ease-in-out infinite }
    @keyframes float { 50% { transform: translateY(-12px) rotate(-4deg) } }
    .search {
      margin-top: 24px; display: flex; background: white; padding: 7px;
      border-radius: 16px; max-width: 560px; box-shadow: var(--shadow);
    }
    .search input { border: 0; outline: 0; flex: 1; min-width: 0; padding: 10px }
    .section-head { display: flex; justify-content: space-between; align-items: center; margin: 38px 0 18px }
    h2 { margin: 0; font-size: 25px }
    .muted { color: var(--muted) }
    .grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 18px }
    .card {
      background: white; border: 1px solid var(--line); border-radius: 20px;
      overflow: hidden; box-shadow: 0 8px 25px #18302108;
      transition: transform .25s, box-shadow .25s; transform-style: preserve-3d;
    }
    .card:hover { transform: perspective(900px) rotateX(3deg) rotateY(-3deg) translateY(-5px); box-shadow: var(--shadow) }
    .photo { height: 190px; display: grid; place-items: center; font-size: 78px; background: linear-gradient(145deg,#edf2e8,#e0ead7) }
    .card-body { padding: 15px }
    .card h3 { margin: 0 0 5px; font-size: 17px }
    .price { color: var(--green); font-weight: 800; font-size: 19px; margin-top: 10px }
    .location { color: var(--muted); font-size: 13px }
    .tag { display:inline-block; background:#eef5df; color:#54722d; padding:4px 9px; border-radius:20px; font-size:12px }
    .filters { display:flex; gap:10px; flex-wrap:wrap; margin:20px 0 }
    .filters input, .filters select, .field input, .field textarea, .field select {
      border:1px solid var(--line); background:white; border-radius:12px; padding:12px; outline-color:var(--green)
    }
    .filters input { flex:1; min-width:180px }
    .form { max-width:650px; background:white; border:1px solid var(--line); padding:25px; border-radius:22px; box-shadow:var(--shadow) }
    .field { display:grid; gap:7px; margin:14px 0 }
    .field textarea { min-height:110px; resize:vertical }
    .detail { display:grid; grid-template-columns:1fr 1fr; gap:30px; align-items:start; background:white; border-radius:24px; padding:24px }
    .detail .photo { height:360px; border-radius:18px; font-size:130px }
    footer { border-top:1px solid var(--line); padding:24px 0; color:var(--muted); font-size:14px }
    .notice { background:#eef5df; padding:14px; border-radius:12px; color:#405b2e; margin-top:14px }
    @media(max-width:850px) {
      .grid { grid-template-columns:repeat(2,1fr) }
      .hero { grid-template-columns:1fr; padding:30px }
      .hero-art { display:none }
      .detail { grid-template-columns:1fr }
    }
    @media(max-width:520px) {
      .nav { padding:12px 0; flex-wrap:wrap }
      nav { order:3; width:100%; overflow:auto }
      nav button { white-space:nowrap }
      .grid { grid-template-columns:1fr 1fr; gap:10px }
      .photo { height:145px; font-size:58px }
      .card-body { padding:11px }
      .hero { min-height:0 }
    }
  </style>
</head>
<body>
<header>
  <div class="wrap nav">
    <div class="logo">دوّز<span>ها</span> ♻️</div>
    <nav>
      <button class="active" data-page="home">الرئيسية</button>
      <button data-page="listings">الإعلانات</button>
      <button data-page="sell">بيع غرض</button>
      <button data-page="contact">تواصل</button>
    </nav>
    <button class="sell-btn" onclick="showPage('sell')">＋ زيد إعلان</button>
  </div>
</header>

<main class="wrap">
  <section class="page active" id="home">
    <div class="hero">
      <div>
        <span class="tag">سوق المستعمل فالمغرب</span>
        <h1>شي حاجة ما بقاتش محتاجها؟<br>دوّزها للي محتاجها.</h1>
        <p>بيع وشري الأغراض المستعملة بسهولة. اختار المدينة، قلب على اللي بغيتي، وتواصل مباشرة مع البائع.</p>
        <div class="search">
          <input id="homeSearch" placeholder="شنو كتقلب عليه؟">
          <button class="primary" onclick="searchFromHome()">قلب</button>
        </div>
      </div>
      <div class="hero-art">🪑</div>
    </div>
    <div class="section-head"><h2>إعلانات جديدة</h2><button class="icon-btn" onclick="showPage('listings')">شوف الكل ←</button></div>
    <div class="grid" id="homeGrid"></div>
  </section>

  <section class="page" id="listings">
    <h2>قلب على غرضك</h2>
    <p class="muted">إعلانات مستعملة من مدن مختلفة فالمغرب.</p>
    <div class="filters">
      <input id="filterText" placeholder="قلب بالاسم..." oninput="renderListings()">
      <select id="filterCity" onchange="renderListings()">
        <option value="">جميع المدن</option><option>الدار البيضاء</option><option>الرباط</option>
        <option>مراكش</option><option>طنجة</option><option>فاس</option>
      </select>
      <select id="filterCategory" onchange="renderListings()">
        <option value="">جميع الفئات</option><option>إلكترونيات</option><option>أثاث</option>
        <option>ملابس</option><option>رياضة</option>
      </select>
    </div>
    <div class="grid" id="listingGrid"></div>
  </section>

  <section class="page" id="detail">
    <button class="icon-btn" onclick="showPage('listings')">← رجوع للإعلانات</button>
    <div id="detailContent"></div>
  </section>

  <section class="page" id="sell">
    <h2>زيد إعلان ديالك</h2>
    <p class="muted">دخل معلومات الغرض باش يبان للناس.</p>
    <form class="form" id="sellForm">
      <div class="field"><label>اسم الغرض</label><input required name="title" placeholder="مثال: دراجة مستعملة"></div>
      <div class="field"><label>الثمن بالدرهم</label><input required name="price" type="number" min="1" placeholder="مثال: 800"></div>
      <div class="field"><label>المدينة</label>
        <select name="city"><option>الدار البيضاء</option><option>الرباط</option><option>مراكش</option><option>طنجة</option><option>فاس</option></select>
      </div>
      <div class="field"><label>الفئة</label>
        <select name="category"><option>إلكترونيات</option><option>أثاث</option><option>ملابس</option><option>رياضة</option></select>
      </div>
      <div class="field"><label>وصف الغرض</label><textarea name="description" placeholder="كتب الحالة ديالو وأي معلومات مفيدة..."></textarea></div>
      <button class="primary">نشر الإعلان</button>
      <div id="formNotice"></div>
    </form>
  </section>

  <section class="page" id="contact">
    <h2>تواصل معانا</h2>
    <p class="muted">عندك سؤال ولا اقتراح؟ صيفط لينا رسالة.</p>
    <form class="form" onsubmit="event.preventDefault();document.getElementById('contactNotice').innerHTML='<div class=&quot;notice&quot;>توصلنا برسالتك—هاد النموذج تجريبي وما كيرسلش البيانات للسيرفر.</div>'">
      <div class="field"><label>الاسم</label><input required placeholder="الاسم ديالك"></div>
      <div class="field"><label>الإيميل</label><input type="email" required placeholder="name@example.com"></div>
      <div class="field"><label>الرسالة</label><textarea required placeholder="كيفاش نقدروا نعاونوك؟"></textarea></div>
      <button class="primary">صيفط الرسالة</button><div id="contactNotice"></div>
    </form>
  </section>
</main>

<footer><div class="wrap">دوّزها © 2026 — سوق المستعمل، بطريقة أسهل ♻️</div></footer>

<script>
  const products = [
    {title:"كرسي خشبي أنيق",price:350,city:"الدار البيضاء",category:"أثاث",icon:"🪑",description:"كرسي مستعمل بحالة مزيانة، مناسب للدار أو المكتب."},
    {title:"سماعات لاسلكية",price:220,city:"الرباط",category:"إلكترونيات",icon:"🎧",description:"سماعات خدامين مزيان، مع العلبة ديالهم."},
    {title:"دراجة للمدينة",price:900,city:"مراكش",category:"رياضة",icon:"🚲",description:"دراجة مستعملة ونقية، مناسبة للتنقل اليومي."},
    {title:"آلة تصوير قديمة",price:1200,city:"طنجة",category:"إلكترونيات",icon:"📷",description:"آلة تصوير فحالة جيدة لهواة التصوير."},
    {title:"طابلة صغيرة",price:280,city:"فاس",category:"أثاث",icon:"🪵",description:"طابلة عملية مستعملة، ما فيها حتى عيب كبير."},
    {title:"حذاء رياضي",price:180,city:"الدار البيضاء",category:"ملابس",icon:"👟",description:"حذاء مستعمل ونظيف، الثمن قابل للنقاش."},
    {title:"مصباح مكتبي",price:100,city:"الرباط",category:"أثاث",icon:"💡",description:"مصباح خدام ومناسب للقراية أو المكتب."},
    {title:"ساعة يد",price:450,city:"طنجة",category:"ملابس",icon:"⌚",description:"ساعة مستعملة بحالة جيدة."}
  ];

  function card(p, i) {
    return `<article class="card" onclick="showDetail(${i})">
      <div class="photo">${p.icon}</div><div class="card-body">
      <span class="tag">${p.category}</span><h3>${p.title}</h3>
      <div class="location">📍 ${p.city}</div><div class="price">${p.price} درهم</div>
      </div></article>`;
  }
  function renderHome() {
    document.getElementById("homeGrid").innerHTML = products.slice(0,4).map(card).join("");
  }
  function renderListings() {
    const text = (document.getElementById("filterText")?.value || "").toLowerCase();
    const city = document.getElementById("filterCity")?.value || "";
    const cat = document.getElementById("filterCategory")?.value || "";
    const found = products.map((p,i)=>({p,i})).filter(({p}) =>
      p.title.toLowerCase().includes(text) && (!city || p.city===city) && (!cat || p.category===cat));
    document.getElementById("listingGrid").innerHTML = found.length
      ? found.map(({p,i})=>card(p,i)).join("")
      : "<p>ما لقيناش إعلانات بهاد المواصفات.</p>";
  }
  function showPage(id) {
    document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
    document.getElementById(id).classList.add("active");
    document.querySelectorAll("nav button").forEach(b=>b.classList.toggle("active",b.dataset.page===id));
    window.scrollTo({top:0,behavior:"smooth"});
    if(id==="listings") renderListings();
  }
  document.querySelectorAll("nav button").forEach(b=>b.onclick=()=>showPage(b.dataset.page));
  function showDetail(i) {
    const p=products[i];
    document.getElementById("detailContent").innerHTML = `<div class="detail">
      <div class="photo">${p.icon}</div><div>
      <span class="tag">${p.category}</span><h1>${p.title}</h1>
      <div class="price">${p.price} درهم</div><p class="location">📍 ${p.city}</p>
      <p>${p.description}</p><button class="primary" onclick="alert('هاد الزر تجريبي: خاص ربطه بالتواصل مع البائع.')">تواصل مع البائع</button>
      <p class="muted">نصيحة: تفقد الغرض قبل ما تكمل عملية الشراء.</p></div></div>`;
    showPage("detail");
  }
  function searchFromHome() {
    document.getElementById("filterText").value=document.getElementById("homeSearch").value;
    showPage("listings"); renderListings();
  }
  document.getElementById("sellForm").addEventListener("submit", function(e) {
    e.preventDefault();
    const f=new FormData(this);
    products.unshift({
      title:f.get("title"),price:Number(f.get("price")),city:f.get("city"),
      category:f.get("category"),icon:"📦",
      description:f.get("description") || "إعلان جديد."
    });
    document.getElementById("formNotice").innerHTML='<div class="notice">تزاد الإعلان فهاد النسخة التجريبية.</div>';
    this.reset(); renderHome();
  });
  renderHome();
</script>
</body>
</html>
