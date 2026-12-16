Desafio 03: O Mistério do Festival Ilha do Som (OFICIAL)
O caso
Uma produtora de eventos culturais de São Luís organizou um festival de música e gastronomia. Os ingressos esgotaram, mas a operação dos bares e da praça de alimentação teve um prejuízo inesperado de cerca de 25%.

Os organizadores receberam centenas de mensagens no site do festival e têm registros confusos de vendas por horário. Eles não sabem se o prejuízo veio de filas gigantes que fizeram o público desistir de comprar, de falta de estoque nos horários de pico ou de falhas no sistema de pagamento.

A missão: descobrir a causa raiz do prejuízo cruzando os relatos do público com as vendas e entregar à diretoria um plano de ação.

O papel de Ciência de Dados no squad
Este desafio é feito junto com a trilha de Automação. Cada uma tem a sua parte:

Automação coleta os relatos do site com o Make e uma IA e grava tudo organizado na planilha do squad. No fim, envia o resultado por e-mail para o "Diretor do Festival".
Ciência de Dados (vocês) trata as vendas, cruza com os relatos, encontra a causa do prejuízo e escreve o resultado na aba Resumo. É desse resultado que sai o e-mail.
O que liga as duas frentes são os contratos de dados do Passo 2. Combinem com a Automação logo no começo.

Materiais
Site do festival: Ilha do Som e a página de relatos  https://ilha-do-som.lovable.app/  e https://ilha-do-som.lovable.app/feedback
Planilha oficial (relatos): feedback-festival-show-da-ilha  https://docs.google.com/spreadsheets/d/1Zz6Aa09Vd7Wtu05gt6RCZ0juXn0Z7IXGUIs82TMk29g/edit?usp=sharing
Planilha de vendas da produtora: vendas_festival_ilha_do_som  https://docs.google.com/spreadsheets/d/14GR12s0WB86Ew1_jHdAqYQtolxg8VNIOZexwCBgcTms/edit?usp=sharing 
Tutorial com vídeos: Cruzamento e mapa de calor (Google Sheets e Python) https://docs.google.com/document/d/1N8gQRSoQBSlCUoH-7ikBx_m9QqNeC7B6GphtRxZPOew/edit?tab=t.0


Passo 1: Preparem a planilha do squad (todos)
Uma pessoa do squad faz uma cópia da planilha modelo do squad(https://docs.google.com/spreadsheets/d/1bwKBDMuyHPG4RIUZRRhGmeoYy33Fr-tUpgczQ1e0SXc/copy) e compartilha com o squad todo como editor. Ciência de Dados e Automação trabalham nessa mesma cópia.
A planilha já vem com as abas Relatos (onde a Automação grava os relatos), Vendas (a base da produtora), Cruzamento e Resumo, todas com os títulos certos.
Na aba LEIA-ME estão os números de conferência: valores para vocês checarem se a limpeza e o cruzamento ficaram certos. Eles não são a resposta do desafio.
Passo 2: Perguntas e contratos de dados (com a Automação)
As perguntas que vocês vão responder:

Em qual horário e setor houve mais reclamação?
Qual foi o principal motivo das reclamações em cada local?
Onde e quando as reclamações coincidem com a queda nas vendas, ou seja, que problema mais fez o festival perder dinheiro?
Atenção: a reclamação que mais aparece no festival inteiro não é necessariamente a que mais custou dinheiro. O ponto crítico sai do roteiro do tutorial ("Do mapa ao ponto crítico"), que junta reclamações e queda nas vendas.

Contrato de entrada: o que vocês recebem da Automação (aba Relatos)
id_relato (número, ex.: 001): identifica cada relato.
autor (texto, ex.: Ana Clara M.): quem escreveu.
data_hora (texto, ex.: 14/11/2026 às 19:40): sempre no formato dd/mm/aaaa às hh:mm. É daqui que sai a faixa horária.
estrelas (número de 1 a 5): a gravidade da experiência.
local (categoria): os 4 pontos de venda escritos exatamente como na planilha de vendas: Bar Central, Bar Lagoa, Bar Palco Principal e Praça de Alimentação. Entrada, Saída, palcos e Área Kids também aparecem, mas não têm vendas.
tag (categoria): só Fila, Estoque, Pagamento, Elogio ou Outro.
comentario (texto): o relato completo.
Contrato de saída: o que vocês entregam na aba Resumo
Nomes dos campos na linha 1 (A1 a E1) e valores na linha 2 (A2 a E2). A Automação lê exatamente essas células para montar o e-mail. Em todos os campos, somem os dois dias de festival (14/11 e 15/11).

ponto_critico (texto, ex.: Bar Lagoa, 18h - 20h): o local e a faixa horária com mais relatos de problema em que as vendas caíram em relação à faixa anterior (roteiro do tutorial).
principal_motivo (categoria, ex.: Fila): a tag que mais aparece nos relatos do ponto crítico.
qtd_relatos_ponto_critico (número, ex.: 4): total de relatos de Fila, Estoque e Pagamento no ponto crítico.
variacao_vendas (percentual, ex.: -12%): quanto as vendas caíram no ponto crítico em relação à faixa anterior, no mesmo local. Se o ponto crítico for 16h - 18h, escrevam "sem faixa anterior".
recomendacoes (texto, ex.: 1) ... 2) ... 3) ...): o plano de ação para a diretoria.
Os exemplos mostram só o formato. Eles não são a resposta.

Passo 3: A análise
Escolham uma ferramenta: Google Sheets ou Python (Pandas). O tutorial mostra as duas, passo a passo e com vídeos.

Tratar as vendas: padronizar os nomes dos setores e das faixas horárias, converter o valor em texto ("R$ 710,78") para número e remover as linhas repetidas. Confiram com os números de conferência.
Preparar os relatos: criar a coluna faixa_horaria a partir de data_hora e separar só os relatos de problema (Fila, Estoque e Pagamento) dos 4 pontos de venda.
Testar enquanto a Automação trabalha: inventem de 10 a 20 relatos no formato do contrato de entrada e montem a análise com eles. Quando os relatos reais chegarem, é só aplicar o mesmo passo a passo.
Cruzar as duas bases: resumir vendas e relatos por local e faixa horária e juntar as duas tabelas (a aba Cruzamento já vem pronta para receber as fórmulas).
Fazer os mapas de calor: um de vendas e um de relatos, com local nas linhas e faixa horária nas colunas.
Calcular a variação das vendas: comparar cada faixa com a faixa anterior do mesmo local (passo 5 do tutorial, com a fórmula pronta).
Encontrar o ponto crítico e preencher o Resumo: com os relatos reais, sigam o roteiro "Do mapa ao ponto crítico" do tutorial, respondam as 3 perguntas, escrevam as 3 recomendações e preencham a aba Resumo.
Passo 4: Integração com a Automação
Confiram com a Automação se os relatos estão chegando na aba Relatos no formato combinado.
Quando o Resumo estiver pronto, avisem a Automação para disparar o e-mail para o "Diretor do Festival".
As 3 recomendações são escritas pelo squad todo. Exemplo de formato: "Reforçar a equipe de caixa no Bar Central entre 18h e 20h, onde se concentra boa parte das desistências por fila".
Bônus
Média de estrelas por local e horário.
Conferir se poucos autores concentram muitas reclamações (coluna autor).
Gráfico da noite com as vendas por horário.
Correlação entre reclamações e queda nas vendas.
Um recado
Ninguém na área de tecnologia sabe tudo de cabeça. O tutorial é um ponto de partida: quem trabalha com dados pesquisa o tempo todo. Pesquisem, testem, troquem ideia com o squad e, se travarem, perguntem no grupo.

Instruções de Submissão
Uma entrega por grupo: o link de um repositório público no GitHub com todo o projeto, enviado até 16/12/2026 às 23h59. Vale tanto para quem fez no Google Sheets quanto para quem fez no Python.

Como organizar o repositório
Nome sugerido: desafio03-festival-ilha-do-som

README.md: a apresentação do projeto (veja abaixo o que precisa ter)
dados/
vendas_original.csv: a base de vendas como veio da produtora
relatos.csv: a aba Relatos exportada depois que a automação rodou
vendas_tratada.csv: a base de vendas depois da limpeza
analise/
Quem fez no Google Sheets: planilha_squad.xlsx, a planilha completa baixada em Arquivo > Fazer download > Microsoft Excel, com as abas Vendas, Relatos, Cruzamento e Resumo e os mapas de calor.
Quem fez no Python: analise.ipynb, o notebook já executado (com as saídas aparecendo) e organizado nas etapas do Passo 3, e o arquivo requirements.txt com as bibliotecas usadas (pandas, matplotlib e seaborn).
imagens/: mapa_vendas.png, mapa_relatos.png e os gráficos do bônus, se fizerem. No Sheets, pode ser um print. No Python, use plt.savefig('imagens/mapa_vendas.png').
O que o README.md precisa ter
Squad: o nome de cada integrante e a trilha de cada um (Ciência de Dados ou Automação).
Ferramenta usada: Google Sheets ou Python.
Link da planilha do squad (a cópia da planilha modelo), com o compartilhamento em "Qualquer pessoa com o link: Leitor".
Como fizemos: um resumo curto de cada etapa (tratamento, preparação dos relatos, cruzamento e mapas).
Os dois mapas de calor, como imagem dentro do README: ![Mapa de vendas](imagens/mapa_vendas.png).
As respostas às 3 perguntas, cada uma com o número que a sustenta.
O Resumo: os 5 campos do contrato de saída, iguais aos da aba Resumo.
As 3 recomendações para a diretoria.
Não sabe usar o terminal? Dá para fazer tudo pelo site
No GitHub, clique em New repository, escolha Public e marque Add a README file.
Clique em Add file > Upload files e arraste as pastas e os arquivos. Depois clique em Commit changes.
Para editar o README, abra o arquivo e clique no lápis.
Cada integrante pode ser adicionado como colaborador em Settings > Collaborators.
Antes de enviar, confiram
O link do repositório e o da planilha abrem numa janela anônima, sem pedir acesso.
As imagens dos mapas aparecem no README.
No Python, o notebook mostra as tabelas e os gráficos sem precisar rodar de novo.
A aba Resumo da planilha do squad está com os 5 campos preenchidos, para a Automação enviar o e-mail.
O trabalho é do grupo. Se alguém não participou, informem junto com a entrega: essa pessoa fica sem a pontuação do desafio.