<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    #header {
      background-color: #922608;
      border-radius: 10px;
      padding: 5px;
    }

    .nav {
      text-align:center;
    }

    .nav ul li{
      display:inline;
      padding:0 10px
    }

    h1 {
      text-align: center;
      color: black;
      margin: 8px;
    }

    #seccion {
      display: flex;
      flex-direction: row;
      flex-wrap:wrap
    }

    .barra {
      padding: 10px;
      margin:5px;
      background: rgb(1, 4, 105);
      flex:3;
      border-radius:10px;
      display:flex;
      flex-flow:column;
      align-items:center;
    }

    .contenido {
      padding: 10px;
      border-radius:10px;
      background: rgb(44, 98, 215);
      margin:5px;
      flex:1 150px;
    }

    .subcontenido2 {
      display:flex;
      flex-direction:row;
      flex-wrap:wrap;
      justify-content:center;
    }

    #resultado {
      display:flex;
      flex-direction:column;
      flex-wrap:wrap;
      align-items: center;
    }
   
    #footer {
      background-color: white;
      height: 100%;
      text-align: center;
      padding-top: 10px;
      border-radius: 10px;
      display:flex;
      flex-flow:row;
    }

    .pie {
      font-size: 25px;
      font-weight: bold;
    }

    #imagen-interactiva {
      position: relative;
      width: 350px;
      height: 600px;
      background-image: url('/moto.png'); /* <-- PON AQUÍ TU IMAGEN */
      background-size: cover;
      border: 2px solid #937474;
      border-radius: 10px;
    }

    /* Hotspots de la moto */
    #hotspot1, #hotspot2, #hotspot3, #hotspot4, #hotspot5, #hotspot6, #hotspot7 {
      position: absolute;
      width: 40px;
      height: 40px;
      background-color: rgba(0, 21, 255, 0.5);
      border-radius: 50%;
      cursor: pointer;
    }

    #hotspot1 { top: 60px;  left: 150px; }   /* Manillar */
    #hotspot2 { top: 200px; left: 30px; }    /* Motor */
    #hotspot3 { top: 350px; left: 50px; }    /* Escape */
    #hotspot4 { top: 120px; left: 250px; }   /* Retrovisor */
    #hotspot5 { top: 260px; left: 250px; }   /* Tanque */
    #hotspot6 { top: 430px; left: 250px; }   /* Frenos */
    #hotspot7 { top: 520px; left: 150px; }   /* Llanta trasera */

    .text-hotspot {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      color: white;
      font-weight: bold;
    }

    #instrucciones, #prueba {
      flex:1;
      cursor: pointer;
    }

    .texto-rojo{
      font-size:40px;
      font-weight: bold;
      color:rgb(29, 108, 6);
    }
  </style>
</head>

<body>

  <div id="header">
    <div class="nav">
      <h3>Bienvenido a "Conociendo la motocicleta"</h3>
    </div>
  </div>

  <div id="seccion">

    <div class="barra">
      <div id="imagen-interactiva">
        <div id="hotspot1"><span class="text-hotspot">1</span></div>
        <div id="hotspot2"><span class="text-hotspot">2</span></div>
        <div id="hotspot3"><span class="text-hotspot">3</span></div>
        <div id="hotspot4"><span class="text-hotspot">4</span></div>
        <div id="hotspot5"><span class="text-hotspot">5</span></div>
        <div id="hotspot6"><span class="text-hotspot">6</span></div>
        <div id="hotspot7"><span class="text-hotspot">7</span></div>
      </div>
    </div>

    <div class="contenido">
      <div class="subcontenido1">
        <h2 id="titulo-info">Instrucciones</h2>
        <p id="texto-info">Haz click en los puntos para conocer las partes de la motocicleta.</p>
      </div>

      <div class="subcontenido2">
        <div class="proyecto">
          <img id="imagen-info" src="/hotspot-cursor.png" style="width:100%; height:100%; border-radius:10px;">
        </div>
      </div>

      <div id="resultado" class="invisible">
        <h2>Tu resultado:</h2>
        <span id="calif" class="texto-rojo">0/0</span>
        <img id="imagen-resultado" width="200px" src="/sii.gif" />
      </div>
    </div>
  </div>

  <div id="footer">
    <div id="instrucciones"><img width="100px" src="/instrucciones.png"></div>
    <div id="prueba"><img width="100px" src="/test.png"></div>
  </div>


<script>
let puntaje = 0;

/* DESCRIPCIONES DE MOTOCICLETAS */

document.getElementById('hotspot1').onclick = function() {
  document.getElementById('titulo-info').textContent = 'Manillar';
  document.getElementById('texto-info').textContent = 'Es la parte que permite controlar la dirección de la motocicleta.';
  document.getElementById('imagen-info').src = '/manillar.jpg';
};

document.getElementById('hotspot2').onclick = function() {
  document.getElementById('titulo-info').textContent = 'Motor';
  document.getElementById('texto-info').textContent = 'El corazón de la moto. Produce la potencia necesaria para moverla.';
  document.getElementById('imagen-info').src = '/motor.jpg';
};

document.getElementById('hotspot3').onclick = function() {
  document.getElementById('titulo-info').textContent = 'Escape';
  document.getElementById('texto-info').textContent = 'El sistema por donde salen los gases del motor.';
  document.getElementById('imagen-info').src = '/escape.jpg';
};

document.getElementById('hotspot4').onclick = function() {
  document.getElementById('titulo-info').textContent = 'Retrovisor';
  document.getElementById('texto-info').textContent = 'Permite ver los vehículos y objetos detrás del conductor.';
  document.getElementById('imagen-info').src = '/retrovisor.jpg';
};

document.getElementById('hotspot5').onclick = function() {
  document.getElementById('titulo-info').textContent = 'Tanque de gasolina';
  document.getElementById('texto-info').textContent = 'Contiene el combustible necesario para el motor.';
  document.getElementById('imagen-info').src = '/tanque.jpg';
};

document.getElementById('hotspot6').onclick = function() {
  document.getElementById('titulo-info').textContent = 'Frenos';
  document.getElementById('texto-info').textContent = 'Sistema esencial para detener la motocicleta con seguridad.';
  document.getElementById('imagen-info').src = '/frenos.jpg';
};

document.getElementById('hotspot7').onclick = function() {
  document.getElementById('titulo-info').textContent = 'Llanta trasera';
  document.getElementById('texto-info').textContent = 'Proporciona tracción y estabilidad.';
  document.getElementById('imagen-info').src = '/llanta.jpg';
};


/* INICIO DEL TEST */

document.getElementById('prueba').onclick = function(){

  alert("Bienvenido al test de partes de la motocicleta 🏍️");

  let p1 = prompt("¿Cómo se llama la parte que controla la dirección?").toLowerCase();
  if(p1.includes("manillar")) puntaje++;
 
  let p2 = prompt("¿Cuál es la parte que produce la potencia de la moto?").toLowerCase();
  if(p2.includes("motor")) puntaje++;

  let p3 = prompt("¿Cómo se llama el tubo por donde salen los gases del motor?").toLowerCase();
  if(p3.includes("escape")) puntaje++;

  alert("Has obtenido: " + puntaje + "/3");
  document.getElementById("calif").textContent = puntaje + "/3";
  document.getElementById("resultado").className = "visible";
};
</script>

</body>
</html>