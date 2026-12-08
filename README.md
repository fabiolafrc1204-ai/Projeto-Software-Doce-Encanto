# Projeto-Software-Doce-Encanto
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Doce Encanto</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<header>
<h1>Doce Encanto Bolos e Salgados</h1>
</header>

<nav>
<a href="clientes.html">Clientes</a>
<a href="produtos.html">Produtos</a>
<a href="pedidos.html">Pedidos</a>
</nav>

<main>
<h2>Dashboard</h2>

<p>Sistema de Gestão de Encomendas.</p>

<div class="card">
Clientes cadastrados: 50
</div>

<div class="card">
Produtos cadastrados: 35
</div>

<div class="card">
Pedidos ativos: 12
</div>

</main>

</body>
</html>
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Clientes</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<h1>Cadastro de Clientes</h1>

<form>
<input type="text" placeholder="Nome do Cliente">
<br><br>
<input type="text" placeholder="Telefone">
<br><br>
<button>Salvar</button>
</form>

</body>
</html>
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Produtos</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<h1>Cadastro de Produtos</h1>

<form>
<input type="text" placeholder="Nome do Produto">
<br><br>
<input type="number" placeholder="Preço">
<br><br>
<button>Salvar</button>
</form>

</body>
</html>
body{
font-family: Arial, sans-serif;
margin:20px;
}

header{
background:#ff69b4;
color:white;
padding:15px;
}

nav a{
margin-right:15px;
text-decoration:none;
font-weight:bold;
}

.card{
padding:15px;
background:#f2f2f2;
margin:10px 0;
}
console.log("Sistema Doce Encanto iniciado.");
