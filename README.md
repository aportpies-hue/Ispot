# Ispot
<!doctype html>
<html lang="pl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Sklep — iPhone (11 → 14 Pro Max)</title>
  <style>
    :root{--bg:#0f172a;--card:#0b1220;--accent:#0ea5a4;--muted:#94a3b8;--glass:rgba(255,255,255,0.04)}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter, ui-sans-serif, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;background:linear-gradient(180deg,#071024 0%, #081426 100%);color:#e6eef6}
    .container{max-width:1100px;margin:36px auto;padding:20px}
    header{display:flex;align-items:center;justify-content:space-between;gap:16px}
    h1{margin:0;font-size:22px}
    .sub{color:var(--muted);font-size:13px}
    .controls{display:flex;gap:12px;align-items:center}
    .select, .search{background:var(--card);border:1px solid rgba(255,255,255,0.04);padding:10px;border-radius:10px;color:inherit}
    .search input{background:transparent;border:0;outline:0;color:inherit;width:220px}
    .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:18px;margin-top:20px}
    .card{background:var(--card);border-radius:14px;padding:14px;border:1px solid rgba(255,255,255,0.03);display:flex;flex-direction:column;gap:12px}
    .thumb{height:160px;border-radius:10px;display:flex;align-items:center;justify-content:center;background:var(--glass);overflow:hidden}
    .thumb img{max-width:100%;max-height:100%;object-fit:contain}
    .title{font-weight:600}
    .price{font-size:18px;color:var(--accent);font-weight:700}
    .meta{color:var(--muted);font-size:13px}
    .row{display:flex;gap:8px;align-items:center}
    .btn{background:linear-gradient(90deg,#06b6d4,#0ea5a4);border:0;padding:8px 12px;border-radius:10px;color:#042023;font-weight:700;cursor:pointer}
    .btn.secondary{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted);font-weight:600}
    .cart{position:fixed;right:20px;bottom:20px;background:linear-gradient(180deg,#0ea5a4,#06b6d4);padding:12px 14px;border-radius:12px;color:#042023;font-weight:700;box-shadow:0 6px 18px rgba(0,0,0,0.45);cursor:pointer}
    .cart-bubble{background:#042023;color:#aef1ee;border-radius:999px;padding:4px 8px;font-size:12px;margin-left:8px}
    footer{margin-top:28px;color:var(--muted);font-size:13px}
    /* modal */
    .modal-back{position:fixed;inset:0;background:rgba(2,6,23,0.6);display:none;align-items:center;justify-content:center}
    .modal{background:#071427;padding:18px;border-radius:12px;min-width:320px;border:1px solid rgba(255,255,255,0.03)}
    .modal h3{margin-top:0}
    .list-item{display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px dashed rgba(255,255,255,0.03)}
    .empty{color:var(--muted);padding:18px;text-align:center}
    @media (max-width:520px){.search input{width:120px}.controls{flex-direction:column;align-items:flex-start}}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div>
        <h1>Sklep z iPhone — wybierz model</h1>
        <div class="sub">Modele od iPhone 11 do iPhone 14 Pro Max (lista w kolejności)</div>
      </div>

      <div class="controls">
        <div class="search">
          <input id="search" placeholder="Szukaj modelu (np. 12 Pro)" />
        </div>
        <select id="filter" class="select">
          <option value="all">Wszystkie modele</option>
          <option value="pro">Tylko Pro / Pro Max</option>
          <option value="nonpro">Tylko standardowe</option>
        </select>
        <button id="reset" class="btn secondary">Zresetuj</button>
      </div>
    </header>

    <main>
      <div id="products" class="grid"></div>

      <div style="margin-top:20px;display:flex;gap:10px;flex-wrap:wrap;align-items:center">
        <button id="showAll" class="btn">Pokaż wszystkie</button>
        <div class="meta">Przykładowe ceny i zdjęcia zastępcze. Możesz podać własne ceny/zdjęcia.</div>
      </div>

      <footer>
        <div>Chcesz płatności? Daj znać — dodam integrację (np. Stripe, PayPal) lub formularz zamówienia.</div>
      </footer>
    </main>
  </div>

  <button id="openCart" class="cart">Koszyk <span id="cartCount" class="cart-bubble">0</span></button>

  <div id="modalBack" class="modal-back">
    <div class="modal">
      <h3>Twój koszyk</h3>
      <div id="cartList"></div>
      <div style="margin-top:12px;display:flex;gap:8px;justify-content:flex-end">
        <button id="closeModal" class="btn secondary">Zamknij</button>
        <button id="checkout" class="btn">Przejdź do płatności</button>
      </div>
    </div>
  </div>

  <script>
    const productsData = [
      {id:1,name:'iPhone 11',price:449,image:'https://via.placeholder.com/400x300?text=iPhone+11+Pro',desc:'64GB / 128GB - stan: nowy/używany'},
      {id:2,name:'iPhone 11 Pro',price:549,image:'https://via.placeholder.com/400x300?text=iPhone+11+Pro',desc:'64GB / 256GB - tryb Pro'},
      {id:3,name:'iPhone 11 Pro Max',price:599,image:'https://via.placeholder.com/400x300?text=iPhone+11+Pro+Max',desc:'największy ekran'},
      {id:4,name:'iPhone 12',price:599,image:'https://via.placeholder.com/400x300?text=iPhone+12',desc:'nowy design, 5G'},
      {id:5,name:'iPhone 12 Pro',price:649,image:'https://via.placeholder.com/400x300?text=iPhone+12+Pro',desc:'stainless steel frame'},
      {id:6,name:'iPhone 12 Pro Max',price:679,image:'https://via.placeholder.com/400x300?text=iPhone+12+Pro+Max',desc:'największa bateria w 12 series'},
      {id:7,name:'iPhone 13',price:649,image:'https://via.placeholder.com/400x300?text=iPhone+13',desc:'lepsza bateria i kamera'},
      {id:8,name:'iPhone 13 Mini',price:599,image:'https://via.placeholder.com/400x300?text=iPhone+13+Mini',desc:'kompaktowy'},
      {id:9,name:'iPhone 13 Pro',price:699,image:'https://via.placeholder.com/400x300?text=iPhone+13+Pro',desc:'ProMotion 120Hz'},
      {id:10,name:'iPhone 13 Pro Max',price:749,image:'https://via.placeholder.com/400x300?text=iPhone+13+Pro+Max',desc:'topowy model 13'},
      {id:11,name:'iPhone 14',price:749,image:'https://via.placeholder.com/400x300?text=iPhone+14',desc:'satellite + safety features'},
      {id:12,name:'iPhone 14 Plus',price:799,image:'https://via.placeholder.com/400x300?text=iPhone+14+Plus',desc:'większa odmiana 14'},
      {id:13,name:'iPhone 14 Pro',price:899,image:'https://via.placeholder.com/400x300?text=iPhone+14+Pro',desc:'Dynamic Island + Always On'},
      {id:14,name:'iPhone 14 Pro Max',price:949,image:'https://via.placeholder.com/400x300?text=iPhone+14+Pro+Max',desc:'największy i najsilniejszy'},
    ];

    // keep cart in memory
    let cart = [];

    const productsEl = document.getElementById('products');
    const cartCount = document.getElementById('cartCount');
    const modalBack = document.getElementById('modalBack');
    const cartList = document.getElementById('cartList');

    function formatPLN(n){ return n.toLocaleString('pl-PL') + ' zł'; }

    function renderProducts(list){
      productsEl.innerHTML = '';
      list.forEach(p => {
        const card = document.createElement('div'); card.className='card';
        card.innerHTML = `
          <div class="thumb"><img src="${p.image}" alt="${p.name}"></div>
          <div class="title">${p.name}</div>
          <div class="meta">${p.desc}</div>
          <div class="row" style="justify-content:space-between;align-items:center;margin-top:auto">
            <div>
              <div class="price">${formatPLN(p.price)}</div>
              <div class="meta">Dostępność: W magazynie</div>
            </div>
            <div style="display:flex;flex-direction:column;gap:8px;align-items:flex-end">
              <select data-id="${p.id}" class="qty select" style="width:90px">
                <option value="1">Ilość: 1</option>
                <option value="2">Ilość: 2</option>
                <option value="3">Ilość: 3</option>
              </select>
              <button class="btn" data-id="${p.id}">Dodaj do koszyka</button>
            </div>
          </div>
        `;
        productsEl.appendChild(card);
      });

      // attach add to cart listeners
      document.querySelectorAll('.btn[data-id]').forEach(btn=>{
        btn.addEventListener('click', ()=>{
          const id = Number(btn.getAttribute('data-id'));
          const sel = document.querySelector(`select.qty[data-id="${id}"]`);
          const qty = Number(sel.value);
          addToCart(id, qty);
        });
      });
    }

    function addToCart(id, qty){
      const prod = productsData.find(p=>p.id===id);
      const existing = cart.find(i=>i.id===id);
      if(existing){ existing.qty += qty; }
      else cart.push({id:prod.id,name:prod.name,price:prod.price,qty});
      updateCartUI();
    }

    function updateCartUI(){
      const totalQty = cart.reduce((s,i)=>s+i.qty,0);
      cartCount.textContent = totalQty;
    }

    function openCart(){
      modalBack.style.display='flex';
      renderCartModal();
    }
    function closeCart(){ modalBack.style.display='none'; }

    function renderCartModal(){
      cartList.innerHTML='';
      if(cart.length===0){ cartList.innerHTML='<div class="empty">Koszyk jest pusty</div>'; return; }
      let sum = 0;
      cart.forEach(item=>{
        const line = document.createElement('div'); line.className='list-item';
        const total = item.price * item.qty; sum += total;
        line.innerHTML = `<div><strong>${item.name}</strong> <div class="meta">${item.qty} × ${formatPLN(item.price)}</div></div><div>${formatPLN(total)} <button data-id="${item.id}" style="margin-left:8px" class="btn secondary">Usuń</button></div>`;
        cartList.appendChild(line);
      });
      const summ = document.createElement('div'); summ.style.paddingTop='10px'; summ.style.textAlign='right'; summ.innerHTML=`<div class="price">Razem: ${formatPLN(sum)}</div>`;
      cartList.appendChild(summ);

      // attach remove buttons
      document.querySelectorAll('#cartList .btn[data-id]').forEach(b=>{
        b.addEventListener('click', ()=>{
          const id = Number(b.getAttribute('data-id'));
          cart = cart.filter(i=>i.id!==id);
          updateCartUI();
          renderCartModal();
        });
      });
    }

    // filters
    const search = document.getElementById('search');
    const filter = document.getElementById('filter');
    const reset = document.getElementById('reset');
    const showAll = document.getElementById('showAll');

    function applyFilters(){
      let list = productsData.slice(); // already in desired order
      const q = search.value.trim().toLowerCase();
      if(q) list = list.filter(p=>p.name.toLowerCase().includes(q));
      const f = filter.value;
      if(f==='pro') list = list.filter(p=>/pro/i.test(p.name));
      if(f==='nonpro') list = list.filter(p=>!/pro/i.test(p.name));
      renderProducts(list);
    }

    search.addEventListener('input', applyFilters);
    filter.addEventListener('change', applyFilters);
    reset.addEventListener('click', ()=>{search.value='';filter.value='all';applyFilters();});
    showAll.addEventListener('click', ()=>{search.value='';filter.value='all';applyFilters();});

    document.getElementById('openCart').addEventListener('click', openCart);
    document.getElementById('closeModal').addEventListener('click', closeCart);
    modalBack.addEventListener('click', (e)=>{ if(e.target===modalBack) closeCart(); });
    document.getElementById('checkout').addEventListener('click', ()=>{
      if(cart.length===0){ alert('Koszyk jest pusty — dodaj coś najpierw.'); return; }
      alert('To demo: tutaj możesz podłączyć formularz zamówienia lub bramkę płatności.');
    });

    // initial render
    renderProducts(productsData);
    updateCartUI();
  </script>
</body>
</html>
