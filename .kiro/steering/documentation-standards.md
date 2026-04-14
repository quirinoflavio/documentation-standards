---
inclusion: auto
name: diataxis-documentation-standards
description: Provides rules for classifying content by type (tutorial, how-to guide, reference, explanation) and writing guidelines following the Diataxis framework. Use when creating, editing, or reviewing documentation.
---

# Padrão de Documentação — Diátaxis

Toda documentação neste projeto segue o framework Diátaxis. As regras abaixo se aplicam sempre que você criar ou editar documentação.

## Os quatro tipos

Existem exatamente quatro tipos de documentação. Cada um tem um propósito único. Nunca misture propósitos dentro de um mesmo documento.

| Tipo | Serve quem está... | Propósito |
|---|---|---|
| Tutorial | Aprendendo (ação) | Ensinar pela prática |
| Guia prático | Trabalhando (ação) | Ajudar a completar uma tarefa |
| Referência | Trabalhando (cognição) | Descrever a máquina |
| Explicação | Estudando (cognição) | Esclarecer um tema |

## Classificação — a bússola

Para decidir o tipo de um conteúdo, faça duas perguntas:

1. O conteúdo é sobre *fazer* (ação) ou *pensar* (cognição)?
2. O usuário está *aprendendo* (aquisição) ou *trabalhando* (aplicação)?

As respostas apontam para o quadrante correto. Use essa bússola em qualquer escala: frases, seções ou documentos inteiros.

## Regras por tipo

### Tutoriais

- Conduza o aprendiz passo a passo em ambiente controlado.
- Mostre o destino no início: diga o que ele vai construir.
- Passos pequenos e concretos. Resultados cedo e com frequência.
- Não dê escolhas ao aprendiz. Não explique conceitos no meio dos passos.
- Diga o que o aprendiz vai *fazer*, não o que vai "aprender".
- Repita ações similares quando isso reforçar o aprendizado.

### Guias práticos

- Escreva da perspectiva do usuário. Cada guia corresponde a uma necessidade real.
- Permita ramificações: *se isso, então aquilo*.
- Não explique conceitos — aponte para explicações separadas.
- Omita o que qualquer praticante competente já sabe.
- Nomeie o guia pelo problema que ele resolve.

### Referência

- Descreva a máquina de forma neutra, precisa e completa.
- Siga a estrutura do código ou sistema. A organização da referência espelha a organização da máquina.
- Mantenha tom, estrutura e formato consistentes.
- Use exemplos com moderação, apenas para ilustrar.
- Não inclua instruções nem explicações. Crie links para esses conteúdos.

### Explicação

- Esclareça temas com contexto e perspectiva ampla.
- Conecte fatos que, isolados, não fazem sentido completo.
- Títulos devem funcionar com "sobre" implícito: *Sobre segurança*, *Sobre o modelo de dados*.
- Não inclua passos, instruções ou descrições técnicas detalhadas da máquina.

## Regras gerais

- Nunca misture tipos no mesmo documento. Se um tutorial precisa de contexto, crie um link para uma explicação.
- A estrutura emerge do conteúdo. Não crie seções vazias para preencher depois.
- Trabalhe incrementalmente: melhore uma coisa pequena de cada vez.
- A experiência do leitor é prioridade. Se a estrutura não serve o leitor, ajuste a estrutura.
- Use linguagem simples, direta e específica. Evite abstrações desnecessárias.
- Referências à fonte original do Diátaxis: [diataxis.fr](https://diataxis.fr/)
