
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>AI PRO 2026 | SYSTEM</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;900&display=swap" rel="stylesheet">
    <style>
        :root { --neon: #00f2ff; --bg: #050505; --card: rgba(20, 20, 20, 0.8); }
        body { margin: 0; background: var(--bg); color: #fff; font-family: 'Orbitron', sans-serif; overflow: hidden; }
        
        /* Chống phóng to khi nhập */
        input, button, select, textarea { font-size: 16px !important; }
        
        .container { max-width: 400px; margin: 0 auto; padding: 20px; height: 100vh; position: relative; z-index: 2; }
        .glass { background: var(--card); backdrop-filter: blur(15px); border: 1px solid rgba(0,242,255,0.2); border-radius: 20px; padding: 20px; margin-bottom: 20px; }
        
        .btn-main { width: 100%; padding: 15px; background: linear-gradient(90deg, #00f2ff, #7000ff); border: none; border-radius: 10px; color: #fff; font-weight: 900; cursor: pointer; text-transform: uppercase; }
        .btn-lixi { background: transparent; border: 1px solid var(--neon); color: var(--neon); padding: 10px; width: 100%; border-radius: 10px; margin-top: 10px; cursor: pointer; }
        
        /* Modal Lì xì */
        .modal { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.9); z-index: 100; justify-content: center; align-items: center; padding: 20px; }
        
        #canvas { position: fixed; top: 0; left: 0; pointer-events: none; z-index: 1; }
    </style>
</head>
<body>
<canvas id="canvas"></canvas>

<div class="container">
    <h1 style="text-align: center; color: var(--neon);">AI PRO 2026</h1>
    
    <div class="glass">
        <input type="text" id="code" placeholder="NHẬP MÃ MD5..." style="width:100%; padding:15px; background:#000; border:1px solid #333; border-radius:10px; color:#fff; box-sizing:border-box; margin-bottom:10px;">
        <button class="btn-main" onclick="predict()">PHÂN TÍCH AI</button>
        <button class="btn-lixi" onclick="document.getElementById('m').style.display='flex'">🧧 LÌ XÌ ADMIN</button>
    </div>

    <div class="glass" style="text-align:center;">
        <div id="res" style="font-size: 2.5rem; color: var(--neon);">---</div>
    </div>
</div>

<div class="modal" id="m">
    <div class="glass" style="max-width:300px; text-align:center;">
        <h2 style="color:var(--neon)">HỖ TRỢ ADMIN</h2>
        <p style="font-size:0.9rem">VCB: 3382962182<br>TRAN NHAT HOANG</p>
        <button class="btn-main" onclick="document.getElementById('m').style.display='none'">ĐÃ LÌ XÌ - THOÁT</button>
    </div>
</div>

<script>
    function predict(){
        let r = Math.random() > 0.5 ? "TÀI" : "XỈU";
        document.getElementById('res').innerText = r;
    }

    // Nền chuyển động
    const c=document.getElementById('canvas'), x=c.getContext('2d');
    c.width=window.innerWidth; c.height=window.innerHeight;
    let p=Array.from({length:60},()=>({x:Math.random()*c.width, y:Math.random()*c.height, s:Math.random()*2}));
    function draw(){
        x.clearRect(0,0,c.width,c.height); x.fillStyle='rgba(0,242,255,0.3)';
        p.forEach(pt=>{ x.beginPath(); x.arc(pt.x,pt.y,pt.s,0,Math.PI*2); x.fill(); pt.y=(pt.y+0.5)%c.height; });
        requestAnimationFrame(draw);
    } draw();
</script>
</body>
</html>
