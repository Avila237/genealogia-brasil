# Certidões e cartório

## Quando começou
O registro civil passou a valer em todo o país em **1º de janeiro de 1889** ([Decreto 10.044, de 1888](https://www2.camara.leg.br/legin/fed/decret/1824-1899/decreto-10044-22-setembro-1888-542833-publicacaooriginal-52347-pe.html)). Algumas cidades têm livros antes disso, por causa do [regulamento de 1874](https://legis.senado.leg.br/norma/566340/publicacao/15778226). Antes, o papel é o da igreja.

Muita gente nasceu e só foi registrada décadas depois. Registro tardio erra mais: veja a data em que foi feito e quem declarou.

## Breve relato ou inteiro teor
- **Breve relato** é o resumo que vem na segunda via.
- **Inteiro teor** copia tudo o que está no livro, inclusive quem declarou e o que foi anotado depois. É a que serve para genealogia.

Quando um avô não bate entre dois irmãos, peça o inteiro teor dos dois antes de mexer na árvore.

## Quem pode pedir
Regra nacional: [Provimento 149/2023 do CNJ](https://atos.cnj.jus.br/atos/detalhar/5243), artigos 113 a 119, lido em 26/12/2026.

| Certidão | Regra |
|---|---|
| Breve relato, qualquer uma | Qualquer pessoa, sem dizer por quê |
| Óbito, inclusive inteiro teor | Qualquer pessoa, sem requerimento |
| Nascimento e casamento em inteiro teor | Requerimento assinado, com motivo, parentesco e se a pessoa é falecida |
| Inteiro teor com dado sensível, de pessoa falecida | Parente em linha reta (filho, neto, bisneto) pede sem juiz |
| Inteiro teor com dado sensível, pedido por terceiro | Precisa de autorização do juiz |

A assinatura do requerimento pode ser pelo gov.br. Modelo em `modelos/PEDIDO-CERTIDAO.md`.

## Onde pedir
- [registrocivil.org.br](https://www.registrocivil.org.br): portal oficial, com pagamento na hora.
- No próprio cartório. A lista fica no [Portal da Transparência](https://transparencia.registrocivil.org.br/cartorios).
- O preço muda por estado e por ano. Veja a tabela do tribunal de justiça antes.

Quem pede e paga é a pessoa. O Claude deixa o texto pronto.

## A matrícula diz onde está o livro
A certidão nova traz 32 números. Eles são o endereço do registro:

| Posição | O que é |
|---|---|
| 1 a 6 | cartório (código nacional) |
| 7 e 8 | acervo: 01 é próprio, outros são de cartório incorporado |
| 9 e 10 | 55, registro civil |
| 11 a 14 | ano do registro |
| 15 | tipo: 1 nascimento, 2 casamento, 3 religioso com efeito civil, 4 óbito, 5 natimorto, 6 proclamas, 7 outros |
| 16 a 20 | livro |
| 21 a 23 | folha |
| 24 a 30 | termo |
| 31 e 32 | dígito verificador |

```bash
python3 ferramentas/matricula.py "000000 01 55 1935 1 00012 034 0000567 17"
```

Cuidado: matrícula de pessoa viva é dado pessoal. Não ponha em lugar público.

## Certidão que dá outro avô
Quando a certidão de um irmão traz um avô diferente, não troque a árvore na hora. Compare os sobrenomes: se o "avô" tem o sobrenome de solteira da avó, pode ser o pai dela. Aí o papel trocou o avô pelo bisavô.

## Edital de casamento
Quem ia casar no cartório tinha o nome publicado. O edital dá idade, profissão, bairro e os pais dos dois. Serve muito para gente do século 20, quando o livro ainda está fechado. Ele anuncia, não prova que casou: procure a mulher com o sobrenome de casada.

## Processo de casamento: os papéis que os noivos entregaram
Antes de casar, os noivos entregavam documentos. A certidão é só o resumo. O processo, chamado de **habilitação**, pode ter o batismo ou o nascimento de cada um, a autorização dos pais e declarações da própria pessoa.

**No cartório.** Certidão feita sob o Código Civil de 1916 costuma dizer "foram apresentados os documentos a que se refere o art. 180", com os números. Cada número é um papel ([Lei 3.071, de 1916](https://www2.camara.leg.br/legin/fed/lei/1910-1919/lei-3071-1-janeiro-1916-397989-publicacaooriginal-1-pl.html), lida em 27/12/2026):

| Número | O que foi entregue |
|---|---|
| 1 | certidão de idade ou prova equivalente |
| 2 | declaração de estado, domicílio e residência dos noivos e dos pais, "se forem conhecidos" |
| 3 | **autorização de quem respondia pelo noivo**, ou ordem do juiz no lugar dela |
| 4 | declaração de duas testemunhas |
| 5 | óbito do cônjuge anterior, ou anulação do outro casamento |

Apareceu o 3? O processo deve dizer quem autorizou: pai, mãe ou tutor. Peça ao cartório a **cópia integral do processo de habilitação**, e não só a certidão.

**Na igreja.** O casal casou no religioso muitos anos depois do civil? Peça à paróquia o **processo de habilitação matrimonial**, com todas as folhas. Procure ali a certidão de batismo de cada um. Se o batismo não foi achado, procure a certidão negativa: o padre pode ter anotado o que a pessoa contou.

Exemplo inventado: Rita Curió casou em 1931, com 17 anos, e morava com uma tia. A certidão cita "1, 2, 3 e 4", então o processo deve ter a autorização. Bento Jatobá casou no civil em 1928 e na igreja em 1961, e o processo da paróquia traz o batismo dele, com livro, folha e padrinhos.

*Engana* porque o escrivão podia escrever os números por costume, e o cartório pode não ter guardado o processo. Na igreja, a certidão de batismo costuma ser cópia: a data pode não bater com o registro civil.

O que testamos, em 27/12/2026: lemos os números numa certidão de 1955 e comparamos com a lei. O pedido ao cartório **ainda não foi feito**. O processo da igreja foi lido inteiro num caso dos anos 1990: 8 páginas, com o batismo de um, a negativa do outro e a certidão civil completa. Dica de [rodrigoleonessa](https://github.com/rodrigoleonessa), no [PR 65](https://github.com/jotage0410/genealogia-brasil/pull/65).

## O que o cartório escreveu depois
Dois papéis tardios que podem dizer mais que o registro da época.

**Óbito registrado décadas depois.** Uma morte antiga pode ter ido ao livro muito depois, a pedido de um descendente e às vezes com sentença do juiz. Quem pediu pode ter juntado papéis da família, e o registro pode trazer a **cidade estrangeira de nascimento**, os pais e a correção do nome.
1. O óbito não aparece perto do ano da morte? Repita a busca sem o ano, ou com o ano do registro bem mais tarde.
2. Na imagem, separe duas datas: a da morte e a do registro.
3. Leia até o fim e a margem. Anote quem pediu e se há sentença, com número, juízo e data. O processo pode guardar os documentos usados, e vale perguntar por ele no fórum.
4. Com a cidade em mãos, procure o nascimento lá. Só esse papel, de época, confirma o lugar e os pais.

**O mesmo casamento em dois livros.** A cópia pode ter o texto igual e a margem vazia, enquanto o original traz as anotações, como o óbito de cada um, com data, livro, folha e número.
1. A margem está em branco? Veja se o registro diz que é cópia ou transcrição.
2. Procure o casal no [texto completo](03-familysearch-buscar.md), com os dois nomes. Podem vir dois resultados, de livros diferentes.
3. Abra os dois e compare data, número e margem. Depois siga a anotação, como no [caminho 115](01-caminhos.md).

Exemplo inventado: Bento Jatobá morreu em 1931, mas o óbito só foi registrado em 1988, a pedido de uma bisneta, e diz em que cidade ele nasceu. Já o casamento da filha, Rita Curió, está em dois livros: num, a margem está vazia; no outro, diz "faleceu em 1970, livro C 5, folha 12".

*Engana* porque quem declarou décadas depois não viu o nascimento: a cidade pode ter saído de uma árvore da família. Vale como pista forte, não como prova de época. A falta de anotação nos dois livros também não diz que a pessoa estava viva.

O que testamos, em 29/12/2026, no FamilySearch: um óbito registrado mais de 50 anos depois, lido na imagem, com a cidade de nascimento no exterior e correções do nome por ordem judicial; e um casamento achado em dois livros, em que só o original tinha as anotações. É um caso de cada. O pedido do processo ao fórum e a busca no lugar de origem **ainda não foram feitos**. Dica de [Avila237](https://github.com/Avila237).
