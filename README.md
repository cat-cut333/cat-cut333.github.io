<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>NovaSkill — нужен ли свой отдел продаж</title>
<style>
  :root{
    --bg:#0a0f1e;
    --card:#131b30;
    --card2:#1a2440;
    --line:#26334f;
    --text:#e9edf9;
    --muted:#8d9abb;
    --mint:#5ee2a8;
    --amber:#fbbf24;
    --red:#f87171;
    --violet:#8b7cf6;
    --r:18px;
  }
  *{box-sizing:border-box}
  html,body{margin:0;padding:0}
  body{
    background:
      radial-gradient(900px 520px at 15% -12%, #1b2a52 0%, rgba(10,15,30,0) 62%),
      radial-gradient(700px 420px at 92% 4%, #2a1f52 0%, rgba(10,15,30,0) 60%),
      var(--bg);
    color:var(--text);
    font-family:"Inter","Segoe UI",system-ui,-apple-system,"Helvetica Neue",Arial,sans-serif;
    line-height:1.45;
    -webkit-font-smoothing:antialiased;
    font-size:16px;
  }
  .wrap{max-width:1060px;margin:0 auto;padding:26px 15px 70px}
  .card{
    background:linear-gradient(180deg,var(--card) 0%, #111a2e 100%);
    border:1px solid var(--line);
    border-radius:var(--r);
    padding:22px 18px;
    margin:14px 0;
  }
  .eyebrow{
    font-size:12px;letter-spacing:.14em;text-transform:uppercase;
    color:var(--mint);margin:0 0 14px;font-weight:600;
  }
  h1{
    font-size:clamp(30px,7vw,54px);
    line-height:1.06;letter-spacing:-.02em;margin:0 0 14px;font-weight:800;
  }
  h1 em{font-style:normal;color:var(--mint)}
  h2{font-size:clamp(20px,4.4vw,28px);margin:0 0 6px;letter-spacing:-.01em;font-weight:750}
  .lede{color:var(--muted);font-size:clamp(15px,3.6vw,18px);margin:0 0 20px;max-width:62ch}
  .lede b{color:var(--text)}
  .sub{color:var(--muted);font-size:14px;margin:0 0 16px}

  /* hero */
  .hero{
    background:linear-gradient(160deg,#16223f 0%, #101828 70%);
    border:1px solid var(--line);
    border-radius:22px;
    padding:26px 18px;
    margin-bottom:6px;
  }
  .hero-kpis{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin-top:20px}
  .hk{
    background:rgba(255,255,255,.035);
    border:1px solid var(--line);
    border-radius:14px;padding:13px 14px;
  }
  .hk b{display:block;font-size:clamp(20px,5vw,26px);letter-spacing:-.02em;line-height:1.15}
  .hk span{font-size:12px;color:var(--muted);display:block;margin-top:3px}

  /* buttons */
  button{font-family:inherit}
  .btn{
    display:inline-flex;align-items:center;justify-content:center;gap:8px;
    background:var(--mint);color:#062117;border:0;border-radius:12px;
    padding:13px 20px;font-size:15px;font-weight:700;cursor:pointer;
    transition:transform .12s ease, box-shadow .12s ease;
    box-shadow:0 8px 24px rgba(94,226,168,.22);
  }
  .btn:hover{transform:translateY(-1px)}
  .btn:active{transform:translateY(0)}
  .btn-ghost{
    background:transparent;color:var(--text);border:1px solid var(--line);
    box-shadow:none;
  }
  .btn-sm{
    padding:9px 14px;font-size:13px;border-radius:10px;
  }

  /* segmented control */
  .seg{display:flex;gap:6px;background:#0e1526;padding:5px;border-radius:13px;border:1px solid var(--line);flex-wrap:wrap}
  .seg button{
    flex:1 1 auto;min-width:74px;
    background:transparent;border:0;color:var(--muted);
    padding:10px 12px;border-radius:9px;font-size:14px;font-weight:650;cursor:pointer;
    transition:background .15s,color .15s;
    white-space:nowrap;
  }
  .seg button.is-active{background:var(--card2);color:var(--text);box-shadow:inset 0 0 0 1px var(--line)}

  /* sticky month bar */
  .monthbar{
    position:sticky;top:8px;z-index:50;
    display:flex;align-items:center;gap:10px;
    background:rgba(10,15,30,.88);
    -webkit-backdrop-filter:blur(10px);backdrop-filter:blur(10px);
    border:1px solid var(--line);border-radius:14px;
    padding:8px 10px;margin:12px 0 6px;
  }
  .monthbar .seg{flex:1;background:transparent;border:0;padding:0}
  .mb-label{
    font-size:10.5px;letter-spacing:.12em;text-transform:uppercase;
    color:var(--muted);white-space:nowrap;padding-left:4px;font-weight:600;
  }

  /* chart */
  .chartbox{display:grid;gap:10px;align-items:end;margin-top:16px}
  .cbar{display:flex;flex-direction:column;align-items:center;justify-content:flex-end}
  .cval{font-size:13px;font-weight:800;margin-bottom:6px;letter-spacing:-.01em}
  .cbartrack{height:172px;width:100%;display:flex;align-items:flex-end;justify-content:center}
  .cbarfill{
    width:100%;max-width:78px;border-radius:10px 10px 6px 6px;
    transition:height .45s cubic-bezier(.4,0,.2,1), background .3s;
    min-height:4px;
  }
  .clabel{font-size:11.5px;color:var(--muted);margin-top:9px;text-align:center;line-height:1.25}
  .cbar.me .cbarfill{background:linear-gradient(180deg,var(--violet),#5a4bd6);box-shadow:0 0 26px rgba(139,124,246,.35)}
  .cbar.avg .cbarfill{background:linear-gradient(180deg,#4b5fa8,#2b3a66)}
  .cbar.launch .cbarfill{background:linear-gradient(180deg,#fbbf24,#b45309)}
  .cbar.peak .cbarfill{background:linear-gradient(180deg,#f87171,#b91c1c)}
  .cbar.me .cval{color:var(--violet)}
  .cbar.me .clabel{color:var(--text);font-weight:700}

  /* funnel */
  .fstep{margin:16px 0}
  .fstep .ft{display:flex;justify-content:space-between;align-items:baseline;gap:10px;margin-bottom:7px}
  .fstep .ft span{font-size:13.5px;color:var(--muted)}
  .fstep .ft b{font-size:clamp(20px,5vw,24px);letter-spacing:-.02em;white-space:nowrap}
  .fstep .ft small{font-size:12px;color:var(--muted);font-weight:600}
  .track{height:12px;background:#0e1526;border-radius:99px;overflow:hidden;border:1px solid var(--line)}
  .fill{height:100%;border-radius:99px;transition:width .5s cubic-bezier(.4,0,.2,1)}
  .c1{background:linear-gradient(90deg,#4f8ef7,#63b3ff)}
  .c2{background:linear-gradient(90deg,#8b7cf6,#a78bfa)}
  .c3{background:linear-gradient(90deg,#5ee2a8,#34d399)}
  .conv{font-size:12.5px;color:var(--muted);margin-top:7px}
  .conv b{color:var(--text)}

  /* speed */
  .speedlist{display:grid;gap:10px;margin-top:16px}
  .si{background:#0e1526;border:1px solid var(--line);border-radius:13px;padding:13px 14px}
  .si .num{font-size:clamp(22px,6vw,28px);font-weight:800;letter-spacing:-.03em}
  .si .cap{font-size:13px;color:var(--muted);margin-top:3px}
  .si.warn{border-color:#5a3a1a}
  .si.warn .num{color:var(--amber)}
  .si.bad{border-color:#5b2323}
  .si.bad .num{color:var(--red)}

  .splitbar{display:flex;height:34px;border-radius:10px;overflow:hidden;margin-top:16px;border:1px solid var(--line)}
  .splitbar div{display:flex;align-items:center;justify-content:center;font-size:12px;font-weight:700;transition:width .4s ease}
  .s-eve{background:linear-gradient(90deg,var(--violet),#6d5bd8);color:#fff}
  .s-day{background:#1b2440;color:var(--muted)}
  .legend{display:flex;gap:14px;flex-wrap:wrap;margin-top:10px;font-size:12.5px;color:var(--muted)}
  .dot{display:inline-block;width:9px;height:9px;border-radius:3px;margin-right:6px;vertical-align:middle}

  /* slider block */
  .sliderHead{display:flex;justify-content:space-between;align-items:flex-end;gap:12px;margin:18px 0 6px}
  .bigNum{font-size:clamp(34px,10vw,52px);font-weight:800;letter-spacing:-.04em;line-height:1}
  .badge{
    font-size:13px;font-weight:750;padding:7px 14px;border-radius:99px;white-space:nowrap;
    border:1px solid transparent;transition:all .2s;
  }
  .st-def{background:rgba(248,113,113,.14);color:var(--red);border-color:rgba(248,113,113,.35)}
  .st-ok{background:rgba(94,226,168,.14);color:var(--mint);border-color:rgba(94,226,168,.35)}
  .st-res{background:rgba(139,124,246,.14);color:var(--violet);border-color:rgba(139,124,246,.35)}

  input[type=range]{
    -webkit-appearance:none;appearance:none;width:100%;height:34px;background:transparent;cursor:pointer;margin:4px 0 0;
  }
  input[type=range]::-webkit-slider-runnable-track{
    height:8px;border-radius:99px;background:#1c2745;border:1px solid var(--line);
  }
  input[type=range]::-webkit-slider-thumb{
    -webkit-appearance:none;width:26px;height:26px;border-radius:50%;
    background:var(--mint);border:4px solid #0a0f1e;margin-top:-10px;
    box-shadow:0 4px 14px rgba(94,226,168,.4);cursor:grab;
  }
  input[type=range]::-moz-range-track{height:8px;border-radius:99px;background:#1c2745;border:1px solid var(--line)}
  input[type=range]::-moz-range-thumb{width:22px;height:22px;border-radius:50%;background:var(--mint);border:4px solid #0a0f1e;cursor:grab}
  .ticks{position:relative;height:16px;font-size:11px;color:var(--muted)}
  .ticks span{position:absolute;top:0;transform:translateX(-50%)}
  .ticks span:first-child{transform:none}
  .ticks span:last-child{transform:translateX(-100%)}

  .loadwrap{margin-top:18px}
  .loadbar{position:relative;height:16px;background:#0e1526;border-radius:99px;border:1px solid var(--line);overflow:hidden}
  .loadfill{height:100%;border-radius:99px;background:linear-gradient(90deg,#5ee2a8,#34d399);transition:width .3s ease,background .3s}
  .loadfill.is-def{background:linear-gradient(90deg,#f87171,#ef4444)}
  .loadfill.is-res{background:linear-gradient(90deg,#8b7cf6,#6d5bd8)}
  .mark{position:absolute;top:-3px;bottom:-3px;width:2px;background:rgba(233,237,249,.55)}
  .marklab{font-size:11px;color:var(--muted);margin-top:7px;line-height:1.5}

  .calcline{
    display:flex;justify-content:space-between;align-items:center;gap:10px;
    padding:12px 0;border-bottom:1px solid var(--line);font-size:14px;
  }
  .calcline:last-child{border-bottom:0}
  .calcline span{color:var(--muted)}
  .calcline b{font-size:17px;letter-spacing:-.01em;white-space:nowrap}
  .calcline b.hi{color:var(--mint);font-size:clamp(20px,5vw,24px)}
  .calcline b.neg{color:var(--red)}
  .calcline b.pos{color:var(--mint)}

  .assume{
    background:rgba(94,226,168,.06);border:1px dashed rgba(94,226,168,.3);
    border-radius:12px;padding:13px 14px;font-size:13px;color:var(--muted);margin-top:16px;
  }
  .assume b{color:var(--text)}
  .assume small{display:block;margin-top:8px;font-size:11.5px;opacity:.8}

  /* verdict */
  .verdict{
    background:linear-gradient(150deg,#163629 0%, #10222c 60%);
    border:1px solid rgba(94,226,168,.3);
    border-radius:20px;padding:24px 18px;margin-top:16px;
  }
  .verdict h2{color:var(--mint)}
  .vlist{margin:16px 0 0;padding:0;list-style:none;display:grid;gap:12px}
  .vlist li{display:flex;gap:11px;font-size:14.5px;color:#cfd8ea;line-height:1.5}
  .vlist li i{
    flex:0 0 22px;height:22px;border-radius:7px;background:rgba(94,226,168,.16);
    color:var(--mint);font-style:normal;font-size:13px;font-weight:800;
    display:flex;align-items:center;justify-content:center;margin-top:1px;
  }

  /* modal */
  .overlay{
    position:fixed;inset:0;background:rgba(4,7,14,.74);backdrop-filter:blur(6px);
    display:none;align-items:center;justify-content:center;padding:16px;z-index:60;
  }
  .overlay.open{display:flex;animation:fade .18s ease}
  @keyframes fade{from{opacity:0}to{opacity:1}}
  .modal{
    background:#121a2e;border:1px solid var(--line);border-radius:20px;
    max-width:520px;width:100%;max-height:88vh;overflow:auto;padding:22px 18px;
    animation:pop .2s cubic-bezier(.2,.9,.3,1.2);
  }
  @keyframes pop{from{transform:translateY(14px) scale(.98);opacity:0}to{transform:none;opacity:1}}
  .modal h3{margin:0 0 8px;font-size:22px;letter-spacing:-.01em}
  .modal p{margin:0 0 12px;font-size:14.5px;color:var(--muted);line-height:1.55}
  .modal p b{color:var(--text)}
  .modal .mbig{font-size:clamp(28px,8vw,40px);font-weight:800;color:var(--mint);letter-spacing:-.03em;margin:6px 0 12px}
  .modal .mrow{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:14px 0 18px}
  .mrow div{background:#0e1526;border:1px solid var(--line);border-radius:12px;padding:11px 12px}
  .mrow b{display:block;font-size:19px;letter-spacing:-.02em}
  .mrow span{font-size:11.5px;color:var(--muted)}

  footer{text-align:center;color:#5b6785;font-size:12px;margin-top:34px;line-height:1.7}

  @media(min-width:720px){
    .wrap{padding:44px 24px 90px}
    .card{padding:30px 32px}
    .hero{padding:40px 36px}
    .hero-kpis{grid-template-columns:repeat(4,1fr);gap:12px}
    .speedlist{grid-template-columns:repeat(3,1fr)}
    .fstep{margin:22px 0}
    .cbartrack{height:200px}
  }
  @media(max-width:380px){
    .wrap{padding-left:11px;padding-right:11px}
    .card{padding:18px 14px}
    .hero{padding:22px 15px}
    .hk{padding:11px 10px}
    .mb-label{display:none}
  }
</style>
</head>
<body>
<div class="wrap">

  <!-- ============ 1. HERO ============ -->
  <header class="hero">
    <p class="eyebrow">NovaSkill · отдел продаж · июнь–август 2026</p>
    <h1>Подрядчик не справляется.<br>Пора <em>нанимать своих</em>.</h1>
    <p class="lede" id="heroLede"></p>
    <button class="btn js-reveal">Показать рекомендацию →</button>

    <div class="hero-kpis">
      <div class="hk"><b id="hkContacts">176</b><span>новых контактов в день</span></div>
      <div class="hk"><b id="hkTouch">8 ч 40 мин</b><span>медиана первого касания</span></div>
      <div class="hk"><b id="hkAuto">65 %</b><span>сообщений закрывает автоматика</span></div>
      <div class="hk"><b id="hkStaff">13</b><span>человек в штате · твой сценарий</span></div>
    </div>
  </header>

  <!-- ============ ГЛОБАЛЬНЫЙ ВЫБОР ПЕРИОДА ============ -->
  <div class="monthbar">
    <span class="mb-label">Период</span>
    <div class="seg" id="segMonth">
      <button data-m="june">Июнь</button>
      <button data-m="july">Июль</button>
      <button data-m="august" class="is-active">Август</button>
    </div>
  </div>

  <!-- ============ 2. ПОТОК ============ -->
  <section class="card">
    <h2>Поток вырос почти вдвое</h2>
    <p class="sub" id="flowSub"></p>

    <div class="seg" id="segMetric" style="margin-bottom:4px">
      <button data-k="warm" class="is-active">Тёплые контакты</button>
      <button data-k="hot">Горячие заявки</button>
    </div>

    <div class="chartbox" id="chartBox"></div>
    <div class="assume" id="flowNote"></div>
  </section>

  <!-- ============ 3. ВОРОНКА ============ -->
  <section class="card">
    <h2>Где теряются деньги</h2>
    <p class="sub" id="funnelSub"></p>

    <div class="seg" id="segFunnel" style="margin-bottom:6px">
      <button data-f="warm" class="is-active">Тёплые контакты</button>
      <button data-f="hot">Горячие заявки</button>
    </div>

    <div id="funnelBody"></div>
    <div class="assume" id="funnelNote"></div>
  </section>

  <!-- ============ 4. СКОРОСТЬ ============ -->
  <section class="card">
    <h2 id="speedTitle">Клиент ждёт ответа 8 ч 40 мин</h2>
    <p class="sub" id="speedSub">Именно поэтому воронка протекает: к утру человек уже купил у другого.</p>

    <div class="speedlist">
      <div class="si bad">
        <div class="num" id="s15">6 %</div>
        <div class="cap">получают ответ за 15 минут</div>
      </div>
      <div class="si warn">
        <div class="num" id="s3h">34 %</div>
        <div class="cap">получают ответ за 3 рабочих часа</div>
      </div>
      <div class="si">
        <div class="num" id="sAuto">65 %</div>
        <div class="cap">сообщений сначала закрывает только автоматика</div>
      </div>
    </div>

    <div class="splitbar">
      <div class="s-eve" id="evePart">64 %</div>
      <div class="s-day" id="dayPart">36 %</div>
    </div>
    <div class="legend">
      <span><i class="dot" style="background:var(--violet)"></i><span id="eveLegend">18:30–22:30 — вечерний пик</span></span>
      <span><i class="dot" style="background:#1b2440"></i>остальной день</span>
    </div>

    <div class="assume">
      Менеджер подрядчика тратит <b>128 минут</b> в день на телефон (включая гудки)
      и имеет <b>6,2 часа</b> зафиксированной активности. В смене в среднем <b>9,2 человека</b> из 12 в штате.
      <small>Август — замеренный период. Июнь и июль восстановлены по той же методике (поток ниже, ответ быстрее).</small>
    </div>
  </section>

  <!-- ============ 5. ШТАТ ============ -->
  <section class="card">
    <h2>Сколько людей нужно в смене</h2>
    <p class="sub">Двигай ползунок — пересчитывается всё: нагрузка, статус, штат и клиенты на менеджера.</p>

    <div class="sliderHead">
      <div>
        <div class="bigNum" id="shiftNum">7</div>
        <div style="font-size:13px;color:var(--muted);margin-top:4px">менеджеров в смене</div>
      </div>
      <div class="badge st-ok" id="statusBadge">Баланс</div>
    </div>

    <input type="range" id="slider" min="3" max="14" step="1" value="7" aria-label="Менеджеров в смене">
    <div class="ticks" id="ticks">
      <span style="left:0%">3</span>
      <span style="left:36.4%">7</span>
      <span style="left:63.6%">10</span>
      <span style="left:100%">14</span>
    </div>

    <div class="loadwrap">
      <div class="loadbar">
        <div class="loadfill" id="loadFill" style="width:57%"></div>
        <div class="mark" style="left:58.33%"></div>
      </div>
      <div class="marklab">
        Нагрузка на одного менеджера: <b id="loadNum">6,9 ч</b> из 12 ч шкалы · риска = норма <b>7 ч</b>
      </div>
    </div>

    <div style="margin-top:14px">
      <button class="btn btn-ghost btn-sm" id="btnRecShifts">Рекомендуемый сценарий: 7 в смене</button>
    </div>

    <div style="margin-top:18px">
      <div class="calcline"><span>Клиентов в день (<span id="calMonth">август</span>)</span><b id="calClients">176</b></div>
      <div class="calcline"><span>Полезной работы нужно в день</span><b id="calHours">48 ч</b></div>
      <div class="calcline"><span>Нагрузка на одного при <span id="calN">7</span> в смене</span><b id="calLoad">6,9 ч</b></div>
      <div class="calcline"><span>Запас или перегруз на менеджера</span><b class="pos" id="calSpare">+0,1 ч</b></div>
      <div class="calcline"><span>Клиентов на одного менеджера в день</span><b id="calPerMan">25</b></div>
      <div class="calcline"><span>Смен в неделю (7 дней без выходных)</span><b id="calWeek">49</b></div>
      <div class="calcline"><span>Базовый штат при графике 5/2</span><b id="calBase">10</b></div>
      <div class="calcline"><span>Штат с резервом 25 % (отпуска, болезни, пики)</span><b class="hi" id="calFull">13</b></div>
      <div class="calcline"><span>Для сравнения: подрядчик держит 9,2 в смене</span><b id="calContractor">5,2 ч</b></div>
    </div>

    <div class="assume" id="staffNote"></div>
  </section>

  <!-- ============ 6. РЕШЕНИЕ ============ -->
  <section class="verdict">
    <h2>Решение: переходить на свой отдел</h2>
    <ul class="vlist">
      <li><i>1</i><span><b>Спрос есть.</b> Поток вырос с 92 до 176 контактов в день за три месяца — и продолжает расти.</span></li>
      <li><i>2</i><span><b>Подрядчик не догоняет.</b> 8 ч 40 мин до первого касания и 65 % сообщений, закрытых автоматикой.</span></li>
      <li><i>3</i><span><b>Своя команда решает это расписанием:</b> вечерние смены 18:30–22:30 под 64 % потока.</span></li>
      <li><i>4</i><span id="vStaff"><b>Штат — 13 человек:</b> 10 базовых (5/2) плюс 25 % резерва на отпуска, болезни и дни запусков.</span></li>
      <li><i>5</i><span><b>Первым шагом</b> — бот на первое касание и вечерняя смена, людей добирать по мере роста.</span></li>
    </ul>
    <div style="margin-top:22px">
      <button class="btn js-reveal">Показать рекомендацию →</button>
    </div>
  </section>

  <footer>
    Учебный кейс NovaSkill · данные вымышленные<br>
    Источники: условные CRM, телефония и платформа курса
  </footer>
</div>

<!-- ============ MODAL ============ -->
<div class="overlay" id="overlay" role="dialog" aria-modal="true" aria-labelledby="mTitle">
  <div class="modal">
    <p class="eyebrow" style="margin-bottom:6px">Рекомендация</p>
    <h3 id="mTitle">Да, переходим на собственный отдел</h3>
    <div class="mbig" id="mBig">13 человек</div>
    <p id="mText"></p>
    <div class="mrow">
      <div><b id="mR1">6,9 ч</b><span>нагрузка на менеджера (норма 7 ч)</span></div>
      <div><b id="mR2">48 ч</b><span>полезной работы требуется в день</span></div>
      <div><b id="mR3">64 %</b><span>потока приходит вечером</span></div>
      <div><b id="mR4">8 ч 40 мин</b><span>медиана первого касания</span></div>
    </div>
    <p id="mRec"></p>
    <button class="btn btn-ghost" id="closeModal" style="width:100%">Понятно, закрыть</button>
  </div>
</div>

<script>
(function(){
  "use strict";

  /* ================= ДАННЫЕ =================
     Август — исходные цифры задания.
     Июнь и июль — та же методика: часы работы и скорость
     пересчитаны пропорционально потоку.            */
  var DATA = {
    june:   {name:"Июнь",   warm:92,  hot:9,  hours:25, touch:"7 ч 05 мин", m15:8, m3h:38, auto:60, evening:61},
    july:   {name:"Июль",   warm:127, hot:14, hours:35, touch:"7 ч 55 мин", m15:7, m3h:36, auto:62, evening:63},
    august: {name:"Август", warm:176, hot:18, hours:48, touch:"8 ч 40 мин", m15:6, m3h:34, auto:65, evening:64}
  };

  var AVG_WARM = 132;   // (92 + 127 + 176) / 3
  var AVG_HOT  = 14;    // (9 + 14 + 18) / 3
  var LAUNCH   = 420;   // средний день живого запуска
  var PEAK     = 690;   // максимальный пик
  var HOT_PEAK = 86;

  var NORM   = 7;       // ч полезной работы на менеджера за смену
  var SCALE  = 12;      // верх шкалы нагрузки
  var RESERVE = 0.25;

  var state = {month:"august", funnel:"warm", metric:"warm", shifts:7};

  var $ = function(id){ return document.getElementById(id); };

  function num(v){
    if(v >= 10) return String(Math.round(v));
    return String(Math.round(v*10)/10).replace(".", ",");
  }
  function ratio(m){ return (m.warm / m.hot).toFixed(1).replace(".", ","); }

  /* ---------- расчёт штата под сценарий ---------- */
  function staffCalc(){
    var m = DATA[state.month];
    var n = state.shifts;
    var load = m.hours / n;            // ч на одного менеджера
    var weekly = n * 7;                // смен в неделю
    var base = Math.ceil(weekly / 5);  // график 5/2
    var full = Math.ceil(weekly / 5 * (1 + RESERVE));
    var status;
    if(load > NORM)        status = "def";
    else if(load >= 5.6)   status = "ok";
    else                   status = "res";

    return {
      load: load,
      spare: NORM - load,
      weekly: weekly,
      base: base,
      full: full,
      perMan: m.warm / n,
      status: status,
      label: status === "def" ? "Дефицит" : (status === "ok" ? "Баланс" : "Резерв")
    };
  }

  function recShifts(){ return Math.ceil(DATA[state.month].hours / NORM); }

  /* ================= 1. HERO ================= */
  function renderHero(){
    var m = DATA[state.month];
    var c = staffCalc();

    $("heroLede").innerHTML =
      "<b>" + m.evening + " %</b> клиентов пишут вечером, с 18:30 до 22:30, а медиана первого касания — <b>" +
      m.touch + "</b>. Дело не в количестве людей в смене, а в том, что вечерние смены не закрыты " +
      "и первое касание отдано роботу.";

    $("hkContacts").textContent = m.warm;
    $("hkTouch").textContent    = m.touch;
    $("hkAuto").textContent     = m.auto + " %";
    $("hkStaff").textContent    = c.full;
  }

  /* ================= 2. ПОТОК ================= */
  function renderChart(){
    var m = DATA[state.month];
    var bars, sub;

    if(state.metric === "warm"){
      sub = m.name + ": " + m.warm + " тёплых контактов в день";
      bars = [
        {t:m.name,                 v:m.warm,  cls:"me"},
        {t:"Среднее за 3 месяца",  v:AVG_WARM,cls:"avg"},
        {t:"День запуска",         v:LAUNCH,  cls:"launch"},
        {t:"Пик запуска",          v:PEAK,    cls:"peak"}
      ];
    }else{
      sub = m.name + ": " + m.hot + " горячих заявок в день";
      bars = [
        {t:m.name,                v:m.hot,    cls:"me"},
        {t:"Среднее за 3 месяца", v:AVG_HOT,  cls:"avg"},
        {t:"Пик за день",         v:HOT_PEAK, cls:"peak"}
      ];
    }

    var max = 0;
    bars.forEach(function(b){ if(b.v > max) max = b.v; });

    var html = "";
    bars.forEach(function(b){
      var h = (b.v / max * 100).toFixed(1);
      html +=
        '<div class="cbar ' + b.cls + '">' +
          '<div class="cval">' + num(b.v) + '</div>' +
          '<div class="cbartrack"><div class="cbarfill" style="height:' + h + '%"></div></div>' +
          '<div class="clabel">' + b.t + '</div>' +
        '</div>';
    });
    $("chartBox").innerHTML = html;
    $("chartBox").style.gridTemplateColumns = "repeat(" + bars.length + ", minmax(0,1fr))";
    $("flowSub").textContent = sub;

    $("flowNote").innerHTML =
      "В дни живого запуска — <b>" + LAUNCH + " контактов</b> в среднем и до <b>" + PEAK + "</b> на пике, " +
      "горячих заявок — до <b>" + HOT_PEAK + "</b> за день. Пик длится <b>2 дня</b>, отдел работает <b>7 дней в неделю</b>. " +
      "В " + (state.month === "august" ? "августе" : state.month === "july" ? "июле" : "июне") +
      " соотношение: <b>1 горячая заявка на " + ratio(m) + " тёплых контактов</b>.";
  }

  /* ================= 3. ВОРОНКА ================= */
  function renderFunnel(){
    var m = DATA[state.month];
    var kind = state.funnel;
    var base = kind === "warm" ? m.warm : m.hot;
    var pcts = kind === "warm" ? [64, 18, 7] : [82, 61, 43];
    var labels = [
      "Начали диалог",
      "Оформили заказ или внесли деньги",
      "Полностью оплатили за 14 дней"
    ];
    var colors = ["c1", "c2", "c3"];

    var html = "";
    var counted = [];

    for(var i = 0; i < 3; i++){
      var v = base * pcts[i] / 100;
      counted.push(v);

      html +=
        '<div class="fstep">' +
          '<div class="ft"><span>' + labels[i] + '</span>' +
            '<b>' + num(v) + ' <small>из ' + base + '</small></b></div>' +
          '<div class="track"><div class="fill ' + colors[i] + '" style="width:' + pcts[i] + '%"></div></div>' +
          '<div class="conv"><b>' + pcts[i] + ' %</b> входящих</div>' +
        '</div>';

      if(i < 2){
        html += '<div class="conv">↓ <b>' + Math.round(pcts[i+1] / pcts[i] * 100) + ' %</b> переходит на следующий шаг</div>';
      }
    }
    $("funnelBody").innerHTML = html;

    $("funnelSub").textContent = (kind === "warm"
      ? "Тёплые контакты · "
      : "Горячие заявки · ") + m.name + ": " + base + " в день";

    if(kind === "warm"){
      $("funnelNote").innerHTML =
        "<b>" + m.name + ":</b> из " + m.warm + " тёплых контактов в день диалог начинают " + num(counted[0]) +
        ", до оплаты доходят " + num(counted[2]) + ". " + num(m.warm - counted[0]) +
        " человек не вступают в разговор вообще.";
    }else{
      $("funnelNote").innerHTML =
        "<b>" + m.name + ":</b> из " + m.hot + " горячих заявок в день диалог начинают " + num(counted[0]) +
        ", оплачивают " + num(counted[2]) + ". Горячая заявка в 6 раз ценнее тёплого контакта — " +
        "и именно её теряет подрядчик из-за " + m.touch + " до первого ответа.";
    }

    Array.prototype.forEach.call($("segFunnel").children, function(b){
      b.classList.toggle("is-active", b.dataset.f === kind);
    });
  }

  /* ================= 4. СКОРОСТЬ ================= */
  function renderSpeed(){
    var m = DATA[state.month];

    $("speedTitle").textContent = "Клиент ждёт ответа " + m.touch;
    $("s15").textContent   = m.m15 + " %";
    $("s3h").textContent   = m.m3h + " %";
    $("sAuto").textContent = m.auto + " %";

    $("evePart").style.width = m.evening + "%";
    $("dayPart").style.width = (100 - m.evening) + "%";
    $("evePart").textContent = m.evening + " %";
    $("dayPart").textContent = (100 - m.evening) + " %";
    $("eveLegend").textContent = "18:30–22:30 — вечерний пик (" + m.evening + " %)";
  }

  /* ================= 5. ШТАТ ================= */
  function renderStaff(){
    var m = DATA[state.month];
    var c = staffCalc();

    $("shiftNum").textContent = state.shifts;

    var badge = $("statusBadge");
    badge.textContent = c.label;
    badge.className = "badge " + (c.status === "def" ? "st-def" : c.status === "ok" ? "st-ok" : "st-res");

    var fill = $("loadFill");
    fill.style.width = Math.min(100, c.load / SCALE * 100).toFixed(1) + "%";
    fill.className = "loadfill" + (c.status === "def" ? " is-def" : c.status === "res" ? " is-res" : "");

    $("loadNum").textContent = num(c.load) + " ч";

    $("calMonth").textContent   = m.name.toLowerCase();
    $("calClients").textContent = m.warm;
    $("calHours").textContent   = m.hours + " ч";
    $("calN").textContent       = state.shifts;
    $("calLoad").textContent    = num(c.load) + " ч";

    var spareEl = $("calSpare");
    if(c.spare >= 0){
      spareEl.textContent = "+" + num(c.spare) + " ч";
      spareEl.className = "pos";
    }else{
      spareEl.textContent = "−" + num(-c.spare) + " ч";
      spareEl.className = "neg";
    }

    $("calPerMan").textContent    = num(c.perMan);
    $("calWeek").textContent      = c.weekly;
    $("calBase").textContent      = c.base;
    $("calFull").textContent      = c.full;
    $("calContractor").textContent = num(m.hours / 9.2) + " ч";

    var rec = recShifts();
    $("btnRecShifts").textContent = "Рекомендуемый сценарий: " + rec + " в смене";

    var contractorLoad = m.hours / 9.2;
    var contractorLabel = contractorLoad > NORM ? "дефицит" :
                          contractorLoad >= 5.6 ? "баланс" : "запас";

    $("staffNote").innerHTML =
      "<b>Проверка:</b> в " + m.name.toLowerCase() + " подрядчик держит 9,2 человека в смене — " +
      "это " + num(contractorLoad) + " ч на менеджера, статус «" + contractorLabel + "». " +
      "Формально людей хватает, но ответ всё равно идёт " + m.touch + ". " +
      "Значит, упирается не в число голов, а в вечерние смены и в то, что первое касание отдано роботу.";

    // пункт решения
    var recShift = recShifts();
    var recWeekly = recShift * 7;
    var recBase = Math.ceil(recWeekly / 5);
    var recFull = Math.ceil(recWeekly / 5 * (1 + RESERVE));
    $("vStaff").innerHTML =
      "<b>Штат на " + m.name.toLowerCase() + " — " + recFull + " человек:</b> " + recBase +
      " базовых (5/2) плюс 25 % резерва на отпуска, болезни и дни запусков. " +
      "В смене — " + recShift + ", из них минимум половина в вечернем окне.";
  }

  /* ================= МОДАЛКА ================= */
  var overlay = $("overlay");
  var lastFocus = null;

  function openModal(){
    var m = DATA[state.month];
    var c = staffCalc();
    var rec = recShifts();
    var recFull = Math.ceil(Math.ceil(rec * 7 / 5) * 1.25);

    $("mBig").textContent = c.full + " человек";

    $("mText").innerHTML =
      "Сценарий: <b>" + state.shifts + " менеджеров в смене</b>, " + m.name + ". " +
      "Нагрузка — <b>" + num(c.load) + " ч</b> на человека (норма 7 ч), статус — <b>" + c.label + "</b>. " +
      "Базовый штат при 5/2 — " + c.base + ", с резервом 25 % — " + c.full + ".";

    $("mR1").textContent = num(c.load) + " ч";
    $("mR2").textContent = m.hours + " ч";
    $("mR3").textContent = m.evening + " %";
    $("mR4").textContent = m.touch;

    $("mRec").innerHTML =
      "Рекомендуемый сценарий для " + m.name.toLowerCase() + ": <b>" + rec + " в смене</b> → штат <b>" +
      recFull + " человек</b>. Первый шаг — бот на первое касание и вечерняя смена 18:30–22:30.";

    overlay.classList.add("open");
    document.body.style.overflow = "hidden";
    lastFocus = document.activeElement;
    $("closeModal").focus();
  }
  function closeModal(){
    overlay.classList.remove("open");
    document.body.style.overflow = "";
    if(lastFocus && lastFocus.focus) lastFocus.focus();
  }

  /* ================= СОБЫТИЯ ================= */
  $("segMonth").addEventListener("click", function(e){
    var b = e.target.closest("button");
    if(!b) return;
    state.month = b.dataset.m;
    Array.prototype.forEach.call($("segMonth").children, function(x){
      x.classList.toggle("is-active", x.dataset.m === state.month);
    });
    renderAll();
  });

  $("segMetric").addEventListener("click", function(e){
    var b = e.target.closest("button");
    if(!b) return;
    state.metric = b.dataset.k;
    Array.prototype.forEach.call($("segMetric").children, function(x){
      x.classList.toggle("is-active", x.dataset.k === state.metric);
    });
    renderChart();
  });

  $("segFunnel").addEventListener("click", function(e){
    var b = e.target.closest("button");
    if(!b) return;
    state.funnel = b.dataset.f;
    renderFunnel();
  });

  $("slider").addEventListener("input", function(){
    state.shifts = parseInt(this.value, 10);
    renderHero();
    renderStaff();
  });

  $("btnRecShifts").addEventListener("click", function(){
    state.shifts = recShifts();
    $("slider").value = state.shifts;
    renderHero();
    renderStaff();
  });

  Array.prototype.forEach.call(document.querySelectorAll(".js-reveal"), function(b){
    b.addEventListener("click", openModal);
  });
  $("closeModal").addEventListener("click", closeModal);
  overlay.addEventListener("click", function(e){ if(e.target === overlay) closeModal(); });
  document.addEventListener("keydown", function(e){
    if(e.key === "Escape" && overlay.classList.contains("open")) closeModal();
  });

  /* ================= СТАРТ ================= */
  function renderAll(){
    renderHero();
    renderChart();
    renderFunnel();
    renderSpeed();
    renderStaff();
  }

  renderAll();

})();
</script>
</body>
</html>
