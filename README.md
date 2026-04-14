[la-cancha-comidas.html](https://github.com/user-attachments/files/26729617/la-cancha-comidas.html)
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>La Cancha Comidas · Delivery</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Nunito:wght@400;600;700;800;900;1000&display=swap" rel="stylesheet">
<style>
:root{
  --red:#e21221;--red-dark:#b50e1a;--red-light:#fff0f1;--red-glow:rgba(226,18,33,0.25);
  --green:#00a650;--green-light:#e8f7ee;
  --yellow:#ffb800;--yellow-light:#fff8e1;
  --bg:#f0ede8;--white:#fff;--dark:#1a1a1a;
  --gray1:#f7f5f2;--gray2:#e5e1da;--gray3:#c4bfb5;--gray4:#8a8178;--gray5:#3d3830;
  --radius:14px;--radius-lg:20px;--radius-xl:28px;
  --shadow:0 2px 16px rgba(0,0,0,0.08);--shadow-lg:0 12px 40px rgba(0,0,0,0.18);--shadow-red:0 8px 24px rgba(226,18,33,0.3);
  --font-display:'Bebas Neue',cursive;
  --font-body:'Nunito',sans-serif;
}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent;}
html{scroll-behavior:smooth;}
body{font-family:var(--font-body);background:var(--bg);color:var(--dark);min-height:100vh;padding-bottom:72px;overflow-x:hidden;}
button{font-family:var(--font-body);cursor:pointer;border:none;outline:none;}
input,select,textarea{font-family:var(--font-body);outline:none;}
a{text-decoration:none;}

/* ── SPLASH ── */
#splash{position:fixed;inset:0;background:var(--dark);z-index:9999;display:flex;flex-direction:column;align-items:center;justify-content:center;transition:opacity .5s, visibility .5s;}
#splash.gone{opacity:0;visibility:hidden;pointer-events:none;}
.splash-logo{width:90px;height:90px;background:var(--red);border-radius:22px;display:flex;align-items:center;justify-content:center;font-size:3.2rem;margin-bottom:18px;box-shadow:var(--shadow-red);animation:pulse 1.8s ease infinite;}
.splash-title{font-family:var(--font-display);font-size:3rem;color:white;letter-spacing:3px;line-height:1;}
.splash-sub{font-size:.8rem;color:rgba(255,255,255,.4);font-weight:700;letter-spacing:4px;text-transform:uppercase;margin-top:6px;}
.splash-bar{width:120px;height:3px;background:rgba(255,255,255,.1);border-radius:2px;margin-top:28px;overflow:hidden;}
.splash-fill{height:100%;background:var(--red);border-radius:2px;animation:fillbar 1.4s ease forwards;}
@keyframes fillbar{from{width:0}to{width:100%}}
@keyframes pulse{0%,100%{box-shadow:0 0 0 0 var(--red-glow)}50%{box-shadow:0 0 0 14px transparent}}

/* ── AUTH ── */
#auth-screen{position:fixed;inset:0;background:var(--dark);z-index:8000;display:none;flex-direction:column;align-items:center;justify-content:center;padding:20px;overflow-y:auto;}
#auth-screen.on{display:flex;}
.auth-bg{position:absolute;inset:0;background:radial-gradient(ellipse at 20% 50%,rgba(226,18,33,.15) 0%,transparent 60%),radial-gradient(ellipse at 80% 50%,rgba(255,184,0,.08) 0%,transparent 60%);}
.auth-card{position:relative;background:rgba(255,255,255,.04);border:1px solid rgba(255,255,255,.08);backdrop-filter:blur(20px);border-radius:var(--radius-xl);width:100%;max-width:420px;overflow:hidden;animation:slideUp .5s ease;}
@keyframes slideUp{from{opacity:0;transform:translateY(24px)}to{opacity:1;transform:translateY(0)}}
.auth-top{background:var(--red);padding:30px 28px 26px;text-align:center;position:relative;overflow:hidden;}
.auth-top::before{content:'LA CANCHA';position:absolute;font-family:var(--font-display);font-size:8rem;color:rgba(0,0,0,.12);letter-spacing:3px;bottom:-10px;left:50%;transform:translateX(-50%);white-space:nowrap;}
.auth-logo{width:64px;height:64px;background:white;border-radius:16px;display:flex;align-items:center;justify-content:center;font-size:2rem;margin:0 auto 12px;box-shadow:0 4px 16px rgba(0,0,0,.2);position:relative;}
.auth-top h2{font-family:var(--font-display);color:white;font-size:2rem;letter-spacing:2px;position:relative;}
.auth-top p{color:rgba(255,255,255,.75);font-size:.8rem;font-weight:700;margin-top:4px;position:relative;}
.auth-body{padding:26px;}
.auth-tabs{display:flex;gap:4px;background:rgba(255,255,255,.06);border-radius:10px;padding:4px;margin-bottom:22px;}
.atab{flex:1;padding:8px;text-align:center;font-weight:800;font-size:.78rem;color:rgba(255,255,255,.4);border-radius:7px;cursor:pointer;transition:.2s;border:none;background:none;}
.atab.on{background:var(--red);color:white;box-shadow:var(--shadow-red);}
.afield{margin-bottom:13px;}
.afield label{display:block;font-size:.68rem;font-weight:800;color:rgba(255,255,255,.4);margin-bottom:5px;text-transform:uppercase;letter-spacing:.8px;}
.afield input{width:100%;padding:13px 15px;border:1.5px solid rgba(255,255,255,.1);border-radius:var(--radius);font-size:.9rem;color:white;background:rgba(255,255,255,.07);transition:.2s;}
.afield input::placeholder{color:rgba(255,255,255,.25);}
.afield input:focus{border-color:var(--red);background:rgba(255,255,255,.1);}
.auth-hint{font-size:.72rem;color:rgba(255,255,255,.3);text-align:center;margin-top:10px;font-weight:600;}
.auth-hint span{color:var(--red);cursor:pointer;font-weight:800;}

/* ── BTN ── */
.btn-primary{width:100%;padding:15px;background:var(--red);color:white;border-radius:var(--radius);font-size:.95rem;font-weight:900;transition:.15s;box-shadow:var(--shadow-red);letter-spacing:.5px;}
.btn-primary:hover{background:var(--red-dark);transform:translateY(-1px);}
.btn-primary:active{transform:scale(.98);}
.btn-ghost{width:100%;padding:12px;background:rgba(255,255,255,.06);color:rgba(255,255,255,.6);border-radius:var(--radius);font-size:.85rem;font-weight:700;transition:.15s;border:1px solid rgba(255,255,255,.1);}
.btn-ghost:hover{background:rgba(255,255,255,.1);color:white;}

/* ── HEADER ── */
#app-header{background:white;padding:0 16px;height:62px;display:none;align-items:center;justify-content:space-between;position:sticky;top:0;z-index:500;border-bottom:1.5px solid var(--gray2);box-shadow:0 2px 12px rgba(0,0,0,.06);}
.hbrand{display:flex;align-items:center;gap:10px;}
.hlogo{width:40px;height:40px;background:var(--red);border-radius:11px;display:flex;align-items:center;justify-content:center;font-size:1.3rem;box-shadow:0 3px 10px rgba(226,18,33,.3);}
.htitle{font-family:var(--font-display);font-size:1.35rem;letter-spacing:1.5px;line-height:1;color:var(--dark);}
.hsub{font-size:.6rem;color:var(--red);font-weight:800;letter-spacing:2px;text-transform:uppercase;}
.hright{display:flex;align-items:center;gap:8px;}
.cart-btn{position:relative;background:var(--red);color:white;border-radius:28px;padding:9px 18px;font-weight:900;font-size:.82rem;display:flex;align-items:center;gap:6px;box-shadow:0 3px 10px rgba(226,18,33,.3);transition:.15s;letter-spacing:.3px;}
.cart-btn:hover{transform:translateY(-1px);box-shadow:var(--shadow-red);}
.cbadge{position:absolute;top:-8px;right:-8px;background:var(--yellow);color:var(--dark);border-radius:50%;width:22px;height:22px;font-size:.65rem;font-weight:900;display:none;align-items:center;justify-content:center;border:2px solid white;}
.cbadge.on{display:flex;}

/* ── HERO ── */
.hero{margin:10px;background:var(--dark);border-radius:20px;padding:22px 20px;color:white;display:flex;justify-content:space-between;align-items:center;position:relative;overflow:hidden;min-height:110px;}
.hero::before{content:'';position:absolute;inset:0;background:linear-gradient(135deg,rgba(226,18,33,.6) 0%,transparent 60%);}
.hero::after{content:'LA CANCHA';font-family:var(--font-display);font-size:7rem;color:rgba(255,255,255,.04);position:absolute;right:-10px;bottom:-8px;letter-spacing:2px;line-height:1;}
.hero-l{position:relative;z-index:1;}
.hero-badge{background:var(--red);color:white;font-size:.62rem;font-weight:900;padding:3px 9px;border-radius:6px;display:inline-block;margin-bottom:8px;letter-spacing:.5px;text-transform:uppercase;}
.hero-t{font-family:var(--font-display);font-size:2.2rem;line-height:1.05;letter-spacing:1px;}
.hero-s{font-size:.75rem;color:rgba(255,255,255,.6);font-weight:700;margin-top:5px;}
.hero-r{position:relative;z-index:1;font-size:4rem;filter:drop-shadow(0 4px 12px rgba(0,0,0,.3));}

/* ── ADDR BAR ── */
.addr-bar{background:white;margin:0 10px 10px;border-radius:14px;padding:11px 15px;display:flex;align-items:center;gap:10px;box-shadow:var(--shadow);border:1.5px solid var(--gray2);}
.addr-pin{width:34px;height:34px;background:var(--red-light);border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:1rem;flex-shrink:0;}
.addr-lbl{font-size:.6rem;font-weight:800;color:var(--gray4);text-transform:uppercase;letter-spacing:.5px;}
.addr-val{font-size:.85rem;font-weight:800;color:var(--dark);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;max-width:200px;}
.addr-chg{font-size:.72rem;color:var(--red);font-weight:800;background:none;border:none;cursor:pointer;white-space:nowrap;flex-shrink:0;padding:4px 8px;background:var(--red-light);border-radius:7px;}

/* ── PROMO STRIP ── */
.promo-strip{display:flex;gap:8px;padding:0 10px 12px;overflow-x:auto;scrollbar-width:none;}
.promo-strip::-webkit-scrollbar{display:none;}
.promo-pill{flex-shrink:0;background:white;border-radius:12px;padding:10px 13px;display:flex;align-items:center;gap:8px;box-shadow:var(--shadow);border:1.5px solid var(--gray2);}
.promo-pill .pico{font-size:1.4rem;}
.promo-pill .ptxt{font-size:.72rem;font-weight:800;color:var(--dark);line-height:1.2;}
.promo-pill .psub{font-size:.62rem;color:var(--gray4);font-weight:600;}
.promo-pill.hot{border-color:var(--red);background:var(--red-light);}
.promo-pill.hot .ptxt{color:var(--red);}

/* ── CATS ── */
.sec-hdr{display:flex;align-items:center;justify-content:space-between;padding:0 14px 9px;}
.sec-title{font-family:var(--font-display);font-size:1.5rem;letter-spacing:1px;color:var(--dark);}
.sec-count{font-size:.72rem;color:var(--gray4);font-weight:700;}
.cats{display:flex;gap:8px;padding:0 10px 12px;overflow-x:auto;scrollbar-width:none;}
.cats::-webkit-scrollbar{display:none;}
.cpill{flex-shrink:0;background:white;border:2px solid var(--gray2);border-radius:28px;padding:8px 16px;font-size:.78rem;font-weight:800;color:var(--gray5);cursor:pointer;transition:.15s;white-space:nowrap;display:flex;align-items:center;gap:5px;}
.cpill:hover{border-color:var(--gray3);}
.cpill.on{background:var(--dark);border-color:var(--dark);color:white;}
.cpill .cico{font-size:.9rem;}

/* ── GRID ── */
.pgrid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;padding:0 10px 16px;}
@media(min-width:480px){.pgrid{grid-template-columns:repeat(2,1fr);}}
@media(min-width:640px){.pgrid{grid-template-columns:repeat(3,1fr);}}
@media(min-width:900px){.pgrid{grid-template-columns:repeat(4,1fr);}}

.pcard{background:white;border-radius:16px;overflow:hidden;box-shadow:var(--shadow);transition:transform .2s,box-shadow .2s;position:relative;}
.pcard:hover{transform:translateY(-3px);box-shadow:0 8px 24px rgba(0,0,0,.12);}
.pcard.out{opacity:.55;}
.pimg{position:relative;padding-top:68%;}
.pimg img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;}
.pimg-ph{position:absolute;inset:0;background:linear-gradient(135deg,var(--gray1),var(--gray2));display:flex;align-items:center;justify-content:center;font-size:3rem;}
.sbadge{position:absolute;top:8px;left:8px;padding:3px 8px;border-radius:7px;font-size:.58rem;font-weight:900;text-transform:uppercase;letter-spacing:.4px;}
.sin{background:var(--green);color:white;}
.sout{background:var(--dark);color:white;}
.pfav{position:absolute;top:8px;right:8px;width:28px;height:28px;background:rgba(255,255,255,.9);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:.85rem;cursor:pointer;border:none;backdrop-filter:blur(4px);}
.pinfo{padding:12px;}
.pcat-tag{font-size:.58rem;font-weight:900;color:var(--red);text-transform:uppercase;letter-spacing:.5px;margin-bottom:4px;}
.pname{font-size:.9rem;font-weight:900;line-height:1.25;margin-bottom:3px;color:var(--dark);}
.pdesc{font-size:.68rem;color:var(--gray4);line-height:1.35;margin-bottom:8px;overflow:hidden;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;}
.prow{display:flex;align-items:center;justify-content:space-between;gap:6px;}
.pprice{font-size:1.05rem;font-weight:900;color:var(--dark);}
.pprice span{font-size:.7rem;font-weight:700;color:var(--gray4);}
.add-btn{background:var(--red);color:white;border-radius:9px;padding:8px 12px;font-weight:900;font-size:.75rem;transition:.15s;white-space:nowrap;}
.add-btn:hover{background:var(--red-dark);}
.add-btn:disabled{background:var(--gray2);color:var(--gray4);cursor:not-allowed;}
.qty{display:flex;align-items:center;gap:5px;background:var(--red-light);border-radius:9px;padding:3px;}
.qbtn{width:28px;height:28px;background:var(--red);color:white;border-radius:7px;font-size:1rem;font-weight:900;display:flex;align-items:center;justify-content:center;transition:.1s;}
.qbtn:active{transform:scale(.9);}
.qnum{font-weight:900;font-size:.9rem;color:var(--red);min-width:18px;text-align:center;}

/* ── EMPTY ── */
.empty{text-align:center;padding:50px 20px;grid-column:1/-1;}
.empty .eico{font-size:3.5rem;margin-bottom:12px;}
.empty h3{font-family:var(--font-display);font-size:1.4rem;color:var(--gray5);letter-spacing:.5px;}
.empty p{font-size:.8rem;color:var(--gray4);margin-top:5px;font-weight:600;}

/* ── CART ── */
#cart-drawer{position:fixed;inset:0;z-index:3000;display:none;}
#cart-drawer.on{display:block;}
.cart-ov{position:absolute;inset:0;background:rgba(0,0,0,.55);backdrop-filter:blur(3px);}
.cart-panel{position:absolute;right:0;top:0;bottom:0;width:100%;max-width:440px;background:white;display:flex;flex-direction:column;animation:slideIn .28s ease;}
@keyframes slideIn{from{transform:translateX(100%)}to{transform:translateX(0)}}
.cart-hdr{padding:20px 18px 16px;border-bottom:1.5px solid var(--gray2);display:flex;align-items:center;justify-content:space-between;}
.cart-hdr h3{font-family:var(--font-display);font-size:1.6rem;letter-spacing:1px;}
.xbtn{width:36px;height:36px;background:var(--gray1);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:1rem;color:var(--gray4);cursor:pointer;border:none;transition:.15s;}
.xbtn:hover{background:var(--gray2);color:var(--dark);}
.cart-items{flex:1;overflow-y:auto;padding:14px;}
.citem{display:flex;gap:11px;padding:12px;background:var(--gray1);border-radius:var(--radius);margin-bottom:9px;align-items:center;border:1.5px solid var(--gray2);}
.citem-img{width:54px;height:54px;border-radius:10px;object-fit:cover;flex-shrink:0;background:var(--gray2);display:flex;align-items:center;justify-content:center;font-size:1.6rem;}
.citem-info{flex:1;min-width:0;}
.citem-name{font-weight:800;font-size:.85rem;color:var(--dark);}
.citem-price{font-size:.8rem;color:var(--red);font-weight:800;margin-top:2px;}
.citem-rm{color:var(--gray4);font-size:.68rem;background:none;border:none;cursor:pointer;margin-top:4px;font-weight:700;padding:2px 6px;border-radius:5px;transition:.1s;}
.citem-rm:hover{background:var(--red-light);color:var(--red);}
.cart-foot{padding:18px;border-top:1.5px solid var(--gray2);background:white;}
.drow{display:flex;justify-content:space-between;font-size:.78rem;color:var(--gray4);margin-bottom:5px;font-weight:600;}
.dfree{color:var(--green);font-weight:800;}
.trow{display:flex;justify-content:space-between;font-family:var(--font-display);font-size:1.5rem;letter-spacing:.5px;margin-bottom:14px;align-items:center;}
.trow-sub{font-size:.72rem;font-family:var(--font-body);font-weight:700;color:var(--gray4);}
.btn-order{width:100%;padding:16px;background:var(--red);color:white;border-radius:14px;font-size:.95rem;font-weight:900;transition:.15s;box-shadow:var(--shadow-red);letter-spacing:.5px;}
.btn-order:hover{background:var(--red-dark);transform:translateY(-1px);}
.wabtn{width:100%;padding:14px;background:#25d366;color:white;border-radius:14px;font-size:.85rem;font-weight:900;margin-top:9px;display:flex;align-items:center;justify-content:center;gap:8px;transition:.15s;letter-spacing:.3px;}
.wabtn:hover{background:#1aa854;}
.cart-empty{text-align:center;padding:40px 20px;}
.cart-empty .eico{font-size:3rem;margin-bottom:10px;}
.cart-empty h3{font-family:var(--font-display);font-size:1.4rem;color:var(--gray5);}
.cart-empty p{font-size:.8rem;color:var(--gray4);margin-top:5px;font-weight:600;}

/* ── OK ── */
#ok-screen{position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:7000;display:none;align-items:center;justify-content:center;padding:20px;backdrop-filter:blur(4px);}
#ok-screen.on{display:flex;}
.ok-card{background:white;border-radius:var(--radius-xl);padding:36px 26px;text-align:center;max-width:360px;width:100%;animation:scaleIn .3s ease;}
@keyframes scaleIn{from{opacity:0;transform:scale(.9)}to{opacity:1;transform:scale(1)}}
.ok-ico{width:80px;height:80px;background:var(--green-light);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:2.5rem;margin:0 auto 16px;animation:pop .5s .1s ease both;}
@keyframes pop{0%{transform:scale(0)}70%{transform:scale(1.15)}100%{transform:scale(1)}}
.ok-card h2{font-family:var(--font-display);font-size:2rem;letter-spacing:1px;margin-bottom:8px;}
.ok-card p{font-size:.83rem;color:var(--gray4);line-height:1.55;font-weight:600;}
.ok-steps{background:var(--green-light);border-radius:var(--radius);padding:14px 16px;margin:16px 0;text-align:left;}
.ok-step{font-size:.8rem;color:var(--green);font-weight:800;padding:4px 0;display:flex;align-items:center;gap:7px;}
.ok-step.dim{color:var(--gray4);}
.ok-id{font-size:.68rem;font-weight:800;color:var(--gray4);background:var(--gray1);border-radius:7px;padding:5px 10px;margin-bottom:12px;font-family:monospace;}
.btn-ok{width:100%;padding:13px;background:var(--red);color:white;border-radius:var(--radius);font-weight:900;margin-top:4px;font-size:.9rem;box-shadow:var(--shadow-red);}

/* ── ORDERS VIEW ── */
#orders-view{padding:10px;display:none;}
.otrack{background:white;border-radius:16px;padding:18px;margin-bottom:12px;box-shadow:var(--shadow);border:1.5px solid var(--gray2);}
.otrack-hdr{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:5px;}
.otrack-name{font-weight:900;font-size:.9rem;}
.otrack-id{font-size:.65rem;color:var(--gray4);font-weight:700;font-family:monospace;margin-top:2px;}
.otrack-total{font-family:var(--font-display);font-size:1.25rem;letter-spacing:.5px;color:var(--dark);}
.otrack-dtl{font-size:.75rem;color:var(--gray4);margin:6px 0 14px;font-weight:600;line-height:1.4;}
.tline{display:flex;align-items:flex-start;}
.tstep{flex:1;display:flex;flex-direction:column;align-items:center;gap:4px;position:relative;}
.tstep:not(:last-child)::after{content:'';position:absolute;top:15px;left:50%;width:100%;height:2px;background:var(--gray2);z-index:0;}
.tstep.done::after{background:var(--green);}
.tdot{width:30px;height:30px;border-radius:50%;background:var(--gray2);display:flex;align-items:center;justify-content:center;font-size:.8rem;z-index:1;position:relative;border:2px solid var(--gray2);}
.tstep.done .tdot{background:var(--green);border-color:var(--green);color:white;}
.tstep.act .tdot{background:var(--red);border-color:var(--red);color:white;box-shadow:0 0 0 4px rgba(226,18,33,.2);}
.tlbl{font-size:.55rem;font-weight:800;color:var(--gray4);text-align:center;line-height:1.2;}
.tstep.done .tlbl,.tstep.act .tlbl{color:var(--dark);}
.ostatus{font-size:.58rem;font-weight:900;padding:3px 8px;border-radius:7px;text-transform:uppercase;letter-spacing:.4px;white-space:nowrap;}
.snew{background:rgba(226,18,33,.1);color:var(--red);}
.sprep{background:rgba(255,184,0,.15);color:#a07800;}
.sready{background:var(--green-light);color:var(--green);}
.sdone{background:var(--gray1);color:var(--gray4);}

/* ── PERFIL ── */
#profile-view{padding:10px;display:none;}
.profile-card{background:white;border-radius:16px;padding:20px;margin-bottom:12px;box-shadow:var(--shadow);}
.profile-avatar{width:72px;height:72px;background:var(--red);border-radius:18px;display:flex;align-items:center;justify-content:center;font-size:2rem;margin-bottom:14px;box-shadow:var(--shadow-red);}
.profile-name{font-family:var(--font-display);font-size:1.8rem;letter-spacing:.5px;}
.profile-detail{display:flex;align-items:center;gap:7px;font-size:.8rem;color:var(--gray4);font-weight:700;margin-top:7px;}
.profile-detail .fico{font-size:1rem;}
.pfield-edit{width:100%;padding:12px 14px;border:2px solid var(--gray2);border-radius:var(--radius);font-size:.88rem;color:var(--dark);background:var(--gray1);transition:.15s;margin-bottom:10px;}
.pfield-edit:focus{border-color:var(--red);background:white;}
.profile-section{font-size:.65rem;font-weight:900;color:var(--gray4);text-transform:uppercase;letter-spacing:.8px;margin:16px 0 10px;padding-bottom:7px;border-bottom:1.5px solid var(--gray2);}
.badge-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-bottom:14px;}
.pbadge{background:var(--gray1);border-radius:12px;padding:12px 8px;text-align:center;border:1.5px solid var(--gray2);}
.pbadge .bico{font-size:1.5rem;margin-bottom:4px;}
.pbadge .bval{font-family:var(--font-display);font-size:1.4rem;color:var(--dark);}
.pbadge .blbl{font-size:.6rem;color:var(--gray4);font-weight:700;}
.btn-save-p{width:100%;padding:13px;background:var(--green);color:white;border-radius:var(--radius);font-weight:900;font-size:.88rem;transition:.15s;box-shadow:0 4px 12px rgba(0,166,80,.25);}
.btn-logout{width:100%;padding:12px;background:none;color:var(--gray4);border-radius:var(--radius);font-weight:800;font-size:.82rem;border:1.5px solid var(--gray2);margin-top:8px;transition:.15s;}
.btn-logout:hover{border-color:var(--red);color:var(--red);background:var(--red-light);}

/* ── ADMIN ── */
#admin-panel{background:var(--dark);color:white;margin:10px;border-radius:18px;overflow:hidden;display:none;border:2px solid rgba(255,255,255,.08);}
.adm-hdr{background:var(--red);padding:15px 18px;display:flex;align-items:center;justify-content:space-between;}
.adm-hdr-l{display:flex;align-items:center;gap:9px;}
.adm-hdr h3{font-family:var(--font-display);letter-spacing:1px;font-size:1.3rem;}
.adm-tog{background:rgba(255,255,255,.2);border:none;color:white;border-radius:7px;padding:6px 12px;font-size:.72rem;font-weight:800;cursor:pointer;}
.ping{display:inline-block;width:8px;height:8px;border-radius:50%;background:#4ade80;animation:blink 1.5s ease infinite;}
@keyframes blink{0%,100%{opacity:1}50%{opacity:.2}}
.adm-body{padding:18px;}
.adm-tabs{display:flex;gap:4px;background:rgba(255,255,255,.06);border-radius:10px;padding:4px;margin-bottom:18px;}
.atab2{flex:1;padding:8px;text-align:center;font-weight:800;font-size:.72rem;color:rgba(255,255,255,.35);border-radius:7px;cursor:pointer;transition:.2s;border:none;background:none;}
.atab2.on{background:rgba(255,255,255,.12);color:white;}
.adm-sec{display:none;}
.adm-sec.on{display:block;}
.adm-sec-title{font-size:.62rem;font-weight:800;color:var(--yellow);text-transform:uppercase;letter-spacing:.8px;margin-bottom:12px;padding-bottom:8px;border-bottom:1px solid rgba(255,255,255,.08);}
.ag2{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-bottom:8px;}
.ag3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;margin-bottom:8px;}
.ai{width:100%;padding:10px 12px;border-radius:10px;border:1.5px solid rgba(255,255,255,.1);background:rgba(255,255,255,.06);color:white;font-size:.82rem;transition:.15s;}
.ai::placeholder{color:rgba(255,255,255,.25);}
.ai:focus{border-color:var(--yellow);background:rgba(255,255,255,.09);}
.ai option{color:#111;background:white;}
.btn-green{width:100%;padding:12px;background:var(--green);color:white;border-radius:10px;font-weight:900;font-size:.82rem;box-shadow:0 3px 10px rgba(0,166,80,.3);letter-spacing:.3px;transition:.15s;}
.btn-green:hover{background:#008040;}
.slist{display:flex;flex-direction:column;gap:7px;max-height:300px;overflow-y:auto;}
.sitem{background:rgba(255,255,255,.06);border-radius:10px;padding:10px 13px;display:flex;align-items:center;gap:8px;border:1px solid rgba(255,255,255,.05);}
.sname{font-size:.8rem;font-weight:700;flex:1;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;}
.sstock-num{font-size:.72rem;color:rgba(255,255,255,.4);font-weight:700;margin-top:1px;}
.sctrl{display:flex;align-items:center;gap:5px;flex-shrink:0;}
.snum{font-weight:900;font-size:.85rem;min-width:24px;text-align:center;}
.sb{width:26px;height:26px;border-radius:7px;font-weight:900;font-size:.85rem;border:none;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:.1s;}
.sb:active{transform:scale(.9);}
.sb.p{background:var(--green);color:white;}
.sb.m{background:rgba(255,255,255,.12);color:white;}
.sb.d{background:rgba(226,18,33,.25);color:#ff9090;margin-left:4px;}
.olist{display:flex;flex-direction:column;gap:9px;max-height:380px;overflow-y:auto;}
.ocard{background:rgba(255,255,255,.06);border-radius:10px;padding:12px 14px;border:1px solid rgba(255,255,255,.06);}
.otop{display:flex;justify-content:space-between;align-items:center;margin-bottom:6px;}
.ostatus-a{font-size:.58rem;font-weight:900;padding:3px 8px;border-radius:6px;text-transform:uppercase;}
.snew-a{background:var(--red);color:white;}
.sprep-a{background:var(--yellow);color:#111;}
.sready-a{background:var(--green);color:white;}
.sdone-a{background:rgba(255,255,255,.1);color:rgba(255,255,255,.4);}
.oname{font-size:.82rem;font-weight:800;}
.odtl{font-size:.7rem;color:rgba(255,255,255,.45);margin-top:3px;line-height:1.4;}
.ototal{font-family:var(--font-display);font-size:1.1rem;color:var(--yellow);letter-spacing:.5px;}
.oacts{display:flex;gap:6px;margin-top:9px;}
.oabtn{flex:1;padding:6px;border-radius:8px;font-size:.7rem;font-weight:800;cursor:pointer;border:none;transition:.1s;letter-spacing:.2px;}
.oabtn:active{transform:scale(.97);}
.ab-prep{background:var(--yellow);color:#111;}
.ab-ready{background:var(--green);color:white;}
.ab-done{background:rgba(255,255,255,.1);color:rgba(255,255,255,.5);}
.adm-stats{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-bottom:16px;}
.astat{background:rgba(255,255,255,.06);border-radius:12px;padding:12px;text-align:center;border:1px solid rgba(255,255,255,.06);}
.astat-val{font-family:var(--font-display);font-size:1.6rem;letter-spacing:.5px;color:white;}
.astat-lbl{font-size:.6rem;color:rgba(255,255,255,.35);font-weight:700;text-transform:uppercase;letter-spacing:.5px;margin-top:2px;}

/* ── LOCK ── */
#lock-ov{position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:6000;display:none;align-items:center;justify-content:center;padding:20px;backdrop-filter:blur(4px);}
#lock-ov.on{display:flex;}
.lock-card{background:white;border-radius:var(--radius-xl);padding:30px 26px;max-width:360px;width:100%;text-align:center;animation:slideUp .25s ease;}
.lock-ico{font-size:2.5rem;margin-bottom:12px;}
.lock-card h3{font-family:var(--font-display);font-size:1.6rem;letter-spacing:.5px;margin-bottom:6px;}
.lock-card p{font-size:.8rem;color:var(--gray4);margin-bottom:20px;font-weight:600;}
.lock-input{width:100%;padding:14px;border:2px solid var(--gray2);border-radius:var(--radius);font-size:.95rem;margin-bottom:12px;text-align:center;letter-spacing:3px;transition:.15s;}
.lock-input:focus{border-color:var(--red);}

/* ── BOTTOM NAV ── */
#bnav{position:fixed;bottom:0;left:0;right:0;background:white;border-top:1.5px solid var(--gray2);display:none;height:64px;box-shadow:0 -4px 16px rgba(0,0,0,.07);}
.bnitems{display:flex;height:100%;}
.bni{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:2px;font-size:.58rem;font-weight:800;color:var(--gray4);cursor:pointer;transition:.15s;position:relative;}
.bni.on{color:var(--red);}
.bnico{font-size:1.3rem;line-height:1;transition:.2s;}
.bni.on .bnico{transform:scale(1.15);}
.bni-dot{position:absolute;top:8px;right:calc(50% - 16px);width:7px;height:7px;border-radius:50%;background:var(--red);display:none;}
.bni-dot.on{display:block;}

/* ── TOAST ── */
#toast{position:fixed;bottom:80px;left:50%;transform:translateX(-50%) translateY(16px);background:var(--dark);color:white;padding:11px 20px;border-radius:28px;font-size:.8rem;font-weight:800;opacity:0;transition:.28s;z-index:9000;white-space:nowrap;pointer-events:none;border:1px solid rgba(255,255,255,.1);}
#toast.on{opacity:1;transform:translateX(-50%) translateY(0);}

/* ── SEARCH ── */
.search-wrap{padding:0 10px 10px;}
.search-inp{width:100%;padding:12px 16px 12px 42px;border:2px solid var(--gray2);border-radius:28px;font-size:.88rem;color:var(--dark);background:white;transition:.2s;font-weight:700;}
.search-inp:focus{border-color:var(--red);outline:none;}
.search-wrap{position:relative;}
.search-ico{position:absolute;left:22px;top:50%;transform:translateY(-50%);font-size:1rem;pointer-events:none;}

/* Scrollbar */
::-webkit-scrollbar{width:4px;}
::-webkit-scrollbar-track{background:transparent;}
::-webkit-scrollbar-thumb{background:var(--gray3);border-radius:2px;}
</style>
</head>
<body>

<!-- SPLASH -->
<div id="splash">
  <div class="splash-logo">🏓</div>
  <div class="splash-title">LA CANCHA</div>
  <div class="splash-sub">COMIDAS &amp; DELIVERY</div>
  <div class="splash-bar"><div class="splash-fill"></div></div>
</div>

<!-- AUTH -->
<div id="auth-screen">
  <div class="auth-bg"></div>
  <div class="auth-card">
    <div class="auth-top">
      <div class="auth-logo">🏓</div>
      <h2>LA CANCHA</h2>
      <p>Comidas &amp; Delivery · Argentina 🇦🇷</p>
    </div>
    <div class="auth-body">
      <div class="auth-tabs">
        <button class="atab on" onclick="switchTab('reg')">Registro</button>
        <button class="atab" onclick="switchTab('login')">Ya tengo cuenta</button>
      </div>
      <!-- REGISTRO -->
      <div id="tab-reg">
        <div class="afield"><label>Nombre y apellido</label><input id="rn" placeholder="Ej: Juan Pérez" autocomplete="name"></div>
        <div class="afield"><label>Ciudad / Localidad</label><input id="rc" placeholder="Ej: Paraná, Entre Ríos"></div>
        <div class="afield"><label>Dirección completa</label><input id="ra" placeholder="Calle, número, barrio"></div>
        <div class="afield"><label>WhatsApp</label><input id="rp" type="tel" placeholder="Ej: 343 456-1234"></div>
        <button class="btn-primary" style="margin-top:6px;" onclick="registrar()">CREAR CUENTA Y VER MENÚ →</button>
        <p class="auth-hint">¿Ya tenés cuenta? <span onclick="switchTab('login')">Iniciá sesión</span></p>
      </div>
      <!-- LOGIN -->
      <div id="tab-login" style="display:none;">
        <div class="afield"><label>Nombre (como te registraste)</label><input id="ln" placeholder="Ej: Juan Pérez"></div>
        <button class="btn-primary" style="margin-top:6px;" onclick="loginSimple()">INGRESAR →</button>
        <p class="auth-hint">¿Primera vez? <span onclick="switchTab('reg')">Creá tu cuenta</span></p>
      </div>
    </div>
  </div>
</div>

<!-- LOCK -->
<div id="lock-ov">
  <div class="lock-card">
    <div class="lock-ico">🔐</div>
    <h3>Panel del Local</h3>
    <p>Ingresá la clave de acceso para gestionar el menú y los pedidos.</p>
    <input class="lock-input" type="password" id="akey" placeholder="• • • • • •" onkeydown="if(event.key==='Enter')unlock()">
    <button class="btn-primary" onclick="unlock()">DESBLOQUEAR</button>
    <button class="btn-ghost" style="margin-top:8px;background:var(--gray1);color:var(--gray5);" onclick="closeLock()">Cancelar</button>
  </div>
</div>

<!-- OK SCREEN -->
<div id="ok-screen">
  <div class="ok-card">
    <div class="ok-ico">✅</div>
    <h2>¡Pedido enviado!</h2>
    <div class="ok-id" id="ok-id">ORD-...</div>
    <p>Tu pedido fue recibido. Te avisamos por WhatsApp cuando esté en camino.</p>
    <div class="ok-steps">
      <div class="ok-step">✅ Pedido recibido</div>
      <div class="ok-step dim">🍳 En preparación...</div>
      <div class="ok-step dim">🚴 En camino...</div>
    </div>
    <button class="btn-ok" onclick="closeOk()">ACEPTAR</button>
  </div>
</div>

<div id="toast"></div>

<!-- HEADER -->
<header id="app-header">
  <div class="hbrand">
    <div class="hlogo">🏓</div>
    <div>
      <div class="htitle">LA CANCHA</div>
      <div class="hsub">COMIDAS &amp; DELIVERY</div>
    </div>
  </div>
  <div class="hright">
    <button class="cart-btn" onclick="openCart()">
      🛒 <span id="clbl">Mi pedido</span>
      <span class="cbadge" id="cbadge">0</span>
    </button>
  </div>
</header>

<!-- MAIN APP -->
<main id="main-app" style="display:none;">

  <!-- ADDR BAR -->
  <div class="addr-bar">
    <div class="addr-pin">📍</div>
    <div style="flex:1;min-width:0;">
      <div class="addr-lbl">Entregando en</div>
      <div class="addr-val" id="disp-addr">---</div>
    </div>
    <button class="addr-chg" onclick="cambiarDir()">✏️ Cambiar</button>
  </div>

  <!-- ADMIN PANEL -->
  <div id="admin-panel">
    <div class="adm-hdr">
      <div class="adm-hdr-l">
        <h3>🛠 PANEL</h3>
        <span class="ping"></span>
      </div>
      <button class="adm-tog" onclick="togAdm()">Minimizar</button>
    </div>
    <div class="adm-body" id="adm-body">
      <div class="adm-stats">
        <div class="astat"><div class="astat-val" id="stat-prods">0</div><div class="astat-lbl">Productos</div></div>
        <div class="astat"><div class="astat-val" id="stat-orders">0</div><div class="astat-lbl">Pedidos</div></div>
        <div class="astat"><div class="astat-val" id="stat-rev">$0</div><div class="astat-lbl">Facturado</div></div>
      </div>
      <div class="adm-tabs">
        <button class="atab2 on" onclick="switchAdmTab('add')">➕ Producto</button>
        <button class="atab2" onclick="switchAdmTab('stock')">📦 Stock</button>
        <button class="atab2" onclick="switchAdmTab('orders')">📋 Pedidos</button>
      </div>
      <!-- ADD PRODUCT -->
      <div class="adm-sec on" id="adm-add">
        <div class="adm-sec-title">Nuevo producto</div>
        <div class="ag2">
          <input class="ai" id="pn" placeholder="Nombre del plato">
          <input class="ai" id="pp" type="number" placeholder="Precio $">
        </div>
        <div class="ag3">
          <input class="ai" id="pst" type="number" placeholder="Stock" value="10">
          <select class="ai" id="pcat">
            <option>Destacados</option><option>Entradas</option><option>Principales</option>
            <option>Pizzas</option><option>Hamburguesas</option><option>Sandwiches</option>
            <option>Ensaladas</option><option>Bebidas</option><option>Postres</option><option>Combos</option>
          </select>
          <input class="ai" id="pem" placeholder="Emoji 🍕">
        </div>
        <input class="ai" id="pd" placeholder="Descripción breve" style="width:100%;margin-bottom:10px;">
        <label style="font-size:.68rem;color:rgba(255,255,255,.4);display:block;margin-bottom:6px;">📷 Foto del producto (opcional):</label>
        <input type="file" id="pf" accept="image/*" onchange="handleImg(this)" style="font-size:.72rem;color:rgba(255,255,255,.5);margin-bottom:12px;width:100%;">
        <button class="btn-green" onclick="saveProduct()">✅ PUBLICAR EN EL MENÚ</button>
      </div>
      <!-- STOCK -->
      <div class="adm-sec" id="adm-stock">
        <div class="adm-sec-title">Stock de productos</div>
        <div id="stock-list" class="slist"></div>
      </div>
      <!-- ORDERS -->
      <div class="adm-sec" id="adm-orders-sec">
        <div class="adm-sec-title">Pedidos <span id="ocnt" style="color:var(--yellow)"></span></div>
        <div id="adm-orders" class="olist"></div>
      </div>
    </div>
  </div>

  <!-- HERO -->
  <div class="hero">
    <div class="hero-l">
      <div class="hero-badge">🔥 Delivery GRATIS hoy</div>
      <div class="hero-t">¡Pedí y<br>listo!</div>
      <div class="hero-s">Pedidos desde las 19 hs · Paraná y alrededores</div>
    </div>
    <div class="hero-r">🛵</div>
  </div>

  <!-- PROMOS -->
  <div class="promo-strip" id="promo-strip">
    <div class="promo-pill hot"><div class="pico">🍕</div><div><div class="ptxt">2x1 en Pizzas</div><div class="psub">Solo hoy viernes</div></div></div>
    <div class="promo-pill"><div class="pico">🎉</div><div><div class="ptxt">Combo Familiar</div><div class="psub">Ahorrás $1800</div></div></div>
    <div class="promo-pill"><div class="pico">🥤</div><div><div class="ptxt">Bebida gratis</div><div class="psub">En pedidos +$5000</div></div></div>
    <div class="promo-pill"><div class="pico">⚡</div><div><div class="ptxt">Entrega 30 min</div><div class="psub">Zona centro</div></div></div>
  </div>

  <!-- SEARCH -->
  <div class="search-wrap">
    <span class="search-ico">🔍</span>
    <input class="search-inp" id="search-inp" placeholder="Buscar en el menú..." oninput="buscar(this.value)">
  </div>

  <!-- CATS -->
  <div class="cats" id="catbar"></div>

  <!-- PRODUCTS -->
  <div class="sec-hdr">
    <div class="sec-title" id="sec-lbl">TODO EL MENÚ</div>
    <div class="sec-count" id="sec-count"></div>
  </div>
  <div class="pgrid" id="pgrid"></div>
  <div style="height:10px;"></div>
</main>

<!-- ORDERS VIEW -->
<div id="orders-view">
  <div class="sec-hdr" style="padding-top:14px;">
    <div class="sec-title">MIS PEDIDOS</div>
  </div>
  <div id="my-orders"></div>
</div>

<!-- PROFILE VIEW -->
<div id="profile-view">
  <div class="sec-hdr" style="padding-top:14px;">
    <div class="sec-title">MI PERFIL</div>
  </div>
  <div class="profile-card">
    <div class="profile-avatar">👤</div>
    <div class="profile-name" id="p-name-display">---</div>
    <div class="profile-detail"><span class="fico">📍</span><span id="p-addr-display">---</span></div>
    <div class="profile-detail"><span class="fico">📱</span><span id="p-phone-display">---</span></div>

    <div class="profile-section">Estadísticas</div>
    <div class="badge-grid">
      <div class="pbadge"><div class="bico">🛵</div><div class="bval" id="ps-orders">0</div><div class="blbl">Pedidos</div></div>
      <div class="pbadge"><div class="bico">💰</div><div class="bval" id="ps-spent">$0</div><div class="blbl">Gastado</div></div>
      <div class="pbadge"><div class="bico">❤️</div><div class="bval" id="ps-fav">0</div><div class="blbl">Favoritos</div></div>
    </div>

    <div class="profile-section">Editar datos</div>
    <input class="pfield-edit" id="edit-name" placeholder="Nombre y apellido">
    <input class="pfield-edit" id="edit-city" placeholder="Ciudad / Localidad">
    <input class="pfield-edit" id="edit-addr" placeholder="Dirección">
    <input class="pfield-edit" id="edit-phone" placeholder="WhatsApp" type="tel">
    <button class="btn-save-p" onclick="savePerfil()">GUARDAR CAMBIOS</button>
    <button class="btn-logout" onclick="logout()">Cerrar sesión</button>
  </div>
</div>

<!-- CART -->
<div id="cart-drawer">
  <div class="cart-ov" onclick="closeCart()"></div>
  <div class="cart-panel">
    <div class="cart-hdr">
      <h3>MI PEDIDO</h3>
      <button class="xbtn" onclick="closeCart()">✕</button>
    </div>
    <div class="cart-items" id="citems"></div>
    <div class="cart-foot" id="cart-foot" style="display:none;">
      <div class="drow"><span>Envío estimado</span><span class="dfree">GRATIS hoy 🎉</span></div>
      <div class="drow"><span>Subtotal (<span id="cart-qty">0</span> items)</span><span id="cart-sub">$0</span></div>
      <div class="trow"><span>TOTAL</span><span id="ctotal">$0</span></div>
      <button class="btn-order" onclick="confirmOrder()">CONFIRMAR PEDIDO →</button>
      <button class="wabtn" onclick="sendWA()">📱 Pedir por WhatsApp</button>
    </div>
  </div>
</div>

<!-- BOTTOM NAV -->
<nav id="bnav">
  <div class="bnitems">
    <div class="bni on" onclick="showView('menu')"><div class="bnico">🍽️</div><span>Menú</span></div>
    <div class="bni" onclick="showView('orders')">
      <div class="bnico">📋</div><span>Pedidos</span>
      <div class="bni-dot" id="orders-dot"></div>
    </div>
    <div class="bni" onclick="showView('perfil')"><div class="bnico">👤</div><span>Perfil</span></div>
    <div class="bni" id="adm-nav" onclick="showLock()" style="display:none"><div class="bnico">🛠️</div><span>Panel</span></div>
  </div>
</nav>

<script>
var prods=[], orders=[], cart=[], user=null, activeCat='Todos', admOk=false, admOpen=true, curImg='', searchQ='', favs=[];
var AKEY='comidascancha2026';
var WANUM='5493430000000'; // ← CAMBIAR POR EL WA DEL LOCAL
var DB_P='lc_prods_v4', DB_O='lc_orders_v4', DB_U='lc_user_v4', DB_F='lc_favs_v1';
var CAT_ICONS={'Todos':'🍽️','Destacados':'⭐','Entradas':'🍟','Principales':'🍖','Pizzas':'🍕','Hamburguesas':'🍔','Sandwiches':'🥪','Ensaladas':'🥗','Bebidas':'🥤','Postres':'🍮','Combos':'🎉'};

var DEMO=[
  {id:'d1',name:'Pizza Mozzarella',price:3200,stock:8,cat:'Pizzas',desc:'Salsa, mozzarella y orégano',emoji:'🍕',img:''},
  {id:'d2',name:'Milanesa Napolitana',price:4500,stock:5,cat:'Principales',desc:'Con jamón, mozzarella y salsa',emoji:'🍖',img:''},
  {id:'d3',name:'Hamburguesa Clásica',price:3800,stock:10,cat:'Hamburguesas',desc:'200g de carne, lechuga, tomate y cheddar',emoji:'🍔',img:''},
  {id:'d4',name:'Combo Familiar',price:8900,stock:4,cat:'Combos',desc:'2 pizzas grandes + 2 bebidas 500ml',emoji:'🎉',img:''},
  {id:'d5',name:'Ensalada César',price:2400,stock:6,cat:'Ensaladas',desc:'Pollo grillado, croutones y parmesano',emoji:'🥗',img:''},
  {id:'d6',name:'Coca-Cola 500ml',price:900,stock:20,cat:'Bebidas',desc:'Bien fría 🧊',emoji:'🥤',img:''},
  {id:'d7',name:'Papas Fritas',price:1600,stock:12,cat:'Entradas',desc:'Crocantes con ketchup y mayo',emoji:'🍟',img:''},
  {id:'d8',name:'Tiramisú',price:1800,stock:3,cat:'Postres',desc:'Receta italiana, mascarpone y café',emoji:'🍮',img:''}
];

// ── INIT ──
function init(){
  try{
    var sp=localStorage.getItem(DB_P), so=localStorage.getItem(DB_O), su=localStorage.getItem(DB_U), sf=localStorage.getItem(DB_F);
    prods = sp ? JSON.parse(sp) : DEMO;
    orders = so ? JSON.parse(so) : [];
    favs = sf ? JSON.parse(sf) : [];
    if(!sp) save(DB_P,prods);
    window.addEventListener('storage',function(e){
      if(e.key===DB_P&&e.newValue){prods=JSON.parse(e.newValue);renderProds();renderStock();}
      if(e.key===DB_O&&e.newValue){orders=JSON.parse(e.newValue);renderAdmOrders();renderMyOrders();updOrdersDot();}
    });
    setTimeout(function(){
      document.getElementById('splash').classList.add('gone');
      if(su){ user=JSON.parse(su); showApp(); }
      else { document.getElementById('auth-screen').classList.add('on'); }
    },1500);
  }catch(e){
    prods=DEMO; orders=[];
    setTimeout(function(){ document.getElementById('splash').classList.add('gone'); document.getElementById('auth-screen').classList.add('on'); },1500);
  }
}

function save(k,v){ try{ localStorage.setItem(k,JSON.stringify(v)); }catch(e){} }

// ── AUTH ──
function switchTab(t){
  document.getElementById('tab-reg').style.display=t==='reg'?'block':'none';
  document.getElementById('tab-login').style.display=t==='login'?'block':'none';
  document.querySelectorAll('.atab').forEach(function(el,i){ el.classList.toggle('on',i===(t==='reg'?0:1)); });
}
function registrar(){
  var n=g('rn'),c=g('rc'),a=g('ra'),p=g('rp');
  if(!n||!c||!a){ toast('Completá nombre, ciudad y dirección 📍'); return; }
  user={name:n,city:c,address:a,phone:p,ts:Date.now()};
  save(DB_U,user); document.getElementById('auth-screen').classList.remove('on'); showApp();
}
function loginSimple(){
  var n=g('ln');
  if(!n){ toast('Ingresá tu nombre'); return; }
  var saved=localStorage.getItem(DB_U);
  if(saved){ var u=JSON.parse(saved); if(u.name.toLowerCase()===n.toLowerCase()){ user=u; save(DB_U,user); document.getElementById('auth-screen').classList.remove('on'); showApp(); return; } }
  toast('No encontramos esa cuenta. ¿Primera vez? Usá Registro.'); 
}
function logout(){
  if(!confirm('¿Cerrar sesión?')) return;
  localStorage.removeItem(DB_U); user=null;
  document.getElementById('app-header').style.display='none';
  document.getElementById('main-app').style.display='none';
  document.getElementById('bnav').style.display='none';
  document.getElementById('orders-view').style.display='none';
  document.getElementById('profile-view').style.display='none';
  document.getElementById('auth-screen').classList.add('on');
  cart=[];
}

function showApp(){
  document.getElementById('app-header').style.display='flex';
  document.getElementById('main-app').style.display='block';
  document.getElementById('bnav').style.display='block';
  document.getElementById('adm-nav').style.display='flex';
  document.getElementById('disp-addr').textContent=user.address+', '+user.city;
  renderCats(); renderProds(); renderAdmOrders(); updateStats();
  updOrdersDot();
}

// ── CAMBIAR DIR ──
function cambiarDir(){
  var nd=prompt('Nueva dirección:',user.address);
  if(nd){ user.address=nd.trim(); save(DB_U,user); document.getElementById('disp-addr').textContent=user.address+', '+user.city; toast('Dirección actualizada 📍'); }
}

// ── ADMIN LOCK ──
function showLock(){
  if(admOk){ showAdminPanel(); return; }
  document.getElementById('lock-ov').classList.add('on');
  setTimeout(function(){ document.getElementById('akey').focus(); },80);
}
function closeLock(){ document.getElementById('lock-ov').classList.remove('on'); document.getElementById('akey').value=''; }
function unlock(){
  if(document.getElementById('akey').value===AKEY){ admOk=true; closeLock(); showAdminPanel(); toast('Panel desbloqueado ✅'); renderStock(); renderAdmOrders(); updateStats(); }
  else{ toast('Clave incorrecta ❌'); document.getElementById('akey').value=''; document.getElementById('akey').focus(); }
}
function showAdminPanel(){ document.getElementById('admin-panel').style.display='block'; document.getElementById('admin-panel').scrollIntoView({behavior:'smooth'}); }
function togAdm(){ admOpen=!admOpen; document.getElementById('adm-body').style.display=admOpen?'block':'none'; document.querySelector('.adm-tog').textContent=admOpen?'Minimizar':'Expandir'; }
function switchAdmTab(t){
  document.querySelectorAll('.adm-sec').forEach(function(el){el.classList.remove('on');});
  document.querySelectorAll('.atab2').forEach(function(el){el.classList.remove('on');});
  document.getElementById('adm-'+t).classList.add('on');
  var ti=['add','stock','orders'].indexOf(t);
  document.querySelectorAll('.atab2')[ti].classList.add('on');
  if(t==='stock') renderStock();
  if(t==='orders') renderAdmOrders();
}
function updateStats(){
  document.getElementById('stat-prods').textContent=prods.length;
  document.getElementById('stat-orders').textContent=orders.length;
  var rev=orders.filter(function(o){return o.status==='delivered';}).reduce(function(s,o){return s+o.total;},0);
  document.getElementById('stat-rev').textContent='$'+fmtK(rev);
}
function fmtK(n){ return n>=1000?(n/1000).toFixed(1)+'k':n; }

// ── PRODUCTS ──
function handleImg(inp){ var r=new FileReader(); r.onloadend=function(){ curImg=r.result; }; if(inp.files[0]) r.readAsDataURL(inp.files[0]); }
function saveProduct(){
  var n=g('pn'),p=g('pp'),st=g('pst'),cat=g('pcat'),em=g('pem'),d=g('pd');
  if(!n||!p){ toast('Completá nombre y precio'); return; }
  prods.unshift({id:'p'+Date.now(),name:n,price:+p,stock:+st||10,cat:cat,emoji:em||'🍽️',desc:d,img:curImg,ts:Date.now()});
  save(DB_P,prods); curImg='';
  ['pn','pp','pd','pem'].forEach(function(id){document.getElementById(id).value='';});
  document.getElementById('pst').value='10'; document.getElementById('pf').value='';
  toast('¡Producto publicado! 🎉'); renderProds(); renderStock(); updateStats();
}

function buscar(q){ searchQ=q.toLowerCase(); renderProds(); }

function renderCats(){
  var cats=['Todos'];
  prods.forEach(function(p){ if(cats.indexOf(p.cat)===-1) cats.push(p.cat); });
  document.getElementById('catbar').innerHTML=cats.map(function(c){
    var ico=CAT_ICONS[c]||'🍽️';
    return '<button class="cpill'+(c===activeCat?' on':'')+'" onclick="filterCat(\''+c+'\')">'+'<span class="cico">'+ico+'</span> '+c+'</button>';
  }).join('');
}
function filterCat(c){
  activeCat=c; searchQ=''; document.getElementById('search-inp').value='';
  renderCats(); renderProds();
  document.getElementById('sec-lbl').textContent=c==='Todos'?'TODO EL MENÚ':c.toUpperCase();
}

function renderProds(){
  renderCats();
  var list = activeCat==='Todos' ? prods : prods.filter(function(p){ return p.cat===activeCat; });
  if(searchQ) list=list.filter(function(p){ return (p.name+p.desc+p.cat).toLowerCase().includes(searchQ); });
  document.getElementById('sec-count').textContent=list.length+' productos';
  var grid=document.getElementById('pgrid');
  if(!list.length){
    grid.innerHTML='<div class="empty"><div class="eico">🍽️</div><h3>Sin resultados</h3><p>'+(searchQ?'Probá con otra búsqueda':'El dueño del local cargará el menú pronto.')+'</p></div>';
    return;
  }
  grid.innerHTML=list.map(function(p){
    var out=p.stock<=0;
    var inC=cart.filter(function(c){return c.id===p.id;}).length;
    var isFav=favs.indexOf(p.id)!==-1;
    var imgH=p.img?'<img src="'+p.img+'" alt="'+p.name+'" loading="lazy">'
                  :'<div class="pimg-ph">'+(p.emoji||'🍽️')+'</div>';
    var btnH;
    if(out) btnH='<button class="add-btn" disabled>Sin stock</button>';
    else if(inC>0) btnH='<div class="qty"><button class="qbtn" onclick="remC(\''+p.id+'\')">−</button><span class="qnum">'+inC+'</span><button class="qbtn" onclick="addC(\''+p.id+'\')">+</button></div>';
    else btnH='<button class="add-btn" onclick="addC(\''+p.id+'\')">Agregar</button>';
    return '<div class="pcard'+(out?' out':'')+'"><div class="pimg">'+imgH
      +'<span class="sbadge '+(out?'sout':'sin')+'">'+(out?'Agotado':'Disponible')+'</span>'
      +'<button class="pfav" onclick="toggleFav(\''+p.id+'\')" title="Favorito">'+(isFav?'❤️':'🤍')+'</button>'
      +'</div><div class="pinfo">'
      +'<div class="pcat-tag">'+p.cat+'</div>'
      +'<div class="pname">'+p.name+'</div>'
      +'<div class="pdesc">'+(p.desc||'')+'</div>'
      +'<div class="prow"><div class="pprice">$'+fmt(p.price)+'</div>'+btnH+'</div>'
      +'</div></div>';
  }).join('');
}

// ── CART ──
function addC(id){
  var p=prods.find(function(x){return x.id===id;});
  if(!p||p.stock<=0) return;
  cart.push({id:p.id,name:p.name,price:p.price,emoji:p.emoji,img:p.img,cid:Date.now()+Math.random()});
  updBadge(); renderProds(); renderCartItems(); toast(p.emoji+' '+p.name+' agregado');
}
function remC(id){
  var i=cart.findIndex(function(c){return c.id===id;});
  if(i!==-1) cart.splice(i,1);
  updBadge(); renderProds(); renderCartItems();
}
function remCartItem(cid){
  cart=cart.filter(function(c){return c.cid!==cid;});
  updBadge(); renderProds(); renderCartItems();
}
function toggleFav(id){
  var i=favs.indexOf(id);
  if(i===-1) favs.push(id); else favs.splice(i,1);
  save(DB_F,favs); renderProds(); toast(i===-1?'❤️ Guardado en favoritos':'Quitado de favoritos');
}
function updBadge(){
  var n=cart.length, b=document.getElementById('cbadge');
  b.textContent=n; n>0?b.classList.add('on'):b.classList.remove('on');
  document.getElementById('clbl').textContent=n>0?'('+n+')':'Mi pedido';
}
function renderCartItems(){
  var el=document.getElementById('citems'), foot=document.getElementById('cart-foot');
  if(!cart.length){
    el.innerHTML='<div class="cart-empty"><div class="eico">🛒</div><h3>Pedido vacío</h3><p>Agregá productos del menú</p></div>';
    foot.style.display='none'; return;
  }
  foot.style.display='block';
  var grp={};
  cart.forEach(function(c){ if(!grp[c.id]) grp[c.id]={id:c.id,name:c.name,price:c.price,emoji:c.emoji,img:c.img,qty:0,cids:[]}; grp[c.id].qty++; grp[c.id].cids.push(c.cid); });
  el.innerHTML=Object.values(grp).map(function(g){
    var imgH=g.img?'<img class="citem-img" src="'+g.img+'" alt="'+g.name+'">'
                  :'<div class="citem-img">'+(g.emoji||'🍽️')+'</div>';
    return '<div class="citem">'+imgH+'<div class="citem-info"><div class="citem-name">'+g.name+'</div>'
      +'<div class="citem-price">$'+fmt(g.price)+' × '+g.qty+' = $'+fmt(g.price*g.qty)+'</div>'
      +'<button class="citem-rm" onclick="remCartItem('+g.cids[0]+')">✕ Quitar uno</button></div></div>';
  }).join('');
  var total=cart.reduce(function(s,c){return s+c.price;},0);
  document.getElementById('ctotal').textContent='$'+fmt(total);
  document.getElementById('cart-sub').textContent='$'+fmt(total);
  document.getElementById('cart-qty').textContent=cart.length;
}
function openCart(){ renderCartItems(); document.getElementById('cart-drawer').classList.add('on'); document.body.style.overflow='hidden'; }
function closeCart(){ document.getElementById('cart-drawer').classList.remove('on'); document.body.style.overflow=''; }

function grpCart(){ var g={}; cart.forEach(function(c){if(!g[c.id])g[c.id]={name:c.name,price:c.price,qty:0};g[c.id].qty++;}); return Object.values(g); }
function confirmOrder(){
  if(!cart.length){ toast('Agregá productos al pedido 🛒'); return; }
  var total=cart.reduce(function(s,c){return s+c.price;},0);
  var items=grpCart();
  var detail=items.map(function(i){return i.name+' x'+i.qty;}).join(', ');
  var ordId='ORD-'+Date.now();
  var ord={id:ordId,clientName:user.name,clientPhone:user.phone,address:user.address+', '+user.city,detail:detail,items:items,total:total,status:'new',ts:Date.now()};
  cart.forEach(function(ci){var p=prods.find(function(x){return x.id===ci.id;});if(p)p.stock=Math.max(0,p.stock-1);});
  save(DB_P,prods); orders.unshift(ord); save(DB_O,orders);
  cart=[]; updBadge(); closeCart(); renderProds(); renderAdmOrders(); renderMyOrders(); updateStats(); updOrdersDot();
  document.getElementById('ok-id').textContent=ordId;
  document.getElementById('ok-screen').classList.add('on');
}
function sendWA(){
  if(!cart.length){ toast('Agregá productos primero 🛒'); return; }
  var total=cart.reduce(function(s,c){return s+c.price;},0);
  var lines=grpCart().map(function(g){return '• '+g.name+' x'+g.qty+' → $'+fmt(g.price*g.qty);}).join('\n');
  var msg=encodeURIComponent('🏓 *Pedido - La Cancha Comidas*\n\n👤 '+user.name+'\n📍 '+user.address+', '+user.city+'\n📱 '+(user.phone||'-')+'\n\n*Detalle:*\n'+lines+'\n\n💰 *TOTAL: $'+fmt(total)+'*');
  window.open('https://wa.me/'+WANUM+'?text='+msg,'_blank');
}
function closeOk(){ document.getElementById('ok-screen').classList.remove('on'); }

// ── ADMIN ORDERS ──
var SL={new:'Nuevo',prep:'En preparación',ready:'Listo',delivered:'Entregado'};
var SC={new:'snew-a',prep:'sprep-a',ready:'sready-a',delivered:'sdone-a'};
function renderAdmOrders(){
  var el=document.getElementById('adm-orders'), cnt=document.getElementById('ocnt');
  var nw=orders.filter(function(o){return o.status==='new';}).length;
  cnt.textContent=nw>0?'· '+nw+' nuevo'+(nw>1?'s':''):'';
  updateStats();
  if(!orders.length){ el.innerHTML='<p style="font-size:.78rem;color:rgba(255,255,255,.3);text-align:center;padding:20px;">Sin pedidos aún.</p>'; return; }
  el.innerHTML=orders.slice(0,30).map(function(o){
    var acts='';
    if(o.status==='new') acts='<button class="oabtn ab-prep" onclick="setStatus(\''+o.id+'\',\'prep\')">En preparación</button>';
    else if(o.status==='prep') acts='<button class="oabtn ab-ready" onclick="setStatus(\''+o.id+'\',\'ready\')">Listo ✅</button>';
    else if(o.status==='ready') acts='<button class="oabtn ab-done" onclick="setStatus(\''+o.id+'\',\'delivered\')">Entregado 🚴</button>';
    else acts='<span style="font-size:.7rem;color:rgba(255,255,255,.3);">Completado ✓</span>';
    var waLink=o.clientPhone?'<a href="https://wa.me/54'+o.clientPhone.replace(/\D/g,'')+'" target="_blank" style="font-size:.7rem;color:#25d366;font-weight:900;">📱 WA</a>':'';
    var ts=new Date(o.ts).toLocaleTimeString('es-AR',{hour:'2-digit',minute:'2-digit'});
    return '<div class="ocard"><div class="otop"><span class="oname">'+o.clientName+'</span><span class="ostatus-a '+(SC[o.status]||'snew-a')+'">'+(SL[o.status]||'Nuevo')+'</span></div>'
      +'<div class="odtl">📍 '+o.address+'</div>'
      +'<div class="odtl">🍽️ '+o.detail+'</div>'
      +'<div style="display:flex;justify-content:space-between;margin-top:6px;align-items:center;">'
      +'<span class="ototal">$'+fmt(o.total)+'</span>'
      +'<span style="display:flex;gap:8px;align-items:center;">'+waLink+'<span style="font-size:.65rem;color:rgba(255,255,255,.3);">'+ts+'</span></span>'
      +'</div><div class="oacts">'+acts+'</div></div>';
  }).join('');
}
function setStatus(id,st){
  var o=orders.find(function(x){return x.id===id;});
  if(o){o.status=st;save(DB_O,orders);}
  renderAdmOrders(); renderMyOrders(); toast('Pedido → '+SL[st]);
}

// ── STOCK ──
function renderStock(){
  if(!admOk) return;
  var el=document.getElementById('stock-list');
  if(!prods.length){el.innerHTML='<p style="font-size:.78rem;color:rgba(255,255,255,.3);text-align:center;padding:20px;">Sin productos.</p>';return;}
  el.innerHTML=prods.map(function(p){
    var low=p.stock<=2&&p.stock>0;
    return '<div class="sitem"><div style="flex:1;min-width:0;"><div class="sname">'+(p.emoji||'🍽️')+' '+p.name+'</div>'
      +'<div class="sstock-num" style="color:'+(p.stock<=0?'#ff6b6b':low?'var(--yellow)':'rgba(255,255,255,.35)')+';">'
      +(p.stock<=0?'⚠ Sin stock':low?'⚠ Stock bajo: '+p.stock:'Stock: '+p.stock)+'</div></div>'
      +'<div class="sctrl"><button class="sb m" onclick="updSt(\''+p.id+'\',-1)">−</button>'
      +'<span class="snum">'+p.stock+'</span><button class="sb p" onclick="updSt(\''+p.id+'\',1)">+</button>'
      +'<button class="sb d" onclick="delProd(\''+p.id+'\')">🗑</button></div></div>';
  }).join('');
}
function updSt(id,d){
  var p=prods.find(function(x){return x.id===id;});
  if(p){p.stock=Math.max(0,p.stock+d);save(DB_P,prods);renderProds();renderStock();}
}
function delProd(id){
  if(!confirm('¿Eliminar este producto?')) return;
  prods=prods.filter(function(x){return x.id!==id;});
  save(DB_P,prods); renderProds(); renderStock(); toast('Eliminado'); updateStats();
}

// ── MY ORDERS ──
function updOrdersDot(){
  var mine=orders.filter(function(o){return o.clientName===user.name;});
  var active=mine.filter(function(o){return o.status!=='delivered';}).length;
  document.getElementById('orders-dot').classList.toggle('on',active>0);
}
var steps=['new','prep','ready','delivered'];
var sico=['📋','🍳','✅','🚴'];
var slbl=['Recibido','Prep.','Listo','En camino'];
var SLC={new:'snew',prep:'sprep',ready:'sready',delivered:'sdone'};
function renderMyOrders(){
  if(!user) return;
  var el=document.getElementById('my-orders');
  var mine=orders.filter(function(o){return o.clientName===user.name;});
  if(!mine.length){
    el.innerHTML='<div class="empty"><div class="eico">📋</div><h3>Sin pedidos</h3><p>Tus pedidos aparecerán aquí</p></div>';
    return;
  }
  el.innerHTML=mine.slice(0,8).map(function(o){
    var si=steps.indexOf(o.status);
    var tline=steps.map(function(s,i){
      var cls='tstep'+(i<si?' done':'')+(i===si?' act':'');
      return '<div class="'+cls+'"><div class="tdot">'+sico[i]+'</div><div class="tlbl">'+slbl[i]+'</div></div>';
    }).join('');
    var ts=new Date(o.ts).toLocaleDateString('es-AR',{day:'numeric',month:'short',hour:'2-digit',minute:'2-digit'});
    return '<div class="otrack">'
      +'<div class="otrack-hdr"><div><div class="otrack-name">'+o.clientName+'</div><div class="otrack-id">'+o.id+' · '+ts+'</div></div>'
      +'<div><div class="otrack-total">$'+fmt(o.total)+'</div><span class="ostatus '+(SLC[o.status]||'snew')+'">'+(SL[o.status]||'Nuevo')+'</span></div></div>'
      +'<div class="otrack-dtl">'+o.detail+'</div>'
      +'<div class="tline">'+tline+'</div></div>';
  }).join('');
}

// ── PERFIL ──
function loadPerfil(){
  if(!user) return;
  document.getElementById('p-name-display').textContent=user.name;
  document.getElementById('p-addr-display').textContent=user.address+', '+user.city;
  document.getElementById('p-phone-display').textContent=user.phone||'Sin teléfono';
  document.getElementById('edit-name').value=user.name||'';
  document.getElementById('edit-city').value=user.city||'';
  document.getElementById('edit-addr').value=user.address||'';
  document.getElementById('edit-phone').value=user.phone||'';
  var mine=orders.filter(function(o){return o.clientName===user.name;});
  var spent=mine.reduce(function(s,o){return s+o.total;},0);
  document.getElementById('ps-orders').textContent=mine.length;
  document.getElementById('ps-spent').textContent='$'+fmtK(spent);
  document.getElementById('ps-fav').textContent=favs.length;
}
function savePerfil(){
  var n=document.getElementById('edit-name').value.trim();
  var c=document.getElementById('edit-city').value.trim();
  var a=document.getElementById('edit-addr').value.trim();
  var p=document.getElementById('edit-phone').value.trim();
  if(!n||!c||!a){ toast('Completá todos los campos'); return; }
  user.name=n; user.city=c; user.address=a; user.phone=p;
  save(DB_U,user);
  document.getElementById('disp-addr').textContent=user.address+', '+user.city;
  toast('Perfil actualizado ✅'); loadPerfil();
}

// ── VIEWS ──
function showView(v){
  document.querySelectorAll('.bni').forEach(function(el){el.classList.remove('on');});
  document.getElementById('main-app').style.display='none';
  document.getElementById('orders-view').style.display='none';
  document.getElementById('profile-view').style.display='none';
  window.scrollTo(0,0);
  if(v==='menu'){ document.getElementById('main-app').style.display='block'; document.querySelectorAll('.bni')[0].classList.add('on'); }
  else if(v==='orders'){ document.getElementById('orders-view').style.display='block'; renderMyOrders(); document.querySelectorAll('.bni')[1].classList.add('on'); }
  else if(v==='perfil'){ document.getElementById('profile-view').style.display='block'; loadPerfil(); document.querySelectorAll('.bni')[2].classList.add('on'); }
}

// ── UTILS ──
function g(id){ return document.getElementById(id).value.trim(); }
function fmt(n){ return Number(n).toLocaleString('es-AR'); }
var _tt;
function toast(msg){ var el=document.getElementById('toast'); el.textContent=msg; el.classList.add('on'); clearTimeout(_tt); _tt=setTimeout(function(){el.classList.remove('on');},2200); }

init();
</script>
</body>
</html>
