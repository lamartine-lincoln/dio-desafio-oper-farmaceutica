# DESAFIO DE PROJETO - Bootcamp Santander 2025 - Ciência de Dados com Python

## Missão Operação Farmacêutica


Desafio de projeto como parte do curso de Introdução à Ciência de Dados com Python pelo Bootcamp Santander na plataforma [DIO](https://web.dio.me/).


# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 20/01/2026

Empresa: Abstergo Industries 

Responsável: Lamartine Lincoln Neves Daniel

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Lamartine Lincoln Neves Daniel. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

### Etapa 1: 
### *Amazon VPC (Virtual Private Cloud) + IAM + CloudTrail*
- O que é:

    *VPC*: seção da nuvem AWS isolada onde o usuário pode lançar seus recursos em uma rede virtual definida pelo mesmo.

    *IAM*: serviço onde o usuário controla quem pode acessar o quê e como eles podem interagir com os recursos da nuvem.

    *CloudTrail*: serviço de auditoria e conformidade da AWS - registra cada chamada feita na conta.

- Foco: criar o ambiente isolado, seguro e auditável onde todo o sistema irá operar. Cria a rede privada na AWS podendo ter sub-redes públicas ou privadas. 
- Descrição de uso: criar VPCs para produção e homologação, subrede privada para banco, IAM com perfis restritos (Qualidade, Operação, TI) e CloudTrail para armazenar logs de ações.


### Etapa 2: 
### *Amazon RDS (Relational Database Service)*
- O que é: serviço de banco de dados gerenciado que facilita a configuração, operação e escalonamento de bancos de dados relacionais na nuvem.
- Foco: rodar bancos de dados gerenciados com alta disponibilidade e menos custo operacional. Também performa backups, criptografia e escalabilidade.
- Descrição de uso: gera backups diários automáticos, logs de auditoria, bem como cirptografia LGPD. Com o RDS, a AWS cuida da infraestrutura e o usuário foca apenas nos seus dados e consultas.

### Etapa 3:
### *Amazon EC2 (Elastic Compute Cloud)*
- O que é: serviço web que fornece capacidade de computação dimensionável — servidores nos data centers da Amazon — que o usuário usa para construir e hospedar seus sistemas de software.
- Foco: operar como máquinas virtuais na nuvem onde o usuário escolhe CPU, memória, armazenamento e sistema operacional.
- Descrição de uso: executar aplicações, receber usuários, processar regras de negócio, conectar no banco, integrar sistemas, escalar conforme demanda. 



## Conclusão
<div align="justify"> A implementação de ferramentas AWS na empresa *Abstergo Industries* tem como esperado uma redução considerável de custos com infraestrutura física (modalidade on-premise), tendo em vista que no on-premise há custos com servidores, energia, climatização, datacenter, manutenção, licenças e equipe de infra. Tal redução contribuirá para o aumento da eficiência e da produtividade da empresa. Além disso, o uso da modalidade cloud traz como vantagens melhor controle sobre compliance e auditoria (logs automáticos, versionamento), bem como permitir a rastreabilidade de lotes (integração com IoT, dados em tempo real), integração de sistemas (APIs fáceis), BI e dados clínicos (big data, machine learning, previsão de demanda, farmacovigilância, análise de ensaios clínicos) e mais segurança (criptografia forte). Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa. </div>

## Anexos

Em anexo na pasta attachments encontram-se:
- um [diagrama](https://github.com/user-attachments/assets/6d7bba3c-977c-4def-b042-a414a6fe62de) mostrando uma simulação da arquitetura de migração para a nuvem farmacêutica:
  ![diagrama](https://github.com/user-attachments/assets/6d7bba3c-977c-4def-b042-a414a6fe62de)
  
- um [quadro resumo](https://github.com/user-attachments/assets/d553673e-a865-4919-b267-4c1e795fafd2) comparativo entre as modalidades cloud e on-premise:
  ![quadro resumo](https://github.com/user-attachments/assets/d553673e-a865-4919-b267-4c1e795fafd2)


## Assinatura do Responsável pelo Projeto:

#### *Lamartine Lincoln Neves Daniel*
