# La-cantine-237
import { useState, useEffect, useCallback } from "react";

// ============================================================
// STORE GLOBAL — Simule la base de données temps réel
// Les deux espaces (client & vendeur) lisent le même objet
// ============================================================
const createStore = () => {
  let state = {
    menus: [
      { id: 1, name: "Beignets + Bouillie", emoji: "🥞", desc: "Beignets chauds avec bouillie de maïs sucrée", price: 500, category: "Petit-déjeuner", badge: "pop", available: true },
      { id: 2, name: "Riz Sauce Arachide",  emoji: "🍚", desc: "Riz blanc, sauce d'arachide, morceaux de poulet",  price: 1000, category: "Plat principal", badge: null, available: true },
      { id: 3, name: "Ndolé + Plantain",    emoji: "🌿", desc: "Ndolé aux crevettes et bâton de manioc", price: 1500, category: "Plat principal", badge: "new", available: true },
      { id: 4, name: "Brochettes Viande",   emoji: "🍢", desc: "Brochettes grillées, piment et oignons", price: 700,  category: "Snacks",        badge: "pop", available: true },
      { id: 5, name: "Jus de Gingembre",    emoji: "🥤", desc: "Jus frais fait maison, épicé et rafraîchissant", price: 300, category: "Boissons", badge: null, available: true },
      { id: 6, name: "Koki + Miondo",       emoji: "🫘", desc: "Gâteau de haricot cuit avec miondo", price: 1200, category: "Plat principal", badge: null, available: true },
      { id: 7, name: "Soya Poulet",         emoji: "🍗", desc: "Poulet grillé au charbon, sauce épicée", price: 1000, category: "Snacks", badge: "new", available: true },
      { id: 8, name: "Okok + Riz",          emoji: "🥬", desc: "Légumes verts traditionnels avec riz", price: 900, category: "Plat principal", badge: null, available: true },
    ],
    orders: [],
    phones: {
      mtn:    "683551114",
      orange: "688065827",
      wa_mtn:    "237683551114",
      wa_orange: "237688065827",
    },
    vendorPassword: "cantine237",
  };
  const listeners = new Set();
  return {
    get: () => state,
    set: (updater) => {
      state = { ...state, ...updater(state) };
      listeners.forEach(fn => fn(state));
    },
    subscribe: (fn) => { listeners.add(fn); return () => listeners.delete(fn); },
  };
};
const STORE = createStore();

// Hook temps réel
function useStore() {
  const [s, setS] = useState(STORE.get());
  useEffect(() => STORE.subscribe(setS), []);
  return s;
}

// ============================================================
// HELPERS
// ============================================================
const genId    = () => "CMD-" + Math.random().toString(36).substring(2,7).toUpperCase();
const genCode  = () => Math.random().toString(36).substring(2,8).toUpperCase();
const fmtTime  = d => new Date(d).toLocaleTimeString("fr-FR",{hour:"2-digit",minute:"2-digit"});
const fmtPrice = n => Number(n).toLocaleString("fr-FR");

// ============================================================
// DESIGN TOKENS
// ============================================================
const C = {
  saffron:"#F5A623", amber:"#E8850A", earth:"#8B4513",
  forest:"#2D6A4F", forestL:"#52B788",
  cream:"#FDF6EC", smoke:"#F7EFE3",
  charcoal:"#1A1208", brown:"#3D1F00",
  red:"#C0392B", muted:"#A08060",
  whatsapp:"#25D366", whatsappD:"#128C7E",
};

// ============================================================
// STYLES
// ============================================================
const CSS = `
  @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=Nunito:wght@400;600;700;800&display=swap');
  *,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
  body{font-family:'Nunito',sans-serif;background:${C.cream};color:${C.charcoal};min-height:100vh;overflow-x:hidden}
  ::-webkit-scrollbar{width:5px}::-webkit-scrollbar-thumb{background:${C.saffron};border-radius:3px}

  .shell{max-width:430px;margin:0 auto;min-height:100vh;background:${C.cream};box-shadow:0 0 60px rgba(0,0,0,.18);overflow:hidden;position:relative}

  /* HEADER */
  .hdr{background:linear-gradient(135deg,${C.earth},${C.brown},#2a0f00);position:sticky;top:0;z-index:100;overflow:hidden}
  .hdr-bg{position:absolute;inset:0;opacity:.07;background-image:repeating-linear-gradient(45deg,${C.saffron} 0,${C.saffron} 1px,transparent 0,transparent 50%);background-size:12px 12px}
  .hdr-row{position:relative;display:flex;align-items:center;justify-content:space-between;padding:13px 18px}
  .brand{display:flex;align-items:center;gap:10px;cursor:pointer}
  .brand-ico{width:40px;height:40px;background:${C.saffron};border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:20px;box-shadow:0 3px 10px rgba(245,166,35,.4)}
  .brand-name{font-family:'Playfair Display',serif;color:${C.saffron};font-size:16px;font-weight:900}
  .brand-sub{color:rgba(255,255,255,.6);font-size:10px;font-weight:600;letter-spacing:1px;text-transform:uppercase}
  .hdr-btns{display:flex;gap:8px}
  .ico-btn{width:36px;height:36px;background:rgba(255,255,255,.12);border:1px solid rgba(255,255,255,.18);border-radius:10px;color:#fff;font-size:16px;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:background .2s;position:relative}
  .ico-btn:hover{background:rgba(255,255,255,.22)}
  .ico-badge{position:absolute;top:-4px;right:-4px;background:${C.red};color:#fff;font-size:9px;font-weight:800;width:16px;height:16px;border-radius:50%;display:flex;align-items:center;justify-content:center;border:1.5px solid ${C.brown}}

  /* TABS */
  .tabs{display:flex;background:rgba(0,0,0,.25);padding:0 18px}
  .tab{flex:1;padding:10px 0;color:rgba(255,255,255,.5);font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:.8px;cursor:pointer;text-align:center;position:relative;border:none;background:none;transition:color .2s}
  .tab.on{color:${C.saffron}}
  .tab.on::after{content:'';position:absolute;bottom:0;left:50%;transform:translateX(-50%);width:28px;height:2px;background:${C.saffron};border-radius:2px}

  /* REAL-TIME BADGE */
  .rt-dot{display:inline-block;width:7px;height:7px;background:#22C55E;border-radius:50%;margin-right:5px;animation:pulse 2s infinite}
  @keyframes pulse{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.5;transform:scale(.7)}}

  /* HERO */
  .hero{background:linear-gradient(160deg,${C.earth},#5C2A00);padding:22px 18px 26px;position:relative;overflow:hidden}
  .hero::before{content:'';position:absolute;right:-30px;bottom:-30px;width:180px;height:180px;border-radius:50%;background:radial-gradient(circle,rgba(245,166,35,.18) 0%,transparent 70%)}
  .hero-emoji{font-size:40px;display:block;margin-bottom:8px}
  .hero-title{font-family:'Playfair Display',serif;color:#fff;font-size:23px;font-weight:900;line-height:1.2;margin-bottom:5px}
  .hero-title span{color:${C.saffron}}
  .hero-sub{color:rgba(255,255,255,.7);font-size:13px}
  .hero-pills{display:flex;gap:10px;margin-top:16px;flex-wrap:wrap}
  .pill{background:rgba(255,255,255,.12);border:1px solid rgba(255,255,255,.18);border-radius:20px;padding:5px 13px;color:#fff;font-size:12px;font-weight:700}
  .pill span{color:${C.saffron}}

  /* PROMO */
  .promo{background:linear-gradient(135deg,${C.forest},#1B4332);border-radius:16px;padding:14px 16px;margin:14px 18px;display:flex;align-items:center;gap:12px;box-shadow:0 4px 16px rgba(45,106,79,.3)}
  .promo-txt .pt{color:${C.saffron};font-weight:800;font-size:13px}
  .promo-txt .ps{color:rgba(255,255,255,.7);font-size:12px;margin-top:2px}

  /* CHIPS */
  .chips{display:flex;gap:8px;overflow-x:auto;padding:14px 18px 4px;scrollbar-width:none}
  .chips::-webkit-scrollbar{display:none}
  .chip{padding:7px 16px;border-radius:20px;font-size:12px;font-weight:700;cursor:pointer;white-space:nowrap;border:2px solid #E8DDD0;background:#fff;color:${C.muted};transition:all .2s}
  .chip.on{background:${C.saffron};color:#fff;border-color:${C.saffron};box-shadow:0 4px 12px rgba(245,166,35,.35)}

  /* MENU CARDS */
  .sec{padding:14px 18px}
  .sec-hdr{display:flex;align-items:center;justify-content:space-between;margin-bottom:12px}
  .sec-title{font-family:'Playfair Display',serif;font-size:18px;font-weight:700;color:${C.brown}}
  .grid{display:flex;flex-direction:column;gap:10px}
  .mcard{background:#fff;border-radius:16px;overflow:hidden;box-shadow:0 2px 12px rgba(61,31,0,.08);transition:transform .2s,box-shadow .2s}
  .mcard:hover{transform:translateY(-2px);box-shadow:0 6px 20px rgba(61,31,0,.13)}
  .mcard-inner{display:flex;align-items:center;padding:13px;gap:13px}
  .mcard-ico{width:66px;height:66px;border-radius:14px;flex-shrink:0;display:flex;align-items:center;justify-content:center;font-size:30px;background:${C.smoke}}
  .mcard-info{flex:1;min-width:0}
  .mcard-name{font-weight:800;font-size:15px;color:${C.brown};margin-bottom:2px}
  .mcard-desc{font-size:12px;color:${C.muted};white-space:nowrap;overflow:hidden;text-overflow:ellipsis;margin-bottom:7px}
  .mcard-foot{display:flex;align-items:center;justify-content:space-between}
  .mcard-price{font-size:16px;font-weight:800;color:${C.forest}}
  .mcard-price span{font-size:11px;font-weight:600;color:${C.muted}}
  .mbadge{font-size:10px;font-weight:800;padding:2px 7px;border-radius:6px;text-transform:uppercase}
  .mb-new{background:#FEF3C7;color:#D97706}.mb-pop{background:#FCE7F3;color:#BE185D}
  .add-btn{width:32px;height:32px;border-radius:10px;background:${C.forest};color:#fff;border:none;font-size:18px;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:all .2s;box-shadow:0 3px 8px rgba(45,106,79,.35)}
  .add-btn:hover{background:${C.forestL};transform:scale(1.05)}
  .qty-ctrl{display:flex;align-items:center;gap:8px}
  .qty-btn{width:28px;height:28px;border-radius:8px;border:2px solid ${C.forest};background:#fff;color:${C.forest};font-size:16px;font-weight:700;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:all .15s}
  .qty-btn:hover{background:${C.forest};color:#fff}
  .qty-n{font-weight:800;font-size:15px;color:${C.brown};min-width:18px;text-align:center}

  /* CART PANEL */
  .cart-overlay{position:fixed;inset:0;background:rgba(0,0,0,.5);z-index:200;display:flex;align-items:flex-end;justify-content:center}
  .cart-panel{background:#fff;border-radius:24px 24px 0 0;width:100%;max-width:430px;max-height:75vh;overflow-y:auto;box-shadow:0 -8px 40px rgba(0,0,0,.18);animation:slideUp .3s cubic-bezier(.34,1.56,.64,1)}
  @keyframes slideUp{from{transform:translateY(100%)}to{transform:translateY(0)}}
  .cart-handle{width:40px;height:4px;background:#E0D0C0;border-radius:2px;margin:12px auto 0}
  .cart-hdr{display:flex;align-items:center;justify-content:space-between;padding:13px 18px 10px;border-bottom:1px solid ${C.smoke}}
  .cart-title{font-family:'Playfair Display',serif;font-size:20px;font-weight:700;color:${C.brown}}
  .cart-clear{color:${C.red};font-size:12px;font-weight:700;cursor:pointer;background:none;border:none}
  .cart-item{display:flex;align-items:center;padding:11px 18px;gap:12px;border-bottom:1px solid ${C.smoke}}
  .cart-foot{padding:15px 18px}
  .cart-total-row{display:flex;justify-content:space-between;align-items:center;margin-bottom:14px}
  .cart-total-lbl{font-size:13px;color:${C.muted};font-weight:600}
  .cart-total-amt{font-size:22px;font-weight:900;color:${C.brown}}
  .cart-total-amt span{font-size:12px;font-weight:600;color:${C.muted}}

  /* PAGE PAIEMENT */
  .page{padding:18px}
  .page-back{display:flex;align-items:center;gap:8px;margin-bottom:16px;cursor:pointer;background:none;border:none}
  .page-back-ico{width:34px;height:34px;border-radius:10px;background:${C.smoke};display:flex;align-items:center;justify-content:center;font-size:16px}
  .page-back-lbl{font-family:'Playfair Display',serif;font-size:20px;font-weight:700;color:${C.brown}}
  .amount-badge{background:linear-gradient(135deg,${C.forest},#1B4332);border-radius:14px;padding:14px 18px;display:flex;align-items:center;justify-content:space-between;margin-bottom:18px}
  .amount-lbl{color:rgba(255,255,255,.7);font-size:12px;font-weight:600}
  .amount-val{color:${C.saffron};font-size:22px;font-weight:900}
  .amount-val span{font-size:13px;color:rgba(255,255,255,.6)}

  /* CHOIX PAIEMENT MOBILE MONEY */
  .momo-choice-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:18px}
  .momo-card{border:2.5px solid #E8DDD0;border-radius:18px;padding:18px 14px;cursor:pointer;transition:all .2s;background:#fff;text-align:center}
  .momo-card:hover{transform:translateY(-2px)}
  .momo-card.mtn.sel{border-color:#FCD34D;background:#FFFBF0;box-shadow:0 6px 20px rgba(251,191,36,.25)}
  .momo-card.orange.sel{border-color:#FDBA74;background:#FFF7ED;box-shadow:0 6px 20px rgba(253,186,116,.25)}
  .momo-card-ico{font-size:36px;margin-bottom:8px}
  .momo-card-name{font-weight:800;font-size:14px;color:${C.brown}}
  .momo-card-num{font-size:12px;font-weight:700;margin-top:4px;font-family:monospace;letter-spacing:1px}
  .mtn .momo-card-num{color:#92400E}
  .orange .momo-card-num{color:#9A3412}

  /* PROCÉDURE */
  .proc-box{border-radius:14px;padding:16px;margin-bottom:16px}
  .proc-box.mtn{background:#FEF3C7;border:1.5px solid #FCD34D}
  .proc-box.orange{background:#FFF7ED;border:1.5px solid #FDBA74}
  .proc-title{font-weight:800;font-size:13px;margin-bottom:12px}
  .proc-title.mtn{color:#92400E}.proc-title.orange{color:#9A3412}
  .proc-steps{display:flex;flex-direction:column;gap:10px}
  .proc-step{display:flex;gap:10px;align-items:flex-start}
  .proc-num{width:24px;height:24px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:12px;font-weight:800;color:#fff;flex-shrink:0}
  .proc-num.mtn{background:#92400E}.proc-num.orange{background:#9A3412}
  .proc-txt{font-size:12.5px;line-height:1.6;padding-top:3px}
  .proc-txt.mtn{color:#92400E}.proc-txt.orange{color:#9A3412}
  .proc-num-highlight{font-size:15px;font-weight:900;font-family:monospace;letter-spacing:1px;display:inline-block;background:rgba(0,0,0,.08);padding:1px 7px;border-radius:6px}

  /* WHATSAPP SECTION */
  .wa-box{background:linear-gradient(135deg,#dcfce7,#bbf7d0);border:1.5px solid #86EFAC;border-radius:16px;padding:16px;margin-bottom:14px}
  .wa-title{font-weight:800;font-size:13px;color:#065F46;margin-bottom:8px;display:flex;align-items:center;gap:6px}
  .wa-desc{font-size:12px;color:#065F46;line-height:1.6;margin-bottom:12px}
  .wa-btn{display:flex;align-items:center;justify-content:center;gap:8px;width:100%;padding:13px;border-radius:12px;background:linear-gradient(135deg,${C.whatsapp},${C.whatsappD});color:#fff;font-size:14px;font-weight:800;border:none;cursor:pointer;box-shadow:0 6px 20px rgba(37,211,102,.35);transition:all .2s;text-decoration:none}
  .wa-btn:hover{transform:translateY(-1px);box-shadow:0 8px 24px rgba(37,211,102,.45)}

  /* CODE VALIDATION */
  .code-input{width:100%;padding:16px;text-align:center;font-size:26px;font-weight:900;letter-spacing:8px;text-transform:uppercase;font-family:monospace;border:2.5px solid #E8DDD0;border-radius:14px;background:#fff;color:${C.brown};outline:none;transition:border-color .2s}
  .code-input:focus{border-color:${C.saffron}}
  .code-input.err{border-color:${C.red};animation:shake .3s}
  @keyframes shake{0%,100%{transform:translateX(0)}25%{transform:translateX(-6px)}75%{transform:translateX(6px)}}

  /* RECEIPT */
  .receipt{background:#fff;border-radius:18px;padding:22px;margin:14px 0;position:relative;overflow:hidden}
  .receipt::before{content:'';position:absolute;top:0;left:0;right:0;height:5px;background:linear-gradient(90deg,${C.saffron},${C.forest},${C.saffron})}
  .receipt-brand{font-family:'Playfair Display',serif;font-size:20px;font-weight:900;color:${C.brown};text-align:center;margin-bottom:2px}
  .receipt-sub{font-size:10px;color:${C.muted};letter-spacing:1.5px;text-transform:uppercase;text-align:center;margin-bottom:14px}
  .r-divider{border:none;border-top:2px dashed #E8DDD0;margin:10px 0}
  .r-row{display:flex;justify-content:space-between;margin-bottom:7px;font-size:13px}
  .r-row label{color:${C.muted}}.r-row span{font-weight:600;color:${C.brown}}
  .r-row.total{font-size:16px;font-weight:900}
  .r-row.total label{color:${C.brown};font-weight:800}
  .r-row.total span{color:${C.forest};font-size:18px}
  .r-status{text-align:center;padding:10px;background:#F0FDF4;border-radius:10px;color:${C.forest};font-weight:700;font-size:13px;margin-top:10px}
  .r-status.pending{background:#FEF9C3;color:#854D0E}

  /* BTNS */
  .btn{width:100%;padding:14px;border-radius:13px;font-size:14px;font-weight:800;border:none;cursor:pointer;transition:all .2s;letter-spacing:.2px}
  .btn:disabled{opacity:.45;cursor:not-allowed;transform:none !important}
  .btn-primary{background:linear-gradient(135deg,${C.saffron},${C.amber});color:#fff;box-shadow:0 6px 20px rgba(245,166,35,.38)}
  .btn-primary:hover:not(:disabled){transform:translateY(-1px);box-shadow:0 8px 24px rgba(245,166,35,.48)}
  .btn-secondary{background:#fff;color:${C.forest};border:2px solid ${C.forest};margin-top:8px}
  .btn-secondary:hover{background:${C.forest};color:#fff}
  .btn-danger{background:linear-gradient(135deg,${C.red},#922B21);color:#fff;box-shadow:0 6px 20px rgba(192,57,43,.32)}
  .btn-cash{background:linear-gradient(135deg,#6B7280,#374151);color:#fff;box-shadow:0 6px 20px rgba(107,114,128,.3)}

  /* INPUTS */
  .inp-grp{margin-bottom:13px}
  .inp-lbl{font-size:11px;font-weight:700;color:${C.brown};margin-bottom:5px;display:block;text-transform:uppercase;letter-spacing:.5px}
  .inp{width:100%;padding:12px 15px;border:2px solid #E8DDD0;border-radius:12px;font-size:14px;font-family:'Nunito',sans-serif;color:${C.charcoal};background:#fff;outline:none;transition:border-color .2s}
  .inp:focus{border-color:${C.saffron}}
  select.inp{appearance:none}
  textarea.inp{resize:none;height:65px}

  /* ORDERS CARD */
  .ord-card{background:#fff;border-radius:14px;padding:14px;box-shadow:0 2px 10px rgba(61,31,0,.07);margin-bottom:10px}
  .ord-hdr{display:flex;align-items:center;justify-content:space-between;margin-bottom:6px}
  .ord-id{font-weight:800;font-size:13px;color:${C.brown}}
  .ord-status{font-size:10px;font-weight:800;padding:3px 9px;border-radius:8px;text-transform:uppercase}
  .s-wait{background:#FEF3C7;color:#92400E}
  .s-sent{background:#DBEAFE;color:#1E40AF}
  .s-paid{background:#D1FAE5;color:#065F46}
  .s-cash{background:#F3F4F6;color:#374151}
  .ord-items{font-size:12px;color:${C.muted};margin-bottom:7px}
  .ord-foot{display:flex;justify-content:space-between;align-items:center}
  .ord-amt{font-weight:800;font-size:15px;color:${C.forest}}
  .ord-time{font-size:11px;color:${C.muted}}

  /* VENDOR */
  .v-login{min-height:60vh;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:28px 18px}
  .stats-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:18px}
  .stat-card{background:#fff;border-radius:16px;padding:15px;box-shadow:0 2px 12px rgba(61,31,0,.06)}
  .stat-ico{font-size:22px;margin-bottom:7px}
  .stat-lbl{font-size:11px;color:${C.muted};font-weight:600;text-transform:uppercase;letter-spacing:.5px;margin-bottom:4px}
  .stat-val{font-size:24px;font-weight:900;color:${C.brown}}
  .v-menu-item{background:#fff;border-radius:14px;padding:13px;margin-bottom:9px;display:flex;align-items:center;gap:12px;box-shadow:0 2px 10px rgba(61,31,0,.07)}
  .act-btn{width:32px;height:32px;border-radius:9px;border:none;cursor:pointer;display:flex;align-items:center;justify-content:center;font-size:14px;transition:all .15s}
  .act-edit{background:#FEF3C7;color:#92400E}.act-edit:hover{background:#FCD34D}
  .act-del{background:#FEE2E2;color:${C.red}}.act-del:hover{background:#FCA5A5}

  /* CODE BOX VENDEUR */
  .code-display{background:linear-gradient(135deg,${C.charcoal},${C.brown});border-radius:16px;padding:20px;text-align:center;margin:12px 0}
  .code-display-val{font-family:monospace;font-size:30px;font-weight:900;color:${C.saffron};letter-spacing:8px}
  .code-display-lbl{color:rgba(255,255,255,.55);font-size:11px;letter-spacing:1.5px;text-transform:uppercase;margin-bottom:8px}

  /* MODAL */
  .modal-overlay{position:fixed;inset:0;background:rgba(0,0,0,.55);z-index:300;display:flex;align-items:flex-end;justify-content:center}
  .modal{background:#fff;border-radius:24px 24px 0 0;padding:22px 18px 34px;width:100%;max-width:430px;animation:slideUp .3s cubic-bezier(.34,1.56,.64,1)}
  .modal-title{font-family:'Playfair Display',serif;font-size:20px;font-weight:700;color:${C.brown};margin-bottom:16px}

  /* TOAST */
  .toast{position:fixed;bottom:80px;left:50%;transform:translateX(-50%);background:${C.charcoal};color:#fff;padding:11px 20px;border-radius:12px;font-size:13px;font-weight:600;z-index:999;white-space:nowrap;animation:toastIn .3s ease,toastOut .3s ease 2.2s forwards}
  @keyframes toastIn{from{opacity:0;transform:translateX(-50%) translateY(10px)}to{opacity:1;transform:translateX(-50%) translateY(0)}}
  @keyframes toastOut{to{opacity:0}}

  /* RT INDICATOR */
  .rt-banner{background:linear-gradient(135deg,#F0FDF4,#DCFCE7);border:1px solid #86EFAC;border-radius:10px;padding:8px 14px;display:flex;align-items:center;gap:8px;margin:0 18px 12px;font-size:12px;color:#065F46;font-weight:600}

  .empty{text-align:center;padding:40px 20px;color:${C.muted}}
  .empty-ico{font-size:48px;margin-bottom:12px}
  .empty-title{font-size:16px;font-weight:700;color:${C.brown};margin-bottom:5px}
  .safe{height:24px}
`;

const CATS = ["Tous","Petit-déjeuner","Plat principal","Snacks","Boissons"];

// ============================================================
// ROOT APP
// ============================================================
export default function App() {
  const store = useStore();
  const [view, setView]             = useState("client");   // client | vendor
  const [clientTab, setClientTab]   = useState("menu");     // menu | orders
  const [vendorTab, setVendorTab]   = useState("dashboard");
  const [vendorAuth, setVendorAuth] = useState(false);

  // Cart
  const [cart, setCart]   = useState({});
  const [toast, setToast] = useState(null);
  const [showCart, setShowCart] = useState(false);

  // Checkout steps: null | "choose_method" | "mtn" | "orange" | "cash_confirm" | "whatsapp_sent" | "enter_code" | "done"
  const [checkStep, setCheckStep] = useState(null);
  const [currentOrder, setCurrentOrder] = useState(null);
  const [codeInput, setCodeInput]   = useState("");
  const [codeError, setCodeError]   = useState(false);

  // Vendor modal
  const [modal, setModal]       = useState(null);
  const [editingMenu, setEdMenu] = useState(null);
  const [menuForm, setMenuForm] = useState({ name:"", emoji:"🍽️", desc:"", price:"", category:"Plat principal" });
  const [cat, setCat] = useState("Tous");

  // Helpers
  const showToast = (msg) => { setToast(msg); setTimeout(() => setToast(null), 2600); };

  const cartCount = Object.values(cart).reduce((a,b)=>a+b, 0);
  const cartTotal = Object.entries(cart).reduce((t,[id,qty]) => {
    const m = store.menus.find(m => m.id === parseInt(id));
    return t + (m ? m.price * qty : 0);
  }, 0);

  const addToCart = (id) => { setCart(c => ({...c, [id]:(c[id]||0)+1})); showToast("✅ Ajouté au panier"); };
  const remFromCart = (id) => setCart(c => { const n={...c}; if(n[id]>1) n[id]--; else delete n[id]; return n; });

  // Démarrer checkout
  const startCheckout = () => { setShowCart(false); setCheckStep("choose_method"); };

  // Créer commande
  const createOrder = (method) => {
    const id = genId();
    const order = {
      id, method,
      items: Object.entries(cart).map(([mid,qty]) => {
        const m = store.menus.find(m => m.id === parseInt(mid));
        return { ...m, qty };
      }),
      total: cartTotal,
      status: method === "cash" ? "cash" : "awaiting",  // awaiting = en attente confirmation vendeur
      validationCode: null,
      time: Date.now(),
    };
    STORE.set(s => ({ orders: [order, ...s.orders] }));
    setCurrentOrder(order);
    setCart({});
    return order;
  };

  // Client valide avec le code du vendeur
  const validateCode = () => {
    setCodeError(false);
    const liveOrder = store.orders.find(o => o.id === currentOrder.id);
    if (liveOrder?.validationCode && codeInput.trim().toUpperCase() === liveOrder.validationCode.toUpperCase()) {
      STORE.set(s => ({ orders: s.orders.map(o => o.id === currentOrder.id ? {...o, status:"paid"} : o) }));
      setCheckStep("done");
      showToast("✅ Reçu validé avec succès !");
    } else {
      setCodeError(true);
      showToast("❌ Code incorrect");
    }
  };

  // Vendeur génère un code de validation
  const vendorGenCode = (orderId) => {
    const code = genCode();
    STORE.set(s => ({ orders: s.orders.map(o => o.id === orderId ? {...o, validationCode:code, status:"code_sent"} : o) }));
    showToast(`🔑 Code généré : ${code}`);
  };

  // Vendeur confirme manuellement
  const vendorConfirm = (orderId) => {
    STORE.set(s => ({ orders: s.orders.map(o => o.id === orderId ? {...o, status:"paid"} : o) }));
    showToast("✅ Commande marquée payée");
  };

  // Vendor menu CRUD
  const saveMenu = () => {
    if (!menuForm.name || !menuForm.price) return;
    if (editingMenu) {
      STORE.set(s => ({ menus: s.menus.map(m => m.id===editingMenu.id ? {...m,...menuForm,price:parseInt(menuForm.price)} : m) }));
      showToast("✏️ Plat modifié — visible en temps réel");
    } else {
      STORE.set(s => ({ menus: [...s.menus, {...menuForm, id:Date.now(), price:parseInt(menuForm.price), badge:null, available:true}] }));
      showToast("🆕 Plat ajouté — visible en temps réel");
    }
    closeModal();
  };
  const deleteMenu = (id) => { STORE.set(s => ({ menus: s.menus.filter(m=>m.id!==id) })); showToast("🗑️ Plat supprimé"); };
  const openEdit = (m) => { setEdMenu(m); setMenuForm({name:m.name,emoji:m.emoji,desc:m.desc,price:String(m.price),category:m.category}); setModal("menu"); };
  const closeModal = () => { setModal(null); setEdMenu(null); setMenuForm({name:"",emoji:"🍽️",desc:"",price:"",category:"Plat principal"}); };

  const filteredMenus = cat === "Tous" ? store.menus : store.menus.filter(m => m.category === cat);

  // ---- BUILD WHATSAPP URL ----
  const buildWaUrl = (order) => {
    if (!order) return "#";
    const isMTN = order.method === "mtn";
    const waNum = isMTN ? store.phones.wa_mtn : store.phones.wa_orange;
    const netName = isMTN ? "MTN MoMo" : "Orange Money";
    const payNum  = isMTN ? store.phones.mtn : store.phones.orange;
    const items = order.items.map(i => `• ${i.emoji} ${i.name} ×${i.qty} = ${fmtPrice(i.price*i.qty)} FCFA`).join("\n");
    const msg = encodeURIComponent(
      `🍽️ *La Cantine du 237 — Demande de validation de paiement*\n\n` +
      `Bonjour, j'ai effectué un paiement ${netName} et je souhaite obtenir mon code de validation de reçu.\n\n` +
      `📋 *N° Commande :* #${order.id}\n` +
      `💳 *Mode de paiement :* ${netName}\n` +
      `📱 *Payé sur le numéro :* ${payNum}\n\n` +
      `🛒 *Détail de la commande :*\n${items}\n\n` +
      `💰 *Montant total payé : ${fmtPrice(order.total)} FCFA*\n\n` +
      `Merci de vérifier la transaction et de m'envoyer le code de validation. 🙏`
    );
    return `https://wa.me/${waNum}?text=${msg}`;
  };

  // ============================================================
  // RENDER
  // ============================================================
  return (
    <>
      <style>{CSS}</style>
      <div className="shell">

        {/* HEADER */}
        <header className="hdr">
          <div className="hdr-bg"/>
          <div className="hdr-row">
            <div className="brand" onClick={() => { setView("client"); setCheckStep(null); setShowCart(false); }}>
              <div className="brand-ico">🍽️</div>
              <div>
                <div className="brand-name">La Cantine du 237</div>
                <div className="brand-sub">
                  <span className="rt-dot"/>Fast-food Camerounais
                </div>
              </div>
            </div>
            <div className="hdr-btns">
              {view === "client" && (
                <button className="ico-btn" onClick={() => { if(!checkStep) setShowCart(v => !v); }}>
                  🛒{cartCount > 0 && <span className="ico-badge">{cartCount}</span>}
                </button>
              )}
              <button className="ico-btn" onClick={() => { setView(v => v==="client"?"vendor":"client"); setCheckStep(null); setShowCart(false); }}>
                {view === "client" ? "⚙️" : "🏠"}
              </button>
            </div>
          </div>

          {/* TABS */}
          {view === "client" && !checkStep && (
            <div className="tabs">
              {[["menu","🍽️ Menu"],["orders","📋 Commandes"]].map(([t,l]) => (
                <button key={t} className={`tab ${clientTab===t?"on":""}`}
                  onClick={() => { setClientTab(t); setShowCart(false); }}>{l}</button>
              ))}
            </div>
          )}
          {view === "vendor" && vendorAuth && (
            <div className="tabs">
              {[["dashboard","📊 Stats"],["menus","🍽️ Menus"],["orders","📋 Ordres"],["settings","⚙️ Config"]].map(([t,l]) => (
                <button key={t} className={`tab ${vendorTab===t?"on":""}`} onClick={() => setVendorTab(t)}>{l}</button>
              ))}
            </div>
          )}
        </header>

        {/* ======================== CLIENT ======================== */}
        {view === "client" && (
          <>
            {/* ---- MENU ---- */}
            {!checkStep && clientTab === "menu" && (
              <>
                <div className="hero">
                  <span className="hero-emoji">🇨🇲</span>
                  <div className="hero-title">Bienvenue à<br/><span>La Cantine du 237</span></div>
                  <div className="hero-sub">Saveurs authentiques camerounaises 🔥</div>
                  <div className="hero-pills">
                    <div className="pill"><span>{store.menus.length}</span> Plats</div>
                    <div className="pill">Livraison <span>rapide</span></div>
                    <div className="pill"><span>100%</span> Fait maison</div>
                  </div>
                </div>
                <div className="promo">
                  <div style={{fontSize:28}}>🎉</div>
                  <div className="promo-txt">
                    <div className="pt">Commandez maintenant !</div>
                    <div className="ps">MTN MoMo • Orange Money • Espèces</div>
                  </div>
                </div>
                {/* Indicateur temps réel */}
                <div className="rt-banner">
                  <span className="rt-dot"/>
                  Menu mis à jour en temps réel par le vendeur
                </div>
                <div className="chips">
                  {CATS.map(c => <button key={c} className={`chip ${cat===c?"on":""}`} onClick={() => setCat(c)}>{c}</button>)}
                </div>
                <div className="sec">
                  <div className="sec-hdr">
                    <div className="sec-title">Nos Plats</div>
                    <span style={{fontSize:12,color:C.muted,fontWeight:600}}>{filteredMenus.length} plats</span>
                  </div>
                  {filteredMenus.length === 0 && <div className="empty"><div className="empty-ico">🍽️</div><div className="empty-title">Aucun plat</div></div>}
                  <div className="grid">
                    {filteredMenus.map(m => (
                      <div className="mcard" key={m.id}>
                        <div className="mcard-inner">
                          <div className="mcard-ico">{m.emoji}</div>
                          <div className="mcard-info">
                            <div style={{display:"flex",alignItems:"center",gap:6,marginBottom:2}}>
                              <div className="mcard-name">{m.name}</div>
                              {m.badge && <span className={`mbadge mb-${m.badge}`}>{m.badge==="new"?"Nouveau":"Populaire"}</span>}
                            </div>
                            <div className="mcard-desc">{m.desc}</div>
                            <div className="mcard-foot">
                              <div className="mcard-price">{fmtPrice(m.price)} <span>FCFA</span></div>
                              {cart[m.id] ? (
                                <div className="qty-ctrl">
                                  <button className="qty-btn" onClick={() => remFromCart(m.id)}>−</button>
                                  <span className="qty-n">{cart[m.id]}</span>
                                  <button className="qty-btn" onClick={() => addToCart(m.id)}>+</button>
                                </div>
                              ) : (
                                <button className="add-btn" onClick={() => addToCart(m.id)}>+</button>
                              )}
                            </div>
                          </div>
                        </div>
                      </div>
                    ))}
                  </div>
                </div>
              </>
            )}

            {/* ---- MES COMMANDES ---- */}
            {!checkStep && clientTab === "orders" && (
              <div className="sec">
                <div className="sec-title" style={{marginBottom:14}}>Mes Commandes</div>
                {store.orders.length === 0 && <div className="empty"><div className="empty-ico">📋</div><div className="empty-title">Aucune commande</div><div style={{fontSize:13}}>Vos commandes apparaîtront ici</div></div>}
                {store.orders.map(ord => (
                  <div className="ord-card" key={ord.id}>
                    <div className="ord-hdr">
                      <div className="ord-id">#{ord.id}</div>
                      <div className={`ord-status ${ord.status==="paid"?"s-paid":ord.status==="cash"?"s-cash":ord.status==="code_sent"?"s-sent":"s-wait"}`}>
                        {ord.status==="paid"?"✅ Payé":ord.status==="cash"?"💵 Espèces":ord.status==="code_sent"?"🔑 Code disponible":"⏳ En attente"}
                      </div>
                    </div>
                    <div className="ord-items">{ord.items.map(i=>`${i.emoji} ${i.name} ×${i.qty}`).join(" • ")}</div>
                    <div className="ord-foot">
                      <div className="ord-amt">{fmtPrice(ord.total)} FCFA</div>
                      <div className="ord-time">{fmtTime(ord.time)}</div>
                    </div>
                    {ord.status === "code_sent" && (
                      <div style={{marginTop:8,padding:"8px 12px",background:"#DBEAFE",borderRadius:8,fontSize:12,fontWeight:700,color:"#1E40AF"}}>
                        🔑 Le vendeur vous a envoyé un code. Allez dans votre commande pour valider votre reçu.
                      </div>
                    )}
                  </div>
                ))}
              </div>
            )}

            {/* ======================== CHECKOUT FLOW ======================== */}

            {/* ÉTAPE 0 : Choix méthode */}
            {checkStep === "choose_method" && (
              <div className="page">
                <button className="page-back" onClick={() => { setCheckStep(null); setShowCart(true); }}>
                  <div className="page-back-ico">←</div>
                  <div className="page-back-lbl">Mode de paiement</div>
                </button>
                <div className="amount-badge">
                  <div><div className="amount-lbl">Montant total</div><div className="amount-val">{fmtPrice(cartTotal)} <span>FCFA</span></div></div>
                  <div style={{fontSize:28}}>💰</div>
                </div>
                <div style={{fontWeight:700,fontSize:12,color:C.brown,textTransform:"uppercase",letterSpacing:1,marginBottom:14}}>
                  Choisissez comment payer
                </div>

                {/* Mobile Money card */}
                <div style={{background:"#fff",borderRadius:18,padding:18,marginBottom:12,boxShadow:"0 2px 12px rgba(61,31,0,.08)",border:"2px solid #E8DDD0",cursor:"pointer"}}
                  onClick={() => setCheckStep("momo_choice")}>
                  <div style={{display:"flex",alignItems:"center",gap:14}}>
                    <div style={{fontSize:32}}>📱</div>
                    <div style={{flex:1}}>
                      <div style={{fontWeight:800,fontSize:15,color:C.brown}}>Mobile Money</div>
                      <div style={{fontSize:12,color:C.muted,marginTop:3}}>MTN MoMo • Orange Money</div>
                    </div>
                    <div style={{fontSize:18,color:C.muted}}>›</div>
                  </div>
                </div>

                {/* Espèces card */}
                <div style={{background:"#fff",borderRadius:18,padding:18,marginBottom:12,boxShadow:"0 2px 12px rgba(61,31,0,.08)",border:"2px solid #E8DDD0",cursor:"pointer"}}
                  onClick={() => { createOrder("cash"); setCheckStep("done"); }}>
                  <div style={{display:"flex",alignItems:"center",gap:14}}>
                    <div style={{fontSize:32}}>💵</div>
                    <div style={{flex:1}}>
                      <div style={{fontWeight:800,fontSize:15,color:C.brown}}>Espèces</div>
                      <div style={{fontSize:12,color:C.muted,marginTop:3}}>Paiement à la livraison</div>
                    </div>
                    <div style={{fontSize:18,color:C.muted}}>›</div>
                  </div>
                </div>
              </div>
            )}

            {/* ÉTAPE 1 : Choix MTN ou Orange */}
            {checkStep === "momo_choice" && (
              <div className="page">
                <button className="page-back" onClick={() => setCheckStep("choose_method")}>
                  <div className="page-back-ico">←</div>
                  <div className="page-back-lbl">Paiement Mobile Money</div>
                </button>
                <div className="amount-badge">
                  <div><div className="amount-lbl">Montant à payer</div><div className="amount-val">{fmtPrice(cartTotal)} <span>FCFA</span></div></div>
                  <div style={{fontSize:28}}>📱</div>
                </div>
                <div style={{fontWeight:700,fontSize:12,color:C.brown,textTransform:"uppercase",letterSpacing:1,marginBottom:14}}>
                  Choisissez votre opérateur
                </div>
                <div className="momo-choice-grid">
                  {/* MTN */}
                  <div className="momo-card mtn" onClick={() => { const o = createOrder("mtn"); setCheckStep("mtn_procedure"); }}>
                    <div className="momo-card-ico">🟡</div>
                    <div className="momo-card-name">MTN MoMo</div>
                    <div className="momo-card-num">{store.phones.mtn}</div>
                  </div>
                  {/* Orange */}
                  <div className="momo-card orange" onClick={() => { const o = createOrder("orange"); setCheckStep("orange_procedure"); }}>
                    <div className="momo-card-ico">🟠</div>
                    <div className="momo-card-name">Orange Money</div>
                    <div className="momo-card-num">{store.phones.orange}</div>
                  </div>
                </div>
                <div style={{background:"#FFF9F0",border:"1px solid #FCD34D",borderRadius:12,padding:12,fontSize:12,color:"#92400E",lineHeight:1.6}}>
                  💡 Choisissez l'opérateur correspondant à votre carte SIM pour effectuer le paiement directement sur le numéro du vendeur.
                </div>
              </div>
            )}

            {/* ÉTAPE 2a : Procédure MTN */}
            {checkStep === "mtn_procedure" && currentOrder && (
              <MomoProcedurePage
                method="mtn"
                order={currentOrder}
                phones={store.phones}
                waUrl={buildWaUrl(currentOrder)}
                onWaSent={() => setCheckStep("enter_code")}
                onBack={() => setCheckStep("momo_choice")}
              />
            )}

            {/* ÉTAPE 2b : Procédure Orange */}
            {checkStep === "orange_procedure" && currentOrder && (
              <MomoProcedurePage
                method="orange"
                order={currentOrder}
                phones={store.phones}
                waUrl={buildWaUrl(currentOrder)}
                onWaSent={() => setCheckStep("enter_code")}
                onBack={() => setCheckStep("momo_choice")}
              />
            )}

            {/* ÉTAPE 3 : Saisie du code */}
            {checkStep === "enter_code" && currentOrder && (
              <div className="page">
                <button className="page-back" onClick={() => setCheckStep(currentOrder.method==="mtn"?"mtn_procedure":"orange_procedure")}>
                  <div className="page-back-ico">←</div>
                  <div className="page-back-lbl">Entrer le code</div>
                </button>
                <div style={{textAlign:"center",marginBottom:22}}>
                  <div style={{fontSize:48,marginBottom:8}}>🔑</div>
                  <div style={{fontFamily:"'Playfair Display',serif",fontSize:20,fontWeight:700,color:C.brown}}>Code de validation</div>
                  <div style={{color:C.muted,fontSize:13,marginTop:6,lineHeight:1.5}}>
                    Entrez le code que le vendeur vous a envoyé sur WhatsApp pour valider votre reçu
                  </div>
                </div>

                <div style={{background:"#FFFBF0",border:"1px solid #FCD34D",borderRadius:16,padding:20,marginBottom:16}}>
                  <div style={{fontSize:12,fontWeight:700,color:"#92400E",marginBottom:10,textAlign:"center",textTransform:"uppercase",letterSpacing:1}}>
                    Code reçu par WhatsApp
                  </div>
                  <input
                    className={`code-input ${codeError?"err":""}`}
                    placeholder="XXXXXX"
                    maxLength={8}
                    value={codeInput}
                    onChange={e => { setCodeInput(e.target.value.toUpperCase()); setCodeError(false); }}
                  />
                  {codeError && <div style={{color:C.red,fontSize:12,fontWeight:700,marginTop:8,textAlign:"center"}}>❌ Code incorrect — vérifiez avec le vendeur</div>}
                </div>

                {/* Rappel WhatsApp si pas encore fait */}
                <a href={buildWaUrl(currentOrder)} target="_blank" rel="noopener noreferrer" style={{textDecoration:"none",display:"block",marginBottom:12}}>
                  <button className="btn wa-btn" style={{borderRadius:12}}>
                    💬 Recontacter le vendeur sur WhatsApp
                  </button>
                </a>

                <button className="btn btn-primary" disabled={codeInput.length < 4} onClick={validateCode}>
                  ✅ Valider mon reçu
                </button>
              </div>
            )}

            {/* ÉTAPE FINALE : Reçu */}
            {checkStep === "done" && currentOrder && (
              <ReceiptPage
                order={store.orders.find(o=>o.id===currentOrder.id) || currentOrder}
                onDone={() => { setCheckStep(null); setClientTab("orders"); }}
              />
            )}
          </>
        )}

        {/* ======================== VENDOR ======================== */}
        {view === "vendor" && (
          <>
            {!vendorAuth && (
              <div className="v-login">
                <div style={{fontSize:56,marginBottom:14}}>🔐</div>
                <div style={{fontFamily:"'Playfair Display',serif",fontSize:26,fontWeight:900,color:C.brown,marginBottom:6,textAlign:"center"}}>Espace Vendeur</div>
                <div style={{color:C.muted,fontSize:13,textAlign:"center",marginBottom:24}}>Connectez-vous pour gérer votre activité</div>
                <VendorLogin correctPwd={store.vendorPassword} onLogin={() => setVendorAuth(true)} />
              </div>
            )}

            {vendorAuth && vendorTab === "dashboard" && <VendorDashboard store={store} />}
            {vendorAuth && vendorTab === "menus" && (
              <VendorMenusView menus={store.menus}
                onAdd={() => setModal("menu")}
                onEdit={openEdit} onDelete={deleteMenu} />
            )}
            {vendorAuth && vendorTab === "orders" && (
              <VendorOrdersView orders={store.orders}
                onGenCode={vendorGenCode} onConfirm={vendorConfirm} />
            )}
            {vendorAuth && vendorTab === "settings" && (
              <VendorSettings store={store} showToast={showToast} onLogout={() => setVendorAuth(false)} />
            )}
          </>
        )}

        <div className="safe"/>
      </div>

      {/* CART PANEL */}
      {showCart && !checkStep && (
        <div className="cart-overlay" onClick={() => setShowCart(false)}>
          <div className="cart-panel" onClick={e => e.stopPropagation()}>
            <div className="cart-handle"/>
            <div className="cart-hdr">
              <div className="cart-title">🛒 Mon Panier</div>
              <button className="cart-clear" onClick={() => setCart({})}>Vider</button>
            </div>
            {cartCount === 0 ? (
              <div className="empty" style={{padding:"28px 20px"}}><div className="empty-ico">🛒</div><div style={{fontSize:13,color:C.muted}}>Votre panier est vide</div></div>
            ) : (
              <>
                {Object.entries(cart).map(([id,qty]) => {
                  const m = store.menus.find(m=>m.id===parseInt(id));
                  if (!m) return null;
                  return (
                    <div className="cart-item" key={id}>
                      <div style={{fontSize:26}}>{m.emoji}</div>
                      <div style={{flex:1}}>
                        <div style={{fontWeight:700,fontSize:14,color:C.brown}}>{m.name}</div>
                        <div style={{fontSize:13,color:C.muted,marginTop:2}}>{fmtPrice(m.price)} FCFA × {qty}</div>
                      </div>
                      <div className="qty-ctrl">
                        <button className="qty-btn" onClick={() => remFromCart(parseInt(id))}>−</button>
                        <span className="qty-n">{qty}</span>
                        <button className="qty-btn" onClick={() => addToCart(parseInt(id))}>+</button>
                      </div>
                    </div>
                  );
                })}
                <div className="cart-foot">
                  <div className="cart-total-row">
                    <div className="cart-total-lbl">Total à payer</div>
                    <div className="cart-total-amt">{fmtPrice(cartTotal)} <span>FCFA</span></div>
                  </div>
                  <button className="btn btn-primary" onClick={startCheckout}>Passer la commande 🚀</button>
                </div>
              </>
            )}
          </div>
        </div>
      )}

      {/* VENDOR MODAL */}
      {modal === "menu" && (
        <div className="modal-overlay" onClick={closeModal}>
          <div className="modal" onClick={e=>e.stopPropagation()}>
            <div className="modal-title">{editingMenu ? "✏️ Modifier le plat" : "🆕 Nouveau plat"}</div>
            {[
              {k:"emoji",l:"Emoji"},
              {k:"name",l:"Nom du plat"},
              {k:"desc",l:"Description"},
              {k:"price",l:"Prix (FCFA)",t:"number"},
            ].map(f => (
              <div key={f.k} className="inp-grp">
                <label className="inp-lbl">{f.l}</label>
                <input className="inp" type={f.t||"text"} value={menuForm[f.k]}
                  onChange={e=>setMenuForm(x=>({...x,[f.k]:e.target.value}))} />
              </div>
            ))}
            <div className="inp-grp">
              <label className="inp-lbl">Catégorie</label>
              <select className="inp" value={menuForm.category} onChange={e=>setMenuForm(x=>({...x,category:e.target.value}))}>
                {["Petit-déjeuner","Plat principal","Snacks","Boissons"].map(c=><option key={c}>{c}</option>)}
              </select>
            </div>
            <button className="btn btn-primary" onClick={saveMenu}>
              {editingMenu ? "Enregistrer — visible en temps réel ✅" : "Ajouter — visible en temps réel ✅"}
            </button>
            <button className="btn btn-secondary" onClick={closeModal}>Annuler</button>
          </div>
        </div>
      )}

      {toast && <div className="toast">{toast}</div>}
    </>
  );
}

// ============================================================
// MOMO PROCEDURE PAGE
// ============================================================
function MomoProcedurePage({ method, order, phones, waUrl, onWaSent, onBack }) {
  const isMTN = method === "mtn";
  const cls   = isMTN ? "mtn" : "orange";
  const name  = isMTN ? "MTN MoMo" : "Orange Money";
  const num   = isMTN ? phones.mtn : phones.orange;
  const ussd  = isMTN ? "*126#" : "#150*50#";
  const steps = [
    <>Composez <strong>{ussd}</strong> sur votre téléphone {isMTN?"MTN":"Orange"}</>,
    <>Choisissez <strong>« {isMTN?"Transfert d'argent":"Envoyer de l'argent"} »</strong></>,
    <>Entrez le numéro du vendeur : <span className="proc-num-highlight">{num}</span></>,
    <>Entrez le montant : <strong>{fmtPrice(order.total)} FCFA</strong></>,
    <>Confirmez avec votre <strong>PIN {name}</strong></>,
    <>Notez le <strong>message de confirmation</strong> reçu par SMS</>,
  ];

  return (
    <div className="page">
      <button className="page-back" onClick={onBack}>
        <div className="page-back-ico">←</div>
        <div className="page-back-lbl">Paiement {name}</div>
      </button>

      {/* Badge montant */}
      <div className="amount-badge">
        <div>
          <div className="amount-lbl">Montant à payer</div>
          <div className="amount-val">{fmtPrice(order.total)} <span>FCFA</span></div>
        </div>
        <div style={{fontSize:28}}>{isMTN?"🟡":"🟠"}</div>
      </div>

      {/* Procédure */}
      <div className={`proc-box ${cls}`}>
        <div className={`proc-title ${cls}`}>📋 Procédure {name} — étape par étape</div>
        <div className="proc-steps">
          {steps.map((s, i) => (
            <div className="proc-step" key={i}>
              <div className={`proc-num ${cls}`}>{i+1}</div>
              <div className={`proc-txt ${cls}`}>{s}</div>
            </div>
          ))}
        </div>
      </div>

      {/* Numéro mis en évidence */}
      <div style={{background:"#fff",border:"2px solid #E8DDD0",borderRadius:14,padding:14,marginBottom:16,textAlign:"center"}}>
        <div style={{fontSize:12,color:C.muted,fontWeight:600,marginBottom:6}}>📞 Numéro de paiement</div>
        <div style={{fontFamily:"monospace",fontSize:26,fontWeight:900,color:C.brown,letterSpacing:3}}>{num}</div>
        <div style={{fontSize:11,color:C.muted,marginTop:4}}>{name} — La Cantine du 237</div>
      </div>

      {/* WhatsApp */}
      <div className="wa-box">
        <div className="wa-title">
          💬 Après avoir payé — Demandez votre code de validation
        </div>
        <div className="wa-desc">
          Une fois le paiement effectué, appuyez sur le bouton ci-dessous pour envoyer votre demande de validation au vendeur via WhatsApp.
          Le vendeur vérifiera votre transaction et vous enverra un <strong>code de validation</strong> pour confirmer votre reçu.
        </div>
        <a href={waUrl} target="_blank" rel="noopener noreferrer" style={{textDecoration:"none"}}>
          <button className="wa-btn" onClick={onWaSent}>
            💬 J'ai payé — Demander le code sur WhatsApp
          </button>
        </a>
      </div>

      {/* Service client */}
      <div style={{background:"#fff",border:"1px solid #E8DDD0",borderRadius:12,padding:12,marginBottom:14,display:"flex",gap:10,alignItems:"center"}}>
        <span style={{fontSize:22}}>📞</span>
        <div>
          <div style={{fontWeight:700,fontSize:13,color:C.brown}}>Service client</div>
          <div style={{fontSize:12,color:C.muted}}>
            MTN : <strong style={{color:C.brown}}>{phones.mtn}</strong> &nbsp;•&nbsp;
            Orange : <strong style={{color:C.brown}}>{phones.orange}</strong>
          </div>
        </div>
      </div>

      <button className="btn btn-secondary" onClick={onWaSent}>
        J'ai déjà envoyé le message — Entrer le code →
      </button>
    </div>
  );
}

// ============================================================
// RECEIPT PAGE
// ============================================================
function ReceiptPage({ order, onDone }) {
  const methodLabel = order.method==="mtn" ? "🟡 MTN MoMo" : order.method==="orange" ? "🟠 Orange Money" : "💵 Espèces";
  return (
    <div className="page">
      <div style={{textAlign:"center",marginBottom:16}}>
        <div style={{fontSize:52,marginBottom:8}}>{order.status==="paid"?"✅":"📦"}</div>
        <div style={{fontFamily:"'Playfair Display',serif",fontSize:20,fontWeight:700,color:C.brown}}>
          {order.status==="paid" ? "Reçu validé !" : "Commande enregistrée !"}
        </div>
        {order.status !== "paid" && <div style={{fontSize:13,color:C.muted,marginTop:5}}>Payez en espèces à la livraison</div>}
      </div>
      <div className="receipt">
        <div style={{fontSize:26,textAlign:"center"}}>🍽️</div>
        <div className="receipt-brand">La Cantine du 237</div>
        <div className="receipt-sub">Reçu officiel</div>
        <hr className="r-divider"/>
        <div className="r-row"><label>N° Commande</label><span style={{fontWeight:800}}>#{order.id}</span></div>
        <div className="r-row"><label>Heure</label><span>{fmtTime(order.time)}</span></div>
        <div className="r-row"><label>Paiement</label><span>{methodLabel}</span></div>
        <hr className="r-divider"/>
        {order.items.map((item,i) => (
          <div className="r-row" key={i}>
            <label>{item.emoji} {item.name} ×{item.qty}</label>
            <span>{fmtPrice(item.price*item.qty)} FCFA</span>
          </div>
        ))}
        <hr className="r-divider"/>
        <div className="r-row total"><label>TOTAL</label><span>{fmtPrice(order.total)} FCFA</span></div>
        <div className={`r-status ${order.status!=="paid"?"pending":""}`}>
          {order.status==="paid" ? "✅ Paiement confirmé par le vendeur" : "💵 Paiement à la livraison"}
        </div>
      </div>
      <button className="btn btn-primary" onClick={onDone}>Voir mes commandes 📋</button>
    </div>
  );
}

// ============================================================
// VENDOR COMPONENTS
// ============================================================
function VendorLogin({ correctPwd, onLogin }) {
  const [pwd, setPwd] = useState("");
  const [err, setErr] = useState(false);
  const try_ = () => { if(pwd===correctPwd) onLogin(); else { setErr(true); setTimeout(()=>setErr(false),2000); }};
  return (
    <div style={{width:"100%"}}>
      <div className="inp-grp">
        <label className="inp-lbl">Mot de passe</label>
        <input className="inp" type="password" placeholder="••••••••" value={pwd}
          style={err?{borderColor:C.red}:{}}
          onChange={e=>setPwd(e.target.value)} onKeyDown={e=>e.key==="Enter"&&try_()} />
        {err && <div style={{color:C.red,fontSize:12,fontWeight:700,marginTop:5}}>❌ Mot de passe incorrect</div>}
      </div>
      <button className="btn btn-primary" onClick={try_}>Connexion →</button>
      <div style={{marginTop:12,fontSize:12,color:C.muted,textAlign:"center"}}>Défaut : <strong>cantine237</strong></div>
    </div>
  );
}

function VendorDashboard({ store }) {
  const paid    = store.orders.filter(o=>o.status==="paid");
  const awaiting= store.orders.filter(o=>o.status==="awaiting"||o.status==="code_sent");
  const revenue = paid.reduce((s,o)=>s+o.total, 0);
  return (
    <div className="sec">
      <div style={{display:"flex",alignItems:"center",gap:8,marginBottom:14}}>
        <div className="sec-title">Tableau de bord</div>
        <div style={{fontSize:11,color:"#22C55E",fontWeight:700,display:"flex",alignItems:"center",gap:4}}>
          <span className="rt-dot"/>TEMPS RÉEL
        </div>
      </div>
      <div className="stats-grid">
        {[
          {ico:"📦",lbl:"Commandes",val:store.orders.length},
          {ico:"💰",lbl:"Revenus FCFA",val:fmtPrice(revenue)},
          {ico:"✅",lbl:"Confirmées",val:paid.length},
          {ico:"⏳",lbl:"En attente",val:awaiting.length},
        ].map(s=>(
          <div className="stat-card" key={s.lbl}>
            <div className="stat-ico">{s.ico}</div>
            <div className="stat-lbl">{s.lbl}</div>
            <div className="stat-val">{s.val}</div>
          </div>
        ))}
      </div>
      <div className="sec-title" style={{marginBottom:12}}>Dernières commandes</div>
      {store.orders.length===0 && <div className="empty"><div className="empty-ico">📊</div><div style={{fontSize:13}}>Aucune commande</div></div>}
      {store.orders.slice(0,5).map(o=>(
        <div className="ord-card" key={o.id}>
          <div className="ord-hdr">
            <div className="ord-id">#{o.id}</div>
            <div className={`ord-status ${o.status==="paid"?"s-paid":o.status==="cash"?"s-cash":o.status==="code_sent"?"s-sent":"s-wait"}`}>
              {o.status==="paid"?"✅ Payé":o.status==="cash"?"💵 Espèces":o.status==="code_sent"?"🔑 Code envoyé":"⏳ En attente"}
            </div>
          </div>
          <div className="ord-items">{o.items.map(i=>`${i.emoji} ${i.name} ×${i.qty}`).join(" • ")}</div>
          <div className="ord-foot">
            <div className="ord-amt">{fmtPrice(o.total)} FCFA</div>
            <div className="ord-time">{fmtTime(o.time)}</div>
          </div>
        </div>
      ))}
    </div>
  );
}

function VendorMenusView({ menus, onAdd, onEdit, onDelete }) {
  return (
    <div className="sec">
      <div className="sec-hdr">
        <div className="sec-title">Gestion des plats</div>
        <button className="btn btn-primary" style={{width:"auto",padding:"8px 16px",fontSize:13}} onClick={onAdd}>+ Ajouter</button>
      </div>
      <div style={{background:"#F0FDF4",border:"1px solid #86EFAC",borderRadius:10,padding:"9px 13px",marginBottom:14,fontSize:12,color:"#065F46",display:"flex",alignItems:"center",gap:7}}>
        <span className="rt-dot"/>Toute modification est visible instantanément par les clients
      </div>
      {menus.map(m => (
        <div className="v-menu-item" key={m.id}>
          <div style={{fontSize:28}}>{m.emoji}</div>
          <div style={{flex:1}}>
            <div style={{fontWeight:700,fontSize:14,color:C.brown}}>{m.name}</div>
            <div style={{fontSize:13,color:C.forest,fontWeight:600,marginTop:2}}>{fmtPrice(m.price)} FCFA • {m.category}</div>
          </div>
          <div style={{display:"flex",gap:6}}>
            <button className="act-btn act-edit" onClick={() => onEdit(m)}>✏️</button>
            <button className="act-btn act-del"  onClick={() => onDelete(m.id)}>🗑️</button>
          </div>
        </div>
      ))}
    </div>
  );
}

function VendorOrdersView({ orders, onGenCode, onConfirm }) {
  const [copied, setCopied] = useState(null);
  const copy = (code, id) => {
    navigator.clipboard?.writeText(code).catch(()=>{});
    setCopied(id); setTimeout(()=>setCopied(null), 2000);
  };
  return (
    <div className="sec">
      <div className="sec-title" style={{marginBottom:14}}>Toutes les commandes</div>
      {orders.length===0 && <div className="empty"><div className="empty-ico">📋</div><div className="empty-title">Aucune commande</div></div>}
      {orders.map(o => {
        const isMoMo = o.method==="mtn"||o.method==="orange";
        const needsAction = isMoMo && (o.status==="awaiting"||o.status==="code_sent");
        return (
          <div className="ord-card" key={o.id}>
            <div className="ord-hdr">
              <div className="ord-id">#{o.id}</div>
              <div className={`ord-status ${o.status==="paid"?"s-paid":o.status==="cash"?"s-cash":o.status==="code_sent"?"s-sent":"s-wait"}`}>
                {o.status==="paid"?"✅ Payé":o.status==="cash"?"💵 Espèces":o.status==="code_sent"?"🔑 Code envoyé":"⏳ En attente"}
              </div>
            </div>
            <div style={{fontSize:12,color:C.muted,marginBottom:4}}>
              {o.method==="mtn"?"🟡 MTN MoMo":o.method==="orange"?"🟠 Orange Money":"💵 Espèces"}
            </div>
            <div className="ord-items">{o.items.map(i=>`${i.emoji} ${i.name} ×${i.qty}`).join(" • ")}</div>
            <div className="ord-foot">
              <div className="ord-amt">{fmtPrice(o.total)} FCFA</div>
              <div className="ord-time">{fmtTime(o.time)}</div>
            </div>

            {/* ACTION VENDEUR */}
            {needsAction && (
              <div style={{marginTop:12,borderTop:"1px dashed #E8DDD0",paddingTop:12}}>
                {!o.validationCode ? (
                  <>
                    <div style={{fontSize:12,color:"#92400E",background:"#FEF3C7",padding:"9px 12px",borderRadius:9,marginBottom:10,lineHeight:1.5}}>
                      📲 Le client a effectué le paiement {o.method==="mtn"?"MTN":"Orange"} et attend son code. Vérifiez la transaction sur votre téléphone, puis générez le code.
                    </div>
                    <button className="btn btn-primary" style={{fontSize:13,padding:"11px"}}
                      onClick={() => onGenCode(o.id)}>
                      🔑 Vérifier & Générer le code de validation
                    </button>
                  </>
                ) : (
                  <>
                    <div style={{fontSize:12,color:"#065F46",fontWeight:700,marginBottom:8}}>
                      ✅ Code généré — Copiez et envoyez au client sur WhatsApp :
                    </div>
                    <div className="code-display">
                      <div className="code-display-lbl">Code de validation</div>
                      <div className="code-display-val">{o.validationCode}</div>
                    </div>
                    <button className="btn btn-secondary" style={{marginBottom:8}}
                      onClick={() => copy(o.validationCode, o.id)}>
                      {copied===o.id ? "✅ Copié !" : "📋 Copier le code"}
                    </button>
                    <button className="btn btn-primary" style={{fontSize:13}}
                      onClick={() => onConfirm(o.id)}>
                      ✅ Marquer comme payé
                    </button>
                  </>
                )}
              </div>
            )}
          </div>
        );
      })}
    </div>
  );
}

function VendorSettings({ store, showToast, onLogout }) {
  const [pwd, setPwd]     = useState({ new:"", confirm:"" });
  const [ph, setPh]       = useState({ ...store.phones });

  const savePwd = () => {
    if (!pwd.new || pwd.new !== pwd.confirm) return;
    STORE.set(() => ({ vendorPassword: pwd.new }));
    setPwd({new:"",confirm:""});
    showToast("🔒 Mot de passe mis à jour — en temps réel");
  };
  const savePhones = () => {
    STORE.set(() => ({ phones: { mtn:ph.mtn, orange:ph.orange, wa_mtn:"237"+ph.mtn, wa_orange:"237"+ph.orange } }));
    showToast("📱 Numéros mis à jour — en temps réel");
  };

  return (
    <div className="sec">
      <div className="sec-title" style={{marginBottom:18}}>Paramètres</div>

      {/* RT indicator */}
      <div style={{background:"#F0FDF4",border:"1px solid #86EFAC",borderRadius:10,padding:"9px 13px",marginBottom:16,fontSize:12,color:"#065F46",display:"flex",alignItems:"center",gap:7}}>
        <span className="rt-dot"/>Toutes les modifications s'appliquent instantanément
      </div>

      {/* Numéros */}
      <div style={{background:"#fff",borderRadius:16,padding:18,marginBottom:14,boxShadow:"0 2px 12px rgba(61,31,0,.07)"}}>
        <div style={{fontWeight:800,fontSize:14,color:C.brown,marginBottom:14}}>📱 Numéros de paiement & WhatsApp</div>
        <div className="inp-grp">
          <label className="inp-lbl">🟡 Numéro MTN MoMo</label>
          <input className="inp" type="tel" placeholder="6XXXXXXXX" value={ph.mtn}
            onChange={e=>setPh(p=>({...p,mtn:e.target.value}))} />
        </div>
        <div className="inp-grp">
          <label className="inp-lbl">🟠 Numéro Orange Money</label>
          <input className="inp" type="tel" placeholder="6XXXXXXXX" value={ph.orange}
            onChange={e=>setPh(p=>({...p,orange:e.target.value}))} />
        </div>
        <div style={{background:"#F0FDF4",borderRadius:9,padding:10,marginBottom:12,fontSize:12,color:"#065F46",lineHeight:1.5}}>
          💬 Les clients seront automatiquement redirigés sur WhatsApp MTN ou Orange selon leur mode de paiement.
        </div>
        <button className="btn btn-primary" onClick={savePhones}>💾 Enregistrer les numéros</button>
      </div>

      {/* Mot de passe */}
      <div style={{background:"#fff",borderRadius:16,padding:18,marginBottom:14,boxShadow:"0 2px 12px rgba(61,31,0,.07)"}}>
        <div style={{fontWeight:800,fontSize:14,color:C.brown,marginBottom:14}}>🔒 Changer le mot de passe</div>
        <div className="inp-grp">
          <label className="inp-lbl">Nouveau mot de passe</label>
          <input className="inp" type="password" placeholder="Nouveau mot de passe"
            value={pwd.new} onChange={e=>setPwd(p=>({...p,new:e.target.value}))} />
        </div>
        <div className="inp-grp">
          <label className="inp-lbl">Confirmer</label>
          <input className="inp" type="password" placeholder="Confirmer"
            value={pwd.confirm} onChange={e=>setPwd(p=>({...p,confirm:e.target.value}))} />
        </div>
        <button className="btn btn-primary" disabled={!pwd.new||pwd.new!==pwd.confirm} onClick={savePwd}>
          Enregistrer le mot de passe
        </button>
      </div>

      <div style={{background:"#fff",borderRadius:16,padding:18,marginBottom:14,boxShadow:"0 2px 12px rgba(61,31,0,.07)"}}>
        <div style={{fontWeight:800,fontSize:14,color:C.brown,marginBottom:6}}>ℹ️ À propos</div>
        <div style={{fontSize:13,color:C.muted,lineHeight:1.8}}>
          <div>🍽️ <strong>La Cantine du 237</strong></div>
          <div>Version 2.0 — Architecture temps réel</div>
          <div>Fast-food camerounais 🇨🇲</div>
        </div>
      </div>

      <button className="btn btn-danger" onClick={onLogout}>Se déconnecter</button>
    </div>
  );
}
