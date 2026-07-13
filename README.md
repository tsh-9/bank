const data=[{b:'الأهلي',a:'76000000030302',i:'SA0610000076000000030302'},{b:'الراجحي',a:'618608016004966',i:'SA6080000618608016004966',a2:'618000010006086282661',i2:'SA0780000618608016282661',c:'19671055'},{b:'الإنماء',a:'68200438084000',i:'SA8205000068200438084000'},{b:'الرياض',a:'1882721489940',i:'SA8220000001882721489940'},{b:'البلاد',a:'76000000030302',i:'SA0610000076000000030302'},{b:'برق (العربي)',a:'991100099677504',i:'SA0530100991100099677504'}];
const cards=document.getElementById('cards');
function copy(t){navigator.clipboard.writeText(t);alert('تم النسخ');}
function render(f=''){cards.innerHTML='';data.filter(x=>x.b.includes(f)).forEach(x=>{let h=`<div class=card><h2>${x.b}</h2>`;
[['رقم الحساب',x.a],['الآيبان',x.i],['رقم الحساب 2',x.a2],['الآيبان 2',x.i2],['رقم العميل',x.c]].forEach(r=>{if(r[1])h+=`<div class=row><span>${r[0]}</span><code>${r[1]}</code><button onclick="copy('${r[1]}')">نسخ</button></div>`});
h+=`<button onclick="copy(JSON.stringify(${JSON.stringify(x)}))">نسخ بيانات البنك</button></div>`;cards.innerHTML+=h;});}
q.oninput=e=>render(e.target.value);render();
