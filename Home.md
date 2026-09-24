<!DOCTYPE html>
<html lang="es">
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<meta name="description" content="Catálogo de productos con pedido directo por WhatsApp.">
	<title>Catálogo | Productos de la A a la Z</title>
	<style>
		:root {
			--ink: #17221d;
			--muted: #6c756f;
			--paper: #f7f5fa;
			--panel: #ffffff;
			--line: #e7dbe7;
			--pink: #E639B8;
			--cyan: #00D2FF;
			--green: #008fae;
			--shadow: 0 18px 50px rgba(22, 43, 31, 0.09);
		}

		* { box-sizing: border-box; }
		html { scroll-behavior: smooth; }
		body {
			margin: 0;
			color: var(--ink);
			background: var(--paper);
			font-family: "Trebuchet MS", "Segoe UI", sans-serif;
		}
		button, input, select { font: inherit; }
		button { cursor: pointer; }
		a { color: inherit; }

		.topbar {
			padding: 18px clamp(20px, 5vw, 72px);
			display: flex;
			justify-content: space-between;
			align-items: center;
			gap: 20px;
			background: var(--ink);
			color: #f7f8ef;
		}
		.brand { display: flex; align-items: center; gap: 12px; font-weight: 800; letter-spacing: .02em; }
		.brand-mark {
			width: 34px; height: 34px; display: grid; place-items: center;
			border-radius: 50%; background: var(--pink); color: white; font-size: 18px;
		}
		.topbar small { color: #c5cec6; }
		.view-switcher { display: flex; gap: 6px; }
		.view-btn { border: 1px solid rgba(255,255,255,.3); background: transparent; color: white; padding: 9px 13px; font-size: 12px; font-weight: 800; }
		.view-btn.active, .view-btn:hover { border-color: var(--cyan); background: var(--cyan); color: var(--ink); }

		.hero {
			padding: clamp(52px, 8vw, 105px) clamp(20px, 8vw, 120px) 72px;
			background:
				radial-gradient(circle at 83% 22%, rgba(0,210,255,.55) 0 9%, transparent 9.4%),
				radial-gradient(circle at 91% 60%, rgba(230,57,184,.55) 0 3%, transparent 3.4%),
				linear-gradient(125deg, #fbf7fb 0%, #f4dff1 58%, #d5f5fb 100%);
			position: relative;
			overflow: hidden;
		}
		.hero::after {
			content: "A  B  C  D  E  F  G  H  I  J  K  L  M  N  O  P  Q  R  S  T  U  V  W  X  Y  Z";
			position: absolute; right: 4%; bottom: 12px; color: rgba(23,34,29,.1);
			font-size: clamp(18px, 3vw, 38px); font-weight: 900; letter-spacing: .12em;
			transform: rotate(-5deg); white-space: nowrap;
		}
		.hero-inner { max-width: 1120px; margin: auto; position: relative; z-index: 1; }
		.eyebrow { margin: 0 0 16px; color: var(--green); font-weight: 800; text-transform: uppercase; letter-spacing: .16em; font-size: 12px; }
		h1 { max-width: 760px; margin: 0; font-family: Georgia, serif; font-size: clamp(46px, 8vw, 92px); line-height: .92; font-weight: 500; letter-spacing: -.05em; }
		.hero p { max-width: 560px; margin: 25px 0 0; color: #465249; font-size: 18px; line-height: 1.6; }
		.hero-note { display: inline-flex; align-items: center; gap: 8px; margin-top: 28px; padding: 10px 14px; background: rgba(255,255,255,.62); border: 1px solid rgba(23,34,29,.1); font-size: 13px; font-weight: 700; }

		.layout { max-width: 1260px; margin: 0 auto; padding: 38px 20px 70px; display: grid; grid-template-columns: minmax(0, 1fr) 330px; gap: 28px; align-items: start; }
		.toolbar { display: flex; justify-content: space-between; align-items: center; gap: 18px; margin-bottom: 22px; flex-wrap: wrap; }
		.toolbar h2, .manage h2 { margin: 0; font-family: Georgia, serif; font-size: 30px; font-weight: 500; }
		.toolbar p { margin: 6px 0 0; color: var(--muted); font-size: 13px; }
		.search { width: min(100%, 260px); position: relative; }
		.search input { width: 100%; border: 1px solid var(--line); border-radius: 999px; padding: 12px 16px; background: var(--panel); outline: none; }
		.search input:focus { border-color: var(--lime-dark); box-shadow: 0 0 0 3px rgba(216,239,101,.3); }
		.letters { display: flex; gap: 6px; flex-wrap: wrap; margin-bottom: 28px; }
		.letter { border: 1px solid var(--line); background: var(--panel); color: var(--muted); min-width: 31px; height: 31px; border-radius: 9px; font-weight: 800; font-size: 12px; }
		.letter:hover, .letter.active { background: var(--pink); color: white; border-color: var(--pink); }

		.products { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 16px; }
		.product { background: var(--panel); border: 1px solid var(--line); min-height: 300px; display: flex; flex-direction: column; transition: transform .2s, box-shadow .2s; }
		.product:hover { transform: translateY(-3px); box-shadow: var(--shadow); }
		.product.sold { opacity: .6; }
		.product-art { height: 126px; padding: 14px; display: flex; justify-content: space-between; align-items: flex-start; background: var(--art, #e5f1c6); }
		.product-art strong { font-family: Georgia, serif; font-size: 58px; line-height: 1; color: rgba(23,34,29,.18); }
		.tag { padding: 5px 8px; background: rgba(255,255,255,.74); font-size: 10px; font-weight: 800; text-transform: uppercase; letter-spacing: .08em; }
		.product-body { padding: 16px; display: flex; flex: 1; flex-direction: column; }
		.product-body h3 { margin: 0 0 7px; font-size: 17px; }
		.product-body p { margin: 0; color: var(--muted); font-size: 12px; line-height: 1.4; }
		.product-meta { display: flex; justify-content: space-between; align-items: end; margin-top: auto; padding-top: 18px; }
		.price { font-family: Georgia, serif; font-size: 22px; }
		.stock { color: var(--green); font-size: 11px; font-weight: 800; }
		.stock.low { color: var(--coral); }
		.product-actions { display: flex; gap: 7px; margin-top: 14px; }
		.qty { display: flex; align-items: center; border: 1px solid var(--line); background: #fafbf6; }
		.qty button { border: 0; background: transparent; width: 28px; height: 32px; font-weight: 800; }
		.qty input { width: 27px; border: 0; background: transparent; text-align: center; font-weight: 800; outline: none; }
		.add-btn, .primary { flex: 1; border: 0; background: var(--pink); color: white; font-weight: 800; padding: 9px 12px; }
		.add-btn:hover, .primary:hover { background: var(--cyan); color: var(--ink); }
		.sold-label { flex: 1; display: grid; place-items: center; background: #eceee9; color: #68716b; font-size: 12px; font-weight: 800; }

		.order-panel { position: sticky; top: 18px; background: var(--ink); color: #f7f8ef; padding: 24px; box-shadow: var(--shadow); }
		.order-panel h2 { margin: 0; font-family: Georgia, serif; font-weight: 500; font-size: 28px; }
		.order-panel > p { color: #bbc6bc; font-size: 13px; line-height: 1.5; }
		.order-list { min-height: 100px; margin: 20px 0; border-top: 1px solid rgba(255,255,255,.15); border-bottom: 1px solid rgba(255,255,255,.15); padding: 8px 0; }
		.empty { color: #aebbb0; font-size: 13px; padding: 18px 0; }
		.order-item { display: flex; justify-content: space-between; gap: 12px; padding: 11px 0; font-size: 13px; }
		.order-item strong { display: block; margin-bottom: 3px; }
		.order-item small { color: #aebbb0; }
		.remove { border: 0; background: transparent; color: #f5a38f; font-size: 17px; }
		.order-total { display: flex; justify-content: space-between; margin-bottom: 16px; font-weight: 800; }
		.primary { display: block; width: 100%; padding: 14px; background: var(--cyan); color: var(--ink); text-align: center; text-decoration: none; }
		.primary:hover { background: white; }
		.whatsapp-number { margin-top: 13px; width: 100%; border: 1px solid rgba(255,255,255,.2); background: transparent; color: white; padding: 10px; outline: none; }
		.whatsapp-number::placeholder { color: #aebbb0; }

		.manage { max-width: 1260px; margin: 0 auto; padding: 0 20px 80px; }
		.manage-head { display: flex; justify-content: space-between; align-items: end; gap: 16px; padding-bottom: 16px; border-bottom: 1px solid var(--line); }
		.manage-head p { max-width: 470px; margin: 0; color: var(--muted); font-size: 13px; line-height: 1.5; }
		.form { display: grid; grid-template-columns: 1.6fr 1fr .8fr .8fr auto; gap: 10px; padding-top: 18px; }
		.form input, .form select { width: 100%; border: 1px solid var(--line); background: white; padding: 11px 12px; outline: none; }
		.form button { border: 0; background: var(--pink); color: white; padding: 0 18px; font-weight: 800; }
		.form button:hover { background: var(--cyan); color: var(--ink); }
		.admin-view { max-width: 1260px; margin: 0 auto; padding: 42px 20px 80px; }
		.admin-head { display: flex; justify-content: space-between; align-items: end; gap: 16px; margin-bottom: 24px; }
		.admin-head h2 { margin: 0; font-family: Georgia, serif; font-size: 38px; font-weight: 500; }
		.admin-head p { max-width: 440px; margin: 0; color: var(--muted); font-size: 13px; line-height: 1.5; }
		.admin-table { width: 100%; border-collapse: collapse; background: white; border: 1px solid var(--line); }
		.admin-table th, .admin-table td { padding: 14px 16px; border-bottom: 1px solid var(--line); text-align: left; font-size: 13px; }
		.admin-table th { background: #f8eafa; color: var(--muted); font-size: 11px; letter-spacing: .08em; text-transform: uppercase; }
		.admin-table tr:last-child td { border-bottom: 0; }
		.admin-table input { width: 80px; padding: 8px; border: 1px solid var(--line); }
		.admin-table th:last-child, .admin-table td:last-child { min-width: 270px; white-space: nowrap; }
		.admin-actions { display: flex; align-items: center; gap: 6px; flex-wrap: nowrap; }
		.admin-action { border: 0; padding: 8px 10px; font-size: 11px; font-weight: 800; }
		.admin-action.save { background: var(--cyan); color: var(--ink); }
		.admin-action.delete { background: #ffe1f4; color: #a71978; }
		.status-sold { color: var(--pink); font-weight: 800; }
		.status-stock { color: var(--green); font-weight: 800; }
		.hidden { display: none !important; }
		.login-backdrop { position: fixed; inset: 0; z-index: 20; display: grid; place-items: center; padding: 20px; background: rgba(23,34,29,.74); }
		.login-card { width: min(100%, 390px); padding: 30px; background: white; box-shadow: 0 24px 80px rgba(0,0,0,.25); }
		.login-card h2 { margin: 0 0 8px; font-family: Georgia, serif; font-size: 30px; font-weight: 500; }
		.login-card p { margin: 0 0 20px; color: var(--muted); font-size: 13px; line-height: 1.5; }
		.login-card input { width: 100%; margin-bottom: 10px; padding: 13px; border: 1px solid var(--line); }
		.login-card button { width: 100%; border: 0; padding: 13px; background: var(--pink); color: white; font-weight: 800; }
		.login-card button:hover { background: var(--cyan); color: var(--ink); }
		.login-error { min-height: 18px; margin: 0 0 10px !important; color: #c1267f !important; font-weight: 800; }
		.image-input { max-width: 190px; padding: 8px !important; }
		.product-photo { width: 100%; height: 100%; object-fit: cover; }
		.product-art.has-photo { padding: 0; position: relative; }
		.product-art.has-photo .tag { position: absolute; top: 14px; left: 14px; z-index: 1; }
		.logout-btn { border: 1px solid var(--pink); background: transparent; color: var(--pink); padding: 8px 12px; font-size: 12px; font-weight: 800; }
		.empty-products { grid-column: 1 / -1; padding: 40px; text-align: center; color: var(--muted); background: white; border: 1px dashed var(--line); }
		footer { padding: 25px 20px; background: #e8ece3; color: var(--muted); text-align: center; font-size: 12px; }

		@media (max-width: 820px) {
			.layout { grid-template-columns: 1fr; }
			.order-panel { position: static; order: -1; }
			.form { grid-template-columns: 1fr 1fr; }
			.form input:first-child { grid-column: 1 / -1; }
			.form button { min-height: 44px; }
		}
		@media (max-width: 520px) {
			.topbar { align-items: flex-start; flex-direction: column; gap: 5px; }
			.hero { padding-top: 54px; }
			.hero::after { display: none; }
			.toolbar { align-items: stretch; flex-direction: column; }
			.search { width: 100%; }
			.form { grid-template-columns: 1fr; }
			.form input:first-child { grid-column: auto; }
		}
	</style>
</head>
<body>
	<header class="topbar">
			<div class="brand"><span class="brand-mark">A</span><span>CATÁLOGO ABIERTO</span></div>
			<div class="view-switcher" aria-label="Seleccionar interfaz"><button class="view-btn active" data-view="client">Interfaz cliente</button><button class="view-btn" data-open-login>Interfaz administrador</button></div>
	</header>

	<section class="hero">
		<div class="hero-inner">
			<p class="eyebrow">Tu vitrina digital</p>
			<h1>Encuentra lo que buscas. Pídelo en un toque.</h1>
			<p>Explora el catálogo, indica cuántas unidades necesitas y envía tu pedido directamente por WhatsApp.</p>
			<div class="hero-note">● Stock actualizado manualmente</div>
		</div>
	</section>

	<main>
		<div id="client-view">
		<div class="layout">
			<section aria-labelledby="catalog-title">
				<div class="toolbar">
					<div><h2 id="catalog-title">Todos los productos</h2><p id="result-count">Cargando productos...</p></div>
					<label class="search"><input id="search" type="search" placeholder="Buscar producto..." aria-label="Buscar producto"></label>
				</div>
				<nav class="letters" id="letters" aria-label="Filtrar por letra"></nav>
				<div class="products" id="products"></div>
			</section>

			<aside class="order-panel" aria-labelledby="order-title">
				<h2 id="order-title">Tu pedido</h2>
				<p>Agrega productos y ajusta la cantidad antes de enviarlo.</p>
				<div class="order-list" id="order-list"><div class="empty">Todavía no has agregado productos.</div></div>
				<div class="order-total"><span>Total de unidades</span><span id="total-items">0</span></div>
				<input class="whatsapp-number" id="whatsapp-number" type="tel" value="+51 953 253 636" readonly aria-label="Número de WhatsApp del negocio">
				<a class="primary" id="order-link" href="#">Realizar pedido por WhatsApp</a>
			</aside>
		</div>

		</div>
		</div>
		<section class="admin-view hidden" id="admin-view" aria-labelledby="admin-title">
			<div class="admin-head"><div><p class="eyebrow">Panel privado</p><h2 id="admin-title">Administrar catálogo</h2></div><div><p>Agrega productos, actualiza sus existencias, marca los agotados y elimina los que ya no quieras mostrar.</p><button class="logout-btn" data-logout>Cerrar sesión</button></div></div>
			<form class="form" id="add-form">
				<input id="new-name" required placeholder="Nombre del producto">
				<input id="new-category" required placeholder="Categoría">
				<input id="new-price" required type="number" min="0" step="0.01" placeholder="Precio (S/)">
				<input id="new-stock" required type="number" min="0" step="1" placeholder="Cantidad">
				<input id="new-image" class="image-input" type="file" accept="image/png,image/jpeg,image/webp" aria-label="Imagen del producto">
				<button type="submit">Agregar producto</button>
			</form>
			<div style="overflow-x:auto; margin-top:28px"><table class="admin-table"><thead><tr><th>Producto</th><th>Categoría</th><th>Precio</th><th>Existencia</th><th>Imagen</th><th>Estado</th><th>Acciones</th></tr></thead><tbody id="admin-products"></tbody></table></div>
		</section>
	</main>
	<footer>Catálogo listo para compartir · Los pedidos se confirman por WhatsApp</footer>
	<div class="login-backdrop hidden" id="login-modal" role="dialog" aria-modal="true" aria-labelledby="login-title">
		<form class="login-card" id="login-form"><h2 id="login-title">Acceso administrador</h2><p>Esta zona permite modificar el catálogo. Introduce tu contraseña para continuar.</p><p class="login-error" id="login-error"></p><input id="admin-password" type="password" required placeholder="Contraseña" autocomplete="current-password"><button type="submit">Entrar al panel</button></form>
	</div>

	<script>
		const initialProducts = [
			{ id: 'arroz-integral', name: 'Arroz integral', category: 'Despensa', price: 38, stock: 12, art: '#dceba8' },
			{ id: 'cafe-molido', name: 'Café molido', category: 'Bebidas', price: 95, stock: 8, art: '#ead9c1' },
			{ id: 'detergente-limon', name: 'Detergente limón', category: 'Hogar', price: 62, stock: 5, art: '#f8dda2' },
			{ id: 'granola-natural', name: 'Granola natural', category: 'Despensa', price: 74, stock: 0, art: '#f4c9ac' },
			{ id: 'miel-organica', name: 'Miel orgánica', category: 'Despensa', price: 120, stock: 6, art: '#f2e28e' },
			{ id: 'shampoo-solido', name: 'Shampoo sólido', category: 'Cuidado personal', price: 88, stock: 10, art: '#cce5d2' },
			{ id: 'te-verde', name: 'Té verde', category: 'Bebidas', price: 54, stock: 3, art: '#c8e1bd' },
			{ id: 'velas-aromaticas', name: 'Velas aromáticas', category: 'Hogar', price: 110, stock: 4, art: '#e8c7d5' }
		];
		let products = JSON.parse(localStorage.getItem('catalog-products') || 'null') || [...initialProducts];
		let order = {};
		let activeLetter = 'TODAS';
		const ADMIN_PASSWORD = 'Admin123!';
		const WHATSAPP_NUMBER = '51953253636';

		const money = value => new Intl.NumberFormat('es-PE', { style: 'currency', currency: 'PEN' }).format(value);
		const getProduct = id => products.find(product => product.id === id);
		const letters = ['TODAS', ...'ABCDEFGHIJKLMNOPQRSTUVWXYZ'.split('')];

		function renderLetters() {
			document.getElementById('letters').innerHTML = letters.map(letter =>
				`<button class="letter ${activeLetter === letter ? 'active' : ''}" data-letter="${letter}">${letter === 'TODAS' ? 'Todas' : letter}</button>`
			).join('');
		}

		function visibleProducts() {
			const search = document.getElementById('search').value.trim().toLowerCase();
			return products.filter(product => {
				const byLetter = activeLetter === 'TODAS' || product.name[0].toUpperCase() === activeLetter;
				const bySearch = !search || `${product.name} ${product.category}`.toLowerCase().includes(search);
				return byLetter && bySearch;
			});
		}

		function renderProducts() {
			const visible = visibleProducts();
			document.getElementById('result-count').textContent = `${visible.length} producto${visible.length === 1 ? '' : 's'} disponible${visible.length === 1 ? '' : 's'}`;
			document.getElementById('products').innerHTML = visible.length ? visible.map(product => {
				const sold = product.stock <= 0;
				return `<article class="product ${sold ? 'sold' : ''}" id="producto-${product.id}">
					<div class="product-art ${product.image ? 'has-photo' : ''}" style="--art:${product.art || '#dceba8'}"><span class="tag">${product.category}</span>${product.image ? `<img class="product-photo" src="${product.image}" alt="${product.name}">` : `<strong>${product.name[0]}</strong>`}</div>
					<div class="product-body"><h3>${product.name}</h3><p>Enlace directo: #producto-${product.id}</p>
						<div class="product-meta"><span class="price">${money(product.price)}</span><span class="stock ${product.stock < 4 && !sold ? 'low' : ''}">${sold ? 'VENDIDO' : `${product.stock} disponibles`}</span></div>
						<div class="product-actions">${sold ? '<span class="sold-label">Agotado</span>' : `<div class="qty"><button data-action="decrease" data-id="${product.id}" aria-label="Disminuir cantidad">−</button><input data-qty="${product.id}" type="number" min="1" max="${product.stock}" value="${Math.min(order[product.id] || 1, product.stock)}" aria-label="Cantidad de ${product.name}"><button data-action="increase" data-id="${product.id}" aria-label="Aumentar cantidad">+</button></div><button class="add-btn" data-action="add" data-id="${product.id}">Agregar</button>`}</div>
					</div></article>`;
			}).join('') : '<div class="empty-products">No encontramos productos con ese filtro.</div>';
		}

		function renderAdmin() {
			document.getElementById('admin-products').innerHTML = products.map(product => `<tr>
				<td><strong>${product.name}</strong></td><td>${product.category}</td><td>${money(product.price)}</td>
				<td><input data-stock="${product.id}" type="number" min="0" value="${product.stock}" aria-label="Existencia de ${product.name}"></td>
				<td>${product.image ? `<img src="${product.image}" alt="${product.name}" width="48" height="48" style="object-fit:cover">` : 'Sin imagen'}</td>
				<td class="${product.stock > 0 ? 'status-stock' : 'status-sold'}">${product.stock > 0 ? `${product.stock} disponibles` : 'VENDIDO'}</td>
				<td><div class="admin-actions"><button class="admin-action save" data-update="${product.id}">Guardar</button><button class="admin-action save" data-sold="${product.id}">${product.stock > 0 ? 'Vendido' : 'Reactivar'}</button><button class="admin-action delete" data-delete="${product.id}">Eliminar</button></div></td>
			</tr>`).join('');
		}

		function renderOrder() {
			const entries = Object.entries(order).filter(([id, quantity]) => quantity > 0 && getProduct(id));
			const total = entries.reduce((sum, [id, quantity]) => sum + quantity, 0);
			document.getElementById('total-items').textContent = total;
			document.getElementById('order-list').innerHTML = entries.length ? entries.map(([id, quantity]) => {
				const product = getProduct(id);
				return `<div class="order-item"><div><strong>${product.name}</strong><small>${quantity} x ${money(product.price)}</small></div><div><strong>${money(product.price * quantity)}</strong><button class="remove" data-remove="${id}" aria-label="Quitar ${product.name}">×</button></div></div>`;
			}).join('') : '<div class="empty">Todavía no has agregado productos.</div>';
			const number = WHATSAPP_NUMBER;
			const message = entries.length ? `Hola, quiero realizar este pedido:%0A%0A${entries.map(([id, quantity]) => { const product = getProduct(id); return `- ${product.name} x${quantity} (${money(product.price * quantity)})%0A  ${location.href.split('#')[0]}#producto-${product.id}`; }).join('%0A')}%0A%0ATotal de unidades: ${total}` : '';
			document.getElementById('order-link').href = message ? `https://wa.me/${WHATSAPP_NUMBER}?text=${message}` : '#order-title';
		}

		function refresh() { localStorage.setItem('catalog-products', JSON.stringify(products)); renderLetters(); renderProducts(); renderOrder(); renderAdmin(); }

		document.addEventListener('click', event => {
			const openLogin = event.target.closest('[data-open-login]');
			if (openLogin) { document.getElementById('login-modal').classList.remove('hidden'); document.getElementById('admin-password').focus(); return; }
			const viewButton = event.target.closest('[data-view]');
			if (viewButton) {
				const isAdmin = viewButton.dataset.view === 'admin';
				document.getElementById('client-view').classList.toggle('hidden', isAdmin);
				document.getElementById('admin-view').classList.toggle('hidden', !isAdmin);
				document.querySelectorAll('[data-view]').forEach(button => button.classList.toggle('active', button === viewButton));
				return;
			}
			if (event.target.closest('[data-logout]')) { sessionStorage.removeItem('catalog-admin'); document.getElementById('admin-view').classList.add('hidden'); document.getElementById('client-view').classList.remove('hidden'); document.querySelector('[data-view="client"]').classList.add('active'); return; }
			const letterButton = event.target.closest('[data-letter]');
			if (letterButton) { activeLetter = letterButton.dataset.letter; refresh(); return; }
			const actionButton = event.target.closest('[data-action]');
			if (actionButton) {
				const product = getProduct(actionButton.dataset.id);
				const current = Number(document.querySelector(`[data-qty="${product.id}"]`)?.value || order[product.id] || 1);
				if (actionButton.dataset.action === 'add') order[product.id] = Math.min(current, product.stock);
				if (actionButton.dataset.action === 'increase') document.querySelector(`[data-qty="${product.id}"]`).value = Math.min(current + 1, product.stock);
				if (actionButton.dataset.action === 'decrease') document.querySelector(`[data-qty="${product.id}"]`).value = Math.max(current - 1, 1);
				renderProducts(); renderOrder();
			}
			const updateButton = event.target.closest('[data-update]');
			if (updateButton) {
				const product = getProduct(updateButton.dataset.update);
				const stockInput = document.querySelector(`[data-stock="${product.id}"]`);
				product.stock = Math.max(0, Number(stockInput.value) || 0);
				if (!product.stock) delete order[product.id];
				refresh();
			}
			const soldButton = event.target.closest('[data-sold]');
			if (soldButton) {
				const product = getProduct(soldButton.dataset.sold);
				product.stock = product.stock > 0 ? 0 : Math.max(1, Number(document.querySelector(`[data-stock="${product.id}"]`).value) || 1);
				if (!product.stock) delete order[product.id];
				refresh();
			}
			const deleteButton = event.target.closest('[data-delete]');
			if (deleteButton) {
				const product = getProduct(deleteButton.dataset.delete);
				if (product && confirm(`¿Eliminar "${product.name}" del catálogo?`)) {
					products = products.filter(item => item.id !== product.id);
					delete order[product.id];
					refresh();
				}
			}
			const removeButton = event.target.closest('[data-remove]');
			if (removeButton) { delete order[removeButton.dataset.remove]; renderProducts(); renderOrder(); }
		});
		document.getElementById('search').addEventListener('input', renderProducts);
		document.getElementById('whatsapp-number').addEventListener('input', renderOrder);
		document.getElementById('products').addEventListener('change', event => {
			if (!event.target.dataset.qty) return;
			const product = getProduct(event.target.dataset.qty);
			const value = Math.max(1, Math.min(Number(event.target.value) || 1, product.stock));
			event.target.value = value;
			if (order[product.id]) order[product.id] = value;
		});
		document.getElementById('add-form').addEventListener('submit', event => {
			event.preventDefault();
			const name = document.getElementById('new-name').value.trim();
			const imageFile = document.getElementById('new-image').files[0];
			const addProduct = image => { products.push({ id: `${name.toLowerCase().replace(/[^a-z0-9]+/g, '-')}-${Date.now()}`, name, category: document.getElementById('new-category').value.trim(), price: Number(document.getElementById('new-price').value), stock: Number(document.getElementById('new-stock').value), image, art: '#d9e7d0' }); event.target.reset(); activeLetter = 'TODAS'; refresh(); };
			if (imageFile) { const reader = new FileReader(); reader.onload = () => addProduct(reader.result); reader.readAsDataURL(imageFile); } else addProduct('');
		});
		document.getElementById('login-form').addEventListener('submit', event => { event.preventDefault(); const password = document.getElementById('admin-password').value; if (password !== ADMIN_PASSWORD) { document.getElementById('login-error').textContent = 'Contraseña incorrecta.'; return; } sessionStorage.setItem('catalog-admin', 'true'); document.getElementById('login-modal').classList.add('hidden'); document.getElementById('client-view').classList.add('hidden'); document.getElementById('admin-view').classList.remove('hidden'); document.querySelectorAll('[data-view]').forEach(button => button.classList.remove('active')); document.getElementById('admin-password').value = ''; });
		refresh();
	</script>
</body>
</html>

