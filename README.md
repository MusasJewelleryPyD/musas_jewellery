<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Musas Jewellery</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&family=Playfair+Display:wght@700&family=Great+Vibes&display=swap" rel="stylesheet">
<style>
body {
    margin:0;
    font-family:'Poppins', sans-serif;
    background:linear-gradient(135deg,#fce4ec,#f8bbd0);
    color:#444;
    overflow-x:hidden;
    position:relative;
}
#inicio {
    position:fixed;
    top:0;
    left:0;
    width:100%;
    height:100%;
    background:linear-gradient(135deg,#f4c2c2,#e6b8b8);
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    text-align:center;
    z-index:1000;
    color:white;
    animation:fadeIn 1.5s ease;
}
#inicio img {
    width:130px;
    height:130px;
    border-radius:50%;
    box-shadow:0 0 30px rgba(255,192,203,0.8),0 0 20px rgba(255,105,180,0.6);
    margin-bottom:20px;
    animation:rotarBrillo 8s linear infinite;
    position:relative;
}
#inicio img::after {
    content:'';
    position:absolute;
    top:-15px;
    left:-15px;
    width:160px;
    height:160px;
    border-radius:50%;
    box-shadow:0 0 20px #ffb6c1, 0 0 30px #ff69b4, 0 0 40px #ffc0cb;
    animation:brilloLogo 2s infinite alternate;
}
#inicio h1 {
    font-family:'Great Vibes', cursive;
    font-weight:700;
    font-size:36px;
    margin:0;
}
#inicio p {
    font-family:'Playfair Display', serif;
    font-size:18px;
    max-width:80%;
    margin:10px 0;
}
#inicio button {
    margin-top:30px;
    background:#d69ca3;
    border:none;
    color:white;
    padding:14px 30px;
    border-radius:16px;
    font-size:18px;
    cursor:pointer;
    box-shadow:0 5px 15px rgba(0,0,0,0.2);
    transition:0.3s;
    font-family:'Poppins', sans-serif;
}
#inicio button:hover {
    background:#b97a85;
    transform:scale(1.05);
}
header {
    display:none;
    text-align:center;
    padding:15px 10px;
    background:linear-gradient(135deg,#f4c2c2,#e6b8b8);
    color:#fff;
    font-size:26px;
    font-weight:600;
    font-family:'Playfair Display', serif;
    position:relative;
    overflow:hidden;
    border-bottom:4px solid #f8e1d4;
    display:flex;
    align-items:center;
    justify-content:center;
    gap:10px;
}
header img {
    width:50px;
    height:50px;
    border-radius:50%;
    animation:rotarBrillo 8s linear infinite;
    box-shadow:0 0 15px #ffb6c1,0 0 20px #ff69b4,0 0 25px #ffc0cb;
}
header img::after {
    content:'';
    position:absolute;
    top:-8px;
    left:-8px;
    width:66px;
    height:66px;
    border-radius:50%;
    box-shadow:0 0 10px #ffb6c1,0 0 15px #ff69b4,0 0 20px #ffc0cb;
    animation:brilloLogo 2s infinite alternate;
}
@keyframes rotarBrillo {0%{transform:rotate(0deg);}100%{transform:rotate(360deg);}}
@keyframes brilloLogo {0%{opacity:0.3;}50%{opacity:0.8;}100%{opacity:1;}}
.serpentina {
    position:absolute;
    width:6px;
    height:25px;
    border-radius:4px;
    opacity:0.8;
    top:-50px;
    animation:caerSerpentina linear infinite;
    background: linear-gradient(to bottom,#ff69b4,#ffc0cb);
}
@keyframes caerSerpentina {
    0% { transform:translateY(-50px) rotate(0deg); opacity:0; }
    50% { opacity:1; }
    100% { transform:translateY(100vh) rotate(360deg); opacity:0; }
}
.catalogo {
    display:none;
    grid-template-columns:repeat(auto-fit,minmax(150px,1fr));
    gap:15px;
    padding:15px;
    position:relative;
}
.producto {
    background:white;
    border-radius:16px;
    padding:10px;
    text-align:center;
    box-shadow:0px 6px 14px rgba(0,0,0,0.1);
    display:block;
    opacity:0;
    transform:translateY(50px);
    transition:all 0.6s ease, transform 0.5s ease;
    position:relative;
    overflow:hidden;
}
.producto img {
    width:100%;
    height:140px;
    object-fit:cover;
    border-radius:10px;
    transition: transform 0.5s ease, filter 0.5s ease;
}
.producto:hover, .producto:active {
    transform: scale(1.08) rotateY(10deg) rotateX(3deg);
    box-shadow: 0 0 30px 10px rgba(255,215,0,0.5), 0 12px 20px rgba(0,0,0,0.25);
}
.producto:hover img, .producto:active img {
    transform: scale(1.1) rotate(-2deg);
    filter: drop-shadow(0 0 20px gold);
    transition: transform 0.3s ease, filter 0.3s ease;
}
.producto h3 { margin:8px 0; font-weight:500; font-size:16px; font-family:'Playfair Display', serif;}
.precio { font-size:14px; font-weight:600; color:#d69ca3; margin:5px 0; }
.boton { background:#e6b8b8; color:white; padding:10px 15px; border:none; border-radius:10px; cursor:pointer; font-size:14px; margin:5px; transition:0.3s; font-family:'Poppins', sans-serif; }
.boton:hover { background:#d69ca3; transform:scale(1.05); }
.destello {
    position:absolute;
    width:6px;
    height:6px;
    background:radial-gradient(circle,#fff 0%,rgba(255,105,180,0) 70%);
    border-radius:50%;
    opacity:0;
    pointer-events:none;
    animation:brillo 1.5s infinite;
}
@keyframes brillo {0%,100%{opacity:0;}50%{opacity:1; transform:scale(1.8);} }
#carrito {
    position:fixed;
    bottom:20px;
    right:20px;
    background:linear-gradient(135deg,#ffd700,#f8bbd0);
    color:#fff;
    padding:12px 22px;
    border-radius:50px;
    cursor:pointer;
    font-size:16px;
    box-shadow:0px 0 30px rgba(255,215,0,0.8),0 5px 15px rgba(0,0,0,0.3);
    z-index:100;
}
#carrito:hover { transform:scale(1.1); box-shadow:0px 0 40px rgba(255,215,0,0.9),0 5px 20px rgba(0,0,0,0.35); }
.modal { display:none; position:fixed; z-index:200; left:0; top:0; width:100%; height:100%; background: rgba(0,0,0,0.7); justify-content:center; align-items:center; }
.modal-content { background:white; padding:20px; border-radius:16px; width:90%; max-width:400px; text-align:center; }
.close { float:right; font-size:22px; cursor:pointer; color:#d69ca3; }
ul { list-style:none; padding:0; } li { margin:5px 0; }
.eliminar { color:red; cursor:pointer; margin-left:10px; }
.redes {
    position:fixed;
    top:50%;
    left:10px;
    transform:translateY(-50%);
    z-index:100;
    display:flex;
    flex-direction:column;
}
.redes a { margin:8px 0; width:50px; height:50px; background:linear-gradient(135deg,#ffd700,#f8bbd0); border-radius:50%; display:flex; align-items:center; justify-content:center; color:white; font-size:24px; transition:0.4s; }
.redes a:hover { transform:scale(1.2); box-shadow:0 0 20px rgba(255,215,0,0.9); }
.redes img { width:24px; height:24px; }
#buscador { width:90%; max-width:400px; padding:8px 12px; margin:10px auto; display:block; border-radius:12px; border:1px solid #d69ca3; }
.highlight { border:2px solid gold; box-shadow:0 0 20px rgba(255,215,0,0.8);} 

/* Brillo dinámico dorado que sigue dedo/cursor */
.producto .brilloSeguidor {
    position:absolute;
    width:120px;
    height:120px;
    background: radial-gradient(circle, rgba(255,215,0,0.6) 0%, rgba(255,215,0,0) 70%);
    pointer-events:none;
    border-radius:50%;
    transform: translate(-50%, -50%) scale(0);
    transition: transform 0.2s ease, opacity 0.2s ease;
    opacity:0;
    z-index:10;
}
</style>
</head>
<body>

<!-- Pantalla inicio -->
<div id="inicio">
<img src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhtw1SA66HhSiLDARxSyup8-zHa5nNG5Op6kWFLJU9ZLOvwAEZVBUNUkV5YsgEGfYAQ99habo9_xLrh10g-cdEz5V6C7p6dsgjDVgNcHWsHV31Dbdn7yzpDSnqqn3ZDv765m8-DWeTvDmLtkOnc-T8OMFIx93XsboAwmxzwXqOqmlvqMFsvy1viz6ga4-0B/s320/WhatsApp%20Image%202025-09-25%20at%209.53.10%20PM.jpeg" alt="Logo Musas Jewellery">
<h1>Brilla como una musa</h1>
<p>Descubre la elegancia que define tu esencia. Joyas diseñadas para reflejar tu lujo interior 💎</p>
<button onclick="entrarTienda()">Entrar a la tienda</button>
</div>

<!-- Header -->
<header>
<img src="https://i.ibb.co/N2rncwfj/Imagen-1.png" alt="Logo Musas">
💎 Musas Jewellery 💎
</header>

<input type="text" id="buscador" placeholder="Buscar joya..." oninput="filtrarYResaltar()">

<!-- Catálogo -->
<section class="catalogo">
  <div class="producto" data-keywords="collar elegante">
    <img src="https://i.ibb.co/2sZy0mS/collar.jpg">
    <h3>Collar Elegancia</h3>
    <div class="precio">$120</div>
    <button class="boton" onclick="agregarCarrito('Collar Elegancia',120)">Añadir</button>
  </div>
  <div class="producto" data-keywords="pulsera glamour">
    <img src="https://i.ibb.co/W3qS0Vp/pulsera.jpg">
    <h3>Pulsera Glamour</h3>
    <div class="precio">$80</div>
    <button class="boton" onclick="agregarCarrito('Pulsera Glamour',80)">Añadir</button>
  </div>
  <div class="producto" data-keywords="collar clasico hombre">
    <img src="https://i.ibb.co/HxHkMq5/collar-hombre.jpg">
    <h3>Collar Clásico</h3>
    <div class="precio">$100</div>
    <button class="boton" onclick="agregarCarrito('Collar Clásico',100)">Añadir</button>
  </div>
  <div class="producto" data-keywords="pulsera hombre firmeza">
    <img src="https://i.ibb.co/5YWkzDK/pulsera-hombre.jpg">
    <h3>Pulsera Firmeza</h3>
    <div class="precio">$70</div>
    <button class="boton" onclick="agregarCarrito('Pulsera Firmeza',70)">Añadir</button>
  </div>
  <div class="producto" data-keywords="collar inicial a">
    <img src="https://i.ibb.co/nspg0ZnQ/Whats-App-Image-2025-10-29-at-11-48-34-PM.jpg">
    <h3>Collar Inicial A</h3>
    <div class="precio">$90</div>
    <button class="boton" onclick="agregarCarrito('Collar Inicial A',90)">Añadir</button>
  </div>
</section>

<!-- Carrito -->
<div id="carrito" onclick="abrirCarrito()">🛒 Pedido (0)</div>
<div id="modalCarrito" class="modal">
<div class="modal-content">
<span class="close" onclick="cerrarCarrito()">×</span>
<h2>🛍 Tu Pedido</h2>
<ul id="listaCarrito"></ul>
<p><b>Total:</b> $<span id="totalCarrito">0</span></p>
<button class="boton" onclick="pagarWhatsApp()">Enviar por WhatsApp</button>
<button class="boton" onclick="pagarTransferencia()">Pagar por Transferencia</button>
<div id="transferencia" style="display:none;margin-top:10px;">
<p><b>Banco:</b> Banco Premium</p>
<p><b>Cuenta:</b> 757009351</p>
<p><b>Nombre:</b> Pamela Salgado</p>
<p>Envíanos tu comprobante por WhatsApp 📲</p>
</div>
</div>
</div>

<!-- Redes sociales -->
<div class="redes">
<a href="https://wa.me/50433280937" target="_blank"><img src="https://cdn-icons-png.flaticon.com/512/124/124034.png" alt="WhatsApp"></a>
<a href="https://www.instagram.com/musas_jewellery?igsh=MjI4Y2NjdzgwMTVp" target="_blank"><img src="https://cdn-icons-png.flaticon.com/512/2111/2111463.png" alt="Instagram"></a>
<a href="https://www.facebook.com/musas_jewellery" target="_blank"><img src="https://cdn-icons-png.flaticon.com/512/733/733547.png" alt="Facebook"></a>
<a href="https://www.tiktok.com/@musas_jewellery?_t=ZM-90yRsR3SRSK&_r=1" target="_blank"><img src="https://cdn-icons-png.flaticon.com/512/3046/3046122.png" alt="TikTok"></a>
</div>

<script>
function entrarTienda(){
    document.getElementById('inicio').style.opacity='0';
    setTimeout(()=>{
        document.getElementById('inicio').style.display='none';
        document.querySelector('header').style.display='flex';
        document.querySelector('.catalogo').style.display='grid';
        document.getElementById('carrito').style.display='block';
        mostrarProductos();
        crearSerpentinas();
        crearDestellos();
        activarBrilloSeguidor();
    },1000);
}

function mostrarProductos(){
    const productos=document.querySelectorAll('.producto');
    productos.forEach((p,i)=>{
        setTimeout(()=>{
            p.style.opacity='1';
            p.style.transform='translateY(0)';
        },i*150);
    });
}

let carrito=[];
function agregarCarrito(nombre,precio){
    carrito.push({nombre,precio});
    actualizarCarrito();
}
function eliminarDelCarrito(index){
    carrito.splice(index,1);
    actualizarCarrito();
    abrirCarrito();
}
function actualizarCarrito(){
    document.getElementById("carrito").innerText=`🛒 Pedido (${carrito.length})`;
}
function abrirCarrito(){
    const lista=document.getElementById("listaCarrito");
    lista.innerHTML="";
    let total=0;
    carrito.forEach((item,index)=>{
        let li=document.createElement("li");
        li.innerHTML=`${item.nombre} - $${item.precio} <span class="eliminar" onclick="eliminarDelCarrito(${index})">✖</span>`;
        lista.appendChild(li);
        total+=item.precio;
    });
    document.getElementById("totalCarrito").innerText=total;
    document.getElementById("modalCarrito").style.display="flex";
}
function cerrarCarrito(){ document.getElementById("modalCarrito").style.display="none"; }
function pagarWhatsApp(){
    let total=0;
    let mensaje="Hola, quiero hacer este pedido en Musas Jewellery:%0A";
    carrito.forEach(item=>{
        mensaje+=`- ${item.nombre} $${item.precio}%0A`;
        total+=item.precio;
    });
    mensaje+=`Total: $${total}`;
    window.open(`https://wa.me/50433280937?text=${mensaje}`,"_blank");
}
function pagarTransferencia(){ document.getElementById("transferencia").style.display="block"; }

function crearSerpentinas(){
    const header=document.querySelector('header');
    for(let i=0;i<20;i++){
        const s=document.createElement('div');
        s.className='serpentina';
        s.style.left=Math.random()*window.innerWidth+'px';
        s.style.animationDuration=(2+Math.random()*3)+'s';
        header.appendChild(s);
    }
}
function crearDestellos(){
    const productos=document.querySelectorAll('.producto');
    productos.forEach(p=>{
        for(let i=0;i<5;i++){
            const d=document.createElement('div');
            d.className='destello';
            d.style.top=Math.random()*120+'px';
            d.style.left=Math.random()*120+'px';
            d.style.animationDelay=Math.random()*2+'s';
            p.appendChild(d);
        }
    });
}

function filtrarYResaltar(){
    const busqueda=document.getElementById('buscador').value.toLowerCase();
    document.querySelectorAll('.producto').forEach(p=>{
        const keywords=p.dataset.keywords.toLowerCase();
        if(keywords.includes(busqueda)){
            p.style.display='block';
            p.classList.add('highlight');
        } else {
            p.style.display='none';
            p.classList.remove('highlight');
        }
    });
}

// Brillo seguidor
function activarBrilloSeguidor(){
    document.querySelectorAll('.producto').forEach(producto=>{
        const brillo=document.createElement('div');
        brillo.className='brilloSeguidor';
        producto.appendChild(brillo);

        producto.addEventListener('mousemove', e=>{
            const rect=producto.getBoundingClientRect();
            const x=e.clientX-rect.left;
            const y=e.clientY-rect.top;
            brillo.style.left=`${x}px`;
            brillo.style.top=`${y}px`;
            brillo.style.transform='translate(-50%,-50%) scale(1)';
            brillo.style.opacity='1';
        });
        producto.addEventListener('mouseleave', ()=>{
            brillo.style.transform='translate(-50%,-50%) scale(0)';
            brillo.style.opacity='0';
        });

        producto.addEventListener('touchmove', e=>{
            const touch=e.touches[0];
            const rect=producto.getBoundingClientRect();
            const x=touch.clientX-rect.left;
            const y=touch.clientY-rect.top;
            brillo.style.left=`${x}px`;
            brillo.style.top=`${y}px`;
            brillo.style.transform='translate(-50%,-50%) scale(1)';
            brillo.style.opacity='1';
        });
        producto.addEventListener('touchend', ()=>{
            brillo.style.transform='translate(-50%,-50%) scale(0)';
            brillo.style.opacity='0';
        });
    });
}
</script>

</body>
</html>
