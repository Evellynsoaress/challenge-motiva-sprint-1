# Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)
## Challenge 2026.2 — Motiva | Sprint 1

> **Objetivo:** propor uma solução para transformar dados operacionais de equipamentos rodoviários em diagnósticos rastreáveis e prioridades de manutenção orientadas por risco.

---

## 1. Identificação da equipe

- **Equipe:** [PREENCHER NOME DA EQUIPE]
- **Integrantes e RMs:**
  - [NOME COMPLETO] — RM [NÚMERO]
  - [NOME COMPLETO] — RM [NÚMERO]
  - [NOME COMPLETO] — RM [NÚMERO]
  - [ADICIONAR OU REMOVER LINHAS CONFORME A EQUIPE]

---

## 2. Contexto do desafio e definição do problema

A Motiva opera infraestrutura de mobilidade que depende de equipamentos tecnológicos para acompanhar o tráfego, informar os usuários e apoiar o atendimento de ocorrências. Entre esses equipamentos estão câmeras de Circuito Fechado de TV (CFTV), Painéis de Mensagens Variáveis (PMV), Sistemas de Análise de Tráfego (SAT), estações ou sistemas de coleta de dados meteorológicos (SCA) e dispositivos de comunicação de emergência (Callbox).

Esses ativos produzem dados de funcionamento, alarmes, medições, ocorrências e históricos de manutenção. Quando essas informações ficam separadas em sistemas ou planilhas, a equipe operacional pode ter dificuldade para identificar degradações, comparar equipamentos e decidir qual atendimento deve ocorrer primeiro.

O problema central não é apenas detectar se um equipamento está ligado ou desligado. É avaliar sua condição ao longo do tempo, considerar a importância do ativo para a operação e estimar as consequências de uma falha. Um equipamento pode gerar muitos alarmes de baixa gravidade, enquanto outro pode apresentar poucos sinais, mas estar localizado em um ponto de alta criticidade.

### 2.1 Proposta de solução

O Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA) será uma plataforma conceitual que reúne cadastro, telemetria, alarmes, inspeções e manutenções em uma base organizada. A solução calculará indicadores de condição, classificará os ativos em normal, atenção ou crítico e recomendará ações conforme a condição e a criticidade operacional.

A proposta adota quatro princípios:

1. **Centralização:** manter os dados de cada ativo associados a uma identificação única.
2. **Rastreabilidade:** registrar a origem, a data e o histórico de cada informação e recomendação.
3. **Decisão orientada por risco:** considerar condição técnica e impacto operacional, não apenas a quantidade de alarmes.
4. **Apoio ao responsável:** apresentar recomendações justificadas para apoiar a equipe, sem substituir a avaliação técnica e os procedimentos de segurança.

A abordagem está alinhada ao conceito de gestão de ativos ao longo do ciclo de vida apresentado pela ISO 55000:2024, que relaciona a gestão dos ativos aos objetivos e à geração de valor para a organização [1].

---

# FRENTE 1 — CONTEXTO E PROBLEMA

## 3. Equipamentos rodoviários e sua importância

Os sistemas inteligentes de transporte (ITS) reúnem tecnologias de comunicação, monitoramento e processamento de informações utilizadas na operação das rodovias. Documentos públicos de concessões rodoviárias da ANTT apresentam equipamentos como CFTV, PMV, sensoriamento de tráfego e sistemas de análise de tráfego entre os recursos operacionais [2].

### 3.1 Análise de equipamentos — Opção de aprofundamento A

Foram selecionados quatro equipamentos para demonstrar diferentes funções e riscos.

| Equipamento | Função na rodovia | Falhas ou anomalias possíveis | Dados que podem ser monitorados | Impacto da indisponibilidade |
|---|---|---|---|---|
| CFTV — câmeras | Permitir a visualização de trechos, apoiar a identificação de incidentes e acompanhar condições do tráfego | Perda de vídeo, imagem congelada, baixa qualidade, falha de alimentação, falha de comunicação ou desalinhamento | Disponibilidade, qualidade da imagem, perda de conexão, temperatura interna, reinicializações e alarmes | Redução da visibilidade do trecho e atraso na identificação de acidentes, obstáculos ou congestionamentos |
| PMV — painel de mensagens variáveis | Exibir avisos de segurança, alertas e informações sobre as condições da rodovia | Painel apagado, pixels defeituosos, mensagem incorreta, falha de comunicação ou controlador indisponível | Estado ligado/desligado, conectividade, mensagem enviada e exibida, falhas de módulos, consumo elétrico e tempo de resposta | Usuários podem deixar de receber avisos importantes sobre acidentes, obras, bloqueios ou condições adversas |
| SAT — sistema de análise de tráfego | Coletar e analisar dados de fluxo, velocidade e volume de veículos | Sensor sem leitura, contagem inconsistente, perda de comunicação, dados fora de faixa ou falha de processamento | Volume de veículos, velocidade média, ocupação, taxa de perda de dados, disponibilidade e consistência das medições | Decisões operacionais podem ser tomadas com informações incompletas ou incorretas |
| SCA — estação/sistema de coleta meteorológica | Acompanhar condições ambientais que podem afetar a condução e a operação | Sensor de chuva ou temperatura defeituoso, leitura congelada, calibração inadequada ou perda de comunicação | Temperatura, precipitação, umidade, visibilidade quando disponível, tensão de alimentação e atualização das medições | Atraso na identificação de condições ambientais adversas e na adoção de medidas preventivas |
| Callbox — telefone de emergência | Permitir que o usuário solicite ajuda e informe uma ocorrência a partir da rodovia | Falha de áudio, botão inoperante, falta de energia, falha de comunicação ou identificação incorreta do ponto | Testes de chamada, sucesso de conexão, qualidade de áudio, estado do botão, alimentação, localização e histórico de uso | Dificuldade de comunicação do usuário com o atendimento de emergência |

Os dados da tabela são uma proposta de monitoramento do CMA. Nem todos os equipamentos possuem necessariamente todos os sensores ou telemetrias descritos; a disponibilidade depende do modelo instalado e da integração com os sistemas da concessionária.

### 3.2 Relação entre falha, informação e consequência

A identificação de uma anomalia depende da comparação entre o comportamento observado e o comportamento esperado do equipamento.

Exemplos:

- **CFTV:** se a câmera deveria transmitir continuamente, mas apresenta sucessivas interrupções, o CMA registra a quantidade e a duração das perdas de conexão. Uma interrupção prolongada em um trecho crítico deve receber prioridade maior.
- **PMV:** se o sistema registra que uma mensagem foi enviada, mas o painel não confirma sua exibição, existe uma divergência que exige verificação.
- **SAT:** se o sensor deixa de enviar medições ou apresenta valores incompatíveis com o histórico, o sistema sinaliza possível falha de leitura ou comunicação.
- **SCA:** se uma variável permanece exatamente igual por um período incomum, pode existir um sensor travado. O dado deve ser validado antes de ser considerado uma condição ambiental real.
- **Callbox:** se testes periódicos falham ou chamadas não são completadas, o ativo deve ser inspecionado, principalmente quando atende um trecho sem outros meios próximos de comunicação.

### 3.3 Tipos de manutenção

| Tipo | Característica | Exemplo aplicado ao CMA | Limitação |
|---|---|---|---|
| Corretiva | Executada após a identificação de uma falha ou defeito | Substituir uma fonte de alimentação de uma câmera que parou de funcionar | Pode gerar indisponibilidade inesperada e atendimento emergencial |
| Preventiva | Realizada em intervalos planejados ou conforme recomendações técnicas | Inspecionar conexões, limpar lentes e testar chamadas de Callbox em uma periodicidade definida | Pode ocorrer mesmo quando o equipamento ainda apresenta boas condições |
| Preditiva | Utiliza dados de condição e histórico para identificar sinais de degradação e estimar a necessidade de intervenção | Analisar o aumento de perdas de comunicação e reinicializações de uma câmera antes da falha total | Depende de dados confiáveis, histórico suficiente e critérios de análise adequados |

A manutenção preditiva utiliza dados operacionais e monitoramento de condição para identificar sinais de falha antes que ela aconteça. O monitoramento contínuo também permite analisar tendências e detectar mudanças no comportamento do ativo [3][4].

### 3.4 Conclusão da Frente 1

A pesquisa indica que os equipamentos possuem funções diferentes, mas todos podem afetar a segurança, a comunicação ou a qualidade das decisões operacionais. Por isso, o CMA não deve utilizar somente a quantidade de alarmes como critério de prioridade.

A proposta é combinar disponibilidade, qualidade dos dados, frequência de falhas, tempo de indisponibilidade, histórico de manutenção e criticidade do local. Dessa forma, a equipe consegue diferenciar um alerta isolado de uma degradação persistente e direcionar os recursos para os ativos com maior risco operacional.

---

# FRENTE 2 — BASE TÉCNICA E ORGANIZAÇÃO DOS DADOS

## 4. Cadastro e histórico dos ativos

Cada equipamento deverá possuir um identificador único, por exemplo, `CFTV-001`. Esse identificador permitirá relacionar o cadastro, os alarmes, as inspeções e as ordens de serviço.

### 4.1 Atributos propostos para o cadastro

| Grupo | Atributos | Finalidade |
|---|---|---|
| Identificação | ID, nome, tipo, fabricante, modelo e número de série | Identificar individualmente o ativo |
| Localização | Rodovia, trecho, km, sentido, latitude e longitude | Localizar o equipamento e avaliar o contexto operacional |
| Operação | Estado operacional, data da última comunicação e tempo de funcionamento | Acompanhar disponibilidade |
| Condição | Índice de saúde, alarmes ativos, falhas recentes e medições | Avaliar a condição técnica |
| Criticidade | Nível de criticidade e justificativa | Representar o impacto da indisponibilidade |
| Histórico | Inspeções, manutenções, peças substituídas e ocorrências | Identificar recorrência e evolução dos problemas |
| Rastreabilidade | Data e hora do registro, origem do dado e responsável | Permitir auditoria e conferência |

### 4.2 Exemplo de registros simulados

Os exemplos abaixo são fictícios e foram criados exclusivamente para demonstrar a modelagem.

| ID | Tipo | Localização | Estado | Alarmes nos últimos 7 dias | Disponibilidade | Criticidade |
|---|---|---|---|---:|---:|---|
| CFTV-001 | CFTV | BR-000, km 25, sentido norte | Operacional | 1 | 99% | Alta |
| PMV-002 | PMV | BR-000, km 40, sentido sul | Instável | 5 | 92% | Alta |
| SAT-003 | SAT | BR-000, km 55, sentido norte | Operacional | 2 | 97% | Média |

Os dados de localização e disponibilidade são ilustrativos, não representam equipamentos reais da Motiva.

### 4.3 Organização em estruturas de dados

Na primeira versão, os registros podem ser representados em Python por listas e dicionários.

- **Lista:** armazena vários equipamentos e permite percorrer todos os registros.
- **Dicionário:** organiza os atributos de cada equipamento por chave e valor.
- **Lista de ocorrências:** mantém o histórico de alarmes, inspeções e manutenções de cada ativo.

Exemplo conceitual de um registro:

```python
equipamento = {
    "id": "CFTV-001",
    "tipo": "CFTV",
    "localizacao": "BR-000, km 25",
    "estado": "Operacional",
    "disponibilidade": 99,
    "alarmes_7_dias": 1,
    "criticidade": 3,
    "indice_saude": 94
}
```

Uma lista pode reunir os equipamentos:

```python
equipamentos = [equipamento_1, equipamento_2, equipamento_3]
```

O cadastro poderá ser consultado pelo identificador, enquanto os registros poderão ser filtrados por tipo, estado, localização ou criticidade. Para uma quantidade maior de dados, uma base relacional poderá ser utilizada, com tabelas de ativos, alarmes, inspeções e manutenções relacionadas pelo identificador do equipamento.

### 4.4 Busca e ordenação

As operações de busca e ordenação ajudam a localizar os equipamentos e organizar as prioridades.

| Operação | Aplicação no CMA |
|---|---|
| Busca sequencial | Percorrer a lista até encontrar um equipamento pelo ID |
| Busca por chave | Consultar diretamente um registro em uma estrutura de dicionário |
| Ordenação decrescente | Exibir primeiro os ativos com maior prioridade ou menor índice de saúde |
| Filtragem | Mostrar apenas equipamentos críticos, de determinado tipo ou trecho |

A busca sequencial possui custo proporcional à quantidade de registros, O(n). Já o acesso médio por chave em uma tabela hash pode ser O(1), embora dependa da implementação e possa chegar a O(n) em situações desfavoráveis. A ordenação por comparação, como o algoritmo Timsort utilizado pelo Python, possui desempenho O(n log n) no caso médio.

### 4.5 Uso de algoritmos, condicionais, repetições e funções

- **Condicionais (`if`, `elif`, `else`):** aplicam regras para identificar condições normais, de atenção ou críticas.
- **Repetições (`for` e `while`):** percorrem os equipamentos e seus históricos.
- **Funções:** separam responsabilidades, como calcular o índice de saúde, classificar o ativo e calcular a prioridade.
- **Algoritmos de busca:** localizam equipamentos por ID, tipo ou localização.
- **Algoritmos de ordenação:** organizam os resultados para que os ativos de maior risco apareçam primeiro.

Essa separação facilita a manutenção do sistema, evita repetição de código e permite testar cada regra individualmente.

## 5. Modelagem do Índice de Saúde — Opção de aprofundamento C

O CMA propõe um Índice de Saúde do Ativo (ISA), em escala de 0 a 100. Quanto maior o valor, melhor a condição estimada do equipamento.

O índice será composto por quatro dimensões:

- **Disponibilidade (D):** percentual de tempo em que o equipamento esteve disponível.
- **Alarmes (A):** pontuação de condição baseada na quantidade e gravidade dos alarmes.
- **Histórico de falhas (F):** pontuação que considera a recorrência de falhas.
- **Manutenção e inspeção (M):** pontuação que considera a situação das inspeções e a existência de pendências relevantes.

Todas as dimensões são normalizadas para uma escala de 0 a 100, em que 100 representa a melhor condição.

### 5.1 Fórmula proposta

\[
ISA = 0{,}30D + 0{,}25A + 0{,}25F + 0{,}20M
\]

Os pesos totalizam 1,00 (100%). A disponibilidade recebe peso de 30% por representar a continuidade do serviço. Alarmes e histórico de falhas recebem 25% cada, pois indicam anomalias atuais e recorrência. A situação de manutenção e inspeção recebe 20%, pois complementa a avaliação técnica.

**Importante:** os pesos e limites são parâmetros iniciais propostos pela equipe para a demonstração acadêmica. Não são limites oficiais da Motiva nem substituem critérios dos fabricantes, normas técnicas ou validação com dados reais.

### 5.2 Conversão das variáveis para pontuações

Para a disponibilidade, utiliza-se diretamente o percentual medido, limitado ao intervalo de 0 a 100.

Para alarmes, propõe-se uma escala inicial baseada na quantidade de alarmes relevantes dos últimos sete dias:

| Alarmes relevantes em 7 dias | Pontuação A |
|---:|---:|
| 0 | 100 |
| 1 | 90 |
| 2 a 3 | 75 |
| 4 a 5 | 55 |
| 6 a 8 | 30 |
| Acima de 8 | 10 |

Para histórico de falhas:

| Falhas registradas em 30 dias | Pontuação F |
|---:|---:|
| 0 | 100 |
| 1 | 80 |
| 2 | 60 |
| 3 | 40 |
| 4 ou mais | 20 |

Para manutenção e inspeção:

| Situação | Pontuação M |
|---|---:|
| Inspeção em dia e sem pendência relevante | 100 |
| Inspeção próxima do vencimento | 80 |
| Inspeção vencida | 50 |
| Pendência técnica relevante em aberto | 20 |
| Falha de segurança confirmada sem tratamento | 0 |

A classificação da gravidade dos alarmes deve ser realizada antes da pontuação. Alarmes repetidos decorrentes de uma mesma causa também precisam ser tratados para evitar que um único evento distorça o indicador.

### 5.3 Demonstração com três equipamentos simulados

| Equipamento | D | A | F | M |
|---|---:|---:|---:|---:|
| CFTV-001 | 99 | 100 | 100 | 100 |
| PMV-002 | 92 | 55 | 60 | 50 |
| SAT-003 | 97 | 75 | 80 | 80 |

**Cálculo do CFTV-001:**

\[
ISA = (0{,}30 \times 99) + (0{,}25 \times 100) +
(0{,}25 \times 100) + (0{,}20 \times 100)
\]

\[
ISA = 99{,}70
\]

**Cálculo do PMV-002:**

\[
ISA = (0{,}30 \times 92) + (0{,}25 \times 55) +
(0{,}25 \times 60) + (0{,}20 \times 50)
\]

\[
ISA = 67{,}35
\]

**Cálculo do SAT-003:**

\[
ISA = (0{,}30 \times 97) + (0{,}25 \times 75) +
(0{,}25 \times 80) + (0{,}20 \times 80)
\]

\[
ISA = 83{,}35
\]

### 5.4 Resultado e classificação

| Equipamento | Índice de Saúde | Classificação |
|---|---:|---|
| CFTV-001 | 99,70 | Normal |
| PMV-002 | 67,35 | Atenção |
| SAT-003 | 83,35 | Normal |

Critérios propostos:

- **Normal:** ISA igual ou superior a 80.
- **Atenção:** ISA entre 60 e 79,99.
- **Crítico:** ISA inferior a 60.

A classificação pelo índice deve ser complementada por regras de segurança. Uma falha confirmada em função essencial, uma indisponibilidade prolongada ou um alarme de gravidade máxima pode elevar imediatamente o equipamento para a condição crítica, mesmo que o índice calculado ainda esteja alto.

### 5.5 Interpretação dos resultados

O CFTV-001 apresenta condição muito boa, com alta disponibilidade e sem falhas recentes. A recomendação é manter o monitoramento e a rotina preventiva.

O PMV-002 apresenta índice de 67,35, classificado como atenção. A quantidade de alarmes, as falhas recentes e a pendência de inspeção reduzem sua pontuação. A recomendação é realizar inspeção técnica e verificar a comunicação e os módulos do painel.

O SAT-003 apresenta índice de 83,35 e condição normal, mas possui pontuação de alarmes inferior à máxima. A recomendação é manter o monitoramento e acompanhar a evolução das medições.

O exemplo demonstra que o índice permite comparar ativos por uma regra comum, mas a decisão final também considera o tipo de equipamento e seu impacto operacional.

---

# FRENTE 3 — ARQUITETURA E INTELIGÊNCIA DE DECISÃO

## 6. Arquitetura proposta do CMA

A arquitetura foi organizada em camadas para separar a entrada dos dados, o armazenamento, a análise e a apresentação das informações.

### 6.1 Diagrama da arquitetura

O diagrama representa o fluxo proposto para a solução.

![Arquitetura do CMA](imagens/arquitetura_cma.png)

**Arquivo da imagem:** `imagens/arquitetura_cma.png`

### 6.2 Responsabilidades das camadas

| Camada | Responsabilidade |
|---|---|
| Aquisição de dados | Receber informações dos CFTVs, PMVs, SATs, SCAs, Callboxes, sensores e registros de manutenção |
| Integração e validação | Padronizar formatos, conferir campos obrigatórios, datas, unidades e identificação dos ativos |
| Base de dados | Armazenar cadastro, medições, alarmes, inspeções, ocorrências e histórico de manutenção |
| Análise e diagnóstico | Calcular o ISA, identificar anomalias e classificar a condição dos equipamentos |
| Motor de decisão | Combinar condição, criticidade e impacto para gerar prioridade e recomendação |
| Painel operacional | Exibir indicadores, alertas, tendências, histórico e localização dos ativos |
| Gestão da manutenção | Registrar inspeções, programações, intervenções e resultados, retornando informações ao histórico |

### 6.3 Fluxo de informações

1. Os equipamentos e sistemas operacionais geram medições, alarmes e registros.
2. A camada de integração recebe os dados e verifica sua consistência.
3. Os registros válidos são associados ao cadastro do equipamento.
4. O módulo de análise calcula o índice de saúde e identifica anomalias.
5. O motor de decisão aplica as regras de condição e criticidade.
6. O painel apresenta a situação e a recomendação ao gestor.
7. Após a intervenção, o resultado da manutenção é registrado e utilizado nas próximas análises.

O fluxo cria rastreabilidade entre o dado recebido, a regra aplicada, o diagnóstico gerado e a ação executada.

## 7. Regras de diagnóstico e priorização — Opção de aprofundamento A

A classificação da condição técnica e a criticidade operacional são conceitos diferentes.

- **Condição:** representa o estado técnico estimado do equipamento.
- **Criticidade:** representa o impacto potencial de sua indisponibilidade na segurança, no atendimento, na fluidez do tráfego e na continuidade do serviço.

Um equipamento em condição de atenção pode exigir atendimento prioritário se estiver em um trecho de alta criticidade. Da mesma forma, um equipamento com índice baixo, mas com redundância operacional e baixo impacto, pode ter uma programação diferente, desde que não exista risco à segurança.

### 7.1 Classificação da condição

| Condição | Critério inicial | Significado |
|---|---|---|
| Normal | ISA ≥ 80 e sem falha crítica confirmada | Ativo apresenta condição adequada |
| Atenção | ISA entre 60 e 79,99 ou anomalia recorrente | Existem sinais que exigem acompanhamento ou inspeção |
| Crítica | ISA abaixo de 60 ou regra de criticidade imediata acionada | Existe risco elevado ou falha relevante que exige resposta prioritária |

### 7.2 Classificação da criticidade operacional

A criticidade será definida por uma avaliação operacional do impacto da falha.

| Nível | Descrição | Exemplo |
|---|---|---|
| 1 — Baixa | Existe pouco impacto e há alternativas operacionais | Equipamento auxiliar em local com cobertura redundante |
| 2 — Média | A falha prejudica parte do monitoramento ou da operação | Sensor de tráfego em trecho com outros pontos de medição |
| 3 — Alta | A falha compromete atividade importante da operação | Câmera essencial para acompanhamento de ponto de risco |
| 4 — Muito alta | A falha pode comprometer diretamente uma função essencial de segurança ou emergência | Callbox sem funcionamento em trecho isolado, sem alternativa equivalente próxima |

A atribuição do nível deverá ser validada pela equipe responsável pela operação, considerando redundância, localização, volume de tráfego, existência de rotas alternativas e procedimentos de emergência.

### 7.3 Cálculo da prioridade

Para ordenar os atendimentos, propõe-se um Índice de Prioridade de Manutenção (IPM), também de 0 a 100.

Primeiro, converte-se o índice de saúde em uma pontuação de degradação:

\[
G = 100 - ISA
\]

Depois, converte-se a criticidade de 1 a 4 para uma escala de 0 a 100:

\[
C = \frac{Criticidade - 1}{3} \times 100
\]

A prioridade é calculada por:

\[
IPM = 0{,}60G + 0{,}40C
\]

O peso de 60% para a degradação faz com que a condição técnica tenha maior influência. O peso de 40% para a criticidade garante que equipamentos de maior impacto operacional recebam atenção mesmo quando a degradação ainda não é elevada.

**Faixas de prioridade propostas:**

| IPM | Prioridade | Tratamento recomendado |
|---:|---|---|
| 0 a 24,99 | Baixa | Manter monitoramento e manutenção programada |
| 25 a 49,99 | Moderada | Acompanhar tendência e programar inspeção |
| 50 a 74,99 | Alta | Priorizar inspeção técnica e planejar intervenção |
| 75 a 100 | Muito alta | Acionar avaliação prioritária e procedimento operacional aplicável |

As faixas são parâmetros acadêmicos iniciais e devem ser ajustadas com dados reais, validação técnica e regras internas da concessionária.

### 7.4 Exemplos de aplicação das regras

| Ativo | ISA | Criticidade | G = 100 − ISA | C | IPM aproximado | Prioridade |
|---|---:|---:|---:|---:|---:|---|
| CFTV-001 | 99,70 | 3 | 0,30 | 66,67 | 26,85 | Moderada |
| PMV-002 | 67,35 | 3 | 32,65 | 66,67 | 46,26 | Moderada |
| SAT-003 | 83,35 | 2 | 16,65 | 33,33 | 23,32 | Baixa |

Os valores foram calculados com os dados simulados da seção 5. O PMV-002 requer inspeção por estar em atenção e apresentar recorrência de alarmes. O CFTV-001 possui índice de saúde excelente, mas sua criticidade alta justifica acompanhamento e manutenção programada. O SAT-003 apresenta prioridade baixa no cenário simulado.

A prioridade numérica não substitui regras de emergência. Falhas que comprometam funções essenciais devem seguir os procedimentos operacionais e de segurança aplicáveis, independentemente do resultado do IPM.

### 7.5 Regras para recomendação de ações

| Situação identificada | Ação recomendada | Justificativa |
|---|---|---|
| ISA ≥ 80, sem alarmes graves e inspeção em dia | Monitorar | Não há evidência relevante de degradação |
| ISA ≥ 80, mas com tendência de queda ou alarmes recorrentes | Acompanhar e programar inspeção | Pode existir degradação inicial |
| ISA entre 60 e 79,99 | Inspecionar | Existem sinais de atenção que precisam ser verificados |
| ISA abaixo de 60 | Priorizar avaliação técnica e intervenção | A condição estimada é desfavorável |
| Falha crítica confirmada em ativo de função essencial | Atendimento prioritário conforme procedimento operacional | O impacto potencial exige resposta imediata |
| Dados ausentes ou inconsistentes | Gerar alerta de qualidade de dados e solicitar verificação | Não é seguro concluir que o ativo está normal sem informação confiável |

### 7.6 Rastreabilidade das decisões

Cada recomendação deverá registrar:

- Identificador do equipamento;
- Data e hora da análise;
- Dados utilizados no cálculo;
- Índice de saúde e classificação;
- Nível de criticidade;
- Índice de prioridade;
- Regra que acionou a recomendação;
- Ação sugerida;
- Responsável pela validação;
- Resultado da inspeção ou manutenção.

Esse histórico permite explicar por que determinado ativo recebeu prioridade e verificar posteriormente se a ação recomendada foi adequada.

## 8. Painel operacional proposto

O painel do CMA deverá apresentar informações de forma simples, permitindo que o gestor identifique rapidamente os equipamentos que exigem atenção.

### 8.1 Indicadores principais

- Quantidade total de ativos cadastrados;
- Quantidade de equipamentos normais, em atenção e críticos;
- Disponibilidade média dos ativos;
- Índice de saúde médio por tipo de equipamento;
- Quantidade de alarmes por período;
- Quantidade de falhas recorrentes;
- Equipamentos com inspeção vencida;
- Ativos classificados com prioridade alta ou muito alta.

### 8.2 Visualizações propostas

| Visualização | Informação apresentada | Utilidade |
|---|---|---|
| Cartões de indicadores | Total de ativos, ativos críticos e disponibilidade média | Resumo da operação |
| Gráfico de barras | Índice de saúde por equipamento ou categoria | Comparar condições |
| Gráfico de linhas | Evolução do ISA ao longo dos dias ou meses | Identificar degradação |
| Gráfico de setores | Distribuição de ativos por condição | Visualizar o estado geral |
| Tabela de prioridades | Equipamentos ordenados pelo IPM | Orientar a programação de atendimento |
| Mapa geográfico | Localização dos ativos por rodovia, km e coordenadas | Identificar concentração de problemas |
| Histórico de eventos | Alarmes, inspeções e manutenções por equipamento | Investigar causas e recorrência |

### 8.3 Exemplo de leitura do painel

Ao acessar o painel, o gestor poderá observar que determinado trecho possui três equipamentos em atenção. Ao selecionar um equipamento, será possível consultar seu índice de saúde, os alarmes recentes, o histórico de falhas e a justificativa da prioridade calculada.

O mapa permitirá identificar se os ativos em condição crítica estão concentrados em uma mesma região. O gráfico de tendência ajudará a distinguir uma oscilação isolada de uma queda contínua no índice de saúde.

A proposta é que o painel apresente dados atualizados e permita filtros por rodovia, trecho, tipo de equipamento, condição e criticidade.

## 9. Papel da análise computacional e da Inteligência Artificial

A análise computacional será responsável por transformar os registros em indicadores e classificações reproduzíveis. Na primeira versão, as decisões serão baseadas principalmente em regras explícitas, fórmulas e condições programadas.

A Inteligência Artificial poderá ser incorporada futuramente para reconhecer padrões mais complexos em históricos de alarmes, medições e falhas.

### 9.1 Aplicações previstas

| Recurso | Aplicação |
|---|---|
| Algoritmos e estruturas de dados | Organizar, consultar e ordenar os registros |
| Regras condicionais | Classificar os equipamentos e gerar alertas |
| Indicadores matemáticos | Calcular o índice de saúde e a prioridade |
| Análise de tendências | Identificar evolução positiva ou negativa da condição |
| Regressão linear | Estimar a tendência de um indicador a partir de observações históricas |
| Inteligência Artificial | Futuramente, identificar padrões de degradação e apoiar previsões de falhas |

### 9.2 Cuidados com o uso de IA

A IA não deverá ser tratada como única responsável por decisões de manutenção. Seus resultados precisam ser explicáveis, comparados com o histórico e validados por profissionais responsáveis.

Também será necessário evitar dados incompletos, duplicados ou incorretos, pois esses problemas podem gerar diagnósticos equivocados. A plataforma deverá registrar a origem dos dados e a regra ou modelo utilizado em cada recomendação.

Nesta Sprint, a proposta não depende de um modelo de IA treinado. O foco é definir uma base organizada, indicadores transparentes e critérios que possam ser testados e aprimorados nas próximas etapas.

---

# 10. Plano de desenvolvimento — Sprint 2

A Sprint 2 deverá transformar a pesquisa e a modelagem desta etapa em uma primeira versão funcional do CMA. A implementação será incremental, começando pelo cadastro e avançando para os cálculos, classificações e apresentação dos resultados.

### 10.1 Funcionalidades previstas

1. Cadastro de equipamentos com ID, tipo, localização, estado e criticidade.
2. Registro de alarmes, inspeções e manutenções.
3. Armazenamento dos registros em estruturas de dados.
4. Cálculo automático do Índice de Saúde do Ativo.
5. Classificação em normal, atenção ou crítico.
6. Cálculo do Índice de Prioridade de Manutenção.
7. Ordenação dos equipamentos por prioridade.
8. Geração de recomendações com justificativas.
9. Exibição de indicadores e gráficos básicos.
10. Testes com cenários simulados.

### 10.2 Sequência de implementação

| Etapa | Atividade | Resultado esperado |
|---|---|---|
| 1 | Definir os campos e a estrutura dos registros | Modelo de dados padronizado |
| 2 | Criar o cadastro e a consulta de equipamentos | Ativos armazenados e localizáveis |
| 3 | Implementar registros de alarmes e manutenção | Histórico associado a cada ativo |
| 4 | Implementar as funções de cálculo do ISA | Indicador de saúde calculado automaticamente |
| 5 | Implementar classificação e regras de exceção | Condição normal, atenção ou crítica |
| 6 | Implementar cálculo e ordenação do IPM | Lista de prioridades |
| 7 | Criar painel inicial com gráficos e tabelas | Visualização dos resultados |
| 8 | Executar testes com dados simulados e documentar resultados | Validação inicial da solução |

### 10.3 Tecnologias escolhidas

| Tecnologia | Utilização | Justificativa |
|---|---|---|
| Python | Lógica de processamento, cálculos e regras | Linguagem estudada na disciplina e adequada à manipulação de dados |
| Estruturas nativas do Python | Listas e dicionários para os registros iniciais | Permitem organizar e consultar os dados sem complexidade adicional |
| CSV ou JSON | Armazenamento inicial dos dados simulados | Formatos simples e fáceis de ler e atualizar |
| Git e GitHub | Versionamento e colaboração da equipe | Permitem acompanhar alterações e manter o histórico do projeto |
| Matplotlib | Construção de gráficos | Permite apresentar indicadores e tendências |
| Streamlit (proposta) | Construção de uma interface web simples | Facilita a visualização dos dados e indicadores em um painel |

A escolha de Python e estruturas nativas permite desenvolver a primeira versão com os conteúdos já estudados. CSV ou JSON serão utilizados inicialmente para simplificar os testes. A adoção de uma base de dados mais robusta poderá ser avaliada quando houver maior volume de registros.

---

## 11. Considerações finais

A pesquisa da Sprint 1 permitiu compreender que a manutenção dos equipamentos rodoviários exige uma análise conjunta de condição técnica, histórico de falhas e impacto operacional.

A proposta do CMA organiza essa análise em etapas: centralização dos registros, cálculo do índice de saúde, classificação dos ativos, avaliação da criticidade e geração de recomendações de manutenção.

O Índice de Saúde do Ativo permite comparar equipamentos por uma metodologia comum, enquanto o Índice de Prioridade de Manutenção acrescenta o impacto operacional à decisão. A combinação dos dois indicadores evita que a equipe considere apenas a quantidade de alarmes ou o estado momentâneo do equipamento.

Os exemplos apresentados utilizam dados simulados e parâmetros acadêmicos, que deverão ser validados e ajustados com dados reais e orientação técnica. Na próxima Sprint, a equipe pretende implementar as funcionalidades essenciais em Python, testar as regras e construir um painel inicial para apoiar a visualização e a priorização dos ativos.

Conclui-se que o CMA poderá contribuir para uma gestão mais organizada, preventiva e rastreável, apoiando a identificação antecipada de problemas e o direcionamento dos recursos de manutenção conforme o risco operacional.

---

## 12. Referências

[1] INTERNATIONAL ORGANIZATION FOR STANDARDIZATION (ISO). **ISO 55000:2024 — Asset management: Vocabulary, overview and principles.** 2024. Disponível em: https://www.iso.org/standard/83053.html. Acesso em: 3 dez. 2026.

[2] AGÊNCIA NACIONAL DE TRANSPORTES TERRESTRES (ANTT). **Programa de Exploração da Rodovia — documentos e anexos de concessões rodoviárias.** Referência a equipamentos operacionais e sistemas ITS, incluindo CFTV, PMV e sensoriamento de tráfego. Disponível em: https://www.gov.br/antt/pt-br/assuntos/rodovias/concessionarias. Acesso em: 3 dez. 2026.

[3] IBM. **What is predictive maintenance?** Atualizado em 3 jun. 2026. Disponível em: https://www.ibm.com/think/topics/predictive-maintenance. Acesso em: 3 dez. 2026.

[4] IBM. **What is condition monitoring (CM)?** Disponível em: https://www.ibm.com/think/topics/condition-monitoring. Acesso em: 3 dez. 2026.

[5] MOTIVA. **Challenge 2026.2 — Materiais oficiais e enunciado do desafio.** Material disponibilizado pela instituição de ensino à equipe. Acesso em: 2026.

---

## 13. Observação sobre os dados utilizados

Os registros, índices, pesos, limites de classificação e cenários numéricos deste documento são simulados e foram definidos para fins acadêmicos. Eles representam uma proposta inicial de funcionamento do CMA e não devem ser interpretados como parâmetros oficiais, dados reais ou procedimentos operacionais da Motiva.

A aplicação em ambiente real dependerá da disponibilidade e qualidade dos dados, da validação dos critérios com especialistas, dos requisitos de segurança e dos procedimentos operacionais da concessionária.
