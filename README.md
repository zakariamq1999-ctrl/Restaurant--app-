
import zipfile
import os

# Create the Cordova project structure
project_dir = '/mnt/kimi/output/restaurant-cordova'
os.makedirs(f'{project_dir}/www', exist_ok=True)

# The optimized HTML app
html_content = '''<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta http-equiv="Content-Security-Policy" content="default-src 'self' 'unsafe-inline' 'unsafe-eval' data: gap: https://ssl.gstatic.com; style-src 'self' 'unsafe-inline'; media-src *; img-src 'self' data: content:;">
    <title>حسابات المطعم</title>
    <style>
        *{margin:0;padding:0;box-sizing:border-box;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,sans-serif;-webkit-tap-highlight-color:transparent}
        body{background:#fff;color:#000;min-height:100vh;padding-bottom:100px}
        .h{border-bottom:2px solid #000;padding:15px;display:flex;justify-content:space-between;align-items:center;position:sticky;top:0;background:#fff;z-index:100}
        .h h1{font-size:1.1rem;font-weight:bold}
        .b{background:#fff;border:2px solid #000;padding:8px 12px;border-radius:6px;cursor:pointer;font-weight:bold;font-size:0.85rem;min-width:44px;min-height:44px}
        .b.a{background:#000;color:#fff}
        .d{background:#f5f5f5;border-bottom:2px solid #000;padding:15px;display:flex;gap:10px}
        .d input{flex:1;border:2px solid #000;padding:12px;border-radius:8px;font-size:1rem;background:#fff}
        .s{padding:20px 15px;border-bottom:2px solid #000}
        .r{display:flex;justify-content:space-between;align-items:center;margin-bottom:15px}
        .r input{width:140px;border:2px solid #000;padding:12px;border-radius:8px;direction:ltr;font-size:1rem}
        .f{background:#f5f5f5;padding:15px;border-radius:8px;display:flex;justify-content:space-between;align-items:center}
        .f.n{background:#000;color:#fff}
        .fa{font-weight:bold;font-size:1.2rem;direction:ltr}
        .c{border-bottom:2px solid #000}
        .h2{background:#f5f5f5;padding:15px;display:flex;justify-content:space-between;align-items:center;cursor:pointer}
        .ct{font-weight:bold}
        .cta{font-weight:bold;direction:ltr}
        .co{display:none;padding:15px}
        .co.o{display:block}
        .il{margin-bottom:15px}
        .i{display:flex;justify-content:space-between;align-items:center;padding:12px;border:1px solid #000;border-radius:8px;margin-bottom:8px;background:#fff}
        .i.b{border-right:4px solid #000}
        html[dir="rtl"] .i.b{border-right:none;border-left:4px solid #000}
        .it{flex:1;font-size:0.95rem}
        .ia{font-weight:bold;direction:ltr;margin:0 10px}
        .id{background:#fff;border:1px solid #000;width:32px;height:32px;border-radius:6px;cursor:pointer;display:flex;align-items:center;justify-content:center;font-size:1.1rem}
        .af{display:flex;flex-direction:column;gap:10px}
        .ir{display:flex;gap:10px}
        .ir input{flex:2;border:2px solid #000;padding:12px;border-radius:8px;font-size:1rem}
        .ir input:last-child{flex:1;direction:ltr}
        .ab{background:#fff;border:2px solid #000;padding:12px;border-radius:8px;cursor:pointer;font-weight:bold;font-size:1rem;width:100%}
        .bc{display:flex;align-items:center;gap:8px;font-size:0.9rem;margin-top:5px}
        .bc input{width:20px;height:20px}
        .rc{padding:15px;border-bottom:1px solid #000;background:#f5f5f5}
        .rt{font-weight:bold;margin-bottom:10px;font-size:0.9rem}
        .rl{display:flex;flex-wrap:wrap;gap:8px}
        .ri{background:#fff;border:1px solid #000;padding:6px 12px;border-radius:20px;font-size:0.85rem;cursor:pointer}
        .es{padding:20px 15px}
        .be{width:100%;background:#fff;border:2px solid #000;padding:15px;border-radius:8px;cursor:pointer;font-weight:bold;font-size:1rem;margin-bottom:10px}
        .bb{position:fixed;bottom:0;left:0;right:0;background:#fff;border-top:2px solid #000;padding:15px;display:flex;gap:10px;z-index:100}
        .bm{flex:1;background:#fff;border:2px solid #000;padding:15px;border-radius:8px;cursor:pointer;font-weight:bold;font-size:1rem}
        .bm.p{background:#000;color:#fff}
        .t{position:fixed;bottom:100px;left:50%;transform:translateX(-50%) translateY(100px);background:#000;color:#fff;padding:15px 25px;border-radius:25px;font-weight:bold;opacity:0;transition:all 0.3s;z-index:300}
        .t.s{transform:translateX(-50%) translateY(0);opacity:1}
        .mo{display:none;position:fixed;top:0;left:0;right:0;bottom:0;background:rgba(0,0,0,0.85);z-index:200}
        .mo.s{display:block}
        .mc{background:#fff;height:100%;overflow-y:auto}
        .mh{display:flex;justify-content:space-between;align-items:center;padding:20px;border-bottom:2px solid #000;position:sticky;top:0;background:#fff}
        .dc{border:2px solid #000;border-radius:12px;padding:15px;margin:15px;cursor:pointer}
        .dd{font-weight:bold;font-size:1.1rem;margin-bottom:8px}
        .di{display:flex;justify-content:space-between;font-size:0.9rem;opacity:0.7;margin-bottom:10px}
        .del{background:#fff;border:1px solid #000;padding:8px 15px;border-radius:6px;cursor:pointer;font-size:0.85rem}
        .em{text-align:center;padding:60px 20px;opacity:0.6}
        [data-theme="dark"]{background:#000;color:#fff}
        [data-theme="dark"] .h,[data-theme="dark"] .b,[data-theme="dark"] .i,[data-theme="dark"] .ab,[data-theme="dark"] .be,[data-theme="dark"] .bm,[data-theme="dark"] .del,[data-theme="dark"] .id{background:#000;color:#fff;border-color:#fff}
        [data-theme="dark"] .d,[data-theme="dark"] .h2,[data-theme="dark"] .f,[data-theme="dark"] .rc{background:#1a1a1a}
        [data-theme="dark"] .f.n{background:#fff;color:#000}
        [data-theme="dark"] input{background:#000;color:#fff;border-color:#fff}
    </style>
</head>
<body>
    <div class="h"><h1 id="at">حسابات المطعم</h1><div><button class="b a" id="ba" onclick="sl('ar')">عربي</button><button class="b" id="bf" onclick="sl('fr')">Fr</button><button class="b" onclick="td()">⚫</button></div></div>
    <div class="d"><input type="date" id="di" onchange="cd(this.value)"><button class="b" onclick="sd()">📅</button></div>
    <div class="s"><div class="r"><span id="ls">رصيد البداية</span><input type="number" id="sd" placeholder="0.00" step="0.01" onchange="cf()"></div><div class="r"><span id="la">تغذية الخزينة</span><input type="number" id="al" placeholder="0.00" step="0.01" onchange="cf()"></div><div class="f" id="fb"><span id="lf">الرصيد النهائي</span><span class="fa" id="sf">0.00 dh</span></div></div>
    <div class="rc"><div class="rt" id="lr">مصاريف متكررة (اضغط للإضافة)</div><div class="rl" id="rl"></div></div>
    <div id="cs"></div>
    <div class="es"><button class="be" onclick="ex()" id="be">📋 نسخ بالتنسيق الكامل</button><button class="be" onclick="sw()" id="bw">📤 مشاركة واتساب</button></div>
    <div class="bb"><button class="bm" onclick="nd()" id="bn">يوم جديد</button><button class="bm p" onclick="sv()" id="bs">حفظ</button></div>
    <div class="t" id="t"></div>
    <div class="mo" id="dm"><div class="mc"><div class="mh"><h2 id="mt">الأيام المحفوظة</h2><button class="b" onclick="cm()">✕</button></div><div id="dl"></div></div></div>
    <script type="text/javascript" src="cordova.js"></script>
    <script>
        const cs=[{id:'c',a:'مشتريات المطبخ',f:'Achats cuisine'},{id:'b',a:'مشتريات المشروبات',f:'Achats boissons'},{id:'au',a:'مشتريات أخرى',f:'Autres achats'},{id:'e',a:'الطاقة',f:'Énergie'},{id:'m',a:'المعدات',f:'Matériel'},{id:'d',a:'متنوعات',f:'Divers achats'},{id:'s',a:'الرواتب والوجبات',f:'Salariés'}];
        const ri=[{c:'c',d:'pain complet',p:80,b:0},{c:'c',d:'les oeufs',p:65,b:0},{c:'c',d:'harcha maloui batbout',p:105,b:0},{c:'b',d:'orange',p:500,b:1},{c:'b',d:'banane',p:80,b:1},{c:'s',d:'repas cuisine',p:75,b:0},{c:'s',d:'repas service',p:90,b:0},{c:'s',d:'transport des chefs',p:60,b:0},{c:'s',d:'zakaria',p:15,b:0}];
        let cd=new Date().toISOString().split('T')[0],d={s:0,a:0,i:{}},l='ar';
        document.addEventListener('deviceready',inz,false);
        function inz(){document.getElementById('di').value=cd;rc();rr();ld(cd);var st=localStorage.getItem('th');if(st==='dark'){document.body.setAttribute('data-theme','dark')}}
        function rc(){document.getElementById('cs').innerHTML=cs.map(c=>`<div class="c"><div class="h2" onclick="tc('${c.id}')"><span class="ct">${l=='ar'?c.a:c.f}</span><div><span class="cta" id="to-${c.id}">0 dh</span><span style="margin-right:10px">▼</span></div></div><div class="co" id="co-${c.id}"><div class="il" id="il-${c.id}"></div><div class="af"><div class="ir"><input type="text" id="de-${c.id}" placeholder="${l=='ar'?'الوصف...':'Desc...'}"><input type="number" id="pr-${c.id}" placeholder="0.00" step="0.01"></div><label class="bc"><input type="checkbox" id="ch-${c.id}"><span>${l=='ar'?'• للمشروبات':'• boissons'}</span></label><button class="ab" onclick="ad('${c.id}')">${l=='ar'?'+ إضافة':'+ Ajouter'}</button></div></div></div>`).join('')}
        function rr(){document.getElementById('rl').innerHTML=ri.map((r,i)=>`<span class="ri" onclick="ar(${i})">${r.d} (${r.p}dh)</span>`).join('')}
        function tc(i){document.getElementById('co-'+i).classList.toggle('o')}
        function ad(cid){const de=document.getElementById('de-'+cid).value.trim(),pr=parseFloat(document.getElementById('pr-'+cid).value),bo=document.getElementById('ch-'+cid).checked;if(!de||isNaN(pr))return sh(l=='ar'?'أدخل الوصف والسعر':'Entrez desc et prix');if(!d.i[cid])d.i[cid]=[];d.i[cid].push({de,pr,bo});document.getElementById('de-'+cid).value='';document.getElementById('pr-'+cid).value='';document.getElementById('ch-'+cid).checked=false;ri(cid);cf();sh('✓');if(navigator.vibrate)navigator.vibrate(50)}
        function ar(ix){const r=ri[ix];if(!d.i[r.c])d.i[r.c]=[];d.i[r.c].push({de:r.d,pr:r.p,bo:r.b});ri(r.c);cf();sh('✓');if(navigator.vibrate)navigator.vibrate(50)}
        function ri(cid){const it=d.i[cid]||[];document.getElementById('il-'+cid).innerHTML=it.map((it,ix)=>`<div class="i ${it.bo?'b':''}"><span class="it">${it.bo?'• ':''}${it.de}</span><span class="ia">${it.pr.toFixed(2)}</span><button class="id" onclick="dl('${cid}',${ix})">×</button></div>`).join('');const to=it.reduce((a,b)=>a+b.pr,0);document.getElementById('to-'+cid).textContent=to.toFixed(2)+' dh'}
        function dl(cid,ix){d.i[cid].splice(ix,1);ri(cid);cf()}
        function cf(){const s=parseFloat(document.getElementById('sd').value)||0,a=parseFloat(document.getElementById('al').value)||0;d.s=s;d.a=a;let t=0;cs.forEach(c=>{const it=d.i[c.id]||[];t+=it.reduce((a,b)=>a+b.pr,0)});const f=s+a-t;document.getElementById('sf').textContent=f.toFixed(2)+' dh';document.getElementById('fb').className=f<0?'f n':'f'}
        function sv(){const al=JSON.parse(localStorage.getItem('rd')||'{}');al[cd]=JSON.parse(JSON.stringify(d));localStorage.setItem('rd',JSON.stringify(al));sh(l=='ar'?'✓ تم الحفظ':'✓ Sauvegardé');if(navigator.vibrate)navigator.vibrate([50,50])}
        function ld(dt){cd=dt;const al=JSON.parse(localStorage.getItem('rd')||'{}');d=al[dt]||{s:0,a:0,i:{}};document.getElementById('sd').value=d.s||'';document.getElementById('al').value=d.a||'';cs.forEach(c=>ri(c.id));cf()}
        function nd(){ld(new Date().toISOString().split('T')[0]);sh(l=='ar'?'يوم جديد':'Nouveau jour')}
        function ex(){let t=`*${cd}*\\n*Solde départ = ${(d.s||0).toFixed(2)}*\\n*_______________________________*\\n*Alimentation de la caisse = ${(d.a||0).toFixed(2)}*\\n*_______________________________*\\n`;cs.forEach(c=>{const it=d.i[c.id]||[];if(it.length){t+=`*${c.f}*\\n\\n`;it.forEach(i=>t+=`${i.bo?'• ':''}${i.de} = ${i.pr.toFixed(2)}\\n`);const to=it.reduce((a,b)=>a+b.pr,0);t+=`\\n*Total = ${to.toFixed(2)}*\\n*_______________________________*\\n`}});const f=parseFloat(document.getElementById('sf').textContent)||0;t+=`*Solde final = ${f.toFixed(2)} dh*\\n*la caisse = dh*`;if(window.cordova&&cordova.plugins&&cordova.plugins.clipboard){cordova.plugins.clipboard.copy(t.replace(/\\n/g,'\n'),()=>sh('✓'),()=>sh('✗'))}else{navigator.clipboard.writeText(t.replace(/\\n/g,'\n')).then(()=>sh('✓'))}}
        function sw(){const t=ex();window.open('https://wa.me/?text='+encodeURIComponent(t),'_system')}
        function sd(){const al=JSON.parse(localStorage.getItem('rd')||'{}'),ds=Object.keys(al).sort().reverse();let h='';if(!ds.length)h=`<div class="em">${l=='ar'?'لا توجد أيام':'Aucun jour'}</div>`;else h=ds.map(d=>{let t=0,c=0;cs.forEach(x=>{const it=al[d].i[x.id]||[];t+=it.reduce((a,b)=>a+b.pr,0);c+=it.length});return`<div class="dc" onclick="ld('${d}');cm()"><div class="dd">${d}</div><div class="di"><span>${l=='ar'?'الإجمالي:':'Total:'} ${t.toFixed(2)} dh</span><span>${c} ${l=='ar'?'عنصر':'items'}</span></div><button class="del" onclick="event.stopPropagation();dd('${d}')">${l=='ar'?'حذف':'Supprimer'}</button></div>`}).join('');document.getElementById('dl').innerHTML=h;document.getElementById('dm').classList.add('s')}
        function cm(){document.getElementById('dm').classList.remove('s')}
        function dd(dt){if(!confirm(l=='ar'?'هل أنت متأكد؟':'Êtes-vous sûr?'))return;const al=JSON.parse(localStorage.getItem('rd')||'{}');delete al[dt];localStorage.setItem('rd',JSON.stringify(al));sd();if(cd===dt){d={s:0,a:0,i:{}};ld(dt)}}
        function sl(ln){l=ln;document.documentElement.dir=l=='ar'?'rtl':'ltr';document.getElementById('ba').className=l=='ar'?'b a':'b';document.getElementById('bf').className=l=='fr'?'b a':'b';const tx={ar:['حسابات المطعم','رصيد البداية','تغذية الخزينة','الرصيد النهائي','مصاريف متكررة (اضغط للإضافة)','يوم جديد','حفظ','الأيام المحفوظة','📋 نسخ بالتنسيق الكامل','📤 مشاركة واتساب'],fr:['Comptes Restaurant','Solde départ','Alimentation caisse','Solde final','Dépenses récurrentes (cliquez pour ajouter)','Nouveau jour','Sauvegarder','Jours sauvegardés','📋 Copier format complet','📤 Partager WhatsApp']};const t=tx[l];document.getElementById('at').textContent=t[0];document.getElementById('ls').textContent=t[1];document.getElementById('la').textContent=t[2];document.getElementById('lf').textContent=t[3];document.getElementById('lr').textContent=t[4];document.getElementById('bn').textContent=t[5];document.getElementById('bs').textContent=t[6];document.getElementById('mt').textContent=t[7];document.getElementById('be').textContent=t[8];document.getElementById('bw').textContent=t[9];rc();rr();cs.forEach(c=>ri(c.id))}
        function td(){const is=document.body.hasAttribute('data-theme');if(is){document.body.removeAttribute('data-theme');localStorage.setItem('th','light')}else{document.body.setAttribute('data-theme','dark');localStorage.setItem('th','dark')}}
        function sh(m){const t=document.getElementById('t');t.textContent=m;t.classList.add('s');setTimeout(()=>t.classList.remove('s'),2000)}
        document.addEventListener('keypress',function(e){if(e.key==='Enter'&&e.target.type==='number'){const c=e.target.id.replace('pr-','');if(c)ad(c)}})
    </script>
</body>
</html>'''

# config.xml for Cordova
config_xml = '''<?xml version='1.0' encoding='utf-8'?>
<widget id="com.restaurant.expense" version="1.0.0" xmlns="http://www.w3.org/ns/widgets" xmlns:cdv="http://cordova.apache.org/ns/1.0">
    <name>حسابات المطعم</name>
    <description>Restaurant Expense Tracker</description>
    <author email="app@restaurant.com" href="https://restaurant.com">Restaurant App</author>
    <content src="index.html" />
    <access origin="*" />
    <allow-intent href="http://*/*" />
    <allow-intent href="https://*/*" />
    <allow-intent href="tel:*" />
    <allow-intent href="sms:*" />
    <allow-intent href="mailto:*" />
    <allow-intent href="geo:*" />
    <platform name="android">
        <preference name="android-minSdkVersion" value="22" />
        <preference name="android-targetSdkVersion" value="33" />
        <preference name="AndroidXEnabled" value="true" />
        <icon src="www/icon.png" density="ldpi" />
        <icon src="www/icon.png" density="mdpi" />
        <icon src="www/icon.png" density="hdpi" />
        <icon src="www/icon.png" density="xhdpi" />
        <icon src="www/icon.png" density="xxhdpi" />
        <icon src="www/icon.png" density="xxxhdpi" />
    </platform>
    <preference name="Orientation" value="portrait" />
    <preference name="Fullscreen" value="false" />
    <preference name="DisallowOverscroll" value="true" />
    <preference name="BackgroundColor" value="0xffffffff" />
    <plugin name="cordova-plugin-clipboard" spec="^1.3.0" />
    <plugin name="cordova-plugin-vibration" spec="^3.1.1" />
    <plugin name="cordova-plugin-inappbrowser" spec="^5.0.0" />
</widget>'''

# README with build instructions
readme = '''طريقة بناء تطبيق حسابات المطعم - APK
=====================================

الطريقة 1: VoltBuilder (الأسهل - من الهاتف)
-------------------------------------------
1. افتح: https://volt.build
2. سجل حساب مجاني
3. اضغط "Upload Project"
4. ارفع هذا الملف ZIP كاملاً
5. اضغط "Build Android"
6. انتظر 2 دقيقة
7. حمل ملف APK
8. ثبته على هاتفك

الطريقة 2: Cordova CLI (من الكمبيوتر)
-------------------------------------
1. نصب Node.js: https://nodejs.org
2. افتح Terminal/CMD واكتب:
   npm install -g cordova
3. أنشئ مشروع:
   cordova create restaurant-app com.restaurant.expense "حسابات المطعم"
4. ادخل المجلد:
   cd restaurant-app
5. استبدل محتوى www/ بالملفات المرفقة
6. أضف Android:
   cordova platform add android
7. بني APK:
   cordova build android
8. الملف سيكون في:
   platforms/android/app/build/outputs/apk/debug/app-debug.apk

ملاحظات:
- التطبيق يعمل بدون إنترنت
- البيانات تُحفظ في ذاكرة الهاتف
- يدعم العربية والفرنسية
'''

# Save files
with open(f'{project_dir}/www/index.html', 'w', encoding='utf-8') as f:
    f.write(html_content)

with open(f'{project_dir}/config.xml', 'w', encoding='utf-8') as f:
    f.write(config_xml)

with open(f'{project_dir}/README.txt', 'w', encoding='utf-8') as f:
    f.write(readme)

# Create ZIP file
zip_path = '/mnt/kimi/output/restaurant-cordova.zip'
with zipfile.ZipFile(zip_path, 'w', zipfile.ZIP_DEFLATED) as zipf:
    for root, dirs, files in os.walk(project_dir):
        for file in files:
            file_path = os.path.join(root, file)
            arcname = os.path.relpath(file_path, project_dir)
            zipf.write(file_path, arcname)

print("✅ تم إنشاء حزمة Cordova جاهزة!")
print(f"📦 الملف: restaurant-cordova.zip")
print("\n🚀 الطريقة الأسهل (من هاتفك):")
print("1. افتح: https://volt.build")
print("2. سجل حساب مجاني")
print("3. ارفع ملف restaurant-cordova.zip")
print("4. اضغط Build Android")
print("5. حمل APK بعد 2 دقيقة!")
print("\n📱 أو استخدم الطريقة الثانية في README.txt")
