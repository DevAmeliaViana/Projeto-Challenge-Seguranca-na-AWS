# Projeto-Challenge-Seguranca-na-AWS

**Curso:** Formação AWS Cloud Practitioner  
**Instituição:** DIO (Digital Innovation One)  
**Aluna:** Amélia Viana  
**Data:** 31 de maio de 2026  



## Introdução

Este desafio complementar foi proposto no curso **AWS Cloud Practitioner da DIO** com o seguinte cenário:

> Após a implementação inicial da infraestrutura na nuvem, a distribuidora farmacêutica agora precisa garantir que os dados estejam seguros. O setor farmacêutico lida com informações sensíveis (dados de clientes, estoque de medicamentos controlados, notas fiscais). O gestor de TI solicitou **3 medidas de segurança** que possam ser implementadas imediatamente.

O objetivo é proteger os dados contra acessos não autorizados, vazamentos e ataques cibernéticos.

---

## Relatório de Implementação de Segurança

# RELATÓRIO DE IMPLEMENTAÇÃO DE SEGURANÇA AWS

**Data:** 31/05/2026  
**Empresa:** FarmDistribuidora Pharma  
**Responsável:** Amélia Viana  

## Introdução
Este relatório apresenta a implementação de **3 medidas de segurança** na empresa **FarmDistribuidora Pharma**, realizado por **Amélia Viana**. O objetivo do projeto foi garantir a confidencialidade, integridade e disponibilidade dos dados da distribuidora farmacêutica na nuvem AWS.

## Descrição do Projeto
O projeto de segurança foi dividido em 3 etapas, cada uma abordando uma camada diferente de proteção:

### Etapa 1: 
- **Nome da ferramenta:** AWS IAM (Identity and Access Management) + MFA  
- **Foco da ferramenta:** Controle de acesso e autenticação  
- **Descrição de caso de uso:** A empresa precisa garantir que apenas pessoas autorizadas acessem os sistemas e dados. Com IAM, criamos usuários individuais (não compartilhados) com permissões específicas. O MFA (Multifactor Authentication) adiciona uma camada extra de proteção contra senhas roubadas. Princípio do **menor privilégio** garante que um funcionário da logística não veja dados financeiros.

### Etapa 2: 
- **Nome da ferramenta:** AWS KMS (Key Management Service) + Criptografia S3  
- **Foco da ferramenta:** Proteção de dados em repouso  
- **Descrição de caso de uso:** Notas fiscais, cadastros de farmácias e relatórios no S3 precisam estar criptografados. Caso um invasor consiga acesso físico aos discos da AWS (cenário improvável) ou se um backup for extraviado, os dados permanecem ilegíveis. Com KMS, a empresa mantém controle total sobre as chaves de criptografia, podendo rotacioná-las automaticamente.

### Etapa 3: 
- **Nome da ferramenta:** AWS CloudTrail + AWS Config  
- **Foco da ferramenta:** Auditoria e monitoramento  
- **Descrição de caso de uso:** A empresa precisa saber **quem fez o quê e quando** dentro da AWS. CloudTrail registra todas as ações (ex: "Amélia deletou um bucket S3 às 15h32"). AWS Config verifica se os recursos estão em conformidade com as políticas (ex: "alertar se alguém desligar a criptografia do S3"). Essencial para investigar incidentes e atender requisitos regulatórios do setor farmacêutico.

## Conclusão
A implementação destas 3 medidas de segurança cria uma **postura de defesa em profundidade** na FarmDistribuidora Pharma. A empresa agora conta com:
- 🔐 Controle de acesso rigoroso (IAM + MFA)
- 🔒 Dados criptografados em repouso (KMS + S3)
- 📋 Auditoria completa (CloudTrail + Config)

Recomenda-se a continuidade com medidas adicionais como AWS Shield (proteção DDoS) e AWS WAF (proteção de aplicações web).

---

## Arquitetura de Segurança

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         CAMADA 1: ACESSO E IDENTIDADE                    │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────────────┐  │
│  │  IAM Users      │  │  IAM Groups     │  │  MFA (token físico ou   │  │
│  │ (Amélia, João,  │  │ (Admin, Logística│  │  Google Authenticator)  │  │
│  │ Financeiro)     │  │ Financeiro, TI)  │  │                         │  │
│  └────────┬────────┘  └────────┬────────┘  └───────────┬─────────────┘  │
│           └─────────────────────┴──────────────────────┘                │
│                              │                                           │
│                              ▼                                           │
│  Princípio do Menor Privilégio → Cada usuário só acessa o que precisa    │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                       CAMADA 2: CRIPTOGRAFIA DE DADOS                    │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │  AWS KMS (Key Management Service)                                 │   │
│  │  ┌────────────────┐     ┌────────────────┐     ┌───────────────┐ │   │
│  │  │ Customer Master│────▶│ Chave de       │────▶│ Rotação       │ │   │
│  │  │ Key (CMK)      │     │ Criptografia   │     │ automática    │ │   │
│  │  └────────────────┘     └────────────────┘     │ a cada 365 dias│ │   │
│  │                                                └────────────────┘ │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                    │                                     │
│                                    ▼                                     │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │  Amazon S3 com criptografia                                      │   │
│  │  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐   │   │
│  │  │ Notas       │───▶│ AES-256     │───▶│ Ninguém lê sem      │   │   │
│  │  │ Fiscais     │    │ (SSE-S3 ou  │    │ a chave autorizada  │   │   │
│  │  │ (plain)     │    │ SSE-KMS)    │    │                     │   │   │
│  │  └─────────────┘    └─────────────┘    └─────────────────────┘   │   │
│  └──────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     CAMADA 3: AUDITORIA E MONITORAMENTO                 │
│                                                                          │
│  ┌─────────────────────────────┐  ┌─────────────────────────────────┐   │
│  │  AWS CloudTrail             │  │  AWS Config                      │   │
│  │  ┌────────────────────────┐ │  │  ┌────────────────────────────┐ │   │
│  │  │ Quem: Amélia           │ │  │  │ Regra: S3 criptografado    │ │   │
│  │  │ Quando: 31/05 15:32    │ │  │  │ Status: CONFORME ✓         │ │   │
│  │  │ Ação: s3:DeleteBucket  │ │  │  │ Regra: MFA obrigatório      │ │   │
│  │  │ Recurso: bucket-notas  │ │  │  │ Status: NÃO CONFORME ✗      │ │   │
│  │  └────────────────────────┘ │  │  └────────────────────────────┘ │   │
│  └─────────────────────────────┘  └─────────────────────────────────┘   │
│                                                                          │
│  Alertas → Amazon EventBridge → SNS → E-mail/Slack do time de TI        │
└─────────────────────────────────────────────────────────────────────────┘
```



### Checklist pós-implantação

- [ ] Todos os usuários IAM têm MFA ativado?
- [ ] Nenhum bucket S3 está público?
- [ ] CloudTrail está ativo em TODAS as regiões?
- [ ] AWS Config está monitorando as regras críticas?
- [ ] As chaves KMS têm rotação automática ativada?
- [ ] O time de TI recebeu treinamento sobre segurança?


