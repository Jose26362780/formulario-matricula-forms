# Formulário de Matrícula - Estrelas do Amanhã

Projeto desenvolvido durante a formação Full Stack da Rocketseat. O Estrelas do Amanhã é uma página estática de matrícula para uma escola de educação infantil, construída com HTML5 e CSS3.

## Preview

![Preview do formulário de matrícula](.github/cover.png)

## Tecnologias

- HTML5
- CSS3
- CSS Grid
- CSS Nesting
- Google Fonts

## Seções da página

- **Apresentação:** logotipo, mensagem da escola e ilustração.
- **Informações da criança:** nome, data de nascimento, sexo, informações médicas e certidão de nascimento.
- **Endereço residencial:** CEP, rua, número, cidade e estado.
- **Informações do responsável:** nome, telefone e e-mail.
- **Opções de matrícula:** seleção do turno e do esporte.
- **Termos e ações:** aceite dos termos e botões para salvar a resposta ou fazer a matrícula.

## Funcionalidades

- Organização do layout com CSS Grid e estilos aninhados.
- Formulário dividido em grupos com `fieldset` e `legend`.
- Campos de seleção para turno e atividades esportivas.
- Área de seleção de arquivo para anexar a certidão de nascimento.
- Indicação visual para validação do campo de e-mail obrigatório.
- Layout responsivo com media queries para tablet e celular.
- Estilização dos estados de foco, seleção e interação dos controles.

> O projeto contém somente a interface front-end. Não há serviço para processar ou armazenar os dados da matrícula.

## Como executar

Este projeto não possui dependências ou ferramentas de build.

1. Abra a pasta do projeto no computador.
2. Abra o arquivo `index.html` diretamente em um navegador.

Também é possível usar a extensão Live Server no VS Code para servir a página localmente.

## Estrutura do projeto

```text
formulario-matricula-forms/
├── .github/
│   └── cover.png
├── assets/
│   ├── icons/
│   ├── Illustration.svg
│   └── logo.svg
├── styles/
│   ├── fields/
│   ├── global.css
│   ├── layout.css
│   ├── forms.css
│   └── index.css
├── index.html
└── README.md
```

## Organização dos estilos

- `global.css`: reset, variáveis visuais, tipografia e estilos gerais.
- `layout.css`: estrutura principal da página e media queries responsivas.
- `forms.css`: grupos do formulário, espaçamentos e botões de ação.
- `fields/`: estilos de inputs, radios, checkbox, área de upload e botões.
- `index.css`: arquivo central que importa os módulos CSS.

## Aprendizados

Durante o desenvolvimento deste projeto foram praticados:

- Estruturação semântica de formulários HTML.
- Organização de estilos CSS por responsabilidade.
- Criação de layouts com CSS Grid.
- Uso de CSS Nesting para agrupar regras relacionadas.
- Personalização visual de campos e controles de formulário.
- Adaptação do layout para diferentes tamanhos de tela com media queries.

## Sobre mim

Engenheiro de Software e desenvolvedor apaixonado por tecnologia, com foco em desenvolvimento Full Stack. Atualmente, estudo e trabalho principalmente com JavaScript, TypeScript, Angular, React e Node.js.

## Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jose-martinez-352032222/)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:juniorjose1925@gmail.com)
[![Portfólio](https://img.shields.io/badge/Jose.Dev-0A0A03?style=for-the-badge&logo=react&logoColor=white)](https://my-portfolio-jose-martinez.netlify.app/)

Desenvolvido como desafio da Rocketseat 🚀
