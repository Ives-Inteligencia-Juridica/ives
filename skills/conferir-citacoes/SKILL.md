---
name: conferir-citacoes
description: Confira as citações de jurisprudência de uma peça, sentença, parecer ou trecho colado — da própria advogada ou da outra parte — contra os julgados do Ives, citação por citação. Use quando pedirem para conferir, checar ou validar julgados citados, ou ao revisar uma peça antes de protocolar.
---

# Conferir citações

O trabalho: dizer, para cada julgado citado, se ele está no acervo, se os dados batem e se o trecho entre aspas está no
texto. É o uso na peça da outra parte (o que ela cita existe e diz isso?), na sentença, no modelo antigo do escritório e
na revisão final da própria peça, em que relator e data de julgados parecidos se trocam.

Ferramentas: `conferir_citacoes`, `ler_julgado`, `buscar_julgados`, `ler_lei` e `consultar_catalogo`, e `criar_pesquisa` e `listar_pesquisas` (o prefixo varia por host).

## 1. Extraia as citações

Leia o texto inteiro e liste cada referência a julgado, súmula ou tema, uma por linha, com o que a peça afirma dela:

- tribunal e número (`REsp 1.234.567/SP`, `AgInt no AREsp 2.004.684/SP`, `AC 1001234-56.2021.8.26.0100`),
  relator, data de julgamento ou de publicação (diga qual, se a peça disser);
- o trecho entre aspas, se houver;
- a proposição que a peça apoia nela, em uma linha.

Não corrija nada nesta fase. Citação repetida conta uma vez. Se forem muitas, diga quantas são e comece pelas que
sustentam o pedido principal.

## 2. Passe-as por `conferir_citacoes`

Antes do primeiro lote, `criar_pesquisa` com o que se confere ("Citações da contestação do caso X"), ou a pesquisa que a
pessoa indicar, por `listar_pesquisas`. Todo lote e toda leitura levam o id dela em `pesquisa`.

Em lotes de até 20, cada citação com os campos que a peça dá: `processo` (obrigatório), `tribunal`, `relator`,
`data_julgamento`, `data_publicacao`, `data` (a que a peça não rotula), `trecho`. O incidente ("AgInt no", "EDcl no") não
entra no `processo`: o número localiza o processo, e o trecho ou a data escolhe o julgado dentro dele. Data que a peça
não diz se é de julgamento ou de publicação: mande em `data`.
Súmula, tema, OJ e IRDR não vão a `conferir_citacoes`: vão a `consultar_precedentes` com `referencias` (até 20, com o
tribunal no texto: `"Súmula 603/STJ"`, `"Tema 1.000/STJ"`). Ali vêm a `tese` (o enunciado, na súmula), a situação e as
suspensões como a fonte as publica; o trecho que a peça transcreve se compara com a `tese`, texto contra texto. A lei se
confere com `ler_lei`, na data do fato.

A resposta, por citação, tem `status`:
- **`achou`**: o processo está no acervo e um julgado foi fixado (`fixado_por`: `unico`, `trecho` ou `data`); vêm o
  `julgado` (id, `referencia` pronta, `leitor`) e os `campos`, cada um com um `veredicto`:
  - `confere` e `diverge`: só para o tribunal e as datas que a fonte declara; `diverge` traz o valor em `declarado`.
  - `esta_no_texto` e `nao_esta_no_texto`: o trecho, a data sem rótulo e o relator procurados no texto do julgado, exatos
    (só a formatação varia: espaços, caixa, aspas, hífens, datas por extenso); o trecho traz o `contexto`, as palavras vizinhas.
  - `conferir_no_texto`: o banco não estabeleceu (a fonte não declara aquela data para o julgado; o nome do relator não
    aparece). Não é divergência: leia o julgado. O relator nunca diverge: o nome no texto não diz o papel de quem o tem.
  - `integral: false` no resultado: a fonte só deu a ementa; trecho ou nome fora dela não está no que temos.
- **`ambiguo`**: mais de um julgado do processo serve e nada o fixou; `julgados` os lista (com `referencia` e `leitor`),
  os mais recentes primeiro, até 10, e `mais` conta os que ficaram fora: para chegar neles, repita com a data do julgado.
  Leia e escolha pelo que a peça afirma. Sem julgado fixado, nenhuma data diverge.
- **`numero_invalido`**: o dígito verificador do CNJ não fecha: erro de digitação da citação, não do acervo.
- **`falta_o_tribunal`**: o número não diz de que corte é. Tire o tribunal do texto e confira de novo; se o texto não diz, a citação está incompleta.
- **`nao_esta_no_acervo`**: com o `acervo` do tribunal (o período servido e quantos julgados ele tem no ano citado).
  Se a resposta pedir o tribunal, repita com ele. Não achar não diz nada sobre a citação quando a data fica fora do
  período ou antes do `desde` do `acervo` (o dia em que o acervo do tribunal começa; o `aviso` o diz): classifique como
  "Fora da cobertura", nunca como suspeita.

Na resposta compactada (`aviso`), o `leitor` pode faltar; `ler_julgado` o dá. O veredicto vem de todas; se o aviso diz que o contexto
do trecho de algumas não coube, confira essas de novo, noutra chamada, antes de usar o veredicto.

Citação sem número, só com trecho: `buscar_julgados` no tribunal citado com termos distintivos da ementa transcrita e
`periodo` em volta da data. Termo parecido em outro processo não é o julgado citado.

## 3. Confira o conteúdo

`conferir_citacoes` confere o dado e a letra; o sentido é seu. Com o julgado achado, leia-o inteiro (`ler_julgado` pelo id):

- **A proposição**: o julgado decide o que a peça diz
  que ele decide? A passagem é fundamento adotado, não alegação de parte, transcrição de outro julgado ou voto
  vencido? O resultado foi o mesmo (provido, desprovido, parcialmente)?
- **De quem é a frase**: a que está numa ementa transcrita no voto é do julgado transcrito. Se a peça a dá como de quem a transcreve,
  diverge. Vale também para o que você escreve: atribua ao julgado transcrito (ache-o com `conferir_citacoes` e leia-o) ou diga
  "citado no" e o que você leu. Nas razões da parte, a citação é da parte, não do tribunal.
- **O peso**: o tribunal conheceu e decidiu o mérito, ou não conheceu (reexame de prova, falta de
  prequestionamento)? Agravo que não conhece não sustenta a tese, e citá-lo como se sustentasse é divergência.
  Diga o desfecho com a palavra do dispositivo: negar provimento ao agravo interno não é "não conhecer", mesmo quando a razão é um óbice.
- **Súmula ou tema**: `consultar_precedentes` diz se consta no cadastro (`achou`, ou `nao_consta_no_cadastro` com o dia
  da cópia, `cadastro_em`, que não prova inexistência), a `tese`, a `situacao_fonte` com `situacao_desde` e as
  `suspensoes`. A peça que cita como vigente o que a fonte dá por cancelado, revisado ou superado diverge; a que cita tema
  com suspensão leva o fato ao lado: âmbito, início, alcance literal e ato, e o dia do cadastro
  (`suspensao_acompanhada_ate`). Sem `fim`, é sem ato de fim, nunca suspensão vigente. Número sem tribunal é erro de entrada: repita com o tribunal.

## 4. Entregue um quadro

Uma linha por citação, numerada, e uma situação só para cada uma, nesta ordem de gravidade: as que têm problema vêm primeiro. "Diverge" pede que o texto contrarie o que a peça **diz**: o
julgado que confere e serve pouco (outro tipo de caso, fundamento lateral, peso menor) é "Confere", com a ressalva ao lado. Ao
transcrever, entre aspas só o que foi copiado, letra por letra; mudou uma palavra, ainda que pela concordância, tire as aspas.

| Situação | Quando |
|---|---|
| **Diverge** | Achou, e uma data (`diverge`), o trecho (`nao_esta_no_texto`), a proposição ou o peso não bate. Diga o que a peça diz e o que o julgado diz. `conferir_no_texto` não é, por si, divergência: leia o julgado. |
| **Precedente cancelado ou com suspensão** | Súmula ou tema que a fonte dá por cancelado, revisado ou superado (a `situacao_fonte` literal, com a data), ou com ordem de suspensão (âmbito, início, alcance e ato). |
| **Não encontrado no acervo** | Dentro da cobertura, e as buscas não acharam. Diga o que foi tentado. |
| **Fora da cobertura** | Tribunal ou período que o acervo não serve. |
| **Lei em outra redação ou outro dispositivo** | Conferida com `ler_lei` na data do fato: diga a redação certa da data e o endereço certo. |
| **Confere** | Número, datas, trecho e proposição batem. |

Para cada uma: a citação como está na peça, o link do Ives e a `referencia` pronta quando achou, e a correção sugerida
quando divergir.

**Nunca escreva "falso", "inexistente" ou "inventado".** O acervo não tem todo julgado e começa em certa data em cada
tribunal; o que ele não tem pode existir. Quem conclui sobre a outra parte é a advogada. Na peça própria, proponha
a correção ou a troca por julgado que o acervo confirma.

## Peça própria antes de protocolar

Confira tudo, não por amostra. Depois de corrigir, refaça a linha da citação corrigida. Se o host tiver subagentes,
deixe outra mente conferir a peça sem o raciocínio de quem a escreveu: ela recebe só o texto e devolve as divergências.

## Na entrega

- Na conversa, todo julgado, tema ou súmula do Ives vai com `([Ives](link))`, nunca com id; nunca na peça ou na
  minuta; e uma linha com o link da pesquisa. Regra na skill `pesquisar-jurisprudencia`, "Na conversa, a marca do Ives com link".
- Abra dizendo o que é mais grave e o que fazer com isso, pelo nome da citação e **sem número nenhum de quantas**: a conta feita antes do
  quadro sai errada. Depois o quadro. **A contagem vai logo abaixo dele**, uma linha, lida das linhas numeradas: "Diverge: 1, 2 e 3 (três).
  Não encontrado: 4 (uma). Confere: 5 a 9 (cinco). Total: nove." Não a repita em outro lugar.
- O texto depois do quadro não muda a situação de nenhuma citação. Decida a situação antes de escrever a linha.
- Toda chamada conta uma consulta; a que falha não conta. Cada `conferir_citacoes` e cada busca contam na cota, mesmo o lote em que
  nada foi achado. Pare de procurar uma citação depois de duas ou três buscas bem formuladas e registre "não encontrado".
