# caht-do-tz
chat do tz

<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chat Realtime</title>
    <!-- Importando Firebase (Cérebro do App) -->
    <script src="https://www.gstatic.com"></script>
    <script src="https://www.gstatic.com"></script>
    <style>
        body { font-family: sans-serif; margin: 0; background: #E5DDD5; display: flex; flex-direction: column; height: 100vh; }
        header { background: #075E54; color: white; padding: 15px; text-align: center; font-weight: bold; }
        #chat { flex: 1; overflow-y: auto; padding: 20px; display: flex; flex-direction: column; gap: 10px; }
        .msg { padding: 8px 12px; border-radius: 8px; max-width: 70%; word-wrap: break-word; }
        .received { background: white; align-self: flex-start; }
        .sent { background: #DCF8C6; align-self: flex-end; }
        footer { background: #F0F0F0; padding: 10px; display: flex; gap: 10px; }
        input { flex: 1; padding: 10px; border-radius: 20px; border: 1px solid #ddd; outline: none; }
        button { background: #075E54; color: white; border: none; padding: 10px 15px; border-radius: 50%; cursor: pointer; }
    </style>
</head>
<body>
    <header>Meu Zap Grátis</header>
    <div id="chat"></div>
    <footer>
        <input type="text" id="texto" placeholder="Digite uma mensagem...">
        <button onclick="enviar()">➤</button>
    </footer>

    <script>
        // CONFIGURAÇÃO DO FIREBASE (Você vai substituir isso depois)
        const firebaseConfig = {
            databaseURL: "https://SEU-PROJETO.firebaseio.com" 
        };
        firebase.initializeApp(firebaseConfig);
        const db = firebase.database();

        function enviar() {
            const input = document.getElementById('texto');
            if(input.value !== "") {
                db.ref('mensagens').push().set({ texto: input.value, dono: Date.now() });
                input.value = "";
            }
        }

        db.ref('mensagens').on('child_added', (snapshot) => {
            const data = snapshot.val();
            const div = document.createElement('div');
            div.className = 'msg received';
            div.innerText = data.texto;
            document.getElementById('chat').appendChild(div);
            document.getElementById('chat').scrollTop = document.getElementById('chat').scrollHeight;
        });
    </script>
</body>
</html>
