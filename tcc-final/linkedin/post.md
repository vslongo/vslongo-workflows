🎓 TCC concluído, aprovado com nota 9,6!

Defendi meu Trabalho de Conclusão de Curso em Ciência da Computação no Instituto Federal Catarinense (IFC), Campus Videira: um sistema que usa modelos de linguagem para validar planos de ensino.

O problema: todo semestre, cada disciplina tem um plano de ensino, e a coordenação confere plano por plano se ele segue as normas da instituição. Regras simples não entendem texto, e um LLM sozinho às vezes inventa respostas. Então a proposta foi dividir o trabalho: código para o que é exato, modelo para o que precisa interpretar, e a decisão final sempre com uma pessoa.

🔧 Como funciona
→ n8n lê os PDFs e separa o texto por seção
→ Qwen2.5 7B, rodando localmente com Ollama, avalia 12 critérios com saída estruturada
→ um painel web mostra o que precisa de revisão em cada plano
Tudo em Docker, sem custo por uso e sem nenhum documento sair da instituição.

📊 Resultados
• 120 planos de 4 semestres validados
• Kappa de 0,93 e recall de 100% no critério mais crítico
• 99,2% das classificações iguais ao rodar de novo
• O critério com mais problemas: horário de atendimento, em 69 dos 120 planos

💡 A maior lição: a confiabilidade não veio do modelo, veio da engenharia em volta dele. Fixar o formato da resposta, tirar do LLM o que o código faz melhor e registrar tudo. A falha mais difícil de achar não gerava erro nenhum: o prompt era cortado em silêncio.

Agradeço ao meu orientador, Prof. Me. Fabricio Bizotto, e à banca, Prof. Me. Wanderson Rigo e Prof. Me. Fábio José Rodrigues Pinheiro, pelas contribuições. E a todos que estiveram comigo nessa caminhada.

O código e os dados estão abertos no GitHub (link nos comentários). Os detalhes estão no carrossel 👇

#TCC #CienciaDaComputacao #InteligenciaArtificial #LLM #IA #n8n #Ollama #Automacao #Educacao #IFC

---

Primeiro comentário (postar logo depois):

🔗 Código, workflows e monografia: https://github.com/vslongo/vslongo-workflows
