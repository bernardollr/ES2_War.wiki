# 🧍 Player

**Localização:** `Assets/Scripts/Player/Player.cs`  
**Responsável por:** Representar cada jogador do jogo, armazenando seu nome, cor e nome formatado para exibição na interface.

---

## 🧩 Visão Geral

A classe `Player` define a estrutura básica de um **jogador**.  
Ela guarda as informações principais de cada participante e fornece uma forma prática de exibir seu nome com cor personalizada na interface (como no texto de turno mostrado pelo `GameManager`).

Por ser **serializável**, suas instâncias podem ser visualizadas e configuradas no **Inspector do Unity**.

---

## 🧱 Atributos Principais

| Variável | Tipo | Descrição |
|-----------|------|-----------|
| `nome` | `string` | Nome do jogador (exemplo: `"Jogador 1"`). |
| `cor` | `Color` | Cor associada ao jogador (exemplo: `Color.blue` ou `Color.red`). |

---

## ⚙️ Construtor

```csharp
public Player(string nome, Color cor)
```

---

## 👤 Classe Player

Cria um novo jogador com nome e cor definidos.

```csharp
Player jogador1 = new Player("Jogador 1", Color.blue);
Player jogador2 = new Player("Jogador 2", Color.red);
```
---

## 🧾 Propriedades

**nomeColorido**

```csharp
public string nomeColorido
```

Retorna o nome do jogador formatado em rich text, com a cor correspondente para exibição na UI (como em componentes TextMeshProUGUI).

Funcionamento:

    Converte a cor (Color) do jogador em um código hexadecimal (#RRGGBB)

    Substitui o nome pela versão colorida ("Azul" ou "Vermelho") caso corresponda às cores padrão

    Retorna o nome formatado dentro de uma tag <color> compatível com o TextMeshPro

Exemplo de Saída:

    Jogador 1 (azul): <color=#0000FF>Azul</color>

    Jogador 2 (vermelho): <color=#FF0000>Vermelho</color>

Exemplo de Uso:

```csharp
turnoText.text = "Turno do: " + jogadorAtual.nomeColorido;
```

---

## 🧠 Resumo Final

O Player é uma classe simples e essencial para o sistema de turnos.
Ela armazena informações básicas sobre cada jogador e fornece uma maneira elegante de exibir seus nomes coloridos na interface.

---

## 🧩 Relações:

    Usado pelo GameManager para identificar o jogador atual e alternar turnos

    Referenciado em TerritorioHandler para determinar o dono de cada território