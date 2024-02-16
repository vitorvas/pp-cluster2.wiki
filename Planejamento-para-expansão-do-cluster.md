# Introdução

Neste documento estão apresentadas necessidades, justificativas e projetos para a expansáo do
cluster do LTHN no ano de 2024

# Software

Atualmente sáo utilizados 5 diferentes softwares nos dois domínios de pesquisa do LTHN:

**Termo-hidráulica/CFD**

- ANSYS CFX
- OpenFOAM
- StarCCM

**Neutrônica**

- Serpent
- OpenMC

## CFD

O *workflow* de simulações CFD podem ser simplificados em quatro etapas distintas: 1) geração de malha, 2) modelagem do problema, 3) simulação e 4) pós-processamento. Algumas delas exigem mais poder computacional, especialmente as etapas 1 e 3. A seguir detalhamos as etapas uma a uma.

1. De modo a resolver problemas mais complexos/detalhados, é necessário gerar malhas mais finas. O processo de geração das malhas é exigente quanto à memória RAM, podendo ou náo ser táo exigente quanto à capacidade de processamento, que por vezes - de acordo com o gerador de malhas usados - pode ser feito em paralelo ou náo. Essa etapa é geralmente feita em máquinas *desktop* com utilização de interface gráfica.

2. A modelagem consiste em estabelecer "a física do problema" para o modelo geométrico e a malha equivalente. Deve ser feito cuidadosamente mas náo é computacionalmente exiginte. Este é o processo mais humano do *workflow*. É feito em máquinas *desktop* onde o cliente do sistema CFD é executado.

3. A simulação é, em última instância, o processo de solução do problema. É nesta etapa que todo o poder computacional é utilizado para a solução das equações diferencias em forma de matrizes e quando os métodos númericos adequados sáo apresentados. A etapa de simulação é tão exigente quanto a disponibilidade de recursos computacionais. A exigência de memória pode ser tal que o problema é inviável. Isso é evitado com um controle do tamanho da malha gerada na etapa de geração da malha (1). A etapa de simulação é realizada no cluster, no maior número possívei de núcleos e máquinas. O volume de dados gerados pode ser grande, a ponto da necessidade de sistemas de entrada/saída dedicados (ainda não previsto no sistema de cluster do LTHN).

4. O pós-processamento consiste na análise de dados obtidos na simulação (4). 




### GPGPUs