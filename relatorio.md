- nome da ferramenta utilizada: chatgpt
- data de uso: 01/12
- versão gratuita ou paga: gratuita
- O link para sua conversa. Para isso, use a ferramenta de compartilhar do seu assistente. https://chatgpt.com/uc/6b0ebe76-96fc-83ea-9389-70d16328b94d

as respostas ficaram diferente mais na forma de escrita, o prompt mais generico teve exemplo, objetivo e a forma de funcionamento, ja o mais especifico foi apenas texto explicando a minha pergutna.

prompt utilizado: faça o codigo de uma calculadora

resultado: ```html
<!--
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <title>Minha Calculadora</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #222;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .calculadora {
            background-color: #333;
            padding: 20px;
            border-radius: 15px;
            width: 250px;
        }

        #tela {
            width: 100%;
            height: 50px;
            margin-bottom: 15px;
            font-size: 25px;
            text-align: right;
            box-sizing: border-box;
        }

        button {
            width: 55px;
            height: 50px;
            margin: 2px;
            font-size: 20px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
        }

        button:hover {
            background-color: orange;
        }

        .operador {
            background-color: orange;
        }
    </style>
</head>

<body>

    <div class="calculadora">

        <input type="text" id="tela" disabled>

        <br>

        <button onclick="limpar()">C</button>
        <button onclick="adicionar('/')">÷</button>
        <button onclick="adicionar('*')">×</button>
        <button onclick="apagar()">⌫</button>

        <br>

        <button onclick="adicionar('7')">7</button>
        <button onclick="adicionar('8')">8</button>
        <button onclick="adicionar('9')">9</button>
        <button onclick="adicionar('-')">-</button>

        <br>

        <button onclick="adicionar('4')">4</button>
        <button onclick="adicionar('5')">5</button>
        <button onclick="adicionar('6')">6</button>
        <button onclick="adicionar('+')">+</button>

        <br>

        <button onclick="adicionar('1')">1</button>
        <button onclick="adicionar('2')">2</button>
        <button onclick="adicionar('3')">3</button>
        <button onclick="calcular()">=</button>

        <br>

        <button onclick="adicionar('0')">0</button>
        <button onclick="adicionar('.')">.</button>

    </div>

    <script>
        const tela = document.getElementById("tela");

        function adicionar(valor) {
            tela.value += valor;
        }

        function limpar() {
            tela.value = "";
        }

        function apagar() {
            tela.value = tela.value.slice(0, -1);
        }

        function calcular() {
            try {
                if (!/^[0-9+*/.() -]+$/.test(tela.value)) {
                    throw new Error("Expressão inválida");
                }

                const resultado = Function(
                    '"use strict"; return (' + tela.value + ')'
                )();

                if (!Number.isFinite(resultado)) {
                    throw new Error("Resultado inválido");
                }

                tela.value = resultado;
            } catch {
                tela.value = "Erro";
            }
        }
    </script>

</body>
</html>
-->
```

