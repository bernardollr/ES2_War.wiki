# 🐛 EventSystemDebugger.cs

## 📍 Localização
`Assets/Scripts/Debug/EventSystemDebugger.cs`

## 🎯 Descrição
Este script serve como uma ferramenta de debug para monitorar e diagnosticar o funcionamento do EventSystem da Unity, verificando quais objetos UI estão sendo detectados sob o cursor do mouse.

## ⚡ Funcionalidades

### 1. **🔍 Verificação do EventSystem**
- Verifica se existe um EventSystem ativo na cena
- Loga erro se não encontrar, com instruções para adicionar

### 2. **🖱️ Detecção de Mouse**
- Verifica se há um mouse presente (útil para builds mobile)
- Usa o **Novo Input System** para obter a posição do mouse

### 3. **🎯 Raycast de UI**
- Cria `PointerEventData` com a posição atual do mouse
- Executa `RaycastAll` para detectar todos os objetos UI sob o cursor
- Analisa e poderia logar os resultados (atualmente comentado)

## 🔧 Dependências
| Namespace | Uso |
|-----------|-----|
| `UnityEngine.EventSystems` | Controle do EventSystem e Raycast |
| `UnityEngine.InputSystem` | **NOVO** - Acesso à posição do mouse |
| `System.Collections.Generic` | Listas para armazenar resultados |

## 🛠️ Configuração Necessária

### ✅ Pré-requisitos
```csharp
// No Package Manager:
// - Input System Package instalado
// - EventSystem na cena (GameObject > UI > Event System)
```

### ⚠️ Possíveis Erros
- **"CENA SEM EVENTSYSTEM"**: Adicione um EventSystem à cena
- **Erros de compilação**: Certifique-se que o Input System está instalado

## 💡 Casos de Uso
- **Debug de UI** quando cliques não funcionam como esperado
- **Verificar hierarquia** de elementos UI sob o mouse
- **Desenvolvimento multiplataforma** para verificar input

## 🎮 Como Usar
1. Anexe este script a qualquer GameObject na cena
2. Execute o jogo e mova o mouse sobre elementos UI
3. Verifique o Console para ver o que está sendo detectado

## 🔄 Fluxo do Script
```
Update() → Verifica EventSystem → Verifica Mouse → 
Cria PointerData → Executa Raycast → Analisa Resultados
```

Uma ferramenta essencial para debug de interfaces no Unity! 🔧✨