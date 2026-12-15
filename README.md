# Sidney José Roberto

**Rastreabilidade · Software de gestão · Automação industrial**

[Português](#portfólio-técnico) · [English](#technical-portfolio)

## Portfólio técnico

Trabalho com processos industriais, qualidade e desenvolvimento de sistemas. Gosto de começar por uma pergunta concreta de quem usa o sistema. Quando uma peça passa duas vezes pelo leitor, por exemplo, como saber se houve uma nova movimentação ou apenas uma segunda leitura?

### MedTrace • Rastreabilidade de ativos hospitalares

**Projeto em desenvolvimento · RFID UHF e histórico individual dos ativos**

Por quais setores um instrumental passou? Em qual caixa estava quando saiu para o centro cirúrgico? Quando voltou à Central de Material e Esterilização (CME) e quais ciclos de processamento foram registrados desde então?

No MedTrace, trabalho para que a equipe possa reconstruir esse percurso por meio de um identificador único para cada item. A proposta é vincular cada movimentação confirmada à data, ao setor de origem, ao destino e ao conjunto do qual o item fazia parte naquele momento. Assim, mesmo que um instrumental mude de caixa, seu histórico individual poderá ser consultado.

O foco inicial são instrumentais cirúrgicos e óticas. Também estudo aplicações para acompanhar ciclos de lavagem de enxovais, registrar movimentações de medicamentos e rastrear outros ativos hospitalares.

**O que já testei** • Comparei a leitura de microtags RFID UHF em diferentes montagens metálicas na bancada. A conferência de caixas fechadas é uma das aplicações em investigação. Ainda preciso validar a leitura coletiva e o registro das movimentações no fluxo hospitalar.

### Sistema de Gestão da Qualidade (SGQ) e ISO 9001

Trabalho na estruturação de procedimentos e registros de qualidade com base na ISO 9001. Na produção, por exemplo, organizo o fluxo de aprovação da peça piloto e os registros de inspeção que permitem verificar quem liberou o produto e quais critérios foram aplicados. Também atuo na avaliação de fornecedores e no acompanhamento de não conformidades.

Na área de instrumentais cirúrgicos, trabalho com a documentação de produtos, a rotulagem e a rastreabilidade por lote, considerando os requisitos das Resoluções da Diretoria Colegiada (RDCs) da Anvisa aplicáveis a esses produtos.

### Formação complementar

Fiz um curso de desenvolvimento de aplicativos para Android.

### Outras frentes de trabalho

| Projeto | Minha contribuição |
| --- | --- |
| Produção industrial e NFC | Defini como associar peças, ordens de produção, operadores e bancadas para registrar o andamento da montagem e da expedição. |
| SMAXIS ERP | Estruturo requisitos de gestão, permissões e integração de processos entre setores. |
| Agenda Fácil | Trabalho nos fluxos de agendamento, disponibilidade de profissionais, reagendamento e controle financeiro por estabelecimento. |
| Catálogo de produtos | Organizei o fluxo de revisão de imagens e as regras de compatibilidade entre produtos, modelos e anos de fabricação. |
| Cotação de fretes | Modelei o fluxo entre a solicitação de transporte e a comparação das propostas das transportadoras. |

### Exemplo de rastreabilidade • Um instrumental, duas caixas

Neste cenário fictício, a equipe consulta o histórico do instrumental **I-042** após uma troca de caixa.

| Momento | Evento confirmado | Informação preservada |
| --- | --- | --- |
| Segunda, 7h | A CME envia a caixa A ao centro cirúrgico. | O I-042 integrava a caixa A na saída. |
| Segunda, 13h | A CME confirma o retorno do I-042. | Leituras repetidas da tag correspondem a um único retorno. |
| Terça, 8h | Após o processamento, a equipe monta a caixa B com o I-042. | A nova associação com B preserva o registro anterior com A. |

Se surgir uma divergência na caixa A, a equipe poderá consultar a composição daquela saída, mesmo que hoje o I-042 esteja na caixa B.

**Tecnologias que utilizo em projetos** · RFID UHF, NFC, Raspberry Pi, TypeScript, React, Next.js, Node.js e PostgreSQL.

---

## Technical portfolio

**Traceability · Business software · Industrial automation**

I work on industrial processes, quality management and software development. I like to start with a question from the shop floor. When a reader detects the same part twice, how can we tell whether the part moved again or the reader simply picked it up a second time?

### MedTrace • Hospital asset traceability

**Project in development · UHF RFID and individual asset histories**

Which departments handled a particular instrument? Which tray was it in when it left for the operating room? When did it return to the sterile processing department, and which processing cycles have been recorded since then?

My goal with MedTrace is to help hospital teams reconstruct that journey using a unique identifier for each item. The proposed system would record the date, origin, destination and tray membership for each confirmed transfer. The history would remain with the instrument even when it moves to a different tray.

The initial focus is on surgical instruments and endoscopic optics. I am also exploring ways to track laundry cycles for hospital linens, record medication movements and trace other hospital assets.

**Bench testing so far** • I have compared UHF RFID microtag performance across different metal mounting configurations. Closed-tray verification is one application under investigation. Bulk identification and movement tracking in hospital workflows still require validation.

### Quality management system (QMS) and ISO 9001

I develop quality procedures and records based on ISO 9001. In manufacturing, for example, I define how the first sample is approved and how inspection records document who authorized product release and which criteria they applied. I also work on supplier evaluation and follow up on nonconformities.

For surgical instruments, I work on product documentation, labeling and lot traceability, taking into account the applicable resolutions (RDCs) issued by Brazil’s health regulatory agency, Anvisa.

### Additional training

I took a course in Android app development.

### Other projects

| Project | My contribution |
| --- | --- |
| Manufacturing and NFC | I defined how to link parts, work orders, operators and workstations to track assembly and dispatch. |
| SMAXIS ERP | I develop requirements for business processes, user permissions and integration across departments. |
| Agenda Fácil | I work on booking, staff availability, rescheduling and financial tracking for individual businesses. |
| Product catalog | I designed an image review workflow and compatibility rules for products, vehicle models and model years. |
| Freight quotations | I mapped the workflow from a shipping request to the comparison of carrier quotes. |

### Traceability example • One instrument, two trays

In this fictional scenario, the team looks up the history of instrument **I-042** after a tray change.

| Time | Confirmed event | Information retained |
| --- | --- | --- |
| Monday, 7 a.m. | Sterile processing sends tray A to the operating room. | I-042 was in tray A at dispatch. |
| Monday, 1 p.m. | Sterile processing confirms the return of I-042. | Repeated tag reads correspond to one return. |
| Tuesday, 8 a.m. | After processing, the team places I-042 in tray B. | The new assignment to B preserves the earlier record for A. |

If a discrepancy arises with tray A, the team can check its contents at the time of dispatch even though I-042 is now in tray B.

**Technologies I use in projects** · UHF RFID, NFC, Raspberry Pi, TypeScript, React, Next.js, Node.js and PostgreSQL.
