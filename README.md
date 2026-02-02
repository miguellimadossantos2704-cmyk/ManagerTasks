<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Painel do Nicolas - Black Edition V3</title>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;700;900&display=swap" rel="stylesheet">

    <style>
        :root {
            /* Paleta Nicolas Boss */
            --bg-main: #050505;
            --card-bg: #111111;
            --gold: #FFD700;
            --gold-glow: rgba(255, 215, 0, 0.4);
            --text: #ffffff;
            --danger: #ff0033;
            --blue: #00d2d3; /* Para Mapas Mentais */
            --purple: #5f27cd; /* Para Estudos */
        }

        * { box-sizing: border-box; margin: 0; padding: 0; outline: none; }

        body {
            font-family: 'Montserrat', sans-serif;
            background-color: var(--bg-main);
            background-image: linear-gradient(0deg, #050505 0%, #1a1a1a 100%);
            color: var(--text);
            min-height: 100vh;
            padding: 40px 20px;
            display: flex;
            justify-content: center;
        }

        .container { width: 100%; max-width: 1100px; /* Aumentei para caber tudo */ }

        header { text-align: center; margin-bottom: 50px; }

        h1 {
            font-weight: 900;
            font-size: 3rem;
            text-transform: uppercase;
            letter-spacing: 3px;
            background: linear-gradient(to right, #fff, var(--gold));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .badge {
            background: var(--gold);
            color: #000;
            padding: 5px 15px;
            border-radius: 4px;
            font-weight: 700;
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-top: 10px;
            display: inline-block;
            box-shadow: 0 0 15px var(--gold-glow);
        }

        /* --- Área de Comando --- */
        .input-card {
            background: var(--card-bg);
            border: 1px solid #333;
            border-top: 3px solid var(--gold);
            border-radius: 8px;
            padding: 30px;
            box-shadow: 0 20px 50px rgba(0,0,0,0.8);
            display: grid;
            gap: 20px;
        }

        .input-row {
            display: grid;
            /* Layout: Matéria | Tipo | Descrição | Data | Hora | Botão */
            grid-template-columns: 1.5fr 1.5fr 3fr 1fr 1fr auto;
            gap: 10px;
        }

        @media (max-width: 1024px) {
            .input-row { grid-template-columns: 1fr 1fr; }
            .input-row input[id="desc"] { grid-column: span 2; }
            .btn-add { grid-column: span 2; }
        }

        input, select {
            background: #000;
            border: 1px solid #222;
            color: var(--gold);
            padding: 15px;
            border-radius: 4px;
            font-size: 0.9rem;
            font-family: 'Montserrat', sans-serif;
            font-weight: 500;
            transition: 0.3s;
        }

        select { cursor: pointer; color: #fff; }
        select option { background: #000; color: #fff; padding: 10px; }

        input::placeholder { color: #555; text-transform: uppercase; font-size: 0.75rem; }
        input:focus, select:focus { border-color: var(--gold); box-shadow: 0 0 15px var(--gold-glow); }

        /* Ícones dourados */
        input[type="date"]::-webkit-calendar-picker-indicator,
        input[type="time"]::-webkit-calendar-picker-indicator {
            filter: invert(1) sepia(1) saturate(5) hue-rotate(5deg);
            cursor: pointer;
        }

        button.btn-add {
            background: var(--gold);
            color: #000;
            border: none;
            padding: 15px 30px;
            border-radius: 4px;
            font-weight: 900;
            cursor: pointer;
            text-transform: uppercase;
            transition: 0.3s;
        }

        button.btn-add:hover {
            transform: translateY(-2px);
            box-shadow: 0 0 25px var(--gold-glow);
        }

        /* --- Listas --- */
        .lists-wrapper {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
            margin-top: 60px;
        }
        @media (max-width: 768px) { .lists-wrapper { grid-template-columns: 1fr; } }

        .list-col h2 {
            margin-bottom: 25px;
            font-size: 1rem;
            color: #555;
            text-transform: uppercase;
            letter-spacing: 2px;
            border-bottom: 1px solid #222;
            padding-bottom: 10px;
        }

        .task-card {
            background: linear-gradient(145deg, #151515, #0a0a0a);
            border-left: 3px solid var(--gold);
            padding: 20px;
            margin-bottom: 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: 0.3s;
            border-radius: 0 4px 4px 0;
            position: relative;
            overflow: hidden;
        }

        .task-card:hover { transform: translateX(5px); border-left-width: 6px; }

        .task-card.done { border-left-color: #333; opacity: 0.4; }
        .task-card.done span { text-decoration: line-through; }

        .tags-row { display: flex; gap: 10px; margin-bottom: 8px; }

        .tag {
            padding: 4px 8px;
            border-radius: 3px;
            font-size: 0.65rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-weight: 700;
        }

        .tag-materia { background: #222; color: #aaa; border: 1px solid #444; }
        .tag-tipo { background: rgba(255, 215, 0, 0.1); color: var(--gold); border: 1px solid var(--gold); }

        .actions button {
            background: transparent;
            border: 1px solid #333;
            color: #555;
            width: 35px; height: 35px;
            cursor: pointer;
            margin-left: 5px;
            transition: 0.2s;
        }

        .btn-check:hover { border-color: var(--gold); color: var(--gold); }
        .btn-del:hover { border-color: var(--danger); color: var(--danger); }

        /* --- Relatório --- */
        .btn-report {
            display: block;
            margin: 50px auto 20px;
            background: transparent;
            border: 1px solid var(--gold);
            color: var(--gold);
            padding: 15px 40px;
            font-family: 'Montserrat', sans-serif;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 2px;
            cursor: pointer;
            transition: 0.3s;
        }
        .btn-report:hover { background: var(--gold); color: #000; box-shadow: 0 0 30px var(--gold-glow); }

        #report-area {
            display: none;
            background: #000;
            border: 1px solid var(--gold);
            padding: 40px;
            text-align: center;
            margin-top: 20px;
            box-shadow: inset 0 0 50px rgba(255, 215, 0, 0.1);
        }

    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>Chefe Nicolas</h1>
        <div class="badge">Central de Comando V3</div>
    </header>

    <div class="input-card">
        <div class="input-row">
            <input type="text" id="materia" placeholder="Matéria (Ex: TI, Matemática)">

            <select id="tipo">
                <option value="📝 Exercício">📝 Exercício Comum</option>
                <option value="🧠 Mapa Mental">🧠 Mapa Mental</option>
                <option value="➗ Contas/Cálculos">➗ Contas/Cálculos</option>
                <option value="💻 Slide/Trabalho">💻 Slide/Trabalho</option>
                <option value="📖 Leitura/Resumo">📖 Leitura/Resumo</option>
                <option value="📅 Estudar p/ Prova">📅 Estudar p/ Prova</option>
            </select>

            <input type="text" id="desc" placeholder="Detalhes da ordem...">

            <input type="date" id="date">
            <input type="time" id="time">

            <button class="btn-add" onclick="addTask()">EXECUTAR</button>
        </div>
    </div>

    <button class="btn-report" onclick="showReport()">📊 Analisar Produtividade</button>
    <div id="report-area"></div>

    <div class="lists-wrapper">
        <div class="list-col">
            <h2>⚠️ Ordens Pendentes</h2>
            <div id="todo-list"></div>
        </div>
        <div class="list-col">
            <h2>🏆 Missões Cumpridas</h2>
            <div id="done-list"></div>
        </div>
    </div>
</div>

<audio id="alert-sound" src="https://actions.google.com/sounds/v1/alarms/spaceship_alarm.ogg"></audio>

<script>
    // Usando LocalStorage V3 para garantir compatibilidade
    let tasks = JSON.parse(localStorage.getItem('nicolasTasksV3')) || [];
    render();

    if (Notification.permission !== "granted") Notification.requestPermission();

    function addTask() {
        const materia = document.getElementById('materia').value;
        const tipo = document.getElementById('tipo').value; // Pegando o novo tipo
        const desc = document.getElementById('desc').value;
        const date = document.getElementById('date').value;
        const time = document.getElementById('time').value;

        if (!desc || !date || !time || !materia) return alert("Chefe, preencha todos os campos da missão!");

        const task = {
            id: Date.now(),
            materia,
            tipo, // Salvando o tipo
            desc, date, time,
            completed: false,
            notified: false
        };

        tasks.push(task);
        saveAndRender();

        // Limpa campos (menos a matéria e o tipo, pra agilizar se tiver mais tarefas da mesma aula)
        document.getElementById('desc').value = '';
    }

    function saveAndRender() {
        localStorage.setItem('nicolasTasksV3', JSON.stringify(tasks));
        render();
    }

    function render() {
        const todoList = document.getElementById('todo-list');
        const doneList = document.getElementById('done-list');
        todoList.innerHTML = ''; doneList.innerHTML = '';

        tasks.sort((a, b) => new Date(a.date + ' ' + a.time) - new Date(b.date + ' ' + b.time));

        tasks.forEach(task => {
            const dataObj = new Date(task.date + 'T' + task.time);
            const dataFormatada = dataObj.toLocaleString('pt-BR', { day: '2-digit', month: '2-digit', hour: '2-digit', minute:'2-digit' });

            const isLate = new Date() > dataObj && !task.completed;
            const timeColor = isLate ? '#ff0033' : '#666';

            const html = `
                <div class="task-card ${task.completed ? 'done' : ''}" style="${isLate ? 'border-left-color: #ff0033' : ''}">
                    <div class="task-info">
                        <div class="tags-row">
                            <span class="tag tag-materia">${task.materia}</span>
                            <span class="tag tag-tipo">${task.tipo}</span>
                        </div>
                        <span style="font-weight: 700; font-size: 1.1rem; display:block; color: ${task.completed ? '#444' : '#fff'}">${task.desc}</span>
                        <small style="color: ${timeColor}; font-size: 0.75rem; text-transform:uppercase; letter-spacing:1px; display:block; margin-top:5px;">
                            ${dataFormatada} ${isLate ? ' [URGENTE]' : ''}
                        </small>
                    </div>
                    <div class="actions">
                        <button class="btn-check" onclick="toggle(${task.id})" title="Confirmar Execução">✓</button>
                        <button class="btn-del" onclick="del(${task.id})" title="Eliminar">✕</button>
                    </div>
                </div>
            `;

            if (task.completed) doneList.innerHTML += html;
            else todoList.innerHTML += html;
        });
    }

    function toggle(id) {
        tasks = tasks.map(t => t.id === id ? {...t, completed: !t.completed} : t);
        saveAndRender();
        if(document.getElementById('report-area').style.display === 'block') showReport();
    }

    function del(id) {
        if(confirm('Chefe Nicolas, confirma o cancelamento desta missão?')) {
            tasks = tasks.filter(t => t.id !== id);
            saveAndRender();
            if(document.getElementById('report-area').style.display === 'block') showReport();
        }
    }

    function showReport() {
        const total = tasks.length;
        const done = tasks.filter(t => t.completed).length;
        const percent = total === 0 ? 0 : Math.round((done / total) * 100);

        const area = document.getElementById('report-area');

        if(area.style.display === 'block') { area.style.display = 'none'; return; }

        area.style.display = 'block';
        area.innerHTML = `
            <h3 style="color: var(--gold); margin-bottom: 20px; text-transform: uppercase;">Relatório do Império</h3>
            <div style="font-size: 4rem; font-weight: 900; color: #fff;">${percent}%</div>
            <p style="color: #666; margin-top: 10px;">EFICIÊNCIA ATUAL</p>
            <div style="margin-top: 30px; border-top: 1px solid #333; padding-top: 20px;">
                <span style="color: var(--gold)">${done}</span> Missões Cumpridas / <span style="color: #fff">${total}</span> Total
            </div>
        `;
    }

    setInterval(() => {
        const now = new Date();
        tasks.forEach(t => {
            if (!t.completed && !t.notified) {
                const taskTime = new Date(t.date + 'T' + t.time);
                if (now >= taskTime) {
                    notifyUser(t);
                }
            }
        });
    }, 10000);

    function notifyUser(task) {
        document.getElementById('alert-sound').play().catch(e => {});
        if (Notification.permission === "granted") {
            new Notification("👑 Atenção Chefe Nicolas", { body: `${task.tipo}: ${task.desc}` });
        } else {
            alert(`👑 CHEFE NICOLAS:\nHora do dever: ${task.tipo} de ${task.materia}`);
        }
        task.notified = true;
        localStorage.setItem('nicolasTasksV3', JSON.stringify(tasks));
    }
</script>

</body>
</html>
