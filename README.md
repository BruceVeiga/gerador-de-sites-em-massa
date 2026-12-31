# Sites para pequenos negócios: da prévia ao cliente mensal

**Uma agência de uma pessoa só, montada como produto: a IA monta a lista de negócios a procurar, cada um ganha um site pronto, e um quadro de vendas leva cada negócio do primeiro contato ao cliente mensal.** Em vez de mandar uma proposta em texto, o dono do negócio recebe o próprio site já no ar.

> Este repositório é só a **apresentação** do projeto. O código, os sites e os dados são privados, e os negócios não foram contatados.

| | |
|---|---|
| **98** sites no ar como prévia | de 100 negócios na lista de prospecção, um por negócio, cada um com tema, cores e texto próprios |
| **100** negócios na lista de prospecção | montada com IA a partir de ramos e bairros escolhidos |
| **21** colunas por negócio | de contatos e nota no Google à mensagem de abordagem própria |
| **1** comando por site | um arquivo de dados entra, a pasta do site sai pronta |
| **98** imagens de apresentação | o site inteiro em colunas, para mandar pelo celular |
| **8** etapas no funil de vendas | de "a contatar" a "cliente mensal", mais "não quer ou parou" |
| **14** passos marcados por cliente | da primeira ligação à ficha do Google pronta |

**Tecnologias:** Python para gerar os sites, HTML e CSS estáticos, Cloudflare Workers com publicação automática a cada envio ao GitHub, página de controle com banco próprio, Cloudflare Pages com função no servidor e banco D1 para o briefing, consulta de domínio no Registro.br e captura de tela pela API do Cloudflare.

## Mapa do processo

```mermaid
flowchart LR
    RB["Ramos e bairros<br/>escolhidos"] --> IA["Pesquisa com IA"] --> PL["Lista de prospecção"]
    PL --> G["Gerador"] --> S["Site no ar<br/>como prévia"]
    S --> IMG["Imagem do<br/>site inteiro"]
    PL --> Q["Quadro de vendas"]
    IMG --> Q
    Q --> SIM["Pediu o sim<br/>mandou a prévia"] --> PR["Proposta"]
    PR --> F["Fechou"] --> B["Briefing por link"]
    B --> PD["Em produção"] --> C["Cliente mensal"] --> CB["Cobrança do mês"]
    Q -.->|não quer| R["Prévia sai do ar"]
```

## As três partes

```mermaid
flowchart LR
    subgraph LIS["Lista de prospecção"]
        direction TB
        RB["Ramos e bairros"] --> PQ["Pesquisa com IA"] --> PL["Planilha com 21 colunas"]
    end
    subgraph GER["Gerador de sites"]
        direction TB
        D["Dados por negócio"] --> GE["Gerador em Python"] --> PA["Pasta do site"] --> PB["Publicação automática"]
    end
    subgraph VEN["Controle de vendas"]
        direction TB
        H["Hoje"] --- QU["Quadro"] --- N["Números"]
        BR["Formulário de briefing"]
    end
    PL --> GER
    PB --> VEN
    BR --> QU
```

## O que ele faz

| Parte | O que resolve |
|---|---|
| Lista de prospecção | A partir dos ramos e dos bairros escolhidos, a IA procura negócios sem site funcional e preenche, para cada um, endereço, telefone e tipo, Instagram, nota e avaliações no Google, situação do site, canal sugerido e uma mensagem de abordagem própria. |
| Dados por negócio | Nome, endereço, horário de cada dia, contatos, serviços, fotos e tema num arquivo só. |
| Tema próprio | Cores, fontes, raio e um desenho de fundo escolhido pelo ramo. Dois sites do mesmo ramo não saem iguais. |
| Horário vivo | O selo "Aberto agora" ou "Fechado agora" segue o horário real, no fuso de Brasília. |
| Publicação por pasta | Cada site tem a própria publicação, que só roda quando a pasta dele muda. |
| Imagem para o celular | Uma captura do site inteiro, montada em colunas, para mostrar a prévia numa mensagem. |
| Hoje | O que precisa de ação no dia: retornos marcados, propostas sem resposta e pagamentos para cuidar. |
| Quadro | As empresas por etapa, com um cartão para cada uma. |
| Mensagens prontas | Primeira mensagem, mensagem depois do sim e proposta. Abre o WhatsApp com o texto; quem envia é a pessoa. |
| Proposta | Três serviços para marcar (site, ficha do Google, posts), valor calculado e texto pronto. Preços e texto mudam num lugar só. |
| Briefing por link | O cliente preenche os dados do site e do contrato pelo celular, com consulta de domínio .br. Um botão traz as respostas para o cartão. |
| Cobrança | Mensalidade, vencimento e aviso de quem está em atraso. |
| Retirar prévia | Para quem disse não, a prévia sai do ar em dois toques, e o cartão guarda quando saiu. |

## Regras que todo site segue

- **Prévia não oficial, escrita no topo.** Uma faixa diz que aquele não é o site oficial do negócio.
- **Fora dos buscadores** enquanto for prévia.
- **Nada inventado.** Sem preço, sem depoimento escrito por mim e sem número que não exista.
- **Funciona sem JavaScript.** O conteúdo aparece mesmo sem script, e com movimento reduzido tudo fica parado.
- **Sem rolagem para o lado no celular,** a partir de 375 px de largura.

## Problemas reais e como resolvi

### Achar negócio sem site, um por um, toma o dia
**Decisão:** A lista é montada numa pesquisa com IA conduzida passo a passo: escolho os ramos e os bairros, a IA procura no Google e no Instagram, descarta quem já tem site funcional e anota o que não conseguiu confirmar.

**Resultado:** 100 negócios na lista, 98 com prévia no ar, com contato, situação do site e mensagem de abordagem própria, e cada dúvida marcada na coluna de notas em vez de ir errada para a conversa.

### Fazer um site por vez não escala
**Decisão:** Separei o que muda de um negócio para outro (dados e tema) do que é igual em todos (estrutura, estilo base, movimento). Um gerador monta o site a partir dos dados.

**Resultado:** Um site novo é um arquivo de dados e um comando, e corrigir a base corrige todos.

### Cem sites não podem publicar todos a cada mudança
**Decisão:** Cada site tem a própria publicação, presa à própria pasta no repositório.

**Resultado:** Mudar um site publica só ele, e o plano grátis foi usado até o limite de 100 publicações sem custo de hospedagem.

### Um link não convence quem está no celular
**Decisão:** Uma captura do site inteiro na largura de um celular, montada em três ou quatro colunas.

**Resultado:** O dono do negócio vê o site todo numa imagem. Oito defeitos de tela pequena apareceram nessas capturas e foram corrigidos no site.

### Uma planilha não diz o que fazer hoje
**Decisão:** Cada cartão tem a próxima ação e a data dela. A tela Hoje junta tudo que vence no dia.

**Resultado:** O dia começa pela lista do que fazer, não pela planilha inteira.

### O dado do cliente chegava solto pelo WhatsApp
**Decisão:** Um formulário por cliente, num link com código único, que grava num banco separado do controle. Não existe rota pública de leitura das respostas.

**Resultado:** Os dados do contrato e do site chegam completos, e um botão põe tudo no cartão certo.

### Mensagem automática no WhatsApp quebra as regras e afasta o cliente
**Decisão:** O sistema prepara o texto e abre o WhatsApp com ele, mas não envia nada sozinho.

**Resultado:** A pessoa confere e manda cada mensagem, e o controle registra o passo.

## Qualidade

- **Cada site é conferido no ar contra a planilha:** faixa de prévia, aviso aos buscadores, rodapé, telefones e links de contato e mapa.
- **O controle é testado em simulação a cada mudança,** com banco de mentira.
- **Nada sai do sistema sem uma pessoa.** Mensagens, retirada de prévia e cobrança dependem de um toque.

## Estado atual

- **98 prévias no ar e o funil pronto para o primeiro contato.**
- **Nenhum negócio foi contatado ainda.** O pagamento automático não está ligado, e o contrato em PDF fica para depois.

<details>
<summary>Como os números foram contados</summary>

- **98 sites e 98 imagens:** publicações conferidas no ar e capturas montadas, uma por pasta do repositório.
- **100 negócios e 21 colunas:** linhas e colunas da planilha de prospecção, 98 deles com prévia no ar.
- **8 etapas:** situações do funil no código do controle.
- **14 passos:** marcações do checklist de cada cliente.

</details>

## Sobre o código

O código é privado, e os sites são de negócios reais que ainda não foram procurados. Por isso não há nomes, links nem imagens dos sites aqui. Mostro o gerador e o controle em conversa.
