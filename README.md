# Sidney José Roberto

**Gestão da qualidade · Auditoria regulatória · Software e IA · Rastreabilidade · Automação industrial**

[Português](#portfólio-técnico) · [English](#technical-portfolio)

## Portfólio técnico

Trabalho com processos industriais, qualidade e desenvolvimento de sistemas. Gosto de começar por uma pergunta concreta de quem usa o sistema. Quando uma peça passa duas vezes pelo leitor, por exemplo, como saber se houve uma nova movimentação ou apenas uma segunda leitura?

### MedTrace • Rastreabilidade de ativos hospitalares

**Projeto em desenvolvimento · RFID UHF e histórico individual dos ativos**

Por quais setores um instrumental passou? Em qual caixa estava quando saiu para o centro cirúrgico? Quando voltou à Central de Material e Esterilização (CME) e quais ciclos de processamento foram registrados desde então?

No MedTrace, trabalho para que a equipe possa reconstruir esse percurso por meio de um identificador único para cada item. A proposta é vincular cada movimentação confirmada à data, ao setor de origem, ao destino e ao conjunto do qual o item fazia parte naquele momento. Assim, mesmo que um instrumental mude de caixa, seu histórico individual poderá ser consultado.

O foco inicial são instrumentais cirúrgicos e óticas. Também estudo aplicações para acompanhar ciclos de lavagem de enxovais, registrar movimentações de medicamentos e rastrear outros ativos hospitalares.

**O que já testei** • Comparei a leitura de microtags RFID UHF em diferentes montagens metálicas na bancada. A conferência de caixas fechadas é uma das aplicações em investigação. Ainda preciso validar a leitura coletiva e o registro das movimentações no fluxo hospitalar.

### Coyote Systems • Sistema de Gestão da Qualidade integrado

Na Coyote, participei de todo o desenvolvimento do Sistema de Gestão da Qualidade (SGQ), desde o mapeamento dos processos com base na ISO 9001 até a implementação do módulo no Coyote Systems. O SGQ já está integrado à plataforma e conta com recursos de inteligência artificial.

Minha contribuição foi traduzir os requisitos da norma em decisões que as equipes precisam tomar no dia a dia. Para cada etapa, trabalhei na definição dos critérios, das responsabilidades e dos registros que permitem verificar o que aconteceu.

| Processo | Como estruturei o controle |
| --- | --- |
| Escopo e processos | Reuni em um documento as partes interessadas, o escopo do SGQ e as relações entre os setores. |
| Desenvolvimento de produtos | Defini em que fase realizar os ensaios sonoros de escapamentos e como documentar os resultados na validação do produto. |
| Comercial | Trabalhei na análise dos pedidos e no registro de mudanças nos requisitos do cliente. |
| Compras | Estruturei a avaliação de fornecedores por pontuação, com três resultados possíveis — aprovação, aprovação com restrição ou reprovação. |
| Produção | Organizei a aprovação obrigatória da peça piloto, os critérios de amostragem e os registros de inspeção por setor. |
| Auditoria e melhoria | Acompanho não conformidades e ações corretivas, relacionando cada ocorrência ao requisito avaliado e às evidências disponíveis. |

**Como verifico uma liberação de produção** — Começo pelo registro da peça piloto. Depois, confiro quais critérios a equipe aplicou à amostra e quem autorizou a liberação. Se falta uma dessas informações, consigo identificar em que etapa o registro precisa ser revisto. Esse percurso orienta tanto o desenho do software quanto meu trabalho de auditoria.

Também trabalho com procedimentos de manutenção, embalagem e assistência técnica, incluindo o acompanhamento de garantias e a análise de indicadores em reuniões gerenciais.

### Auditoria regulatória • Dispositivos médicos

Atuo como auditor de conformidade com as Resoluções da Diretoria Colegiada (RDCs) da Anvisa aplicáveis a dispositivos médicos. Na Cicarelli, trabalho com a regularização de instrumentais cirúrgicos, documentação técnica, rotulagem e identificação única de dispositivos (UDI).

Uma das verificações é cruzar o código do instrumento e o lote gravados na peça com a etiqueta e os registros do produto. Isso permite investigar uma ocorrência mesmo depois que o instrumental foi separado da embalagem.

### Formação complementar

Fiz um curso de desenvolvimento de aplicativos para Android.

### Produção industrial • Rastreabilidade por NFC

Defini como vincular peça, ordem de produção, operador e bancada na montagem e na expedição. A estação combina Raspberry Pi, leitor NFC PN532 e uma interface local. O operador se identifica pelo crachá e consulta o estado da ordem, a quantidade prevista e o total produzido.

### SMAXIS ERP

Modelo os processos que atravessam vários setores e defino as permissões de cada perfil. Um dos desafios é manter a informação disponível para a próxima equipe e limitar quem pode alterar cada registro. A plataforma está em desenvolvimento.

### Agenda Fácil • Plataforma SaaS

Trabalho no agendamento online por estabelecimento, considerando disponibilidade dos profissionais e feriados locais. O cliente pode reagendar ou cancelar por link. Para o gestor, a visão mensal reúne serviços, vendas, despesas e comissões para apurar o resultado. A aplicação usa React, Node.js e TypeScript.

### Catálogo digital Coyote

Organizei a compatibilidade de cada produto com modelos de motocicleta e intervalos de anos. No fluxo de imagens, a equipe de mídia preserva o original e prepara o material. A gerência comercial revisa e publica. O pacote comercial reúne código, descrição, aplicações, vídeos e laudos disponíveis.

### CRM e prospecção comercial

Trabalhei na integração do WhatsApp via Z-API com uma fila registrada em PostgreSQL. O sistema acompanha o estado de cada contato, respeita bloqueios de envio e pausa a fila se a conexão cair. A equipe consegue distinguir mensagens enviadas, respostas e falhas.

### Cotação de fretes

Modelei o fluxo entre a solicitação de transporte e a escolha da transportadora. A equipe reúne as propostas ligadas à mesma solicitação para comparar as condições oferecidas antes de decidir.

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

**Quality management · Regulatory auditing · Software and AI · Traceability · Industrial automation**

I work on industrial processes, quality management and software development. I like to start with a question from the shop floor. When a reader detects the same part twice, how can we tell whether the part moved again or the reader simply picked it up a second time?

### MedTrace • Hospital asset traceability

**Project in development · UHF RFID and individual asset histories**

Which departments handled a particular instrument? Which tray was it in when it left for the operating room? When did it return to the sterile processing department, and which processing cycles have been recorded since then?

My goal with MedTrace is to help hospital teams reconstruct that journey using a unique identifier for each item. The proposed system would record the date, origin, destination and tray membership for each confirmed transfer. The history would remain with the instrument even when it moves to a different tray.

The initial focus is on surgical instruments and endoscopic optics. I am also exploring ways to track laundry cycles for hospital linens, record medication movements and trace other hospital assets.

**Bench testing so far** • I have compared UHF RFID microtag performance across different metal mounting configurations. Closed-tray verification is one application under investigation. Bulk identification and movement tracking in hospital workflows still require validation.

### Coyote Systems • Integrated quality management system

I helped develop Coyote’s quality management system (QMS) from initial ISO 9001 process mapping through software implementation. The QMS is integrated into Coyote Systems and includes AI capabilities.

I translated requirements into decisions teams make every day, defining the criteria, responsibilities and records needed to review each decision.

| Process | Controls I helped design |
| --- | --- |
| Scope and processes | I documented interested parties, QMS scope and interactions between departments in a single reference. |
| Product development | I defined when to test exhaust noise during development and how to document the results for product validation. |
| Sales | I worked on order review and records of changes to customer requirements. |
| Purchasing | I designed a scoring process for approving suppliers, approving them with restrictions or rejecting them. |
| Manufacturing | I organized mandatory first-piece approval, sampling criteria and inspection records for each department. |
| Auditing and improvement | I track nonconformities and corrective actions against the relevant requirements and available evidence. |

**Reviewing a production release** — I start with the first-piece approval record. I then check which criteria the team applied to the sample and who authorized release. Missing information tells me where to review the recordkeeping process. This approach guides both my software design and audit work.

I also work on maintenance, packaging and after-sales procedures, including warranty tracking and performance reviews with management.

### Regulatory auditing • Medical devices

I audit medical device processes against applicable resolutions (RDCs) issued by Brazil’s health regulatory agency, Anvisa. At Cicarelli, I work on regulatory submissions for surgical instruments, technical documentation, labeling and unique device identification (UDI).

One check involves matching the product code and lot marked on the instrument to its label and product records. This supports investigations even after the instrument has been separated from its packaging.

### Additional training

I took a course in Android app development.

### Manufacturing • NFC traceability

I defined how to link parts, work orders, operators and workstations during assembly and dispatch. Each station combines a Raspberry Pi, a PN532 NFC reader and a local interface. Operators identify themselves with a badge and check order status, target quantity and completed units.

### SMAXIS ERP

I model workflows across departments and define permissions for each role. One challenge is keeping records available to the next team while controlling who can change them. The platform is under development.

### Agenda Fácil • SaaS scheduling platform

I work on online booking that accounts for staff availability and local holidays at each business. Customers can reschedule or cancel through a link. Managers can review monthly earnings from services and sales alongside expenses and commissions. The application uses React, Node.js and TypeScript.

### Coyote digital catalog

I organized product fitment by motorcycle model and year range. The media team retains original images and prepares them for review. Sales management approves and publishes the material. Sales packages include product codes, descriptions, fitment details, videos and available test reports.

### CRM and sales outreach

I worked on WhatsApp integration through Z-API with a PostgreSQL message queue. The system tracks each contact, respects opt-outs and pauses when connectivity drops. Staff can distinguish sent messages, replies and failures.

### Freight quotations

I mapped the process from a shipping request to carrier selection. Teams can compare offers tied to the same request before choosing a carrier.

### Traceability example • One instrument, two trays

In this fictional scenario, the team looks up the history of instrument **I-042** after a tray change.

| Time | Confirmed event | Information retained |
| --- | --- | --- |
| Monday, 7 a.m. | Sterile processing sends tray A to the operating room. | I-042 was in tray A at dispatch. |
| Monday, 1 p.m. | Sterile processing confirms the return of I-042. | Repeated tag reads correspond to one return. |
| Tuesday, 8 a.m. | After processing, the team places I-042 in tray B. | The new assignment to B preserves the earlier record for A. |

If a discrepancy arises with tray A, the team can check its contents at the time of dispatch even though I-042 is now in tray B.

**Technologies I use in projects** · UHF RFID, NFC, Raspberry Pi, TypeScript, React, Next.js, Node.js and PostgreSQL.

