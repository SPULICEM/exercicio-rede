# Analisando as redes da política climática de 2015: guia das análises e métricas

Este documento descreve cada análise e cada métrica disponível na plataforma de análise de redes sociais (SNA), aba por aba. As fórmulas estão escritas em texto simples. Na notação, n é o número de atores (nós), m é o número de laços (arestas), k_i é o grau do ator i e d(i,j) é a distância geodésica (menor número de passos) entre i e j.

## 1. Dados

A plataforma analisa duas redes reais da política climática brasileira de 2015, escolhidas no seletor "Rede analisada". As duas têm as mesmas 161 organizações, divididas em cinco grupos: Governo (33), Academia (18), Empresas (47), Sociedade civil (52) e Mídia (11). Os nomes dos grupos foram inferidos a partir das organizações de cada código da planilha (1 a 5); confira se correspondem à classificação original.

Rede de colaboração (arquivo mutual_colab_BR_15_01_20.xlsx): quem colabora com quem.

Rede de troca de informação científica (arquivo oiginal_data_information_provider.xlsx): a partir da pergunta "Para quais organizações a sua organização fornece informação científica especializada?". São 526 fluxos de informação entre 510 pares de organizações, dos quais 16 nos dois sentidos. 49 organizações informaram fornecer informação a alguém.

Nas duas redes os laços vêm de um questionário. Cada par citado vira um laço sem direção, com intensidade 1 quando só um lado citou o outro e 2 quando a citação foi nos dois sentidos. Na colaboração, 61 organizações responderam e há 723 laços, dos quais 85 recíprocos. Os autolaços das planilhas foram descartados. Como só os respondentes nomearam parceiros, organizações que ninguém citou aparecem isoladas (o filtro "Ocultar isolados" vem ligado) e pares de dois não respondentes nunca têm laço. O atributo Respondente permite filtrar esse efeito; ele indica quem citou ao menos uma organização naquela rede. A direção original das citações é usada nas métricas de grau de saída e de entrada (ver Métricas de atores). Os dados não têm região, então os termos e filtros de região ficam ocultos.

A aba Dados também gera uma rede sintética de teste, com 50 atores em quatro escalas (International, National, Regional e Local), setor e região, e permite carregar dados próprios em JSON. O botão "Voltar aos dados reais" restaura a rede original.

Todos os termos sublinhados na plataforma mostram uma explicação curta quando o mouse passa sobre eles. Este guia pode ser baixado pelo botão "Baixar guia das métricas", no topo da página.

## 2. Painel e filtros

Os filtros ficam no topo da página e valem ao mesmo tempo para o grafo e para todas as abas. Todas as métricas são recalculadas sobre a sub-rede que passa pelos filtros.

- **Tipologia:** liga e desliga cada um dos quatro tipos de ator.

- **Respondente (dados reais) ou Setor e Região (rede sintética):** restringem a rede a respondentes ou não respondentes, ou a um setor ou região.

- **Laço mínimo:** nos dados reais, 1 mantém qualquer laço citado e 2 mantém só os recíprocos. Na rede sintética, descarta laços com intensidade abaixo do valor escolhido (1 a 4).

- **Ocultar isolados:** remove atores que ficaram sem nenhum laço depois dos outros filtros.

O grafo oferece dois layouts, calculados uma vez sobre a rede completa para que as posições não mudem ao filtrar. Force-directed (Fruchterman-Reingold): laços funcionam como molas, todos os nós se repelem e uma leve gravidade mantém a rede no centro. Yifan Hu (Hu, 2005, o mesmo nome usado no Gephi): modelo mola-elétrico com passo adaptativo que aumenta enquanto a energia cai e diminui quando ela sobe, o que tende a separar melhor grupos e periferia; aqui roda em nível único, sem a aproximação de Barnes-Hut, desnecessária para cerca de 160 nós, e os atores isolados ficam num anel em volta. Atores fora do filtro aparecem como pontos cinza. É possível colorir os nós por tipologia ou por comunidade e definir o tamanho deles por grau, intermediação, proximidade, eigenvector, força ou tamanho efetivo. Clicar num ator destaca seus vizinhos diretos.

## 3. Aba Análise de rede (métricas globais)

Esta aba descreve a estrutura da rede como um todo.

### Número de atores e de laços

- **O que é:** Quantidade de nós (n) e de arestas (m) na rede filtrada.

- **Como interpretar:** É a escala básica da rede. Várias métricas dependem do tamanho, por isso redes de tamanhos muito diferentes devem ser comparadas com cuidado.

### Densidade

- **O que é:** Proporção dos laços possíveis que de fato existem.

- **Como se calcula:** densidade = 2m / (n(n-1)).

- **Como interpretar:** Vai de 0 (nenhum laço) a 1 (todos ligados a todos). Valores abaixo de 0,1 indicam uma rede esparsa, o que é comum em redes reais de organizações.

### Grau médio

- **O que é:** Número médio de laços por ator.

- **Como se calcula:** grau médio = 2m / n.

- **Como interpretar:** Mostra quantos contatos diretos um ator típico tem. É mais intuitivo que a densidade para comparar redes de tamanhos diferentes.

### Diâmetro

- **O que é:** Maior distância geodésica entre dois atores que se alcançam.

- **Como se calcula:** diâmetro = máximo de d(i,j) entre os pares conectados.

- **Como interpretar:** Indica o quanto a rede é "comprida". Um diâmetro alto significa que a informação pode precisar de muitos intermediários para atravessá-la.

- **Na plataforma:** Quando a rede está desconectada, considera apenas pares que se alcançam.

### Caminho médio

- **O que é:** Média das distâncias geodésicas entre todos os pares de atores conectados.

- **Como se calcula:** caminho médio = soma de d(i,j) / número de pares conectados.

- **Como interpretar:** Valores baixos indicam que os atores chegam uns aos outros com poucos intermediários (efeito "mundo pequeno").

### Clustering médio

- **O que é:** Média do coeficiente de clustering local de todos os atores.

- **Como se calcula:** para cada ator, C_i = laços entre os vizinhos de i / (k_i(k_i-1)/2). A média inclui atores com grau menor que 2, que valem 0.

- **Como interpretar:** Mede a tendência de formar grupinhos fechados: se A conhece B e C, B e C também se conhecem?

### Transitividade

- **O que é:** Versão global do clustering.

- **Como se calcula:** transitividade = 3 x número de triângulos / número de tríades conectadas (caminhos de dois passos).

- **Como interpretar:** É parecida com o clustering médio, mas dá mais peso aos atores de grau alto. Comparar a transitividade com a densidade mostra se há mais fechamento do que o esperado ao acaso.

### Componentes e isolados

- **O que é:** Componentes são grupos de atores que se alcançam entre si. Isolados são atores sem nenhum laço.

- **Como interpretar:** Uma rede com muitos componentes é fragmentada. A plataforma mostra o tamanho da maior componente e a porcentagem de atores que ela reúne.

### Assortatividade por grau

- **O que é:** Correlação entre o grau dos dois atores de cada laço.

- **Como se calcula:** coeficiente de correlação de Pearson entre os graus das duas pontas de todos os laços (Newman, 2002).

- **Como interpretar:** Vai de -1 a 1. Valores positivos indicam que atores muito conectados se ligam entre si. Valores negativos indicam que hubs se ligam a atores periféricos, um padrão de centro e periferia.

### Assortatividade por tipo

- **O que é:** Mede a homofilia de tipologia, ou seja, se os atores preferem se ligar a atores da mesma escala.

- **Como se calcula:** r = (soma de e_ii - soma de a_i^2) / (1 - soma de a_i^2), onde e_ii é a fração de pontas de laço que ligam o tipo i a ele mesmo e a_i é a fração de pontas de laço que pertencem ao tipo i (Newman, 2003).

- **Como interpretar:** Vale 1 com homofilia perfeita, 0 com mistura igual ao acaso e é negativo quando os laços preferem tipos diferentes.

### Índice E-I por tipo

- **O que é:** Compara laços externos (entre tipos diferentes) com laços internos (dentro do mesmo tipo).

- **Como se calcula:** E-I = (E - I) / (E + I), onde E é o número de laços entre tipos e I é o número de laços dentro do mesmo tipo (Krackhardt e Stern, 1988).

- **Como interpretar:** Vai de -1 (só laços internos) a +1 (só laços externos). Diferente da assortatividade, não desconta o tamanho de cada grupo, por isso tipos grandes tendem a puxar o índice para baixo.

### Laços intra-tipo (%)

- **O que é:** Porcentagem dos laços em que as duas pontas pertencem à mesma tipologia.

- **Como interpretar:** É a leitura mais direta da homofilia de escala.

### Matriz de mistura entre tipologias

- **O que é:** Tabela que cruza as quatro tipologias. Cada célula mostra o número de laços entre dois tipos e a densidade daquele bloco.

- **Como se calcula:** densidade do bloco dentro do mesmo tipo = laços / (n_a(n_a-1)/2). Entre tipos diferentes = laços / (n_a x n_b).

- **Como interpretar:** Mostra quais escalas conversam entre si. Uma diagonal mais escura indica homofilia, e células escuras fora da diagonal indicam pontes entre escalas.

### Resumo por tipologia

- **O que é:** Para cada tipo: número de atores, grau médio, intermediação média, eigenvector médio e porcentagem dos laços que ficam dentro do próprio tipo.

- **Como interpretar:** Ajuda a ver qual escala é mais central e qual é mais fechada em si mesma.

### Distribuição de grau

- **O que é:** Histograma do número de atores em cada valor de grau.

- **Como interpretar:** Uma cauda longa à direita indica poucos hubs muito conectados e muitos atores periféricos.

## 4. Aba Métricas de atores (centralidade)

Esta aba mede a posição de cada ator. Há um ranking dos 10 primeiros pela métrica escolhida, uma tabela ordenável com busca e uma ficha do ator selecionado, com a posição dele em cada métrica e os vizinhos agrupados por tipologia. Caminhos e distâncias não usam o peso dos laços.

### Grau

- **O que é:** Número de laços diretos do ator.

- **Como se calcula:** k_i = número de vizinhos de i.

- **Como interpretar:** É a medida mais simples de popularidade ou atividade. Indica acesso direto a recursos e informação.

### Cita / Fornece (grau de saída)

- **O que é:** Número de organizações que o ator citou. Na rede de colaboração, parceiros citados; na rede de informação, organizações para as quais diz fornecer informação científica.

- **Como interpretar:** Só respondentes têm grau de saída. Mede atividade declarada.

### É citado / Recebe (grau de entrada)

- **O que é:** Número de organizações que citaram o ator. Na rede de informação, quantas organizações dizem fornecer informação científica a ele.

- **Como interpretar:** Mede reconhecimento ou procura. Não depende de o ator ter respondido, por isso é a medida de centralidade menos afetada por quem não respondeu.

### Força (grau ponderado)

- **O que é:** Soma das intensidades dos laços do ator.

- **Como se calcula:** s_i = soma dos pesos (1 a 4) dos laços de i.

- **Como interpretar:** Distingue um ator com poucos laços fortes de outro com muitos laços fracos.

### Intermediação (betweenness)

- **O que é:** Com que frequência o ator está no caminho mais curto entre outros dois atores.

- **Como se calcula:** B_i = soma, para todos os pares s e t, de (caminhos mínimos de s a t que passam por i) / (total de caminhos mínimos de s a t). O valor é normalizado dividindo por (n-1)(n-2)/2 e calculado pelo algoritmo de Brandes.

- **Como interpretar:** Vai de 0 a 1. Valores altos indicam atores que controlam o fluxo entre partes da rede, ou seja, potenciais intermediários e gargalos.

### Proximidade (closeness)

- **O que é:** O quanto o ator está perto de todos os outros.

- **Como se calcula:** C_i = ((r-1)/(n-1)) x ((r-1) / soma das distâncias de i aos atores que ele alcança), onde r é o tamanho da componente de i. É a correção de Wasserman e Faust para redes desconectadas.

- **Como interpretar:** Valores altos indicam atores que alcançam a rede inteira em poucos passos, bem posicionados para espalhar informação rapidamente.

### Eigenvector

- **O que é:** Centralidade que valoriza estar ligado a atores que também são centrais.

- **Como se calcula:** x_i é proporcional à soma de x_j para todos os vizinhos j de i (autovetor principal da matriz de adjacência), calculado por iteração de potência e escalado para que o maior valor seja 1.

- **Como interpretar:** Mede influência por associação: não basta ter muitos contatos, importa que sejam contatos importantes. Em redes desconectadas, concentra-se na maior componente.

### Clustering local

- **O que é:** Proporção de pares de vizinhos do ator que também estão ligados entre si.

- **Como se calcula:** C_i = laços entre os vizinhos de i / (k_i(k_i-1)/2).

- **Como interpretar:** Valores altos indicam um ator inserido num grupo coeso. Valores baixos indicam um ator que conecta pessoas que não se conhecem, o que se relaciona com os buracos estruturais.

## 5. Aba Comunidades (community detection)

### Algoritmo de Louvain

- **O que é:** Método que agrupa os atores em comunidades buscando maximizar a modularidade (Blondel et al., 2008).

- **Como se calcula:** em duas fases repetidas: (1) cada ator é movido para a comunidade do vizinho que mais aumenta a modularidade, até não haver ganho; (2) cada comunidade vira um único nó e o processo recomeça na rede agregada.

- **Como interpretar:** Encontra grupos com mais laços dentro do que entre si. O resultado depende da ordem em que os atores são visitados, por isso o botão "Rodar de novo" pode gerar partições um pouco diferentes.

- **Na plataforma:** É possível usar ou não a intensidade dos laços como peso. As comunidades são numeradas de C1 em diante, da maior para a menor.

### Modularidade (Q)

- **O que é:** Mede a qualidade de uma divisão da rede em grupos.

- **Como se calcula:** Q = soma, para cada comunidade c, de \[L_c / m - gama x (d_c / 2m)^2\], onde L_c é o peso dos laços dentro de c, d_c é a soma dos graus de c e gama é a resolução.

- **Como interpretar:** Compara os laços internos com o esperado ao acaso. Q acima de cerca de 0,3 costuma indicar estrutura de comunidades clara. Q perto de 0 indica uma divisão que não é melhor que o acaso.

### Resolução (gama)

- **O que é:** Parâmetro que controla o tamanho das comunidades.

- **Como interpretar:** Com gama maior que 1, surgem mais comunidades e menores. Com gama menor que 1, surgem menos comunidades e maiores. O valor padrão é 1.

### Louvain comparado com os atributos

- **O que é:** Calcula a modularidade das partições definidas por tipologia, por setor e por região e compara com a modularidade encontrada pelo Louvain.

- **Como interpretar:** Responde qual atributo melhor explica a estrutura de grupos. Se a modularidade por tipologia se aproxima da do Louvain, as comunidades são basicamente as escalas. Na amostra padrão, a região explica mais que a tipologia.

### Composição das comunidades

- **O que é:** Para cada comunidade: número de atores, laços internos, laços externos, composição por tipologia e lista de membros ordenada por grau.

- **Como interpretar:** Mostra se cada grupo é homogêneo (uma só escala) ou mistura escalas, por exemplo uma comunidade territorial que junta atores Regional e Local da mesma região.

## 6. Aba Buracos estruturais (Burt)

Um buraco estrutural é a ausência de laço entre dois contatos de um ator. Quem fica entre grupos desconectados tem acesso a informações não redundantes e pode intermediar (Burt, 1992). Nesta aba, p_ij é a fração do investimento de relação do ator i que vai para o contato j: p_ij = peso(i,j) / soma dos pesos dos laços de i. Sem peso, todos os laços valem 1.

### Constraint (restrição)

- **O que é:** Mede o quanto os contatos de um ator são redundantes, isto é, ligados entre si.

- **Como se calcula:** C_i = soma, para cada vizinho j, de (p_ij + soma de p_iq x p_qj para os outros vizinhos q)^2.

- **Como interpretar:** Valores baixos indicam muitos buracos estruturais e mais oportunidade de intermediação. Valores perto de 1 indicam uma rede fechada ou dependência de um único contato. Um ator com um só contato tem constraint 1.

### Tamanho efetivo

- **O que é:** Número de contatos descontada a redundância entre eles.

- **Como se calcula:** ES_i = soma, para cada vizinho j, de (1 - soma de p_iq x m_jq para os outros vizinhos q), onde m_jq = peso(j,q) / maior peso de j. Sem peso, equivale a k_i - 2t/k_i, onde t é o número de laços entre os vizinhos.

- **Como interpretar:** Se nenhum contato se conhece, o tamanho efetivo é igual ao grau. Quanto mais os contatos se conhecem, menor ele fica.

### Eficiência

- **O que é:** Proporção dos contatos que não são redundantes.

- **Como se calcula:** eficiência = tamanho efetivo / grau.

- **Como interpretar:** Vai de perto de 0 a 1. Um valor igual a 1 indica que todos os contatos do ator dão acesso a partes diferentes da rede.

### Hierarquia

- **O que é:** Mede o quanto a restrição de um ator se concentra num único contato.

- **Como se calcula:** H_i = soma de (c_ij / média) x ln(c_ij / média) / (N x ln N), onde c_ij é a parcela de constraint ligada ao contato j, média = C_i / N e N é o grau.

- **Como interpretar:** Vale 0 quando a restrição está espalhada igualmente entre os contatos. Valores altos indicam dependência de um contato dominante. Não é definida para atores com menos de dois contatos.

### Brokers

- **O que é:** Atores que ocupam buracos estruturais de forma relevante.

- **Como se calcula:** atores com grau 3 ou mais e constraint no quartil mais baixo (25% menores valores) entre os atores com grau 2 ou mais.

- **Como interpretar:** São candidatos a pontes e intermediários estratégicos. Aparecem marcados na tabela e no gráfico de dispersão.

- **Na plataforma:** O gráfico cruza tamanho efetivo (eixo horizontal) com constraint (eixo vertical). Os brokers ficam embaixo à direita, abaixo da linha tracejada do limiar.

### Papéis de intermediação (Gould e Fernandez)

- **O que é:** Para cada par de vizinhos de um ator que não estão ligados entre si, classifica o papel de intermediação do ator conforme as tipologias dos três envolvidos (Gould e Fernandez, 1989, em versão para laços sem direção).

- **Como se calcula:** Coordenador: os três são do mesmo tipo. Itinerante: os dois vizinhos são do mesmo tipo e o intermediário é de outro. Gatekeeper ou representante: o intermediário tem o mesmo tipo de um dos vizinhos (em laços sem direção, esses dois papéis não se distinguem). Liaison: os três são de tipos diferentes.

- **Como interpretar:** Mostra se a intermediação acontece dentro da mesma escala (coordenador) ou entre escalas (os demais papéis). Atores com muitos papéis de liaison e gatekeeper fazem a ponte entre níveis, por exemplo entre o nacional e o local.

- **Na plataforma:** A tabela mostra os totais por tipologia e por ator. A coluna "Pares" é o total de pares intermediados.

## 7. Aba Limiar de resiliência

Esta aba simula até que ponto é possível retirar atores sem que a rede perca sua estrutura. Os atores são removidos um a um, e a cada remoção as métricas são recalculadas. O gráfico mostra a métrica escolhida em função da porcentagem de atores retirados, com uma curva para cada estratégia de remoção.

### Estratégias de remoção

- **O que é:** Formas diferentes de escolher qual ator sai a cada passo.

- **Como se calcula:** Falha aleatória: ordem sorteada, repetida 100 vezes (a curva é a média e a faixa cinza cobre 90% das simulações). Ataque por grau: sai o ator com mais laços. Ataque por intermediação: sai o ator com maior betweenness. Ataque a brokers: sai o ator com menor constraint de Burt. Remover uma tipologia: saem só os atores do tipo escolhido, do maior para o menor grau. Os ataques são adaptativos: as métricas são recalculadas depois de cada remoção.

- **Como interpretar:** Comparar falha aleatória com ataque dirigido mostra se a rede depende de poucos atores-chave. Uma rede robusta a falhas e frágil a ataques é típica de estruturas com hubs ou pontes.

### Maior componente relativa

- **O que é:** Tamanho da maior componente conectada dividido pelo número original de atores.

- **Como se calcula:** S(q) = tamanho da maior componente após remover a fração q / n original.

- **Como interpretar:** É a medida clássica de integridade da rede (Albert, Jeong e Barabási, 2000). Quando cai rapidamente, a rede se fragmenta em pedaços isolados.

### Eficiência global

- **O que é:** Média do inverso das distâncias entre todos os pares de atores originais, mostrada como porcentagem da eficiência da rede completa.

- **Como se calcula:** E = soma de 1/d(i,j) / (n(n-1)), com 1/d = 0 para pares desconectados ou removidos (Latora e Marchiori, 2001).

- **Como interpretar:** Mede a capacidade de troca de informação. Cai de forma mais gradual que a maior componente e capta também o aumento das distâncias.

### Densidade, componentes e caminho médio

- **O que é:** As mesmas métricas da aba Análise de rede, calculadas entre os atores que restam.

- **Como interpretar:** A densidade pode subir quando saem atores pouco conectados, por isso ela sozinha não indica resiliência. O número de componentes mostra a fragmentação, e o caminho médio mostra o alongamento das rotas.

### Limiar crítico

- **O que é:** Número (e porcentagem) de atores retirados até que a métrica fique abaixo do limiar de colapso escolhido (padrão: 50%).

- **Como interpretar:** Quanto menor o limiar crítico de uma estratégia, mais vulnerável a rede é àquele tipo de perda. "Não cruza" indica que a métrica nunca caiu abaixo do limiar.

- **Na plataforma:** Disponível para maior componente e eficiência global. O limiar é ajustável de 10% a 90%.

### Índice de robustez R

- **O que é:** Resumo da curva inteira da maior componente.

- **Como se calcula:** R = (1/n) x soma de S(q) para cada remoção (Schneider et al., 2011).

- **Como interpretar:** Vai de perto de 0 (a rede se desfaz logo nas primeiras remoções) a 0,5 (máximo teórico). Permite comparar estratégias, ou redes diferentes, com um único número.

## 8. Aba Dados

Permite copiar os dados como CSV de atores (com todas as métricas), CSV de laços (origem, destino, peso) ou JSON, tanto da amostra completa quanto do filtro atual. Também permite gerar uma nova rede a partir de uma semente e carregar dados próprios em JSON no mesmo formato da exportação. O campo de tipologia precisa ser International, National, Regional ou Local.

## 9. Notas de método

- **Laços sem direção:** todas as métricas tratam os laços como recíprocos.

- **Peso:** caminhos, diâmetro, intermediação, proximidade, eigenvector e clustering ignoram a intensidade dos laços. Força, Louvain (opcional) e as medidas de Burt (opcional) podem usar o peso.

- **Validação:** os resultados foram conferidos com a biblioteca NetworkX (Python) na amostra padrão: densidade, diâmetro, caminho médio, clustering, transitividade, assortatividades, intermediação, proximidade, eigenvector, constraint e tamanho efetivo coincidem.

- **Referências:** Blondel et al. (2008), Fast unfolding of communities in large networks. Brandes (2001), A faster algorithm for betweenness centrality. Burt (1992), Structural Holes. Gould e Fernandez (1989), Structures of mediation. Krackhardt e Stern (1988), Informal networks and organizational crises. Newman (2002, 2003), estudos sobre assortative mixing. Wasserman e Faust (1994), Social Network Analysis. Albert, Jeong e Barabási (2000), Error and attack tolerance of complex networks. Latora e Marchiori (2001), Efficient behavior of small-world networks. Schneider et al. (2011), Mitigation of malicious attacks on networks.
