# WebSummit-Speakers
# Web Summit Dynamic – Oradores

## 1. Descrição do Projeto

O projeto **Web Summit Dynamic** consiste no desenvolvimento de uma listagem dinâmica de oradores, utilizando HTML, CSS e JavaScript.

O objetivo é apresentar informações sobre vários oradores fictícios, permitindo pesquisar por nome ou empresa e filtrar os resultados por área temática, sem necessidade de atualizar a página.

## 2. Objetivos

- Criar e manipular arrays em JavaScript.
- Utilizar os métodos `forEach()`, `map()` e `filter()`.
- Gerar cartões dinamicamente através do DOM.
- Implementar pesquisa em tempo real.
- Criar filtros por área temática.
- Apresentar o número de resultados encontrados.
- Evitar a duplicação de cartões.
- Gerar automaticamente as opções do seletor utilizando `Set`.
- Permitir pesquisas sem distinguir maiúsculas, minúsculas ou acentos.

## 3. Tecnologias Utilizadas

- **HTML5** – Estrutura das páginas.
- **CSS3** – Estilização e apresentação visual.
- **JavaScript** – Manipulação dos dados, cartões, pesquisas e filtros.
- **Bootstrap 5.3.3** – Componentes e organização visual.

## 4. Exercícios Desenvolvidos

### Exercício 1 – Arrays e métodos
Criação de um array com seis ou mais oradores fictícios, distribuídos por três áreas temáticas.

Utilização dos métodos:
- `forEach()` – Apresentar os nomes dos oradores.
- `map()` – Criar um array com as empresas.
- `filter()` – Selecionar os oradores da área de Inteligência Artificial.

### Exercício 2 – Cartões dinâmicos
Criação de uma função para gerar cartões automaticamente com:
- Nome do orador.
- Empresa.
- Área temática.

Utilização de `createElement()`, `textContent`, `append()` e `classList`, evitando cartões duplicados.

### Exercício 3 – Pesquisa e filtros
Implementação de:
- Campo de pesquisa por nome.
- Seletor de áreas temáticas.
- Combinação da pesquisa com os filtros.
- Contador de resultados.
- Mensagem quando não existem resultados.
- Botão para limpar os filtros.

### Exercício 4 – Desafio de autonomia
Geração automática das opções do seletor a partir dos temas existentes, utilizando `map()` e `Set`.

Adicionalmente, foi implementada a possibilidade de pesquisar por empresa e ignorar acentos.

## 5. Estrutura do Projeto

```text
WebSummitDynamic/
│
├── index.html
├── programa.html
├── oradores.html
├── contacto.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── README.md
```

## 6. Como Executar o Projeto

1. Abrir a pasta do projeto no Visual Studio Code.
2. Verificar se todos os ficheiros estão nas pastas corretas.
3. Abrir o ficheiro `index.html` no navegador.
4. Aceder à página dos oradores.
5. Experimentar a pesquisa e os filtros disponíveis.

## 7. Conclusão

Com este trabalho foi possível desenvolver conhecimentos sobre JavaScript, arrays, métodos de manipulação de dados e DOM.

Foi também possível compreender como criar conteúdos HTML dinamicamente e implementar funcionalidades de pesquisa e filtragem em tempo real, tornando o microsite Web Summit mais interativo e funcional.
