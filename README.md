#  Bate Ponto

**Sistema Corporativo de Controle de Ponto com Reconhecimento Facial Offline, Portal Web de Gestão e Distribuição Automatizada de Folha em PDF.**

![Status](https://img.shields.io/badge/Status-Em%20Produção-success)
![Plataforma](https://img.shields.io/badge/Plataforma-Android%20%7C%20Web-1565C0)
![IA](https://img.shields.io/badge/IA%20On--Device-TensorFlow%20Lite%20%7C%20ML%20Kit-0F766E)
![Backend](https://img.shields.io/badge/Backend-Supabase%20%2F%20PostgreSQL-3ECF8E)
![Infra](https://img.shields.io/badge/Edge-Cloudflare%20Workers-F38020)
![Licença](https://img.shields.io/badge/Código-Proprietário%20%2F%20Comercial-64748B)

---

##  Visão Geral

O **Bate Ponto** é uma solução completa de registro de ponto eletrônico desenvolvida para ambientes industriais e administrativos. O projeto nasceu para facilitar o controle de horas em serviços e automatizar totalmente o fechamento mensal da folha de ponto.

A solução combina um **terminal Android fixo (modo quiosque)** com **reconhecimento facial 100% offline**, um **painel web gerencial protegido** e uma **rotina automatizada de geração e envio de espelhos de ponto em PDF não editável** para todos os colaboradores no fechamento de cada mês.

>  **Nota de Portfólio:** Este repositório/documento tem finalidade exclusivamente demonstrativa de arquitetura e resultado. O código-fonte, credenciais, regras internas de banco e detalhes de infraestrutura **não são expostos**.

---

##  Registros do Sistema


### Terminal Biométrico (Modo Quiosque)
![Terminal de Reconhecimento Facial](WhatsApp%20Image%202026-12-18%20at%2014.19.01.jpeg)

*Reconhecimento facial em tempo real no dispositivo, confirmação visual e abertura automática do registro de ponto.*

### Painel Web Gerencial e Folha A4
![Painel Web de Controle de Ponto](Screenshot%202026-12-18%20140944.png)

*Dashboard mensal com indicadores (KPIs), resumo consolidado por colaborador e pré-visualização/impressão da Folha de Ponto em formato A4.*

---

##  O Desafio

Antes da solução, o controle de ponto enfrentava problemas comuns em operações industriais:

- **Fraude de ponto:** uso de senhas/PINs compartilhados ou registro em nome de terceiros.
- **Processo manual de fechamento:** conferência de batidas em planilhas, risco de edição indevida pelo colaborador e retrabalho do RH no início de cada mês.
- **Experiência ruim no terminal:** interfaces complexas, fluxos engessados e necessidade de manutenção constante.

---

##  A Solução

Foram construídos um ecossistema em três camadas:

1. **Terminal Biométrico (Android / Flutter):**
   - Reconhecimento facial automático e contínuo, sem toque manual.
   - Cadastro de biometria com dupla amostra por colaborador (frontal + leve inclinação) para maior precisão.
   - Registro livre das 4 marcações diárias (Entrada, Saída Almoço, Retorno e Saída), com destaque inteligente da provável próxima etapa.
   - Área administrativa embarcada para gestão de colaboradores, biometria, ocorrências e emissão local de folha em PDF.

2. **Backend e Serviços em Nuvem (Serverless):**
   - Banco relacional na nuvem com políticas de acesso e integridade.
   - Funções (*Edge Functions*) para geração de relatórios e disparo de e-mails.
   - Armazenamento seguro de arquivos gerados.

3. **Portal Web Gerencial + Automação Mensal:**
   - Painel web responsivo para consulta mensal, visão de indicadores (KPIs), impressão de resumo e visualização/impressão da folha individual em formato A4 oficial.
   - Proteção de acesso realizada na camada de borda (autenticação server-side com sessão assinada), sem expor o painel publicamente.
   - Rotina agendada que fecha o mês automaticamente no dia 1º, gera o espelho individual em **PDF não editável** e envia por e-mail para cada colaborador com domínio corporativo verificado.

---

##  Arquitetura Conceitual

```mermaid
flowchart LR
    subgraph Terminal["Terminal Android (Quiosque)"]
        A[Câmera Frontal] --> B[Detecção Facial ML Kit]
        B --> C[Embedding Facial On-Device\nTensorFlow Lite]
        C --> D[Comparação Vetorial\nSimilaridade + Margem]
        D --> E[Registro de Ponto / Admin]
    end

    subgraph Cloud["Backend Serverless"]
        F[(Banco Relacional\nColaboradores • Batidas • Ocorrências)]
        G[Edge Functions\nGeração de PDF & Regras]
        H[Storage de Relatórios]
        I[Agendador Mensal\nDia 1º • 07:00]
        J[Provedor de E-mail\nDomínio Verificado]
    end

    subgraph Portal["Portal Web Gerencial"]
        K[Cloudflare Worker\nAuth Gate Server-Side]
        L[Dashboard Mensal\nKPIs • Folha A4 • Impressão]
    end

    E -->|Registra Batidas| F
    I -->|Dispara Fechamento| G
    G -->|Gera PDF Imutável| H
    G -->|Envia Anexo| J
    K -->|Sessão Protegida| L
    L -->|Consulta| F
    L -->|Solicita Relatório| G
