#Sistema web para gerenciamento de eventos e clientes
```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sistema de Eventos</title>

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#f4f6f9;
}

header{
    background:#1e3a8a;
    color:white;
    padding:20px;
    text-align:center;
}

.container{
    width:90%;
    max-width:1200px;
    margin:30px auto;
}

.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
    margin-bottom:30px;
}

.card{
    background:white;
    padding:25px;
    border-radius:12px;
    box-shadow:0 4px 10px rgba(0,0,0,0.1);
}

.card h2{
    color:#1e3a8a;
    margin-bottom:10px;
}

.card p{
    color:#555;
}

.formulario{
    background:white;
    padding:25px;
    border-radius:12px;
    box-shadow:0 4px 10px rgba(0,0,0,0.1);
    margin-bottom:30px;
}

.formulario h2{
    margin-bottom:20px;
    color:#1e3a8a;
}

input{
    width:100%;
    padding:12px;
    margin-bottom:15px;
    border:1px solid #ccc;
    border-radius:8px;
}

button{
    background:#1e3a8a;
    color:white;
    border:none;
    padding:12px 20px;
    border-radius:8px;
    cursor:pointer;
    transition:0.3s;
}

button:hover{
    background:#2563eb;
}

table{
    width:100%;
    background:white;
    border-collapse:collapse;
    border-radius:12px;
    overflow:hidden;
    box-shadow:0 4px 10px rgba(0,0,0,0.1);
}

table th{
    background:#1e3a8a;
    color:white;
    padding:15px;
}

table td{
    padding:15px;
    border-bottom:1px solid #ddd;
}

footer{
    margin-top:40px;
    background:#1e3a8a;
    color:white;
    text-align:center;
    padding:15px;
}

</style>

</head>

<body>

<header>
    <h1>Sistema Web de Gerenciamento de Eventos</h1>
    <p>Projeto Integrador - ADS</p>
</header>

<div class="container">

    <div class="cards">

        <div class="card">
            <h2>Clientes</h2>
            <p>Gerencie clientes cadastrados no sistema.</p>
        </div>

        <div class="card">
            <h2>Eventos</h2>
            <p>Controle eventos e agendamentos.</p>
        </div>

        <div class="card">
            <h2>Financeiro</h2>
            <p>Visualize pagamentos e receitas.</p>
        </div>

    </div>

    <div class="formulario">

        <h2>Cadastro de Cliente</h2>

        <input type="text" id="nome" placeholder="Nome do cliente">

        <input type="email" id="email" placeholder="Email">

        <input type="text" id="evento" placeholder="Evento">

        <button onclick="cadastrarCliente()">
            Cadastrar
        </button>

    </div>

    <table>

        <thead>
            <tr>
                <th>Nome</th>
                <th>Email</th>
                <th>Evento</th>
            </tr>
        </thead>

        <tbody id="tabelaClientes">

        </tbody>

    </table>

</div>

<footer>
    Projeto Integrador - Sistema de Eventos © 2026
</footer>

<script>

function cadastrarCliente(){

    let nome = document.getElementById('nome').value;
    let email = document.getElementById('email').value;
    let evento = document.getElementById('evento').value;

    if(nome === '' || email === '' || evento === ''){
        alert('Preencha todos os campos!');
        return;
    }

    let tabela = document.getElementById('tabelaClientes');

    let linha = `
        <tr>
            <td>${nome}</td>
            <td>${email}</td>
            <td>${evento}</td>
        </tr>
    `;

    tabela.innerHTML += linha;

    document.getElementById('nome').value = '';
    document.getElementById('email').value = '';
    document.getElementById('evento').value = '';

    alert('Cliente cadastrado com sucesso!');

}

</script>

</body>
</html>
```

