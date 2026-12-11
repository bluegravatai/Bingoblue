
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bingo Blue - Confraternização 2026</title>

<style>

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 15px;
    font-family: Arial, Helvetica, sans-serif;
    background: radial-gradient(ellipse at top, #075ba5, #021630);
    color: white;
    min-height: 100vh;
}

.container {
    display: grid;
    grid-template-columns: 1fr 1.3fr;
    gap: 20px;
    max-width: 1800px;
    margin: auto;
}

.painel {
    background: rgba(0, 20, 55, 0.85);
    border: 2px solid #eac34f;
    border-radius: 20px;
    padding: 18px;
    text-align: center;
    box-shadow: 0 5px 25px #0005;
}

.arte-bingo {
    display: block;
    width: 100%;
    max-width: 520px;
    height: auto;
    border-radius: 12px;
    margin: 0 auto 12px;
}

h2 {
    color: #ffda57;
    margin: 8px 0 12px;
    font-size: 24px;
}

.bola {
    width: 180px;
    height: 180px;
    margin: 12px auto;
    background: radial-gradient(circle at 30% 25%, white, #e4edf8);
    color: #003b79;
    border: 7px solid #eac34f;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 65px;
    font-weight: bold;
    box-shadow: 0 0 30px #ffd44755;
}

.animando {
    animation: pulsar 0.25s infinite alternate;
}

@keyframes pulsar {
    from {
        transform: scale(0.92);
    }
    to {
        transform: scale(1.06);
    }
}

button {
    border: none;
    border-radius: 10px;
    padding: 12px 18px;
    margin: 4px;
    font-size: 14px;
    font-weight: bold;
    cursor: pointer;
    transition: 0.2s;
}

button:hover:not(:disabled) {
    filter: brightness(1.15);
}

button:disabled {
    opacity: 0.5;
    cursor: default;
}

.sortear {
    display: block;
    width: 100%;
    background: linear-gradient(135deg, #ffe68a, #e9ab13);
    color: #003b79;
    font-size: 23px;
    padding: 17px;
    margin: 12px 0;
}

.secundario {
    background: #ffffff;
    color: #003b79;
}

.contadores {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    margin: 15px 0;
}

.contador {
    background: #12477c;
    border-radius: 10px;
    padding: 10px;
    font-size: 14px;
}

.contador strong {
    display: block;
    font-size: 28px;
    color: #ffda57;
    margin-top: 5px;
}

.grade {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 5px;
}

.letra {
    background: linear-gradient(135deg, #ffe68a, #dca522);
    color: #003b79;
    padding: 10px;
    border-radius: 7px;
    font-size: 30px;
    font-weight: bold;
}

.numero {
    background: #164778;
    border: 1px solid #ffffff25;
    border-radius: 7px;
    min-height: 35px;
    padding: 5px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: clamp(20px, 2.5vw, 34px);
    font-weight: bold;
}

.sorteado {
    background: linear-gradient(135deg, #ffe68a, #e9ab13);
    color: #003b79;
    border-color: #ffdc6b;
}

.ultimo {
    outline: 3px solid white;
    outline-offset: -3px;
    box-shadow: 0 0 12px #ffda57;
}

.historico {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 6px;
    max-height: 120px;
    overflow-y: auto;
}

.item {
    background: white;
    color: #003b79;
    border-radius: 7px;
    padding: 7px 10px;
    font-weight: bold;
    font-size: 15px;
}

.legenda {
    margin-top: 15px;
    font-size: 14px;
    color: #e3eaf4;
}

.marcador {
    display: inline-block;
    width: 14px;
    height: 14px;
    border-radius: 3px;
    background: #ffd447;
    vertical-align: middle;
    margin-right: 5px;
}

footer {
    text-align: center;
    color: #ffda57;
    font-size: 14px;
    margin: 15px 0 5px;
}

@media (max-width: 800px) {
    .container {
        grid-template-columns: 1fr;
    }

    .bola {
        width: 150px;
        height: 150px;
        font-size: 55px;
    }

    .numero {
        font-size: 24px;
    }
}

</style>
</head>

<body>

<div class="container">

    <!-- PAINEL ESQUERDO -->

    <section class="painel">

        <img
            src="bingo-blue.png"
            class="arte-bingo"
            alt="Bingo Blue - Confraternização 2026"
        >

        <h2>NÚMERO SORTEADO</h2>

        <div class="bola" id="bola" aria-live="polite">
            --
        </div>

        <button
            class="sortear"
            id="botaoSortear"
            onclick="sortear()">
            SORTEAR NÚMERO
        </button>

        <div class="contadores">

            <div class="contador">
                SORTEADOS
                <strong id="total">0</strong>
            </div>

            <div class="contador">
                RESTANTES
                <strong id="restantes">75</strong>
            </div>

        </div>

        <button
            class="secundario"
            onclick="reiniciar()">
            REINICIAR
        </button>

        <button
            class="secundario"
            onclick="telaCheia()">
            TELA CHEIA
        </button>

        <button
            class="secundario"
            id="botaoSom"
            onclick="alternarSom()">
            🔊 SOM LIGADO
        </button>

        <h2>ORDEM DO SORTEIO</h2>

        <div class="historico" id="historico">
        </div>

    </section>

    <!-- PAINEL DIREITO -->

    <section class="painel">

        <h2>PAINEL DE CONFERÊNCIA</h2>

        <div class="grade" id="grade">
        </div>

        <div class="legenda">
            <span class="marcador"></span>
            Números sorteados
        </div>

    </section>

</div>

<footer>
    Bingo Blue | Confraternização 2026
</footer>

<script>

let sorteados = [];
let sorteando = false;
let somLigado = true;

const chave = "bingoBlue2026";

const todosNumeros = Array.from(
    { length: 75 },
    (_, i) => i + 1
);

// RECUPERAR SORTEIO SALVO

try {
    const salvo = JSON.parse(
        localStorage.getItem(chave) || "[]"
    );

    if (
        Array.isArray(salvo) &&
        salvo.every(n =>
            Number.isInteger(n) &&
            n >= 1 &&
            n <= 75
        ) &&
        new Set(salvo).size === salvo.length
    ) {
        sorteados = salvo;
    }

} catch (erro) {
    sorteados = [];
}

// IDENTIFICAR LETRA DO BINGO

function letra(numero) {
    return "BINGO"[Math.floor((numero - 1) / 15)];
}

// CRIAR PAINEL DE CONFERÊNCIA

function criarGrade() {

    const grade = document.getElementById("grade");

    grade.innerHTML = "";

    for (const l of "BINGO") {

        const div = document.createElement("div");

        div.className = "letra";
        div.textContent = l;

        grade.appendChild(div);
    }

    for (let linha = 1; linha <= 15; linha++) {

        for (let coluna = 0; coluna < 5; coluna++) {

            const numero = linha + coluna * 15;

            const div = document.createElement("div");

            div.className = "numero";
            div.id = "n" + numero;
            div.textContent = numero;

            grade.appendChild(div);
        }
    }
}

// SORTEAR NÚMERO SEM REPETIÇÃO

function sortear() {

    if (sorteando || sorteados.length === 75) {
        return;
    }

    const disponiveis = todosNumeros.filter(
        n => !sorteados.includes(n)
    );

    sorteando = true;

    const bola = document.getElementById("bola");
    const botao = document.getElementById("botaoSortear");

    botao.disabled = true;
    botao.textContent = "SORTEANDO...";

    bola.classList.add("animando");

    let tentativas = 0;

    const animacao = setInterval(() => {

        const temporario = disponiveis[
            Math.floor(Math.random() * disponiveis.length)
        ];

        bola.textContent =
            letra(temporario) + "-" + temporario;

        tentativas++;

        if (tentativas >= 12) {

            clearInterval(animacao);

            const numero = disponiveis[
                Math.floor(Math.random() * disponiveis.length)
            ];

            sorteados.push(numero);

            bola.classList.remove("animando");

            sorteando = false;

            atualizar();

            falar(numero);
        }

    }, 90);
}

// ATUALIZAR TELA

function atualizar() {

    const ultimo = sorteados[sorteados.length - 1];

    document.getElementById("bola").textContent =
        ultimo ? letra(ultimo) + "-" + ultimo : "--";

    document.getElementById("total").textContent =
        sorteados.length;

    document.getElementById("restantes").textContent =
        75 - sorteados.length;

    const botao = document.getElementById("botaoSortear");

    botao.disabled = sorteando || sorteados.length === 75;

    botao.textContent =
        sorteados.length === 75
        ? "SORTEIO FINALIZADO"
        : "SORTEAR NÚMERO";

    for (let n = 1; n <= 75; n++) {

        const celula = document.getElementById("n" + n);

        celula.classList.toggle(
            "sorteado",
            sorteados.includes(n)
        );

        celula.classList.toggle(
            "ultimo",
            n === ultimo
        );
    }

    const historico = document.getElementById("historico");

    historico.innerHTML = "";

    sorteados.forEach(n => {

        const item = document.createElement("span");

        item.className = "item";

        item.textContent = letra(n) + "-" + n;

        historico.appendChild(item);
    });

    historico.scrollTop = historico.scrollHeight;

    try {
        localStorage.setItem(
            chave,
            JSON.stringify(sorteados)
        );
    } catch (erro) {}
}

// LOCUÇÃO AUTOMÁTICA

function falar(numero) {

    if (!somLigado || !("speechSynthesis" in window)) {
        return;
    }

    window.speechSynthesis.cancel();

    const mensagem = new SpeechSynthesisUtterance(
        "Letra " + letra(numero) + ", número " + numero
    );

    mensagem.lang = "pt-BR";
    mensagem.rate = 0.85;
    mensagem.pitch = 1;
    mensagem.volume = 1;

    const vozes = window.speechSynthesis.getVoices();

    const vozBrasileira = vozes.find(
        voz => voz.lang.toLowerCase() === "pt-br"
    );

    if (vozBrasileira) {
        mensagem.voice = vozBrasileira;
    }

    window.speechSynthesis.speak(mensagem);
}

// LIGAR OU DESLIGAR SOM

function alternarSom() {

    somLigado = !somLigado;

    document.getElementById("botaoSom").textContent =
        somLigado ? "🔊 SOM LIGADO" : "🔇 SOM DESLIGADO";

    if (!somLigado && "speechSynthesis" in window) {
        window.speechSynthesis.cancel();
    }
}

// REINICIAR BINGO

function reiniciar() {

    if (sorteando) return;

    if (confirm("Deseja iniciar uma nova rodada de bingo?")) {

        sorteados = [];

        if ("speechSynthesis" in window) {
            window.speechSynthesis.cancel();
        }

        atualizar();
    }
}

// TELA CHEIA

async function telaCheia() {

    try {

        if (!document.fullscreenElement) {

            await document.documentElement.requestFullscreen();

        } else {

            await document.exitFullscreen();
        }

    } catch (erro) {

        alert("Tela cheia indisponível. Tente pressionar F11.");
    }
}

// INICIAR SISTEMA

criarGrade();
atualizar();

</script>

</body>
</html>
