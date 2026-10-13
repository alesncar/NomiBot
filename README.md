# NomiBot

**Monitor de Nomeações Periciais**

Automação desktop que acompanha, todos os dias, as publicações judiciais dirigidas a uma equipe de perícia. Ela identifica nomeações, prazos e intimações, organiza tudo em planilhas e envia um boletim diário por e-mail.

> O código-fonte está num repositório privado. Esta página só descreve o projeto. Ela não contém código, dados, nomes de pessoas, instituições, processos nem credenciais.

## Problema

As nomeações de perito chegam por vários canais: diário eletrônico, plataformas de monitoramento de publicações, sistema processual do tribunal e e-mail. O mesmo ato aparece repetido, em formatos diferentes. A triagem manual era lenta e sujeita a perder nomeações com prazo curto.

## O que o sistema faz

- **Coleta multicanal:** API pública do diário de comunicações, plataformas de publicações (exportações automatizadas), caixa de e-mail (IMAP) e avisos do sistema processual, com fontes independentes coletadas em paralelo.
- **Deduplicação:** junta o mesmo ato vindo de fontes diferentes e reaproveita o teor mais completo.
- **Classificação em duas camadas:**
  - regras determinísticas: reiteração, homônimos, filtro de identidade e vetos por categoria;
  - modelo de linguagem com contraprova no mesmo pedido, retry, circuito de lote e modelo reserva.

  Os dados pessoais são mascarados antes de qualquer envio à IA.
- **Prazos e obrigações:** apura o prazo de cada ato (aceite, proposta de honorários, quesitos) e diferencia prazo apurado de estimativa.
- **Planilhas:** diárias e mensais, por empresa e unificadas. Edições manuais são absorvidas e propagadas para as demais planilhas, com backup incremental antes de cada gravação.
- **Boletim diário:** HTML em tabelas, compatível com Outlook clássico e novo, com o trecho da decisão, links para o processo e anexos numerados.
- **Ficha pericial:** a partir da decisão de nomeação, gera DOCX/PDF com vara, partes, quesitos e honorários, e registra cobertura e pendências quando falta informação.
- **Interface desktop** para rodar por período, sincronizar planilhas e enviar a planilha mensal sob demanda.
- **Segurança operacional:**
  - credenciais só em arquivo local, fora do versionamento;
  - trava contra execução simultânea;
  - nenhuma ação que produza efeito processual.

## Arquitetura (resumo)

```
fontes (diário, plataformas, e-mail, sistema processual)
        │  coleta paralela + cache
        ▼
normalização ─► deduplicação ─► regras ─► IA (dados mascarados) ─► roteamento
                                                                      │
        ┌─────────────────────────────┬───────────────────────────────┤
        ▼                             ▼                               ▼
  planilhas + histórico        boletim por e-mail             ficha pericial
  (backup, sincronização)      (HTML compatível Outlook)      (DOCX/PDF)
```

## Tecnologias

Python 3.14 · Playwright · google-genai · pandas e openpyxl · PyMuPDF, pdfplumber e pypdf · python-docx · customtkinter · IMAP/SMTP · unittest

## Números

- cerca de 20.800 linhas de código em 53 módulos;
- 775 testes automatizados (cerca de 10.800 linhas);
- duas instâncias independentes, uma por empresa, com regras de separação entre elas.

## Status

Em produção, uso interno. O repositório de código é privado.
