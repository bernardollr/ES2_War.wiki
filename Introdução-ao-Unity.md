# 🎮 Introdução ao Unity 

## 🏗️ O que é o Unity?

O Unity é uma **game engine** - um motor de jogos que fornece todas as ferramentas necessárias para criar jogos e experiências interativas em 2D e 3D.

## 📁 Conceitos Fundamentais

### 🎯 Cena (Scene)
- É como um **palco** onde seu jogo acontece
- Cada nível, menu ou fase é uma cena diferente
- Exemplo: "Cena do Menu", "Cena do Level 1"

### 🧩 GameObject (Objeto do Jogo)
- São os **personagens, itens, cenários** do seu jogo
- Tudo no Unity é um GameObject!
- Pense como "entidades" ou "atores" no seu jogo

### ⚙️ Componentes (Components)
- São as **habilidades** dos GameObjects
- Cada GameObject pode ter múltiplos componentes
- Exemplos: 
  - `Transform` (posição, rotação, escala)
  - `SpriteRenderer` (mostra imagens 2D)
  - `Rigidbody2D` (física 2D)
  - `Script` (comportamento personalizado)

## 🖥️ Partes da Tela do Unity

### 1. **Hierarchy (Hierarquia)**
```
📁 Lista de TODOS os GameObjects na cena atual
├── Player
├── Camera
├── Inimigo1
└── Plataformas
```

### 2. **Scene View (Visualização da Cena)**
- Sua **ferramenta de construção**
- Onde você arrasta e posiciona objetos
- Use o mouse para navegar: 
  - 🖱️ Botão direito + mover = olhar ao redor
  - 🖱️ Scroll = zoom in/out

### 3. **Game View (Visualização do Jogo)**
- Como o jogador **realmente vê** o jogo
- Mostra o que a câmera principal está vendo
- Use o botão ▶️ para testar o jogo

### 4. **Inspector (Inspetor)**
- Mostra **todos os componentes** do GameObject selecionado
- Onde você **configura** e **modifica** propriedades
- É aqui que você adiciona scripts!

### 5. **Project (Projeto)**
```
📁 Assets (Seus arquivos)
├── 📁 Scripts
├── 📁 Sprites  
├── 📁 Prefabs
└── 📁 Cenas
```

## 💻 Scripts no Unity

### O que são Scripts?
- São **códigos** que dão **comportamento** aos objetos
- Escritos em **C#** (C Sharp)
- Controlam movimento, lógica, IA, etc.

### 🔧 Como adicionar um Script a um GameObject:

**Método 1: Arrastar e Soltar**
1. Crie seu script em `Assets/Scripts/`
2. Arraste o script **diretamente** para o GameObject na Hierarchy

**Método 2: Via Inspector**
1. Selecione o GameObject
2. No Inspector, clique em **"Add Component"**
3. Digite o nome do seu script
4. Selecione "New Script" ou um existente

### 📝 Estrutura Básica de um Script:

```csharp
using UnityEngine;

public class MeuScript : MonoBehaviour
{
    // Variáveis que aparecem no Inspector
    public float velocidade = 5f;
    
    // Chamado uma vez no início
    void Start()
    {
        Debug.Log("Olá, Unity!");
    }
    
    // Chamado a cada frame
    void Update()
    {
        // Movimenta o objeto
        transform.Translate(velocidade * Time.deltaTime, 0, 0);
    }
}
```

## 🎯 Dicas Importantes para Iniciantes

### ✅ Faça:
- **Salve frequentemente** (Ctrl+S)
- **Teste sempre** (botão ▶️)
- **Use nomes descritivos** para objetos e scripts
- **Organize** seus arquivos em pastas

### ❌ Evite:
- **Mover arquivos** manualmente no Explorer
- **Nomes genéricos** como "Script1", "Objeto2"
- **Esquecer** de salvar a cena

## 🔄 Fluxo de Trabalho Básico

```
1. 🎯 Criar GameObject
2. ⚙️ Adicionar Componentes  
3. 💻 Adicionar Script (se necessário)
4. 🎮 Configurar no Inspector
5. ▶️ Testar no Game View
6. 💾 Salvar Cena
```
