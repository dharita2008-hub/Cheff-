# Cheff-
Nada
<!DOCTYPE html>
<html lang="pt-pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Birthday Party - Manu! 🎂</title>
    <style>
        /* === ESTILO (CSS) - A PARTE VISUAL === */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            /* Fundo Azul de Festa com "Confetes" */
            background-color: #e0f7fa;
            background-image: radial-gradient(#b3e5fc 20%, transparent 20%),
                              radial-gradient(#81d4fa 20%, transparent 20%);
            background-size: 50px 50px;
            background-position: 0 0, 25px 25px;
            color: #01579b;
        }

        .cartao-festa {
            background: rgba(255, 255, 255, 0.95);
            padding: 40px;
            border-radius: 30px;
            box-shadow: 0 20px 50px rgba(0,0,0,0.2);
            max-width: 450px;
            width: 100%;
            border: 4px dashed #0277bd;
            position: relative;
            text-align: center;
        }

        /* Enfeite de Balão */
        .cartao-festa::before {
            content: '🎈';
            position: absolute;
            top: -25px;
            right: -10px;
            font-size: 45px;
            animation: balao-move 3s ease-in-out infinite;
        }

        @keyframes balao-move {
            0%, 100% { transform: translateY(0) rotate(5deg); }
            50% { transform: translateY(-15px) rotate(-5deg); }
        }

        .foto-perfil {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            object-fit: cover;
            border: 5px solid #0277bd;
            margin-bottom: 15px;
            transition: 0.5s;
        }

        .foto-perfil:hover { transform: scale(1.1); }

        h1 { font-size: 2.2rem; margin: 10px 0; color: #0277bd; }

        .botoes-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
            margin: 20px 0;
        }

        .btn-link {
            background: #0288d1;
            color: white;
            padding: 12px;
            border-radius: 25px;
            font-weight: bold;
            border: none;
            cursor: pointer;
            transition: 0.3s;
            text-decoration: none;
            display: inline-block;
        }

        .btn-link:hover {
            background: #01579b;
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        .foto-secundaria {
            width: 100%;
            border-radius: 15px;
            margin-top: 20px;
            border: 2px solid #b3e5fc;
        }
    </style>
</head>
<body>

    <div class="cartao-festa">
        <img src="foto1.jpg" alt="Manu" class="foto-perfil">

        <h1>Parabéns, Manu! 🥳</h1>
        <p>A Emanuela mais especial de Moçambique merece um site só dela!</p>

        <div class="botoes-grid">
            <button class="btn-link" onclick="surpresa()">A Nossa Mensagem</button>
            <a href="URL_DA_MUSICA_AQUI" target="_blank" class="btn-link">Nossa Música 🎵</a>
            <button class="btn-link" onclick="presente()">O Teu Presente 🎁</button>
            <button class="btn-link" onclick="motivacao()">Motivação ✨</button>
        </div>

        <img src="foto2.jpg" alt="Momento Especial" class="foto-secundaria">

        <p style="font-size: 0.8rem; margin-top: 20px;">Feito com 💙 para a Manu</p>
    </div>

    <script>
        function surpresa() {
            alert("Manu, tu és como um código sem erros: rara, valiosa e fazes tudo funcionar melhor! 😂 Tens um coração de ouro e uma força que me inspira todos os dias. Que o teu brilho nunca se apague! Feliz Aniversário! 💙🌟");
        }

        function presente() {
            alert("O presente real está a caminho, mas por enquanto, fica aqui este vale: 'Um dia inteiro de mimos e a escolha de todos os filmes do dia!' 🎟️");
        }

        function motivacao() {
            alert("Manu, nunca duvides do teu potencial. O mundo é grande, mas tu tens o talento e a alegria necessários para conquistar tudo o que sonhas. Keep coding your own happiness! 💪🚀");
        }
    </script>

</body>
</html><!DOCTYPE html>
<html lang="pt-pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Birthday Party - Manu! 🎂</title>
    <style>
        /* === ESTILO (CSS) - A PARTE VISUAL === */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            /* Fundo Azul de Festa com "Confetes" */
            background-color: #e0f7fa;
            background-image: radial-gradient(#b3e5fc 20%, transparent 20%),
                              radial-gradient(#81d4fa 20%, transparent 20%);
            background-size: 50px 50px;
            background-position: 0 0, 25px 25px;
            color: #01579b;
        }

        .cartao-festa {
            background: rgba(255, 255, 255, 0.95);
            padding: 40px;
            border-radius: 30px;
            box-shadow: 0 20px 50px rgba(0,0,0,0.2);
            max-width: 450px;
            width: 100%;
            border: 4px dashed #0277bd;
            position: relative;
            text-align: center;
        }

        /* Enfeite de Balão */
        .cartao-festa::before {
            content: '🎈';
            position: absolute;
            top: -25px;
            right: -10px;
            font-size: 45px;
            animation: balao-move 3s ease-in-out infinite;
        }

        @keyframes balao-move {
            0%, 100% { transform: translateY(0) rotate(5deg); }
            50% { transform: translateY(-15px) rotate(-5deg); }
        }

        .foto-perfil {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            object-fit: cover;
            border: 5px solid #0277bd;
            margin-bottom: 15px;
            transition: 0.5s;
        }

        .foto-perfil:hover { transform: scale(1.1); }

        h1 { font-size: 2.2rem; margin: 10px 0; color: #0277bd; }

        .botoes-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
            margin: 20px 0;
        }

        .btn-link {
            background: #0288d1;
            color: white;
            padding: 12px;
            border-radius: 25px;
            font-weight: bold;
            border: none;
            cursor: pointer;
            transition: 0.3s;
            text-decoration: none;
            display: inline-block;
        }

        .btn-link:hover {
            background: #01579b;
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        .foto-secundaria {
            width: 100%;
            border-radius: 15px;
            margin-top: 20px;
            border: 2px solid #b3e5fc;
        }
    </style>
</head>
<body>

    <div class="cartao-festa">
        <img src="foto1.jpg" alt="Manu" class="foto-perfil">

        <h1>Parabéns, Manu! 🥳</h1>
        <p>A Emanuela mais especial de Moçambique merece um site só dela!</p>

        <div class="botoes-grid">
            <button class="btn-link" onclick="surpresa()">A Nossa Mensagem</button>
            <a href="URL_DA_MUSICA_AQUI" target="_blank" class="btn-link">Nossa Música 🎵</a>
            <button class="btn-link" onclick="presente()">O Teu Presente 🎁</button>
            <button class="btn-link" onclick="motivacao()">Motivação ✨</button>
        </div>

        <img src="foto2.jpg" alt="Momento Especial" class="foto-secundaria">

        <p style="font-size: 0.8rem; margin-top: 20px;">Feito com 💙 para a Manu</p>
    </div>

    <script>
        function surpresa() {
            alert("Manu, tu és como um código sem erros: rara, valiosa e fazes tudo funcionar melhor! 😂 Tens um coração de ouro e uma força que me inspira todos os dias. Que o teu brilho nunca se apague! Feliz Aniversário! 💙🌟");
        }

        function presente() {
            alert("O presente real está a caminho, mas por enquanto, fica aqui este vale: 'Um dia inteiro de mimos e a escolha de todos os filmes do dia!' 🎟️");
        }

        function motivacao() {
            alert("Manu, nunca duvides do teu potencial. O mundo é grande, mas tu tens o talento e a alegria necessários para conquistar tudo o que sonhas. Keep coding your own happiness! 💪🚀");
        }
    </script>

</body>
</html>
