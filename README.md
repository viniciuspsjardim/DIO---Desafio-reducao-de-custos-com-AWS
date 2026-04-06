# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 05 de abril de 2026
**Empresa:** Abstergo Industries
**Responsável:** Vinicius P S Jardim

---

## Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado pelo responsável pelo projeto. O objetivo do projeto foi elencar 3 serviços AWS com a finalidade de realizar diminuição de custos imediatos, otimizando a infraestrutura de TI e aumentando a eficiência operacional da organização.

---

## Descrição do Projeto

O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

---

### Etapa 1

- **Nome da ferramenta:** Amazon S3 (Simple Storage Service)
- **Foco da ferramenta:** Armazenamento escalável e de baixo custo na nuvem
- **Descrição de caso de uso:**
  A Abstergo Industries mantinha servidores físicos on-premise para armazenamento de arquivos internos, backups e documentos históricos, gerando altos custos com hardware, manutenção e energia elétrica. Com a migração para o **Amazon S3**, a empresa passou a utilizar um modelo de pagamento por uso (*pay-as-you-go*), eliminando gastos fixos com infraestrutura física. Foram configuradas políticas de ciclo de vida (*Lifecycle Policies*) para mover automaticamente arquivos antigos para as classes **S3 Glacier** e **S3 Glacier Deep Archive**, reduzindo o custo de armazenamento de dados raramente acessados em até 90%. Além disso, a replicação automática entre regiões garante alta disponibilidade e conformidade com políticas de backup da empresa.

---

### Etapa 2

- **Nome da ferramenta:** Amazon EC2 com Auto Scaling e Instâncias Spot
- **Foco da ferramenta:** Computação elástica com otimização de custos
- **Descrição de caso de uso:**
  Os servidores físicos da Abstergo operavam com capacidade ociosa em períodos de baixa demanda, representando desperdício de recursos. A migração para **Amazon EC2** com grupos de **Auto Scaling** permitiu que a capacidade computacional fosse ajustada dinamicamente conforme a demanda real. Para workloads tolerantes a interrupções (como processamento em lote e geração de relatórios), foram adotadas **Instâncias Spot**, que oferecem descontos de até 90% em relação às instâncias sob demanda. As instâncias reservadas (*Reserved Instances*) foram utilizadas para as cargas de trabalho críticas e previsíveis, garantindo desconto de até 72% em relação ao modelo on-demand. Essa combinação resultou em uma redução significativa da fatura mensal de computação.

---

### Etapa 3

- **Nome da ferramenta:** AWS Lambda (Computação Serverless)
- **Foco da ferramenta:** Execução de funções sem necessidade de gerenciamento de servidores
- **Descrição de caso de uso:**
  Diversas rotinas da Abstergo Industries — como envio de notificações, processamento de formulários e integração entre sistemas internos — exigiam servidores dedicados que ficavam ociosos durante a maior parte do dia. Com a adoção do **AWS Lambda**, essas rotinas passaram a ser executadas de forma *serverless*, ou seja, os recursos computacionais são alocados apenas durante a execução efetiva da função e cobrados por milissegundo de uso. Isso eliminou por completo o custo de servidores sempre ligados para tarefas esporádicas. O Lambda foi integrado com **Amazon API Gateway** e **Amazon EventBridge** para orquestrar os fluxos de trabalho automatizados, reduzindo a complexidade operacional e os custos de infraestrutura de microsserviços em até 80%.

---

## Conclusão

A implementação das ferramentas **Amazon S3**, **Amazon EC2 com Auto Scaling e Instâncias Spot** e **AWS Lambda** na empresa Abstergo Industries tem como resultado esperado a **redução imediata e significativa dos custos de infraestrutura de TI**, eliminando despesas com hardware físico, energia elétrica e manutenção. Adicionalmente, a adoção dessas soluções proporciona **maior escalabilidade, resiliência e agilidade operacional**, permitindo que a empresa se concentre em suas atividades-fim sem se preocupar com a gestão de servidores.

Recomenda-se a continuidade da utilização das ferramentas implementadas, bem como a avaliação periódica dos custos via **AWS Cost Explorer** e **AWS Trusted Advisor** para identificar novas oportunidades de otimização. Sugere-se também a busca por novas tecnologias e serviços AWS que possam melhorar ainda mais os processos internos da empresa, como a adoção de **Amazon RDS** para banco de dados gerenciado e **Amazon CloudFront** para distribuição de conteúdo com baixa latência.

---

## Anexos

1. Diagrama de arquitetura AWS implementada
2. Relatório do AWS Cost Explorer — projeção de economia anual

---

**Assinatura do Responsável pelo Projeto:**

Vinicius P S Jardim
05 de abril de 2026
