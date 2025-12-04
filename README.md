<!--
Pro-like Shopify single-file template (HTML + Liquid + CSS + JS)
Drop this content into a Shopify section or a custom page template.
This is a single-file starting point — for full theme integration you'll split into sections/snippets and add schema settings.

Features included:
- Responsive header with nav & search
- Hero banner
- Collection product grid (uses collection handle)
- Feature / benefits strip
- Newsletter sign-up form
- Footer with link lists
- Lightweight CSS (no external frameworks)

Usage: create a new page template or section, paste this in and replace collection handle names and assets as needed.
-->

<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>{{ shop.name }} — {{ page_title | default: shop.name }}</title>
  <meta name="description" content="{{ shop.meta_description }}" />

  <style>
    :root{
      --accent:#0f172a; /* deep navy */
      --muted:#64748b;
      --accent-2:#0ea5a4; /* teal */
      --bg:#fff;
      --card:#f8fafc;
      --radius:14px;
      --transition: all 220ms cubic-bezier(.2,.9,.2,1);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
    }
    *{box-sizing:border-box}
    body{margin:0;background:var(--bg);color:var(--accent);-webkit-font-smoothing:antialiased}
    a{text-decoration:none;color:inherit}

    /* Header */
    .topbar{display:flex;align-items:center;justify-content:space-between;padding:18px 28px;border-bottom:1px solid #eef2f7;background:linear-gradient(180deg, rgba(255,255,255,0.6), rgba(255,255,255,0.9));backdrop-filter:blur(4px)}
    .brand{display:flex;align-items:center;gap:14px}
    .brand .logo{height:44px;width:44px;border-radius:10px;background:linear-gradient(135deg,var(--accent),var(--accent-2));display:flex;align-items:center;justify-content:center;color:white;font-weight:700}
    .nav{display:flex;gap:18px;align-items:center}
    .nav a{padding:8px 12px;border-radius:10px;color:var(--muted);font-weight:600}
    .nav a:hover{color:var(--accent)}
    .actions{display:flex;gap:10px;align-items:center}
    .search{padding:8px 12px;border-radius:999px;border:1px solid #e6eef6;background:white}
    .btn{display:inline-block;padding:10px 14px;border-radius:12px;background:var(--accent);color:#fff;font-weight:700}

    /* Hero */
    .hero{display:grid;grid-template-columns:1fr 460px;gap:32px;align-items:center;padding:64px 6%;max-width:1200px;margin:28px auto}
    .hero h1{font-size:42px;line-height:1.02;margin:0 0 12px}
    .hero p{color:var(--muted);margin:0 0 18px}
    .hero .cta{display:flex;gap:12px}
    .hero-visual{border-radius:18px;overflow:hidden;background:linear-gradient(180deg,#f8fafc,#fff);padding:18px;box-shadow:0 12px 40px rgba(12,20,30,0.06)}

    /* Product Grid */
    .container{max-width:1200px;margin:36px auto;padding:0 6%}
    .grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
    .card{background:var(--card);padding:14px;border-radius:14px;transition:var(--transition);border:1px solid rgba(15,23,42,0.04)}
    .card:hover{transform:translateY(-6px);box-shadow:0 18px 40px rgba(12,20,30,0.06)}
    .card img{width:100%;height:260px;object-fit:cover;border-radius:10px}
    .price{font-weight:800;margin-top:8px}
    .muted{color:var(--muted);font-weight:600}

    /* Features */
    .features{display:flex;gap:18px;justify-content:space-between;padding:28px;background:linear-gradient(90deg,#fbfdff,#fff);border-radius:12px;margin:26px 0}
    .feature{flex:1;padding:12px}

    /* Newsletter */
    .newsletter{display:flex;gap:18px;align-items:center;padding:24px;border-radius:12px;background:linear-gradient(180deg,#0ea5a41a,#fff);border:1px solid #e6f7f6}
    .newsletter form{display:flex;gap:10px;flex:1}
    .input{padding:12px;border-radius:10px;border:1px solid #e7eef5}

    /* Footer */
    footer{padding:36px 6%;margin-top:36px;border-top:1px solid #eef2f7}
    .footer-grid{display:flex;gap:32px;justify-content:space-between;max-width:1200px;margin:0 auto}
    .col{min-width:160px}

    /* Responsive */
    @media (max-width:1000px){
      .hero{grid-template-columns:1fr;padding:36px 6%}
      .grid{grid-template-columns:repeat(2,1fr)}
      .hero-visual{order: -1}
    }
    @media (max-width:640px){
      .nav{display:none}
      .topbar{padding:12px}
      .grid{grid-template-columns:1fr}
      .hero h1{font-size:28px}
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header class="topbar" role="banner">
    <div class="brand">
      <a href="/" aria-label="Home" class="logo">{{ shop.name | slice:0,1 }}</a>
      <div>
        <div style="font-weight:800">{{ shop.name }}</div>
        <div style="font-size:12px;color:var(--muted)">{{ shop.email | default: shop.domain }}</div>
      </div>
    </div>

    <nav class="nav" role="navigation" aria-label="Main">
      {% for link in linklists.main-menu.links limit:5 %}
        <a href="{{ link.url }}">{{ link.title }}</a>
      {% endfor %}
    </nav>

    <div class="actions">
      <form action="/search" method="get">
        <input class="search" name="q" type="search" placeholder="Search products..." aria-label="Search">
      </form>
      <a class="btn" href="/cart">Cart</a>
    </div>
  </header>

  <!-- Hero -->
  <section class="hero" role="region" aria-label="Featured">
    <div>
      <h1>Premium products, crafted for modern living.</h1>
      <p>Curated collection of electronics, apparel and accessories — built with quality and style in mind. Free shipping over ₹1999.</p>
      <div class="cta">
        <a class="btn" href="/collections/all">Shop collection</a>
        <a style="padding:10px 14px;border-radius:12px;border:1px solid #e6eef6;font-weight:700" href="/collections/new">New arrivals</a>
      </div>

      <div style="margin-top:20px">
        <div class="features" style="margin-top:22px">
          <div class="feature"><strong>Free Shipping</strong><div class="muted">On orders ₹1999+</div></div>
          <div class="feature"><strong>30-day returns</strong><div class="muted">Easy & hassle-free</div></div>
          <div class="feature"><strong>Secure payment</strong><div class="muted">Trusted gateways</div></div>
        </div>
      </div>
    </div>

    <div class="hero-visual">
      {% comment %} Show a featured product or image - replace handle as needed {% endcomment %}
      {% assign featured = collections['frontpage'] | default: collections['all'] %}
      {% if featured and featured.products.size > 0 %}
        {% assign p = featured.products.first %}
        <a href="{{ p.url }}">
          <img src="{{ p.featured_image | img_url: '1000x' }}" alt="{{ p.title }}">
        </a>
        <div style="padding:12px 0">
          <div style="font-weight:800">{{ p.title }}</div>
          <div class="muted">{{ p.vendor }}</div>
          <div class="price">{{ p.price | money }}</div>
        </div>
      {% else %}
        <img src="{{ 'placeholder-image.png' | asset_url }}" alt="Hero image" style="width:100%;height:380px;object-fit:cover;border-radius:10px">
      {% endif %}
    </div>
  </section>

  <!-- Product Grid (collection) -->
  <main class="container" role="main">
    <h2 style="font-weight:800;margin-bottom:12px">Trending products</h2>
    {% comment %} Change 'frontpage' to any collection handle you want to show {% endcomment %}
    {% assign coll = collections['frontpage'] %}
    {% if coll and coll.products_count > 0 %}
      <div class="grid" role="list">
        {% for product in coll.products limit:9 %}
          <article class="card" role="listitem">
            <a href="{{ product.url }}">
              {% if product.featured_image %}
                <img src="{{ product.featured_image | img_url: '600x' }}" alt="{{ product.title }}">
              {% else %}
                <img src="{{ 'placeholder-image.png' | asset_url }}" alt="{{ product.title }}">
              {% endif %}
            </a>
            <div style="padding-top:8px">
              <div style="font-weight:700">{{ product.title }}</div>
              <div class="muted">{{ product.vendor }}</div>
              <div class="price">{{ product.price | money }}</div>
            </div>
          </article>
        {% endfor %}
      </div>
    {% else %}
      <p class="muted">No products found in this collection. Create a collection named `frontpage` or change the handle in the template.</p>
    {% endif %}

    <!-- Benefits -->
    <section style="margin-top:28px">
      <div class="features">
        <div class="feature">
          <div style="font-weight:800">Quality first</div>
          <div class="muted">Each product is quality-checked before shipping.</div>
        </div>
        <div class="feature">
          <div style="font-weight:800">Sustainable packaging</div>
          <div class="muted">Minimal waste materials.</div>
        </div>
        <div class="feature">
          <div style="font-weight:800">Local support</div>
          <div class="muted">Indian customer care & returns.</div>
        </div>
      </div>
    </section>

    <!-- Newsletter -->
    <section style="margin-top:28px">
      <div class="newsletter">
        <div style="font-weight:800;min-width:240px">Join our newsletter</div>
        <form action="/contact#newsletter" method="post">
          <input class="input" type="email" name="contact[email]" placeholder="Your email address" required>
          <button class="btn" type="submit">Subscribe</button>
        </form>
      </div>
    </section>

  </main>

  <!-- Footer -->
  <footer>
    <div class="footer-grid">
      <div class="col">
        <div style="display:flex;align-items:center;gap:12px;margin-bottom:12px">
          <div class="logo">{{ shop.name | slice:0,1 }}</div>
          <div><strong>{{ shop.name }}</strong><div class="muted" style="font-size:13px">{{ shop.domain }}</div></div>
        </div>
        <div class="muted" style="font-size:13px">&copy; {{ 'now' | date: "%Y" }} {{ shop.name }} — All rights reserved</div>
      </div>

      <div class="col">
        <div style="font-weight:800;margin-bottom:8px">Navigation</div>
        <div style="display:flex;flex-direction:column;gap:6px">
          {% for link in linklists.footer.links limit:6 %}
            <a href="{{ link.url }}" class="muted">{{ link.title }}</a>
          {% endfor %}
        </div>
      </div>

      <div class="col">
        <div style="font-weight:800;margin-bottom:8px">Contact</div>
        <div class="muted">{{ shop.email | default: 'support@' | append: shop.domain }}</div>
        <div style="margin-top:8px" class="muted">Phone: {{ shop.phone | default: '—' }}</div>
      </div>
    </div>
  </footer>

  <script>
    // Small accessibility: toggle mobile nav (if you later add)
    (function(){
      // Placeholder for small JS interactions: cart count, mobile nav, quick view etc.
      // Example: add a small cart indicator
      function updateCartCount(){
        fetch('/cart.js').then(r=>r.json()).then(cart=>{
          var btn=document.querySelector('.btn[href="/cart"]');
          if(btn && cart.item_count){ btn.textContent = 'Cart ('+cart.item_count+')'; }
        }).catch(()=>{});
      }
      updateCartCount();
    })();
  </script>

</body>
</html>
