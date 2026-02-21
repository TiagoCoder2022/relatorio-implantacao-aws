# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 20/02/2026
Empresa: PharmaHub Distribuição Ltda.
Responsável: Tiago Alves

## Introdução

Este relatório apresenta o processo de implementação de serviços em nuvem na empresa PharmaHub Distribuição Ltda., com o objetivo de reduzir custos operacionais, aumentar a escalabilidade e melhorar a disponibilidade dos sistemas que suportam a operação como hub de distribuição farmacêutica.

Atualmente, a empresa opera com infraestrutura 100% on-premise (servidores físicos locais), gerando custos elevados com aquisição de hardware, manutenção, energia elétrica, refrigeração e equipe técnica dedicada.

O objetivo do projeto foi elencar 3 serviços da AWS capazes de gerar redução imediata e progressiva de custos, além de aumentar eficiência e segurança.

## Descrição do Projeto

O projeto de implementação foi dividido em 3 etapas estratégicas:

## Etapa 1

- Ferramenta: Amazon EC2

- Foco da ferramenta: Computação em nuvem (máquinas virtuais sob demanda)

- Descrição de caso de uso:

A empresa migrará seus servidores físicos (ERP, sistema de pedidos, integração com farmácias parceiras e API de integração B2B) para instâncias EC2.

### Como reduz custos:

- Elimina investimento em compra de servidores físicos (CAPEX).

- Modelo pay-as-you-go (paga apenas pelo uso).

- Possibilidade de usar Reserved Instances ou Savings Plans para reduzir até 72% do custo.

- Escalabilidade automática — evita superdimensionamento de hardware.

### Principal ganho:

- Alta disponibilidade e escalabilidade.

- Capacidade de aumentar ou reduzir recursos conforme a demanda (ex: picos em campanhas sazonais).

- Redução de riscos de falhas físicas.

### Etapa 2

- Ferramenta: Amazon RDS

- Foco da ferramenta: Gerenciamento de banco de dados relacional

- Descrição de caso de uso:

- O banco de dados do sistema (pedidos, estoque, notas fiscais, rastreabilidade de medicamentos) será migrado para o Amazon RDS.

### Como reduz custos:

- Elimina necessidade de servidor dedicado para banco.

- Backups automáticos (sem custo operacional humano).

- Atualizações e patches gerenciados pela AWS.

- Redução de equipe dedicada à administração de banco.

### Principal ganho:

- Alta disponibilidade (Multi-AZ).

- Segurança e criptografia nativa.

- Backups automáticos e recuperação de desastres simplificada.

## Etapa 3

- Ferramenta: Amazon S3

- Foco da ferramenta: Armazenamento de arquivos e documentos

- Descrição de caso de uso:

Armazenamento de:

- Notas fiscais eletrônicas

- Documentos regulatórios

- Relatórios

- Arquivos de integração com parceiros

- Backups

### Como reduz custos:

- Substitui servidores de arquivos locais.

- Custo muito baixo por GB armazenado.

- Possibilidade de usar classes como S3 Glacier para arquivamento com custo ainda menor.

- Elimina custo com storage físico e manutenção.

### Principal ganho:

- Durabilidade de 99.999999999% (11 noves).

- Escalabilidade ilimitada.

- Alta segurança com controle de acesso granular.

## Resumo Executivo de Redução de Custos
| Área               | Antes (On-Premise)         | Depois (AWS)                     |
| ------------------ | -------------------------- | -------------------------------- |
| Servidores físicos | Alto investimento inicial  | Pagamento sob demanda            |
| Banco de dados     | Servidor dedicado + DBA    | Serviço gerenciado               |
| Armazenamento      | Storage local + manutenção | Armazenamento escalável e barato |
| Backup             | Processo manual            | Automático                       |


### Impacto esperado:

- Redução inicial estimada de 30% a 50% nos custos de infraestrutura em 12 meses.

- Transformação de CAPEX em OPEX.

- Maior previsibilidade financeira.

## Conclusão

A implementação dos serviços Amazon Web Services permitirá à empresa PharmaHub Distribuição Ltda. reduzir custos operacionais, aumentar a disponibilidade dos sistemas e melhorar a segurança das informações.

Os principais benefícios esperados são:

- Redução de investimento em infraestrutura física

- Maior escalabilidade

- Melhor controle de custos

- Alta disponibilidade

Segurança e conformidade com requisitos regulatórios do setor farmacêutico

Recomenda-se a continuidade da adoção de soluções em nuvem e a avaliação futura de serviços como:

- Balanceamento de carga

- Monitoramento avançado

- Automação de infraestrutura

Anexos

Estimativa comparativa de custos On-Premise vs AWS

Plano de migração em fases

Plano de contingência

Assinatura do Responsável pelo Projeto:

Tiago Alves
