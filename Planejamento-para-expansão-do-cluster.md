# Introdução

Neste documento estão apresentadas necessidades, justificativas e projetos para a **expansão** e **atualização** do
cluster do LTHN no ano de 2024. Os termos foram usados de propósito: **atualização** é utilizada quando se tratam de mudanças nos equipamentos existentes e **expansão** é utilizada quando se trata de novos equipamentos e módulos a serem adquiridos.**


A descrição um pouco mais detalhada dos *workflows* das atividades de cálculo científico realizadas no LTHN 
é importante para a melhor compreensão das necessidades de expansão do cluster do LTHN e como as propostas 
para essa expansão se relacionam às atividades realizadas.


# Software

Atualmente sáo utilizados cinco diferentes softwares nos dois domínios de pesquisa do LTHN:

**Termo-hidráulica/CFD**

- ANSYS CFX
- OpenFOAM
- StarCCM

**Neutrônica**

- Serpent
- OpenMC

## Termo-hidráulica/CFD

O *workflow* de simulações CFD pode ser simplificado em quatro etapas distintas: 1) geração de malha, 2) modelagem do problema, 3) simulação e 4) pós-processamento. Algumas delas exigem mais poder computacional, especialmente as etapas 1 e 3. A seguir detalhamos as etapas uma a uma.

1. De modo a resolver problemas mais complexos/detalhados, é necessário gerar malhas mais finas. O processo de geração das malhas é exigente quanto ao consumo de memória RAM, sendo que alguns geradores de malha tiram proveito de processadores multi-core. Os geradores de malhas são, muitas vezes, parte 
do sistema maior de simulação. Esta etapa inicial é geralmente feita em máquinas *desktop* com utilização de interface gráfica.

2. A modelagem consiste em estabelecer "a física do problema" para o modelo geométrico e a malha equivalente. Deve ser feito cuidadosamente mas não é computacionalmente exigente. Este é o processo mais humano do *workflow*. É feito em máquinas *desktop* onde o cliente do sistema CFD é executado.

3. A simulação é, em última instância, o processo de solução do problema. É nesta etapa que todo o poder computacional é utilizado para a solução das equações diferencias em forma de matrizes e quando os métodos númericos adequados sáo utilizados. A etapa de simulação é tão exigente quanto a disponibilidade de recursos computacionais. A exigência de memória pode ser tal que o problema fique inviável. Isso é evitado com um controle do tamanho da malha gerada na etapa de geração da malha (1). A etapa de simulação é realizada no cluster, no maior número possível de núcleos e máquinas. O volume de dados gerados pode ser grande, a ponto da necessidade de sistemas de entrada/saída dedicados (ainda não previsto no sistema de cluster do LTHN).

4. O pós-processamento consiste na análise de dados obtidos na simulação (4). Essa etapa pode ser automatizada em alguns casos (tratamento de dados por software). Geralmente os dados (ou parte deles) sáo copiados do sistema de cluster para uma máquina *desktop* onde sáo realizadas as análises. Cabe ressaltar que a visualização de dados é muitas vezes computacionalmente exigente, obrigando o uso de placas de vídeo robustas somadas a uma quantidade de memória RAM superior ao normalmente encontrada em máquinas *desktop* padrão.

### Neutrônica

O processo de simulação neutrônica é similar ao do CFD, mas (geralmente) sem a etapa de geração de malha. Na vasta maioria das simulações neutrônicas as geometrias do modelo a ser simulado são geradas pelo método CSG (*Constructive Solid Geometry*). Neste método, a geometria é descrita e construída por sucessivas operações matemáticas entre sólidos. Há também o uso de repetições (*lattices*) para estruturas formadas por muitos elemenetos idênticos. Importante ressaltar que hoje já são realizadas simulações neutrônicas utilizando-se de malhas de diversos tipos. Entretanto, quase sempre, neste tipo de simulação as malhas são geradas para simulações CFD e depois utilizadas para capturar os fenômenos neutrônicos. Isso dito, podemos dividir o *workflow* tipico na neutrônica em 3 etapas: 1) modelagem, 2) simulação e 3) pós-processamento/análise.

1. A modelagem consiste tanto em construir a geometria quanto em definir as características físicas do modelo a ser simulado. Frequentemente é necessário gerar seções de choque microscópicas específicas para determinado modelo ou a temperaturas específicas para outros modelos. Neste caso, o processo ganha muito em complexidade e, em alguns casos, esta etapa pode até mesmo ser considerada uma etapa anterior de pré-processamento. Geralmente esta etapa (com ou sem a geração de seções de choque específicas) é feita em uma máquina *desktop*. A geração de seções de choque pode exigir mais memória RAM do que numa máquina *desktop* padrão ou, eventualmente, ser feita no próprio cluster caso os softwares para isso sejam compatíveis e/ou estejam disponíveis.

2. A etapa de simulação é feita no cluster. O método de Monte Carlo é considerado "embaraçosamente paralelo" no jargão de Computação. Isso quer dizer, na prática, que os processos de simulação são totalmente independentes o que faz com que a simulação neutrônica por esse método seja tão precisa quanto mais histórias possam ser simuladas. E, obviamente, com mais poder computacional, mais delas podem ser simuladas. Entretanto, há complicadores para simulações neutrônicas de queima, onde se queira simulaor o inventário isotópico de determinado material. Isso ocorre pela natureza das seções de choque microscópicas, que não apenas têm que ser calculadas a priori, mas que não possuem funções matemáticas para descrevê-las. Isso faz com que um *enorme* volume de dados seja necessário para levar a cabo simulações. O software Serpent, especificamente, exige grande quantidade de memória RAM para executar algumas das simulações propostas no âmbito do LTHN. A tal ponto que, com os equipamentos atuais, já não é possível levar a cabo alguns dos trabalhos científicos propostos.

3. O pós-processamento é, provavelmente, o processo menos complexo das simulações neutrônicas. Quase sempre é feito em máquinas *desktop* padrão com capacidade para executar scripts e/ou pequenos programas de análise de dados. Assim como a etapa equivalente nas simulações CFD, caso seja esperada visualização de dados - em especial de simulações com malhas - uma placa gráfica de alto desempenho passa a ser desejável/necessária.


### CFD + neutrônica = Física acoplada

A evolução computacional oferece a possibilidade de acoplar ambos os fenômenos físicos apresentados. Grosso modo, são chamados cálculos acoplados quando é usado um software para cálculo CFD e outro para neutrônica e ambos se comunicam de modo a capturar as influências de um fenômoeno no outro. Nestes casos, a complexidade cresce não só pela demanda computacional mas também pelo detalhamento na comunicação entre softwares e suas demandas computacionais. Dois software rodando ao mesmo tempo são duas demandas de memória RAM ao mesmo tempo. O sistema de cálculos, em outras palavras, o cluster, deve ser capaz de lidar com essas demandas.

### GPGPUs

A sigla GPGPU significa *General Purpose Graphical Processing Unit*, ou Unidades de Processamento Gráfico de Uso Geral. Mais simples do que a sigla é a explicação do seu significado: este é o termo usado para o uso de placas gráficas (ou placas de vídeo) para processamento de dados. As placas de vídeo, 
até outrora utilizadas para exibir a saída gráfica dos computadores, se mostraram excelente alternativa para o processamento de dados de alto desempenho. 
Suas características de processamento vetorial e alto desempenho em operações/Watt as tornaram atrativas para além da exibição de gráficos.

Com dois dos softwares atualmente empregados no LTHN habilitados a tirar proveito deste tipo de hardware (também chamados de aceleradores), a aquisição 
de novas máquinas/nós dotados de placas gráficas (comumente chamadas de GPUs) permitirá uma aumento na capacidade de computação científica do cluster 
do LTHN imediatamente, além de oferecer possibilidades de linhas de investigação científica com o uso de GPUs.

## O cluster

![Cluster LTHN\label{cluster}](https://github.com/vitorvas/pp-cluster2/blob/master/images/cluster-rede.svg.png)

---

## Atualização

### Máquinas existentes

Na figura \ref{cluster} é possível ver ao lado direito da imagem os oito *cluster nodes*. Todas são máquinas idênticas. Esses equipamentos são expansíveis, de modo que é possível uma melhora inicial da capacidade do cluster sem grandes investimentos. Os nós contam hoje com:

- 8 pentes de memória DIMM de 4Gb de capacidade, todas DDR4 e de 2400Mhz.
```
DIMM, 4GB, 2400, 1RX8, 4G, DDR4, R | Quantidade:8 
```

#### Memória RAM

O projeto de expansão consiste em aproveitar todas as memórias disponíveis hoje nos 8 nós (8x8x4Gb) e instalá-las em apenas 4 nós, 
obtendo 4 máquinas com 64Gb de RAM cada e utilizando todos os *slots* disponíveis. Essa etapa da expansão ocorre sem custos, apenas remanejando 
memória RAM já disponível. Paralelamente, se pretende adquirir 16 módulos de memória compatíveis de 32Gb da capacidade instalando-se 4 desses módulos 
nos nós que tiveram sua memória removida, totalizando 128Gb para cada nó. A configuração final do sistema para esta expansão seria:

| Nós | Memória total por nó | n de módulos | RAM por módulo |
| --- | ---                  | ---          | ---            |
| 4   | 32 Gb                | 8            | 8 Gb           |
| 4   | 128Gb                | 4            | 32 Gb          |

- [Link para cotação](https://www.kingstonstore.com.br/products/ksm26ed8-32hc) 

O custo previsto para essa expansão é de 16xR$1500,00 = R$24000,00.

#### Memória de armazenamento (*hard-disks*)

> [!NOTE]
> André, se você já tiver os preços dos SSDs a gente já coloca aqui fazendo a conta de 3 por máquina. Ou seja, 24 SSDs pra gente botar RAID
> em cada uma das máquinas atuais. Pras máquinas novas a gente já pode especificar que elas venham com 3 HDs.

No modelo de servidor Precision Rack 7910, são necessários "estojos" que servem para acomodar os díscos rígidos e permitirem o encaixe destes no 
servidor. Ocorre que os estojos são caros, chegando a custar algumas vezes o valor de um disco rígido. Dessa forma, o cluster opera apenas com um 
disco rígido por nó, longe da situação ideal.

O problema dos estojos foi resolvido com o projeto e confecção de um estojo similar construído via impressão 3D. Dessa forma, hoje temos a capacidade 
de instalar até 8 discos rígidos por nó, bastando apenas a impressão dos estojos. Desse modo, não há mais impedimentos técnicos para implementar um 
sistema RAID de redundância de informação no cluster LTHN. Para isso consideramos um sistema RAID4 e serão necessários 3 discos rígidos por nó, 
totalizando:

```
3 discos x 8 nós = 24 discos rígidos SSD de 480Gb.
```

### *Switch

> [!WARNING]
> Precisamos mesmo? As máquinas podem voltar a usar a conexão de 10Gbits (uma para cada nó). Eu preciso ler mais sobre o *Gluster* para conseguir especificar isso. Sobre tudo se colocármos RAID3, RAID4 ou RAID5 como pretendemos.

---

## Expansão

> [!NOTE]
> Temos que detalhar aqui.

### Novas máquinas

### Servidor 2 (ou *player2*)

### *Desktops*

Certamente o eixo mais simples na expansão da capacidade produtiva do LTHN, pretende-se a aquisição de 6 máquinas Desktop com capacidade gráfica 
dedicada mas de médio porte. Esses equipamentos serão destinados ao trabalho de dia-a-dia nas etapas pré e pós simulação, visualização (de modelos menos complexos), prototipação de malhas e demais atividades científicas (redação, preparação de apresentações, etc.).


