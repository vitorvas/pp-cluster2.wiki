# Introducáo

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
- OpenMC (inicial)

## CFD

O *workflow* de simulações CFD podem ser simplificados em quatro etapas distintas: 1) geração de malha, 2) modelagem do problema, 3) simulação e 4) pós-processamento. Algumas delas exigem mais poder computacional, especialmente as etapas 1 e 3. A seguir detalhamos as etapas uma a uma.

- De modo a resolver problemas mais complexos/detalhados, é necessário gerar malhas mais finas. O processo de geração das malhas é exigente quanto à memória RAM, podendo ou náo ser táo exigente quanto à capacidade de processamento, que por vezes - de acordo com o gerador de malhas usados - pode ser feito em paralelo ou náo. Essa etapa


### GPGPUs