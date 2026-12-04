# Loja MGA - Página de Produto (Tênis)


Simula a página de produto de uma loja de tênis, com seleção de cor, tamanho e botão de adicionar à sacola.

## Tecnologias

- HTML5
- CSS3
- JavaScript

## Estrutura

```
loja-tenis/
├── index.html
├── style.css
├── script.js
└── README.md
```



- HTML: Ednaldo André
- CSS: Matheuu Henrique
- JavaScript: Pedro Guilherme











<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Tênis Pulse Runner Low</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<header>

  <div class="barra-topo">
    <a href="#">Acessibilidade</a>
    <a href="#">Encontre uma loja</a>
    <a href="#">Acompanhe seu pedido</a>
    <a href="#">Ajuda</a>
    <a href="#">Junte-se a nós</a>
    <a href="#">Entrar</a>
  </div>

  <div class="menu">
    <h1 class="logo">LOJA MGA</h1>

    <nav>
      <ul>
        <li><a href="#">Black Friday</a></li>
        <li><a href="#">Lançamentos</a></li>
        <li><a href="#">Masculino</a></li>
        <li><a href="#">Feminino</a></li>
        <li><a href="#">Infantil</a></li>
      </ul>
    </nav>

    <div class="acoes">
      <input class="busca" type="text" placeholder="Buscar">
      <a href="#">Favoritos</a>
      <a href="#">Sacola</a>
    </div>
  </div>

  <div class="aviso">
    <b>TÊNIS DE CORRIDA</b>
    <span>Encontre o seu tênis ideal.</span>
    <a href="#">Saiba mais</a>
  </div>

</header>

<main>

  <p class="breadcrumb">
    <a href="#">Página Inicial</a> /
    <a href="#">Masculino</a> /
    <a href="#">Calçados</a> /
    <a href="#">Tênis</a>
  </p>

  <div class="produto">

    <div class="miniaturas">
      <img class="ativa" src="https://imgnike-a.akamaihd.net/768x768/09788251A1.jpg" alt="Foto 1">
      <img src="https://imgnike-a.akamaihd.net/768x768/09788251A1.jpg" alt="Foto 2">
      <img src="https://imgnike-a.akamaihd.net/768x768/09788251A1.jpg" alt="Foto 3">
      <img src="https://imgnike-a.akamaihd.net/768x768/09788251A1.jpg" alt="Foto 4">
      <img src="https://imgnike-a.akamaihd.net/768x768/09788251A1.jpg" alt="Foto 5">
    </div>

    <div class="foto">
      <img src="https://imgnike-a.akamaihd.net/768x768/09788251A1.jpg" alt="Tênis Pulse Runner Low">
    </div>

    <div class="info">

      <div class="titulo">
        <h2>Tênis Pulse Runner Low Masculino</h2>
        <button class="compartilhar">Compartilhar</button>
      </div>

      <p class="categoria">Basquete</p>

      <p class="avaliacao">
        <span class="estrelas">★★★★★</span>
        <span class="nota">4.7</span>
        <a href="#">Ver avaliações (84)</a>
      </p>

      <div class="precos">
        <p class="preco">
          R$ 299,99 <span class="no-pix">no Pix</span>
          <span class="preco-antigo">R$ 599,99</span>
          <span class="desconto">50% off</span>
        </p>
        <p class="parcelas">ou 2x de R$ 150,00 sem juros</p>
      </div>

      <p class="promo-app">
        <b>Baixe o App</b> e ganhe <b>5% de desconto</b> com o cupom
        <b>PRIMEIRACOMPRA</b>, na primeira compra feita no app.
        <a href="#">Saiba mais</a>
      </p>

      <div class="cores">
        <button class="selecionado"><img src="https://imgnike-a.akamaihd.net/768x768/09788251A1.jpg" alt="Branco"></button>
        <button><img src="https://imgnike-a.akamaihd.net/768x768/097882IFA1.jpg" alt="Preto"></button>
    
      </div>

      <div class="tamanho-titulo">
        <b>Tamanho</b>
        <a href="#">Tabela de medidas</a>
      </div>

      <div class="tamanhos">
        <button>38</button>
        <button>39</button>
        <button>40</button>
        <button>41</button>
        <button>42</button>
      </div>

      <div class="botoes">
        <button class="btn-comprar">Adicionar à sacola</button>
        <button class="btn-favoritar">Favoritar</button>
        <button class="btn-ficha">Baixar ficha técnica (PDF)</button>
      </div>

    </div>

  </div>

</main>

<footer>
  Loja Tênis - projeto de estudo, sem vínculo com marcas reais.
</footer>

<script src="script.js"></script>
</body>
</html>


* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Helvetica, Arial, sans-serif;
  font-size: 14px;
  background-color: #fff;
  color: #111;
}

a {
  color: #111;
  text-decoration: none;
}

button {
  font-family: inherit;
  cursor: pointer;
}

.barra-topo a { 
  color: #ffffff;
}

.barra-topo {
  background-color: #000000;
  display: flex;
  justify-content: space-between;
  gap: 20px;
  padding: 8px 48px;
  font-size: 11px;
  font-family: Impact, Haettenschweiler, 'Arial Narrow Bold', sans-serif;
}

.menu {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 48px;
}

.logo {
  margin: 0;
  font-size: 22px;
  font-weight: 900;
}

nav ul {
  display: flex;
  gap: 32px;
  list-style: none;
  margin: 0;
  padding: 0;
  font-weight: bold;
  font-size: 16px;
}

nav a:hover {
  border-bottom: 2px solid #111;
}

.acoes {
  display: flex;
  align-items: center;
  gap: 16px;
  font-size: 13px;
}

.busca {
  background-color: #f5f5f5;
  border: none;
  border-radius: 20px;
  padding: 10px 16px;
  width: 170px;
  font-size: 14px;
}

.aviso {
  background-color: #f5f5f5;
  display: flex;
  justify-content: center;
  gap: 8px;
  padding: 14px;
  font-size: 14px;
}

.aviso a {
  text-decoration: underline;
}

main {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 24px;
}

.breadcrumb {
  margin: 36px 0 30px 0;
}

.breadcrumb a:hover {
  text-decoration: underline;
}

.produto {
  display: grid;
  grid-template-columns: 36px 1fr 380px;
  gap: 24px;
  align-items: start;
}

.miniaturas {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.miniaturas img {
  width: 50px;
  height: 50px;
  object-fit: cover;
  background-color: #f6f6f6;
  border-radius: 4px;
  border: 2px solid transparent;
  cursor: pointer;
}

.miniaturas img.ativa {
  border-color: #111;
}

.foto {
  background-color: #f6f6f6;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
  min-height: 100px;
}

.foto img {
  width: 70%;
  display: block;
  transform: scale(1.3);
}

.titulo {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 12px;
}

.titulo h2 {
  margin: 0;
  font-size: 22px;
  line-height: 1.2;
}

.compartilhar {
  background: none;
  border: none;
  font-size: 12px;
  text-decoration: underline;
}

.categoria {
  font-size: 16px;
  font-weight: bold;
  margin: 8px 0 14px 0;
}

.avaliacao {
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 0 0 24px 0;
}

.estrelas {
  font-size: 17px;
  letter-spacing: 1px;
}

.nota {
  background-color: #eee;
  padding: 2px 6px;
  font-size: 12px;
}

.avaliacao a {
  text-decoration: underline;
}

.preco {
  margin: 0 0 4px 0;
  font-size: 16px;
  font-weight: bold;
}

.no-pix {
  font-weight: normal;
}

.preco-antigo {
  color: #777;
  font-weight: normal;
  text-decoration: line-through;
  margin-left: 8px;
}

.desconto {
  color: #007d48;
  margin-left: 8px;
}

.parcelas {
  margin: 0 0 18px 0;
}

.promo-app {
  color: #007d48;
  font-size: 16px;
  line-height: 1.5;
  margin: 0 0 24px 0;
}

.promo-app a {
  color: #007d48;
  text-decoration: underline;
}

.cores {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 30px;
}


.cores button {
  width: 64px;
  height: 64px;
  padding: 0;
  background-color: #f6f6f6;
  border: 2px solid transparent;
  border-radius: 4px;
  transition: transform 0.3s, opacity 0.3s;
}

.cores button:hover {
  transform: scale(1.1);
  opacity: 0.8;
}   

.cores button img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.cores button.selecionado {
  border-color: #111;
}

.tamanho-titulo {
  display: flex;
  justify-content: space-between;
  margin-bottom: 12px;
  font-size: 16px;
}

.tamanho-titulo a {
  color: #777;
  font-size: 13px;
}

.tamanhos {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
  margin-bottom: 30px;
}

.tamanhos button {
  background-color: #fff;
  border: 1px solid #ccc;
  border-radius: 6px;
  padding: 14px 0;
  font-size: 16px;
}

.tamanhos button:hover {
  border-color: #111;
}

.tamanhos button.selecionado {
  border: 2px solid #111;
}

.botoes {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.btn-comprar {
  background-color: #111;
  color: #fff;
  border: none;
  border-radius: 30px;
  padding: 18px;
  font-size: 16px;
}

.btn-comprar:hover {
  background-color: #555;
}

.btn-favoritar,
.btn-ficha {
  background-color: #fff;
  border: 1px solid #ccc;
  border-radius: 30px;
  padding: 18px;
  font-size: 16px;
}

.btn-favoritar:hover,
.btn-ficha:hover {
  border-color: #111;
}

footer {
  text-align: center;
  padding: 24px;
  margin-top: 60px;
  background-color: #111;
  color: #999;
  font-size: 13px;
}

@media (max-width: 900px) {
  .barra-topo {
    display: none;
  }

  .menu {
    flex-wrap: wrap;
    gap: 12px;
    padding: 12px 20px;
  }

  nav ul {
    gap: 16px;
    font-size: 14px;
  }

  .produto {
    grid-template-columns: 1fr;
  }

  .miniaturas {
    flex-direction: row;
    order: 2;
  }

  .foto {
    order: 1;
  }

  .info {
    order: 3;
  }
}

document.addEventListener("DOMContentLoaded", function () {

  var overlay = document.createElement("div");
  overlay.style.position = "fixed";
  overlay.style.inset = "0";
  overlay.style.background = "#fff";
  overlay.style.zIndex = "9999";
  overlay.style.display = "flex";
  overlay.style.flexDirection = "column";
  overlay.style.justifyContent = "center";
  overlay.style.alignItems = "center";
  overlay.style.gap = "40px";
  overlay.style.transition = "opacity 0.6s ease";

  var logo = document.createElement("img");
  logo.src = "logo.png";
  logo.style.width = "260px";
  logo.style.opacity = "0";
  logo.style.transform = "translateY(20px)";
  logo.style.transition = "opacity 0.6s ease, transform 0.6s ease";

  var barraContainer = document.createElement("div");
  barraContainer.style.width = "200px";
  barraContainer.style.height = "2px";
  barraContainer.style.background = "#eee";
  barraContainer.style.overflow = "hidden";

  var barra = document.createElement("div");
  barra.style.height = "100%";
  barra.style.width = "0%";
  barra.style.background = "#111";
  barra.style.transition = "width 0.05s linear";

  var porcentagem = document.createElement("div");
  porcentagem.textContent = "0%";
  porcentagem.style.fontFamily = "Helvetica, Arial, sans-serif";
  porcentagem.style.fontSize = "11px";
  porcentagem.style.letterSpacing = "3px";
  porcentagem.style.color = "#999";

  barraContainer.appendChild(barra);
  overlay.appendChild(logo);
  overlay.appendChild(barraContainer);
  overlay.appendChild(porcentagem);
  document.body.appendChild(overlay);

  setTimeout(function () {
    logo.style.opacity = "1";
    logo.style.transform = "translateY(0)";
  }, 100);

  var progresso = 0;

  var intervalo = setInterval(function () {
    progresso += Math.random() * 4 + 1;
    if (progresso > 100) progresso = 100;

    barra.style.width = progresso + "%";
    porcentagem.textContent = Math.floor(progresso) + "%";

    if (progresso >= 100) {
      clearInterval(intervalo);

      setTimeout(function () {
        var cortina = document.createElement("div");
        cortina.style.position = "fixed";
        cortina.style.inset = "0";
        cortina.style.background = "#111";
        cortina.style.zIndex = "10000";
        cortina.style.transform = "scaleY(0)";
        cortina.style.transformOrigin = "bottom";
        cortina.style.transition = "transform 0.4s ease";
        document.body.appendChild(cortina);

        setTimeout(function () {
          cortina.style.transform = "scaleY(1)";
        }, 20);

        setTimeout(function () {
          cortina.style.transformOrigin = "top";
          cortina.style.transform = "scaleY(0)";
          overlay.remove();
        }, 450);

        setTimeout(function () {
          cortina.remove();
        }, 900);

      }, 300);
    }
  }, 40);

  var botoesCor = document.querySelectorAll(".cores button");
  botoesCor.forEach(function (btn) {
    btn.addEventListener("click", function () {
      botoesCor.forEach(function (b) { b.classList.remove("selecionado"); });
      btn.classList.add("selecionado");

      var imgCor = btn.querySelector("img");
      var fotoGrande = document.querySelector(".foto img");
      fotoGrande.src = imgCor.src;
      fotoGrande.alt = imgCor.alt;
    });
  });

  var botoesTamanho = document.querySelectorAll(".tamanhos button");
  botoesTamanho.forEach(function (btn) {
    btn.addEventListener("click", function () {
      botoesTamanho.forEach(function (b) { b.classList.remove("selecionado"); });
      btn.classList.add("selecionado");
    });
  });

  var btnComprar = document.querySelector(".btn-comprar");
  btnComprar.addEventListener("click", function () {
    btnComprar.textContent = "Adicionado ✓";
    btnComprar.style.background = "#007d48";
    setTimeout(function () {
      btnComprar.textContent = "Adicionar à sacola";
      btnComprar.style.background = "";
    }, 2000);
  });

});
