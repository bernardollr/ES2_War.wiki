# 🎯 BorderScript.cs

## 📍 Localização
`Assets/Scripts/UI/BorderScript.cs`

## 📝 Descrição
Este script controla a visualização de bordas em elementos de UI no Unity, permitindo alternar a visibilidade e alterar cores dinamicamente.

## ⚡ Funcionalidades

### 1. **🚀 Inicialização (Start)**
- Verifica se o `SpriteRenderer` está atribuído e o obtém automaticamente se necessário
- Define a cor padrão como branco
- Desativa a renderização inicialmente (`enabled = false`)

### 2. **👁️ Alternar Visibilidade (AlternaVisibilidade)**
- Método público que alterna entre mostrar e esconder a borda
- Usa o operador `!` para inverter o estado atual

### 3. **🎨 Mudança de Cor (MudarCor)**
- Método público que permite alterar a cor da borda em tempo de execução
- Recebe um parâmetro `Color` do Unity
- Verifica se o `SpriteRenderer` existe antes de aplicar a mudança

## 🔧 Componentes Utilizados
- **SpriteRenderer**: Componente do Unity para renderizar sprites 2D
- **Color**: Estrutura do Unity para representar cores RGBA

## 💡 Uso Típico
- Anexado a objetos GameObject que possuem componente SpriteRenderer
- Pode ser chamado por outros scripts para controlar a aparência das bordas
- Útil para highlight, seleção ou feedback visual em elementos de UI

## 🎮 Exemplo de Chamada
```csharp
// Alternar visibilidade
borderScript.AlternaVisibilidade();

// Mudar cor para vermelho
borderScript.MudarCor(Color.red);
```

Este script é particularmente útil para sistemas de seleção ou destaque em interfaces de usuário. 🎊