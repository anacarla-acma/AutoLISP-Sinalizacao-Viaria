# Automação de Sinalização Viária com AutoLISP

![Capa do portfólio — esquema ilustrativo de sinalização viária](assets/capa-autolisp.svg)

**Road Traffic Engineering Automation with AutoLISP**

Desenvolvimento e autoria: **Ana Carla Machado Alves** · 2026

[Português](#português) | [English](#english) | [Estudo de caso interativo / Interactive case study](https://anacarla-acma.github.io/sinalizacao/)

## Português

### Sobre o projeto

Conjunto de rotinas de automação CAD voltadas à elaboração de projetos de sinalização viária horizontal e vertical. A iniciativa surgiu da identificação de tarefas repetitivas no desenho técnico de engenharia de tráfego, com o objetivo de reduzir o tempo de execução, melhorar a padronização e apoiar levantamentos quantitativos.

### Funcionalidades

| Área | Aplicação |
| --- | --- |
| Sinalização longitudinal | Demarcação de linhas divisórias de fluxos e faixas de trânsito |
| Sinalização transversal | Travessias de pedestres, linhas de retenção e marcas de redução de velocidade |
| Estacionamento | Demarcação de áreas de estacionamento e tratamento de acessos de garagem |
| Canalização | Geração de marcas de canalização e zebrado |
| Sinalização vertical | Apoio à composição e identificação de placas |
| Quantitativos | Contagem e categorização de elementos de sinalização |

As rotinas buscam incorporar parâmetros dos manuais brasileiros de sinalização de trânsito. A aplicação em projetos reais requer conferência técnica e adequação às condições locais.

### Sinalização V6 — catálogo de comandos

O manual técnico da versão V6 documenta 23 comandos, organizados nas seguintes famílias. A lista indica o escopo documentado, não uma certificação de funcionamento em todas as plataformas.

| Família | Comandos documentados |
| --- | --- |
| Horizontal longitudinal | BRS, LBO, LCO, LFO, LMS |
| Horizontal transversal | FTP, FTPE, LDP, LRE, LRV |
| Legendas e vagas especiais | LEGENDAS, VESP |
| Símbolos | PICTOS, SETAS |
| Ferramentas complementares | ATP, CP, EST, GAR, MAC, MOTOFAIXA, OT, SV, UT, ZEB |

[Conheça exemplos de aplicação](docs/demonstracoes.md) · [Explore o catálogo pesquisável no portfólio](https://anacarla-acma.github.io/sinalizacao/)

![Exemplos conceituais de aplicação de rotinas CAD](assets/exemplos-v6.svg)

### Resultados experimentais

Em estudo exploratório com duas participantes e quatro projetos, todos os projetos apresentaram redução de tempo. O pôster apresenta o seguinte exemplo individual:

| Indicador | Sem automação | Com automação |
| --- | ---: | ---: |
| Tempo de execução (um projeto) | 24 min | 8 min |
| Redução relativa | — | 66,7% |

![Comparação de produtividade: exemplo individual de 24 para 8 minutos](assets/resultado-produtividade.svg)

Nesse exemplo, a economia absoluta foi de 16 minutos. A redução de 66,7% refere-se a esse exemplo, não à média geral dos quatro projetos. Os resultados são preliminares.

### Divulgação científica

O trabalho **Automação de projetos de sinalização viária com rotinas AutoLISP em ambiente CAD** foi apresentado no **23º Congresso Rio de Transportes (RDT)**, nº 1771342, por Ana Carla Machado Alves e Marina Leite de Barros Baltar (UFRJ). O pôster descreve 13 comandos no recorte da pesquisa; o catálogo V6 documenta uma etapa posterior do desenvolvimento.

### Tecnologias e desenvolvimento

AutoLISP, Visual LISP, AutoCAD e GstarCAD. O desenvolvimento contou com apoio de ferramentas de IA (Claude e Gemini), seguido de ajustes e validação pela projetista. O projeto envolve geometria computacional aplicada ao desenho técnico, parametrização de rotinas e automação de processos. A compatibilidade depende da rotina e da versão do software CAD; a integração mais ampla com planilhas de orçamento está em desenvolvimento.

### Autoria e disponibilidade

Este repositório é exclusivamente uma apresentação de portfólio. Não distribui código-fonte das rotinas proprietárias, arquivos de instalação, desenhos internos, dados operacionais ou informações confidenciais. Para demonstrações e consultas sobre licenciamento, entre em contato pelo [perfil da autora no GitHub](https://github.com/anacarla-acma).

[Direitos autorais e condições de uso](COPYRIGHT.md)

---

## English

### About

A suite of CAD automation routines for road marking and traffic sign design. The project addresses repetitive engineering drafting tasks, aiming to reduce execution time, improve standardization and support quantity takeoffs.

### Features

| Area | Application |
| --- | --- |
| Longitudinal markings | Lane and opposing-flow separation lines |
| Transverse markings | Pedestrian crossings, stop lines and speed reduction markings |
| Parking | Parking area markings and driveway access adjustments |
| Channelization | Traffic channelization and hatched markings |
| Vertical signage | Assistance with traffic sign layout and identification |
| Quantity takeoff | Counting and categorization of signage elements |

The routines aim to incorporate parameters from Brazilian traffic signage manuals. Real-world use requires technical review and adaptation to local conditions.

### Sinalização V6 command catalog

The V6 technical manual documents 23 commands across longitudinal markings, transverse markings, legends, special parking spaces, symbols and supplementary tools. The research poster covered 13 commands at the time of the study. See the Portuguese catalog above and the [illustrative application examples](docs/demonstracoes.md). Documentation does not imply universal compatibility or technical approval.

### Experimental results

An exploratory study involving two participants and four projects found time savings in all four. The poster reports the following individual example:

| Metric | Without automation | With automation |
| --- | ---: | ---: |
| Execution time (one project) | 24 min | 8 min |
| Relative reduction | — | 66.7% |

The absolute saving in this example was 16 minutes. The 66.7% reduction refers to this single example, not the average across all four projects. The results are preliminary.

### Scientific dissemination

The work was presented at the **23rd Rio de Transportes Congress (RDT)**, submission no. 1771342, by Ana Carla Machado Alves and Marina Leite de Barros Baltar (UFRJ).

### Technology and development status

AutoLISP, Visual LISP, AutoCAD and GstarCAD. AI tools (Claude and Gemini) supported programming, followed by adjustments and validation by the designer. The project includes computational geometry for technical drafting, parametric routines and process automation. Compatibility depends on the routine and CAD version; broader cost-estimation spreadsheet integration is under development.

### Authorship and availability

This repository is exclusively a portfolio presentation. It does not distribute proprietary routine source code, installation files, internal drawings, operational data or confidential information. For demonstrations and licensing inquiries, contact the author through her [GitHub profile](https://github.com/anacarla-acma).

[Copyright and terms of use](COPYRIGHT.md)

---

© 2026 Ana Carla Machado Alves. Todos os direitos reservados / All rights reserved.
