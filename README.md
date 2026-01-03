!DOCTYPE html
html lang=ar
head
meta charset=UTF-8
titleShopFreeFiretitle
meta name=viewport content=width=device-width, initial-scale=1.0
style
body{
  margin0;
  font-familyTahoma,Arial;
  directionrtl;
  background#0b0b1e;
  color#fff;
}
header{
  backgroundlinear-gradient(90deg,#ff4500,#ff0000);
  padding15px;
  text-aligncenter;
}
.card{
  background#151533;
  max-width450px;
  margin20px auto;
  padding20px;
  border-radius10px;
}
input,select,button{
  width100%;
  padding10px;
  margin-top10px;
  border-radius6px;
  bordernone;
  font-size15px;
}
button{
  background#00c8ff;
  font-weightbold;
  cursorpointer;
}
.price{
  background#222244;
  padding10px;
  margin-top10px;
  border-radius6px;
  text-aligncenter;
}
.error{
  color#ff4d4d;
  font-weightbold;
  margin-top10px;
}
.success{
  color#4dff88;
  font-weightbold;
  margin-top10px;
}
.paybox{
  background#0f1f3d;
  padding10px;
  border-radius6px;
  margin-top10px;
}
style
head
body

header
  h2ShopFreeFireh2
  pشحن جواهر فري فايرp
header

div class=card
  h3طلب شحنh3
  input id=playerId placeholder=ID اللاعب (8-10 أرقام)

  select id=diamonds onchange=updatePrice()
    option value=اختر فئة الجواهرoption
    option value=100100 جوهرةoption
    option value=200200 جوهرةoption
    option value=300300 جوهرةoption
    option value=400400 جوهرةoption
    option value=500500 جوهرةoption
  select

  div id=price class=priceالسعر -div

  select id=payment onchange=showPayment()
    option value=طريقة الدفعoption
    option value=ooredooOoredoooption
    option value=lipoooredooليبو Ooredoooption
  select

  div id=payBox class=paybox style=displaynone
    💳 رقم الدفع b0541998984b
  div

  button onclick=sendOrder()الحصول على الكودbutton
  div id=messagediv
div

div class=card
  h3استبدال كود جواهرh3
  input id=redeemCode placeholder=أدخل كود الاستبدال (16 خانة)
  button onclick=redeem()استبدالbutton
  div id=redeemMsgdiv
div

script
const prices = {100310 دج,200620 دج,300930 دج,4001240 دج,5001550 دج};
const validCodes = {
  Q4J8K2L9M1P7R3S5100,
  X9D3E6F2G8H4I1J7100,
  B2C6D9E1F5G3H7I8100,
  L1M4N7O2P5Q8R3S6100,
  T5U2V7W1X4Y9Z3A8100
};
const usedCodes = new Set();

function updatePrice(){
  const d=document.getElementById(diamonds).value;
  const p=document.getElementById(price);
  p.textContent=السعر +(prices[d]-);
}

function showPayment(){
  const m=document.getElementById(payment).value;
  document.getElementById(payBox).style.display = m blocknone;
}

function generate16(){
  let c=;
  const chars=ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789;
  for(let i=0;i16;i++){
    c+=chars[Math.floor(Math.random()chars.length)];
  }
  return c;
}

function sendOrder(){
  const id=document.getElementById(playerId).value.trim();
  const d=document.getElementById(diamonds).value;
  const m=document.getElementById(payment).value;
  const msg=document.getElementById(message);

  if(!^[0-9]{8,10}$.test(id)){
    msg.innerHTML=div class='error'✖ ID غير صحيحdiv; return;
  }
  if(!d){
    msg.innerHTML=div class='error'✖ اختر فئة الجواهرdiv; return;
  }
  if(!m){
    msg.innerHTML=div class='error'✖ اختر طريقة الدفعdiv; return;
  }

  const code = generate16();
  msg.innerHTML = `div class='success'✅ هذا هو كودك b${code}bbrيرجى تواصل في واتسابdiv`;
}

function redeem(){
  const code=document.getElementById(redeemCode).value.trim().toUpperCase();
  const r=document.getElementById(redeemMsg);

  if(!^[A-Z0-9]{16}$.test(code)){
    r.innerHTML=div class='error'✖ الكود غير صالحdiv; return;
  }
  if(!(code in validCodes)){
    r.innerHTML=div class='error'✖ الكود غير موجودdiv; return;
  }
  if(usedCodes.has(code)){
    r.innerHTML=div class='error'✖ تم استخدام هذا الكود مسبقًاdiv; return;
  }

  usedCodes.add(code);
  const gems = validCodes[code];
  r.innerHTML=`div class='success'✅ ستسلك ${gems} جوهرة خلال ساعة أو ساعتين. يرجى تواصل في واتسابdiv`;
}
script

body
html
