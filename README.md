# LD Suporte

Site institucional da **LD Suporte**, um projeto de apresentação de serviços de suporte técnico para notebooks, celulares, computadores e consoles em Camaquã e região.

## Sobre o projeto

Desenvolvi este projeto para aprender mais sobre **desenvolvimento front-end** e praticar a criação de páginas com HTML, CSS e JavaScript. Durante o desenvolvimento, trabalhei na estrutura do site, no design responsivo, na navegação para dispositivos móveis e na integração de um formulário com o WhatsApp.

O site apresenta os serviços, explica as etapas do atendimento e oferece um formulário para a pessoa descrever o equipamento e o problema. Ao enviar o formulário, uma mensagem é montada e aberta no WhatsApp.

## Recursos

- Layout responsivo para celulares, tablets e computadores.
- Identidade visual com cores neutras e estilo delicado.
- Ilustração decorativa criada com CSS, sem depender de arquivos de imagem.
- Menu de navegação adaptado para telas pequenas.
- Seções de serviços, processo de atendimento e contato.
- Formulário que prepara uma mensagem para o WhatsApp.
- Link direto para contato pelo WhatsApp.
- Ano atualizado automaticamente no rodapé.

## Tecnologias utilizadas

- **HTML5** para estruturar o conteúdo.
- **CSS3** para o visual e a adaptação a diferentes tamanhos de tela.
- **JavaScript** para o menu, o formulário de contato e o ano do rodapé.

## Estrutura dos arquivos

```text
.
├── index.html   # Conteúdo e estrutura do site
├── style.css    # Estilos, layout e responsividade
├── script.js    # Menu mobile, formulário do WhatsApp e ano do rodapé
└── README.md    # Documentação do projeto
```

## Como visualizar localmente

1. Baixe ou clone este repositório.
2. Abra a pasta do projeto.
3. Abra o arquivo `index.html` em um navegador.

O site é estático e não precisa de instalação de dependências ou processo de compilação.

## Configuração do WhatsApp

O número de destino está definido no início de `script.js`, na variável `whatsappNumber`:

```js
const whatsappNumber = "5551995861597";
```

Use o número no formato internacional, com código do país e DDD, sem espaços, sinais ou pontuação. O link direto do WhatsApp também aparece no `index.html`; atualize-o para o mesmo número se alterar o contato.

## Publicação com GitHub Pages

1. Envie os arquivos do projeto para um repositório no GitHub.
2. Abra **Settings** do repositório.
3. Acesse **Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch principal e a pasta `/ (root)` e salve.
6. Aguarde a publicação e use o endereço informado na página do GitHub Pages.

## Personalização

- Altere textos, serviços e informações de contato em `index.html`.
- Ajuste cores, espaçamentos e estilos em `style.css`.
- Atualize o número e o comportamento do formulário em `script.js`.

## Licença

Este repositório foi criado como projeto de aprendizado pessoal. Caso queira reutilizar ou adaptar o código, consulte o responsável pelo projeto.
