# Rede Freela

Protótipo navegável de uma plataforma que conecta **freelancers da região** a **restaurantes, hotéis, pousadas, vinícolas e espaços de eventos** do Roteiro do Vinho de São Roque (SP), para suprir a falta de mão de obra em fins de semana, feriados e temporadas de alto fluxo turístico.

Projeto acadêmico — Fatec São Roque.

## Como acessar

Abra o link do GitHub Pages indicado na seção **About** deste repositório. Não é preciso instalar nada: o protótipo roda inteiramente no navegador.

Para rodar localmente, basta abrir o arquivo `index.html` em um navegador atualizado.

## Contas de demonstração

| Perfil | E-mail | Senha |
|---|---|---|
| Freelancer | `lucas@redefreela.demo` | `123456` |
| Contratante | `mariana@redefreela.demo` | `123456` |

A janela **Entrar** também tem botões de acesso rápido para as duas contas.

> Os cadastros, propostas e mensagens são demonstrativos e ficam salvos apenas no navegador de quem acessa (localStorage). Para recomeçar, use **Restaurar dados demonstrativos** no rodapé. Não use senhas reais.

## Funcionalidades

**Contratante**
- Busca de freelancers por palavra-chave, cidade, função e disponibilidade
- Perfil completo com histórico, qualificações e avaliações
- Convite de freelancers para vagas, enviado como mensagem
- Publicação de vagas com dias, horários e faixa de diária
- Painel com as próprias vagas e as propostas recebidas (aceitar, recusar, conversar)

**Freelancer**
- Vagas abertas na região, com filtro por categoria
- Envio de propostas e acompanhamento do status
- Perfil público e vagas compatíveis com a área de atuação

**Todos**
- Cadastro em etapas com pré-visualização e consentimento LGPD
- Mensagens diretas entre freelancer e estabelecimento
- Tema claro e escuro

## Acessibilidade

Desenvolvido seguindo a **WCAG 2.1 nível AA** e a **Lei Brasileira de Inclusão (Lei 13.146/2015, art. 63)**:

- contraste mínimo de 4,5:1 nos temas claro e escuro;
- navegação completa por teclado, com foco visível e link "Pular para o conteúdo";
- campos com rótulos associados e mensagens de erro anunciadas para leitores de tela;
- layout responsivo para celular, tablet e computador;
- respeito às preferências do sistema (tema escuro e redução de animações).

## Privacidade

Consentimento obrigatório conforme a **LGPD (Lei 13.709/2018)**. Nenhum dado sai do navegador do usuário.

## Tecnologias

HTML, CSS e JavaScript puros, em um único arquivo, sem dependências.
