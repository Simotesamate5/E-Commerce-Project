import React, { useEffect, useMemo, useState } from "react";

// Simple, single-file e‑commerce demo — React + Tailwind only (no external deps)
// Features: product grid, search, category filter, sort, product quick‑view modal,
// cart drawer with quantity controls, promo codes, tax/shipping calculation,
// mock checkout with form validation, localStorage persistence, responsive layout.

// ---------- Utilities ----------
const currency = (n) => n.toLocaleString(undefined, { style: "currency", currency: "USD" });

const clamp = (v, min, max) => Math.max(min, Math.min(max, v));

const save = (key, value) => localStorage.setItem(key, JSON.stringify(value));
const load = (key, fallback) => {
  try {
    const v = JSON.parse(localStorage.getItem(key));
    return v ?? fallback;
  } catch {
    return fallback;
  }
};

// ---------- Sample Catalog Data ----------
const CATEGORIES = ["All", "Apparel", "Electronics", "Home", "Books", "Sports"];

const PRODUCTS = [
  {
    id: "p-1001",
    name: "Comfy Cotton Tee",
    price: 18.5,
    rating: 4.5,
    category: "Apparel",
    image: "https://placehold.co/600x400?text=Comfy+Cotton+Tee",
    blurb: "Ultra‑soft 100% cotton tee with a relaxed fit.",
    tags: ["new", "bestseller"],
  },
  {
    id: "p-1002",
    name: "Noise‑Canceling Headphones",
    price: 129.0,
    rating: 4.7,
    category: "Electronics",
    image: "https://placehold.co/600x400?text=Headphones",
    blurb: "Immersive sound with 30h battery life and quick charge.",
    tags: ["hot"],
  },
  {
    id: "p-1003",
    name: "Stainless Steel Water Bottle",
    price: 24.99,
    rating: 4.6,
    category: "Sports",
    image: "https://placehold.co/600x400?text=Water+Bottle",
    blurb: "Vacuum‑insulated. Keeps drinks cold 24h / hot 12h.",
    tags: ["eco"],
  },
  {
    id: "p-1004",
    name: "Ergonomic Desk Chair",
    price: 219.99,
    rating: 4.4,
    category: "Home",
    image: "https://placehold.co/600x400?text=Desk+Chair",
    blurb: "Lumbar support, breathable mesh, smooth glide wheels.",
    tags: ["office"],
  },
  {
    id: "p-1005",
    name: "Sci‑Fi Novel: Nebula Drift",
    price: 15.0,
    rating: 4.2,
    category: "Books",
    image: "https://placehold.co/600x400?text=Nebula+Drift",
    blurb: "Fast‑paced space opera with unforgettable characters.",
    tags: ["paperback"],
  },
  {
    id: "p-1006",
    name: "4K Action Camera",
    price: 199.95,
    rating: 4.3,
    category: "Electronics",
    image: "https://placehold.co/600x400?text=Action+Cam",
    blurb: "Waterproof to 10m, 4K/60, gyro stabilization, Wi‑Fi.",
    tags: ["outdoors"],
  },
  {
    id: "p-1007",
    name: "Premium Yoga Mat",
    price: 39.0,
    rating: 4.8,
    category: "Sports",
    image: "https://placehold.co/600x400?text=Yoga+Mat",
    blurb: "Non‑slip, 6mm cushioning, closed‑cell hygienic surface.",
    tags: ["fitness"],
  },
  {
    id: "p-1008",
    name: "Ceramic Pour‑Over Set",
    price: 54.0,
    rating: 4.5,
    category: "Home",
    image: "https://placehold.co/600x400?text=Pour-Over+Set",
    blurb: "Cafe‑quality brewing with included filters and carafe.",
    tags: ["kitchen"],
  },
  {
    id: "p-1009",
    name: "Linen Button‑Down Shirt",
    price: 42.0,
    rating: 4.1,
    category: "Apparel",
    image: "https://placehold.co/600x400?text=Linen+Shirt",
    blurb: "Breathable natural linen, modern relaxed silhouette.",
    tags: ["summer"],
  },
  {
    id: "p-1010",
    name: "Mechanical Keyboard (Hot‑Swap)",
    price: 89.99,
    rating: 4.7,
    category: "Electronics",
    image: "https://placehold.co/600x400?text=Keyboard",
    blurb: "Tactile switches, RGB, PBT keycaps, USB‑C.",
    tags: ["work", "gaming"],
  },
];

// ---------- Icons ----------
const IconCart = ({ className = "w-6 h-6" }) => (
  <svg className={className} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.5">
    <path d="M3 3h2l.4 2M7 13h9l3-8H6.4" />
    <circle cx="9" cy="20" r="1.5" />
    <circle cx="18" cy="20" r="1.5" />
  </svg>
);

const IconSearch = ({ className = "w-5 h-5" }) => (
  <svg className={className} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.5">
    <circle cx="11" cy="11" r="7" />
    <path d="M20 20l-3.5-3.5" />
  </svg>
);

const IconClose = ({ className = "w-5 h-5" }) => (
  <svg className={className} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.5">
    <path d="M6 6l12 12M6 18L18 6" />
  </svg>
);

const Stars = ({ rating }) => {
  const full = Math.floor(rating);
  const half = rating % 1 >= 0.5;
  return (
    <div className="flex items-center gap-1" aria-label={`${rating} out of 5`}> 
      {[...Array(5)].map((_, i) => (
        <svg key={i} className={`w-4 h-4 ${i < full ? 'fill-yellow-500' : half && i === full ? 'fill-yellow-500/50' : 'fill-gray-300'}`} viewBox="0 0 20 20">
          <path d="M10 1.5l2.9 5.88 6.5.95-4.7 4.58 1.1 6.44L10 16.9 4.2 19.35l1.1-6.44L.6 8.33l6.5-.95L10 1.5z" />
        </svg>
      ))}
    </div>
  );
};

// ---------- Cart Logic ----------
function useCart() {
  const [items, setItems] = useState(() => load("cart", {})); // { [productId]: qty }
  const [promo, setPromo] = useState(() => load("promo", ""));

  useEffect(() => save("cart", items), [items]);
  useEffect(() => save("promo", promo), [promo]);

  const add = (id, qty = 1) => setItems((m) => ({ ...m, [id]: clamp((m[id] || 0) + qty, 1, 99) }));
  const set = (id, qty) => setItems((m) => ({ ...m, [id]: clamp(qty, 1, 99) }));
  const remove = (id) => setItems((m) => { const { [id]: _omit, ...rest } = m; return rest; });
  const clear = () => setItems({});

  const lines = useMemo(() =>
    Object.entries(items)
      .map(([id, qty]) => ({ product: PRODUCTS.find(p => p.id === id), qty }))
      .filter(l => l.product),
  [items]);

  const subtotal = lines.reduce((s, l) => s + l.product.price * l.qty, 0);
  const discount = (() => {
    const code = (promo || "").trim().toUpperCase();
    if (!code) return 0;
    if (code === "WELCOME10") return subtotal * 0.10;
    if (code === "SAVE15") return subtotal * 0.15;
    return 0;
  })();
  const afterDiscount = Math.max(0, subtotal - discount);
  const shipping = afterDiscount >= 100 || (promo || "").toUpperCase() === "FREESHIP" ? 0 : (lines.length ? 6.99 : 0);
  const tax = afterDiscount * 0.075; // 7.5%
  const total = afterDiscount + tax + shipping;

  return { items, add, set, remove, clear, lines, subtotal, discount, afterDiscount, shipping, tax, total, promo, setPromo };
}

// ---------- Components ----------
const Header = ({ cartQty, onOpenCart, search, setSearch }) => {
  return (
    <header className="sticky top-0 z-40 bg-white/80 backdrop-blur border-b">
      <div className="max-w-7xl mx-auto px-4 py-3 flex items-center gap-3">
        <div className="flex items-center gap-2">
          <div className="w-9 h-9 rounded-2xl bg-black text-white grid place-items-center text-lg font-bold">e</div>
          <span className="font-semibold text-lg">E‑Shop</span>
        </div>
        <div className="flex-1" />
        <div className="relative w-full max-w-md">
          <IconSearch className="w-5 h-5 absolute left-3 top-1/2 -translate-y-1/2 text-gray-500"/>
          <input
            value={search}
            onChange={(e) => setSearch(e.target.value)}
            placeholder="Search products…"
            className="w-full pl-10 pr-3 py-2 rounded-xl border focus:outline-none focus:ring-2 focus:ring-black/20"
          />
        </div>
        <button onClick={onOpenCart} className="relative ml-3 p-2 rounded-xl border hover:bg-gray-50">
          <IconCart />
          {cartQty > 0 && (
            <span className="absolute -top-1 -right-1 bg-black text-white text-[10px] rounded-full px-1.5 py-0.5">
              {cartQty}
            </span>
          )}
        </button>
      </div>
    </header>
  );
};

const Filters = ({ category, setCategory, sort, setSort }) => (
  <aside className="space-y-6 p-4 bg-white border rounded-2xl">
    <div>
      <h3 className="font-semibold mb-2">Category</h3>
      <div className="flex flex-wrap gap-2">
        {CATEGORIES.map((c) => (
          <button key={c}
            onClick={() => setCategory(c)}
            className={`px-3 py-1.5 rounded-xl border ${category === c ? 'bg-black text-white border-black' : 'hover:bg-gray-50'}`}
          >{c}</button>
        ))}
      </div>
    </div>
    <div>
      <h3 className="font-semibold mb-2">Sort</h3>
      <select
        value={sort}
        onChange={(e) => setSort(e.target.value)}
        className="w-full rounded-xl border px-3 py-2"
      >
        <option value="relevance">Relevance</option>
        <option value="price-asc">Price: Low to High</option>
        <option value="price-desc">Price: High to Low</option>
        <option value="rating-desc">Rating</option>
        <option value="name-asc">Name A→Z</option>
      </select>
    </div>
    <div className="text-xs text-gray-500">
      Promo codes: <code className="bg-gray-100 px-1 rounded">WELCOME10</code>, <code className="bg-gray-100 px-1 rounded">SAVE15</code>, <code className="bg-gray-100 px-1 rounded">FREESHIP</code>
    </div>
  </aside>
);

const ProductCard = ({ p, onAdd, onQuickView }) => (
  <div className="group border rounded-2xl overflow-hidden bg-white hover:shadow-sm transition-shadow">
    <div className="relative">
      <img src={p.image} alt={p.name} className="w-full aspect-[4/3] object-cover"/>
      <div className="absolute top-2 left-2 flex gap-1">
        {p.tags?.map(t => (
          <span key={t} className="text-[10px] uppercase tracking-wide bg-black text-white px-2 py-0.5 rounded-full">{t}</span>
        ))}
      </div>
      <button onClick={() => onQuickView(p)} className="absolute bottom-2 right-2 text-xs bg-white/90 backdrop-blur px-2 py-1 rounded-lg border opacity-0 group-hover:opacity-100 transition-opacity">Quick view</button>
    </div>
    <div className="p-4 space-y-2">
      <div className="flex items-start justify-between gap-3">
        <h3 className="font-medium leading-tight">{p.name}</h3>
        <span className="font-semibold">{currency(p.price)}</span>
      </div>
      <div className="flex items-center justify-between">
        <span className="text-xs text-gray-500">{p.category}</span>
        <Stars rating={p.rating} />
      </div>
      <p className="text-sm text-gray-600 line-clamp-2">{p.blurb}</p>
      <button onClick={() => onAdd(p)} className="w-full mt-2 bg-black text-white rounded-xl py-2 hover:bg-black/90">Add to Cart</button>
    </div>
  </div>
);

const QuickView = ({ product, onClose, onAdd }) => {
  const [qty, setQty] = useState(1);
  useEffect(() => setQty(1), [product?.id]);
  if (!product) return null;
  return (
    <div className="fixed inset-0 z-50 grid place-items-center bg-black/40 p-4" role="dialog" aria-modal>
      <div className="bg-white rounded-2xl max-w-2xl w-full overflow-hidden">
        <div className="flex items-center justify-between p-4 border-b">
          <h3 className="font-semibold">{product.name}</h3>
          <button onClick={onClose} className="p-1 rounded hover:bg-gray-100" aria-label="Close"><IconClose/></button>
        </div>
        <div className="grid md:grid-cols-2 gap-0">
          <img src={product.image} alt={product.name} className="w-full h-full object-cover"/>
          <div className="p-4 space-y-3">
            <Stars rating={product.rating}/>
            <p className="text-gray-700">{product.blurb}</p>
            <div className="text-lg font-semibold">{currency(product.price)}</div>
            <div className="flex items-center gap-2">
              <label className="text-sm text-gray-600">Qty</label>
              <input type="number" min={1} max={99} value={qty}
                onChange={(e)=> setQty(clamp(parseInt(e.target.value||"1"),1,99))}
                className="w-20 rounded-xl border px-3 py-1"/>
            </div>
            <div className="flex gap-2 pt-2">
              <button onClick={()=> onAdd(product, qty)} className="flex-1 bg-black text-white rounded-xl py-2">Add to Cart</button>
              <button onClick={onClose} className="px-4 py-2 rounded-xl border">Close</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
};

const CartDrawer = ({ open, onClose, cart, goCheckout }) => {
  return (
    <div className={`fixed inset-0 z-50 ${open ? '' : 'pointer-events-none'}`}>
      {/* Backdrop */}
      <div className={`absolute inset-0 bg-black/40 transition-opacity ${open ? 'opacity-100' : 'opacity-0'}`} onClick={onClose} />
      {/* Drawer */}
      <div className={`absolute top-0 right-0 h-full w-full max-w-md bg-white border-l shadow-xl transition-transform duration-300 ${open ? 'translate-x-0' : 'translate-x-full'}`}>
        <div className="flex items-center justify-between p-4 border-b">
          <h3 className="font-semibold">Your Cart</h3>
          <button onClick={onClose} className="p-1 rounded hover:bg-gray-100"><IconClose/></button>
        </div>
        <div className="p-4 space-y-4 overflow-y-auto h-[calc(100%-200px)]">
          {cart.lines.length === 0 && (
            <div className="text-center text-gray-500 py-8">Your cart is empty.</div>
          )}
          {cart.lines.map(({ product, qty }) => (
            <div key={product.id} className="flex gap-3 border rounded-xl p-2 items-center">
              <img src={product.image} alt="" className="w-20 h-16 object-cover rounded-lg"/>
              <div className="flex-1">
                <div className="font-medium text-sm">{product.name}</div>
                <div className="text-xs text-gray-500">{currency(product.price)} • {product.category}</div>
                <div className="flex items-center gap-2 mt-1">
                  <button onClick={()=> cart.set(product.id, clamp(qty-1,1,99))} className="px-2 rounded border">−</button>
                  <input value={qty} onChange={(e)=> cart.set(product.id, clamp(parseInt(e.target.value||"1"),1,99))} className="w-12 text-center rounded border"/>
                  <button onClick={()=> cart.set(product.id, clamp(qty+1,1,99))} className="px-2 rounded border">+</button>
                  <button onClick={()=> cart.remove(product.id)} className="ml-auto text-xs text-red-600 hover:underline">Remove</button>
                </div>
              </div>
              <div className="font-semibold">{currency(product.price * qty)}</div>
            </div>
          ))}
        </div>
        <div className="p-4 border-t space-y-2">
          <div className="flex items-center gap-2">
            <input value={cart.promo} onChange={(e)=> cart.setPromo(e.target.value)} placeholder="Promo code" className="flex-1 rounded-xl border px-3 py-2"/>
            <button onClick={()=>{}} className="px-3 py-2 rounded-xl border">Apply</button>
          </div>
          <div className="text-sm space-y-1">
            <div className="flex justify-between"><span>Subtotal</span><span>{currency(cart.subtotal)}</span></div>
            {cart.discount>0 && <div className="flex justify-between text-green-700"><span>Discount</span><span>-{currency(cart.discount)}</span></div>}
            <div className="flex justify-between"><span>Shipping</span><span>{cart.shipping===0?"Free":currency(cart.shipping)}</span></div>
            <div className="flex justify-between"><span>Tax</span><span>{currency(cart.tax)}</span></div>
            <div className="flex justify-between font-semibold text-lg pt-1 border-t"><span>Total</span><span>{currency(cart.total)}</span></div>
          </div>
          <div className="flex gap-2 pt-2">
            <button onClick={goCheckout} disabled={cart.lines.length===0} className="flex-1 bg-black text-white rounded-xl py-2 disabled:opacity-40">Checkout</button>
            <button onClick={onClose} className="px-4 py-2 rounded-xl border">Continue</button>
          </div>
        </div>
      </div>
    </div>
  );
};

const Checkout = ({ open, onClose, cart, onComplete }) => {
  const [form, setForm] = useState(() => load("checkout", { name: "", email: "", address: "", city: "", zip: "", card: "", cvc: "" }));
  useEffect(()=> save("checkout", form), [form]);
  const update = (k, v) => setForm((f) => ({ ...f, [k]: v }));

  const submit = (e) => {
    e.preventDefault();
    // Basic validation
    if (!form.name || !form.email || !form.address || !form.city || !form.zip || !form.card || !form.cvc) {
      alert("Please fill out all fields.");
      return;
    }
    const orderId = Math.random().toString(36).slice(2, 10).toUpperCase();
    onComplete(orderId);
  };

  return (
    <div className={`fixed inset-0 z-50 ${open ? '' : 'pointer-events-none'}`}>
      <div className={`absolute inset-0 bg-black/40 ${open ? 'opacity-100' : 'opacity-0'} transition-opacity`} onClick={onClose}/>
      <div className={`absolute top-0 right-0 h-full w-full max-w-2xl bg-white border-l shadow-xl transition-transform duration-300 ${open ? 'translate-x-0' : 'translate-x-full'}`}>
        <div className="flex items-center justify-between p-4 border-b">
          <h3 className="font-semibold">Checkout</h3>
          <button onClick={onClose} className="p-1 rounded hover:bg-gray-100"><IconClose/></button>
        </div>
        <div className="grid md:grid-cols-2 gap-4 p-4 overflow-y-auto h-[calc(100%-64px)]">
          <form onSubmit={submit} className="space-y-3">
            <h4 className="font-semibold">Shipping</h4>
            <input className="w-full rounded-xl border px-3 py-2" placeholder="Full name" value={form.name} onChange={(e)=>update('name', e.target.value)}/>
            <input className="w-full rounded-xl border px-3 py-2" placeholder="Email" value={form.email} onChange={(e)=>update('email', e.target.value)}/>
            <input className="w-full rounded-xl border px-3 py-2" placeholder="Address" value={form.address} onChange={(e)=>update('address', e.target.value)}/>
            <div className="grid grid-cols-3 gap-2">
              <input className="col-span-2 rounded-xl border px-3 py-2" placeholder="City" value={form.city} onChange={(e)=>update('city', e.target.value)}/>
              <input className="rounded-xl border px-3 py-2" placeholder="ZIP" value={form.zip} onChange={(e)=>update('zip', e.target.value)}/>
            </div>
            <h4 className="font-semibold pt-4">Payment</h4>
            <input className="w-full rounded-xl border px-3 py-2" placeholder="Card number" value={form.card} onChange={(e)=>update('card', e.target.value)}/>
            <div className="grid grid-cols-2 gap-2">
              <input className="rounded-xl border px-3 py-2" placeholder="MM/YY"/>
              <input className="rounded-xl border px-3 py-2" placeholder="CVC" value={form.cvc} onChange={(e)=>update('cvc', e.target.value)}/>
            </div>
            <button className="w-full bg-black text-white rounded-xl py-2">Place Order</button>
          </form>

          <div className="space-y-3">
            <h4 className="font-semibold">Order Summary</h4>
            <div className="space-y-2 max-h-64 overflow-auto pr-1">
              {cart.lines.map(({ product, qty }) => (
                <div key={product.id} className="flex items-center gap-3 border rounded-xl p-2">
                  <img src={product.image} alt="" className="w-16 h-12 object-cover rounded-lg"/>
                  <div className="flex-1 text-sm">
                    <div className="font-medium line-clamp-1">{product.name}</div>
                    <div className="text-gray-500">x{qty}</div>
                  </div>
                  <div className="font-semibold">{currency(product.price*qty)}</div>
                </div>
              ))}
            </div>
            <div className="text-sm space-y-1">
              <div className="flex justify-between"><span>Subtotal</span><span>{currency(cart.subtotal)}</span></div>
              {cart.discount>0 && <div className="flex justify-between text-green-700"><span>Discount</span><span>-{currency(cart.discount)}</span></div>}
              <div className="flex justify-between"><span>Shipping</span><span>{cart.shipping===0?"Free":currency(cart.shipping)}</span></div>
              <div className="flex justify-between"><span>Tax</span><span>{currency(cart.tax)}</span></div>
              <div className="flex justify-between font-semibold text-lg pt-1 border-t"><span>Total</span><span>{currency(cart.total)}</span></div>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
};

// ---------- Main App ----------
export default function EcommerceStore() {
  const cart = useCart();
  const [category, setCategory] = useState("All");
  const [sort, setSort] = useState("relevance");
  const [search, setSearch] = useState("");
  const [quick, setQuick] = useState(null);
  const [drawerOpen, setDrawerOpen] = useState(false);
  const [checkoutOpen, setCheckoutOpen] = useState(false);
  const [orderId, setOrderId] = useState(null);

  // Persist basic UI state
  useEffect(()=> save("category", category), [category]);
  useEffect(()=> save("sort", sort), [sort]);
  useEffect(()=> save("search", search), [search]);
  useEffect(()=> {
    setCategory(load("category", "All"));
    setSort(load("sort", "relevance"));
    setSearch(load("search", ""));
  }, []);

  const filtered = useMemo(() => {
    const q = search.trim().toLowerCase();
    let list = PRODUCTS.filter(p => (category === "All" || p.category === category) && (!q || p.name.toLowerCase().includes(q)));
    switch (sort) {
      case "price-asc": list.sort((a,b)=> a.price-b.price); break;
      case "price-desc": list.sort((a,b)=> b.price-a.price); break;
      case "rating-desc": list.sort((a,b)=> b.rating-a.rating); break;
      case "name-asc": list.sort((a,b)=> a.name.localeCompare(b.name)); break;
      default: // relevance-ish: search weight then rating
        if (q) list.sort((a,b)=> (b.name.toLowerCase().indexOf(q)) - (a.name.toLowerCase().indexOf(q)) || b.rating-a.rating);
        break;
    }
    return list;
  }, [category, sort, search]);

  const cartQty = Object.values(cart.items).reduce((a,b)=>a+b,0);

  const handleAdd = (p, qty=1) => { cart.add(p.id, qty); setDrawerOpen(true); };
  const goCheckout = () => { setDrawerOpen(false); setCheckoutOpen(true); };
  const completeOrder = (id) => {
    setOrderId(id);
    cart.clear();
    setCheckoutOpen(false);
  };

  return (
    <div className="min-h-screen bg-gradient-to-b from-white to-gray-50 text-gray-900">
      <Header cartQty={cartQty} onOpenCart={()=> setDrawerOpen(true)} search={search} setSearch={setSearch} />

      <main className="max-w-7xl mx-auto px-4 py-6 grid md:grid-cols-[280px,1fr] gap-6">
        <Filters category={category} setCategory={setCategory} sort={sort} setSort={setSort} />

        <section>
          <div className="flex items-end justify-between mb-3">
            <div>
              <h1 className="text-2xl font-semibold">Products</h1>
              <p className="text-sm text-gray-500">{filtered.length} result{filtered.length!==1 && 's'}</p>
            </div>
            <div className="text-xs text-gray-500">Built with React + Tailwind • Demo only</div>
          </div>

          {orderId && (
            <div className="mb-4 p-4 border rounded-2xl bg-green-50">
              <div className="font-semibold">Thank you! Your order is confirmed.</div>
              <div className="text-sm">Order ID: <span className="font-mono">{orderId}</span></div>
              <button onClick={()=> setOrderId(null)} className="mt-2 text-sm underline">Dismiss</button>
            </div>
          )}

          <div className="grid sm:grid-cols-2 lg:grid-cols-3 gap-4">
            {filtered.map(p => (
              <ProductCard key={p.id} p={p} onAdd={handleAdd} onQuickView={setQuick} />
            ))}
          </div>
        </section>
      </main>

      <footer className="border-t mt-8">
        <div className="max-w-7xl mx-auto px-4 py-6 text-sm text-gray-500 flex flex-col md:flex-row items-center gap-2 justify-between">
          <div>© {new Date().getFullYear()} E‑Shop. All rights reserved.</div>
          <div className="flex items-center gap-3">
            <span>Contact</span>
            <a className="underline" href="#">Privacy</a>
            <a className="underline" href="#">Terms</a>
          </div>
        </div>
      </footer>

      {/* Overlays */}
      <QuickView product={quick} onClose={()=> setQuick(null)} onAdd={(p,qty)=> handleAdd(p,qty)} />
      <CartDrawer open={drawerOpen} onClose={()=> setDrawerOpen(false)} cart={cart} goCheckout={goCheckout} />
      <Checkout open={checkoutOpen} onClose={()=> setCheckoutOpen(false)} cart={cart} onComplete={completeOrder} />
    </div>
  );
}
