<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Jeeb Wallet — جيب</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js"></script>
<style>
  *{margin:0;padding:0;box-sizing:border-box;font-family:'Cairo',sans-serif;-webkit-tap-highlight-color:transparent}
  body{background:#1a1a1a;min-height:100vh;display:flex;justify-content:center;align-items:center;padding:10px}
  .app{width:100%;max-width:400px;height:820px;background:#F7F8FA;border-radius:36px;overflow:hidden;position:relative;box-shadow:0 30px 80px rgba(0,0,0,.4);display:flex;flex-direction:column}

  /* === Splash === */
  #splash{position:absolute;inset:0;background:#F36F21;display:flex;flex-direction:column;justify-content:center;align-items:center;z-index:999;transition:opacity .6s}
  #splash.hide{opacity:0;pointer-events:none}
  .logo-box{width:150px;height:150px;background:#fff;border-radius:40px;display:flex;align-items:center;justify-content:center;margin-bottom:28px;box-shadow:0 20px 40px rgba(0,0,0,.2);animation:pop .8s cubic-bezier(.68,-.55,.27,1.55)}
  @keyframes pop{0%{transform:scale(0) rotate(-45deg)}100%{transform:scale(1) rotate(0)}}
  .logo-box svg{width:82px;height:82px}
  #splash h1{color:#fff;font-size:48px;font-weight:900;letter-spacing:2px}
  #splash .eng{color:rgba(255,255,255,.85);font-size:16px;letter-spacing:1.5px;margin-top:6px}
  #splash .version{position:absolute;bottom:30px;color:#fff;text-align:center}
  #splash .version .v{font-size:14px;font-weight:600;opacity:.95}
  #splash .version .c{font-size:12px;opacity:.7;margin-top:4px}

  /* === Screens === */
  .screen{display:none;height:100%;overflow-y:auto;flex-direction:column}
  .screen.active{display:flex;animation:fadeIn .3s}
  @keyframes fadeIn{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:translateY(0)}}

  /* === Home Header === */
  .header{background:#F36F21;padding:60px 20px 80px;color:#fff;display:flex;align-items:center;gap:12px;border-radius:0 0 30px 30px}
  .avatar{width:52px;height:52px;background:rgba(255,255,255,.25);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:22px;font-weight:900}
  .header .info{flex:1}
  .header .sub{font-size:13px;opacity:.8}
  .header .name{font-size:20px;font-weight:700}
  .header .hbtn{background:rgba(255,255,255,.2);border:none;color:#fff;width:40px;height:40px;border-radius:50%;font-size:17px;cursor:pointer;display:flex;align-items:center;justify-content:center}
  .header .hbtn:active{background:rgba(255,255,255,.4)}

  .content{padding:0 20px;transform:translateY(-55px);flex:1;padding-bottom:30px}
  .card{background:#fff;border-radius:20px;padding:22px;box-shadow:0 8px 24px rgba(0,0,0,.08)}
  .balance-label{color:#999;font-size:14px;display:flex;justify-content:space-between;align-items:center}
  .badge{background:rgba(243,111,33,.12);color:#F36F21;padding:4px 12px;border-radius:20px;font-size:11px;font-weight:700}
  .balance{font-size:32px;font-weight:900;color:#F36F21;margin:8px 0 20px}

  .actions{display:flex;justify-content:space-around}
  .action{display:flex;flex-direction:column;align-items:center;gap:6px;cursor:pointer;border:none;background:none;font-family:'Cairo',sans-serif}
  .action-icon{width:56px;height:56px;background:rgba(243,111,33,.12);border-radius:16px;display:flex;align-items:center;justify-content:center;font-size:22px;transition:transform .15s}
  .action:active .action-icon{transform:scale(.92);background:rgba(243,111,33,.25)}
  .action span{font-size:12px;color:#333;font-weight:600}

  .section-title{display:flex;justify-content:space-between;align-items:center;margin:24px 0 12px;font-size:17px;font-weight:700}
  .section-title a{color:#F36F21;font-size:13px;text-decoration:none;font-weight:600}

  .tx{background:#fff;border-radius:14px;padding:14px;margin-bottom:10px;display:flex;align-items:center;gap:12px}
  .tx .icon{width:42px;height:42px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:18px;flex-shrink:0}
  .tx .icon.in{background:rgba(34,197,94,.15);color:#16A34A}
  .tx .icon.out{background:rgba(239,68,68,.15);color:#DC2626}
  .tx .info{flex:1;overflow:hidden}
  .tx .title{font-weight:700;font-size:14px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .tx .ref{font-size:11px;color:#aaa;margin-top:2px}
  .tx .amount{font-weight:700;font-size:15px;flex-shrink:0}
  .tx .amount.in{color:#16A34A}
  .tx .amount.out{color:#DC2626}

  /* === Top Bar === */
  .top-bar{background:#F36F21;padding:20px;display:flex;align-items:center;gap:12px;position:sticky;top:0;z-index:10;color:#fff}
  .top-bar h2{flex:1;font-size:18px;font-weight:700}
  .back-btn{background:rgba(255,255,255,.2);border:none;color:#fff;font-size:20px;cursor:pointer;width:36px;height:36px;border-radius:50%;display:flex;align-items:center;justify-content:center}
  .back-btn:active{background:rgba(255,255,255,.4)}

  /* === Forms === */
  .form{padding:20px;display:flex;flex-direction:column;gap:14px;flex:1}
  .input-group label{display:block;font-size:13px;color:#666;margin-bottom:6px;font-weight:600}
  .input-group input{width:100%;padding:14px 16px;background:#fff;border:2px solid #E5E7EB;border-radius:14px;font-size:16px;font-family:'Cairo',sans-serif;transition:.2s}
  .input-group input:focus{outline:none;border-color:#F36F21}
  .hint{padding:14px;background:rgba(243,111,33,.1);color:#F36F21;border-radius:12px;font-size:14px;display:none;align-items:center;gap:10px;font-weight:600}
  .hint.show{display:flex}
  .hint .chi{font-size:18px}

  .btn{background:#F36F21;color:#fff;border:none;padding:16px;border-radius:14px;font-size:16px;font-weight:700;cursor:pointer;font-family:'Cairo',sans-serif;transition:.2s;display:flex;align-items:center;justify-content:center;gap:8px}
  .btn:active{transform:scale(.98);background:#D85A16}
  .btn:disabled{background:#ccc;cursor:not-allowed;transform:none}
  .btn-red{background:#EF4444}
  .btn-red:active{background:#DC2626}

  .summary{background:#fff;border-radius:14px;padding:16px;display:flex;flex-direction:column;gap:10px}
  .summary .row{display:flex;justify-content:space-between;font-size:14px;color:#666}
  .summary .row.total{border-top:1px solid #eee;padding-top:10px;color:#000;font-weight:700;font-size:16px}
  .summary .row.total span:last-child{color:#F36F21}

  /* === QR === */
  .qr-holder{background:#fff;padding:24px;border-radius:20px;display:flex;flex-direction:column;align-items:center;gap:12px;margin:20px;box-shadow:0 8px 20px rgba(0,0,0,.06)}
  #qrcode{display:flex;justify-content:center}

  /* === Profile tiles === */
  .tile{background:#fff;border-radius:14px;padding:16px;display:flex;align-items:center;gap:12px;margin-bottom:10px;font-size:14px}
  .tile .icon{width:36px;height:36px;background:rgba(243,111,33,.12);color:#F36F21;border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:18px}
  .tile .label{flex:1;color:#666}
  .tile .value{font-weight:700}

  /* === Modal === */
  .modal{position:fixed;inset:0;background:rgba(0,0,0,.5);display:none;justify-content:center;align-items:center;z-index:200;padding:20px;backdrop-filter:blur(4px)}
  .modal.show{display:flex;animation:fadeIn .2s}
  .modal-content{background:#fff;border-radius:24px;padding:30px;max-width:340px;width:100%;text-align:center;animation:slideUp .3s}
  @keyframes slideUp{from{transform:translateY(40px);opacity:0}to{transform:translateY(0);opacity:1}}
  .modal-content .check{font-size:70px;color:#22C55E;margin-bottom:12px}
  .modal-content h3{font-size:20px;margin-bottom:8px;color:#111}
  .modal-content .details{color:#666;font-size:13px;margin:16px 0;text-align:right;line-height:1.8}
  .modal-content .details .dl{display:flex;justify-content:space-between;padding:4px 0}
  .modal-content .details .dl span:last-child{font-weight:700;color:#333}
  .modal-content button{width:100%;margin-top:8px}

  /* === Toast === */
  .toast{position:fixed;bottom:30px;left:50%;transform:translateX(-50%) translateY(100px);background:#222;color:#fff;padding:14px 24px;border-radius:30px;font-size:14px;transition:.3s;z-index:999;pointer-events:none;box-shadow:0 10px 30px rgba(0,0,0,.3)}
  .toast.show{transform:translateX(-50%) translateY(0)}

  /* === Loading overlay === */
  .loading-overlay{position:fixed;inset:0;background:rgba(255,255,255,.9);display:none;justify-content:center;align-items:center;z-index:300}
  .loading-overlay.show{display:flex}
  .spinner{width:50px;height:50px;border:4px solid #E5E7EB;border-top-color:#F36F21;border-radius:50%;animation:spin 1s linear infinite}
  @keyframes spin{to{transform:rotate(360deg)}}
</style>
</head>
<body>

<div class="app" id="app">

  <!-- === Splash === -->
  <div id="splash">
    <div class="logo-box">
      <svg viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
        <rect x="15" y="30" width="70" height="55" rx="10" fill="#F36F21"/>
        <rect x="15" y="40" width="70" height="8" fill="#D85A16"/>
        <circle cx="72" cy="62" r="5" fill="#fff"/>
        <path d="M25 55h30" stroke="#fff" stroke-width="3" stroke-linecap="round" opacity=".7"/>
      </svg>
    </div>
    <h1>جيب</h1>
    <div class="eng">Jeeb Wallet</div>
    <div class="version">
      <div class="v">v1.0.0</div>
      <div class="c">© 2024 Jeeb</div>
    </div>
  </div>

  <!-- === Home === -->
  <div class="screen" id="home">
    <div class="header">
      <div class="avatar" id="homeAvatar">م</div>
      <div class="info">
        <div class="sub">أهلاً بك 👋</div>
        <div class="name" id="homeName">محمد أحمد</div>
      </div>
      <button class="hbtn">🔔</button>
      <button class="hbtn" onclick="show('profile')">⚙️</button>
    </div>
    <div class="content">
      <div class="card">
        <div class="balance-label">
          <span>الرصيد المتاح</span>
          <span class="badge">جيب</span>
        </div>
        <div class="balance" id="balanceText">12,500.00 ر.ي</div>
        <div class="actions">
          <button class="action" onclick="show('transfer')"><div class="action-icon">📤</div><span>تحويل</span></button>
          <button class="action" onclick="show('receive')"><div class="action-icon">📱</div><span>استلام</span></button>
          <button class="action" onclick="show('topup')"><div class="action-icon">➕</div><span>تعبئة</span></button>
          <button class="action" onclick="show('profile')"><div class="action-icon">👤</div><span>حسابي</span></button>
        </div>
      </div>
      <div class="section-title"><span>آخر العمليات</span><a href="#">عرض الكل</a></div>
      <div id="txList"></div>
    </div>
  </div>

  <!-- === Transfer === -->
  <div class="screen" id="transfer">
    <div class="top-bar"><button class="back-btn" onclick="show('home')">←</button><h2>تحويل أموال</h2></div>
    <div class="form">
      <div class="input-group">
        <label>رقم المستلم</label>
        <input id="tPhone" placeholder="7XXXXXXXX" inputmode="numeric" maxlength="9" oninput="lookup(this.value)">
        <div class="hint" id="lookupHint" style="margin-top:8px"></div>
      </div>
      <div class="input-group">
        <label>المبلغ (ر.ي)</label>
        <input id="tAmount" type="number" inputmode="numeric" placeholder="0" oninput="calcFee()">
      </div>
      <div class="summary">
        <div class="row"><span>المبلغ</span><span id="sAmount">0.00 ر.ي</span></div>
        <div class="row"><span>العمولة</span><span id="sFee">0.00 ر.ي</span></div>
        <div class="row total"><span>الإجمالي</span><span id="sTotal">0.00 ر.ي</span></div>
      </div>
      <button class="btn" onclick="submitTransfer()" id="transferBtn">تأكيد التحويل</button>
      <p style="text-align:center;font-size:11px;color:#999">مفتاح idempotency: <span id="idemKey">—</span></p>
    </div>
  </div>

  <!-- === Receive === -->
  <div class="screen" id="receive">
    <div class="top-bar"><button class="back-btn" onclick="show('home')">←</button><h2>استلام أموال</h2></div>
    <div class="qr-holder">
      <div id="qrcode"></div>
      <h3 id="qrName">محمد أحمد</h3>
      <p style="color:#999;font-size:13px">محفظة: <span id="qrWallet">J100001</span></p>
    </div>
    <p style="text-align:center;color:#999;font-size:12px;padding:0 30px">امسح الكود لإرسال المبلغ إليك</p>
  </div>

  <!-- === Top Up === -->
  <div class="screen" id="topup">
    <div class="top-bar"><button class="back-btn" onclick="show('home')">←</button><h2>تعبئة الرصيد</h2></div>
    <div class="form">
      <div style="background:linear-gradient(135deg,#F36F21,#D85A16);color:#fff;padding:20px;border-radius:16px">
        <div style="opacity:.85;font-size:13px">رصيدك الحالي</div>
        <div style="font-size:26px;font-weight:900;margin-top:4px" id="topupBalance">12,500.00 ر.ي</div>
      </div>
      <label style="font-weight:700;font-size:15px">اختر وسيلة الدفع</label>
      <div id="methodsList"></div>
      <div class="input-group">
        <label>المبلغ (ر.ي)</label>
        <input id="topAmount" type="number" placeholder="0">
      </div>
      <button class="btn" onclick="submitTopup()">متابعة الدفع</button>
    </div>
  </div>

  <!-- === Profile === -->
  <div class="screen" id="profile">
    <div class="top-bar"><button class="back-btn" onclick="show('home')">←</button><h2>الملف الشخصي</h2></div>
    <div style="padding:20px">
      <div style="text-align:center;margin-bottom:24px">
        <div class="avatar" style="width:100px;height:100px;font-size:40px;background:rgba(243,111,33,.12);color:#F36F21;margin:0 auto 12px;border-radius:50%;display:flex;align-items:center;justify-content:center" id="profileAvatar">م</div>
        <h3 style="font-size:22px" id="profileName">محمد أحمد</h3>
        <p style="color:#999;font-size:14px" id="profilePhone">+967 777 000 000</p>
      </div>
      <div class="tile"><div class="icon">📞</div><div class="label">رقم الهاتف</div><div class="value" id="pPhone">777000000</div></div>
      <div class="tile"><div class="icon">💳</div><div class="label">رقم المحفظة</div><div class="value" id="pWallet">J100001</div></div>
      <div class="tile"><div class="icon">🏦</div><div class="label">نوع المحفظة</div><div class="value">جيب</div></div>
      <div class="tile"><div class="icon">💰</div><div class="label">الرصيد</div><div class="value" id="pBalance">12,500.00 ر.ي</div></div>
      <button class="btn btn-red" style="width:100%;margin-top:20px" onclick="toast('تم تسجيل الخروج')">تسجيل الخروج</button>
    </div>
  </div>

  <!-- === Modal === -->
  <div class="modal" id="modal">
    <div class="modal-content">
      <div class="check" id="modalIcon">✅</div>
      <h3 id="modalTitle">تم التحويل بنجاح</h3>
      <div class="details" id="modalDetails"></div>
      <button class="btn" onclick="closeModal()">تم</button>
    </div>
  </div>

  <!-- === Loading === -->
  <div class="loading-overlay" id="loading">
    <div class="spinner"></div>
  </div>

  <!-- === Toast === -->
  <div class="toast" id="toast"></div>
</div>

<script>
// ============ STATE ============
const state = {
  user: {
    name: 'محمد أحمد',
    phone: '777000000',
    walletId: 'J100001',
    walletType: 'jeeb',
    balance: 12500,
  },
  receiver: null,
  transactions: [
    {type:'in', title:'استلام من أحمد', ref:'JEEB-1001', amount:5000},
    {type:'out', title:'تحويل لجوالي', ref:'JEEB-1002', amount:2100},
    {type:'in', title:'تعبئة رصيد', ref:'JEEB-1003', amount:3000},
  ],
};

// محاكاة لقاعدة البيانات (نفس المستخدمين في schema.sql)
const usersDb = {
  '777000000': { name:'محمد أحمد', walletId:'J100001', walletType:'jeeb',    balance:12500 },
  '777111222': { name:'أحمد سالم', walletId:'J200002', walletType:'jawali',  balance:5000  },
  '777333444': { name:'فاطمة علي', walletId:'J300003', walletType:'onecash', balance:8000  },
  '777555666': { name:'خالد محمد', walletId:'J400004', walletType:'jeeb',    balance:3000  },
};

// ============ NAVIGATION ============
function show(id) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  if (id === 'receive') setTimeout(renderQR, 100);
  if (id === 'topup') renderMethods();
  if (id === 'transfer') {
    document.getElementById('idemKey').textContent = generateIdemKey().substring(0, 12) + '...';
    window._idemKey = generateIdemKey();
  }
}

// ============ INIT ============
window.addEventListener('load', () => {
  setTimeout(() => {
    document.getElementById('splash').classList.add('hide');
    setTimeout(() => document.getElementById('splash').remove(), 700);
    show('home');
    renderData();
  }, 2500);
});

function renderData() {
  const u = state.user;
  document.getElementById('homeName').textContent = u.name;
  document.getElementById('homeAvatar').textContent = u.name[0];
  document.getElementById('balanceText').textContent = fmt(u.balance) + ' ر.ي';
  document.getElementById('profileName').textContent = u.name;
  document.getElementById('profileAvatar').textContent = u.name[0];
  document.getElementById('profilePhone').textContent = '+967 ' + u.phone;
  document.getElementById('pPhone').textContent = u.phone;
  document.getElementById('pWallet').textContent = u.walletId;
  document.getElementById('pBalance').textContent = fmt(u.balance) + ' ر.ي';
  document.getElementById('topupBalance').textContent = fmt(u.balance) + ' ر.ي';
  document.getElementById('qrName').textContent = u.name;
  document.getElementById('qrWallet').textContent = u.walletId;
  renderTx();
}

function renderTx() {
  document.getElementById('txList').innerHTML = state.transactions.slice(0,6).map(t => `
    <div class="tx">
      <div class="icon ${t.type}">${t.type === 'in' ? '↓' : '↑'}</div>
      <div class="info">
        <div class="title">${t.title}</div>
        <div class="ref">${t.ref}</div>
      </div>
      <div class="amount ${t.type}">${t.type === 'in' ? '+' : '-'}${fmt(t.amount)}</div>
    </div>
  `).join('');
}

// ============ TRANSFER ============
const icons = {jeeb:'💚', jawali:'💜', onecash:'🧡'};

function lookup(phone) {
  const hint = document.getElementById('lookupHint');
  if (phone.length < 9) { hint.classList.remove('show'); state.receiver = null; return; }
  const dbUser = usersDb[phone];
  if (!dbUser) {
    hint.innerHTML = `<span class="chi">❌</span> المستلم غير مسجل`;
    hint.classList.add('show');
    state.receiver = null;
    return;
  }
  state.receiver = { phone, ...dbUser };
  hint.innerHTML = `<span class="chi">${icons[dbUser.walletType]}</span> ${dbUser.name} — محفظة: ${dbUser.walletType}`;
  hint.classList.add('show');
  calcFee();
}

function calcFee() {
  const amount = parseFloat(document.getElementById('tAmount').value) || 0;
  let fee = 0;
  if (state.receiver) {
    fee = state.receiver.walletType === state.user.walletType ? 0 : 100;
  }
  document.getElementById('sAmount').textContent = fmt(amount) + ' ر.ي';
  document.getElementById('sFee').textContent = fmt(fee) + ' ر.ي';
  document.getElementById('sTotal').textContent = fmt(amount + fee) + ' ر.ي';
}

function submitTransfer() {
  const amount = parseFloat(document.getElementById('tAmount').value) || 0;
  if (!state.receiver) return toast('أدخل رقم مستلم صحيح');
  if (amount < 100) return toast('الحد الأدنى 100 ريال');
  const fee = state.receiver.walletType === state.user.walletType ? 0 : 100;
  const total = amount + fee;
  if (total > state.user.balance) return toast('الرصيد غير كافٍ');

  showLoading();
  setTimeout(() => {
    hideLoading();
    state.user.balance -= total;
    state.receiver.balance += amount;
    const ref = 'JEEB-' + Math.random().toString(16).slice(2, 10).toUpperCase();
    const idem = window._idemKey;
    state.transactions.unshift({
      type:'out',
      title:`تحويل لـ ${state.receiver.name}`,
      ref, amount
    });
    renderData();

    showModal('تم التحويل بنجاح', `
      <div class="dl"><span>رقم العملية</span><span>${ref}</span></div>
      <div class="dl"><span>المستلم</span><span>${state.receiver.name}</span></div>
      <div class="dl"><span>المبلغ</span><span>${fmt(amount)} ر.ي</span></div>
      <div class="dl"><span>العمولة</span><span>${fmt(fee)} ر.ي</span></div>
      <div class="dl"><span>الإجمالي</span><span>${fmt(total)} ر.ي</span></div>
      <div class="dl"><span>حالة SMS</span><span>✅ تم الإرسال</span></div>
      <div style="text-align:center;color:#999;font-size:11px;margin-top:8px">
        idempotency: ${idem.substring(0,12)}...
      </div>
      <div style="text-align:center;color:#F36F21;font-size:11px;margin-top:4px">
        📩 You have received ${amount.toFixed(2)} YER from Jeeb.
      </div>
    `);

    document.getElementById('tPhone').value = '';
    document.getElementById('tAmount').value = '';
    document.getElementById('lookupHint').classList.remove('show');
    state.receiver = null;
    calcFee();
  }, 800);
}

// ============ QR ============
let qrRendered = false;
function renderQR() {
  if (qrRendered) return;
  const el = document.getElementById('qrcode');
  el.innerHTML = '';
  new QRCode(el, {
    text: `jeeb://pay?id=${state.user.walletId}&name=${state.user.name}&phone=${state.user.phone}`,
    width: 220, height: 220,
    colorDark: '#F36F21', colorLight: '#ffffff',
    correctLevel: QRCode.CorrectLevel.H,
  });
  qrRendered = true;
}

// ============ TOP UP ============
const methods = [
  {id:'jawali',  name:'جوالي',   color:'#7B2CBF', icon:'💜'},
  {id:'onecash', name:'ون كاش',  color:'#FF6B35', icon:'🧡'},
  {id:'amfloos', name:'أم فلوس', color:'#1976D2', icon:'💙'},
];
let selectedMethod = 'jawali';

function renderMethods() {
  document.getElementById('methodsList').innerHTML = methods.map(m => `
    <div onclick="selectMethod('${m.id}')" style="
      display:flex;align-items:center;gap:12px;padding:14px;background:#fff;
      border-radius:12px;cursor:pointer;margin-bottom:8px;
      border:2px solid ${selectedMethod===m.id ? m.color : '#E5E7EB'};
      transition:.15s">
      <div style="width:36px;height:36px;background:${m.color};border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:18px">${m.icon}</div>
      <span style="flex:1;font-weight:600">${m.name}</span>
      <div style="width:20px;height:20px;border-radius:50%;border:2px solid ${selectedMethod===m.id ? m.color : '#ccc'};background:${selectedMethod===m.id ? m.color : 'transparent'};box-shadow:inset 0 0 0 3px #fff"></div>
    </div>
  `).join('');
}

function selectMethod(id) { selectedMethod = id; renderMethods(); }

function submitTopup() {
  const amount = parseFloat(document.getElementById('topAmount').value) || 0;
  if (amount < 100) return toast('الحد الأدنى 100 ريال');
  showLoading();
  setTimeout(() => {
    hideLoading();
    state.user.balance += amount;
    const ref = 'JEEB-' + Math.random().toString(16).slice(2, 10).toUpperCase();
    state.transactions.unshift({
      type:'in', title:'تعبئة رصيد',
      ref, amount
    });
    renderData();
    const mName = methods.find(m=>m.id===selectedMethod).name;
    showModal('تمت التعبئة', `
      <div class="dl"><span>المبلغ</span><span>${fmt(amount)} ر.ي</span></div>
      <div class="dl"><span>الوسيلة</span><span>${mName}</span></div>
      <div class="dl"><span>الرصيد الجديد</span><span>${fmt(state.user.balance)} ر.ي</span></div>
    `);
    document.getElementById('topAmount').value = '';
  }, 700);
}

// ============ UTILS ============
function fmt(n) {
  return Number(n).toLocaleString('en-US', {minimumFractionDigits:2, maximumFractionDigits:2});
}
function generateIdemKey() {
  return 'idem-' + Date.now() + '-' + Math.random().toString(36).slice(2, 10);
}
function toast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2500);
}
function showModal(title, detailsHtml) {
  document.getElementById('modalTitle').textContent = title;
  document.getElementById('modalDetails').innerHTML = detailsHtml;
  document.getElementById('modal').classList.add('show');
}
function closeModal() {
  document.getElementById('modal').classList.remove('show');
}
function showLoading() { document.getElementById('loading').classList.add('show'); }
function hideLoading() { document.getElementById('loading').classList.remove('show'); }
</script>
</body>
</html>
