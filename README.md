# 1415926
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>正弦函数与余弦函数的图像与性质</title>
<style>
  *{box-sizing:border-box;}
  body{
    margin:0;padding:24px 16px 56px;
    font-family:ui-sans-serif,system-ui,-apple-system,"Segoe UI","PingFang SC","Microsoft YaHei",sans-serif;
    background:#eef2f7;color:#0f172a;-webkit-font-smoothing:antialiased;
  }
  .wrap{max-width:1400px;margin:0 auto;}
  .header{margin-bottom:18px;}
  .header h1{margin:0 0 6px;font-size:22px;letter-spacing:-.3px;}
  .header p{margin:0;color:#64748b;font-size:13.5px;}
  .grid{display:grid;grid-template-columns:minmax(0,1fr) 350px;gap:16px;align-items:start;}
  @media (max-width:1080px){.grid{grid-template-columns:1fr;}}
  .card{
    background:#fff;border:1px solid #e2e8f0;border-radius:14px;
    padding:16px;box-shadow:0 1px 2px rgba(15,23,42,.04);margin-bottom:16px;
  }
  .card-head{display:flex;align-items:center;justify-content:space-between;margin-bottom:12px;gap:10px;flex-wrap:wrap;}
  .card-head h2{margin:0;font-size:15px;font-weight:600;}
  .formula{
    font-family:ui-monospace,"SF Mono",Menlo,monospace;font-size:14px;font-weight:600;
    color:#2563eb;background:#eff6ff;padding:5px 11px;border-radius:8px;
    white-space:nowrap;overflow-x:auto;max-width:100%;
  }
  .canvas-wrap{position:relative;width:100%;height:360px;}
  .canvas-wrap canvas{display:block;width:100%;height:100%;}
  .legend{display:flex;gap:18px;margin-top:10px;font-size:12.5px;color:#64748b;flex-wrap:wrap;}
  .legend i{display:inline-block;width:18px;height:3px;border-radius:2px;margin-right:7px;vertical-align:middle;}
  .legend i.base{background:#94a3b8;}
  .legend i.cur{background:#2563eb;}

  /* 控件 */
  .controls{display:grid;gap:13px;}
  .ctrl{display:grid;grid-template-columns:86px 1fr 66px;align-items:center;gap:10px;}
  .ctrl label{font-size:13px;color:#334155;font-weight:500;}
  .ctrl output{font-family:ui-monospace,monospace;font-size:13px;color:#2563eb;text-align:right;font-weight:600;}
  input[type=range]{
    -webkit-appearance:none;appearance:none;width:100%;height:5px;border-radius:99px;
    background:linear-gradient(90deg,#dbeafe,#93c5fd);outline:none;cursor:pointer;
  }
  input[type=range]::-webkit-slider-thumb{
    -webkit-appearance:none;width:17px;height:17px;border-radius:50%;
    background:#2563eb;border:2px solid #fff;box-shadow:0 1px 5px rgba(37,99,235,.45);cursor:pointer;
  }
  input[type=range]::-moz-range-thumb{
    width:15px;height:15px;border-radius:50%;background:#2563eb;border:2px solid #fff;
    box-shadow:0 1px 5px rgba(37,99,235,.45);cursor:pointer;
  }
  .seg{display:inline-flex;background:#f1f5f9;border-radius:9px;padding:3px;gap:2px;}
  .seg button{
    border:none;background:transparent;padding:6px 20px;border-radius:7px;
    font-size:13px;cursor:pointer;color:#64748b;font-family:ui-monospace,monospace;font-weight:600;
  }
  .seg button.active{background:#fff;color:#2563eb;box-shadow:0 1px 3px rgba(15,23,42,.1);}
  .chk{display:inline-flex;align-items:center;gap:6px;font-size:13px;color:#475569;cursor:pointer;}
  .chk input{width:15px;height:15px;accent-color:#2563eb;cursor:pointer;}
  .row{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap;}
  .btn{
    border:1px solid #e2e8f0;background:#f8fafc;color:#475569;font-size:12.5px;
    padding:6px 14px;border-radius:8px;cursor:pointer;font-weight:500;
  }
  .btn:hover{background:#f1f5f9;color:#2563eb;border-color:#cbd5e1;}

  /* 步骤图 */
  .steps{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:14px;}
  .step{border:1px solid #eef2f7;border-radius:10px;padding:10px;background:#fbfdff;}
  .step-head{display:flex;justify-content:space-between;align-items:center;gap:8px;font-size:12.5px;margin-bottom:6px;}
  .step-name{font-weight:600;color:#334155;}
  .step-note{font-family:ui-monospace,monospace;color:#2563eb;font-size:11.5px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;}
  .step canvas{display:block;width:100%;height:150px;}

  /* 性质 */
  .props{display:grid;gap:9px;}
  .prop{
    display:grid;grid-template-columns:78px 1fr;gap:8px;font-size:13px;
    padding:8px 11px;background:#f8fafc;border-radius:8px;align-items:start;
  }
  .pl{color:#64748b;}
  .pv{color:#0f172a;font-weight:500;word-break:break-word;}
  .pv code{font-family:ui-monospace,monospace;color:#2563eb;}

  /* 五点法 */
  table.five{width:100%;border-collapse:collapse;font-size:12px;font-family:ui-monospace,monospace;}
  table.five th,table.five td{border:1px solid #e2e8f0;padding:7px 3px;text-align:center;}
  table.five th{background:#f1f5f9;color:#475569;width:26px;font-weight:600;}
  table.five td{color:#0f172a;}
</style>
</head>
<body>
<div class="wrap">
  <div class="header">
    <h1>正弦函数 · 余弦函数的图像与性质</h1>
    <p>拖动滑块，观察 y = A·f(ωx + φ) + k 的图像变换（伸缩、平移）与性质变化</p>
  </div>

  <div class="grid">
    <!-- 左：图像 + 控制 + 变换过程 -->
    <div>
      <section class="card">
        <div class="card-head">
          <h2>函数图像</h2>
          <div class="formula" id="formula">y = sin(x)</div>
        </div>
        <div class="canvas-wrap"><canvas id="mainChart"></canvas></div>
        <div class="legend">
          <span><i class="base"></i>基本函数图像（对照）</span>
          <span><i class="cur"></i>当前函数图像</span>
          <span>● 五点法关键点</span>
        </div>
      </section>

      <section class="card">
        <div class="card-head">
          <h2>参数控制</h2>
          <div class="row">
            <div class="seg">
              <button data-func="sin" class="active">sin</button>
              <button data-func="cos">cos</button>
            </div>
            <button class="btn" id="reset">重置</button>
          </div>
        </div>
        <div class="controls">
          <div class="ctrl">
            <label for="A">振幅 A</label>
            <input type="range" id="A" min="-2" max="2" step="0.25" value="1">
            <output id="A-out">1</output>
          </div>
          <div class="ctrl">
            <label for="omega">角频率 ω</label>
            <input type="range" id="omega" min="0.5" max="3" step="0.25" value="1">
            <output id="omega-out">1</output>
          </div>
          <div class="ctrl">
            <label for="phi">初相 φ</label>
            <input type="range" id="phi" min="-12" max="12" step="1" value="0">
            <output id="phi-out">0</output>
          </div>
          <div class="ctrl">
            <label for="k">竖直平移 k</label>
            <input type="range" id="k" min="-2" max="2" step="0.25" value="0">
            <output id="k-out">0</output>
          </div>
          <div class="row">
            <label class="chk"><input type="checkbox" id="showBase" checked> 显示基本函数对照</label>
            <label class="chk"><input type="checkbox" id="showPoints" checked> 显示五点法关键点</label>
          </div>
        </div>
      </section>

      <section class="card">
        <div class="card-head"><h2>变换过程分解</h2></div>
        <div class="steps" id="steps"></div>
      </section>
    </div>

    <!-- 右：性质 + 五点法 -->
    <div>
      <section class="card">
        <div class="card-head"><h2>函数性质</h2></div>
        <div class="props" id="props"></div>
      </section>

      <section class="card">
        <div class="card-head"><h2>五点法作图（一个周期）</h2></div>
        <div id="fivePoints"></div>
      </section>
    </div>
  </div>
</div>

<script>
(function(){
  'use strict';

  /* ============ 基础工具 ============ */
  const TAU = Math.PI * 2;
  const PI = Math.PI;

  function gcd(a, b){ while(b){ const t = a % b; a = b; b = t; } return a; }

  // 数字格式化（保留最多两位小数，负号用 −）
  function fnum(v){
    const r = Math.round(v * 100) / 100;
    let s = Number.isInteger(r) ? String(r) : r.toFixed(2).replace(/0$/, '');
    return s.replace('-', '−');
  }

  // 把弧度转换成 π 的分数形式（φ = phiN·π/12 等场景）
  function fmtPi(rad){
    let n = Math.round(rad * 12 / PI);
    if(n === 0) return '0';
    const g = gcd(Math.abs(n), 12);
    const num = n / g, den = 12 / g;
    if(den === 1){
      if(num === 1) return 'π';
      if(num === -1) return '−π';
      return num + 'π';
    }
    const sign = num < 0 ? '−' : '';
    const a = Math.abs(num);
    return sign + (a === 1 ? '' : a) + 'π/' + den;
  }

  // 把 p/q 倍 π 格式化为 π 的分数形式（q 需为正）
  function fmtPiRatio(p, q){
    if(p === 0) return '0';
    if(q < 0){ p = -p; q = -q; }
    const g = gcd(Math.abs(p), q);
    p /= g; q /= g;
    const sign = p < 0 ? '−' : '';
    const ap = Math.abs(p);
    if(q === 1){
      if(ap === 1) return sign + 'π';
      return sign + ap + 'π';
    }
    return sign + (ap === 1 ? '' : ap) + 'π/' + q;
  }

  // 端点 (cNum·π/2 − φ) / ω 的 π 分数形式
  // φ = phiN·π/12，ω = wNum/4
  function piLabel(cNum, phiN, wNum){
    const p = 6 * cNum - phiN;
    const q = 3 * wNum;
    return fmtPiRatio(p, q);
  }

  // 坐标轴刻度数字
  function axisNum(v){
    const r = Math.round(v * 100) / 100;
    return Number.isInteger(r) ? String(r) : r.toFixed(1).replace('-', '−');
  }

  /* ============ 状态 ============ */
  const state = {
    func: 'sin',
    A: 1,
    omega: 1,
    phiN: 0,          // φ = phiN × π/12
    k: 0,
    showBase: true,
    showPoints: true
  };

  function phi(){ return state.phiN * PI / 12; }

  /* ============ 表达式生成 ============ */
  function buildExpr(A, omega, ph, k, func){
    const aAbs = Math.abs(A);
    if(aAbs < 1e-9) return 'y = ' + fnum(k);

    let s = 'y = ';
    if(Math.abs(A + 1) < 1e-9) s += '−';
    else if(Math.abs(A - 1) > 1e-9) s += fnum(A);

    let inner = Math.abs(omega - 1) < 1e-9 ? 'x' : fnum(omega) + 'x';
    if(Math.abs(ph) > 1e-9){
      inner += (ph > 0 ? ' + ' : ' − ') + fmtPi(Math.abs(ph));
    }
    s += func + '(' + inner + ')';

    if(Math.abs(k) > 1e-9){
      s += (k > 0 ? ' + ' : ' − ') + fnum(Math.abs(k));
    }
    return s;
  }

  /* ============ 通用绘图函数 ============ */
  function render(canvas, cfg){
    const dpr = window.devicePixelRatio || 1;
    const rect = canvas.getBoundingClientRect();
    if(rect.width < 2 || rect.height < 2) return;

    const W = Math.max(1, Math.round(rect.width));
    const H = Math.max(1, Math.round(rect.height));
    canvas.width = Math.round(W * dpr);
    canvas.height = Math.round(H * dpr);

    const ctx = canvas.getContext('2d');
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    ctx.clearRect(0, 0, W, H);

    const small = !!cfg.small;
    const pad = small ? { l: 26, r: 8, t: 8, b: 18 } : { l: 46, r: 20, t: 16, b: 28 };
    const plot = { x: pad.l, y: pad.t, w: W - pad.l - pad.r, h: H - pad.t - pad.b };

    const xMin = cfg.xMin, xMax = cfg.xMax, yMin = cfg.yMin, yMax = cfg.yMax;
    const sx = plot.w / (xMax - xMin);
    const sy = plot.h / (yMax - yMin);
    const X = x => plot.x + (x - xMin) * sx;
    const Y = y => plot.y + (yMax - y) * sy;

    /* --- 网格 --- */
    ctx.lineWidth = 1;
    ctx.strokeStyle = '#eef2f7';
    ctx.beginPath();
    for(let i = Math.ceil(xMin / (PI / 2)); i <= Math.floor(xMax / (PI / 2)); i++){
      const px = Math.round(X(i * PI / 2)) + 0.5;
      ctx.moveTo(px, plot.y);
      ctx.lineTo(px, plot.y + plot.h);
    }
    const ySpan = yMax - yMin;
    const yStep = ySpan > 8 ? 2 : (ySpan > 4 ? 1 : 0.5);
    for(let i = Math.ceil(yMin / yStep); i <= Math.floor(yMax / yStep); i++){
      const py = Math.round(Y(i * yStep)) + 0.5;
      ctx.moveTo(plot.x, py);
      ctx.lineTo(plot.x + plot.w, py);
    }
    ctx.stroke();

    /* --- 坐标轴 --- */
    ctx.strokeStyle = '#94a3b8';
    ctx.lineWidth = 1.2;
    ctx.beginPath();
    ctx.moveTo(plot.x, Y(0));
    ctx.lineTo(plot.x + plot.w, Y(0));
    ctx.moveTo(X(0), plot.y);
    ctx.lineTo(X(0), plot.y + plot.h);
    ctx.stroke();

    // 箭头
    ctx.fillStyle = '#94a3b8';
    ctx.beginPath();
    ctx.moveTo(plot.x + plot.w, Y(0));
    ctx.lineTo(plot.x + plot.w - 7, Y(0) - 3.5);
    ctx.lineTo(plot.x + plot.w - 7, Y(0) + 3.5);
    ctx.closePath();
    ctx.fill();
    ctx.beginPath();
    ctx.moveTo(X(0), plot.y);
    ctx.lineTo(X(0) - 3.5, plot.y + 7);
    ctx.lineTo(X(0) + 3.5, plot.y + 7);
    ctx.closePath();
    ctx.fill();

    /* --- 刻度标签 --- */
    ctx.fillStyle = '#64748b';
    ctx.font = (small ? 10 : 11) + 'px ui-sans-serif, system-ui, sans-serif';
    ctx.textAlign = 'center';
    ctx.textBaseline = 'top';

    const xTicks = small
      ? [[-TAU,'−2π'],[-PI,'−π'],[PI,'π'],[TAU,'2π']]
      : [[-TAU,'−2π'],[-1.5*PI,'−3π/2'],[-PI,'−π'],[-0.5*PI,'−π/2'],
         [0.5*PI,'π/2'],[PI,'π'],[1.5*PI,'3π/2'],[TAU,'2π']];

    for(const t of xTicks){
      const v = t[0], lb = t[1];
      if(v < xMin - 1e-9 || v > xMax + 1e-9) continue;
      ctx.fillText(lb, X(v), Y(0) + 5);
    }

    // 原点
    ctx.textAlign = 'right';
    ctx.textBaseline = 'top';
    ctx.fillText('O', X(0) - 4, Y(0) + 5);

    // y 轴刻度
    ctx.textAlign = 'right';
    ctx.textBaseline = 'middle';
    for(let i = Math.ceil(yMin / yStep); i <= Math.floor(yMax / yStep); i++){
      const v = i * yStep;
      if(Math.abs(v) < 1e-9) continue;
      ctx.fillText(axisNum(v), X(0) - 6, Y(v));
    }

    /* --- 曲线 --- */
    ctx.save();
    ctx.beginPath();
    ctx.rect(plot.x, plot.y, plot.w, plot.h);
    ctx.clip();

    for(const c of cfg.curves){
      if(!c) continue;
      const f = c.func === 'cos' ? Math.cos : Math.sin;
      ctx.beginPath();
      ctx.strokeStyle = c.color;
      ctx.lineWidth = c.width || 2;
      ctx.lineJoin = 'round';
      ctx.lineCap = 'round';
      ctx.setLineDash(c.dash || []);

      const N = Math.max(240, Math.round(plot.w * 2));
      for(let i = 0; i <= N; i++){
        const x = xMin + (xMax - xMin) * i / N;
        const y = c.A * f(c.omega * x + c.phi) + c.k;
        const px = X(x), py = Y(y);
        if(i === 0) ctx.moveTo(px, py);
        else ctx.lineTo(px, py);
      }
      ctx.stroke();
      ctx.setLineDash([]);
    }
    ctx.restore();

    /* --- 关键点 --- */
    for(const c of cfg.curves){
      if(!c || !c.showPoints) continue;
      const f = c.func === 'cos' ? Math.cos : Math.sin;
      const seen = new Set();

      for(let n = -8; n <= 8; n++){
        for(let j = 0; j <= 4; j++){
          const u = j * PI / 2 + n * TAU;
          const x = (u - c.phi) / c.omega;
          if(x < xMin - 1e-6 || x > xMax + 1e-6) continue;

          const key = x.toFixed(4);
          if(seen.has(key)) continue;
          seen.add(key);

          const y = c.A * f(u) + c.k;
          const px = X(x), py = Y(y);

          ctx.beginPath();
          ctx.arc(px, py, small ? 2.5 : 4, 0, TAU);
          ctx.fillStyle = c.color;
          ctx.fill();
          ctx.lineWidth = 1.5;
          ctx.strokeStyle = '#fff';
          ctx.stroke();
        }
      }
    }
  }

  /* ============ 计算纵轴范围 ============ */
  function calcYMax(){
    const maxAbs = Math.max(Math.abs(state.A) + Math.abs(state.k), 1);
    return Math.ceil((maxAbs + 0.4) * 2) / 2;
  }

  /* ============ 主图 ============ */
  function drawMain(){
    const canvas = document.getElementById('mainChart');
    const { func, A, omega, k } = state;
    const ph = phi();
    const yMax = calcYMax();

    const curves = [];
    if(state.showBase){
      curves.push({
        func, A: 1, omega: 1, phi: 0, k: 0,
        color: '#94a3b8', dash: [5, 4], width: 1.8, showPoints: false
      });
    }
    curves.push({
      func, A, omega, phi: ph, k,
      color: '#2563eb', width: 2.5, showPoints: state.showPoints
    });

    render(canvas, {
      xMin: -TAU, xMax: TAU, yMin: -yMax, yMax: yMax,
      curves
    });
  }

  /* ============ 变换步骤图 ============ */
  const stepDefs = [
    { name: '① 相位变换', tip: '左右平移' },
    { name: '② 周期变换', tip: '横向伸缩' },
    { name: '③ 振幅变换', tip: '纵向伸缩' },
    { name: '④ 平移变换', tip: '上下平移' }
  ];

  function initSteps(){
    const wrap = document.getElementById('steps');
    wrap.innerHTML = stepDefs.map(function(d, i){
      return '<div class="step">' +
        '<div class="step-head"><span class="step-name">' + d.name + '</span>' +
        '<span class="step-note" id="note' + i + '"></span></div>' +
        '<canvas class="step-canvas" id="step' + i + '"></canvas>' +
        '</div>';
    }).join('');
  }

  function drawSteps(){
    const { func, A, omega, k } = state;
    const ph = phi();
    const yMax = calcYMax();

    const base = { func: func, A: 1, omega: 1, phi: 0, k: 0 };
    const stages = [
      { func: func, A: 1, omega: 1, phi: ph, k: 0 },
      { func: func, A: 1, omega: omega, phi: ph, k: 0 },
      { func: func, A: A, omega: omega, phi: ph, k: 0 },
      { func: func, A: A, omega: omega, phi: ph, k: k }
    ];
    const froms = [
      base,
      { func: func, A: 1, omega: 1, phi: ph, k: 0 },
      { func: func, A: 1, omega: omega, phi: ph, k: 0 },
      { func: func, A: A, omega: omega, phi: ph, k: 0 }
    ];

    for(let i = 0; i < 4; i++){
      const canvas = document.getElementById('step' + i);
      if(!canvas) continue;

      const f = froms[i], t = stages[i];
      render(canvas, {
        xMin: -TAU, xMax: TAU, yMin: -yMax, yMax: yMax,
        small: true,
        curves: [
          { func: f.func, A: f.A, omega: f.omega, phi: f.phi, k: f.k,
            color: '#cbd5e1', dash: [4, 3], width: 1.6, showPoints: false },
          { func: t.func, A: t.A, omega: t.omega, phi: t.phi, k: t.k,
            color: '#2563eb', width: 2, showPoints: false }
        ]
      });

      const note = document.getElementById('note' + i);
      if(note) note.textContent = buildExpr(t.A, t.omega, t.phi, t.k, t.func);
    }
  }

  /* ============ 性质面板（端点均以 π 分数显示） ============ */
  function updateProps(){
    const el = document.getElementById('props');
    const { func, A, omega, k } = state;
    const ph = phi();
    const phiN = state.phiN;
    const wNum = Math.round(omega * 4);
    const amp = Math.abs(A);

    const rows = [];
    function add(label, value){
      rows.push('<div class="prop"><span class="pl">' + label + '</span><span class="pv">' + value + '</span></div>');
    }

    add('解析式', '<code>' + buildExpr(A, omega, ph, k, func) + '</code>');
    add('定义域', 'R（全体实数）');
    add('值域', '[' + fnum(k - amp) + ', ' + fnum(k + amp) + ']');

    // 周期（π 分数形式）
    let periodLabel;
    if(Math.abs(omega - 1) < 1e-9) periodLabel = '2π';
    else periodLabel = fmtPiRatio(8, wNum);
    add('最小正周期', 'T = 2π / ' + fnum(omega) + ' = ' + periodLabel);

    add('振幅', fnum(amp));

    // 奇偶性
    let parity = '非奇非偶';
    const sinZero = Math.abs(Math.sin(ph)) < 1e-6;
    const cosZero = Math.abs(Math.cos(ph)) < 1e-6;

    if(amp < 1e-9){
      parity = Math.abs(k) < 1e-9 ? '既是奇函数又是偶函数' : '偶函数（常数函数）';
    }else if(func === 'sin'){
      if(sinZero && Math.abs(k) < 1e-9) parity = '奇函数';
      else if(cosZero) parity = '偶函数';
    }else{
      if(sinZero) parity = '偶函数';
      else if(cosZero && Math.abs(k) < 1e-9) parity = '奇函数';
    }
    add('奇偶性', parity);

    if(amp < 1e-9){
      add('单调性', '常数函数，无单调区间');
      add('对称性', '图像为水平直线 y = ' + fnum(k));
    }else{
      // 单调区间：端点用 cNum·π/2 表示，再通过 piLabel 转为 π 分数
      let incC1, incC2, decC1, decC2;
      if(func === 'sin'){
        if(A >= 0){
          incC1 = -1; incC2 = 1;
          decC1 = 1;  decC2 = 3;
        }else{
          incC1 = 1;  incC2 = 3;
          decC1 = -1; decC2 = 1;
        }
      }else{
        if(A >= 0){
          incC1 = -2; incC2 = 0;
          decC1 = 0;  decC2 = 2;
        }else{
          incC1 = 0;  incC2 = 2;
          decC1 = -2; decC2 = 0;
        }
      }

      add('单调递增',
        '[' + piLabel(incC1, phiN, wNum) + ' + nT, ' +
        piLabel(incC2, phiN, wNum) + ' + nT]，n∈Z');
      add('单调递减',
        '[' + piLabel(decC1, phiN, wNum) + ' + nT, ' +
        piLabel(decC2, phiN, wNum) + ' + nT]，n∈Z');

      // 对称轴（sin: π/2；cos: 0）
      const axisC = func === 'sin' ? 1 : 0;
      add('对称轴', 'x = ' + piLabel(axisC, phiN, wNum) + ' + n·T/2，n∈Z');

      // 对称中心（sin: 0；cos: π/2）
      const centerC = func === 'sin' ? 0 : 1;
      add('对称中心',
        '(' + piLabel(centerC, phiN, wNum) + ' + n·T/2, ' + fnum(k) + ')，n∈Z');

      // 最值点
      let maxC, minC;
      if(func === 'sin'){
        maxC = A >= 0 ? 1 : -1;
        minC = A >= 0 ? -1 : 1;
      }else{
        maxC = A >= 0 ? 0 : 2;
        minC = A >= 0 ? 2 : 0;
      }
      add('最大值', fnum(k + amp) + '（x = ' + piLabel(maxC, phiN, wNum) + ' + nT）');
      add('最小值', fnum(k - amp) + '（x = ' + piLabel(minC, phiN, wNum) + ' + nT）');
    }

    el.innerHTML = rows.join('');
  }

  /* ============ 五点法表格（x 以 π 分数显示） ============ */
  function updateFivePoints(){
    const { func, A, omega, k } = state;
    const phiN = state.phiN;
    const wNum = Math.round(omega * 4);
    const f = func === 'cos' ? Math.cos : Math.sin;

    const ys = [], xLabels = [];
    for(let j = 0; j <= 4; j++){
      const u = j * PI / 2;
      ys.push(A * f(u) + k);
      // x = (jπ/2 − φ)/ω = π·(6j − phiN)/(3·wNum)
      xLabels.push(fmtPiRatio(6 * j - phiN, 3 * wNum));
    }

    let html = '<table class="five"><thead><tr><th>x</th>' +
      xLabels.map(function(lb){ return '<td>' + lb + '</td>'; }).join('') +
      '</tr></thead><tbody><tr><th>y</th>' +
      ys.map(function(y){ return '<td>' + fnum(y) + '</td>'; }).join('') +
      '</tr></tbody></table>';

    document.getElementById('fivePoints').innerHTML = html;
  }

  /* ============ 总更新 ============ */
  function updateAll(){
    document.getElementById('formula').textContent =
      buildExpr(state.A, state.omega, phi(), state.k, state.func);

    drawMain();
    drawSteps();
    updateProps();
    updateFivePoints();
  }

  /* ============ UI 同步 ============ */
  function syncUI(){
    document.getElementById('A').value = state.A;
    document.getElementById('omega').value = state.omega;
    document.getElementById('phi').value = state.phiN;
    document.getElementById('k').value = state.k;

    document.getElementById('A-out').textContent = fnum(state.A);
    document.getElementById('omega-out').textContent = fnum(state.omega);
    document.getElementById('phi-out').textContent = fmtPi(phi());
    document.getElementById('k-out').textContent = fnum(state.k);

    document.querySelectorAll('.seg button').forEach(function(btn){
      btn.classList.toggle('active', btn.dataset.func === state.func);
    });
  }

  /* ============ 事件绑定 ============ */
  function initControls(){
    document.getElementById('A').addEventListener('input', function(e){
      state.A = parseFloat(e.target.value);
      document.getElementById('A-out').textContent = fnum(state.A);
      updateAll();
    });

    document.getElementById('omega').addEventListener('input', function(e){
      state.omega = parseFloat(e.target.value);
      document.getElementById('omega-out').textContent = fnum(state.omega);
      updateAll();
    });

    document.getElementById('phi').addEventListener('input', function(e){
      state.phiN = parseInt(e.target.value, 10);
      document.getElementById('phi-out').textContent = fmtPi(phi());
      updateAll();
    });

    document.getElementById('k').addEventListener('input', function(e){
      state.k = parseFloat(e.target.value);
      document.getElementById('k-out').textContent = fnum(state.k);
      updateAll();
    });

    document.getElementById('showBase').addEventListener('change', function(e){
      state.showBase = e.target.checked;
      drawMain();
    });

    document.getElementById('showPoints').addEventListener('change', function(e){
      state.showPoints = e.target.checked;
      drawMain();
    });

    document.querySelectorAll('.seg button').forEach(function(btn){
      btn.addEventListener('click', function(){
        state.func = btn.dataset.func;
        syncUI();
        updateAll();
      });
    });

    document.getElementById('reset').addEventListener('click', function(){
      state.func = 'sin';
      state.A = 1;
      state.omega = 1;
      state.phiN = 0;
      state.k = 0;
      syncUI();
      updateAll();
    });
  }

  /* ============ 启动 ============ */
  window.addEventListener('load', function(){
    initSteps();
    initControls();
    syncUI();
    updateAll();

    // 尺寸变化时重绘
    let timer = null;
    function onResize(){
      clearTimeout(timer);
      timer = setTimeout(updateAll, 80);
    }
    if(typeof ResizeObserver !== 'undefined'){
      const ro = new ResizeObserver(onResize);
      document.querySelectorAll('canvas').forEach(function(c){ ro.observe(c); });
    }
    window.addEventListener('resize', onResize);
  });

})();
</script>
</body>
</html>
