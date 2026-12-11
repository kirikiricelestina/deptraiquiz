<!doctype html><html lang="vi"><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Quiz trắc nghiệm</title>
<style>
body{font:16px Arial;background:#eef2ff;margin:auto;max-width:800px;padding:16px;color:#172554}
section{background:white;padding:18px;margin:14px 0;border-radius:14px;box-shadow:0 2px 8px #0002}
input,select,textarea,button{width:100%;padding:11px;margin:5px 0;border:1px solid #cbd5e1;border-radius:8px;font-size:16px}
button{background:#4f46e5;color:white;border:0;cursor:pointer}
label{display:block;padding:10px;background:#f1f5f9;margin:7px 0;border-radius:8px}
h1{text-align:center}.ok{color:green}.bad{color:red}
</style>
<h1>📝 Quiz trắc nghiệm</h1>
<section>
<h2>Chọn bộ câu hỏi</h2>
<select id="bo"></select>
<input id="ten" placeholder="Tên bộ câu hỏi mới">
<button onclick="taoBo()">Tạo bộ mới</button>
</section>
<section>
<h2>Thêm câu hỏi</h2>
<input id="cau" placeholder="Nội dung câu hỏi">
<div id="chon"></div>
<input id="dung" type="number" min="1" max="4" placeholder="Đáp án đúng: 1, 2, 3 hoặc 4">
<button onclick="them()">Thêm câu hỏi</button>
<h3>Thêm nhiều câu cùng lúc</h3>
<textarea id="nhieu" rows="5"
placeholder="Câu hỏi|Đáp án 1|Đáp án 2|Đáp án 3|Đáp án 4|Số đáp án đúng"></textarea>
<button onclick="themNhieu()">Thêm hàng loạt</button>
</section>
<section>
<h2>Làm bài</h2>
<button onclick="batDau()">Bắt đầu</button>
<div id="bai"></div><p id="kq"></p>
</section>
<script>
let d=JSON.parse(localStorage.quiz||'{}'),ds=[],i=0,diem=0;
if(!Object.keys(d).length)d["Bộ đầu tiên"]=[];
const $=x=>document.getElementById(x);
function luu(){localStorage.quiz=JSON.stringify(d);nap()}
function nap(){$('bo').innerHTML=Object.keys(d).map(x=>`<option>${x}</option>`).join('')}
function taoBo(){let x=$('ten').value.trim();if(!x||d[x])return alert('Tên bộ không hợp lệ hoặc đã tồn tại');d[x]=[];$('ten').value='';luu()}
function them(){
 let q=$('cau').value.trim(),o=[1,2,3,4].map(x=>$('o'+x).value.trim()),a=+$('dung').value;
 if(!q||o.some(x=>!x)||a<1||a>4)return alert('Hãy nhập đủ thông tin');
 d[$('bo').value].push({q,o,a});$('cau').value='';o.forEach((_,x)=>$('o'+(x+1)).value='');$('dung').value='';luu()
}
function themNhieu(){
 let n=$('nhieu').value.split('\n'),s=$('bo').value,c=0;
 n.forEach(x=>{let p=x.split('|');if(p.length==6)d[s].push({q:p[0],o:p.slice(1,5),a:+p[5]}),c++});
 $('nhieu').value='';luu();alert('Đã thêm '+c+' câu')
}
function batDau(){ds=[...d[$('bo').value]].sort(()=>Math.random()-.5);i=0;diem=0;next()}
function next(){
 if(i==ds.length)return $('bai').innerHTML=`<h3>Hoàn thành: ${diem}/${ds.length}</h3>`;
 let x=ds[i];$('bai').innerHTML=`<b>${i+1}. ${x.q}</b>`+
 x.o.map((v,j)=>`<label><input type=radio name=a value=${j+1}> ${v}</label>`).join('')+
 '<button onclick="tra()">Trả lời</button>'
}
function tra(){let x=ds[i],v=document.querySelector('input[name=a]:checked');if(!v)return alert('Hãy chọn một đáp án');if(+v.value==x.a)diem++;i++;next()}
$('chon').innerHTML=[1,2,3,4].map(x=>`<input id=o${x} placeholder="Đáp án ${x}">`).join('');
nap()
</script>
