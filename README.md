# Ives Inteligência Jurídica

O Ives liga o Claude ao direito brasileiro: jurisprudência dos tribunais, súmulas, temas e legislação federal. Para advogados, gabinetes e assessorias.

## O que faz

| Skill | Para quê |
|---|---|
| `pesquisar-jurisprudencia` | pesquisar julgados e precedentes para uma questão ou uma fundamentação |
| `conferir-citacoes` | conferir as citações de julgado de uma peça, sua ou da outra parte |
| `produzir-peca` | minutar petição inicial, contestação, réplica, recurso e outras peças |
| `entender-caso` | organizar um caso a partir dos documentos: fatos, provas, decisões e lacunas |
| `preparar-decisao` | trabalho de gabinete: triagem, precedentes que vinculam e minuta |
| `explicar-ao-cliente` | explicar o caso ou a decisão ao cliente, em linguagem comum |

## Como usar

No Claude Code, instale com:

```
/plugin install ives --marketplace Ives-Inteligencia-Juridica/ives
```

Depois, entre na sua conta do Ives quando o Claude pedir e escreva o pedido como falaria com um colega:

- "O TJSP tem dado dano moral em atraso de voo de umas 8 horas? Quero julgados recentes que eu possa citar."
- "Confira as citações desta contestação."
- "O que dizia o art. 10 da Lei 9.656/98 em 01/06/2021?"

## Dados

O plugin se conecta a um único servidor, `https://ives.ia.br/mcp`, e não executa código no seu computador. O servidor recebe o que o Claude envia em cada consulta (os termos da busca, o artigo, a citação a conferir) e guarda as pesquisas na sua conta, onde você as vê e pode apagá-las. As ferramentas só leem o acervo; a única coisa que gravam são as suas pesquisas.

Privacidade: <https://ives.ia.br/privacidade>. Termos: <https://ives.ia.br/termos>.

## Conta e suporte

A conta é criada na primeira conexão, com Google ou link por e-mail. Ajuda para instalar: <https://ives.ia.br/instalar>. Contato: contato@ives.ia.br.
