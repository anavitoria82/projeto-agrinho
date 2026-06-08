# projeto-agrinho<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portal Matemática II</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Portal de Matemática II</h1>
        <p>Explore conceitos e calcule fórmulas em tempo real</p>
    </header>

    <main class="container">
        <section class="card">
            <h2>1. Geometria Espacial (Cilindro)</h2>
            <p>O volume de um cilindro é dado por: $V = \pi \cdot r^2 \cdot h$</p>
            <div class="form-group">
                <label for="raio">Raio da base (r):</label>
                <input type="number" id="raio" placeholder="Ex: 3">
            </div>
            <div class="form-group">
                <label for="altura">Altura (h):</label>
                <input type="number" id="altura" placeholder="Ex: 5">
            </div>
            <button onclick="calcularCilindro()">Calcular Volume</button>
            <div class="resultado" id="res-cilindro"></div>
        </section>

        <section class="card">
            <h2>2. Teorema de Pitágoras</h2>
            <p>Em um triângulo retângulo: $a^2 + b^2 = c^2$</p>
            <div class="form-group">
                <label for="catetoA">Cateto A:</label>
                <input type="number" id="catetoA" placeholder="Ex: 3">
            </div>
            <div class="form-group">
                <label for="catetoB">Cateto B:</label>
                <input type="number" id="catetoB" placeholder="Ex: 4">
            </div>
            <button onclick="calcularPitagoras()">Calcular Hipotenusa</button>
            <div class="resultado" id="res-pitagoras"></div>
        </section>

        <section class="card">
            <h2>3. Função Afim (1º Grau)</h2>
            <p>Descubra a raiz da função: $f(x) = ax + b$</p>
            <div class="form-group">
                <label for="coefA">Coeficiente a:</label>
                <input type="number" id="coefA" placeholder="Ex: 2">
            </div>
            <div class="form-group">
                <label for="coefB">Coeficiente b:</label>
                <input type="number" id="coefB" placeholder="Ex: -4">
            </div>
            <button onclick="calcularRaiz()">Calcular Raiz (x)</button>
            <div class="resultado" id="res-raiz"></div>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 - Desenvolvido para estudos de Matemática II</p>
    </footer>

    <script src="script.js"></script>
    <script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
</body>
</html>

// 1. Cálculo do Volume do Cilindro
function calcularCilindro() {
    const raio = parseFloat(document.getElementById('raio').value);
    const altura = parseFloat(document.getElementById('altura').value);
    const divResultado = document.getElementById('res-cilindro');

    if (isNaN(raio) || isNaN(altura) || raio <= 0 || altura <= 0) {
        divResultado.innerHTML = "⚠️ Por favor, insira valores válidos e maiores que zero.";
        return;
    }

    const volume = Math.PI * Math.pow(raio, 2) * altura;
    divResultado.innerHTML = `Resultado: V = ${volume.toFixed(2)} unidades³`;
}

// 2. Cálculo do Teorema de Pitágoras (Hipotenusa)
function calcularPitagoras() {
    const a = parseFloat(document.getElementById('catetoA').value);
    const b = parseFloat(document.getElementById('catetoB').value);
    const divResultado = document.getElementById('res-pitagoras');

    if (isNaN(a) || isNaN(b) || a <= 0 || b <= 0) {
        divResultado.innerHTML = "⚠️ Por favor, insira valores válidos para os catetos.";
        return;
    }

    const hipotenusa = Math.sqrt(Math.pow(a, 2) + Math.pow(b, 2));
    divResultado.innerHTML = `Resultado: Hipotenusa (c) = ${hipotenusa.toFixed(2)}`;
}

// 3. Cálculo da Raiz da Função de 1º Grau
function calcularRaiz() {
    const a = parseFloat(document.getElementById('coefA').value);
    const b = parseFloat(document.getElementById('coefB').value);
    const divResultado = document.getElementById('res-raiz');

    if (isNaN(a) || isNaN(b)) {
        divResultado.innerHTML = "⚠️ Por favor, preencha ambos os coeficientes.";
        return;
    }

    if (a === 0) {
        divResultado.innerHTML = "⚠️ O coeficiente 'a' não pode ser 0 em uma função de 1º grau.";
        return;
    }

    // ax + b = 0  ->  ax = -b  ->  x = -b / a
    const raiz = -b / a;
    divResultado.innerHTML = `Resultado: x = ${raiz.toFixed(2)}`;
}

@@ -0,0 +1,135 @@
/* Configurações Gerais */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
    background-color: #f4f7f6;
    color: #333;
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

/* Cabeçalho */
header {
    background: linear-gradient(135deg, #1e3c72, #2a5298);
    color: white;
    text-align: center;
    padding: 2.5rem 1rem;
    box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

header h1 {
    margin-bottom: 0.5rem;
    font-size: 2.5rem;
}

/* Conteúdo Principal (Layout em Grid) */
.container {
    max-width: 1200px;
    margin: 2rem auto;
    padding: 0 1rem;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
    flex: 1;
}

/* Cards de Conteúdo */
.card {
    background: white;
    border-radius: 10px;
    padding: 2rem;
    box-shadow: 0 4px 15px rgba(0,0,0,0.05);
    transition: transform 0.3s ease;
}

.card:hover {
    transform: translateY(-5px);
}

.card h2 {
    color: #1e3c72;
    margin-bottom: 1rem;
    font-size: 1.4rem;
    border-bottom: 2px solid #f4f7f6;
    padding-bottom: 0.5rem;
}

.card p {
    color: #666;
    margin-bottom: 1.5rem;
    font-size: 0.95rem;
}

/* Formulários e Inputs */
.form-group {
    margin-bottom: 1.2rem;
}

.form-group label {
    display: block;
    margin-bottom: 0.5rem;
    font-weight: 600;
    font-size: 0.9rem;
}

input[type="number"] {
    width: 100%;
    padding: 0.75rem;
    border: 1px solid #ccc;
    border-radius: 5px;
    font-size: 1rem;
    outline: none;
    transition: border-color 0.3s;
}

input[type="number"]:focus {
    border-color: #2a5298;
}

/* Botões */
button {
    width: 100%;
    padding: 0.75rem;
    background-color: #2a5298;
    color: white;
    border: none;
    border-radius: 5px;
    font-size: 1rem;
    font-weight: bold;
    cursor: pointer;
    transition: background 0.3s;
}

button:hover {
    background-color: #1e3c72;
}

/* Resultados */
.resultado {
    margin-top: 1.5rem;
    padding: 1rem;
    background-color: #eef2f7;
    border-left: 5px solid #2a5298;
    border-radius: 0 5px 5px 0;
    font-weight: bold;
    min-height: 50px;
    display: flex;
    align-items: center;
    color: #1e3c72;
}

/* Rodapé */
footer {
    background-color: #1e3c72;
    color: white;
    text-align: center;
    padding: 1rem;
    margin-top: auto;
    font-size: 0.9rem;
}
