# Sidney José Roberto

**Rastreabilidade · Software de gestão · Automação industrial**

[Português](#portfólio-técnico) · [English](#technical-portfolio)

## Portfólio técnico

Trabalho com processos industriais, qualidade e desenvolvimento de sistemas. Gosto de começar por uma pergunta concreta de quem usa o sistema. Quando uma peça passa duas vezes pelo leitor, por exemplo, como saber se houve uma nova movimentação ou apenas uma segunda leitura?

### MedTrace • Instrumentais cirúrgicos e RFID UHF

**Pesquisa em andamento · Ensaios de bancada**

Investigo como identificar individualmente instrumentais metálicos e conferir o conteúdo de uma caixa cirúrgica fechada. Nos ensaios iniciais, comparei a leitura de microtags em diferentes montagens e observei variações no alcance. Ainda preciso determinar quais fatores explicam essas diferenças e em quais condições a leitura coletiva é confiável.

Uma das próximas verificações é retirar uma peça da caixa e deixá-la próxima à estação. Se a estação detectar essa peça e declarar a caixa completa, terá identificado a peça certa no lugar errado. Por isso, quero medir tanto as omissões quanto as falsas confirmações de caixa completa.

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

### Exemplo de raciocínio • Conferência de uma caixa

Considere uma caixa com três itens previstos. Os identificadores abaixo são fictícios.

| Itens previstos | Leituras recebidas | O que o sistema deve informar |
| --- | --- | --- |
| A, B, C | A, B, B | C não foi detectado. A segunda leitura de B não completa a caixa. |
| A, B, C | A, B, D | C não foi detectado e D estava fora da lista. |
| A, B, C | A, B, C | A lista coincide. A presença física de cada item dentro da caixa ainda depende da validação da área de leitura. |

Esse exemplo ilustra um requisito de projeto. A taxa de acerto do protótipo ainda precisa ser medida.

**Tecnologias que utilizo em projetos** · RFID UHF, NFC, Raspberry Pi, TypeScript, React, Next.js, Node.js e PostgreSQL.

---

## Technical portfolio

**Traceability · Business software · Industrial automation**

I work on industrial processes, quality management and software development. I like to start with a question from the shop floor. When a reader detects the same part twice, how can we tell whether the part moved again or the reader simply picked it up a second time?

### MedTrace • Surgical instruments and UHF RFID

**Research in progress · Bench testing**

I am investigating how to identify individual metal instruments and verify the contents of a closed surgical tray. In early bench tests, I compared microtag mounting configurations and observed differences in read range. I still need to isolate the factors behind those differences and determine when bulk reads are reliable.

One planned test involves removing an instrument from the tray and placing it near the reader. If the station detects that instrument and reports a complete tray, it has identified the right item in the wrong place. I want to measure both missed reads and false confirmations of complete trays.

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

### Worked example • Tray verification

Consider a tray with three expected items. The identifiers below are fictional.

| Expected items | Reader output | What the system should report |
| --- | --- | --- |
| A, B, C | A, B, B | C was not detected. A second read of B cannot complete the tray. |
| A, B, C | A, B, D | C was not detected and D was unexpected. |
| A, B, C | A, B, C | The identifiers match. Confirming physical presence inside the tray still depends on validating the read zone. |

This example illustrates a design requirement. Prototype accuracy remains to be measured.

**Technologies I use in projects** · UHF RFID, NFC, Raspberry Pi, TypeScript, React, Next.js, Node.js and PostgreSQL.
