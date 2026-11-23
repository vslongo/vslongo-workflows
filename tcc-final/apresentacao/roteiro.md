# Roteiro da defesa — ~20 minutos

Slides: `main.pdf` / `defesa.pptx` (30 páginas, modelo IFC Videira). Ritmo de referência: ~130 palavras por minuto. As falas são curtas de propósito: leia antes, mas fale com as suas palavras. O tempo de cada bloco está entre colchetes.

| Bloco | Slides | Tempo | Acumulado |
|---|---|---|---|
| Abertura | 1–2 | 0:40 | 0:40 |
| Introdução | 3–5 | 2:00 | 2:40 |
| Fundamentação | 6–8 | 1:30 | 4:10 |
| Metodologia | 9–11 | 1:45 | 5:55 |
| Desenvolvimento | 12–16 | 5:30 | 11:25 |
| Resultados | 17–23 | 6:45 | 18:10 |
| Considerações finais | 24–26 | 1:45 | 19:55 |
| Encerramento | 30 | 0:10 | ~20:05 |

Se o tempo apertar, corte nesta ordem: slide 8 (diga só a lacuna), slide 22 (diga só "o modelo acerta se há problema, mas confunde INCOMPLETO e AUSENTE"), slide 19 (diga só os 46 segundos e a causa). Se sobrar tempo, conte o caso do prompt cortado em silêncio no slide 18.

---

## Slide 1 — Capa [0:30]

Bom dia/boa tarde a todos. Agradeço à banca pela presença e ao professor Fabricio pela orientação. Sou o Vinícius Slongo e vou apresentar o meu TCC: um sistema que usa modelos de linguagem para ajudar a conferir os planos de ensino do curso.

## Slide 2 — Roteiro [0:10]

Vou seguir a ordem do texto, mas vou dar mais tempo para como o sistema foi construído e para os resultados.

## Slide 3 — Divisor: Introdução [0:05]

## Slide 4 — Contextualização e problema [1:05]

Toda disciplina tem, a cada semestre, um plano de ensino. A Organização Didática do IFC diz o que esse plano precisa ter: ementa, objetivos, conteúdo, metodologia, avaliação, referências, horário de atendimento.

Hoje a coordenação e o NDE conferem isso lendo plano por plano. É um trabalho repetitivo e cansativo.

Dá para automatizar uma parte com regras simples, como as do lado direito: ver se a seção existe ou contar as referências. Mas uma regra não consegue dizer se a metodologia explica de verdade como serão as aulas. Para isso é preciso entender o texto, e é aí que entra o modelo de linguagem. O cuidado é que esses modelos às vezes inventam respostas. Então a ideia foi usar o modelo, mas sem confiar cegamente nele.

## Slide 5 — Problema de pesquisa e objetivos [0:50]

A pergunta do trabalho foi: como um sistema com modelo de linguagem pode ajudar nessa conferência, apontando o que precisa de revisão, mas deixando a decisão com uma pessoa?

O objetivo foi construir e avaliar esse sistema. Para isso: transformar a Organização Didática em critérios; montar o fluxo com um modelo rodando no próprio computador; criar um painel para ver os resultados; e testar com planos reais do curso.

## Slide 6 — Divisor: Fundamentação teórica [0:05]

## Slide 7 — Como tornar as respostas de um LLM confiáveis [0:55]

Da teoria, trouxe cinco ideias que viraram decisões no sistema.

Um: saída estruturada. Eu passo ao modelo o formato exato da resposta, e ele é obrigado a seguir.

Dois: o que é exato fica com o código. Contar referências, por exemplo, o código faz sem errar; o modelo erra.

Três: usar LLM como avaliador funciona, mas tem vieses, então é preciso medir.

Quatro: o modelo roda no próprio computador, com o Ollama. Não tem custo por uso e nenhum documento sai da instituição.

E cinco: o sistema aponta, mas quem decide é a pessoa.

## Slide 8 — Trabalhos relacionados [0:30]

Nos trabalhos que encontrei, a IA na educação aparece muito no ensino, mas pouco na parte administrativa. E nenhum construiu e testou um sistema para conferir planos de ensino contra as normas da instituição. É essa lacuna que o trabalho ocupa.

## Slide 9 — Divisor: Metodologia [0:05]

## Slide 10 — Classificação, corpus e ambiente [0:50]

É uma pesquisa aplicada, feita como estudo de caso aqui no curso, de maio a novembro.

Usei planos reais exportados do SIGAA. Primeiro, os 29 planos de 2024/1, que analisei em detalhe. No final, o professor Fabricio me passou os planos de mais três semestres e rodei o sistema em 120 planos. Os resultados são anônimos: nenhum plano é ligado a professor ou disciplina.

Tudo rodou no meu notebook, com uma placa de vídeo de 6 GB.

## Slide 11 — Doze critérios de avaliação [0:50]

Com o orientador, transformei a Organização Didática em doze critérios. A maioria quem avalia é o modelo, porque precisa interpretar o texto. Objetivos e referências quem avalia é o código, porque é só ver se está preenchido ou contar.

Cada critério recebe OK, INCOMPLETO, quando tem conteúdo mas falta algo, ou AUSENTE, quando está vazio. E o plano fica OK, PENDENTE ou REPROVADO, conforme o pior critério.

## Slide 12 — Divisor: Desenvolvimento [0:05]

## Slide 13 — Processo de desenvolvimento [1:40]

O sistema não saiu pronto de uma vez. Foram seis versões, uma por mês, e cada uma seguiu o mesmo ciclo, que está à esquerda: rodar a versão em todos os planos, olhar os resultados e as falhas no n8n, achar a causa do problema mais grave e corrigir. Cada mudança foi salva no Git e anotada na documentação.

Na tabela dá para ver o caminho. Em maio, a primeira versão mandava o plano inteiro para o modelo, e 86% dos planos falhavam. Em julho, definimos os doze critérios e passei a separar o texto por seções. Em agosto, as falhas voltaram, e descobri que o problema era mandar todos os planos ao mesmo tempo; passei a mandar um por vez. Em setembro, tirei do modelo o que é exato, como contar referências, e passei para o código. Em outubro, otimizei o uso de memória e o lote caiu de 46 para 9 minutos. E em novembro, troquei o Google Drive por pastas locais e rodei os 120 planos.

O que eu quero destacar é que quase todo o trabalho foi em volta do modelo, e não no modelo.

## Slide 14 — Arquitetura do sistema [1:00]

O sistema tem duas partes, cada uma num contêiner Docker.

O n8n é a ferramenta de automação. Nele estão dois fluxos: um valida os planos, o outro monta o painel. O Ollama é quem roda o modelo, o Qwen2.5, na placa de vídeo.

O caminho é simples: a coordenação coloca os PDFs na pasta de planos. O fluxo de validação lê cada um, pergunta ao modelo e grava um arquivo de resultado por plano. O fluxo do painel lê esses resultados e mostra no navegador.

Até a penúltima versão, a entrada e a saída eram o Google Drive e o Google Sheets. O orientador apontou que configurar o acesso ao Google seria difícil para quem fosse usar. Troquei por pastas locais, e agora instalar é só subir os contêineres e copiar os PDFs.

## Slide 15 — Fluxo de validação no n8n [1:45]

Aqui está o fluxo de validação, passo a passo.

Ele começa sozinho todo dia às 5 da manhã, ou quando alguém clica para rodar.

Primeiro, lê os PDFs da pasta e extrai o texto.

Depois, separa o texto pelas seções do plano: ementa, objetivos, metodologia e assim por diante. Isso funciona porque o SIGAA sempre usa os mesmos títulos. Nessa etapa o código já conta as referências.

Em seguida, monta a pergunta para o modelo. Em vez de mandar o documento inteiro, manda cada seção separada, junto com a regra de cada critério e o formato da resposta. Isso deixa a pergunta menor e mais clara.

Os planos vão em blocos de dez, com um intervalo entre eles, para não sobrecarregar o modelo. Se a resposta falhar, o fluxo tenta de novo até três vezes.

Por fim, o fluxo lê a resposta, aplica as regras do código, como o mínimo de referências, calcula o status do plano e grava o resultado. Se der algum problema, o plano fica como ERRO e o motivo é registrado, sem parar os outros.

## Slide 16 — Painel de resultados [1:00]

Este é o painel. No topo, quantos planos estão OK, pendentes ou com problema. Embaixo, um cartão por plano. Clicando, aparecem os doze critérios, cada um com o status e a explicação do modelo. O status aparece em cor e em texto, para quem não distingue cores. Tem um botão para abrir o PDF e conferir, e outro para baixar tudo em planilha.

No exemplo, o plano P05: dá para ver na hora que falta o horário de atendimento e os objetivos específicos.

## Slide 17 — Divisor: Resultados e discussão [0:05]

## Slide 18 — Robustez técnica ao longo das iterações [1:00]

O primeiro resultado é se o sistema funciona sem quebrar. No gráfico, a porcentagem de planos com erro em cada execução: começou em 86% e terminou em zero.

À direita, as quatro causas de falha e como resolvi. As duas principais: mandar muitos planos ao mesmo tempo, resolvido mandando um por vez; e respostas fora do formato, resolvido com a saída estruturada.

A mais difícil de achar foi o prompt cortado: o Ollama tinha um limite de tamanho menor que a minha pergunta, cortava o excesso sem avisar, e o modelo respondia qualquer coisa. Não dava erro nenhum. Isso mostrou que registrar tudo o que acontece em cada execução é essencial.

## Slide 19 — Desempenho [0:55]

Com os 120 planos, cada plano levou em média 46 segundos. Em outubro, com a placa de vídeo livre, eram 11,5. A diferença foi o computador: eu estava com outros programas abertos, e parte do modelo foi parar no processador.

Essa lentidão revelou uma falha do fluxo: ele manda o próximo plano sem esperar a resposta do anterior. Com o computador rápido, isso não aparecia. Com ele lento, 55 planos passaram do tempo limite e tive de rodar de novo. Fica como melhoria: esperar cada resposta.

Mesmo assim, com a máquina livre, centenas de planos rodam em menos de uma hora, de madrugada, sem custo.

## Slide 20 — Resultado da validação dos 120 planos [1:15]

E o que o sistema encontrou nos 120 planos, de 2024/1 a 2025/2? 36 planos OK, 21 pendentes e 63 reprovados, mais da metade.

O gráfico mostra cada critério. Quase tudo fica verde. A exceção é o horário de atendimento: falhou em 69 dos 120 planos, e em 43 deles é o único problema. Depois vêm referências, em 17 planos, e objetivos específicos, em 16.

Para a coordenação, isso é útil: é uma informação importante para o aluno, fácil de preencher, que falta em mais da metade dos planos, em todos os semestres. Lendo plano por plano, isso dificilmente apareceria.

## Slide 21 — Concordância com o oráculo [1:05]

Mas esses apontamentos estão certos? Para o horário de atendimento dá para conferir de forma automática, sem o modelo: no PDF, basta ver se tem texto depois do título "Horário de Atendimento". Chamei isso de oráculo.

Em 2024/1, o sistema achou todos os 15 planos com horário vazio e errou só um, o P19. O Kappa, que mede a concordância, foi 0,93, que é quase perfeito. E esse "erro" do P19 nem é erro: ele diz "conforme horário disponibilizado publicamente", sem dia nem hora. Ou seja, o sistema estava certo; o oráculo é que só vê se o campo está vazio.

Nos 120 planos, o sistema também não deixou passar nenhum horário vazio. O que mudou nos outros semestres eu mostro em dois slides.

## Slide 22 — Análise de erros [0:55]

Nos outros critérios, conferi no PDF cada apontamento do sistema em 2024/1. Todos eram problemas reais. Então o modelo é bom para dizer se tem problema.

Mas tem três pontos fracos. Primeiro, ele às vezes confunde INCOMPLETO com AUSENTE: o P20 e o P21 são duas turmas da mesma disciplina, quase iguais, e um ficou reprovado e o outro pendente. Segundo, um erro que foi meu, não do modelo: um plano tinha só "Não Cadastrado!" no objetivo geral, e a minha regra aceitou, porque o campo não estava vazio. E terceiro, o comentário geral do modelo às vezes contradiz o resultado das referências.

## Slide 23 — Por semestre [1:20]

Separando por semestre, os reprovados ficaram entre 41% e 66%, sempre perto ou acima da metade.

E aqui está a novidade dos 120 planos: a partir de 2024/2, 29 professores passaram a preencher o horário só com o link da página de PTD do campus, sem dia nem hora. É o caso do P19, agora em escala. O oráculo conta esses planos como preenchidos, mas, conferindo um por um, nenhum informa dia ou hora. Pela regra, o sistema acertou os 120 planos. Só errou o rótulo: marcou AUSENTE quando o certo era INCOMPLETO.

Aceitar ou não esse link é uma decisão do NDE, não minha. Se for aceito, os reprovados caem de 63 para 30, e no sistema é só mudar uma regra.

E, rodando de novo os 29 planos de 2024/1, 99,2% das respostas saíram iguais às de outubro.

## Slide 24 — Divisor: Considerações finais [0:05]

## Slide 25 — Considerações finais [1:05]

Concluindo: os objetivos foram atingidos. O sistema funciona como uma triagem: mostra quais planos e quais itens precisam de revisão, e a pessoa decide.

A principal lição é que a confiabilidade veio do processo e da engenharia em volta do modelo: mandar um plano por vez, fixar o formato da resposta, ajustar o tamanho do contexto e registrar tudo. E que dividir o trabalho, código para o que é exato e modelo para o que precisa interpretar, funciona, desde que as regras do código também sejam testadas.

As limitações: o NDE ainda não avaliou os planos para comparar com o sistema; foi um único curso; PDFs escaneados não são lidos; e não medi quanto tempo o sistema economiza.

## Slide 26 — Trabalhos futuros [0:35]

Como próximos passos: fazer a avaliação com o NDE, que já está preparada; marcar por regra os campos vazios e o "Não Cadastrado!"; fazer o fluxo esperar cada resposta; e, mais para frente, ligar a validação ao cadastro do plano no SIGAA. O código e os dados estão no GitHub.

## Slides 27–29 — Referências [não ler]

Passe direto.

## Slide 30 — Encerramento [0:10]

É isso. Obrigado pela atenção, fico à disposição para as perguntas.

---

## Perguntas prováveis da banca

- **Por que não usar o ChatGPT ou o Gemini?** LGPD e custo: os planos ficam na instituição e não há cobrança por requisição. O fluxo já gera a requisição no formato do Gemini (RF13); trocar é mudar a URL e o corpo.
- **Por que o Qwen2.5 7B?** Pesos abertos (Apache 2.0), bom em português e em gerar JSON. Na quantização Q4_K_M ocupa ~4,7 GB e cabe na placa de 6 GB.
- **Por que o n8n e não um programa em Python?** O fluxo fica visual, cada etapa mostra entrada e saída (o que facilitou achar os erros), e tem agendamento e repetição prontos. A lógica própria está em nós de código JavaScript.
- **Como você testou o sistema?** A cada mudança, rodava o nó no modo manual do n8n e olhava a saída. No fim de cada iteração, rodava todos os planos de novo e comparava com a execução anterior (regressão). No fim, a avaliação: robustez, desempenho, oráculo e conferência dos apontamentos no PDF.
- **Por que não avaliaram com humanos?** O protocolo e a planilha de anotação estão prontos (Apêndice), mas a anotação pelo NDE não coube no prazo. É a primeira limitação e o primeiro trabalho futuro.
- **Temperatura 0,1 não deveria dar sempre o mesmo resultado?** Para a mesma pergunta, quase sempre. P20 e P21 diferem em outras seções (cronograma), e isso basta para mudar entre INCOMPLETO e AUSENTE. Rodando 2024/1 de novo, 99,2% saiu igual.
- **O link da página de PTD não deveria valer como horário?** Talvez; é decisão do NDE. A regra atual exige dia ou horário. Se o link for aceito, muda-se a regra e os reprovados caem de 63 para 30.
- **Por que o desempenho piorou com os 120 planos?** Outros programas usavam a placa de vídeo, 14% do modelo foi para o processador e cada plano levou 46 s. Isso expôs que o fluxo não espera a resposta anterior; 55 planos estouraram o tempo e foram reprocessados.
- **E se o SIGAA mudar o formato?** A separação por seções teria de ser revista; está nas limitações.
- **O sistema economiza tempo?** Não foi medido. O que se mostrou é que ele aponta corretamente onde olhar; medir o tempo depende de um estudo com usuários.
