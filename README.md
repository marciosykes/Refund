# Refund - Sistema de Solicitação de Reembolso

Uma aplicação web intuitiva e responsiva para gerir solicitações de reembolso de despesas. Permite aos utilizadores adicionar despesas categorizadas, visualizar uma lista dinâmica e calcular automaticamente o valor total a ser reembolsado.

## 🚀 Funcionalidades

* **Registo de Despesas:** Formulário para adicionar novas despesas com Nome, Categoria (Alimentação, Hospedagem, Serviços, Transporte, Outros) e Valor.
* **Formatação Monetária em Tempo Real:** O campo de valor formata os números automaticamente para o padrão da moeda brasileira (BRL) à medida que o utilizador digita.
* **Gestão Dinâmica:** As despesas são adicionadas a uma lista no ecrã sem necessidade de recarregar a página.
* **Cálculo Automático:** O sistema atualiza o valor total das despesas submetidas sempre que um novo item é adicionado ou removido.
* **Remoção de Itens:** É possível eliminar despesas individuais da lista através do ícone de lixeira, com recálculo automático do total.
* **Design Responsivo:** A interface adapta-se a diferentes tamanhos de ecrã (desktops, tablets e smartphones).

## 🛠️ Tecnologias Utilizadas

* **HTML5:** Estrutura semântica da aplicação.
* **CSS3:** Estilização limpa e moderna, utilizando Flexbox para o layout e Media Queries para garantir a responsividade.
* **JavaScript (Vanilla):** * Manipulação do DOM para criação e remoção dinâmica de elementos (`createElement`, `append`, `remove`).
  * Tratamento de eventos (`oninput`, `onsubmit`, `addEventListener`).
  * Formatação de dados (`toLocaleString` e Expressões Regulares - Regex).
  * Lógica de cálculo matemático iterando sobre os itens da lista.

## 📁 Estrutura de Ficheiros

* `index.html`: Ficheiro principal que contém a marcação e estrutura da página.
* `styles.css`: Ficha de estilos com a paleta de cores, layout e media queries.
* `script.js`: Lógica de negócio, validação de inputs e manipulação de elementos visuais.
* `img/`: Diretório contendo as imagens e ícones SVG (logótipo e categorias).

## 💻 Como Executar o Projeto

1. Faça o clone deste repositório para a sua máquina local ou descarregue o código-fonte.
2. Navegue até à pasta do projeto (`refund`).
3. Abra o ficheiro `index.html` no seu navegador web (browser) preferido.
4. Comece a adicionar as suas despesas para testar o cálculo e a formatação!

---
*Projeto desenvolvido para aprimorar as capacidades de manipulação do DOM e estruturação de layouts responsivos com CSS.*