# Prumo

**Ferramenta própria de apoio ao trabalho de QA e engenharia, usada no meu fluxo diário.**

[Voltar ao perfil](../README.md) · [Método Brainwork](brainwork.md)

## O problema

Uma demanda costuma distribuir contexto, critérios, casos, bugs e resultados entre notas, repositórios e conversas. Coordenar automação com agentes acrescenta outra necessidade: preservar o contexto e conferir o que foi realmente executado.

Desenvolvo o Prumo para operar esse fluxo em um painel local, mantendo o conhecimento em arquivos versionados e a automação em seu próprio repositório.

## Como a solução se organiza

```mermaid
flowchart LR
    P[Pessoa responsável] --> U[Prumo: painel e CLI]
    U <--> V[Brainwork: vault do produto]
    U --> M[Maestro: pedidos a agentes]
    M --> T[Checkout de automação]
    U --> T
    T --> E[Resultados e evidências]
    E --> U
    U --> R[Revisão e validação]
```

O servidor usa Python e sua biblioteca padrão. A interface usa HTML, CSS e JavaScript. Markdown e Git mantêm os registros do vault; a execução dos testes depende da suíte Playwright vinculada ao projeto. O painel funciona em loopback, com arquivos locais.

## Exemplo genérico de uso

1. Organizar uma demanda de alteração de cadastro, reunindo referências, critérios de aceite e casos de teste.
2. Preparar um pedido de automação com escopo e instruções do produto; encaminhá-lo a um agente pelo Maestro.
3. Acompanhar o teste no checkout correspondente, executar a suíte e consultar resultados.
4. Revisar falhas e registrar evidências, mantendo o vínculo com os casos e as notas do produto.

Esse exemplo é ilustrativo. Não reproduz demanda, dado, imagem ou resultado de cliente.

## Decisões de engenharia

| Decisão | Consequência prática |
| --- | --- |
| Separar ferramenta, vault e suíte de testes | Evoluir o Prumo sem misturar código genérico e contexto de cada produto |
| Manter conhecimento em Markdown e Git | Inspecionar alterações e preservar histórico fora da conversa com o agente |
| Compartilhar regras entre painel e executores | Reduzir divergências entre a interface e os comandos |
| Delimitar pedidos aos agentes | Tornar escopo, artefatos e critérios de entrega revisáveis |
| Separar execução de aprovação | Um comando bem-sucedido ou um teste sintético não substitui validação funcional |

## Minha atuação e estado

Concepção e evolução do produto, organização do método, definição dos fluxos, desenvolvimento assistido por IA e revisão das entregas. A implementação reúne módulos de regras, integração com vaults, setup por projeto e acompanhamento de automação.

O projeto está em evolução e uso no meu ambiente. O repositório permanece privado; esta página apresenta apenas a estrutura e decisões que podem ser divulgadas. Não representa oferta comercial, adoção por terceiros ou certificação permanente de qualidade.
