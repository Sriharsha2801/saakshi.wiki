Welcome to the saakshi wiki!
<!doctype html><html><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Saakshi</title>
<style>body{font-family:system-ui;max-width:520px;margin:auto;padding:16px;background:#f6f7f9}button,select,input{font-size:18px;padding:12px;margin:4px 0;width:100%;box-sizing:border-box;border-radius:10px;border:1px solid #bbb}button{background:#0b5ed7;color:#fff;border:0}.card{background:#fff;padding:14px;border-radius:12px;margin:10px 0}.warn{color:#b00020}.big{font-size:22px;font-weight:700}</style></head><body>
<h2>Saakshi – voice witness</h2>
<select id=lang><option value="en-IN">English</option><option value="hi-IN">हिंदी</option><option value="te-IN">తెలుగు</option></select>
<select id=mode><option value=loan>Loan</option><option value=wage>Wages</option></select>
<button id=mic>🎤 Speak</button>
<div class=card>Heard: <span id=heard>-</span></div>
<div class=card id=loan>Amount ₹<input id=amt type=number> Rate % per month <input id=rate type=number step=any> Months <input id=mon type=number> Payment mode <select id=pay><option>UPI/Bank</option><option>Cash</option></select> Interest <select id=kind><option value=s>Simple</option><option value=c>On interest too</option></select></div>
<div class=card id=wage style=display:none>Rate per day ₹<input id=wr type=number> Days <input id=wd type=number> Advance ₹<input id=wa type=number></div>
<button id=calc>Check</button>
<div class=card id=out></div>
<button id=save>Both agree – save witness record</button>
<div class=card id=rec></div>
<script>
const $=i=>document.getElementById(i),inr=n=>'₹'+Math.round(n).toLocaleString('en-IN');
const W={lakh:1e5,'लाख':1e5,'లక్ష':1e5,thousand:1e3,'हज़ार':1e3,'हजार':1e3,'వేల':1e3};
let text='';
$('mode').onchange=()=>{$('loan').style.display=$('mode').value=='loan'?'':'none';$('wage').style.display=$('mode').value=='wage'?'':'none'};
$('mic').onclick=()=>{const R=window.SpeechRecognition||window.webkitSpeechRecognition;if(!R)return alert('Use Chrome');
const r=new R();r.lang=$('lang').value;r.onresult=e=>{text=e.results[0][0].transcript;$('heard').textContent=text;parse(text)};r.start()};
function parse(t){t=t.toLowerCase().replace(/,/g,'');
if($('mode').value=='loan'){let m=t.match(/(\d+\.?\d*)\s*(lakh|लाख|లక్ష|thousand|हज़ार|हजार|వేల)?/);
if(m)$('amt').value=m[1]*(W[m[2]]||1);
m=t.match(/(\d+\.?\d*)\s*(%|percent|per cent|प्रतिशत|सैकड़ा|శాతం)/);if(m)$('rate').value=m[1];
m=t.match(/(\d+)\s*(month|months|महीने|महीना|నెల)/);if(m)$('mon').value=m[1]}
else{let m=t.match(/(\d+)\s*(per day|a day|रोज|రోజుకు|daily)/);if(m)$('wr').value=m[1];
m=t.match(/(\d+)\s*(days|day|दिन|రోజులు)/);if(m)$('wd').value=m[1];
m=t.match(/advance\s*(\d+)|(\d+)\s*(advance|एडवांस|అడ్వాన్స్)/);if(m)$('wa').value=m[1]||m[2]}}
function say(s){const u=new SpeechSynthesisUtterance(s);u.lang=$('lang').value;speechSynthesis.speak(u)}
$('calc').onclick=()=>{let s='',w='';
if($('mode').value=='loan'){const P=+$('amt').value,r=$('rate').value/100,n=+$('mon').value;
const tot=$('kind').value=='s'?P*(1+r*n):P*Math.pow(1+r,n);
s=`Loan ${inr(P)} at ${$('rate').value}% per month for ${n} months. Interest ${inr(tot-P)}. Total to repay ${inr(tot)}. That is about ${Math.round(r*1200)}% a year.`;
if($('pay').value=='Cash'&&P>=20000)w='⚠ Cash loans of ₹20,000 or more can cause tax trouble for the borrower. Use UPI or bank.';
if(r*12>.24)w+=' ⚠ High rate (not a legal limit). Think before agreeing.'}
else{const a=$('wr').value*$('wd').value,b=+$('wa').value;s=`Total ${inr(a)}. Advance ${inr(b)}. Balance due ${inr(a-b)}.`}
$('out').innerHTML=`<div class=big>${s}</div><div class=warn>${w}</div>`;say(s+' '+w.replace(/⚠/g,''))};
$('save').onclick=async()=>{const rec=JSON.stringify({time:new Date().toISOString(),said:text,terms:$('out').innerText});
const h=await crypto.subtle.digest('SHA-256',new TextEncoder().encode(rec));
const hex=[...new Uint8Array(h)].map(b=>b.toString(16).padStart(2,'0')).join('');
$('rec').innerHTML=`Saved (demo). Both parties hold this record.<br>Time: ${new Date().toLocaleString('en-IN')}<br>Fingerprint (SHA-256): <small>${hex}</small><br><small>Supporting record, not legal advice. Prototype: audio storage and OTP are the next step.</small>`};
</script></body></html>