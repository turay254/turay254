index.html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Hera Medica — Online Pharmacy</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <div id="app">
    <!-- Header -->
    <header class="site-header">
      <div class="container header-row">
        <div class="logo" onclick="navigateTo('#/')">
          <div class="logo-mark">HM</div>
          <div class="brand">
            Hera Medica<br><small class="muted">Medicines & Health Supplies</small>
          </div>
        </div>

        <nav class="nav" aria-label="Main navigation">
          <a href="#/" data-link>Home</a>
          <a href="#/products" data-link>Products</a>
          <a href="#/about" data-link>About</a>
          <a href="#/contact" data-link>Contact</a>
        </nav>

        <div class="searchbar">
          <input id="globalSearch" placeholder="Search medicines, e.g. Paracetamol..." />
          <button class="icon-btn" title="Search" onclick="doSearch()">🔎</button>
        </div>

        <div class="header-actions">
          <button class="icon-btn" onclick="navigateTo('#/login')" title="Account">👤</button>
          <button class="icon-btn" onclick="navigateTo('#/cart')" title="Cart">
            🛒
            <span id="cartCount" class="cart-badge hidden">0</span>
          </button>
        </div>
      </div>
    </header>

    <!-- Main -->
    <main class="container" id="page"></main>

    <!-- Footer -->
    <footer class="site-footer">
      <div class="container footer-row">
        <div>
          <strong>Hera Medica</strong> — Trusted pharmacy demo
          <div class="muted small">© 2025 Hera Medica</div>
        </div>
        <div class="footer-links">
          <a href="#/privacy">Privacy</a>
          <a href="#/terms">Terms</a>
          <a href="#/support">Support</a>
        </div>
      </div>
    </footer>
  </div>

  <script src="app.js"></script>
</body>
</html>

styles.css
:root{
    --accent: #0057a3;
    --accent-2: #0077c2;
    --bg: #f5f9fc;
    --card: #ffffff;
    --muted: #6b7280;
    --shadow: 0 6px 20px rgba(2,6,23,0.08);
    font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif;
  }
  *{box-sizing:border-box}
  html,body,#app{height:100%}
  body{
    margin:0;
    background:linear-gradient(180deg,#f8fbff 0%,var(--bg) 100%);
    color:#0f172a;
    -webkit-font-smoothing:antialiased;
    -moz-osx-font-smoothing:grayscale;
    line-height:1.45;
    padding-bottom:88px;
  }
  
  /* container */
  .container{max-width:1150px;margin:0 auto;padding:18px}
  
  /* header */
  .site-header{
    position:sticky;top:0;z-index:40;
    background:rgba(255,255,255,0.95);
    border-bottom:1px solid rgba(15,23,42,0.04);
    backdrop-filter: blur(6px);
  }
  .header-row{display:flex;align-items:center;gap:16px}
  .logo{display:flex;align-items:center;gap:10px;cursor:pointer}
  .logo-mark{width:44px;height:44px;border-radius:10px;background:linear-gradient(135deg,var(--accent),var(--accent-2));display:flex;align-items:center;justify-content:center;color:white;font-weight:800}
  .brand{font-weight:700;font-size:16px}
  .brand .muted{font-weight:400;font-size:12px;color:var(--muted)}
  
  .nav{display:flex;gap:8px;align-items:center;margin-left:6px}
  .nav a{color:#0f172a;text-decoration:none;padding:8px 10px;border-radius:8px;font-weight:600}
  .nav a:hover{background:rgba(0,87,163,0.06)}
  
  .searchbar{display:flex;align-items:center;gap:8px;flex:1;max-width:520px;margin:0 12px}
  .searchbar input{flex:1;padding:10px 12px;border-radius:999px;border:1px solid rgba(15,23,42,0.06);outline:none;font-size:14px}
  .icon-btn{background:none;border:0;cursor:pointer;padding:6px;border-radius:8px}
  .header-actions{display:flex;align-items:center;gap:8px}
  .cart-badge{position:relative;top:-8px;left:6px;background:#ef4444;color:white;border-radius:999px;padding:2px 7px;font-size:12px;font-weight:700}
  
  /* hero */
  .hero-card{background:var(--card);padding:24px;border-radius:12px;box-shadow:var(--shadow)}
  .hero{display:grid;grid-template-columns:1fr 360px;gap:20px;align-items:center;margin-top:18px}
  @media (max-width:900px){.hero{grid-template-columns:1fr}}
  
  /* layout */
  .layout{display:grid;grid-template-columns:260px 1fr;gap:18px;margin-top:18px}
  @media (max-width:900px){.layout{grid-template-columns:1fr}}
  
  /* sidebar */
  .sidebar{background:var(--card);padding:16px;border-radius:12px;box-shadow:var(--shadow)}
  .cat-btn{display:block;padding:8px;border-radius:8px;border:1px solid rgba(15,23,42,0.04);cursor:pointer;margin-bottom:8px;text-align:left}
  .cat-btn.active{background:linear-gradient(90deg,rgba(0,87,163,0.06),rgba(0,119,194,0.04));border-color:rgba(0,87,163,0.08)}
  .muted{color:var(--muted);font-size:13px}
  
  /* product grid */
  .product-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px;margin-top:12px}
  .product{background:var(--card);padding:12px;border-radius:12px;box-shadow:var(--shadow);display:flex;flex-direction:column;gap:10px}
  .product img{width:100%;height:150px;object-fit:cover;border-radius:8px}
  .product h4{margin:0;font-size:16px}
  .price{font-weight:800;color:var(--accent)}
  
  /* details */
  .details{display:flex;gap:20px;flex-wrap:wrap}
  .details .img{flex:1}
  .details .meta{flex:1;display:flex;flex-direction:column;gap:12px}
  
  /* cart */
  .cart-list{display:flex;flex-direction:column;gap:12px}
  .cart-item{display:flex;gap:12px;align-items:center;padding:12px;background:#fff;border-radius:10px;box-shadow:var(--shadow)}
  .qty-control{display:flex;align-items:center;gap:6px}
  .qty-control button{padding:6px 10px;border-radius:6px;border:1px solid rgba(15,23,42,0.06);background:transparent;cursor:pointer}
  
  /* forms */
  form{display:flex;flex-direction:column;gap:10px}
  input,textarea,select{padding:10px;border-radius:8px;border:1px solid rgba(15,23,42,0.06);outline:none}
  button.primary{background:linear-gradient(90deg,var(--accent),var(--accent-2));color:white;padding:10px;border-radius:8px;border:0;cursor:pointer;font-weight:700}
  button.ghost{background:transparent;border:1px solid rgba(15,23,42,0.06);padding:8px;border-radius:8px;cursor:pointer}
  .small{font-size:13px;color:var(--muted)}
  .center{text-align:center}
  .grid-2{display:grid;grid-template-columns:1fr 1fr;gap:12px}
  @media (max-width:560px){.grid-2{grid-template-columns:1fr}}
  
  footer.site-footer{position:fixed;left:0;right:0;bottom:0;background:rgba(255,255,255,0.98);border-top:1px solid rgba(15,23,42,0.04)}
  .footer-row{display:flex;align-items:center;justify-content:space-between;padding:12px}
  .footer-links a{color:var(--muted);text-decoration:none;margin-left:12px}
  
  .hidden{display:none}
  .error{color:#ef4444;font-size:13px}


  app.js
/* Hera Medica SPA — app.js
   - Clean medical theme
   - Full pages: Home, Products, Product details, Cart, Checkout, Confirmation, Login/Signup, About, Contact
   - localStorage cart + user, sessionStorage lastOrder
   - Feedback form (SheetDB placeholder)
*/

/* ---------------------------
   Data (products)
---------------------------- */
const PRODUCTS = [
    { id: "m1", title: "Paracetamol 500mg (20 tabs)", category: "Pain Relief", price: 3.50, img: "https://images.pexels.com/photos/3652092/pexels-photo-3652092.jpeg", rating:4.6, description: "Fast-acting pain & fever relief. Follow dosage instructions." },
    { id: "m2", title: "Cough Syrup 200ml", category: "Cold & Flu", price: 6.75, img: "https://images.pexels.com/photos/30336397/pexels-photo-30336397.jpeg", rating:4.4, description: "Soothes cough and reduces throat irritation." },
    { id: "m3", title: "Vitamin C 1000mg (30 tabs)", category: "Vitamins", price: 8.00, img: "https://images.pexels.com/photos/3683041/pexels-photo-3683041.jpeg", rating:4.7, description: "Immune support and antioxidant." },
    { id: "m4", title: "Antiseptic Cream 50g", category: "First Aid", price: 4.20, img: "https://images.pexels.com/photos/30776195/pexels-photo-30776195.jpeg", rating:4.3, description: "Topical antiseptic for minor wounds." },
    { id: "m5", title: "Medical Bandage Pack", category: "First Aid", price: 5.50, img: "https://images.pexels.com/photos/7722865/pexels-photo-7722865.jpeg", rating:4.2, description: "Elastic bandages for sprains and dressing." },
    { id: "m6", title: "Digital Thermometer", category: "Health Devices", price: 12.00, img: "https://images.pexels.com/photos/3873176/pexels-photo-3873176.jpeg", rating:4.5, description: "Quick-read thermometer with fever alert." },
    { id: "m7", title: "Hand Sanitizer 250ml", category: "Hygiene", price: 2.99, img: "https://images.pexels.com/photos/3987142/pexels-photo-3987142.jpeg", rating:4.6, description: "Alcohol-based sanitizer for hand hygiene." },
    { id: "m8", title: "Multivitamin Gummies (60)", category: "Vitamins", price: 10.50, img: "https://images.pexels.com/photos/14027300/pexels-photo-14027300.jpeg", rating:4.4, description: "Daily multivitamin support for adults." }
  ];
  
  /* ---------------------------
     Storage keys
  ---------------------------- */
  const CART_KEY = "heramedica_cart_v1";
  const USER_KEY = "heramedica_user_v1";
  
  /* ---------------------------
     Storage helpers
  ---------------------------- */
  function loadCart(){ try{ const raw = localStorage.getItem(CART_KEY); return raw ? JSON.parse(raw) : {}; } catch(e){ return {}; } }
  function saveCart(cart){ localStorage.setItem(CART_KEY, JSON.stringify(cart)); renderCartCount(); }
  function loadUser(){ try{ const raw = localStorage.getItem(USER_KEY); return raw ? JSON.parse(raw) : null;}catch(e){return null} }
  function saveUser(u){ localStorage.setItem(USER_KEY, JSON.stringify(u)); }
  function logoutUser(){ localStorage.removeItem(USER_KEY); renderAuthState(); navigateTo('#/'); }
  
  /* ---------------------------
     Utils
  ---------------------------- */
  function findProduct(id){ return PRODUCTS.find(p => p.id === id); }
  function currency(n){ return "$" + Number(n).toFixed(2); }
  function escapeHtml(s){ if(!s) return ""; return s.replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }
  
  /* ---------------------------
     Router
  ---------------------------- */
  window.addEventListener('hashchange', router);
  window.addEventListener('load', () => {
    renderCartCount();
    renderAuthState();
    router();
    const gs = document.getElementById('globalSearch'); if(gs) gs.addEventListener('keypress', (e)=>{ if(e.key==='Enter') doSearch(); })
  });
  
  function navigateTo(hash){ location.hash = hash; }
  function router(){
    const hash = location.hash || "#/";
    const pageEl = document.getElementById('page');
  
    if(hash === "#/" || hash === "") pageEl.innerHTML = renderHome();
    else if(hash.startsWith("#/products")) pageEl.innerHTML = renderProducts();
    else if(hash.startsWith("#/product/")) {
      const id = hash.split("/")[2];
      pageEl.innerHTML = renderProductDetails(id);
    }
    else if(hash === "#/cart") pageEl.innerHTML = renderCartPage();
    else if(hash === "#/checkout") pageEl.innerHTML = renderCheckout();
    else if(hash === "#/confirm") pageEl.innerHTML = renderConfirmation();
    else if(hash === "#/login") pageEl.innerHTML = renderLoginSignup();
    else if(hash === "#/signup") pageEl.innerHTML = renderSignup();
    else if(hash === "#/about") pageEl.innerHTML = renderAbout();
    else if(hash === "#/contact") pageEl.innerHTML = renderContact();
    else pageEl.innerHTML = `<div class="hero-card"><h3>Page not found</h3></div>`;
  }
  
  /* ---------------------------
     Header helpers
  ---------------------------- */
  function renderCartCount(){
    const cart = loadCart();
    const count = Object.values(cart).reduce((s,it)=> s + it.qty, 0);
    const el = document.getElementById('cartCount'); if(!el) return;
    if(count > 0){ el.textContent = count; el.classList.remove('hidden'); } else el.classList.add('hidden');
  }
  function renderAuthState(){ /* future: update header with name */ }
  
  /* ---------------------------
     Pages: Home
  ---------------------------- */
  function renderHome(){
    const featured = PRODUCTS.slice(0,4).map(p => `
      <div class="product">
        <img src="${p.img}" alt="${escapeHtml(p.title)}" />
        <div>
          <h4>${escapeHtml(p.title)}</h4>
          <div class="small">${escapeHtml(p.category)} · <span class="price">${currency(p.price)}</span></div>
          <div style="display:flex;gap:8px;margin-top:8px">
            <button class="primary" onclick="navigateTo('#/product/${p.id}')">View</button>
            <button class="ghost" onclick="addToCart('${p.id}')">Add</button>
          </div>
        </div>
      </div>
    `).join('');
  
    const cats = uniqueCategories().map(c => `<button class="cat-btn" onclick="navigateTo('#/products?cat=${encodeURIComponent(c)}')">${escapeHtml(c)}</button>`).join('');
  
    return `
      <section class="hero-card hero">
        <div>
          <h1>Hera Medica</h1>
          <p class="muted">Trusted medicines & health products — local delivery available.</p>
          <div style="margin-top:14px">
            <button class="primary" onclick="navigateTo('#/products')">Shop Medicines</button>
            <button class="ghost" onclick="navigateTo('#/about')">About us</button>
          </div>
  
          <div style="margin-top:18px">
            <h3>Featured</h3>
            <div class="featured-products">${featured}</div>
          </div>
        </div>
  
        <div class="hero-card" style="padding:18px">
          <h3 style="margin:0 0 8px">Shop by category</h3>
          <div class="categories">${cats}</div>
          <div style="margin-top:12px" class="muted small">Orders over $50 qualify for free local delivery.</div>
        </div>
      </section>
    `;
  }
  
  /* ---------------------------
     Products list
  ---------------------------- */
  function renderProducts(){
    const hash = location.hash || "#/products";
    let url = new URL("http://dummy" + hash.replace("#","/"));
    const selectedCat = url.searchParams.get('cat') || "";
  
    const categories = uniqueCategories();
    const categoryButtons = categories.map(c => `<button class="cat-btn ${c===selectedCat ? 'active':''}" onclick="filterByCategory('${c}')">${escapeHtml(c)}</button>`).join('');
  
    const search = window._searchTerm || "";
    const priceMin = window._priceMin ?? 0;
    const priceMax = window._priceMax ?? 1000;
  
    let list = PRODUCTS.filter(p => {
      if(selectedCat && p.category !== selectedCat) return false;
      if(search && !p.title.toLowerCase().includes(search.toLowerCase()) && !p.description.toLowerCase().includes(search.toLowerCase())) return false;
      if(p.price < priceMin || p.price > priceMax) return false;
      return true;
    });
  
    const grid = list.map(p => `
      <div class="product">
        <img src="${p.img}" alt="${escapeHtml(p.title)}" />
        <h4>${escapeHtml(p.title)}</h4>
        <div class="small">${escapeHtml(p.category)}</div>
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div class="price">${currency(p.price)}</div>
          <div>
            <button class="ghost" onclick="navigateTo('#/product/${p.id}')">View</button>
            <button class="primary" onclick="addToCart('${p.id}')">Add</button>
          </div>
        </div>
      </div>
    `).join('');
  
    return `
      <div class="layout">
        <aside class="sidebar">
          <h3>Filters</h3>
          <div>
            <strong>Categories</strong>
            <div style="margin-top:8px">${categoryButtons}</div>
          </div>
          <div style="margin-top:12px">
            <strong>Price</strong>
            <div style="display:flex;gap:8px;margin-top:8px">
              <input id="minPrice" type="number" min="0" value="${priceMin}" placeholder="min" />
              <input id="maxPrice" type="number" min="0" value="${priceMax}" placeholder="max" />
            </div>
            <div style="margin-top:8px">
              <button class="primary" onclick="applyPriceFilter()">Apply</button>
              <button class="ghost" onclick="clearFilters()">Clear</button>
            </div>
          </div>
        </aside>
  
        <section>
          <div style="display:flex;justify-content:space-between;align-items:center">
            <h2>Products</h2>
            <div class="muted">${list.length} results</div>
          </div>
  
          <div style="margin-top:12px;display:flex;gap:10px;align-items:center">
            <input id="pageSearch" placeholder="Search in products..." style="flex:1;padding:8px;border-radius:8px;border:1px solid rgba(15,23,42,0.06)"/>
            <button class="primary" onclick="doPageSearch()">Search</button>
          </div>
  
          <div style="margin-top:16px" class="product-grid">${grid}</div>
        </section>
      </div>
    `;
  }
  function uniqueCategories(){ return Array.from(new Set(PRODUCTS.map(p=>p.category))) }
  function filterByCategory(cat){ navigateTo('#/products?cat=' + encodeURIComponent(cat)); }
  function applyPriceFilter(){ const min = Number(document.getElementById('minPrice').value || 0); const max = Number(document.getElementById('maxPrice').value || 100000); window._priceMin = min; window._priceMax = max; router(); }
  function clearFilters(){ window._searchTerm = ""; window._priceMin = 0; window._priceMax = 1000; navigateTo('#/products'); }
  function doPageSearch(){ const q = document.getElementById('pageSearch').value.trim(); window._searchTerm = q; router(); }
  function doSearch(){ const q = document.getElementById('globalSearch').value.trim(); window._searchTerm = q; navigateTo('#/products'); }
  
  /* ---------------------------
     Product Details + feedback
  ---------------------------- */
  function renderProductDetails(id){
    const p = findProduct(id);
    if(!p) return `<div class="hero-card"><h3>Product not found</h3></div>`;
  
    return `
      <div class="hero-card details">
        <div class="img">
          <img src="${p.img}" alt="${escapeHtml(p.title)}" style="width:100%;height:420px;object-fit:cover;border-radius:12px" />
        </div>
        <div class="meta">
          <h2>${escapeHtml(p.title)}</h2>
          <div class="muted">${escapeHtml(p.category)} · ${p.rating} ★</div>
          <div class="price" style="font-size:20px;margin-top:6px">${currency(p.price)}</div>
          <p class="muted">${escapeHtml(p.description)}</p>
  
          <div style="display:flex;gap:10px;margin-top:12px">
            <button class="primary" onclick="addToCart('${p.id}', true)">Add to Cart</button>
            <button class="ghost" onclick="navigateTo('#/checkout')">Buy Now</button>
          </div>
  
          <div style="margin-top:16px">
            <h4>Feedback</h4>
            <p class="muted small">Share your rating & comment</p>
            ${renderFeedbackForm(p.id)}
          </div>
        </div>
      </div>
    `;
  }
  
  function renderFeedbackForm(productId){
    return `
      <form id="feedbackForm" onsubmit="submitFeedback(event,'${productId}')">
        <div class="grid-2">
          <input id="fbName" required placeholder="Your name" />
          <select id="fbRating" required>
            <option value="">Rating</option>
            <option>5</option><option>4</option><option>3</option><option>2</option><option>1</option>
          </select>
        </div>
        <textarea id="fbComment" rows="3" placeholder="Your comment"></textarea>
        <div style="display:flex;gap:8px;align-items:center">
          <button type="submit" class="primary">Send feedback</button>
          <div id="fbMsg" class="muted"></div>
        </div>
      </form>
    `;
  }
  
  async function submitFeedback(ev, productId){
    ev.preventDefault();
    const name = document.getElementById('fbName').value.trim();
    const rating = document.getElementById('fbRating').value;
    const comment = document.getElementById('fbComment').value.trim();
    const msgEl = document.getElementById('fbMsg');
  
    if(!name || !rating){ msgEl.textContent = "Please fill name & rating."; return; }
  
    // Replace with your SheetDB endpoint to persist feedback to Google Sheets
    const SHEETDB_URL = "https://sheetdb.io/api/v1/YOUR_SHEETDB_KEY";
  
    const payload = {
      data: { productId, name, rating, comment, createdAt: (new Date()).toISOString() }
    };
  
    if(SHEETDB_URL.includes("YOUR_SHEETDB_KEY")){
      msgEl.textContent = "Feedback saved locally (demo). Replace SHEETDB_URL in app.js to post to a sheet.";
      console.log("Demo feedback:", payload);
      ev.target.reset();
      return;
    }
  
    try{
      msgEl.textContent = "Sending...";
      const res = await fetch(SHEETDB_URL, { method:"POST", headers: {"Content-Type":"application/json"}, body: JSON.stringify(payload) });
      if(res.ok){ msgEl.textContent = "Thanks! Feedback sent."; ev.target.reset(); } else { msgEl.textContent = "Failed to send. See console."; console.error(await res.text()); }
    }catch(err){ msgEl.textContent = "Network error. See console."; console.error(err); }
  }
  
  /* ---------------------------
     Cart functions
  ---------------------------- */
  function addToCart(productId, showToast){
    const cart = loadCart();
    const it = cart[productId] || { id: productId, qty: 0 };
    it.qty = Math.min(99, it.qty + 1);
    cart[productId] = it;
    saveCart(cart);
    if(showToast) alert("Added to cart!");
    renderCartCount();
  }
  
  function renderCartPage(){
    const cart = loadCart();
    const keys = Object.keys(cart);
    if(keys.length === 0){
      return `<div class="hero-card center"><h3>Your cart is empty</h3><p class="muted">Add medicines to start your order.</p><div style="margin-top:12px"><button class="primary" onclick="navigateTo('#/products')">Shop products</button></div></div>`;
    }
  
    const itemsHtml = keys.map(k => {
      const row = cart[k];
      const p = findProduct(row.id);
      const subtotal = p.price * row.qty;
      return `
        <div class="cart-item">
          <img src="${p.img}" alt="${escapeHtml(p.title)}" style="width:90px;height:70px;object-fit:cover;border-radius:8px" />
          <div style="flex:1">
            <div style="display:flex;justify-content:space-between;align-items:center">
              <div>
                <strong>${escapeHtml(p.title)}</strong>
                <div class="small muted">${escapeHtml(p.category)}</div>
              </div>
              <div class="price">${currency(subtotal)}</div>
            </div>
            <div style="margin-top:8px;display:flex;align-items:center;gap:12px">
              <div class="qty-control">
                <button onclick="updateQty('${p.id}', ${row.qty-1})">-</button>
                <div style="padding:6px 10px;border-radius:6px;background:#f3f4f6">${row.qty}</div>
                <button onclick="updateQty('${p.id}', ${row.qty+1})">+</button>
              </div>
              <button class="ghost" onclick="removeFromCart('${p.id}')">Remove</button>
            </div>
          </div>
        </div>
      `;
    }).join('');
  
    const total = keys.reduce((s,k) => s + findProduct(k).price * cart[k].qty, 0);
  
    return `
      <div>
        <h2>Your cart</h2>
        <div style="margin-top:12px" class="cart-list">${itemsHtml}</div>
        <div style="margin-top:18px;display:flex;justify-content:space-between;align-items:center">
          <div class="muted">Shipping & taxes calculated at checkout</div>
          <div style="display:flex;gap:8px;align-items:center">
            <div><strong>Total: ${currency(total)}</strong></div>
            <button class="primary" onclick="navigateTo('#/checkout')">Checkout</button>
          </div>
        </div>
      </div>
    `;
  }
  
  function updateQty(id, qty){
    if(qty < 1) return removeFromCart(id);
    const cart = loadCart();
    if(cart[id]){ cart[id].qty = qty; saveCart(cart); }
    router();
  }
  function removeFromCart(id){
    const cart = loadCart();
    delete cart[id];
    saveCart(cart);
    router();
  }
  
  /* ---------------------------
     Checkout & Payment
  ---------------------------- */
  function renderCheckout(){
    const cart = loadCart();
    const keys = Object.keys(cart);
    if(keys.length === 0) {
      return `<div class="hero-card center"><h3>Your cart is empty</h3><p class="muted">Add products to start your order.</p><div style="margin-top:12px"><button class="primary" onclick="navigateTo('#/products')">Shop products</button></div></div>`;
    }
    const total = keys.reduce((s,k) => s + findProduct(k).price * cart[k].qty, 0);
  
    return `
      <div class="hero-card">
        <h2>Shipping & Payment</h2>
        <div class="grid-2" style="margin-top:12px">
          <form id="checkoutForm" onsubmit="submitPayment(event)">
            <h4>Shipping address</h4>
            <input id="shipName" required placeholder="Full name" />
            <input id="shipEmail" type="email" required placeholder="Email" />
            <input id="shipAddress" required placeholder="Street address" />
            <div class="grid-2">
              <input id="shipCity" required placeholder="City" />
              <input id="shipZip" required placeholder="Postal code" />
            </div>
            <h4 style="margin-top:8px">Payment</h4>
            <input id="cardNumber" required placeholder="Card number (demo)" />
            <div style="display:flex;gap:8px">
              <input id="cardExp" required placeholder="MM/YY" />
              <input id="cardCVC" required placeholder="CVC" />
            </div>
            <div style="margin-top:12px;display:flex;gap:10px;align-items:center">
              <button class="primary" type="submit">Pay ${currency(total)}</button>
              <button type="button" class="ghost" onclick="navigateTo('#/cart')">Back to cart</button>
            </div>
            <div id="checkoutError" class="error"></div>
          </form>
  
          <div>
            <h4>Your order</h4>
            <div id="orderSummary">${renderOrderSummaryHtml(keys)}</div>
          </div>
        </div>
      </div>
    `;
  }
  function renderOrderSummaryHtml(keys){
    const rows = keys.map(k => {
      const p = findProduct(k);
      const qty = loadCart()[k].qty;
      return `<div style="display:flex;justify-content:space-between;margin:8px 0"><div>${escapeHtml(p.title)} × ${qty}</div><div>${currency(p.price * qty)}</div></div>`;
    }).join('');
    const total = keys.reduce((s,k) => s + findProduct(k).price * loadCart()[k].qty, 0);
    return `${rows}<hr><div style="display:flex;justify-content:space-between"><strong>Total</strong><strong>${currency(total)}</strong></div>`;
  }
  
  function submitPayment(e){
    e.preventDefault();
    const name = document.getElementById('shipName').value.trim();
    const email = document.getElementById('shipEmail').value.trim();
    const addr = document.getElementById('shipAddress').value.trim();
    const city = document.getElementById('shipCity').value.trim();
    const zip = document.getElementById('shipZip').value.trim();
    const card = document.getElementById('cardNumber').value.replace(/\s+/g,'');
    const exp = document.getElementById('cardExp').value.trim();
    const cvc = document.getElementById('cardCVC').value.trim();
    const errEl = document.getElementById('checkoutError');
  
    // Simple validation
    const emailOK = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
    if(!emailOK){ errEl.textContent = "Please enter a valid email."; return; }
    if(!name || !addr || !city || !zip) { errEl.textContent = "Please complete shipping information."; return; }
    if(card.length < 10 || card.length > 19){ errEl.textContent = "Invalid card number (demo)."; return; }
    if(!/^\d{2}\/\d{2}$/.test(exp)){ errEl.textContent = "Expiration must be MM/YY."; return; }
    if(!/^\d{3,4}$/.test(cvc)){ errEl.textContent = "CVC looks wrong."; return; }
  
    // simulate processing
    errEl.textContent = "";
    const submitBtn = document.querySelector('button.primary[type="submit"]'); if(submitBtn) submitBtn.textContent = "Processing...";
    setTimeout(() => {
      const order = {
        id: "HM-" + Math.random().toString(36).slice(2,9).toUpperCase(),
        createdAt: (new Date()).toISOString(),
        name, email, addr, city, zip,
        items: loadCart()
      };
      sessionStorage.setItem('lastOrder', JSON.stringify(order));
      localStorage.removeItem(CART_KEY);
      renderCartCount();
      navigateTo('#/confirm');
    }, 900);
  }
  
  /* ---------------------------
     Confirmation
  ---------------------------- */
  function renderConfirmation(){
    const raw = sessionStorage.getItem('lastOrder');
    if(!raw) return `<div class="hero-card center"><h3>No recent order found</h3><p class="muted">If you just paid, please check your email or try again.</p></div>`;
    const order = JSON.parse(raw);
    const items = Object.keys(order.items).map(k => {
      const p = findProduct(k);
      const qty = order.items[k].qty;
      return `<div style="display:flex;justify-content:space-between;margin:6px 0"><div>${escapeHtml(p.title)} × ${qty}</div><div>${currency(p.price * qty)}</div></div>`;
    }).join('');
    const total = Object.keys(order.items).reduce((s,k) => s + findProduct(k).price * order.items[k].qty, 0);
  
    return `
      <div class="hero-card center">
        <h2>Thank you — Order Confirmed</h2>
        <p class="muted">Order <strong>${escapeHtml(order.id)}</strong> placed on ${new Date(order.createdAt).toLocaleString()}.</p>
        <div style="margin-top:12px;text-align:left;max-width:640px">
          <h4>Shipping</h4>
          <div>${escapeHtml(order.name)}</div>
          <div>${escapeHtml(order.addr)}, ${escapeHtml(order.city)} — ${escapeHtml(order.zip)}</div>
          <h4 style="margin-top:12px">Items</h4>
          ${items}
          <hr>
          <div style="display:flex;justify-content:space-between"><strong>Total</strong><strong>${currency(total)}</strong></div>
        </div>
        <div style="margin-top:14px">
          <button class="primary" onclick="navigateTo('#/products')">Continue shopping</button>
        </div>
      </div>
    `;
  }
  
  /* ---------------------------
     Login / Signup
  ---------------------------- */
  function renderLoginSignup(){
    const user = loadUser();
    if(user){
      return `<div class="hero-card center"><h3>Welcome back, ${escapeHtml(user.name)}</h3><p class="muted">Signed in as ${escapeHtml(user.email)}</p><div style="margin-top:12px"><button class="primary" onclick="logoutUser();navigateTo('#/')">Sign out</button></div></div>`;
    }
  
    return `
      <div class="grid-2" style="gap:20px">
        <div class="hero-card">
          <h3>Login</h3>
          <form onsubmit="login(event)">
            <input id="loginEmail" type="email" placeholder="Email" required />
            <input id="loginPassword" type="password" placeholder="Password" required />
            <div style="display:flex;gap:8px">
              <button class="primary" type="submit">Sign in</button>
              <button class="ghost" type="button" onclick="navigateTo('#/signup')">Create account</button>
            </div>
            <div id="loginError" class="error"></div>
          </form>
        </div>
  
        <div class="hero-card">
          <h3>Create account</h3>
          <form id="signupForm" onsubmit="signup(event)">
            <input id="signupName" placeholder="Full name" required />
            <input id="signupEmail" type="email" placeholder="Email" required />
            <input id="signupPassword" type="password" placeholder="Password (min 6)" required />
            <div style="display:flex;gap:8px">
              <button class="primary" type="submit">Sign up</button>
            </div>
            <div id="signupError" class="error"></div>
          </form>
        </div>
      </div>
    `;
  }
  function renderSignup(){ return renderLoginSignup(); }
  
  function login(e){
    e.preventDefault();
    const email = document.getElementById('loginEmail').value.trim();
    const pass = document.getElementById('loginPassword').value;
    const err = document.getElementById('loginError');
    if(!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)){ err.textContent = "Invalid email."; return; }
    if(pass.length < 4){ err.textContent = "Password too short."; return; }
    const user = { name: email.split('@')[0], email, createdAt: new Date().toISOString() };
    saveUser(user); err.textContent = ""; navigateTo('#/'); renderAuthState(); alert("Signed in (demo).");
  }
  function signup(e){
    e.preventDefault();
    const name = document.getElementById('signupName').value.trim();
    const email = document.getElementById('signupEmail').value.trim();
    const pass = document.getElementById('signupPassword').value;
    const err = document.getElementById('signupError');
    if(name.length < 2){ err.textContent = "Please provide your name."; return; }
    if(!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)){ err.textContent = "Invalid email."; return; }
    if(pass.length < 6){ err.textContent = "Password must be at least 6 chars."; return; }
    const user = { name, email, createdAt: new Date().toISOString() };
    saveUser(user); err.textContent = ""; navigateTo('#/'); renderAuthState(); alert("Account created (demo).");
  }
  
  /* ---------------------------
     About & Contact
  ---------------------------- */
  function renderAbout(){ return `<div class="hero-card"><h2>About Hera Medica</h2><p class="muted">Hera Medica is a demonstration pharmacy storefront built as a responsive front-end. For production, integrate a secure backend and verified inventory.</p></div>`; }
  function renderContact(){ return `<div class="hero-card"><h2>Contact</h2><p class="muted">For demo support, inspect localStorage & sessionStorage. This demo does not send real emails.</p></div>`; }
  
  /* ---------------------------
     Expose functions for inline handlers
  ---------------------------- */
  window.addToCart = addToCart;
  window.navigateTo = navigateTo;
  window.filterByCategory = filterByCategory;
  window.updateQty = updateQty;
  window.removeFromCart = removeFromCart;
  window.applyPriceFilter = applyPriceFilter;
  window.clearFilters = clearFilters;
  window.doSearch = doSearch;
  window.doPageSearch = doPageSearch;
  window.submitFeedback = submitFeedback;
  window.login = login;
  window.signup = signup;
  window.submitPayment = submitPayment;
