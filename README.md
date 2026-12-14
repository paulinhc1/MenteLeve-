# MenteLeve-
Aplicativo de Saúde Mental - Proz - 2026
<!DOCTYPE html>
<html lang="pt-BR">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MenteLeve! Bem-Estar Emocional</title>

    <link rel="stylesheet" href="style.css">
    <link rel="mainfest" href="manifest.json">

    <meta name="theme-color" content="#000000">
</head>

<body>
   
    <header>
        <h1>Bem-vindo ao MenteLeve!</h1>
        <p>Um momento de cuidado com você.</p>
        <p>Que tal reservar um momento pra você? Vamos começar!</p>

        <div class="pontuacao">
            <h2>Minha pontuação</h2>
            <p id="pontos-header">0 pontos nessa semana</p>
        </div>
    </header>

    <main id="inicio">

        <section id="frases-do-dia">
            <h2>Frase do dia</h2>

            <img src="img/nascer-do-sol.jpeg" alt="Nascer do sol em uma paisagem tranquila">

            <p id="frase">Cada dia é uma nova oportunidade para recomeçar.</p>
            <p>Autor: MenteLeve</p>

            <button type="button" id="favoritar">Favoritar</button>
            <button type="button" id="proxima-frase">Próxima</button>
        </section>

        <section id="conversa">
            <h2>Converse conosco</h2>

            <img src="img/conversa-pessoa.jpg" alt="Pessoa utilizando o celular">

            <p>Você não precisa passar por tudo sozinho. Estaremos aqui para ouvir você.</p>
            <p>Como você está se sentindo hoje?</p>

            <textarea id="mensagem-conversa" rows="4" placeholder="Digite como você está se sentindo..."></textarea>
            <button type="button" id="enviar-conversa">Enviar mensagem</button>
            <p id="resposta-conversa"></p>
        </section>

        <section id="desafios">
            <h2>Desafio de hoje</h2>

            <img src="img/respiracao.jpeg" alt="Pessoa praticando respiração">

            <h3 id="nome-desafio">Momento respiração</h3>

            <p id="descricao-desafio">Reserve um minuto para respirar profundamente e relaxar</p>
            <p id="tempo-desafio">Tempo: 1 minuto</p>
            <p id="pontos-desafio">Recompensa: 10 pontos</p>

            <button type="button" id="concluir-desafio">Concluir desafio</button>
            <p id="mensagem-desafio"></p>
        </section>

        <section id="registro-humor">
            <h2>Como você está hoje?</h2>

            <div class="controle-humor">
                <span id="emoji-humor">😐</span>
                <input type="range" id="barra-humor" min="1" max="5" value="3" step="1">
                <p id="texto-humor">Neutro</p>
            </div>

            <p id="mensagem-humor"></p>
        </section>

        <section id="minha-semana">
            <h2>Minha semana</h2>

            <p>Pontos acumulados: <strong id="pontos-semana">0</strong></p>

            <h3>Meu progresso</h3>
            <progress id="barra-semanal" value="0" max="100"></progress>

            <p id="texto-progresso">0 de 100 pontos</p>
        </section>

        <section id="recompensas">
            <h2>Minhas recompensas</h2>

            <img src="img/recompensa.jpg" alt="Medalha de conquista">

            <p>Total de pontos: <strong id="total-pontos">0</strong></p>

            <h3>Próxima conquista</h3>

            <p id="nome-recompensa">Medalha de início</p>
            <p id="progresso-recompensa">0 de 30 pontos</p>

            <progress id="barra-recompensa" value="0" max="100"></progress>

            <p id="mensagem-recompensa">Continue realizando desafios!</p>
        </section>

    </main>

    <nav>
        <a href="#inicio">Início</a>
        <a href="#conversa">Conversa</a>
        <a href="#desafios">Desafios</a>
        <a href="#recompensas">Recompensas</a>
    </nav>

    <footer>
        <h3>Cuide de você!</h3>
        <p>&copy; Este aplicativo oferece apoio e motivação, mas não substitui acompanhamento psicológico.</p>
        <p>Se precisar conversar, o CVV atende gratuitamente pelo telefone 188, 24 horas por dia.</p>
    </footer>

 
    <script src="js/script(1).js" defer></script>
    <script>
        if ("serviceWorker" in navigator) {
            navigator.serviceWorker.register("service-worker.js")
                .then(() => console.log("Service Worker Registrado"))
                .catch(err => console.log("Erro no SW", err));
        }
    </script>
</body>

</html>
