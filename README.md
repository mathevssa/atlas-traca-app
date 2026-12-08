# Atlas · Traça

A especificação do Traça, um app de iOS para ler e ouvir os livros do próprio usuário. Primeiro os objetos, depois os fluxos. Quem aprova é o Matheus. O Atlas segue a Metodologia Atlas: os objetos e suas regras vêm antes das jornadas, e o texto descreve o produto como ele é agora, enquanto o histórico fica nos commits.

| | |
|---|---|
| **Fontes** | Decisões do Matheus, registradas neste repositório. A hierarquia está na [Constituição](constituicao.md). |
| **Design** | [Canvas do Traça](https://claude.ai/artifact/Wf6LhNjyW8UGYz895H35JL): marca e design system na primeira página, as 55 telas da V1 na página "App V1". Aprovado em 10/11/2026. |
| **Versão atual** | `v1.0` · 10/11/2026 · V1 completa e aprovada: Constituição, marca, objetos, fluxos e design |

## Base

- [Constituição](constituicao.md) · o que o produto é, para quem, os princípios e a hierarquia das fontes.
- Visão geral · escrita por último, quando houver três ou mais fluxos.
- [Objetos](objetos/README.md) · as coisas do app e suas regras: Livro, Narração, Assinatura e Conta.
- [Fluxos](fluxos/README.md) · o caminho do leitor, do primeiro livro à conta.

## Medida e marca

- [Métricas e eventos da jornada](metricas.md) · o que medimos e para quê.
- [Guia de marca](marca.md) · nome, cores, tipografia e ícone.

## Documentos legais

- [Política de Privacidade](legal/politica-de-privacidade.md) · os dados que o Traça usa, para quê e os direitos do leitor. Rascunho, em revisão jurídica.
- [Termos de Uso](legal/termos-de-uso.md) · o acordo com o leitor: livros importados, voz, teste e assinatura. Rascunho, em revisão jurídica.

Os dois ficam publicados em páginas do GitHub, abertas pelos links Termos e Privacidade da tela **Assinar**. Idade mínima: 18 anos. Decidido pelo Matheus em 08/12/2026.

## Pendências da entrega

O que fica para resolver durante o desenvolvimento e antes de publicar na App Store. Quem desenvolve é o Claude, e cada item volta para o Matheus quando precisar de decisão.

| Pendência | Quando | Dono |
|---|---|---|
| Definir o painel administrativo: quem acessa, o que mostra (por exemplo, as horas geradas de [Métricas](metricas.md)) e se ele também gerencia as assinaturas. | Fase de conta e assinatura | Matheus |
| Trocar os nomes de voz de exemplo (Clara, Davi, Helena, Rafael) por Beatriz e Rafael, as vozes da Canora, no canvas. No app já estão. | Antes da conferência das telas | Claude |
| Trocar os logos de referência pelos componentes oficiais: o botão nativo de Entrar com a Apple e o asset oficial do Google. | No desenvolvimento do login | Claude |
| Gerar a narração do livro de amostra, *Vidas Secas*, nas duas vozes, Beatriz e Rafael. | Com o servidor de voz pronto | Claude |
| Crédito da Canora na tela **Conta**: a licença Apache 2.0 pede que o app leve o aviso dos autores (EmpirioLabs, a partir do Kokoro-82M da hexgrad). | Antes da publicação | Claude propõe o texto, Matheus aprova |
| Estudar a Canora rodando dentro do iPhone, sem servidor. Falta uma conversão de pronúncia própria: a do modelo usa o programa espeak-ng, de licença GPL, que não pode ir dentro de um app da App Store. | Depois da V1 | Claude |
| Baixar o custo da voz, hoje perto de R$ 1 por hora ouvida: uma máquina ligada o tempo todo quando houver assinantes, que cobra menos por segundo, ou uma versão mais leve do programa que roda o modelo. | Quando houver assinantes | Claude propõe, Matheus decide |
| Publicar só na App Store do Brasil: marcar apenas o Brasil na disponibilidade do App Store Connect. Decidido pelo Matheus em 08/12/2026, porque o app é todo em português do Brasil e *Vidas Secas* tem direito autoral nos EUA até 2034. | Ao cadastrar o app na App Store | Claude |
| Conferir na App Store se a faixa de R$ 429,90 existe para o Plano anual; se não, usar R$ 399,90. | Ao cadastrar os produtos na App Store | Claude |
| Abrir a conta de desenvolvedor da Apple como pessoa física, em nome do Matheus, que aparece como vendedor na App Store. Decidido pelo Matheus em 11/11/2026. | Antes da fase de conta e assinatura: o login com a Apple, as compras de teste e o TestFlight dependem dela | Matheus |
| Conversar com um contador sobre abrir um CNPJ (ME) e migrar a conta da Apple para a empresa antes de a receita crescer. | Antes de a receita crescer | Matheus |
| Consulta jurídica sobre direito autoral (converter o livro do usuário em áudio e guardar o arquivo no servidor do Traça) e LGPD (texto do livro enviado ao servidor de voz do Traça). | Antes da publicação | Matheus |
| Levar a Política de Privacidade e os Termos de Uso (rascunho 0.1) à consulta jurídica e preencher o que está entre colchetes: responsável, CNPJ, endereço, e-mail de contato e encarregado de dados. | Antes da publicação | Matheus |
| Definir o serviço que guarda as contas e os livros, e escrever o nome e o local dele na Política de Privacidade. | Na fase de conta e assinatura | Claude propõe, Matheus decide |
| Guardar os registros de acesso do servidor por 6 meses, como a Política de Privacidade promete (o Google guarda 30 dias por padrão). | Antes da publicação | Claude |
| Levar os fluxos de Desenhado para Pronto p/ dev, conferindo cada tela contra as regras do fluxo. | Antes de programar cada fluxo | Claude |

