# Como criar sua própria revista com IA

Este guia adapta o processo usado na edição nº 0 da **POLÍMATA**. Você pode aplicá-lo a uma revista sobre ciência, culinária, história local, livros ou outro tema de seu interesse. Basta ter um assistente de IA, um lugar para guardar os arquivos e um navegador para conferir o resultado. A decisão sobre o que entra na edição é sua.

Copie um prompt por vez, substitua os campos entre colchetes e anexe ou cole o resultado da etapa anterior. Para começar, experimente uma edição piloto de quatro a seis matérias. Ao final de cada etapa, salve a versão aprovada para poder retomá-la em outra conversa.

## 1. Defina a linha editorial

A linha editorial é o acordo sobre o que a revista oferece ao leitor. Uma página já basta para a primeira edição.

```text
Quero criar uma revista digital chamada [nome], para [público].
Os temas principais são [temas]. Quero publicar [frequência] em
[idioma], com [quantidade] matérias por edição e um tom [estilo].
As seções que imagino são [seções]. Quero evitar [assuntos ou abordagens].

Proponha uma ficha editorial de uma página com propósito, público,
temas prioritários, tom, seções, profundidade, critérios de fontes,
política de imagens, papel da IA e responsabilidades do editor.
Sugira um tamanho viável para a edição piloto. Identifique as
decisões que dependem de mim e aguarde minha aprovação.
```

**Resultado esperado:** uma ficha editorial aprovada. Guarde-a para reutilizar nas próximas edições.

## 2. Monte e aprove a pauta

Uma pauta é uma lista de matérias com recortes definidos. “História local” é um tema. “Como a antiga estação ferroviária mudou o comércio da cidade” é uma pauta investigável.

**Prompt para propor a pauta**

```text
Use a ficha editorial anexa. Prepare a pauta da edição [número e mês],
com o tema [tema central]. Sugira [número] matérias, em quantidade
maior do que o total que será publicado.

Para cada proposta, entregue número, título provisório, seção,
pergunta central, motivo para publicá-la agora, extensão estimada
e fontes iniciais com links quando tiver acesso à pesquisa. Identifique
o que ainda precisa ser verificado. Marque duas ou três candidatas
à capa e recomende uma seleção equilibrada. Considere o histórico
de edições, se fornecido. Pare na proposta de pauta.
```

**Prompt para registrar sua aprovação**

```text
Aprovo as propostas [números]. A matéria de capa será [número].
Retire [números] e faça estes ajustes [ajustes]. Registre a pauta
aprovada com títulos provisórios e o recorte de cada matéria.
Passe à apuração somente das matérias aprovadas.
```

**Resultado esperado:** uma pauta selecionada por você, com a matéria de capa definida.

## 3. Apure e cheque os fatos

Guarde as evidências em um dossiê. Isso permite conferir a matéria sem precisar repetir toda a pesquisa.

```text
Apure as matérias da pauta aprovada. Priorize fontes primárias,
como documentos, dados oficiais e estudos originais. Procure
confirmação independente para as afirmações centrais quando disponível.

Para cada matéria, faça uma tabela com afirmação, fonte e link,
data, trecho ou localização que sustenta o fato, status da checagem
e limitações. Diferencie fatos, hipóteses, interpretações e anúncios.
Confira números, unidades, datas e contexto. Registre divergências.

Se não tiver acesso a uma fonte, sinalize a lacuna e diga qual material
preciso fornecer. Não invente links, citações ou entrevistas.
Entregue o dossiê e aguarde antes de redigir.
```

**Confira você mesmo:** abra os links que sustentam as afirmações centrais. Duas páginas que repetem o mesmo comunicado contam como uma única origem. Se faltar evidência, reformule a afirmação ou deixe-a de fora.

## 4. Redija as matérias

Faça a redação a partir do dossiê aprovado. O tom e o nível de detalhes podem variar por seção.

```text
Redija [matéria ou conjunto de matérias] usando a ficha editorial,
a pauta aprovada e o dossiê anexos. Mantenha o recorte selecionado.
Use português [variante], tom [estilo] e cerca de [número] palavras
por matéria.

Entregue título, linha fina, abertura envolvente, subtítulos,
conclusão e referências com links. Explique termos técnicos na
primeira ocorrência. Sinalize incertezas e identifique exemplos
imaginários como tais. Use apenas afirmações sustentadas pelo dossiê.
Se faltar uma informação necessária, marque-a para revisão.

Entregue os textos em Markdown, com sugestões de legenda ou box
se ajudarem a leitura. Aguarde a revisão antes de diagramar.
```

**Resultado esperado:** textos revisados, com referências e créditos. Registre no expediente onde houve apoio de IA e quem decidiu o conteúdo final.

## 5. Diagrame a revista

Para distribuir a edição para leitura offline, peça um arquivo HTML completo. Guarde os textos e as imagens originais separadamente para facilitar futuras correções.

```text
Diagrame a edição [número e mês] a partir dos textos aprovados
e das imagens anexas. Crie capa, sumário clicável, editorial,
reportagens, conteúdos especiais, expediente e encerramento.
Use [paleta e estilo], texto legível e imagens com legendas, créditos
e texto alternativo. Preserve o conteúdo aprovado.

Entregue um único arquivo .html que funcione offline. Incorpore
estilos, scripts e imagens. Adapte a leitura a computador, tablet
e celular. Inclua navegação por teclado, controles com rótulos
claros e links externos para as referências.

[Opcional, se eu pedir PDF] Gere também um PDF A4 com diagramação
própria, capa e contracapa separadas, sumário compatível com a
paginação e imagens dimensionadas para a página.
```

Use imagens próprias, autorizadas ou compatíveis com a licença de uso. Para gráficos e infográficos, confira dados, unidades e rótulos. Identifique imagens conceituais quando houver risco de confundi-las com fotografias documentais.

## 6. Revise e publique

Revise o arquivo que o leitor vai baixar. A montagem pode introduzir erros mesmo quando o texto já foi aprovado.

```text
Revise o HTML final e, se houver, o PDF. Compare-os com a pauta
e os textos aprovados. Confira títulos, nomes, datas, números,
citações, referências, créditos e identificação do apoio de IA.

Teste o HTML sem internet. Verifique sumário, navegação por teclado,
legibilidade em tela estreita, imagens e links. Se houver PDF,
renderize e confira cada página para localizar cortes, espaços
excessivos, títulos isolados e páginas em branco.

Corrija os problemas de diagramação e sinalize alterações de
conteúdo para minha aprovação. Entregue os arquivos revisados,
liste o que foi testado e indique testes que ficaram pendentes.
```

Antes de divulgar, baixe uma cópia pelo mesmo link que o público receberá e abra o HTML no navegador. Confirme que é a edição certa e que o leitor consegue folheá-la sem internet. Para a edição seguinte, registre mês, títulos, temas e links publicados. Atualize a ficha editorial com o que aprendeu na revisão.

---

**Exemplo completo** · Veja como esse processo foi aplicado na edição piloto da [POLÍMATA](../README.md).
