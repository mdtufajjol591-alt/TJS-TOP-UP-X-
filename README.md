<!doctype html>
<html lang="bn">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>TJS LeaderX — Demo Store</title>
  <style>
    :root{
      --brand:#0b74de;
      --bg:#f6f8fb;
      --card:#ffffff;
      --muted:#6b7280;
      --radius:12px;
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    body{margin:0;background:var(--bg);color:#111;}
    .container{max-width:1100px;margin:28px auto;padding:20px;}
    header{display:flex;gap:16px;align-items:center;margin-bottom:20px}
    .logo{display:flex;align-items:center;gap:12px}
    .logo .mark{width:56px;height:56px;border-radius:12px;background:var(--brand);display:flex;align-items:center;justify-content:center;color:#fff;font-weight:700}
    h1{font-size:20px;margin:0}
    p.lead{margin:0;color:var(--muted);font-size:13px}
    .controls{margin-top:14px;display:flex;gap:8px;flex-wrap:wrap}
    .card{background:var(--card);border-radius:var(--radius);padding:14px;box-shadow:0 6px 18px rgba(12,20,40,0.06)}
    .grid{display:grid;grid-template-columns:1fr 380px;gap:18px}
    form .row{display:flex;gap:8px;margin-bottom:10px}
    label{font-size:13px;color:var(--muted);display:block;margin-bottom:6px}
    input[type="text"], input[type="number"], textarea, select{
      width:100%;padding:10px;border-radius:8px;border:1px solid #e6e9ef;font-size:14px;background:#fff;
    }
    button{background:var(--brand);color:#fff;border:0;padding:10px 12px;border-radius:10px;cursor:pointer;font-weight:600}
    .small-btn{padding:8px 10px;font-size:13px;border-radius:8px}
    .preview-img{width:100%;height:180px;object-fit:cover;border-radius:8px;background:#eef3fb;display:block}
    .products{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:12px;margin-top:12px}
    .product-card{padding:10px;border-radius:10px;background:linear-gradient(180deg,#fff,#fbfcff);display:flex;flex-direction:column;gap:8px}
    .pc-img{height:140px;border-radius:8px;object-fit:cover;background:#f3f6fb}
    .pc-title{font-weight:700}
    .muted{color:var(--muted);font-size:13px}
    .actions{display:flex;gap:8px;margin-top:auto}
    .ghost{background:transparent;border:1px solid #e6e9ef;color:#111;padding:8px;border-radius:8px;cursor:pointer}
    .settings{display:flex;gap:8px;align-items:center}
    .brand-input{width:160px}
    .top-info{display:flex;gap:10px;align-items:center}
    footer{margin-top:18px;color:var(--muted);font-size:13px;text-align:center}
    @media (max-width:880px){
      .grid{grid-template-columns:1fr; }
      .logo .mark{width:48px;height:48px}
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="logo">
        <div class="mark" id="siteMark">TL</div>
        <div>
          <h1 id="siteTitle">TJS LeaderX</h1>
          <p class="lead">Free, simple store — edit branding, add products, then upload `index.html` to GitHub Pages.</p>
        </div>
      </div>

      <div style="margin-left:auto" class="top-info card">
        <div class="settings">
          <div>
            <label style="font-size:12px;margin-bottom:4px">Site name</label>
            <input type="text" id="brandName" class="brand-input" placeholder="TJS LeaderX">
          </div>
          <div>
            <label style="font-size:12px;margin-bottom:4px">Brand color</label>
            <input type="color" id="brandColor" value="#0b74de">
          </div>
          <div style="align-self:flex-end">
            <button id="resetBtn" class="small-btn ghost">Reset</button>
          </div>
        </div>
      </div>
    </header>

    <div class="grid">
      <!-- Left: Product form + list -->
      <div>
        <div class="card">
          <h3 style="margin-top:0">Add / Edit Product</h3>
          <form id="productForm">
            <input type="hidden" id="editingId" value="">
            <div class="row">
              <div style="flex:1">
                <label>Product name</label>
                <input type="text" id="pname" required placeholder="Example: Fire Diamond">
              </div>
              <div style="width:120px">
                <label>Price</label>
                <input type="number" id="pprice" required min="0" placeholder="0.00">
              </div>
            </div>

            <div style="margin-bottom:10px">
              <label>Description</label>
              <textarea id="pdesc" rows="3" placeholder="Short description"></textarea>
            </div>

            <div style="display:flex;gap:10px;align-items:center;margin-bottom:10px">
              <div style="flex:1">
                <label>Image (PNG/JPG)</label>
                <input type="file" id="pimg" accept="image/*">
              </div>
              <div style="width:120px">
                <label>&nbsp;</label>
                <button type="button" id="clearImage" class="ghost">Clear image</button>
              </div>
            </div>

            <div style="margin-bottom:8px">
              <img id="imgPreview" class="preview-img" alt="Image preview" src="" style="display:none">
            </div>

            <div style="display:flex;gap:8px">
              <button type="submit">Save product</button>
              <button type="button" id="clearAll" class="ghost">Clear all products</button>
              <button type="button" id="exportBtn" class="small-btn">Export JSON</button>
            </div>
          </form>
        </div>

        <div class="card" style="margin-top:12px">
          <h3 style="margin-top:0">Products</h3>
          <div id="productsList" class="products">
            <!-- product cards injected here -->
          </div>
          <p id="noProducts" class="muted" style="display:none">No products yet. Add one using the form above.</p>
        </div>
      </div>

      <!-- Right: Preview / info -->
      <aside>
        <div class="card">
          <h3 style="margin-top:0">Live Preview</h3>
          <div>
            <img id="hero" src="" alt="hero" style="width:100%;height:160px;object-fit:cover;border-radius:8px;background:#eef6ff;display:block">
            <div style="margin-top:10px">
              <h2 id="previewTitle" style="margin:0">TJS LeaderX</h2>
              <p class="muted" id="previewDesc">A simple store powered by GitHub Pages & local browser storage.</p>
            </div>
          </div>
        </div>

        <div class="card" style="margin-top:12px">
          <h3 style="margin-top:0">Quick instructions</h3>
          <ol style="padding-left:18px;margin:0">
            <li>এই পেইজটি `index.html` নামে সেভ করো।</li>
            <li>GitHub রিপোজিটরিতে আপলোড করো (public)।</li>
            <li>Settings → Pages → `main` branch → root নির্বাচন করে Save করো।</li>
            <li>কয়েক মিনিটে লিংক হবে: <span class="muted">https://USERNAME.github.io/REPO/</span></li>
          </ol>
          <p style="margin-top:10px" class="muted">এই পেইজটি client-side; product ডেটা তোমার ব্রাউজারে (localStorage) থাকবে।</p>
        </div>
      </aside>
    </div>

    <footer>
      Created with ❤️ for <strong id="footerName">TJS LeaderX</strong>. Save as <code>index.html</code> and upload.
    </footer>
  </div>

  <script>
    // Small utility
    const $ = sel => document.querySelector(sel);
    const qs = sel => document.querySelectorAll(sel);

    // Elements
    const brandName = $('#brandName');
    const brandColor = $('#brandColor');
    const siteTitle = $('#siteTitle');
    const siteMark = $('#siteMark');
    const footerName = $('#footerName');
    const previewTitle = $('#previewTitle');

    const productForm = $('#productForm');
    const pname = $('#pname');
    const pprice = $('#pprice');
    const pdesc = $('#pdesc');
    const pimg = $('#pimg');
    const imgPreview = $('#imgPreview');
    const productsList = $('#productsList');
    const noProducts = $('#noProducts');
    const editingId = $('#editingId');
    const resetBtn = $('#resetBtn');
    const clearImage = $('#clearImage');
    const clearAll = $('#clearAll');
    const exportBtn = $('#exportBtn');
    const hero = $('#hero');
    const previewDesc = $('#previewDesc');

    // Data
    const STORAGE_KEY = 'tjs_products_v1';
    let products = [];

    // Initialize
    function loadBranding(){
      const savedName = localStorage.getItem('tjs_brand_name');
      const savedColor = localStorage.getItem('tjs_brand_color');
      if(savedName) brandName.value = savedName;
      if(savedColor) brandColor.value = savedColor;
      applyBranding();
    }

    function applyBranding(){
      const name = brandName.value.trim() || 'TJS LeaderX';
      const color = brandColor.value || '#0b74de';
      siteTitle.textContent = name;
      siteMark.textContent = (name.split(' ').map(s=>s[0]||'').slice(0,2).join('')).toUpperCase();
      footerName.textContent = name;
      previewTitle.textContent = name;
      document.documentElement.style.setProperty('--brand', color);
      localStorage.setItem('tjs_brand_name', name);
      localStorage.setItem('tjs_brand_color', color);
    }

    brandName.addEventListener('input', applyBranding);
    brandColor.addEventListener('input', applyBranding);

    resetBtn.addEventListener('click', ()=>{
      localStorage.removeItem('tjs_brand_name');
      localStorage.removeItem('tjs_brand_color');
      brandName.value = 'TJS LeaderX';
      brandColor.value = '#0b74de';
      applyBranding();
    });

    // File -> preview
    function readImageFile(file, cb){
      const reader = new FileReader();
      reader.onload = e => cb(e.target.result);
      reader.readAsDataURL(file);
    }

    pimg.addEventListener('change', (e)=>{
      const f = e.target.files[0];
      if(!f) return;
      readImageFile(f, dataUrl => {
        imgPreview.src = dataUrl;
        imgPreview.style.display = 'block';
        hero.src = dataUrl;
      });
    });

    clearImage.addEventListener('click', ()=>{
      pimg.value = '';
      imgPreview.src = '';
      imgPreview.style.display = 'none';
    });

    // Products storage
    function saveProducts(){
      localStorage.setItem(STORAGE_KEY, JSON.stringify(products));
    }

    function loadProducts(){
      const raw = localStorage.getItem(STORAGE_KEY);
      products = raw ? JSON.parse(raw) : [];
    }

    function renderProducts(){
      productsList.innerHTML = '';
      if(!products.length){
        noProducts.style.display = 'block';
        return;
      }
      noProducts.style.display = 'none';
      products.forEach(prod => {
        const card = document.createElement('div');
        card.className = 'product-card';
        card.innerHTML = `
          <img class="pc-img" src="${prod.image||''}" alt="${escapeHtml(prod.name)}">
          <div>
            <div class="pc-title">${escapeHtml(prod.name)}</div>
            <div class="muted">৳ ${Number(prod.price).toFixed(2)}</div>
            <div class="muted" style="font-size:13px;margin-top:6px">${escapeHtml(prod.desc||'')}</div>
          </div>
          <div class="actions">
            <button class="ghost" data-id="${prod.id}" data-action="edit">Edit</button>
            <button class="ghost" data-id="${prod.id}" data-action="delete">Delete</button>
          </div>
        `;
        productsList.appendChild(card);
      });
    }

    // Helpers
    function uid(){ return 'p_'+Math.random().toString(36).slice(2,9); }
    function escapeHtml(s){ if(!s) return ''; return (s+'').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;'); }

    // Form submit
    productForm.addEventListener('submit', (e)=>{
      e.preventDefault();
      const name = pname.value.trim();
      const price = parseFloat(pprice.value) || 0;
      const desc = pdesc.value.trim();
      const file = pimg.files[0];

      function finish(imageData){
        const curId = editingId.value;
        if(curId){
          // update existing
          const idx = products.findIndex(x=>x.id===curId);
          if(idx>-1){
            products[idx] = { ...products[idx], name, price, desc, image: imageData || products[idx].image };
          }
        } else {
          const newProd = { id: uid(), name, price, desc, image: imageData || '' };
          products.unshift(newProd);
        }
        saveProducts();
        renderProducts();
        productForm.reset();
        imgPreview.style.display = 'none';
        editingId.value = '';
        hero.src = '';
      }

      if(file){
        readImageFile(file, dataUrl => finish(dataUrl));
      } else {
        finish(null);
      }
    });

    // Clicks on product list (edit/delete)
    productsList.addEventListener('click', (e)=>{
      const btn = e.target.closest('button');
      if(!btn) return;
      const id = btn.dataset.id;
      const action = btn.dataset.action;
      if(action==='delete'){
        products = products.filter(p=>p.id !== id);
        saveProducts();
        renderProducts();
      } else if(action==='edit'){
        const prod = products.find(p=>p.id===id);
        if(!prod) return;
        editingId.value = prod.id;
        pname.value = prod.name;
        pprice.value = prod.price;
        pdesc.value = prod.desc;
        if(prod.image){
          imgPreview.src = prod.image;
          imgPreview.style.display = 'block';
          hero.src = prod.image;
        } else {
          imgPreview.src = '';
          imgPreview.style.display = 'none';
          hero.src = '';
        }
        window.scrollTo({top:0,behavior:'smooth'});
      }
    });

    clearAll.addEventListener('click', ()=>{
      if(confirm('সব প্রোডাক্ট মুছে ফেলতে চাও?')) {
        products = [];
        saveProducts();
        renderProducts();
      }
    });

    exportBtn.addEventListener('click', ()=>{
      const data = JSON.stringify(products, null, 2);
      const blob = new Blob([data], {type:'application/json'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'tjs_products.json';
      a.click();
      URL.revokeObjectURL(url);
    });

    // Load on start
    loadBranding();
    loadProducts();
    renderProducts();

    // Small UX: hero default
    hero.src = '';

    // Keep preview desc updated to show number of products
    function updatePreviewDesc(){
      const count = products.length;
      previewDesc.textContent = count ? `${count} product${count>1?'s':''} available — demo store.` : 'No products yet. Add products using the form.';
    }

    updatePreviewDesc();
    // Update preview desc on save/load
    const origSaveProducts = saveProducts;
    saveProducts = function(){ origSaveProducts(); updatePreviewDesc(); };

    // store branding on exit (redundant but safe)
    window.addEventListener('beforeunload', ()=> {
      applyBranding();
      saveProducts();
    });

    // small safety: prevent accidental file path navigation when dropping images
    window.addEventListener('dragover', e => e.preventDefault());
    window.addEventListener('drop', e => e.preventDefault());
  </script>
</body>
</html>
