<!DOCTYPE html>  
<html lang="es">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>STUDIO 21 - Luxury Business CRM</title>  
    <style>  
        :root {   
            --oro: #D4AF37;   
            --oro-brillante: #FFD700;  
            --negro: #000000;   
            --gris-premium: #0a0a0a;  
            --borde: 2px solid #D4AF37;  
        }  
  
        body {   
            font-family: 'Playfair Display', serif, 'Segoe UI';   
            background-color: var(--negro);   
            color: #fff;   
            margin: 0;   
            display: flex;   
            justify-content: center;  
            min-height: 100vh;  
        }  
  
        /* Marco Dorado Principal */  
        .app-frame {  
            width: 95%;  
            max-width: 1100px;  
            margin: 20px;  
            background: var(--gris-premium);  
            border: var(--borde);  
            box-shadow: 0 0 40px rgba(212, 175, 55, 0.15);  
            padding: 40px;  
            position: relative;  
            display: flex;  
            flex-direction: column;  
        }  
  
        /* Buscador Superior */  
        .top-nav { display: flex; justify-content: flex-end; margin-bottom: 30px; }  
        .search-area { display: flex; border: 1px solid var(--oro); border-radius: 25px; background: rgba(0,0,0,0.6); overflow: hidden; }  
        .search-area input { background: transparent; border: none; color: white; padding: 10px 20px; outline: none; width: 200px; }  
  
        /* Vistas */  
        .view { display: none; width: 100%; animation: fadeIn 0.5s ease; }  
        .view.active { display: flex; flex-direction: column; align-items: center; }  
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }  
  
        /* Logo Central */  
        .logo-box { border: 1px solid var(--oro); padding: 15px; margin-bottom: 20px; box-shadow: inset 0 0 15px rgba(212, 175, 55, 0.2); }  
        .logo-img { max-width: 280px; height: auto; display: block; }  
  
        /* Tarjeta de Cliente */  
        .client-card {  
            display: grid;  
            grid-template-columns: 1fr 1fr;  
            gap: 35px;  
            width: 100%;  
            border: 1px solid var(--oro);  
            padding: 30px;  
            background: #000;  
            position: relative;  
            box-sizing: border-box;  
        }  
  
        .corner-monito { position: absolute; top: 15px; right: 15px; font-size: 24px; color: var(--oro); opacity: 0.6; }  
  
        /* Controles */  
        label { color: var(--oro); font-size: 12px; letter-spacing: 2px; display: block; margin-top: 15px; }  
        select, textarea, input[type="datetime-local"], .input-reg {  
            width: 100%; background: #111; border: 1px solid #333; color: #fff; padding: 12px; margin-top: 5px; border-radius: 4px;  
        }  
        select:focus, input:focus { border-color: var(--oro); outline: none; }  
  
        .btn-gold {  
            background: linear-gradient(45deg, #D4AF37, #F5E050);  
            color: #000; border: none; padding: 12px 25px; font-weight: bold; text-transform: uppercase; cursor: pointer; transition: 0.3s; margin-top: 20px;  
        }  
        .btn-gold:hover { transform: translateY(-2px); box-shadow: 0 5px 15px rgba(212, 175, 55, 0.4); }  
  
        .btn-excel {  
            background: transparent; border: 1px solid #2ecc71; color: #2ecc71; padding: 10px 20px; border-radius: 5px; cursor: pointer; font-size: 12px; margin-top: 40px;  
        }  
        .btn-excel:hover { background: #2ecc71; color: #000; }  
  
        .btn-wa { background: #25D366; color: white; text-decoration: none; display: block; text-align: center; padding: 15px; margin-top: 20px; font-weight: bold; }  
  
        .history-wall { border: 1px solid #222; height: 280px; overflow-y: auto; padding: 15px; background: #050505; margin-top: 10px; }  
        .h-entry { border-left: 2px solid var(--oro); padding-left: 12px; margin-bottom: 15px; font-size: 14px; }  
    </style>  
</head>  
<body>  
  
<div class="app-frame">  
    <div class="top-nav">  
        <div class="search-area">  
            <input type="text" id="findIn" placeholder="Buscar por nombre...">  
            <button class="btn-gold" onclick="buscar()" style="margin:0; padding: 5px 20px; border-radius: 0;">🔍</button>  
        </div>  
    </div>  
  
    <div id="home" class="view active">  
        <div class="logo-box">  
            <a href="https://ibb.co/dwHXQWMn">  
                <img src="https://i.ibb.co/NdGfLVCw/logo-png.jpg" alt="STUDIO 21" class="logo-img">  
            </a>  
        </div>  
        <h1 style="color: var(--oro); letter-spacing: 8px; margin: 0;">STUDIO 21</h1>  
        <p style="color: #666; font-size: 14px;">EXCELLENCE IN BEAUTY & STYLE</p>  
  
        <div style="margin-top: 40px; width: 100%; max-width: 400px; text-align: center;">  
            <h4 style="color: var(--oro); border-bottom: 1px solid #222; padding-bottom: 10px;">REGISTRO DE FIDELIDAD</h4>  
            <input type="text" id="regN" class="input-reg" placeholder="Nombre Completo">  
            <input type="text" id="regT" class="input-reg" placeholder="Teléfono (WhatsApp)">  
            <button class="btn-gold" style="width: 100%;" onclick="registrar()">Crear Folio y Guardar</button>  
              
            <button class="btn-excel" onclick="exportarExcel()">📊 Exportar Base de Datos a Excel (.csv)</button>  
        </div>  
    </div>  
  
    <div id="profile" class="view">  
        <div class="client-card">  
            <div class="corner-monito" id="monitoIcon">👤</div>  
              
            <div>  
                <h2 id="dN" style="color: var(--oro); margin: 0;"></h2>  
                <p style="color: #444; font-size: 13px;">ID: <span id="dF" style="color: var(--oro); font-weight: bold;"></span></p>  
                  
                <label>FECHA Y HORA DEL SERVICIO:</label>  
                <input type="datetime-local" id="sFecha">  
  
                <label>SERVICIO REALIZADO:</label>  
                <select id="sTipo">  
                    <option value="" disabled selected>Seleccione...</option>  
                    <option value="Corte Dama">Corte Dama</option>  
                    <option value="Caballeros">Caballeros</option>  
                    <option value="Niños">Niños</option>  
                    <option value="Corte Barber">Corte Barber</option>  
                    <option value="Tintes">Tintes</option>  
                    <option value="Alaciado">Alaciado</option>  
                    <option value="Ondulado">Ondulado</option>  
                    <option value="Diseño de Imagen">Diseño de Imagen</option>  
                    <option value="Depilación con Cera">Depilación con Cera</option>  
                    <option value="Ceja Henna">Ceja Henna</option>  
                    <option value="Lifting Pestañas">Lifting Pestañas</option>  
                    <option value="Gelish">Gelish</option>  
                    <option value="Limpieza Facial">Limpieza Facial</option>  
                    <option value="Microblading">Microblading</option>  
                    <option value="Láser de Plasma">Láser de Plasma</option>  
                </select>  
  
                <label>NOTAS PERSONALIZADAS:</label>  
                <textarea id="sNota" rows="3" placeholder="Detalles técnicos o preferencias..."></textarea>  
                  
                <button class="btn-gold" style="width: 100%;" onclick="guardarV()">Actualizar Historial</button>  
            </div>  
  
            <div>  
                <h4 style="color: var(--oro); margin-top: 0;">LÍNEA DEL TIEMPO</h4>  
                <div id="hLog" class="history-wall"></div>  
                <a href="#" id="waLink" class="btn-wa" target="_blank">ENVIAR WHATSAPP</a>  
                <button onclick="back()" style="background:none; border:none; color:#333; width:100%; margin-top:15px; cursor:pointer; font-size: 12px;">← REGRESAR AL INICIO</button>  
            </div>  
        </div>  
    </div>  
</div>  
  
<script>  
    let db = [  
        { n: "Sicla", t: "9241287666", f: "S21-101", h: [], g: "F" },  
        { n: "Joss", t: "8125879762", f: "S21-102", h: [], g: "F" },  
        { n: "Adriana", t: "8121975062", f: "S21-103", h: [], g: "F" },  
        { n: "Alan", t: "8119871595", f: "S21-104", h: [], g: "M" },  
        { n: "Abel Chef", t: "8184744626", f: "S21-105", h: [], g: "M" }  
    ];  
    let actual = null;  
  
    function resetFecha() {  
        const ahora = new Date();  
        ahora.setMinutes(ahora.getMinutes() - ahora.getTimezoneOffset());  
        document.getElementById('sFecha').value = ahora.toISOString().slice(0, 16);  
    }  
  
    function buscar() {  
        let q = document.getElementById('findIn').value.toLowerCase().trim();  
        let c = db.find(x => x.n.toLowerCase().includes(q));  
        if(c && q !== "") {  
            actual = c;  
            document.getElementById('home').classList.remove('active');  
            document.getElementById('profile').classList.add('active');  
            document.getElementById('dN').innerText = c.n;  
            document.getElementById('dF').innerText = c.f;  
            document.getElementById('monitoIcon').innerText = (c.g === "M") ? "👨" : "👩";  
            resetFecha();  
            renderH();  
            updateWA();  
        } else { alert("Cliente no encontrado."); }  
    }  
  
    function guardarV() {  
        let s = document.getElementById('sTipo').value;  
        let n = document.getElementById('sNota').value;  
        let f = document.getElementById('sFecha').value.replace('T', ' ');  
        if(!s) return alert("Seleccione servicio.");  
          
        actual.h.unshift({ f, s, n });  
        actual.h.sort((a, b) => new Date(b.f) - new Date(a.f));  
        document.getElementById('sNota').value = "";  
        renderH();  
        alert("Visita registrada.");  
    }  
  
    function renderH() {  
        let l = document.getElementById('hLog');  
        l.innerHTML = actual.h.length ? actual.h.map(x => `  
            <div class="h-entry">  
                <small style="color:var(--oro)">${x.f}</small><br>  
                <strong>${x.s}</strong><br>  
                <span style="color:#888; font-size:12px;">${x.n || 'Sin notas.'}</span>  
            </div>  
        `).join('') : "Sin registros.";  
    }  
  
    function updateWA() {  
        const txt = encodeURIComponent(`¡Hola ${actual.n}! Te saludamos de STUDIO 21. Nos encantó verte hoy. ✨`);  
        document.getElementById('waLink').href = `https://wa.me/${actual.t}?text=${txt}`;  
    }  
  
    function registrar() {  
        let n = document.getElementById('regN').value, t = document.getElementById('regT').value;  
        if(n && t) {  
            let f = "S21-" + (db.length + 101);  
            db.push({ n, t, f, h: [], g: "F" });  
            alert(`Cliente Registrado: ${n} | Folio: ${f}`);  
            document.getElementById('regN').value = ""; document.getElementById('regT').value = "";  
        }  
    }  
  
    function exportarExcel() {  
        let csv = "Folio,Nombre,Telefono,Fecha_Servicio,Servicio,Notas\n";  
        db.forEach(c => {  
            if(c.h.length > 0) {  
                c.h.forEach(h => {  
                    csv += `${c.f},${c.n},${c.t},${h.f},${h.s},"${h.n}"\n`;  
                });  
            } else {  
                csv += `${c.f},${c.n},${c.t},N/A,N/A,Sin Visitas\n`;  
            }  
        });  
          
        let blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });  
        let link = document.createElement("a");  
        link.href = URL.createObjectURL(blob);  
        link.setAttribute("download", "STUDIO21_Clientes.csv");  
        link.click();  
    }  
  
    function back() {  
        document.getElementById('profile').classList.remove('active');  
        document.getElementById('home').classList.add('active');  
        document.getElementById('findIn').value = "";  
    }  
</script>  
  
</body>  
</html>  
