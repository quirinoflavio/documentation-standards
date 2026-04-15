---
inclusion: auto
name: diataxis-documentation-standards
description: Regras para classificar conteúdo por tipo (tutorial, guia prático, referência, explicação) e diretrizes de escrita seguindo o framework Diátaxis. Use ao criar, editar ou revisar documentação.
---

# Padrão de Documentação — Diátaxis

Toda documentação neste projeto segue o framework Diátaxis. As regras abaixo se aplicam sempre que você criar ou editar documentação.

Material de apoio detalhado: #[[file:diataxis-fundamentals/index.md]]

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

## Fronteiras entre tipos — confusões comuns

As confusões mais frequentes acontecem entre tipos vizinhos no mapa. Fique atento:

- Tutorial virando guia prático: se o texto oferece escolhas ou ramificações, deixou de ser tutorial. Tutorial não tem "se isso, então aquilo" — o aprendiz segue um caminho único.
- Guia prático virando tutorial: se o texto controla o ambiente e não assume competência prévia, virou tutorial. Guia prático assume que o usuário já sabe o básico.
- Referência virando explicação: se o texto justifica decisões de design ou dá contexto histórico, é explicação. Referência descreve *o que é*, não *por que é assim*.
- Explicação virando referência: se o texto lista parâmetros, flags ou detalhes técnicos da máquina, é referência. Explicação conecta ideias, não cataloga a máquina.

## Fluxo de trabalho

- Nunca crie quatro seções vazias (tutoriais, guias, referência, explicação) para preencher depois. Isso gera estrutura artificial e documentação oca.
- Comece pelo conteúdo que existe. Pergunte: *existe algo que pode ser melhorado?* Faça uma mudança pequena. Repita.
- A estrutura de alto nível emerge naturalmente quando o conteúdo pede organização — não antes.
- Não tente consertar tudo de uma vez. Trabalhe incrementalmente: uma melhoria pequena de cada vez.

## Hierarquias complexas

Quando o projeto tem múltiplos tipos de usuário, plataformas diferentes ou camadas adicionais de hierarquia:

- A estrutura simples de quatro seções pode não bastar. Adapte conforme a necessidade.
- O princípio é: a experiência do leitor é o que mais importa. Se a estrutura não serve o leitor, ajuste a estrutura.
- Mesmo em hierarquias complexas, cada documento individual deve respeitar um único tipo. A regra de não misturar propósitos continua valendo.
- Se a aplicação do Diátaxis leva a formatos desconfortáveis, use o framework de forma diferente — ele serve o leitor, não o contrário.

## Regras gerais

- Nunca misture tipos no mesmo documento. Se um tutorial precisa de contexto, crie um link para uma explicação.
- A experiência do leitor é prioridade. A documentação deve fluir naturalmente, sem atrito — não apenas ser tecnicamente correta.
- Use linguagem simples, direta e específica. Evite abstrações desnecessárias.
- Referências: [diataxis.fr](https://diataxis.fr/) · Material de apoio local em `diataxis-fundamentals/`
