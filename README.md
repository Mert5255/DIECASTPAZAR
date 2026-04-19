<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DIECASTPAZAR — Oyuncak Araba Al Sat</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Nunito:wght@400;600;700;800;900&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box}
:root{
  --red:#C0392B;--red2:#E74C3C;--red-light:#FDEDEC;
  --amber:#F39C12;--amber-light:#FEF9E7;
  --dark:#1a1a2e;--dark2:#16213e;
  --gray-light:#f5f5f0;--gray-mid:#ddd;
  --green:#27ae60;--blue:#2980b9;--blue-light:#EBF5FB;
  --text:#1a1a1a;--text2:#555;--text3:#999;
  --bg:#fff;--bg2:#f7f6f1;--border:rgba(0,0,0,0.1);
  --r:10px;--rl:16px;--shadow:0 2px 12px rgba(0,0,0,0.08);
}
body{font-family:'Nunito',sans-serif;background:var(--bg2);color:var(--text);min-height:100vh;font-size:15px}
.hidden{display:none!important}
button{cursor:pointer;font-family:'Nunito',sans-serif}
input,select,textarea{font-family:'Nunito',sans-serif}

header{background:var(--dark);color:#fff;padding:0 2rem;display:flex;align-items:center;justify-content:space-between;height:60px;position:sticky;top:0;z-index:200;border-bottom:3px solid var(--red)}
.logo{font-family:'Bebas Neue',sans-serif;font-size:28px;letter-spacing:3px;color:#fff;cursor:pointer}
.logo em{color:var(--amber);font-style:normal}
.hbtns{display:flex;gap:8px;align-items:center;flex-wrap:wrap}

.btn{padding:8px 18px;border-radius:var(--r);font-weight:700;font-size:13px;border:none;transition:all .15s;letter-spacing:.3px}
.btn:hover{filter:brightness(1.1)}
.btn:active{transform:scale(.97)}
.btn-red{background:var(--red);color:#fff}
.btn-amber{background:var(--amber);color:#412402}
.btn-ghost{background:rgba(255,255,255,.12);color:#fff;border:1px solid rgba(255,255,255,.2)}
.btn-ghost:hover{background:rgba(255,255,255,.22)}
.btn-green{background:var(--green);color:#fff}
.btn-danger{background:#922b21;color:#fff}
.btn-sm{padding:5px 12px;font-size:12px}
.btn-full{width:100%;padding:13px;font-size:15px}

.page{display:none;max-width:960px;margin:0 auto;padding:1.5rem 1rem}
.page.active{display:block}
.page-title{font-family:'Bebas Neue',sans-serif;font-size:34px;letter-spacing:1px;margin-bottom:.2rem}
.page-title em{color:var(--red);font-style:normal}
.page-sub{font-size:13px;color:var(--text3);margin-bottom:1.25rem}

/* GATE */
.gate{position:fixed;inset:0;background:var(--dark);z-index:500;display:flex;align-items:center;justify-content:center;padding:1rem}
.gate-box{background:var(--bg);border-radius:var(--rl);padding:2.5rem 2rem;width:100%;max-width:420px;box-shadow:0 20px 60px rgba(0,0,0,.5)}
.gate-logo{font-family:'Bebas Neue',sans-serif;font-size:40px;letter-spacing:4px;color:var(--dark);text-align:center;margin-bottom:.15rem}
.gate-logo em{color:var(--red);font-style:normal}
.gate-tag{font-size:12px;color:var(--text3);text-align:center;margin-bottom:2rem}

.auth-tabs{display:flex;border-radius:var(--r);overflow:hidden;border:1.5px solid var(--gray-mid);margin-bottom:1.5rem}
.at{flex:1;padding:11px;text-align:center;font-weight:800;font-size:14px;cursor:pointer;background:var(--bg2);border:none;color:var(--text3);transition:all .15s}
.at.active{background:var(--dark);color:#fff}

.card{background:var(--bg);border-radius:var(--rl);border:1px solid var(--border);padding:1.4rem;box-shadow:var(--shadow)}
.card-title{font-weight:800;font-size:17px;margin-bottom:1rem;color:var(--text)}

.frow{margin-bottom:14px}
.frow label{display:block;font-size:11px;font-weight:800;color:var(--text2);margin-bottom:5px;text-transform:uppercase;letter-spacing:.6px}
.frow input,.frow select,.frow textarea{width:100%;padding:10px 13px;border:1.5px solid var(--gray-mid);border-radius:var(--r);font-size:14px;background:var(--bg);color:var(--text);outline:none;transition:border .15s}
.frow input:focus,.frow select:focus,.frow textarea:focus{border-color:var(--red);box-shadow:0 0 0 3px rgba(192,57,43,.1)}
.frow .hint{font-size:11px;color:var(--text3);margin-top:4px}
.fgrid{display:grid;grid-template-columns:1fr 1fr;gap:12px}

.pu-zone{border:2px dashed var(--gray-mid);border-radius:var(--rl);min-height:120px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:6px;cursor:pointer;transition:border .15s,background .15s}
.pu-zone:hover{border-color:var(--red);background:var(--red-light)}
.photo-preview{display:grid;grid-template-columns:repeat(auto-fill,minmax(86px,1fr));gap:8px;margin-top:10px}
.pt{position:relative;aspect-ratio:1;border-radius:8px;overflow:hidden;border:1px solid var(--border)}
.pt img{width:100%;height:100%;object-fit:cover}
.pt .rm{position:absolute;top:3px;right:3px;background:rgba(0,0,0,.65);color:#fff;border:none;border-radius:50%;width:20px;height:20px;font-size:11px;display:flex;align-items:center;justify-content:center;cursor:pointer}

.lgrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:1rem}
.lcard{background:var(--bg);border-radius:var(--rl);border:1px solid var(--border);overflow:hidden;transition:transform .15s,box-shadow .15s;cursor:pointer}
.lcard:hover{transform:translateY(-3px);box-shadow:0 8px 24px rgba(0,0,0,.12)}
.lcard-img{width:100%;height:150px;object-fit:cover;display:block}
.lcard-ph{width:100%;height:150px;background:linear-gradient(135deg,#f0ece4,#e8e2d8);display:flex;align-items:center;justify-content:center;font-size:52px}
.lcard-body{padding:13px}
.lcard-title{font-weight:800;font-size:14px;margin-bottom:2px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.lcard-seller{font-size:12px;color:var(--text3);margin-bottom:8px}
.lcard-price{font-family:'Bebas Neue',sans-serif;font-size:26px;color:var(--red);line-height:1}
.lcard-foot{display:flex;align-items:center;justify-content:space-between;margin-top:10px;gap:4px;flex-wrap:wrap}

.badge{display:inline-flex;align-items:center;gap:3px;padding:3px 9px;border-radius:20px;font-size:11px;font-weight:700}
.b-scale{background:var(--amber-light);color:#7d4e00}
.b-loc{background:var(--blue-light);color:#1a5276}
.b-admin{background:#f5eef8;color:#6c3483}

.search-wrap{display:flex;gap:10px;margin-bottom:1rem;flex-wrap:wrap}
.search-wrap input{flex:1;min-width:180px;padding:10px 14px;border:1.5px solid var(--gray-mid);border-radius:var(--r);font-size:14px;outline:none;background:#fff}
.search-wrap input:focus{border-color:var(--red)}
.search-wrap select{padding:10px 12px;border:1.5px solid var(--gray-mid);border-radius:var(--r);font-size:13px;outline:none;background:#fff;cursor:pointer}

.msg-layout{display:grid;grid-template-columns:280px 1fr;gap:1rem;height:540px}
.conv-list{background:var(--bg);border-radius:var(--rl);border:1px solid var(--border);overflow-y:auto}
.conv-item{padding:13px 16px;cursor:pointer;border-bottom:1px solid var(--border);transition:background .1s}
.conv-item:hover,.conv-item.sel{background:var(--red-light)}
.ci-name{font-weight:800;font-size:14px}
.ci-prev{font-size:12px;color:var(--text3);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.ci-time{font-size:10px;color:var(--text3);margin-top:2px}
.chat-wrap{background:var(--bg);border-radius:var(--rl);border:1px solid var(--border);display:flex;flex-direction:column}
.chat-hdr{padding:14px 18px;border-bottom:1px solid var(--border);font-weight:800;display:flex;align-items:center;gap:8px}
.chat-msgs{flex:1;padding:14px;overflow-y:auto;display:flex;flex-direction:column;gap:10px}
.bubble{max-width:72%;padding:10px 14px;border-radius:14px;font-size:14px;line-height:1.55}
.b-in{background:var(--gray-light);align-self:flex-start;border-bottom-left-radius:4px}
.b-out{background:var(--red);color:#fff;align-self:flex-end;border-bottom-right-radius:4px}
.b-time{font-size:10px;opacity:.6;margin-top:4px}
.chat-inp{padding:12px 14px;border-top:1px solid var(--border);display:flex;gap:8px}
.chat-inp input{flex:1;padding:10px 13px;border:1.5px solid var(--gray-mid);border-radius:var(--r);font-size:14px;outline:none}
.chat-inp input:focus{border-color:var(--red)}

.stat-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(140px,1fr));gap:12px;margin-bottom:1.5rem}
.stat-card{background:var(--bg);border-radius:var(--rl);border:1px solid var(--border);padding:1.1rem;text-align:center;box-shadow:var(--shadow)}
.stat-num{font-family:'Bebas Neue',sans-serif;font-size:44px;color:var(--red);line-height:1}
.stat-lbl{font-size:11px;color:var(--text3);font-weight:800;text-transform:uppercase;letter-spacing:.5px;margin-top:4px}
table{width:100%;border-collapse:collapse;font-size:13px}
th{text-align:left;padding:10px 12px;background:var(--gray-light);font-weight:800;font-size:11px;text-transform:uppercase;letter-spacing:.5px;color:var(--text2)}
td{padding:10px 12px;border-bottom:1px solid var(--border);vertical-align:middle}
tr:last-child td{border-bottom:none}

.overlay{position:fixed;inset:0;background:rgba(0,0,0,.55);z-index:300;display:flex;align-items:center;justify-content:center;padding:1rem}
.modal{background:var(--bg);border-radius:var(--rl);width:100%;max-width:520px;max-height:90vh;overflow-y:auto}
.modal-hdr{padding:1.2rem 1.5rem;border-bottom:1px solid var(--border);display:flex;align-items:center;justify-content:space-between;position:sticky;top:0;background:var(--bg);z-index:1}
.modal-hdr h3{font-weight:800;font-size:17px}
.modal-close{background:none;border:none;font-size:22px;color:var(--text3);cursor:pointer;padding:4px}
.modal-body{padding:1.5rem}
.modal-imgs{display:grid;grid-template-columns:repeat(auto-fill,minmax(100px,1fr));gap:8px;margin-bottom:1rem}
.modal-imgs img{width:100%;aspect-ratio:1;object-fit:cover;border-radius:8px;border:1px solid var(--border)}

.notif{position:fixed;top:72px;right:1.5rem;padding:13px 22px;border-radius:var(--rl);font-size:14px;font-weight:700;z-index:9999;opacity:0;transform:translateY(-8px);transition:all .3s;pointer-events:none;max-width:320px;box-shadow:0 4px 20px rgba(0,0,0,.2)}
.notif.show{opacity:1;transform:translateY(0)}
.notif.ok{background:var(--green);color:#fff}
.notif.err{background:var(--red);color:#fff}
.notif.info{background:var(--dark);color:#fff}

.upill{display:flex;align-items:center;gap:7px;background:rgba(255,255,255,.12);padding:5px 13px 5px 7px;border-radius:20px}
.av{width:30px;height:30px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:13px;font-weight:800;flex-shrink:0}
.av-u{background:var(--amber);color:#412402}
.av-a{background:var(--red2);color:#fff}
.pname{font-size:13px;font-weight:700;color:#fff}
.atag{background:#f9ebea;color:var(--red);padding:2px 8px;border-radius:20px;font-size:10px;font-weight:800;text-transform:uppercase;letter-spacing:.5px;margin-left:2px}

.empty{text-align:center;padding:3rem 1rem;color:var(--text3)}
.empty-icon{font-size:48px;margin-bottom:.75rem}
.divider{border:none;border-top:1px solid var(--border);margin:1.1rem 0}

@media(max-width:640px){
  header{padding:0 1rem}
  .logo{font-size:22px}
  .hbtns .btn{padding:6px 10px;font-size:12px}
  .msg-layout{grid-template-columns:1fr;height:auto}
  .conv-list{max-height:180px}
  .chat-wrap{min-height:340px}
  .fgrid{grid-template-columns:1fr}
}
</style>
</head>
<body>

<div class="notif" id="notif"></div>

<!-- ══ GATE — GİRİŞ ZORUNLU ══ -->
<div class="gate" id="gate">
  <div class="gate-box">
    <div class="gate-logo">DIECAST<em>PAZAR</em></div>
    <div class="gate-tag">Türkiye'nin Oyuncak Araba Al-Sat Platformu</div>
    <div class="auth-tabs">
      <button class="at active" id="gTabLogin" onclick="gateTab('login')">Giriş Yap</button>
      <button class="at" id="gTabReg" onclick="gateTab('register')">Üye Ol</button>
    </div>
    <div id="gLogin">
      <div class="frow"><label>Ad Soyad</label><input id="gLName" placeholder="Adınızı girin" onkeypress="if(event.key==='Enter')doLogin()"></div>
      <div class="frow"><label>Şifre</label><input id="gLPass" type="password" placeholder="Şifreniz" onkeypress="if(event.key==='Enter')doLogin()"></div>
      <button class="btn btn-red btn-full" onclick="doLogin()">Giriş Yap →</button>
    </div>
    <div id="gReg" class="hidden">
      <div class="frow"><label>Ad Soyad</label><input id="gRName" placeholder="Adınız Soyadınız"></div>
      <div class="fgrid">
        <div class="frow"><label>İl</label><select id="gRIl"></select></div>
        <div class="frow"><label>İlçe</label><input id="gRIlce" placeholder="İlçeniz"></div>
      </div>
      <div class="frow"><label>Şifre</label><input id="gRPass" type="password" placeholder="En az 4 karakter"></div>
      <div class="frow"><label>Şifre Tekrar</label><input id="gRPass2" type="password" placeholder="Şifreyi tekrar girin"></div>
      <button class="btn btn-amber btn-full" onclick="doRegister()">Üye Ol →</button>
    </div>
  </div>
</div>

<!-- ══ HEADER ══ -->
<header>
  <div class="logo" onclick="showPage('home')">Minyatür<em>Pazar</em></div>
  <div class="hbtns" id="hbtns"></div>
</header>

<!-- ══ ANASAYFA ══ -->
<div class="page" id="page-home">
  <div style="display:flex;justify-content:space-between;align-items:flex-end;flex-wrap:wrap;gap:8px;margin-bottom:1rem">
    <div>
      <div class="page-title">Oyuncak Araba <em>İlanları</em></div>
      <div class="page-sub" id="ilanSayac">Yükleniyor...</div>
    </div>
  </div>
  <div class="search-wrap">
    <input type="text" id="srch" placeholder="🔍  Marka, model veya ölçek ara..." oninput="renderListings()">
    <select id="fIl" onchange="renderListings()"><option value="">Tüm İller</option></select>
    <select id="fScale" onchange="renderListings()"><option value="">Tüm Ölçekler</option></select>
    <select id="fSort" onchange="renderListings()">
      <option value="new">En Yeni</option>
      <option value="pa">Fiyat ↑</option>
      <option value="pd">Fiyat ↓</option>
    </select>
  </div>
  <div class="lgrid" id="lGrid"></div>
</div>

<!-- ══ YENİ İLAN ══ -->
<div class="page" id="page-post">
  <div style="max-width:600px;margin:0 auto">
    <div class="page-title">Yeni İlan Ver <em>🚗</em></div>
    <div class="page-sub">İlanınız tüm üyelere açık olarak yayınlanacaktır.</div>
    <div class="card">
      <div class="frow">
        <label>Fotoğraflar <span style="font-weight:400;text-transform:none;font-size:11px;color:var(--text3)">(en fazla 5 adet)</span></label>
        <div class="pu-zone" onclick="document.getElementById('puInput').click()">
          <input type="file" id="puInput" accept="image/*" multiple style="display:none" onchange="handlePhotos(this)">
          <div style="font-size:30px">📷</div>
          <div style="font-size:13px;color:var(--text3);font-weight:700">Fotoğraf eklemek için tıklayın</div>
          <div style="font-size:11px;color:var(--text3)">JPG, PNG, WEBP — Maksimum 5 fotoğraf</div>
        </div>
        <div class="photo-preview" id="puPreview"></div>
      </div>
      <hr class="divider">
      <div class="fgrid">
        <div class="frow">
          <label>Marka</label>
          <select id="pMarka">
            <option value="">— Marka Seçin —</option>
            <option>Hot Wheels</option>
            <option>Matchbox</option>
            <option>Majorette</option>
            <option>Bburago</option>
            <option>Maisto</option>
            <option>Siku</option>
            <option>Welly</option>
            <option>Tomica</option>
            <option>Oxford Diecast</option>
            <option>AutoArt</option>
            <option>Corgi</option>
            <option>Minichamps</option>
            <option>Spark Model</option>
            <option>Kyosho</option>
            <option>Norev</option>
            <option>Solido</option>
            <option>Diğer</option>
          </select>
          <div class="hint">Listede yoksa "Diğer" seçip model alanına tam adı yazın.</div>
        </div>
        <div class="frow">
          <label>Model / İsim</label>
          <input id="pModel" placeholder="Örn: Ford Mustang Shelby GT500">
          <div class="hint">Tam model adını ve varsa seri adını yazın.</div>
        </div>
      </div>
      <div class="fgrid">
        <div class="frow">
          <label>Ölçek</label>
          <select id="pScale">
            <option value="">— Ölçek Seçin —</option>
            <option>1:18</option>
            <option>1:24</option>
            <option>1:32</option>
            <option>1:43</option>
            <option>1:64</option>
            <option>1:72</option>
            <option>1:76</option>
            <option>1:87</option>
            <option>1:100</option>
            <option>Diğer</option>
          </select>
          <div class="hint">Yaygın ölçekler: 1:18 (büyük), 1:43, 1:64 (küçük)</div>
        </div>
        <div class="frow">
          <label>Fiyat (₺)</label>
          <input id="pFiyat" type="number" min="1" placeholder="Örn: 150">
          <div class="hint">Pazarlık payı bırakabilirsiniz.</div>
        </div>
      </div>
      <div class="fgrid">
        <div class="frow">
          <label>Araç Durumu</label>
          <select id="pDurum">
            <option value="">— Durum Seçin —</option>
            <option>Sıfır — Açılmamış Kutusunda</option>
            <option>Sıfır — Kutusu Açık</option>
            <option>Az Kullanılmış — Hasar Yok</option>
            <option>Kullanılmış — Küçük Çizikler Var</option>
            <option>Koleksiyonluk — Vintage / Eski Üretim</option>
            <option>Orijinal Kutulu Koleksiyon Parçası</option>
          </select>
        </div>
        <div class="frow">
          <label>Yıl / Seri <span style="font-weight:400;text-transform:none">(opsiyonel)</span></label>
          <input id="pYil" placeholder="Örn: 2023 — HW Exotics Serisi">
        </div>
      </div>
      <div class="frow">
        <label>Açıklama</label>
        <textarea id="pAcik" rows="5" placeholder="Araç hakkında ayrıntılı bilgi yazın...&#10;&#10;Örnek: 2022 üretimi, kutusunda hiç açılmamış Hot Wheels Premium serisi. Rengi kırmızı metalik, krom jantlar ve detaylı motor bölümü mevcut. Metal gövde, süspansiyon sistemi çalışıyor. Orijinal blister ambalajında, üzerinde herhangi bir hasar veya kırık yok."></textarea>
        <div class="hint">Detaylı açıklama ilanınızın daha hızlı satılmasını sağlar.</div>
      </div>
      <button class="btn btn-red btn-full" onclick="postListing()" style="margin-top:8px">İlanı Yayınla ✓</button>
    </div>
  </div>
</div>

<!-- ══ MESAJLAR ══ -->
<div class="page" id="page-msgs">
  <div class="page-title">Mesajlar <em>💬</em></div>
  <div class="page-sub" id="msgSub"></div>
  <div class="msg-layout">
    <div class="conv-list" id="convList">
      <div class="empty"><div class="empty-icon">💬</div>Henüz mesaj yok</div>
    </div>
    <div class="chat-wrap">
      <div class="chat-hdr" id="chatHdr"><span>👈</span><span>Bir konuşma seçin</span></div>
      <div class="chat-msgs" id="chatMsgs"><div class="empty">Sol taraftan konuşma seçin</div></div>
      <div class="chat-inp">
        <input type="text" id="msgTxt" placeholder="Mesajınızı yazın..." onkeypress="if(event.key==='Enter')sendMsg()">
        <button class="btn btn-red" onclick="sendMsg()">Gönder</button>
      </div>
    </div>
  </div>
</div>

<!-- ══ YÖNETİCİ PANELİ ══ -->
<div class="page" id="page-admin">
  <div class="page-title">Yönetici <em>Paneli ⚙️</em></div>
  <div class="page-sub">Tüm kullanıcılar ve ilanlar burada yönetilir.</div>
  <div class="stat-grid" id="aStats"></div>
  <div class="card" style="margin-bottom:1rem">
    <div class="card-title">👥 Kayıtlı Kullanıcılar</div>
    <div style="overflow-x:auto">
      <table id="uTable">
        <thead><tr><th>#</th><th>Ad Soyad</th><th>İl / İlçe</th><th>İlan Sayısı</th><th>İşlem</th></tr></thead>
        <tbody></tbody>
      </table>
    </div>
  </div>
  <div class="card">
    <div class="card-title">🚗 Tüm İlanlar</div>
    <div style="overflow-x:auto">
      <table id="lTable">
        <thead><tr><th>İlan</th><th>Satıcı</th><th>Fiyat</th><th>Konum</th><th>Tarih</th><th>İşlem</th></tr></thead>
        <tbody></tbody>
      </table>
    </div>
  </div>
</div>

<!-- ══ MODAL: İLAN DETAY ══ -->
<div class="overlay hidden" id="detailOverlay" onclick="if(event.target===this)closeDetail()">
  <div class="modal">
    <div class="modal-hdr">
      <h3 id="dTitle">İlan Detayı</h3>
      <button class="modal-close" onclick="closeDetail()">✕</button>
    </div>
    <div class="modal-body" id="dBody"></div>
  </div>
</div>

<script>
const ADMIN_NAME = 'ADMİN';
const ADMIN_PASS = 'ADMİN59';
const ADMIN_ID   = 'admin';
const ILLER = ['Adana','Adıyaman','Afyonkarahisar','Ağrı','Amasya','Ankara','Antalya','Artvin','Aydın','Balıkesir','Bilecik','Bingöl','Bitlis','Bolu','Burdur','Bursa','Çanakkale','Çankırı','Çorum','Denizli','Diyarbakır','Edirne','Elazığ','Erzincan','Erzurum','Eskişehir','Gaziantep','Giresun','Gümüşhane','Hakkari','Hatay','Isparta','Mersin','İstanbul','İzmir','Kars','Kastamonu','Kayseri','Kırklareli','Kırşehir','Kocaeli','Konya','Kütahya','Malatya','Manisa','Kahramanmaraş','Mardin','Muğla','Muş','Nevşehir','Niğde','Ordu','Rize','Sakarya','Samsun','Siirt','Sinop','Sivas','Tekirdağ','Tokat','Trabzon','Tunceli','Şanlıurfa','Uşak','Van','Yozgat','Zonguldak','Aksaray','Bayburt','Karaman','Kırıkkale','Batman','Şırnak','Bartın','Ardahan','Iğdır','Yalova','Karabük','Kilis','Osmaniye','Düzce'];

let DB = { users:[], listings:[], messages:[] };
let me = null;
let activeConv = null;
let newPhotos = [];

function dbLoad(){
  try{DB.users    = JSON.parse(localStorage.getItem('mp4_users')    ||'[]');}catch(e){}
  try{DB.listings = JSON.parse(localStorage.getItem('mp4_listings') ||'[]');}catch(e){}
  try{DB.messages = JSON.parse(localStorage.getItem('mp4_msgs')     ||'[]');}catch(e){}
}
function dbSave(){
  localStorage.setItem('mp4_users',    JSON.stringify(DB.users));
  localStorage.setItem('mp4_listings', JSON.stringify(DB.listings));
  localStorage.setItem('mp4_msgs',     JSON.stringify(DB.messages));
}
dbLoad();

function notif(msg, type){
  const el = document.getElementById('notif');
  el.textContent = msg;
  el.className = 'notif show ' + (type||'info');
  clearTimeout(el._t);
  el._t = setTimeout(()=> el.className='notif', 3200);
}
function myId(){ return me ? (me.isAdmin ? ADMIN_ID : me.id) : null; }
function escQ(s){ return String(s).replace(/\\/g,'\\\\').replace(/'/g,"\\'"); }
function timeStr(ts){ return new Date(ts).toLocaleTimeString('tr-TR',{hour:'2-digit',minute:'2-digit'}); }
function dateStr(ts){ return new Date(ts).toLocaleDateString('tr-TR'); }

/* ── GATE ── */
function initGate(){
  const sel = document.getElementById('gRIl');
  sel.innerHTML = ILLER.map(i=>`<option>${i}</option>`).join('');
}
function gateTab(tab){
  const isL = tab==='login';
  document.getElementById('gLogin').classList.toggle('hidden',!isL);
  document.getElementById('gReg').classList.toggle('hidden',isL);
  document.getElementById('gTabLogin').classList.toggle('active',isL);
  document.getElementById('gTabReg').classList.toggle('active',!isL);
}
function openGate(){ document.getElementById('gate').classList.remove('hidden'); }
function closeGate(){ document.getElementById('gate').classList.add('hidden'); }

/* ── AUTH ── */
function doLogin(){
  const name = document.getElementById('gLName').value.trim();
  const pass = document.getElementById('gLPass').value;
  if(!name||!pass){ notif('Ad ve şifre zorunludur.','err'); return; }
  if(name===ADMIN_NAME && pass===ADMIN_PASS){
    me = {isAdmin:true, id:ADMIN_ID, name:ADMIN_NAME, il:'Türkiye', ilce:'Genel'};
    closeGate(); updateHeader(); showPage('home');
    notif('Hoş geldin, ADMİN! 👑','ok'); return;
  }
  const u = DB.users.find(x=> x.name.toLowerCase()===name.toLowerCase() && x.pass===pass);
  if(!u){ notif('Ad veya şifre hatalı!','err'); return; }
  me = u; closeGate(); updateHeader(); showPage('home');
  notif('Hoş geldin, '+u.name+'! 🚗','ok');
}

function doRegister(){
  const name  = document.getElementById('gRName').value.trim();
  const il    = document.getElementById('gRIl').value;
  const ilce  = document.getElementById('gRIlce').value.trim();
  const pass  = document.getElementById('gRPass').value;
  const pass2 = document.getElementById('gRPass2').value;
  if(!name||!il||!ilce||!pass){ notif('Tüm alanlar zorunludur.','err'); return; }
  if(pass.length<4){ notif('Şifre en az 4 karakter olmalıdır.','err'); return; }
  if(pass!==pass2){ notif('Şifreler eşleşmiyor!','err'); return; }
  if(name===ADMIN_NAME){ notif('Bu isim kullanılamaz.','err'); return; }
  if(DB.users.find(x=> x.name.toLowerCase()===name.toLowerCase())){
    notif('Bu isimle zaten kayıt var!','err'); return;
  }
  const u = {id:'u'+Date.now(), name, il, ilce, pass};
  DB.users.push(u); dbSave();
  me = u; closeGate(); updateHeader(); showPage('home');
  notif('Hesabın oluşturuldu, hoş geldin '+name+'! 🎉','ok');
}

function doLogout(){
  me = null; activeConv = null;
  updateHeader(); openGate(); gateTab('login');
}

/* ── HEADER ── */
function updateHeader(){
  const hb = document.getElementById('hbtns');
  if(!me){ hb.innerHTML=''; return; }
  if(me.isAdmin){
    hb.innerHTML = `
      <div class="upill">
        <div class="av av-a">A</div>
        <span class="pname">${ADMIN_NAME}</span>
        <span class="atag">ADMİN</span>
      </div>
      <button class="btn btn-ghost" onclick="showPage('msgs')">💬 Mesajlar</button>
      <button class="btn btn-amber" onclick="showPage('post')" style="color:#412402">+ İlan Ver</button>
      <button class="btn btn-ghost" onclick="showPage('admin')">⚙️ Panel</button>
      <button class="btn btn-ghost" onclick="doLogout()">Çıkış</button>`;
  } else {
    const ini = me.name.charAt(0).toUpperCase();
    hb.innerHTML = `
      <div class="upill">
        <div class="av av-u">${ini}</div>
        <span class="pname">${me.name}</span>
      </div>
      <button class="btn btn-ghost" onclick="showPage('msgs')">💬 Mesajlar</button>
      <button class="btn btn-amber" onclick="showPage('post')" style="color:#412402">+ İlan Ver</button>
      <button class="btn btn-ghost" onclick="doLogout()">Çıkış</button>`;
  }
}

/* ── SAYFALAR ── */
function showPage(pg){
  if(!me){ openGate(); return; }
  document.querySelectorAll('.page').forEach(p=> p.classList.remove('active'));
  const el = document.getElementById('page-'+pg);
  if(el) el.classList.add('active');
  window.scrollTo(0,0);
  if(pg==='home')  renderListings();
  if(pg==='admin') renderAdmin();
  if(pg==='msgs')  renderConvList();
}

/* ── FOTOĞRAF ── */
function fileToB64(file){
  return new Promise((res,rej)=>{
    const r = new FileReader();
    r.onload = e=> res(e.target.result);
    r.onerror = rej;
    r.readAsDataURL(file);
  });
}
async function handlePhotos(inp){
  const files = Array.from(inp.files).slice(0, 5-newPhotos.length);
  for(const f of files){
    if(newPhotos.length>=5) break;
    newPhotos.push(await fileToB64(f));
  }
  inp.value='';
  renderThumb();
}
function renderThumb(){
  document.getElementById('puPreview').innerHTML = newPhotos.map((src,i)=>`
    <div class="pt">
      <img src="${src}" alt="">
      <button class="rm" onclick="newPhotos.splice(${i},1);renderThumb()">✕</button>
    </div>`).join('');
}

/* ── İLAN VER ── */
function postListing(){
  if(!me){ openGate(); return; }
  const marka = document.getElementById('pMarka').value;
  const model = document.getElementById('pModel').value.trim();
  const scale = document.getElementById('pScale').value;
  const fiyat = parseInt(document.getElementById('pFiyat').value);
  const durum = document.getElementById('pDurum').value;
  const yil   = document.getElementById('pYil').value.trim();
  const acik  = document.getElementById('pAcik').value.trim();
  if(!marka)           { notif('Lütfen marka seçin.','err'); return; }
  if(!model)           { notif('Lütfen model/isim girin.','err'); return; }
  if(!scale)           { notif('Lütfen ölçek seçin.','err'); return; }
  if(!fiyat||fiyat<1)  { notif('Geçerli bir fiyat girin.','err'); return; }
  if(!durum)           { notif('Lütfen araç durumunu seçin.','err'); return; }
  const listing = {
    id: Date.now(),
    userId: myId(),
    seller: me.name,
    isAdminListing: !!me.isAdmin,
    il:   me.isAdmin ? 'Türkiye' : me.il,
    ilce: me.isAdmin ? 'Genel'   : me.ilce,
    marka, model, scale, fiyat, durum, yil, acik,
    photos: [...newPhotos],
    ts: Date.now()
  };
  DB.listings.unshift(listing); dbSave();
  newPhotos=[]; renderThumb();
  ['pModel','pFiyat','pYil','pAcik'].forEach(id=> document.getElementById(id).value='');
  document.getElementById('pMarka').value='';
  document.getElementById('pScale').value='';
  document.getElementById('pDurum').value='';
  notif('İlanınız başarıyla yayınlandı! 🎉','ok');
  showPage('home');
}

/* ── İLANLARI LİSTELE ── */
function renderListings(){
  const grid   = document.getElementById('lGrid');
  const q      = document.getElementById('srch').value.toLowerCase();
  const fIl    = document.getElementById('fIl').value;
  const fScale = document.getElementById('fScale').value;
  const fSort  = document.getElementById('fSort').value;
  const iller  = [...new Set(DB.listings.map(l=>l.il))].sort();
  const scales = [...new Set(DB.listings.map(l=>l.scale))];
  const ilSel  = document.getElementById('fIl');
  const prevIl = ilSel.value;
  ilSel.innerHTML = '<option value="">Tüm İller</option>'+iller.map(i=>`<option${i===prevIl?' selected':''}>${i}</option>`).join('');
  const scSel  = document.getElementById('fScale');
  const prevSc = scSel.value;
  scSel.innerHTML = '<option value="">Tüm Ölçekler</option>'+scales.map(s=>`<option${s===prevSc?' selected':''}>${s}</option>`).join('');
  let list = DB.listings.filter(l=>
    (!q||(l.marka+' '+l.model+' '+l.scale+' '+l.seller).toLowerCase().includes(q)) &&
    (!fIl||l.il===fIl) && (!fScale||l.scale===fScale)
  );
  if(fSort==='pa') list.sort((a,b)=>a.fiyat-b.fiyat);
  else if(fSort==='pd') list.sort((a,b)=>b.fiyat-a.fiyat);
  else list.sort((a,b)=>b.ts-a.ts);
  document.getElementById('ilanSayac').textContent = list.length+' ilan listeleniyor';
  if(!list.length){
    grid.innerHTML=`<div class="empty" style="grid-column:1/-1"><div class="empty-icon">🔍</div>Hiç ilan bulunamadı.</div>`;
    return;
  }
  grid.innerHTML = list.map(l=>{
    const imgEl = l.photos&&l.photos.length
      ? `<img class="lcard-img" src="${l.photos[0]}" alt="${l.marka} ${l.model}" loading="lazy">`
      : `<div class="lcard-ph">🚗</div>`;
    const isMine = me&&(me.id===l.userId||(me.isAdmin&&l.isAdminListing));
    const canChat = me&&!isMine;
    return `
    <div class="lcard" onclick="openDetail(${l.id})">
      ${imgEl}
      <div class="lcard-body">
        <div class="lcard-title">${l.marka} ${l.model}</div>
        <div class="lcard-seller">${l.seller}${l.isAdminListing?' 👑':''}</div>
        <div style="display:flex;gap:5px;flex-wrap:wrap;margin-bottom:8px">
          <span class="badge b-scale">${l.scale}</span>
          <span class="badge b-loc">📍 ${l.il}</span>
          ${l.isAdminListing?`<span class="badge b-admin">ADMİN</span>`:''}
        </div>
        <div class="lcard-foot">
          <div class="lcard-price">₺${l.fiyat.toLocaleString('tr-TR')}</div>
          <div style="display:flex;gap:4px">
            ${canChat?`<button class="btn btn-red btn-sm" onclick="event.stopPropagation();startChat('${escQ(l.userId)}','${escQ(l.seller)}',${l.id})">💬 Konuş</button>`:''}
            ${me&&me.isAdmin?`<button class="btn btn-danger btn-sm" onclick="event.stopPropagation();delListing(${l.id})">🗑 Sil</button>`:''}
          </div>
        </div>
      </div>
    </div>`;
  }).join('');
}

/* ── DETAY ── */
function openDetail(id){
  const l = DB.listings.find(x=>x.id===id);
  if(!l) return;
  document.getElementById('dTitle').textContent = l.marka+' — '+l.model;
  const photos = l.photos&&l.photos.length
    ? `<div class="modal-imgs">${l.photos.map(p=>`<img src="${p}" alt="">`).join('')}</div>`
    : `<div style="text-align:center;font-size:72px;padding:1rem">🚗</div>`;
  const isMine  = me&&(me.id===l.userId||(me.isAdmin&&l.isAdminListing));
  const canChat = me&&!isMine;
  document.getElementById('dBody').innerHTML = `
    ${photos}
    <div style="display:flex;gap:6px;flex-wrap:wrap;margin-bottom:.75rem">
      <span class="badge b-scale">Ölçek: ${l.scale}</span>
      <span class="badge b-loc">📍 ${l.il} / ${l.ilce}</span>
      ${l.isAdminListing?`<span class="badge b-admin">👑 ADMİN İLANI</span>`:''}
    </div>
    <div style="font-family:'Bebas Neue',sans-serif;font-size:38px;color:var(--red);line-height:1;margin-bottom:.75rem">₺${l.fiyat.toLocaleString('tr-TR')}</div>
    <table style="margin-bottom:1rem;font-size:13px">
      <tr><td style="color:var(--text3);padding:3px 14px 3px 0;white-space:nowrap">Marka</td><td><strong>${l.marka}</strong></td></tr>
      <tr><td style="color:var(--text3);padding:3px 14px 3px 0">Model</td><td><strong>${l.model}</strong></td></tr>
      <tr><td style="color:var(--text3);padding:3px 14px 3px 0">Ölçek</td><td>${l.scale}</td></tr>
      <tr><td style="color:var(--text3);padding:3px 14px 3px 0">Durum</td><td>${l.durum||'—'}</td></tr>
      ${l.yil?`<tr><td style="color:var(--text3);padding:3px 14px 3px 0">Yıl / Seri</td><td>${l.yil}</td></tr>`:''}
      <tr><td style="color:var(--text3);padding:3px 14px 3px 0">Satıcı</td><td>${l.seller}</td></tr>
      <tr><td style="color:var(--text3);padding:3px 14px 3px 0">Konum</td><td>${l.il} / ${l.ilce}</td></tr>
      <tr><td style="color:var(--text3);padding:3px 14px 3px 0">İlan Tarihi</td><td>${dateStr(l.ts)}</td></tr>
    </table>
    ${l.acik?`<div style="background:var(--gray-light);border-radius:var(--r);padding:13px 15px;font-size:14px;line-height:1.7;margin-bottom:1rem;color:var(--text2)">${l.acik}</div>`:''}
    ${canChat?`<button class="btn btn-red btn-full" onclick="closeDetail();startChat('${escQ(l.userId)}','${escQ(l.seller)}',${l.id})">💬 Satıcıyla Konuş</button>`:''}
    ${me&&me.isAdmin?`<button class="btn btn-danger btn-full" style="margin-top:8px" onclick="closeDetail();delListing(${l.id})">🗑 Bu İlanı Sil</button>`:''}
  `;
  document.getElementById('detailOverlay').classList.remove('hidden');
}
function closeDetail(){ document.getElementById('detailOverlay').classList.add('hidden'); }

/* ── İLAN SİL ── */
function delListing(id){
  if(!me||!me.isAdmin){ notif('Yetkiniz yok!','err'); return; }
  const l = DB.listings.find(x=>x.id===id);
  if(!l) return;
  if(!confirm('⚠️ "'+l.marka+' '+l.model+'" ilanını silmek istiyor musunuz?\n\nBu işlem geri alınamaz!')) return;
  DB.listings = DB.listings.filter(x=>x.id!==id);
  dbSave(); renderListings(); renderAdmin();
  notif('İlan silindi.','err');
}

/* ── MESAJLAR ── */
function startChat(toUserId, toName, listingId){
  if(!me){ openGate(); return; }
  const fromId = myId();
  // Kendi ilanına mesaj gönderemesin
  if(fromId===toUserId||(me.isAdmin && toUserId===ADMIN_ID)) return;
  const convId = [fromId, toUserId].sort().join('__');
  const l = DB.listings.find(x=>x.id===listingId);
  if(l && !DB.messages.find(m=>m.convId===convId)){
    DB.messages.push({
      convId, from:fromId, fromName:me.name,
      text:`Merhaba! "${l.marka} ${l.model}" (${l.scale}) ilanınızla ilgileniyorum. Müsait misiniz?`,
      ts:Date.now()
    });
    dbSave();
  }
  activeConv = {convId, toId:toUserId, toName};
  showPage('msgs'); renderConvList(); openConv(activeConv);
}

function renderConvList(){
  const cl = document.getElementById('convList');
  if(!me) return;
  document.getElementById('msgSub').textContent = me.name+' olarak giriş yapıldı';
  const mid = myId();
  const myConvs = [...new Set(
    DB.messages.filter(m=>m.convId.split('__').includes(mid)).map(m=>m.convId)
  )];
  if(!myConvs.length){
    cl.innerHTML='<div class="empty"><div class="empty-icon">💬</div>Henüz mesajınız yok.</div>';
    return;
  }
  cl.innerHTML = myConvs.map(cid=>{
    const msgs = DB.messages.filter(m=>m.convId===cid);
    const last = msgs[msgs.length-1];
    const parts = cid.split('__');
    const otherId = parts.find(x=>x!==mid)||parts[0];
    const other = DB.users.find(u=>u.id===otherId);
    const oName = other ? other.name : (otherId===ADMIN_ID ? ADMIN_NAME : last.fromName);
    return `
    <div class="conv-item ${activeConv&&activeConv.convId===cid?'sel':''}"
         onclick="openConv({convId:'${cid}',toId:'${escQ(otherId)}',toName:'${escQ(oName)}'})">
      <div class="ci-name">${oName}</div>
      <div class="ci-prev">${last.text}</div>
      <div class="ci-time">${timeStr(last.ts)}</div>
    </div>`;
  }).join('');
}

function openConv(conv){
  activeConv = conv;
  document.getElementById('chatHdr').innerHTML = `<span>💬</span><span>${conv.toName}</span>`;
  const msgs = DB.messages.filter(m=>m.convId===conv.convId);
  const cm   = document.getElementById('chatMsgs');
  const mid  = myId();
  cm.innerHTML = msgs.length
    ? msgs.map(m=>{
        const isMe = m.from===mid;
        return `<div><div class="bubble ${isMe?'b-out':'b-in'}">${m.text}
          <div class="b-time">${timeStr(m.ts)}</div></div></div>`;
      }).join('')
    : '<div class="empty">Henüz mesaj yok</div>';
  cm.scrollTop = cm.scrollHeight;
  renderConvList();
}

function sendMsg(){
  if(!me||!activeConv) return;
  const inp  = document.getElementById('msgTxt');
  const text = inp.value.trim();
  if(!text) return;
  DB.messages.push({convId:activeConv.convId, from:myId(), fromName:me.name, text, ts:Date.now()});
  dbSave(); inp.value=''; openConv(activeConv);
}

/* ── YÖNETİCİ PANELİ ── */
function renderAdmin(){
  if(!me||!me.isAdmin) return;
  document.getElementById('aStats').innerHTML = [
    {n:DB.users.length,    l:'Kullanıcı', i:'👤'},
    {n:DB.listings.length, l:'İlan',      i:'🚗'},
    {n:DB.messages.length, l:'Mesaj',     i:'💬'},
  ].map(s=>`
    <div class="stat-card">
      <div class="stat-num">${s.n}</div>
      <div class="stat-lbl">${s.i} ${s.l}</div>
    </div>`).join('');

  const utb = document.getElementById('uTable').querySelector('tbody');
  utb.innerHTML = DB.users.length
    ? DB.users.map((u,i)=>`
        <tr>
          <td style="color:var(--text3)">${i+1}</td>
          <td><strong>${u.name}</strong></td>
          <td>${u.il} / ${u.ilce}</td>
          <td>${DB.listings.filter(l=>l.userId===u.id).length}</td>
          <td><button class="btn btn-danger btn-sm" onclick="banUser('${escQ(u.id)}','${escQ(u.name)}')">Çıkar</button></td>
        </tr>`).join('')
    : `<tr><td colspan="5" style="text-align:center;color:var(--text3);padding:1.5rem">Henüz kayıtlı kullanıcı yok.</td></tr>`;

  const ltb = document.getElementById('lTable').querySelector('tbody');
  ltb.innerHTML = DB.listings.length
    ? DB.listings.map(l=>`
        <tr>
          <td><strong>${l.marka} ${l.model}</strong> <span class="badge b-scale">${l.scale}</span></td>
          <td>${l.seller}${l.isAdminListing?' 👑':''}</td>
          <td>₺${l.fiyat.toLocaleString('tr-TR')}</td>
          <td><span class="badge b-loc">${l.il}</span></td>
          <td style="color:var(--text3)">${dateStr(l.ts)}</td>
          <td><button class="btn btn-danger btn-sm" onclick="delListing(${l.id})">🗑 Sil</button></td>
        </tr>`).join('')
    : `<tr><td colspan="6" style="text-align:center;color:var(--text3);padding:1.5rem">Henüz ilan yok.</td></tr>`;
}

function banUser(uid, uname){
  if(!me||!me.isAdmin){ notif('Yetkiniz yok!','err'); return; }
  if(!confirm('⚠️ "'+uname+'" adlı kullanıcıyı ve tüm ilanlarını silmek istiyor musunuz?\n\nBu işlem geri alınamaz!')) return;
  DB.listings = DB.listings.filter(l=>l.userId!==uid);
  DB.messages = DB.messages.filter(m=>!m.convId.split('__').includes(uid));
  DB.users    = DB.users.filter(u=>u.id!==uid);
  dbSave(); renderAdmin();
  notif('"'+uname+'" siteden çıkarıldı.','err');
}

/* ── BAŞLAT ── */
initGate();
// Uygulama gate ile başlar, giriş olmadan hiçbir şey görünmez
</script>
</body>
</html>

