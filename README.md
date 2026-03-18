# 🎟️ Compra de Ingresso

Aplicação web para gerenciar a compra de ingressos para diferentes setores de um evento, desenvolvida como exercício prático do curso de **Lógica de Programação** da [Alura](https://www.alura.com.br/).

## 📋 Sobre o projeto

A aplicação permite selecionar o tipo de ingresso e a quantidade desejada, verificando a disponibilidade em estoque antes de confirmar a compra. O saldo de ingressos disponíveis é atualizado automaticamente após cada compra.

> O HTML e o CSS foram fornecidos pela Alura como material de apoio. O foco do exercício foi o desenvolvimento da lógica em JavaScript.

## 🚀 Funcionalidades

- Selecionar o tipo de ingresso: Pista, Cadeira Superior ou Cadeira Inferior
- Informar a quantidade desejada
- Validar se a quantidade solicitada está disponível em estoque
- Atualizar a quantidade disponível após a compra
- Validar entradas inválidas com mensagens de alerta ao usuário

## 🛠️ Tecnologias utilizadas

- HTML
- CSS
- JavaScript

## 📁 Estrutura do projeto

```
compraIngresso/
├── assets/       # Imagens e recursos da aplicação
├── js/           # Lógica em JavaScript
├── styles/       # Estilos da aplicação
└── index.html    # Página principal
```

## ▶️ Como executar

1. Clone o repositório:
```bash
git clone https://github.com/M13Guilherme/compraIngresso.git
```

2. Abra o arquivo `index.html` no navegador.

> Dica: use a extensão **Live Server** do VS Code para facilitar o desenvolvimento.

## 📚 Aprendizados

- Manipulação do DOM com `getElementById` e `textContent`
- Uso de `parseInt` para conversão de valores
- Lógica condicional com `if/else` para validação de estoque
- Validação de entradas do usuário com mensagens de alerta
- Funções separadas por responsabilidade para cada setor
