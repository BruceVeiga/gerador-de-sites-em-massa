# Gerador de sites para pequenos negócios

**Uma planilha de negócios locais vira um site completo para cada um, publicado e conferido no ar.** Feito para apresentar uma prévia pronta a negócios que ainda não têm site, em vez de uma proposta em texto.

> Este repositório é só a **apresentação** do projeto. O código e os sites são privados, e os negócios não foram contatados.

| | |
|---|---|
| **98** sites no ar | um por negócio, cada um com tema, cores e texto próprios |
| **100** negócios na planilha | com ramo, bairro, horário, contatos e nota no Google |
| **1** comando por site | um arquivo de dados entra, a pasta do site sai pronta |
| **98** imagens de apresentação | o site inteiro em colunas, para mandar pelo celular |
| **100** publicações no plano grátis | o teto da conta, usado até a última vaga |

**Tecnologias:** Python para gerar, HTML e CSS estáticos, Cloudflare Workers com publicação automática a cada envio ao GitHub, e captura de tela pela API do Cloudflare.

## Mapa do processo

```mermaid
flowchart LR
    P["Planilha<br/>100 negócios"] --> D["Arquivo de dados<br/>por negócio"]
    D --> G["Gerador"] --> S["Pasta do site<br/>HTML, CSS e fotos"]
    S --> GH["Envio ao GitHub"] --> W["Publicação automática<br/>só da pasta que mudou"]
    W --> C["Conferência no ar"]
    C --> IMG["Imagem do site inteiro"]
    C --> PL["Planilha atualizada<br/>com o link"]
```

## O que ele faz

| Parte | O que resolve |
|---|---|
| Dados por negócio | Nome, endereço, horário de cada dia, contatos, serviços, fotos e tema num arquivo só. |
| Tema próprio | Cores, fontes, raio e um desenho de fundo escolhido pelo ramo. Dois sites do mesmo ramo não saem iguais. |
| Horário vivo | O selo "Aberto agora" ou "Fechado agora" segue o horário real, no fuso de Brasília. |
| Botões de contato | WhatsApp com mensagem pronta, ligação, Instagram e mapa, só com os dados que existem. |
| Publicação por pasta | Cada site tem a própria publicação, que só roda quando a pasta dele muda. |
| Imagem para o celular | Uma captura do site inteiro, montada em colunas, para mostrar a prévia numa mensagem. |

## Regras que todo site segue

- **Prévia não oficial, escrita no topo.** Uma faixa diz que aquele não é o site oficial do negócio.
- **Fora dos buscadores.** Todos saem com aviso para não aparecer no Google.
- **Nada inventado.** Sem preço, sem depoimento escrito por mim e sem número que não exista. Contador animado só com número real.
- **Funciona sem JavaScript.** O conteúdo aparece mesmo sem script, e com movimento reduzido tudo fica parado e visível.
- **Sem rolagem para o lado no celular,** a partir de 375 px de largura.

## Estrutura

```mermaid
flowchart LR
    D["Dados do negócio"] --> G["Gerador em Python"]
    T["Base de estilo<br/>e movimento"] --> G
    M["Desenhos por ramo"] --> G
    G --> R["Repositório<br/>uma pasta por site"]
    R --> B["Publicação automática<br/>Cloudflare Workers"]
    B --> N["Site no ar"]
    N --> CAP["Captura de tela"] --> IMG["Imagem em colunas"]
```

## Problemas reais e como resolvi

### Fazer um site por vez não escala
**Decisão:** Separei o que muda de um negócio para outro (dados e tema) do que é igual em todos (estrutura, estilo base, movimento). Um gerador monta o site a partir dos dados.

**Resultado:** Um site novo é um arquivo de dados e um comando, e corrigir a base corrige todos.

### Cem sites não podem publicar todos a cada mudança
**Decisão:** Cada site tem a própria publicação, presa à própria pasta no repositório.

**Resultado:** Mudar um site publica só ele. Arquivos de apoio, como o leiame e a imagem, ficam fora do ar.

### O plano grátis tem limite de 100 publicações
**Decisão:** A conta foi usada até o teto. Para entrar um site novo, um que saiu da lista é retirado do ar, e a pasta dele continua guardada.

**Resultado:** Nenhum custo de hospedagem, e nada se perde ao liberar uma vaga.

### Um link não convence quem está no celular
**Decisão:** Uma captura do site inteiro na largura de um celular, montada em três ou quatro colunas, sem o script da página.

**Resultado:** O dono do negócio vê o site todo numa imagem, sem abrir nada. Oito defeitos de tela pequena apareceram nessas capturas e foram corrigidos no site.

### Dado errado num site de outra pessoa
**Decisão:** Depois de publicar, cada site é conferido contra a planilha: faixa de prévia, aviso aos buscadores, rodapé, telefones e links de contato e mapa.

**Resultado:** O que diverge vira anotação no leiame da pasta e na planilha, em vez de ir para o ar calado.

## Estado atual

- **98 sites no ar como prévia**, todos conferidos.
- **Nenhum negócio foi contatado.** As prévias existem para a primeira conversa.
- O site só vira oficial depois que o dono aceita, com domínio próprio.

<details>
<summary>Como os números foram contados</summary>

- **98 sites:** publicações conferidas no ar, uma por pasta do repositório.
- **100 negócios:** linhas da planilha de prospecção.
- **98 imagens:** capturas montadas, uma por site no ar.
- **100 publicações:** limite do plano grátis da conta, ocupado por inteiro.

</details>

## Sobre o código

O código é privado, e os sites são de negócios reais que ainda não foram procurados. Por isso não há nomes, links nem imagens dos sites aqui. Mostro o gerador e um site de exemplo em conversa.
