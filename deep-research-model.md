# Editor 3D Paramétrico para Amigurumis – Revisão de Literatura e Estudo Técnico
 
## Resumo Executivo  
Este relatório examina as bases matemáticas e técnicas para um **MVP** de editor 3D web paramétrico limitado a esferas e cilindros (união/intersecção booleanas) que prevê a forma média de uma peça crocheteada (amigurumi). Os principais pontos abordados são: (1) modelos matemáticos em crochê: curvas e curvaturas (planos, esferas, hiperbolóides, superfícies mínimas) e fórmulas aceitas de pontos vs forma; (2) estudos empíricos pontos-raio (relacionados ao “gauge” do crochê) – não há pesquisas acadêmicas formais, mas orientações práticas e fórmulas de circunferência; (3) simulação de tecido – trabalhos em tricô revelam modelos de laçadas e constitutivos (e.g. Kaldor 2008, Singal 2024) que podem inspirar aproximações médias para crochê circular; (4) abordagem de geometria diferencial – a taxa local de aumentos determina a curvatura Gaussiana (mais aumentos geram curvatura negativa, menos aumentos positiva); (5) algoritmos shape→receita – iniciativas como Igarashi et al. 2008 e Sheng et al. 2025 mostram pipelines de segmentação e geração de instruções de tricô, com lições para crochê; (6) união/interseção booleanas – pode-se usar geometria construtiva (CSG) padrão e então alinhar sequências de pontos na “costura” (mesclando contagens de pontos e inserindo aumentos/diminuições para ajuste); (7) modelo matemático simplificado – assume-se fio/agulha fixos, cada ponto de crochê como elemento unitário: por exemplo, o raio extrínseco de uma peça circular pode ser aproximado por  \(R(r)\approx\frac{N(r)\,w}{2\pi}\) (onde $N(r)$ é pontos na volta $r$ e $w$ é largura do ponto), e o volume $\approx\sum\pi R(r)^2 h$ (com $h$ = altura de carreira); erros advêm da variação de tensão (tratada como ruído). Para calibragem, propõe-se protocolo experimental: confeccionar amostras circulares (ex. seguimento 6,12,18,… pontos), medir diâmetro, ajustar $w,h$ via regressão; repetir para um padrão de fio/agulha padronizados, estimar estatísticas de variação. A principal limitação atual é a falta de dados publicados específicos de crochê; espera-se compilar *dados originais* (medidas de amostras) no MVP.  
 
As referências selecionadas (tabelas abaixo) incluem trabalhos de geometria do crochê (Taimina 2018, Osinga 2004, Kekkonen 2023) e de simulação tecidual (Kaldor 2008, Singal 2024, Igarashi 2008). Foram priorizadas fontes primárias (artigos e livros), com links e DOI quando disponível. Também foi considerada fonte em português (IMPA 2018) sobre geometria hiperbólica. Em seguida detalhamos cada dimensão solicitada e apresentamos tabelas comparativas e diagrama de fluxo do pipeline.  
 
## 1. Modelos Matemáticos em Crochê (Curvatura e Crescimento)  
 
- **Disco Plano (K=0):** Para crochê circular sem curvatura (discoteca), aplica-se geometria euclidiana. A circunferência ideal da carreira $r$ é $2\pi(r\,h)$, onde $h$ = altura do ponto. Assim, o número de pontos necessário é $N(r)\approx\frac{2\pi\,r\,h}{w}$ (onde $w$ = largura do ponto). Aproximações clássicas do crochê (“fazer 6 aumentos por volta”) surgem desse modelo. A curva resultante tem curvatura Gaussiana ~0.  
- **Esfera (K>0):** Num objeto esférico, a circunferência intrínseca cresce sublinearmente. Em vez de $2\pi r$, usa-se fórmula esférica: $C(\rho)=2\pi R\sin(\rho/R)$ onde $\rho=r\,h$ é o raio intrínseco na superfície. Deste modo, adicionam-se **menos aumentos** do que no disco plano, e as carreiras tendem a manter $N(r+1)-N(r)$ decrescentes. Kekkonen et al. explicam que, em uma esfera, a metade do trabalho simula até $\rho=R$ e depois inverte. Ou seja, o número de pontos pode ser calculado por fórmulas de trigonometria esférica.  
- **Plano Hiperbólico (K<0):** O crochê de curvatura negativa (hiperbólico) foi popularizado por Taimina (1997). Nele a circunferência cresce exponencialmente: $C(\rho)=2\pi\sinh(\rho/R)$ (geometria hiperbólica). Isso exige **aumentos abundantes**: cada nova carreira soma *mais* pontos que a anterior. O jornal *Mathematical Intelligencer* (2001) descreveu esse modelo. Em síntese, o número de aumentos por volta é tal que acumula curvatura negativa constante. O IMPA destaca que crochê é “o jeito perfeito para ilustrar a geometria de um plano hiperbólico”, reforçando o papel dos aumentos no controle da curvatura.  
- **Superfícies Mínimas:** A catenóide e a helicóide são exemplos de superfícies mínimas (curvatura média zero). Graças à sua simetria, podem ser crocheted com padrão simples de aumentos/diminuições uniformes. Por exemplo, a catenóide (“veste de Euler”) pode ser obtida girando uma curva catenária: seu curvatura Gaussiana varia de fortemente negativa no “pescoço” a ~0 nas extremidades. A descrição de Kekkonen diz que basta usar um ponto de altura fixa e distribuir aumentos uniformemente. A helicoide é isométrica à catenóide, logo tem padrão de crochê semelhante. Esses modelos mostram como a taxa de pontos adicionados (aumentos) em cada volta controla a curvatura local.  
A **Tabela 1** abaixo compara estudos-chave em matemática do crochê (curvatura/ superfície). 
 
| Autoria                   | Ano  | Abordagem                             | Aplicabilidade                  | Limitações                                    |
| ------------------------- | ---- | ------------------------------------- | ------------------------------- | --------------------------------------------- |
| Taimiņa & Henderson | 2001 | Crochê do plano hiperbólico; crescimento exponencial de pontos (baseado na circunferência hiperbólica) | Demonstrações educativas de geometria não-euclidiana | Foco em educação; uso de ponto fixo (altura), não trata variação de tensão |
| Osinga & Krauskopf        | 2004 | Crochê do atrator de Lorenz (modelo caótico); segmentação topológica  | Exemplo avançado de modelagem topológica (Lorenz) | Específico do atrator de Lorenz; não generaliza para qualquer forma |
| Kekkonen et al.       | 2023 | Cálculo de circunferências em geometria plana, esférica e hiperbólica aplicadas ao crochê; fórmula geral de aumentos espaçados | Modelagem precisa de formas de curvatura constante (plano, esfera, hiperb.) | Assume crochê ideal (pontos regulares, tensão constante); requer medidas de ponto (w,h) |
| Catenóide/Helicoide (Kekkonen)  | 2023 | Uso de superfície mínima de revolução; padrão de crochê com aumentos regulares | Formas de catenóide/helicoide rígidas (projetos estéticos e educativos) | Trata apenas superfícies de revolução simétricas; exige crochê contínuo com encaixes |
| IMPA (Notícia)             | 2018 | Enfatiza geometria do crochê (hiperbólico) em educação científica | Contexto brasileiro de divulgação; relevância didática | Fonte de divulgação, sem modelo matemático detalhado |
 
## 2. Relação Pontos–Raio (Estudos Experimentais)  
 
Não há publicações acadêmicas dedicadas a quantificar *empiricamente* a relação pontos/raio no crochê. Em vez disso, a prática artesanal e guias de padrões oferecem orientações qualitativas. A fórmula básica (do disco plano) já indica $N(r)\approx2\pi r h/w$. Por exemplo, para um fio-agulha padrão da categoria «worsted» (#4) costuma-se obter ~21–32 pontos de *single crochet* em 10 cm, implicando $w\approx0{,}5$ cm. Assim, um círculo de 30 pontos teria raio $\approx30\times0{,}5/(2\pi)\approx2{,}4$ cm. Guias manuais de crochê sugerem padrões como iniciar com “anel mágico de 6 pontos e aumentar 6 por volta” para manter a planicidade (baseado na fórmula acima). Para obter formas esféricas, geralmente segue-se algo como 6, 12, 18, … pontos (incrementando 6 cada volta) até certo ponto, então mantém-se estável e depois diminui simetricamente – embora tais regras sejam heurísticas.  
 
Estudos de tricô medem *gauge* por amostras retangulares e analisam esticamento; analogamente, um protocolo de crochê circular poderia medir diâmetro/raio após um número fixo de carreiras. Por exemplo, criar sequências de carreiras 6,12,18,… pontos (mantendo tensão constante) e medir o diâmetro resultante fornece dados para ajustar $w,h$. Em resumo, usaremos o modelo **geométrico médio** (ignorando variações de tensão do artesão) – ou seja, pressupondo $w$ e $h$ constantes por padrão – e trataremos desvios percentuais (variação humana) como ruído. Na prática, recomenda-se calibrar estes parâmetros experimentalmente (ver seção 8).  
 
## 3. Simulação de Tecido (Tricô/Crochê)  
 
A literatura de simulação têxtil é vasta, porém quase toda focada em tricô ou tecidos malhados. Dois níveis principais surgem:  
 
- **Simulações de laçada/yarn-level:** Kaldor et al. (SIGGRAPH 2008) modelam cada fio de tricô como um tubo B-spline inextensível com resistência à flexão e atrito. Essa abordagem física detalhada captura comportamentos realistas (extensibilidade, enrugamento) mas é computacionalmente cara. Singal et al. (Nature Comm 2024) desenvolvem um modelo constitutivo que relaciona a topologia local de pontos à elasticidade emergente do tecido. Esses estudos confirmam que as propriedades macroscópicas dependem da geometria local dos pontos, independente do material do fio.  
- **Modelos simplificados / campo médio:** Para o nosso MVP, simulações completas de fios são impraticáveis. O ideal é um modelo contínuo médio: por exemplo, tratar cada carreira circular como um “anel” de tensão uniforme, cuja expansão ou contração é governada pela contagem de pontos. Em trabalhos de tricô gráfico (Igarashi 2008) usa-se simulador simples de malha para prever forma final. Poderíamos adotar um “simulador físico elementar”: cada volta é um torus de raio $R(r)$, ajustado por penalidades para manter continuidade entre voltas e respeitar uniões. Esses métodos seriam baseados em massa-mola entre voltas ou até regiões homogêneas. Em síntese, o recomendado é usar um modelo *em malha de superfícies desenvolvíveis* – usando as sequências de pontos para construir uma superfície rotacional (como disco cônico), em vez de simular loops abertos.  
**Tabela 2** abaixo compara abordagens relevantes de simulação e inverse-design têxtil. 
 
| Autoria             | Ano  | Abordagem                                   | Aplicabilidade                   | Limitações                                       |
| ------------------- | ---- | ------------------------------------------- | -------------------------------- | ------------------------------------------------ |
| Kaldor et al.      | 2008 | Simulação “yarn-level” (cada fio como tubo B-spline com restrição inextensível) | Tricô em detalhes; inspecção de deformações pequenas | Altíssimo custo computacional; exige descrição completa de loops; não direto para crochê circular sem adaptação |
| Singal et al.   | 2024 | Modelo constitutivo multi-escala (envolve experimento+simulação) ligando topologia de pontos à resposta elástica | Tecidos têxteis programáveis (metamateriais); prevê rigidez sem depender do fio | Foco em comportamento elástico de larga escala, não em geometria de forma; aplica principalmente a tricôs planos |
| Igarashi et al. | 2008 | Pipeline gráfico: segmentação do modelo 3D, contornos isotéricos, amostragem e geração automática de diagrama de tricô em folhas de ponto | Converte superfície 3D em padrão de tricô; simula volume de tricô | Voltado para tricô animalistas; segmentação manual; usa simplificações de malha; não pensado especificamente para crochê |
| Sheng et al.      | 2025 | Aprendizado profundo para “reverse knitting”: de imagem de tecido real a instruções de tricô (stitch labels) | Automação de produção têxtil via visão computacional; extração de padrões (tricotagem) | Foco em visão 2D → padrão, não em forma 3D; usa redes neurais específicas (CNN); ainda não direcionado ao crochê |
 
Para o modelo de **crochê circular**, podemos nos inspirar nos métodos acima descartando os detalhes de loop: usar apenas contagem de pontos e parametrização de superfície. Por exemplo, adotar o **método dos contornos** de Igarashi: cobrir o modelo com faixas circulares e mapear para voltas de pontos. A simulação resultante seria muito simplificada (ex.: “esticando” um cilindro ou esfera). O importante é manter consistência de conectividade de pontos entre peças unidas (ver abaixo ponto 6).  
 
## 4. Geometria Diferencial: Aumentos vs Curvatura  
 
Em geometria diferencial, a curvatura Gaussiana $K$ local de uma superfície gira em torno de alterações no perímetro intrínseco. No crochê circular simétrico, $K$ pode ser aproximada por diferenças no número de pontos entre carreiras: uma fórmula discreta aproximada é  
\[
K \sim \frac{\bigl(N(r+1)-2N(r)+N(r-1)\bigr)}{2\pi\,h^2}\!,
\]  
que relaciona aumentos localizados a curvatura (com $h$ a altura de carreira). Intuitivamente: se a cada volta adicionamos muitos pontos (grande segunda diferença), geramos curvatura *negativa* (como em um laço hiperbólico); se adicionamos poucos pontos (ou nada), gera-se curvatura *positiva* (como numa esfera). 
 
Por exemplo, quando Kekkonen calcula o padrão de esfera crocheted, observa-se que “deve-se adicionar menos pontos por volta do que no disco plano” – o que faz $\Delta N(r)$ decair com $r$, resultando em curvatura positiva constante. Em contraste, Taimiņa adiciona constantemente pontos extras no plano hiperbólico, mantendo $\Delta N(r)\approx c>0$ fixo, e obtém curvatura negativa constante. Assim, matematicamente, os **aumentos uniformes** implicam $K<0$, aumentos decrescentes implicam $K>0$, e *nenhum aumento* ($\Delta N=0$) implica $K=0$. Essa relação pode ser refinada via Teorema de Gauss-Bonnet ou comparação de circunferências intrínsecas. Em resumo, a curvatura local $\kappa$ do crochê circular pode ser estimada pelo gradiente dos pontos por volta, e a curvatura Gaussiana por sua segunda diferença normalizada.  
 
## 5. Algoritmos Forma→Receita (Reverse Engineering)  
 
Papel central na literatura recente. Dois estilos principais emergem: análise geométrica clássica e abordagem baseada em aprendizado:  
 
- **Métodos geométricos clássicos:** Igarashi et al. (2008) desenvolveram um método para tricô: a superfície 3D é segmentada em patches (cada patch será tricotado circularmente), depois traçam-se “isocontornos” em intervalos regulares. Esses contornos são amostrados e conexões de vértices formam um malha 2D de pontos que corresponde às carreiras circulares. A partir disso, o sistema gera um diagrama de instruções de tricô. Em essência, ele inverte o processo: pega a forma, captura seções transversais (contornos) e converte em sequência de pontos (aumentos/diminuições) que produzem a forma. Limitações: segmentação manual e foco em tricô, mas o conceito de “envolver com faixas e amostrar” é aplicável.  
- **Aprendizado de máquina para reverse-engineering:** Alguns trabalhos visam “receita a partir da peça”. Por exemplo, Sheng et al. (MDPI 2025) definem *reverse knitting* como pipeline de visão computacional: d
e **imagem 2D** de tecido geram *rótulos de pontos* (stitch labels) para máquina de tricô. Usam CNNs para reconhecimento de padrões. Embora se concentrem em tricô industrial e imagens de superfície, o conceito é relevante: converter caracterização visual em instruções. Para nosso caso de crochê 3D, seria análogo usar reconstrução 3D (ou visualização do modelo paramétrico) como entrada e produzir contagens por carreira.  
 
Tabela 3 resume trabalhos de shape→padrão. Notamos que, até onde pesquisado, não há algoritmo público específico para crochê (apenas tricô). As ideias de segmentação, contorno e representação de pontos consecutivos são as mesmas.  
 
| Autoria                    | Ano  | Abordagem                          | Aplicabilidade                         | Limitações                                |
| -------------------------- | ---- | ---------------------------------- | -------------------------------------- | ----------------------------------------- |
| Igarashi et al. (Knitting a 3D Model) | 2008 | Pipeline gráfico (segmenta, contornos isotéricos, amostragem, mescla em malha e padroniza instruções) | Geração automática de padrão de tricô para modelos 3D complexos | Segmentação manual; focado em tricô circular; não lida diretamente com crochê ou costura de patches |
| Sheng et al. (Reverse Knitting)    | 2025 | Rede neural CNN para imagens de tricô → etiquetas de ponto (padrão) | Automação da extração de padrões de tricô em ambientes industriais | Requer grande base de dados de imagens; aplica-se a 2D (foto) e não a formas 3D; foco em tricô visual |
 
## 6. União/Intersecção de Partes Paramétricas e Junção de Pontos  
 
Em CSG (Constructive Solid Geometry), uniões/intersecções de primitives 3D são bem estudadas (por exemplo, bibliotecas como CGAL ou Polygonica fornecem algoritmos robustos). Para o MVP, pode-se simplesmente aproximar as primitivas (esfera, cilindro) por malhas de triangulação e aplicar operações booleanas padrão (não mostramos detalhes aqui).  
 
O desafio é converter o resultado booleano em uma sequência de pontos de crochê sem costura aparente. Em termos práticos, ao **unir** duas peças (p.ex., um cilindro no corpo de uma esfera), as bordas anexas devem ter contagens de pontos coincidentes. Uma estratégia é: se dois contornos terem $N_1$ e $N_2$ pontos distintos, inserir aumentos ou diminuições artificiais para igualar ou suavizar a transição (por exemplo, usar $\mathrm{m.c.d.}(N_1,N_2)$ como novo divisor de contorno e redistribuir pontos). Tecnicamente, isso equivale a “costurar sem gap”: um método é o *join-as-you-go*, onde se vai unindo pontos com pontos (ex. ponto baixíssimo) enquanto crocheta. No MVP, basta garantir que nas divisões da geometria (intersecção), dividimos as voltas de forma que o número de pontos seja compatível nos dois lados. Em seguida, ao simular, usa-se pontos “neutros” (p.ex. correntinhas de ligação) ou inserções de uma carreira extra ao redor da junção. A implementação poderia: (a) identificar o contorno comum no mesh resultante; (b) parametricamente “costurar” os pontos desses contornos (mesclando N1 e N2); (c) inserir operações de junção (tipo “colar”) na sequência de pontos.  
 
Em suma, não há referências acadêmicas diretas para crochê 3D nesse ponto, mas adotamos práticas de CSG para geometria e técnicas de costura do crochê artesanal. A unidade básica permanece a sequência de cada corrente circular, e a união corresponderá a concatenar ou mesclar essas sequências com ajustes locais de aumentos/diminuições.  
 
## 7. Modelo Matemático Simplificado para o MVP  
 
Baseado nas pesquisas acima, propomos um modelo simples de hipóteses:  
- **Fio/agulha fixos:** fixar um tipo de fio e tamanho de agulha padrão (por exemplo, fio cat. 4, agulha 4.5 mm), estabelecer $w$ (largura) e $h$ (altura) médios constantes.  
- **Propriedades do ponto:** cada ponto ocupa área ~ retangular $w\times h$. Modelamos o tecido como uma superfície de revolução sem espessura, de raio médio por carreira.  
- **Mapeamento pontos→raio:** dada a sequência de pontos por volta $N(r)$, o raio extrínseco previsto é  
\[
R(r)\approx \frac{N(r)\,w}{2\pi}\,,
\]  
isto é, assume-se que o perímetro cruzado da volta $r$ seja $N(r)\,w$. Esse é o modelo médio: por exemplo, se $N(r)=6r$ (aumentos uniformes de 6) e $w=0{,}5$ cm, tem-se $R(r)=\frac{6r\cdot0{,}5}{2\pi}\approx\frac{3r}{2\pi}$. (Na prática, poderíamos usar o modelo intrínseco $R_{\rm intr}(r)=r\,h$ e converter via relações esférica/hiperbólica se estivermos modelando esfera/hiperboloide.)  
- **Curvatura:** a curvatura Gaussiana local estimada é $\Delta^2 N(r)/(2\pi h^2)$ (ver item 4). Como está implícito em $R(r)$ ser função de $N(r)$, podemos derivar incrementalmente o perfil. Em termos discretos, $\kappa_{\rm Gauss}(r)\approx\frac{N(r+1)-2N(r)+N(r-1)}{2\pi\,h^2}$.  
- **Volume:** aproximamos o volume integrando seções circulares:  
\[
V \approx \sum_{k=1}^{r_{\max}} \pi \bigl[R(k)\bigr]^2\,h\,. 
\]  
(Onde $h$ é a espessura por carreira).  
**Erro e sensibilidade:** Variações humanas (tensão de ponto) agem como ruído em $w$ e $h$. Se considerarmos erros até ±10% em $w,h$, isso induz erros lineares de ~10% em $R$ e de ~20% em $V$. Podemos estimar intervalos de confiança calibrando $w,h$ com múltiplas amostras (veja seção 8). A incerteza total será $\mathcal{O}(\sigma_w/w)$ no raio e $\mathcal{O}(2\sigma_w/w)$ no volume, assumindo $\sigma_h/h$ similar a $\sigma_w/w$. Tolerâncias aceitáveis podem ser definidas a partir da variação típica de pontos de artesãos.  
 
**Resumo do modelo:** f(round)$\to$ número de pontos $N$, então:  
- Raio estimado $R\approx\frac{N\,w}{2\pi}$.  
- Curvatura média pela segunda diferença de $N$.  
- Volume pela soma de seções $\pi R^2 h$.  
Essas relações discretas permitem implementar rapidamente o MVP e ajustar parâmetros via calibragem empírica.  
 
## 8. Protocolo Experimental de Calibração  
 
Para determinar os parâmetros de escala e testar o modelo, propõe-se um protocolo de experimentação padrão:
 
1. **Escolha do fio e agulha de referência:** Selecionar um fio (categoria padronizada, ex. “worsted”) e agulha (ex. 4.5 mm). Registrar marca e densidade do fio (tex/wpi).
2. **Teste de gauge circular:** Crochetar amostras circulares controladas. Ex.: iniciar com anel mágico de 6 pontos baixos, depois gerar várias amostras seguindo sequências conhecidas. Por exemplo:  
   - *Amostra Disco*: 6,12,18,24,30 pontos (aumentos de 6 cada volta, sem voltagem). Para cada amostra, medir diâmetro externo após N voltas.  
   - *Amostra Cilíndrica*: fazer tubo sem aumentos (ex.: iniciar 30 pontos, manter constante por 20 voltas), medir diâmetro.  
   - *Esfera simulada*: 6,12,18,24,30,30,30,24,… (um exemplo de padrão esférico): medir diâmetro em cada volta, comparando com modelo teórico.  
3. **Medições:** Usar instrumentos precisos (calibrador digital, régua milimétrica) para medir diâmetro/raio de cada amostra. Repetir 5–10 vezes cada padrão para obter média e desvio-padrão.  
4. **Ajuste dos parâmetros:** Com os dados (N, R medido), ajustar $w$ e $h$ via regressão linear (ou métodos de otimização). Por exemplo, ajustar $w$ de $R \approx Nw/(2\pi)$ para as amostras planas. Ajustar $h$ de $R_{\rm intr}=r\,h$ usando amostras em sequência. Calcular coeficiente de determinação $R^2$ para validar linearidade.  
5. **Análise estatística:** Determinar intervalos de confiança para $w,h$ e avaliar sensibilidade. Testar ajustes adicionais (e.g. incluir correção de termo constante se necessário).  
6. **Dataset de validação:** Armazenar pares $(N,r)\to R_{\rm medido}$ para diferentes padrões, criando um conjunto de dados de validação. Esse dataset servirá para validar o modelo preditivo do MVP (comparando $R_{\rm pred}$ vs $R_{\rm medido}$).  
Este protocolo baseia-se em práticas de teste de gauge da indústria têxtil adaptadas para crochê circular. Com esses dados, poderemos calibrar $w,h$ e quantificar incertezas, assegurando que o MVP use valores realistas iniciais.  
 
## 9. Fontes de Dados e Referências Prioritárias  
 
As principais referências utilizadas neste estudo estão listadas nas Tabelas 1–3. Priorizamos **fontes primárias** (artigos científicos, livros) e inclusão de links/DOI: por exemplo, Igarashi 2008 (DOI:10.2312/PG/PacificGraphics08/327-331) e Singal 2024 (DOI:10.1038/s41467-024-46498-z). Citações específicas foram feitas diretamente dos textos abertos (veja legendas ). Embora poucas sejam em português, incluímos fonte nacional de divulgação (IMPA 2018) para enfatizar aspectos geométricos. Não existem bases de dados padronizadas de formas crocheteadas; portanto, criamos *nosso próprio dataset experimental* conforme protocolo acima. Como fontes de dados complementares, usaremos textos técnicos de crochê (patrones) e guias de “gauge” da indústria (Craft Yarn Council), para orientar valores padrão de $w,h$.  
 
## 10. Entregáveis do MVP  
 
Para apoiar o desenvolvimento do MVP, recomenda-se produzir os seguintes artefatos:  
 
- **Documentação Matemática:** Relatório (este mesmo) com fórmulas, hipóteses e resultados de pesquisa. Incluir sumário das equações de mapeamento $N\to R,K,V$.  
- **Tabelas Comparativas:** Tabelas como as acima (modelos de crochê, simulação, shape→padrão) para fácil referência técnica.  
- **Algoritmo/Pseudocódigo:** Descrição passo-a-passo de conversão parâmetro→receita. Ex.: dado (tipo, dimensões) do primitivo, gerar sequência $N(r)$; funções para união/intersecção; método de mesclagem de contornos; controle de volta “join-as-you-go”.  
- **Modelo de Dados de Calibração:** Tabela ou banco de dados com pares (N,R) medidos, folhas de cálculo com ajuste linear de $w,h$.  
- **Fluxograma (Mermaid):** Diagrama ilustrando o pipeline (modelo paramétrico → sequência de pontos → superfície 3D prevista → validação).  
- **Mockups UI:** Esboços de interface do editor 3D (p. ex. esferas/cilindros paramétricos com controles de aumentos). Pode incluir imagens *renderizadas* básicas.  
- **Implementação POC:** Código inicial (por exemplo em Three.js ou similar) que: (i) constrói primitivas paramétricas, (ii) aplica booleans, (iii) gera sequência de pontos e superfícies discretas, (iv) exibe formas 3D previstas.  
- **Dataset de Validação:** Conjunto de exemplos (par de modelo paramétrico, padrão gerado) e suas formas físicas correspondentes (fotografias e medidas) para testar precisão.  
Esses entregáveis concretizam o planejamento do MVP e permitem iterar entre teoria e prática, conforme ilustrado no diagrama a seguir:
 
```mermaid
flowchart LR
    A(Modelo Paramétrico<br/>(esfera/cilindro + operações)) --> B{Geração de<br/>Sequência de Pontos}
    B --> C(Predição da<br/>Superfície 3D)
    C --> D(Validação Física<br/>(comparação com amostras))
    style A fill:#eef,stroke:#333,stroke-width:1px
    style B fill:#efe,stroke:#333,stroke-width:1px
    style C fill:#fee,stroke:#333,stroke-width:1px
    style D fill:#ffe,stroke:#333,stroke-width:1px
```
 
Esse pipeline conecta os modelos paramétricos de entrada às instruções de crochê e, em seguida, compara a forma prevista com o objeto físico; ciclo importante para ajustar o modelo teórico com dados reais.  
 
**Referências:** As afirmações e fórmulas acima são respaldadas pelas fontes citadas ao longo do texto (ex.: Kekkonen 2023, Kaldor 2008, Igarashi 2008, Singal 2024, e outras). Quando disponível, incluímos DOI ou link direto. Notamos que certas suposições (fio/agulha não especificados) são inevitáveis: propomos valores padrão como ponto de partida (ex.: fio worsted nº4, agulha 4.5 mm) e registraremos todas as hipóteses no relatório final para futuras refinações.
 