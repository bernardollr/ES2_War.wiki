# 🎮 MainMenu.cs

## 📍 Localização
`Assets/Scripts/UI/MainMenu.cs`

## 📝 Descrição
Este script gerencia as funcionalidades principais do menu inicial do jogo, permitindo navegar para a cena do jogo ou sair da aplicação.

## ⚡ Funcionalidades

### 1. **🚀 Carregar Nível (LoadLevel)**
- Método público que carrega a cena do jogo de forma assíncrona
- Utiliza `SceneManager.LoadSceneAsync(1)` para carregar a cena com índice 1

### 2. **❌ Sair do Jogo (Quit)**
- Método público que fecha a aplicação
- Utiliza `Application.Quit()` para encerrar o jogo

## 🗂️ Tabela de Índices de Cenas

| Índice | Cena | Descrição |
|--------|------|-----------|
| 🏠 **0** | Menu Principal | Tela inicial do jogo com opções |
| 🎯 **1** | Jogo | Cena principal com a gameplay |
| 🏆 **2** | Cena Final | Tela de final/creditos do jogo |

## 🔧 Dependências
- **UnityEngine.SceneManagement**: Namespace necessário para gerenciamento de cenas
- **SceneManager**: Classe do Unity para controle de cenas
- **Application**: Classe do Unity para controle da aplicação

## 💡 Uso Típico
- Anexado a um GameObject no menu principal (ex: Canvas)
- Conectado a botões UI através do componente Button → OnClick()
- Botão "Jogar" chama `LoadLevel()` → Carrega cena 1 (Jogo)

## 🎯 Configuração na UI
```csharp
// No Inspector do Button:
// - Drag do GameObject com MainMenu
// - Selecionar: MainMenu.LoadLevel() ou MainMenu.Quit()
```

## ⚠️ Observações Importantes
- Certifique-se que o **Build Settings** contenha as cenas na ordem correta da tabela
- O método `Quit()` não funciona no Editor - apenas em builds standalone

Um script essencial para qualquer jogo com sistema de menus! 🎊