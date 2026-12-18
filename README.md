# Phytolith Domain Ontology (`phytoliths`)

[![Version](https://img.shields.io/badge/version-0.4.6-2b5b84.svg)](https://github.com/wdomingues/phytoliths-ontology/releases/tag/v0.4.6)
[![Methodology](https://img.shields.io/badge/methodology-SABiO%202.0-1f7a6e.svg)](https://ceur-ws.org/Vol-1301/ontocomodise2014_2.pdf)
[![Foundational Ontology](https://img.shields.io/badge/foundation-UFO%20%7C%20OntoUML%20%7C%20gUFO-5e3c99.svg)](https://github.com/nemo-ufes/gufo)
[![Language](https://img.shields.io/badge/syntax-Tonto%20%7C%20OWL%202%20(Turtle)-c96a2b.svg)](https://w3id.org/tonto)
[![Standard](https://img.shields.io/badge/nomenclature-ICPN%202.0-3b7a57.svg)](https://doi.org/10.1093/aob/mcz064)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)

Ontologia de domínio de referência e operacional sobre **biossilicificação e fitólitos** (`phytoliths`, v0.4.6), conduzida segundo o método **SABiO 2.0**, fundamentada na **Unified Foundational Ontology (UFO-A e UFO-B)**, modelada textualmente em **Tonto/OntoUML** e operacionalizada em **OWL 2 / gUFO** com verificação via **SPARQL** no **Stardog Studio**.

O modelo integra conhecimentos historicamente fragmentados entre dois subcampos científicos: a **pesquisa em silício (Si) vegetal** (bioquímica da biomineralização, fisiologia vegetal, fitopatologia e agronomia — eixo *ICSA*) e a **pesquisa em fitólitos** (anatomia e taxonomia vegetal, nomenclatura **ICPN 2.0**, arqueobotânica e paleoecologia — eixo *IMPR*).

---

## Métricas e Identificadores Semânticos

| Elemento | Detalhe |
| :--- | :--- |
| **Versão** | `0.4.6` |
| **Arquitetura** | 3 módulos, **41 classes**, **7 conjuntos de generalização (`genset`)**, **19 associações principais** (+ **4 mediações nomeadas**) e **15 enumerações** |
| **Namespace da Ontologia (`phytoliths:`)** | `http://purl.org/wdomingues/phytoliths-ontology/ttl#` |
| **Version IRI Planejado** | `http://purl.org/wdomingues/phytoliths-ontology/ttl/0.4.6#` |
| **URI do Código-Fonte Tonto** | `http://purl.org/wdomingues/phytoliths-ontology/tonto` |
| **Namespace das Instâncias (`data:`)** | `http://purl.org/wdomingues/phytoliths-ontology/data#` |
| **Idiomas da Documentação** | Bilíngue — Inglês (`@label`) e Português (`@label:pt-br`, `@pt-br`) |

---

## Arquitetura Modular

### Módulo A — Biomineralização Comparada, Taxonomia e Bioquímica (23 classes)
Distingue a mineralização abiótica (`AbioticMineralization`) da biomineralização (`Biomineralization`, particionada em `Biosilicification` e `NonSiliceousBiomineralization`) sob o *ultimate sortal* de evento `MineralizationProcess`. Decompõe estruturalmente (`@structural`) a biossilicificação nos subeventos `SiliconUptake` e `SilicaPolymerization` (ligados por `@historicalDependence`), consome `MonosilicicAcid` ($	ext{H}_4	ext{SiO}_4$) e modela a espinha filogenética eucariota (`Organism` $
ightarrow$ `Eukaryote` $
ightarrow$ `Viridiplantae` $
ightarrow$ `Streptophyta`), os grupos comparativos (`SiliceousSponge`, `Diatom`, `Silicoflagellate`, `Radiolarian`), os compartimentos (`SilicificationCompartment`), as estruturas resultantes (`BiogenicSilicaStructure`) e os agentes bioquímicos (`SiliconTransporterProtein`, `SilicaPrecipitationProtein` e `NonProteicMediator`).

### Módulo B — Anatomia de Embriófitas, Sítios de Silicificação e Funções Adaptativas (10 classes)
Especializa o ramo vegetal em `Embryophyta` (plantas terrestres), registrando estratégia fisiológica de acumulação de silício e teor na massa seca. Estrutura a anatomia vegetal em cadeia de composição funcional (`@componenthood`: `Embryophyta` $
ightarrow$ `PlantOrgan` $
ightarrow$ `PlantTissue` $
ightarrow$ `PlantCell`), define os sítios subcelulares de deposição (`PlantSilicificationLocus`: lúmen celular, parede celular, espaço intercelular e camada subcuticular) e modela as disposições adaptativas em vida como modos intrínsecos (`AdaptiveFunction`: `MechanicalSupport`, `AntiHerbivoryDefense`, `PathogenBarrier` e `AbioticStressMitigation`).

### Módulo C — Morfologia (ICPN 2.0) e Referência Taxonômica (8 classes)
Especializa `BiogenicSilicaStructure` em `Phytolith`, particionando-o nos 12 morfotipos gerais do ICPN 2.0 (`GeneralMorphotypePhytolith`), nas 7 células curtas silicosas de gramíneas (`GSSCPPhytolith`, com atributo obrigatório `epidermalOrientation`) e em 8 morfotipos diagnósticos especializados codificados com prefixo `CUS_` (`SpecializedDiagnosticPhytolith`). Separa espécimes físicos de catálogos (`MorphotypeConcept` e `TaxonConcept`, incluindo via fotossintética $	ext{C}_3$, $	ext{C}_4$ ou CAM) por meio de dois relatores: `MorphotypeClassification` (suportando formas puras e intermediárias do ICPN 2.0 com cardinalidade `0..2`) e `TaxonomicProductionAssociation` (reificando a relação N:M de multiplicidade, redundância taxonômica, especificidade diagnóstica e origem anatômica).

---

## Artefatos do Repositório

### Ontologia e Dados (`ontology/`)
* **Ontologia de Referência (Tonto / UFO / OntoUML):** [`ontology/phytoliths-ontology.tonto`](ontology/phytoliths-ontology.tonto)
* **Ontologia Operacional (OWL 2 / gUFO — Turtle):** [`ontology/phytoliths-ontology.ttl`](ontology/phytoliths-ontology.ttl)
* **Instanciação de Teste (ABox — Turtle):** [`ontology/phytoliths-ontology-instances.ttl`](ontology/phytoliths-ontology-instances.ttl)

### Consultas de Verificação SPARQL (`sparql-queries/`)
* **QC1 — Mineralização Abiótica vs. Biomineralização:** [`sparql-queries/qc1-mineralization-origin.rq`](sparql-queries/qc1-mineralization-origin.rq)
* **QC2 — Estruturas Silicosas e Compartimentos por Grupo Eucarioto:** [`sparql-queries/qc2-structures-compartments.rq`](sparql-queries/qc2-structures-compartments.rq)
* **QC3 — Maquinaria Bioquímica Comparada:** [`sparql-queries/qc3-biochemical-machinery.rq`](sparql-queries/qc3-biochemical-machinery.rq)
* **QC4 — Compartilhamento de Mediadores e Compartimentos entre Linhagens:** [`sparql-queries/qc4-shared-mediators.rq`](sparql-queries/qc4-shared-mediators.rq)
* **QC5 — Morfotipos Diagnósticos, Táxons e Origem Anatômica:** [`sparql-queries/qc5-diagnostic-morphotypes.rq`](sparql-queries/qc5-diagnostic-morphotypes.rq)
* **QC6 — Classificação Pura/Intermediária, Redundância e Via Fotossintética:** [`sparql-queries/qc6-classification-redundancy.rq`](sparql-queries/qc6-classification-redundancy.rq)
* **Auditoria de Integridade — Limite Intermediário ICPN 2.0 (`0..2`):** [`sparql-queries/audit-icpn-intermediate-limit.rq`](sparql-queries/audit-icpn-intermediate-limit.rq)

### Relatório Técnico e Apresentação
* **Relatório Final (CEUR-WS PDF):** [`report/Ontology_of_Phytoliths_-_Report.pdf`](report/Ontology_of_Phytoliths_-_Report.pdf)
<!--
* **Projeto LaTeX (Oleafly):** [`report/oleafly/`](report/oleafly/)
* **Slides e Diagramas Modulares:** [`slides/`](slides/)
-->
---

## Execução das Consultas SPARQL no Stardog Studio

1. Acesse o **[Stardog Studio](https://cloud.stardog.com/u/0/studio/)** (ou uma instância local do Stardog Server) e conecte-se ao seu endpoint.
2. Crie um novo banco de dados RDF (por exemplo, `phytoliths_kg`) na aba **Databases** $
ightarrow$ **Create Database**.
3. Na aba **Data** (ou **Load Data**) do banco criado, carregue os arquivos da pasta `ontology/`:
   * [`ontology/phytoliths-ontology-instances.ttl`](ontology/phytoliths-ontology-instances.ttl) *(obrigatório para executar QC1–QC6 e a auditoria `ASK`)*;
   * [`ontology/phytoliths-ontology.ttl`](ontology/phytoliths-ontology.ttl) *(opcional para inspeção do TBox OWL 2/gUFO junto ao ABox)*.
4. Abra o editor **Workspace** (aba **SPARQL**), selecione o banco `phytoliths_kg` no menu superior e cole o conteúdo de qualquer arquivo `.rq` da pasta [`sparql-queries/`](sparql-queries/).
5. Clique em **Run** (ou pressione `Ctrl + Enter`):
   * **QC1–QC6** retornam tabelas relacionais validando as seis Questões de Competência do projeto;
   * **`audit-icpn-intermediate-limit.rq`** executa uma consulta `ASK` que deve retornar **`false`**, confirmando que nenhum fitólito do ABox ultrapassa o limite de 2 morfotipos intermediários do ICPN 2.0.

<!--
> **Nota sobre propriedades exportadas pelo `tonto gufo`:** O arquivo `phytoliths-ontology.ttl` gerado automaticamente pela extensão Tonto qualifica propriedades e literais de enumeração com o nome da classe (ex.: `phytoliths:Organism.performs`), enquanto `phytoliths-ontology-instances.ttl` e as consultas em `sparql-queries/` adotam a forma plana (`phytoliths:performs`) para manter leitura direta nas consultas do relatório. Para executar QC1–QC6 no Stardog Studio sem exigir alinhamento adicional, mantenha o **Reasoning** desativado (padrão) ao consultar o ABox.
-->
---

## Autoria e Créditos

* **Autor:** Winne Pereira Ignacio Domingues — PPGI/UFES ([ORCID](https://orcid.org/0000-0003-2871-9589) | [Lattes](https://busca-cv-lattes.cnpq.br/curriculo/2092130056204277) | `wdomingues.sci&#64;gmail.com`)
* **Especialista de Domínio (Botânica e Biomineralização):** Sarah Fricks Ricardo Domingues — Mestre e Doutoranda em Botânica, Museu Nacional/UFRJ ([ORCID](https://orcid.org/0000-0001-6586-0202) | [Lattes](https://busca-cv-lattes.cnpq.br/curriculo/5319602846889223) | `sarah.fricks&#64;gmail.com`)
* **Contexto Acadêmico:** Projeto desenvolvido na disciplina **Ontologias e Grafos de Conhecimento (`PINF6112`)** do Programa de Pós-Graduação em Informática (PPGI/UFES), ministrada pelo Prof. Dr. João Paulo Andrade Almeida (Período 2026/2).

## Licença

Salvo indicação em contrário nos arquivos do template CEUR-WS em `report/oleafly/`, os artefatos desta ontologia e documentação são distribuídos sob a licença **Creative Commons Attribution 4.0 International (CC BY-SA 4.0)**.
