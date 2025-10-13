# 🧠 GameManager

**Localização:** `Assets/Scripts/Core/GameManager.cs`  
**Responsável por:** Controlar o fluxo principal do jogo, alternar turnos entre jogadores, distribuir territórios e verificar condições de vitória.

---

## 🧩 Visão Geral
O `GameManager` é o núcleo lógico do jogo.  
Ele é responsável por:

- Inicializar os jogadores e os territórios;
- Controlar de quem é o turno atual;
- Atualizar a interface (texto de turno);
- Alternar turnos;
- Detectar o vencedor e carregar a cena final.

O script implementa o padrão **Singleton**, garantindo que exista apenas uma instância ativa do `GameManager` durante toda a execução.

---

## 🧱 Atributos Principais

| Variável | Tipo | Função |
|-----------|------|--------|
| `instance` | `static GameManager` | Referência global única ao `GameManager`. |
| `jogador1`, `jogador2` | `Player` | Objetos que representam os dois jogadores do jogo. |
| `jogadorAtual` | `Player` | Indica de quem é o turno atual. |
| `todosOsTerritorios` | `List<TerritorioHandler>` | Lista com todos os territórios do mapa. |
| `territorio` | `TerritorioHandler` | Armazena temporariamente o território atualmente selecionado. |
| `turnoText` | `TextMeshProUGUI` | Referência ao texto na UI que mostra de quem é o turno. |

---

## ⚙️ Métodos Principais

### **Awake()**
Garante que apenas uma instância do `GameManager` exista.  
Se já houver outra, ela é destruída.

### **Start()**
Inicializa o jogo:
- Cria os dois jogadores (`Jogador 1` e `Jogador 2`);
- Define `jogadorAtual` como o `jogador1`;
- Atualiza o texto do turno;
- Localiza todos os territórios (`FindObjectsByType<TerritorioHandler>()`);
- Distribui os territórios iniciais alternadamente entre os jogadores;
- Atualiza os territórios com o jogador do turno atual.

### **AtualizarTextoDoTurno()**
Atualiza o texto da interface com o nome colorido do jogador atual.

### **DistribuirTerritoriosIniciais()**
Embaralha todos os territórios e os distribui alternadamente entre `jogador1` e `jogador2`, atribuindo uma tropa inicial a cada território.

### **PrintTerritoriosPorJogador()**
Exibe no console uma listagem com todos os territórios de cada jogador e suas respectivas tropas.

### **TrocarTurno()**
Alterna o turno entre os jogadores.  
Durante a troca:
- O jogador atual é atualizado;
- Todos os territórios são desmarcados (`TerritorioHandler.DesselecionarTodos()`);
- Cada território recebe a nova referência de `playerDoTurno`;
- O texto da UI é atualizado;
- É feita a checagem de vitória.

### **AtualizarPlayerDoTurnoNosTerritorios()**
Atualiza a variável `playerDoTurno` de todos os territórios para o jogador atual.

### **ChecarVitoria()**
Verifica se todos os territórios pertencem ao mesmo jogador.  
Se sim:
- Define o vencedor (`VencedorInfo.nomeVencedor` e `VencedorInfo.corVencedor`);
- Carrega a cena de fim de jogo (índice 2).

---

## 🧾 Fluxo de Execução Resumido

1. **Cena Inicia →** `GameManager.Start()` é chamado.  
2. **Jogadores e territórios são criados e distribuídos.**  
3. **Jogador 1 começa o turno.**  
4. **Ao terminar o turno →** `GameManager.TrocarTurno()` é chamado.  
5. **Jogo continua até todos os territórios pertencerem a um só jogador.**  
6. **`ChecarVitoria()` carrega a cena final com o vencedor.**

---

## 🎨 Dependências

- `Player`: representa cada jogador (nome, cor e propriedades associadas).  
- `TerritorioHandler`: gerencia cada território (dono, número de tropas, seleção, etc).  
- `VencedorInfo`: classe estática usada para armazenar o vencedor antes de carregar a cena de fim.  
- `TextMeshProUGUI`: componente UI usado para exibir o turno atual.  
- `SceneManager`: usado para trocar para a cena de fim de jogo.

---

## 🧠 Resumo Final
O `GameManager` atua como **controlador central** do jogo, unificando lógica de:
- Turnos,
- Territórios,
- Jogadores,
- Interface,
- E condições de vitória.

Qualquer outro script que precise saber “quem está jogando agora” ou “quem venceu” deve se comunicar com o `GameManager.instance`.

---
