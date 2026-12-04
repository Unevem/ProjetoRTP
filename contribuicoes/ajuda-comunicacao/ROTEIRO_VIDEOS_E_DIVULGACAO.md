# Roteiro Recomendado para Vídeos, Threads e Divulgação

Quer gravar um vídeo (YouTube, Reels, TikTok, Shorts), escrever uma thread ou apresentar a **Representação Temática Proporcional (RTP)** para outras pessoas? Este guia reúne os pontos que mais funcionam para explicar a ideia com clareza, sem cair em jargões pesados e sem vender o modelo como "perfeito".

---

## 1. Comece pela dor real (os primeiros 15 a 30 segundos)
Não comece explicando matemática nem citando artigos da Constituição. Comece por algo que todo eleitor já sentiu:
- Hoje, para votar em Deputado Federal, você precisa escolher entre centenas ou milhares de nomes no seu Estado sem saber **em qual comissão** aquela pessoa vai trabalhar.
- Muitos candidatos fazem campanhas genéricas ("minhas pautas são as mesmas do candidato a Presidente X") e, depois da posse, as comissões são negociadas por líderes partidários.
- Quando se fala em reforma política no Brasil, quase sempre o debate trava entre manter a **Lista Aberta atual** ou adotar o **Voto Distrital Misto** (que cria um deputado por região/bairro, mas continua sem ligar o voto às comissões temáticas).

## 2. Explique a regra básica da RTP em 3 frases simples
A base do sistema é fácil de resumir (não precisa entrar nos casos de borda ou na matemática de bastidores):
- Cada Estado continua com o **mesmo número de deputados de hoje** (8 a 70), mas a Câmara passa a ser dividida em **colunas temáticas** de trabalho exclusivo por 4 anos.
- São **três tipos de voto**:
  1. **Bloco de Estado (tamanho fixo):** três áreas fixas com 60 cadeiras cada (**economistas, juristas e humanistas**). O voto decide *quem* entra e *de qual Estado*, mas o tamanho não muda.
  2. **Bloco Permanente (tamanho variável com chão):** seis áreas fixas (Saúde, Educação, Segurança, Infraestrutura, Agropecuária/Meio Ambiente, Ciência/Trabalho). Quanto mais gente vota em uma área, maior ela fica, mas nenhuma cai abaixo de 20 deputados.
  3. **Bloco de Missão (tamanho variável sem chão, ligado ao Presidente):** candidatos à Presidência escolhem 3 temas prioritários de uma lista aprovada pelo Congresso. Na data do 2º turno, entram os temas dos finalistas (até 20% das vagas de cada Estado), e se o eleitor votar em branco ou nulo na escolha do tema de missão, esse limite encolhe e as vagas voltam para as áreas permanentes.

## 3. Mostre o funil de escolha (por que facilita decidir *antes* da urna)
Em qualquer um dos três blocos, o eleitor escolhe o nível de esforço que quiser:
- **Não quer pesquisar nomes?** Vota **só no tema**.
- **Tem um partido, mas não conhece os candidatos?** Vota em **tema + partido**.
- **Quer escolher um nome específico?** O filtro de tema + partido já eliminou a maior parte do ruído antes de você pesquisar.

## 4. O argumento central: "Em qual tema você votou?"
Esse é o ponto que mais gera identificação nas conversas do dia a dia:
- Hoje, as pessoas perguntam *"em qual partido você votou?"* ou *"em quem você votou?"*. Se não gostam do partido ou da pessoa, a conversa trava em rótulo e ataque pessoal.
- Na RTP, a pergunta muda para ***"em qual tema você votou?"***. Se duas pessoas com visões diferentes votaram em Ciência, Educação ou Saúde, elas já têm um **assunto comum** e passam a debater propostas concretas, em vez de apenas pessoas.

## 5. Seja honesto sobre os pontos fracos (isso gera credibilidade)
Evite tom de propaganda. Mencionar abertamente os custos do modelo mostra seriedade e convida ao debate qualificado:
- **Menos proporcionalidade para partidos pequenos** em Estados menores (exige que legendas menores se especializem em temas específicos).
- **Não existe um "deputado do meu bairro"** (ponto onde o Voto Distrital Misto é mais forte).
- **Mais etapas na cabine de votação** no 2º turno (4 escolhas legislativas em vez de 1).
- **A conta de apuração nos bastidores é mais complexa** (matriz em duas dimensões), por isso o projeto exige código aberto auditável e pede ajuda de matemáticos e programadores para revisão independente.

## 6. O que NÃO precisa explicar em um vídeo curto
Deixe os casos de borda para quem quiser ler o [Estudo Técnico](../../docs/ESTUDO_TECNICO_RTP.md):
- Não precisa detalhar o método de Balinski-Demange, Bellman-Ford, coluna de folga de Gaffke-Pukelsheim ou a fórmula da Cota de Droop em um vídeo introdutório.
- Basta dizer: *"Existe um simulador aberto em Python no repositório que fecha as contas dos 27 Estados e das 12 colunas ao mesmo tempo, e qualquer pessoa pode testar ou criticar"*.

## 7. Chamada final (Call to Action)
Convide o público a participar do debate de forma construtiva:
- Link oficial para apoiar no Senado (e-Cidadania): https://www12.senado.leg.br/ecidadania/visualizacaoideia?id=265094
- Link para leitura formatada (GitBook): https://unevem.gitbook.io/unevem-docs/
- Link para o repositório completo (GitHub): https://github.com/Unevem/ProjetoRTP
- Pergunta aberta para os comentários: *"Se você pudesse escolher os temas que teriam mais deputados na próxima eleição, quais dois você escolheria?"* ou *"Você prefere o sistema atual, o Voto Distrital Misto ou esse modelo por temas?"*.
