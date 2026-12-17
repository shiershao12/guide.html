<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover">
<meta name="theme-color" content="#0f9d7a">
<title>GitHub 使用说明书</title>
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
html,body{margin:0;padding:0;}
body{
  font-family:-apple-system,BlinkMacSystemFont,"PingFang SC","Microsoft YaHei",sans-serif;
  background:#f2f5f7;color:#1f2937;font-size:15px;line-height:1.65;
  padding-top:calc(52px + env(safe-area-inset-top));
  padding-bottom:calc(24px + env(safe-area-inset-bottom));
}
.topbar{
  position:fixed;top:0;left:0;right:0;z-index:100;
  min-height:52px;padding-top:env(safe-area-inset-top);
  background:linear-gradient(135deg,#0f9d7a,#0b7c60);
  color:#fff;display:flex;align-items:center;justify-content:space-between;
  padding-left:14px;padding-right:10px;box-shadow:0 2px 8px rgba(0,0,0,.12);
}
.brand{font-size:16px;font-weight:700;}
.top-btn{
  background:rgba(255,255,255,.2);border:none;color:#fff;
  padding:6px 10px;border-radius:8px;font-size:12.5px;font-family:inherit;cursor:pointer;
}
.page{padding:12px;}
.card{background:#fff;border-radius:14px;padding:14px;margin-bottom:12px;box-shadow:0 1px 4px rgba(0,0,0,.06);}
h1{font-size:19px;margin:0 0 10px;color:#0b7c60;}
h2{font-size:15.5px;margin:0 0 8px;color:#111827;}
ol,ul{margin:0 0 8px;padding-left:20px;}
li{margin-bottom:6px;}
code{background:#f1f5f9;padding:2px 6px;border-radius:6px;font-size:13px;color:#0f766e;word-break:break-all;}
/* 说明与为什么 */
.why{
  background:#f0fdf9;border-left:4px solid #0f9d7a;border-radius:10px;
  padding:10px 12px;margin:8px 0;font-size:12.5px;color:#374151;line-height:1.7;
}
.why b{color:#0b7c60;display:block;margin-bottom:3px;}
.why.amber{background:#fffbeb;border-left-color:#f59e0b;}
.why.amber b{color:#92400e;}
/* 提问 */
.ask-row{display:flex;gap:8px;margin-top:8px;}
.ask-row input{
  flex:1;border:1px solid #e5e7eb;border-radius:10px;padding:11px 12px;
  font-size:14.5px;font-family:inherit;background:#f9fafb;outline:none;
}
.ask-row input:focus{border-color:#0f9d7a;background:#fff;}
.btn{
  border:none;border-radius:10px;padding:11px 15px;font-size:14px;font-weight:600;
  cursor:pointer;background:#0f9d7a;color:#fff;font-family:inherit;
}
.btn:active{opacity:.85;}
.btn.ghost{background:#eef2f3;color:#374151;}
.btn.small{padding:7px 11px;font-size:12.5px;border-radius:8px;}
.btn.block{width:100%;display:block;}
.answer-box{background:#f8fafc;border:1px solid #e2e8f0;border-radius:11px;padding:12px;margin-top:10px;font-size:13.5px;line-height:1.75;}
.answer-box h4{margin:0 0 6px;font-size:14px;color:#0b7c60;}
.answer-box p{margin:0 0 6px;}
.answer-box .why-inline{font-size:12.5px;color:#6b7280;}
.history-item{
  border:1px solid #eef2f3;border-radius:10px;padding:9px 11px;margin-top:8px;
  font-size:13px;cursor:pointer;background:#fff;
}
.history-item:active{background:#f0fdf9;}
.history-q{font-weight:600;color:#111827;}
.history-a{font-size:12px;color:#6b7280;margin-top:2px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
table{width:100%;border-collapse:collapse;font-size:13px;}
th,td{border-bottom:1px solid #eef2f3;padding:7px 4px;text-align:left;vertical-align:top;}
th{color:#6b7280;font-weight:600;}
.tip{background:#fffbeb;border:1px solid #fde68a;color:#78350f;border-radius:10px;padding:10px 12px;font-size:12.5px;margin-top:8px;line-height:1.7;}
/* 模态 */
.modal-mask{position:fixed;inset:0;background:rgba(0,0,0,.5);z-index:200;display:flex;align-items:flex-end;justify-content:center;}
.modal{background:#fff;width:100%;max-width:560px;border-radius:18px 18px 0 0;padding:16px;max-height:90vh;overflow-y:auto;padding-bottom:calc(16px + env(safe-area-inset-bottom));}
.modal-head{font-size:16.5px;font-weight:700;margin-bottom:12px;display:flex;justify-content:space-between;align-items:center;}
.close{border:none;background:#f1f5f9;width:30px;height:30px;border-radius:50%;font-size:14px;color:#6b7280;cursor:pointer;font-family:inherit;}
.toast{
  position:fixed;bottom:40px;left:50%;transform:translateX(-50%) translateY(16px);
  background:rgba(0,0,0,.82);color:#fff;padding:9px 16px;border-radius:18px;
  font-size:13px;opacity:0;transition:.25s;z-index:300;pointer-events:none;white-space:nowrap;
}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0);}
</style>
</head>
<body>

<header class="topbar">
  <div class="brand">📘 GitHub 使用说明书</div>
  <button class="top-btn" id="genGuideImgBtn">🖼️ 生成速查图</button>
</header>

<main class="page">

  <div class="card">
    <h1>先看懂 4 个概念</h1>
    <div class="why">
      <b>为什么先讲概念</b>
      后面所有步骤都是在操作这 4 样东西。概念不清，容易把文件名、分支、链接搞混。
    </div>
    <table>
      <tr><th>名词</th><th>人话解释</th></tr>
      <tr><td>GitHub 仓库</td><td>一个网盘文件夹，放你的网页代码</td></tr>
      <tr><td><code>index.html</code></td><td>唯一入口文件，HTML+CSS+JS 都写里面</td></tr>
      <tr><td>GitHub Pages</td><td>免费把仓库变成网址，手机能打开</td></tr>
      <tr><td><code>localStorage</code></td><td>数据存在当前手机浏览器，关掉刷新不丢；换浏览器/清缓存会丢</td></tr>
    </table>
  </div>

  <!-- 提问输入框 -->
  <div class="card">
    <h2>❓ 有问题直接问</h2>
    <div class="why">
      <b>说明</b>
      这是本地关键词问答，不联网、不是 AI。能回答本说明书里的常见问题：404、index.html、Pages、微信打不开、数据不互通、备份、更新没生效等。
      <b>为什么</b>
      本地问答不依赖网络和账号，微信里也能用；但回答范围只限说明书内容，拿不准的请复制问题去问别人或查官方文档。
    </div>
    <div class="ask-row">
      <input type="text" id="askInput" placeholder="例如：为什么打不开 404？微信里数据为什么没有？">
      <button class="btn" id="askBtn">提问</button>
    </div>
    <div id="answerArea"></div>
    <div id="historyArea"></div>
  </div>

  <div class="card">
    <h2>1. 新建仓库</h2>
    <ol>
      <li>GitHub 右上角 <code>+</code> → New repository</li>
      <li>仓库名英文小写，如 <code>family-health</code></li>
      <li>选 Public → Create repository</li>
    </ol>
    <div class="why">
      <b>为什么</b>
      仓库就是放代码的文件夹；英文小写是为了网址干净、不容易出错。选 Public 是因为免费 GitHub Pages 对公开仓库最稳，私有仓库 Pages 有条件限制。
    </div>
  </div>

  <div class="card">
    <h2>2. 放代码</h2>
    <ol>
      <li>Add file → Create new file</li>
      <li>文件名严格填 <code>index.html</code></li>
      <li>粘贴完整代码 → Commit changes</li>
    </ol>
    <div class="why amber">
      <b>为什么文件名必须叫 index.html</b>
      GitHub Pages 默认只把根目录的 index.html 当首页。如果叫 index.html.html、或放进子文件夹，打开就会 404。改代码时进仓库点 index.html → 铅笔 ✏️ → 全选删旧 → 粘新 → Commit changes。
    </div>
  </div>

  <div class="card">
    <h2>3. 开启 Pages 拿网址</h2>
    <ol>
      <li>Settings → Pages</li>
      <li>Source：Deploy from a branch</li>
      <li>Branch：main，目录 / (root) → Save</li>
      <li>等 1～2 分钟，得到网址：<br><code>https://用户名.github.io/仓库名/</code></li>
    </ol>
    <div class="why">
      <b>为什么</b>
      Pages 是把仓库里的静态文件发布成网址的服务。选 main 分支和 / (root) 是因为你的 index.html 在根目录。保存后有 1～2 分钟延迟，这是正常的。
    </div>
  </div>

  <div class="card">
    <h2>4. 手机使用</h2>
    <ul>
      <li>安卓 Chrome 打开 → ⋮ → 添加到主屏幕</li>
      <li>以后固定从主屏幕图标进</li>
      <li>微信里能打开看，但数据和 Chrome 不互通</li>
    </ul>
    <div class="why amber">
      <b>为什么微信和 Chrome 数据不互通</b>
      localStorage 是按“浏览器 + 网址”隔离存的。微信内置浏览器和 Chrome 是两套存储，所以在微信里记的数据，Chrome 里看不到。长期记录固定用 Chrome 主屏幕图标，微信只用来转发链接和看图片。
    </div>
  </div>

  <div class="card">
    <h2>5. 备份与换手机</h2>
    <ul>
      <li>旧手机：💾 备份 → 下载 .json 或复制备份文本存微信收藏</li>
      <li>新手机：打开同网址 → 粘贴备份文本 → 覆盖/合并导入</li>
      <li>备份是数据，不是代码</li>
    </ul>
    <div class="why">
      <b>为什么还要“粘贴文本”</b>
      微信里经常选不到 .json 文件，所以同时提供复制文本的方式。备份只包含你在页面里填的数据，不包含网页代码；代码在 GitHub 仓库里，不用备份。
    </div>
  </div>

  <div class="card">
    <h2>6. 避坑清单</h2>
    <ul>
      <li>入口必须根目录 <code>index.html</code>，不能 <code>index.html.html</code>、不能子文件夹</li>
      <li>复制代码前关自动翻译，防止标签被翻坏</li>
      <li>微信不能直接开本地 html，必须网址访问</li>
      <li>图片压缩后再存，定期导出备份</li>
      <li>本工具不是医疗器械，急症打 120 或就医</li>
    </ul>
    <div class="why amber">
      <b>为什么自动翻译会弄坏页面</b>
      浏览器翻译会把 <code>&lt;head&gt;</code> 这类标签也翻译成中文，代码结构就坏了，页面可能空白或报错。复制代码前先关翻译，或点“查看原文”。
    </div>
  </div>

  <div class="card">
    <h2>7. 常见问题速查</h2>
    <table>
      <tr><th>现象</th><th>先查什么</th></tr>
      <tr><td>404</td><td>Pages 是否开启、分支 main/root、文件名 index.html、等 2 分钟</td></tr>
      <tr><td>页面空白/坏页</td><td>代码是否完整、是否被自动翻译改标签</td></tr>
      <tr><td>改了没变</td><td>等 1～2 分钟、刷新缓存、无痕测试</td></tr>
      <tr><td>保存失败</td><td>localStorage 满，先导出后删带图旧记录</td></tr>
      <tr><td>微信打不开语音</td><td>微信 WebView 不支持语音识别，用 Chrome 或键盘语音输入</td></tr>
    </table>
    <div class="why">
      <b>为什么改代码后页面没变化</b>
      GitHub Pages 发布有延迟，手机浏览器还有缓存。先等 1～2 分钟，再下拉刷新；还不行用无痕模式打开测试，排除缓存问题。
    </div>
  </div>

  <div class="card">
    <h2>🖼️ 生成图片</h2>
    <div class="why">
      <b>说明</b>
      可以把“速查图”或“当前问答”生成图片，长按保存发微信，方便给别人看或自己存相册。
      <b>为什么</b>
      纯本地 canvas 画图，不依赖外部服务，微信里也能长按保存。
    </div>
    <button class="btn block" id="genGuideImgBtn2">生成说明书速查图</button>
    <button class="btn ghost block" id="genAnswerImgBtn" style="margin-top:8px">生成当前回答图</button>
  </div>

</main>

<div id="modalRoot"></div>

<script>
/* ============================================================
   GitHub 使用说明书（本地单文件）
   功能：分步说明 + 为什么 + 本地问答 + 生成图片
   不联网、不是 AI，问答范围只限本说明书内容
   ============================================================ */

const $ = s => document.querySelector(s);
const esc = s => String(s == null ? '' : s).replace(/[&<>"']/g, c => ({
  '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'
}[c]));

function toast(msg){
  const t = document.createElement('div');
  t.className = 'toast';
  t.textContent = msg;
  document.body.appendChild(t);
  requestAnimationFrame(() => t.classList.add('show'));
  setTimeout(() => { t.classList.remove('show'); setTimeout(() => t.remove(), 250); }, 1900);
}

/* ---------------- 本地问答库 ---------------- */
const QA = [
  {
    q:'为什么打不开 / 404',
    keys:['404','打不开','找不到','页面不存在','not found'],
    answer:'先查四件事：① Settings→Pages 是否已开启；② 分支是否 main、目录是否 / (root)；③ 文件名是否根目录的 index.html，不能是 index.html.html 或放子文件夹；④ 刚保存要等 1～2 分钟。',
    why:'Pages 只把根目录的 index.html 当首页；发布和缓存都有延迟，所以先按顺序排除。'
  },
  {
    q:'index.html 文件名问题',
    keys:['index','文件名','html.html','子文件夹','根目录'],
    answer:'入口文件名必须严格是 index.html，放在仓库根目录。不要叫 index.html.html，不要放进子文件夹，不要叫 index (1).html。',
    why:'GitHub Pages 默认只认根目录的 index.html 作为首页入口。'
  },
  {
    q:'Pages 怎么开启',
    keys:['pages','开启','settings','分支','branch','main','root','发布'],
    answer:'仓库 Settings → Pages → Source 选 Deploy from a branch → Branch 选 main、目录选 / (root) → Save。等 1～2 分钟，网址一般是 https://用户名.github.io/仓库名/。',
    why:'Pages 是把仓库静态文件发布成网址的免费服务，选 main + root 是因为你的 index.html 在根目录。'
  },
  {
    q:'为什么更新代码没生效',
    keys:['没生效','没变化','更新','缓存','刷新','改了没变','延迟'],
    answer:'先等 1～2 分钟再刷新；手机浏览器有缓存，下拉刷新或关闭重开；还不行用无痕模式打开测试。确认 Commit 已经提交成功。',
    why:'GitHub Pages 发布有延迟，浏览器也会缓存旧页面。'
  },
  {
    q:'微信里为什么打不开 / 数据不互通',
    keys:['微信','不互通','数据没有','另一个浏览器','chrome','主屏幕'],
    answer:'微信内置浏览器和 Chrome 是两套存储，localStorage 按“浏览器+网址”隔离，所以数据不互通。长期记录固定用 Chrome 打开并添加到主屏幕；微信只用来转发链接和看图。微信不能直接打开本地 html，必须通过网址访问。',
    why:'localStorage 存在各自浏览器里，换浏览器就等于换了一份空数据。'
  },
  {
    q:'自动翻译把页面弄坏',
    keys:['翻译','自动翻译','标签','head','空白','坏页','乱码'],
    answer:'复制代码前先关闭浏览器自动翻译，或点“查看原文”。自动翻译会把 <head> 这类标签翻成中文，代码结构就坏了，页面可能空白或报错。',
    why:'翻译工具改的是页面文本，标签被改后浏览器无法正确解析。'
  },
  {
    q:'怎么备份 / 换手机',
    keys:['备份','导出','导入','换手机','json','粘贴','文本','收藏'],
    answer:'旧手机：页面右上角备份 → 下载 .json，或“显示备份文本”→复制存微信收藏。新手机：打开同网址 → 备份 → 粘贴文本 → 覆盖/合并导入。微信里选不到 .json 就用粘贴文本。',
    why:'备份只保存你填的数据，不含代码；代码在 GitHub 仓库里。粘贴文本是为了兼容微信选不到文件的情况。'
  },
  {
    q:'保存失败 / 存储满了',
    keys:['保存失败','存储','满','localstorage','空间','图片'],
    answer:'先导出备份，再删除带照片的旧记录。图片已压缩到最大宽 800px，但记录多了仍会占空间，建议定期导出后清理不需要的旧图。',
    why:'localStorage 容量有限，base64 图片最占空间。'
  },
  {
    q:'添加到主屏幕',
    keys:['主屏幕','添加到','桌面','图标','安卓','手机'],
    answer:'安卓 Chrome 打开网址 → 菜单 ⋮ → 添加到主屏幕 → 命名。以后从主屏幕图标进，数据固定在 Chrome 里。',
    why:'主屏幕图标用的还是 Chrome 的存储，比每次从微信点链接更稳定。'
  },
  {
    q:'Public 还是 Private',
    keys:['public','private','私有','公开','仓库'],
    answer:'免费 GitHub Pages 用 Public 最稳；Private 仓库的 Pages 有条件限制。个人工具用 Public 即可，不要往代码里写密码或隐私数据。',
    why:'Pages 免费方案主要面向公开仓库，私有仓库可能无法发布或需要付费方案。'
  },
  {
    q:'为什么微信不能直接打开本地 html',
    keys:['本地','html','文件','直接打开','网址'],
    answer:'微信不能直接打开手机里的本地 html 文件，必须通过网址访问。所以代码要放到 GitHub Pages 拿到网址，再在微信里打开链接。',
    why:'微信内置浏览器只加载网络地址，不随便执行本地文件。'
  },
  {
    q:'语音为什么在微信里用不了',
    keys:['语音','麦克风','识别','微信语音'],
    answer:'微信内置浏览器对语音识别接口支持不完整，直接点麦克风可能失败。用 Chrome 打开，或点“用输入法语音”，把光标放进输入框用键盘上的语音输入。',
    why:'语音识别依赖浏览器 Web Speech API，微信 WebView 支持不完整。'
  },
  {
    q:'这个问答是 AI 吗',
    keys:['ai','联网','智能','机器人','模型'],
    answer:'不是。这是本地关键词匹配问答，不联网、不调用 AI，只能回答本说明书里的常见问题。拿不准的问题请复制去问别人或查 GitHub 官方文档。',
    why:'单文件本地页面没有后端和密钥，不能联网调用大模型；关键词匹配更稳定、微信里也能用。'
  }
];

let currentQA = null;
let recentHistory = [];

function loadHistory(){
  try{
    const raw = localStorage.getItem('github_guide_history_v1');
    if(raw) recentHistory = JSON.parse(raw) || [];
  }catch(e){}
}
function saveHistory(){
  try{ localStorage.setItem('github_guide_history_v1', JSON.stringify(recentHistory.slice(0, 10))); }catch(e){}
}

function findAnswer(text){
  const t = (text || '').toLowerCase().trim();
  if(!t) return null;
  let best = null, bestScore = 0;
  QA.forEach(item => {
    let score = 0;
    item.keys.forEach(k => {
      if(t.includes(k.toLowerCase())) score += k.length >= 2 ? 2 : 1;
    });
    if(score > bestScore){ bestScore = score; best = item; }
  });
  return bestScore > 0 ? best : null;
}

function askQuestion(){
  const input = $('#askInput');
  const text = (input.value || '').trim();
  if(!text){ toast('先输入问题'); return; }
  const found = findAnswer(text);
  currentQA = found ? { question: text, ...found } : {
    question: text,
    q: '没有匹配到',
    answer: '本地说明书里没有匹配到这个问题。可以换个说法，比如“404”“微信数据”“备份”“自动翻译”“Pages”。也可以复制问题去问别人或查 GitHub 官方文档。',
    why: '本页面是本地关键词问答，不联网，只能回答说明书里的常见问题。'
  };

  const area = $('#answerArea');
  area.innerHTML = `
    <div class="answer-box">
      <h4>${esc(currentQA.q)}</h4>
      <p>${esc(currentQA.answer)}</p>
      <p class="why-inline"><b>为什么：</b>${esc(currentQA.why)}</p>
      <button class="btn small ghost" id="genThisAnswerBtn" style="margin-top:8px">🖼️ 生成这张回答图</button>
    </div>
  `;
  const btn = $('#genThisAnswerBtn');
  if(btn) btn.addEventListener('click', generateAnswerImage);

  // 存历史
  recentHistory.unshift({ question: text, q: currentQA.q, answer: currentQA.answer });
  recentHistory = recentHistory.slice(0, 10);
  saveHistory();
  renderHistory();
  input.value = '';
}

function renderHistory(){
  const area = $('#historyArea');
  if(!area) return;
  if(!recentHistory.length){ area.innerHTML = ''; return; }
  area.innerHTML = `<div style="font-size:12.5px;color:#6b7280;margin-top:12px">最近提问</div>` +
    recentHistory.map((h, i) => `
      <div class="history-item" data-idx="${i}">
        <div class="history-q">${esc(h.question)}</div>
        <div class="history-a">${esc(h.q)} · ${esc((h.answer || '').slice(0, 40))}…</div>
      </div>
    `).join('');
  area.querySelectorAll('.history-item').forEach(el => {
    el.addEventListener('click', () => {
      const h = recentHistory[Number(el.dataset.idx)];
      if(!h) return;
      $('#askInput').value = h.question;
      const found = findAnswer(h.question);
      currentQA = found ? { question: h.question, ...found } : { question: h.question, q: h.q, answer: h.answer, why: '' };
      $('#answerArea').innerHTML = `
        <div class="answer-box">
          <h4>${esc(currentQA.q)}</h4>
          <p>${esc(currentQA.answer)}</p>
          ${currentQA.why ? `<p class="why-inline"><b>为什么：</b>${esc(currentQA.why)}</p>` : ''}
          <button class="btn small ghost" id="genThisAnswerBtn" style="margin-top:8px">🖼️ 生成这张回答图</button>
        </div>
      `;
      const btn = $('#genThisAnswerBtn');
      if(btn) btn.addEventListener('click', generateAnswerImage);
    });
  });
}

/* ---------------- canvas 工具 ---------------- */
function roundRect(ctx, x, y, w, h, r){
  ctx.beginPath();
  ctx.moveTo(x + r, y);
  ctx.arcTo(x + w, y, x + w, y + h, r);
  ctx.arcTo(x + w, y + h, x, y + h, r);
  ctx.arcTo(x, y + h, x, y, r);
  ctx.arcTo(x, y, x + w, y, r);
  ctx.closePath();
}
function wrapText(ctx, text, x, y, maxWidth, lineHeight){
  const chars = String(text || '').split('');
  let line = '';
  let yy = y;
  for(let i = 0; i < chars.length; i++){
    const test = line + chars[i];
    if(ctx.measureText(test).width > maxWidth && line){
      ctx.fillText(line, x, yy);
      line = chars[i];
      yy += lineHeight;
    }else{
      line = test;
    }
  }
  if(line){ ctx.fillText(line, x, yy); yy += lineHeight; }
  return yy;
}

function openModal(html){
  $('#modalRoot').innerHTML = `<div class="modal-mask"><div class="modal">${html}</div></div>`;
  document.body.style.overflow = 'hidden';
}
function closeModal(){
  $('#modalRoot').innerHTML = '';
  document.body.style.overflow = '';
}

/* ---------------- 生成说明书速查图 ---------------- */
function generateGuideImage(){
  const W = 750, PAD = 40;
  const lines = [
    ['GitHub 使用说明书 · 速查', 30, '#fff', 800],
    ['① 新建仓库：右上角 + → New repository → 英文小写名 → Public', 18, '#1f2937', 500],
    ['② 放代码：Add file → Create new file → 文件名 index.html → 粘贴 → Commit', 18, '#1f2937', 500],
    ['③ 开 Pages：Settings → Pages → Deploy from a branch → main → / (root) → Save', 18, '#1f2937', 500],
    ['④ 等 1～2 分钟，网址：https://用户名.github.io/仓库名/', 18, '#0b7c60', 700],
    ['⑤ 手机：Chrome 打开 → 添加到主屏幕，固定从主屏幕进', 18, '#1f2937', 500],
    ['⑥ 微信能看链接，但数据和 Chrome 不互通', 18, '#dc2626', 700],
    ['⑦ 备份：右上角备份 → 下载 .json 或复制文本存微信收藏', 18, '#1f2937', 500],
    ['⑧ 换手机：新手机打开同网址 → 粘贴备份文本 → 覆盖/合并导入', 18, '#1f2937', 500],
    ['避坑：入口必须根目录 index.html；不能 index.html.html；不能子文件夹', 17, '#92400e', 700],
    ['避坑：复制代码前关自动翻译，防止 <head> 被翻坏', 17, '#92400e', 700],
    ['避坑：微信不能直接开本地 html；图片压缩后再存；定期备份', 17, '#92400e', 700],
    ['本页为本地说明书，不是医疗器械；急症打 120 或就医', 15, '#6b7280', 400]
  ];

  const lineH = 34;
  const H = 140 + lines.length * lineH + 70;
  const dpr = 2;
  const c = document.createElement('canvas');
  c.width = W * dpr; c.height = H * dpr;
  const ctx = c.getContext('2d');
  ctx.scale(dpr, dpr);
  ctx.textBaseline = 'top';

  ctx.fillStyle = '#f2f5f7'; ctx.fillRect(0, 0, W, H);

  // 顶部条
  const g = ctx.createLinearGradient(0, 0, W, 110);
  g.addColorStop(0, '#0f9d7a'); g.addColorStop(1, '#0b7c60');
  ctx.fillStyle = g; ctx.fillRect(0, 0, W, 110);
  ctx.fillStyle = '#fff';
  ctx.font = '800 30px -apple-system,"PingFang SC","Microsoft YaHei",sans-serif';
  ctx.fillText('GitHub 使用说明书 · 速查', PAD, 34);
  ctx.font = '16px -apple-system,"PingFang SC","Microsoft YaHei",sans-serif';
  ctx.fillStyle = 'rgba(255,255,255,.9)';
  ctx.fillText('手机操作版 · 长按保存发微信', PAD, 74);

  let y = 140;
  lines.slice(1).forEach(item => {
    const [text, size, color, weight] = item;
    ctx.font = `${weight || 400} ${size}px -apple-system,"PingFang SC","Microsoft YaHei",sans-serif`;
    ctx.fillStyle = color || '#1f2937';
    y = wrapText(ctx, text, PAD, y, W - PAD * 2, lineH);
    y += 8;
  });

  ctx.fillStyle = '#9ca3af';
  ctx.font = '14px -apple-system,"PingFang SC","Microsoft YaHei",sans-serif';
  ctx.fillText('由本地说明书页面生成', PAD, H - 40);

  const url = c.toDataURL('image/png');
  showImageModal(url, '说明书速查图', 'github_guide.png');
}

/* ---------------- 生成当前回答图 ---------------- */
function generateAnswerImage(){
  if(!currentQA){ toast('先提问一个问题'); return; }

  const W = 750, PAD = 40;
  const dpr = 2;

  // 先测量高度：用临时 canvas
  const tmp = document.createElement('canvas');
  const tctx = tmp.getContext('2d');
  const maxW = W - PAD * 2;

  function measure(text, size, weight, lineH){
    tctx.font = `${weight || 400} ${size}px -apple-system,"PingFang SC","Microsoft YaHei",sans-serif`;
    const chars = String(text || '').split('');
    let line = '', count = 1;
    for(let i = 0; i < chars.length; i++){
      const test = line + chars[i];
      if(tctx.measureText(test).width > maxW && line){ count++; line = chars[i]; }
      else line = test;
    }
    return count * lineH;
  }

  const qH = measure(currentQA.question, 18, 600, 30);
  const aH = measure(currentQA.answer, 19, 500, 33);
  const wH = currentQA.why ? measure('为什么：' + currentQA.why, 16, 400, 27) : 0;
  const H = 130 + qH + aH + wH + 120;

  const c = document.createElement('canvas');
  c.width = W * dpr; c.height = H * dpr;
  const ctx = c.getContext('2d');
  ctx.scale(dpr, dpr);
  ctx.textBaseline = 'top';

  ctx.fillStyle = '#f2f5f7'; ctx.fillRect(0, 0, W, H);
  const g = ctx.createLinearGradient(0, 0, W, 110);
  g.addColorStop(0, '#0f9d7a'); g.addColorStop(1, '#0b7c60');
  ctx.fillStyle = g; ctx.fillRect(0, 0, W, 110);
  ctx.fillStyle = '#fff';
  ctx.font = '800 28px -apple-system,"PingFang SC","Microsoft YaHei",sans-serif';
  ctx.fillText('GitHub 说明书问答', PAD, 34);
  ctx.font = '15px -apple-system,"PingFang SC","Microsoft YaHei",sans-serif';
  ctx.fillStyle = 'rgba(255,255,255,.9)';
  ctx.fillText('本地关键词回答 · 不是 AI · 供参考', PAD, 72);

  let y = 138;
  ctx.fillStyle = '#6b7280';
  ctx.font = '600 16px -apple-system,"PingFang SC","Microsoft YaHei",sans-serif';
  ctx.fillText('你的问题', PAD, y);
  y += 26;
  ctx.fillStyle = '#111827';
  ctx.font = '600 18px -apple-system,"PingFang SC","Microsoft YaHei",sans-serif';
  y = wrapText(ctx, currentQA.question, PAD, y, maxW, 30);
  y += 14;

  ctx.fillStyle = '#0b7c60';
  ctx.font = '700 17px -apple-system,"PingFang SC","Microsoft YaHei",sans-serif';
  ctx.fillText('回答：' + currentQA.q, PAD, y);
  y += 28;
  ctx.fillStyle = '#1f2937';
  ctx.font = '500 19px -apple-system,"PingFang SC","Microsoft YaHei",sans-serif';
  y = wrapText(ctx, currentQA.answer, PAD, y, maxW, 33);
  y += 12;

  if(currentQA.why){
    ctx.fillStyle = '#6b7280';
    ctx.font = '400 16px -apple-system,"PingFang SC","Microsoft YaHei",sans-serif';
    y = wrapText(ctx, '为什么：' + currentQA.why, PAD, y, maxW, 27);
  }

  ctx.fillStyle = '#9ca3af';
  ctx.font = '14px -apple-system,"PingFang SC","Microsoft YaHei",sans-serif';
  ctx.fillText('本地说明书页面生成', PAD, H - 40);

  const url = c.toDataURL('image/png');
  showImageModal(url, '回答图片', 'github_answer.png');
}

function showImageModal(url, title, filename){
  openModal(`
    <div class="modal-head">${esc(title)} <button class="close" id="closeImgModal">✕</button></div>
    <p style="font-size:12.5px;color:#6b7280;margin:0 0 10px">长按图片保存到相册，或点下方下载。</p>
    <img src="${url}" style="width:100%;border-radius:12px;display:block;margin-bottom:12px">
    <a href="${url}" download="${esc(filename)}" class="btn block" style="text-align:center;text-decoration:none;display:block">⬇️ 下载图片</a>
  `);
  const cb = $('#closeImgModal');
  if(cb) cb.addEventListener('click', closeModal);
}

/* ---------------- 事件 ---------------- */
$('#askBtn').addEventListener('click', askQuestion);
$('#askInput').addEventListener('keydown', e => {
  if(e.key === 'Enter') askQuestion();
});
$('#genGuideImgBtn').addEventListener('click', generateGuideImage);
$('#genGuideImgBtn2').addEventListener('click', generateGuideImage);
$('#genAnswerImgBtn').addEventListener('click', generateAnswerImage);

$('#modalRoot').addEventListener('click', e => {
  if(e.target.classList.contains('modal-mask')) closeModal();
});

/* 初始化 */
loadHistory();
renderHistory();
</script>
</body>
</html>
