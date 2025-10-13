# 🌍 TerritorioHandler

**Localização:** `Assets/Scripts/World/TerritorioHandler.cs`  
**Responsável por:** Controlar o comportamento individual de cada território, incluindo seleção, ataque e atualização visual no mapa.

---

## 🧩 Visão Geral

O `TerritorioHandler` representa **uma unidade de território** no mapa do jogo.  
Ele gerencia:
- Seu dono (`Player`);
- O número de tropas;
- Suas conexões com territórios vizinhos;
- As ações de clique (seleção e ataque);
- E o feedback visual (cores e bordas).

Cada GameObject de território na cena possui uma instância desse script.

---

## 🧱 Atributos Principais

| Variável | Tipo | Função |
|-----------|------|--------|
| `spriteRenderer` | `SpriteRenderer` | Responsável por colorir visualmente o território. |
| `vizinhos` | `List<TerritorioHandler>` | Armazena referências para os territórios adjacentes. |
| `donoDoTerritorio` | `Player` | Indica qual jogador é o dono atual do território. |
| `numeroDeTropas` | `int` | Define o número de tropas presentes no território. |
| `playerDoTurno` | `Player` | Jogador que está jogando no momento (referência atualizada pelo `GameManager`). |
| `borderScript` | `BorderScript` | Controla a borda do território (cor e visibilidade). |
| `territorioSelecionado` | `static TerritorioHandler` | Guarda o território atualmente selecionado (usado de forma global). |

---

## ⚙️ Métodos Principais

### **Start()**
- Obtém o componente `SpriteRenderer` do GameObject.
- Executa `FindAndStoreNeighbors()` para identificar automaticamente os territórios vizinhos com base em colisões 2D.

---

### **FindAndStoreNeighbors()**
Identifica e armazena todos os territórios que possuem colisão com este, determinando assim quais são **vizinhos** diretos.  
Essa relação é essencial para limitar ataques apenas entre territórios adjacentes.

---

### **AtualizarVisual()**
- Muda a cor do território de acordo com o jogador dono (`donoDoTerritorio.cor`).
- Caso o território não tenha dono, ele é pintado de cinza (`Color.gray`).
- Loga no console a atualização visual.

---

### **Update()**
Executado a cada frame.  
Chama `CliqueEsquerdo()` para processar interações do jogador com o mouse.

---

### **CliqueEsquerdo()**
Detecta cliques do mouse e reage de acordo com a situação:
1. **Clique em território do jogador atual:**  
   - Seleciona ou desseleciona o território.
2. **Clique em território inimigo:**  
   - Caso o jogador tenha um território selecionado e o alvo seja vizinho, inicia um ataque (`Atacar()`).

---

### **Atacar(TerritorioHandler atacante, TerritorioHandler defensor)**
Define a lógica de combate:
- O **atacante sempre vence** (implementação simplificada).
- O dono do território defensor é substituído pelo dono do atacante.
- Atualiza o visual (`AtualizarVisual()` e `borderScript`).
- Dessseleciona todos os territórios.
- Solicita ao `GameManager` a troca de turno (`GameManager.instance.TrocarTurno()`).

---

### **Selecionar()**
- Mostra a borda do território selecionado em **verde**.  
- Exibe bordas **vermelhas** nos territórios inimigos vizinhos.  
- Usa o `BorderScript` para alternar visibilidade e mudar cor das bordas.

---

### **Desselecionar()**
- Restaura a cor e visibilidade das bordas para o estado padrão (**branco**).  
- Remove destaques de territórios vizinhos.

---

### **DesselecionarTodos()**
Método estático que:
- Dessseleciona o território atualmente selecionado (se existir).
- Define `territorioSelecionado = null`.

---

## 🔁 Fluxo de Interação

1. O jogador clica em um território de sua cor → ele é **selecionado**.  
2. O jogo exibe bordas vermelhas nos **vizinhos inimigos**.  
3. O jogador clica em um desses vizinhos → ocorre um **ataque**.  
4. O território defensor muda de dono e o turno é trocado automaticamente.  

---

## 🎨 Dependências

- **`Player`** – Define o dono do território e suas cores.  
- **`BorderScript`** – Controla efeitos visuais de bordas (seleção e ataque).  
- **`GameManager`** – Usado para atualizar o jogador atual e trocar turnos.  
- **`UnityEngine.InputSystem`** – Detecta cliques de mouse (`Mouse.current.leftButton`).  

---

## 🧠 Resumo Final

O `TerritorioHandler` é o **componente interativo principal do mapa**.  
Ele une a **lógica territorial** (dono, vizinhos, ataque) à **parte visual e de interação** (seleção e cliques).  

Cada ação do jogador sobre o mapa passa obrigatoriamente por uma instância desse script.

---
