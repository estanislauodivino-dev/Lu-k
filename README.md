index.html
<!DOCTYPE html>
<html lang="pt">
<head>
  <meta charset="UTF-8">
  <title>Lu K Store</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
  <div class="topo">
    <h1>Lu K Store</h1>

    <!-- Menu hambúrguer -->
    <div class="menu-icon" id="menu-btn" onclick="toggleMenu()">
      <span></span>
      <span></span>
      <span></span>
    </div>
  </div>

  <nav id="menu">
    <a href="#inicio">Início</a>
    <a href="#produtos">Produtos</a>
    <a href="#sobre">Sobre</a>
    <a href="#contacto">Contacto</a>
  </nav>
</header>

<section id="inicio">
  <h2>Bem-vindo à Lu K Store</h2>
  <p>Seu e-Commerce educativo, feito do zero!</p>
</section>

<section id="produtos">
  <h2>Produtos</h2>
  <div class="produtos-container">
    <!-- Produto 1 -->
    <div class="produto">
      <img src="https://via.placeholder.com/150" alt="Produto 1">
      <h3>Produto 1</h3>
      <p>Preço: $10</p>
      <button onclick="adicionarCarrinho('Produto 1', 10)">Adicionar ao carrinho</button>
    </div>
    <!-- Produto 2 -->
    <div class="produto">
      <img src="https://via.placeholder.com/150" alt="Produto 2">
      <h3>Produto 2</h3>
      <p>Preço: $15</p>
      <button onclick="adicionarCarrinho('Produto 2', 15)">Adicionar ao carrinho</button>
    </div>
    <!-- Você pode adicionar mais produtos seguindo este modelo -->
  </div>
</section>

<section id="sobre">
  <h2>Sobre</h2>
  <p>Lu K Store é um projeto educativo para aprender a criar e-Commerce do zero.</p>
</section>

<section id="contacto">
  <h2>Contacto</h2>

  <form action="https://formspree.io/f/seu_codigo_aqui" method="POST">
    <input type="text" name="nome" placeholder="Seu nome" required><br>
    <input type="email" name="email" placeholder="Seu email" required><br>
    <textarea name="mensagem" placeholder="Mensagem" required></textarea><br>
    <button type="submit">Enviar</button>
  </form>
</section>

<footer>
  <p>© 2026 – Lu K Store todos direitos reservados</p>
</footer>

<script src="script.js"></script>
</body>
</html>
