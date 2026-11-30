# Revisão — Seletores CSS (Kariny Leandro da Silva, S1 Bacharelado em Sistemas de Informação)

**1. Qual a diferença entre `.atividade.destaque` e `.atividade .destaque`?**

* `.atividade.destaque` seleciona um único elemento que possui ambas as classes simultaneamente (`class="atividade destaque"`).
* `.atividade .destaque` faz uso  do combinador descendente para selecionar um elemento com a classe `destaque` que esteja dentro (em um nível qualquer) de um elemento com a classe `atividade`.

**2. Por que `.atividade p` alcança nove elementos e `.atividade > p` alcança seis?**

* `.atividade p` *(descendente)*seleciona todos os parágrafos (`<p>`) dentro de `.atividade`, não importa o nível de aninhamento (filhos, netos, etc.) — totalizando os 9 elementos.
* `.atividade > p` *(filho direto)* seleciona apenas os parágrafos (`<p>`) que são filhos diretos de `.atividade`, ignorando os que estiverem dentro de outras tags internas (como uma `<div>` ou `<section>`)  resultando nos 6 elementos.

**3. Qual a diferença entre `+` e `~`? O que os elementos precisam ter em comum?**

`+` *(irmão adjacente)* seleciona apenas o primeiro elemento que aparece imediatamente após o elemento de referência.
`~` *(geral de irmãos)* seleciona todos os elementos correspondentes que vêm depois do elemento de referência (mesmo que haja outros elementos entre eles).

O que têm em comum: Em ambos os casos o elemento principal precisa serem irmão, descendentes de um mesmo pai diretamente.

**4. Em `input:checked + span`, qual elemento recebe a formatação?**

O elemento `<span>` recebe a formatação, mas apenas quando estiver imediatamente após um `<input>` marcado (`checked`) e ambos forem irmãos. *(Dica: o seletor sempre estiliza o último elemento escrito na regra).*

**5. Por que o aviso continua azul mesmo se uma regra `.recado` com outra cor for movida para o final?**

Porque a regra que aplica a cor azul possui maior especificidade do que o seletor de classe simples (`.recado`). Por exemplo, se ela usar um ID (`#aviso`), um seletor composto (`div.recado`) ou estilo *inline*.
Regra da cascata no CSS: A especificidade sempre vence a ordem do código.
