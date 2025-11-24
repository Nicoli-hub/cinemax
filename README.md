<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>RedScreen Cinema</title>
  <style>
    :root{--bg:#000;--accent:#b30000;--accent2:#ff0000;--muted:#bdbdbd}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,system-ui,Arial,Helvetica;background:var(--bg);color:#fff}
    header{background:linear-gradient(90deg,var(--accent),#220000);padding:16px 20px}
    .top{max-width:1200px;margin:0 auto;display:flex;align-items:center;justify-content:space-between;gap:12px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:56px;height:56px;border-radius:8px;background:var(--accent);display:flex;align-items:center;justify-content:center;font-weight:900;color:#fff;font-size:28px}
    h1{margin:0;font-size:20px}
    nav{display:flex;gap:8px;align-items:center}
    .nav-btn{background:transparent;border:1px solid rgba(255,255,255,0.06);padding:8px 12px;border-radius:8px;color:#fff;cursor:pointer;font-weight:600}
    .nav-btn.primary{background:var(--accent);border-color:transparent}

    .cats{display:flex;gap:8px;flex-wrap:wrap;padding:14px 20px;justify-content:center;background:#070707;border-bottom:1px solid rgba(255,255,255,0.02)}
    .cat{background:transparent;border:1px solid rgba(255,255,255,0.04);padding:8px 14px;border-radius:999px;cursor:pointer}
    .cat.active{background:var(--accent);border-color:var(--accent2)}

    .container{max-width:1200px;margin:20px auto;padding:0 20px}
    .controls{display:flex;gap:12px;align-items:center;margin-top:12px}
    input[type=search],select{padding:10px 12px;border-radius:8px;border:1px solid rgba(255,255,255,0.06);background:#0a0a0a;color:#fff}
    .grow{flex:1}

    .slider{position:relative;height:370px;border-radius:10px;overflow:hidden;background:#111}
    .slides{display:flex;height:100%;transition:transform .6s ease}
    .slide{min-width:100%;display:flex;align-items:flex-end;padding:24px;background-size:cover;background-position:center}
    .slide h2{margin:0;font-size:34px;text-shadow:0 4px 20px rgba(0,0,0,0.7)}
    .dots{position:absolute;left:50%;transform:translateX(-50%);bottom:12px;display:flex;gap:8px}
    .dot{width:10px;height:10px;border-radius:10px;background:rgba(255,255,255,0.2);cursor:pointer}
    .dot.active{background:var(--accent)}

    .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:18px;margin-top:18px}
    .card{background:linear-gradient(180deg,#0b0b0b,#0f0f0f);border-radius:10px;overflow:hidden;border:1px solid rgba(255,255,255,0.03)}
    .poster{height:300px;background-size:cover;background-position:center}
    .meta{padding:12px}
    .title{font-weight:700;margin:0}
    .sub{color:var(--muted);font-size:13px;margin:4px 0}
    .actions{display:flex;gap:8px;margin-top:10px}
    .btn{padding:8px 10px;border-radius:8px;border:none;cursor:pointer}
    .btn.buy{background:var(--accent);color:#fff}
    .btn.info{background:transparent;border:1px solid rgba(255,255,255,0.04);color:#fff}

    .modal{position:fixed;inset:0;display:none;align-items:center;justify-content:center;padding:20px;background:rgba(0,0,0,0.6);z-index:50}
    .modal.show{display:flex}
    .modal-card{width:100%;max-width:980px;background:#0b0b0b;border-radius:10px;padding:18px;border:1px solid rgba(255,255,255,0.04)}
    .modal-head{display:flex;justify-content:space-between;align-items:center}
    .seats{display:grid;grid-template-columns:repeat(10,36px);gap:8px;justify-content:center;padding:12px;background:rgba(255,255,255,0.02);border-radius:8px}
    .seat{width:36px;height:36px;border-radius:6px;background:#121212;display:flex;align-items:center;justify-content:center;border:1px solid rgba(255,255,255,0.04);cursor:pointer}
    .seat.selected{background:var(--accent);color:#fff}
    .seat.taken{background:#333;color:#777;cursor:not-allowed}

    section.page{display:none;padding:20px}
    section.page.active{display:block}

    footer{padding:20px;text-align:center;color:var(--muted);margin-top:30px}

    @media (max-width:800px){.poster{height:200px}.slides{height:220px}.seats{grid-template-columns:repeat(8,32px)}}
  </style>
</head>
<body>
  <header>
    <div class="top">
      <div class="brand">
        <div class="logo">C</div>
        <div>
          <h1>RedScreen Cinema</h1>
          <div style="font-size:12px;color:var(--muted)">Experiência premium — vendas online • escolha de assentos</div>
        </div>
      </div>
      <nav>
        <button class="nav-btn" data-target="home">Início</button>
        <button class="nav-btn" data-target="cartaz">Em Cartaz</button>
        <button class="nav-btn" data-target="horarios">Horários</button>
        <button class="nav-btn" data-target="noticias">Notícias</button>
        <button class="nav-btn" data-target="ingressos">Ingressos</button>
        <button class="nav-btn primary" data-target="conta">Minha Conta</button>
      </nav>
    </div>
  </header>

  <div class="cats">
    <button class="cat" data-cat="Ação">Ação</button>
    <button class="cat" data-cat="Aventura">Aventura</button>
    <button class="cat" data-cat="Drama">Drama</button>
    <button class="cat" data-cat="Comédia">Comédia</button>
    <button class="cat" data-cat="Suspense">Suspense</button>
    <button class="cat" data-cat="Animação">Animação</button>
  </div>

  <main class="container">
    <section id="home" class="page active">
      <div class="slider" id="slider">
        <div class="slides" id="slides"></div>
        <div class="dots" id="dots"></div>
      </div>

      <div class="controls">
        <input type="search" id="search" placeholder="Buscar filmes, atores ou diretores..." class="grow">
        <select id="city">
          <option value="all">Todas as cidades</option>
          <option value="Cuiabá">Cuiabá</option>
          <option value="Várzea Grande">Várzea Grande</option>
          <option value="Rondonópolis">Rondonópolis</option>
          <option value="Sinop">Sinop</option>
          <option value="Sorriso">Sorriso</option>
        </select>
        <select id="sort">
          <option value="popular">Mais populares</option>
          <option value="new">Lançamentos</option>
          <option value="az">A → Z</option>
        </select>
      </div>

      <h2 style="margin-top:18px">Em Destaque</h2>
      <div class="grid" id="featured"></div>
    </section>

    <section id="cartaz" class="page">
      <h2>Em Cartaz</h2>
      <div class="grid" id="catalog"></div>
    </section>

    <section id="horarios" class="page">
      <h2>Horários</h2>
      <p style="color:var(--muted)">Selecione um filme e cidade para ver horários disponíveis.</p>
      <div id="showtimes"></div>
    </section>

    <section id="noticias" class="page">
      <h2>Notícias</h2>
      <div id="news"></div>
    </section>

    <section id="ingressos" class="page">
      <h2>Ingressos</h2>
      <p style="color:var(--muted)">Use a aba "Em Cartaz" ou o botão Comprar nos cards para iniciar a compra.</p>
    </section>

    <section id="conta" class="page">
      <h2>Minha Conta</h2>
      <div id="accountArea">
        <p style="color:var(--muted)">Você não está logado — compras serão salvas localmente.</p>
        <button class="btn buy" id="viewPurchases">Ver compras realizadas</button>
        <div id="purchasesList" style="margin-top:12px"></div>
      </div>
    </section>
  </main>

  <!-- modal compra -->
  <div class="modal" id="modal">
    <div class="modal-card">
      <div class="modal-head">
        <div>
          <h3 id="m-title">Comprar ingresso</h3>
          <div id="m-sub" style="color:var(--muted);font-size:13px">Filme • Cidade • Sessão</div>
        </div>
        <div>
          <button class="nav-btn" id="closeModal">Fechar</button>
        </div>
      </div>

      <div style="display:flex;gap:16px;margin-top:12px;flex-wrap:wrap">
        <div style="flex:1;min-width:300px">
          <h4>Selecione os assentos</h4>
          <div class="seats" id="seats"></div>
          <div style="display:flex;gap:10px;align-items:center;margin-top:10px">
            <div style="display:flex;gap:8px;align-items:center"><div style="width:14px;height:14px;background:#121212;border:1px solid rgba(255,255,255,0.04)"></div><small style="color:var(--muted)">Livre</small></div>
            <div style="display:flex;gap:8px;align-items:center"><div style="width:14px;height:14px;background:var(--accent)"></div><small style="color:var(--muted)">Selecionado</small></div>
            <div style="display:flex;gap:8px;align-items:center"><div style="width:14px;height:14px;background:#333"></div><small style="color:var(--muted)">Ocupado</small></div>
          </div>
        </div>

        <div style="width:320px;min-width:260px">
          <h4>Resumo da compra</h4>
          <div style="background:rgba(255,255,255,0.02);padding:12px;border-radius:8px">
            <p id="checkout-film" style="margin:6px 0;font-weight:700"></p>
            <p id="checkout-city" style="margin:6px 0;color:var(--muted)"></p>
            <p id="checkout-seats" style="margin:6px 0;color:var(--muted)"></p>
            <p id="checkout-total" style="margin:6px 0;font-weight:800"></p>
            <button class="btn buy" id="confirmBuy" style="width:100%;margin-top:8px">Confirmar compra</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <footer>
    © 2025 RedScreen Cinema • Desenvolvido em um arquivo único
  </footer>

  <script>
    // Filmes com pôster real (URLs públicas) e cidades
    const movies = [
      {id:'m1',title:'Zootopia 2',genre:'Drama',year:2023,poster:'13.PNG',cities:['Cuiabá','Rondonópolis']},
      {id:'m2',title:'O Lar Das Crianças Peculiares',genre:'Comédia',year:2023,poster:'16.PNG',cities:['Cuiabá','Várzea Grande','Sorriso']},
      {id:'m3',title:'bohemian rhapsody ',genre:'Ação',year:2023,poster:'19.PNG',cities:['Cuiabá','Sinop']},
      {id:'m4',title:'Avatar: O Caminho da Água',genre:'Aventura',year:2022,poster:'18.PNG',cities:['Cuiabá','Rondonópolis','Sinop']},
      {id:'m5',title:'Velozes & Furiosos 8',genre:'Ação',year:2021,poster:'17.PNG',cities:['Cuiabá','Várzea Grande']},
      {id:'m6',title:'Transformes',genre:'Ação',year:2022,poster:'20.PNG',cities:['Cuiabá','Sorriso']},
      {id:'m7',title:'O Mundo Secreto De Coraline',genre:'Animação',year:2019,poster:'11.PNG',cities:['Cuiabá','Várzea Grande','Rondonópolis']},
      {id:'m8',title:'Me Chame Pelo Seu Nome',genre:'Comédia',year:2014,poster:'15.PNG',cities:['Cuiabá']},
      {id:'m9',title:'Interestelar',genre:'Aventura',year:2014,poster:'10.PNG',cities:['Cuiabá','Sinop']},
      {id:'m10',title:'Pear',genre:'Drama',year:2017,poster:'14.PNG',cities:['Cuiabá']}
    ];

    // Slider items (subset) - banner show films
   // BANNER - imagens exclusivas
const sliderItems = [
  { title: 'Emoção na Tela', poster: 'banner1.png' },
  { title: 'Aventura Épica', poster: 'banner2.png' },
  { title: 'Comédia Imperdível', poster: 'banner3.png' }
];

    // render slider
    const slidesEl = document.getElementById('slides');
    const dotsEl = document.getElementById('dots');
    sliderItems.forEach((s,i)=>{
      const div = document.createElement('div');div.className='slide';div.style.backgroundImage = `linear-gradient(180deg,rgba(0,0,0,0.2),rgba(0,0,0,0.6)), url(${s.poster})`;
      div.innerHTML = `<h2>${s.title}</h2>`;slidesEl.appendChild(div);
      const d = document.createElement('div');d.className='dot';d.dataset.i=i;d.addEventListener('click',()=>goTo(i));dotsEl.appendChild(d);
    });
    let idx=0;const slideCount = sliderItems.length;function updateSlider(){slidesEl.style.transform=`translateX(-${idx*100}%)`;Array.from(dotsEl.children).forEach((d,i)=>d.classList.toggle('active',i===idx));}
    function nextSlide(){idx=(idx+1)%slideCount;updateSlider()}function goTo(i){idx=i;updateSlider();resetTimer()}let timer=null;function resetTimer(){if(timer)clearInterval(timer);timer=setInterval(nextSlide,5000)}updateSlider();resetTimer();

    // render featured and catalog
    function renderGrid(list,containerId){const cont=document.getElementById(containerId);cont.innerHTML='';list.forEach(m=>{const el=document.createElement('article');el.className='card';el.innerHTML=`<div class="poster" style="background-image:url(${m.poster})"></div><div class="meta"><h3 class="title">${m.title}</h3><p class="sub">${m.genre} • ${m.year}</p><div class="actions"><button class="btn info" data-id="${m.id}" data-action="info">Ver ficha</button><button class="btn buy" data-id="${m.id}" data-action="buy">Comprar</button></div></div>`;cont.appendChild(el);});}
    renderGrid([movies[0],movies[1],movies[2],movies[3]],'featured');renderGrid(movies,'catalog');

    // nav behavior (single-page)
    document.querySelectorAll('.nav-btn').forEach(b=>b.addEventListener('click',()=>{const t=b.dataset.target;document.querySelectorAll('section.page').forEach(s=>s.classList.remove('active'));document.getElementById(t).classList.add('active');window.scrollTo({top:0,behavior:'smooth'})}));

    // category filter
    document.querySelectorAll('.cat').forEach(c=>c.addEventListener('click',()=>{document.querySelectorAll('.cat').forEach(x=>x.classList.remove('active'));c.classList.add('active');const cat=c.dataset.cat;renderGrid(movies.filter(m=>m.genre===cat),'catalog')}));

    // search, city, sort
    document.getElementById('search').addEventListener('input',applyFilters);
    document.getElementById('city').addEventListener('change',applyFilters);
    document.getElementById('sort').addEventListener('change',applyFilters);
    function applyFilters(){const q=document.getElementById('search').value.trim().toLowerCase();const city=document.getElementById('city').value;const sort=document.getElementById('sort').value;let list=movies.filter(m=>{const matchQ = q==='' || (m.title + ' ' + m.genre).toLowerCase().includes(q);const matchCity = city==='all' || m.cities.includes(city);return matchQ && matchCity;});if(sort==='az') list.sort((a,b)=>a.title.localeCompare(b.title));if(sort==='new') list.sort((a,b)=>b.year-a.year);renderGrid(list,'catalog');renderGrid(list.slice(0,4),'featured');}

    // info & buy buttons
    document.addEventListener('click',e=>{const btn=e.target.closest('button[data-action]');if(!btn)return;const id=btn.dataset.id;const action=btn.dataset.action;const movie = movies.find(m=>m.id===id);if(action==='info'){alert(movie.title+'\n\nGênero: '+movie.genre+'\nAno: '+movie.year+'\nCidades: '+movie.cities.join(', '));}if(action==='buy'){const citySelect=document.getElementById('city');const city = citySelect.value==='all' ? (movie.cities[0]||'Cuiabá') : citySelect.value;openBuy(movie.id,city);}});

    // modal / seats logic
    const modal=document.getElementById('modal');const closeModal=document.getElementById('closeModal');const seatsEl=document.getElementById('seats');const checkoutFilm=document.getElementById('checkout-film');const checkoutCity=document.getElementById('checkout-city');const checkoutSeats=document.getElementById('checkout-seats');const checkoutTotal=document.getElementById('checkout-total');const confirmBuy=document.getElementById('confirmBuy');let currentSession={movieId:null,city:null,price:20,selected:[]};function openBuy(movieId,city){currentSession.movieId=movieId;currentSession.city=city;currentSession.selected=[];const movie=movies.find(m=>m.id===movieId);document.getElementById('m-title').textContent='Comprar ingresso - '+movie.title;document.getElementById('m-sub').textContent=movie.title+' • '+city+' • Sessão 19:30';renderSeats();updateCheckout();modal.classList.add('show');}
    closeModal.addEventListener('click',()=>modal.classList.remove('show'));
    function getTakenKey(){return `taken_${currentSession.movieId}_${currentSession.city}`}
    function getTakenSeats(){return JSON.parse(localStorage.getItem(getTakenKey())||'[]')}
    function renderSeats(){seatsEl.innerHTML='';const taken=getTakenSeats();for(let r=0;r<6;r++){for(let c=0;c<10;c++){const num=String.fromCharCode(65+r)+(c+1);const div=document.createElement('div');div.className='seat';div.dataset.seat=num;div.textContent=num;if(taken.includes(num))div.classList.add('taken');div.addEventListener('click',()=>toggleSeat(div));seatsEl.appendChild(div);}}}
    function toggleSeat(el){if(el.classList.contains('taken'))return;const seat=el.dataset.seat;if(el.classList.contains('selected')){el.classList.remove('selected');currentSession.selected=currentSession.selected.filter(s=>s!==seat);}else{el.classList.add('selected');currentSession.selected.push(seat);}updateCheckout();}
    function updateCheckout(){const movie=movies.find(m=>m.id===currentSession.movieId);checkoutFilm.textContent=movie?movie.title:'';checkoutCity.textContent=currentSession.city?('Cidade: '+currentSession.city):'';checkoutSeats.textContent=currentSession.selected.length?('Assentos: '+currentSession.selected.join(', ')):'Assentos: —';checkoutTotal.textContent='Total: R$ '+(currentSession.selected.length*currentSession.price).toFixed(2);}confirmBuy.addEventListener('click',()=>{if(currentSession.selected.length===0){alert('Selecione ao menos 1 assento.');return}const key=getTakenKey();const taken=getTakenSeats();const newTaken=Array.from(new Set(taken.concat(currentSession.selected)));localStorage.setItem(key,JSON.stringify(newTaken));const purchases=JSON.parse(localStorage.getItem('purchases')||'[]');purchases.unshift({movieId:currentSession.movieId,city:currentSession.city,seats:currentSession.selected,price:currentSession.price,total:currentSession.selected.length*currentSession.price,date:new Date().toISOString()});localStorage.setItem('purchases',JSON.stringify(purchases));alert('Compra confirmada!\nAssentos: '+currentSession.selected.join(', ')+'\nTotal: R$ '+(currentSession.selected.length*currentSession.price).toFixed(2));modal.classList.remove('show');});

    // purchases view
    document.getElementById('viewPurchases').addEventListener('click',()=>{const list=JSON.parse(localStorage.getItem('purchases')||'[]');const out=document.getElementById('purchasesList');if(list.length===0){out.innerHTML='<p style="color:var(--muted)">Nenhuma compra encontrada.</p>';return}out.innerHTML='';list.forEach(p=>{const m=movies.find(x=>x.id===p.movieId);const div=document.createElement('div');div.style.padding='8px';div.style.borderBottom='1px solid rgba(255,255,255,0.03)';div.innerHTML=`<strong>${m.title}</strong><div style="color:var(--muted)">Cidade: ${p.city} • Assentos: ${p.seats.join(', ')} • Total: R$ ${p.total.toFixed(2)}</div>`;out.appendChild(div)});document.getElementById('conta').classList.add('active');document.querySelectorAll('section.page').forEach(s=>s.classList.remove('active'));document.getElementById('conta').classList.add('active');window.scrollTo({top:0,behavior:'smooth'});} );

    // news mock
    const news = [{title:'Festival de Cinema Regional anuncia programação',date:'2025-11-10'},{title:'Promoção: Meia entrada às terças no RedScreen',date:'2025-10-01'}];
    const newsEl=document.getElementById('news');news.forEach(n=>{const d=document.createElement('div');d.style.padding='10px';d.style.borderBottom='1px solid rgba(255,255,255,0.03)';d.innerHTML=`<strong>${n.title}</strong><div style="color:var(--muted)">${n.date}</div>`;newsEl.appendChild(d)});

    // showtimes mock
    const showtimesEl=document.getElementById('showtimes');movies.forEach(m=>{const d=document.createElement('div');d.style.padding='10px';d.style.borderBottom='1px solid rgba(255,255,255,0.03)';d.innerHTML=`<strong>${m.title}</strong><div style="color:var(--muted)">Cidades: ${m.cities.join(', ')} • Sessões: 14:00, 16:30, 19:30</div>`;showtimesEl.appendChild(d)});

    // initial basic render done
  </script>
</body>
</html>




