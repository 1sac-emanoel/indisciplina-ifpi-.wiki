# 1. Escopo de Projeto
O projeto tem como objetivo desenvolver um **sistema informatizado para gerenciamento disciplinar**, destinado a apoiar e automatizar o fluxo de registro, tratamento e acompanhamento de infrações estudantis na instituição. O sistema atuará como complemento aos procedimentos atualmente realizados de forma manual, oferecendo suporte à **emissão e controle de advertências**, **registro estruturado de ocorrências** e **gestão de suspensões**, além de permitir **integração futura** com outros módulos institucionais.

Atualmente, devido ao fluxo de informações distribuído entre diversos agentes, muitas advertências não são encaminhadas corretamente à coordenação ou aos responsáveis, e não há um acompanhamento preciso da quantidade de notificações associadas a cada aluno. O sistema proposto fornecerá mecanismos automatizados para **registrar e contabilizar ocorrências**, aplicar regras previstas no **regulamento disciplinar**, padronizar registros, eliminar o uso de documentos físicos e melhorar a comunicação entre professores, coordenação e responsáveis. O sistema também impedirá a execução de ações que não estejam previstas no procedimento disciplinar formal, garantindo conformidade com o fluxo regulamentado.

---

# 2. Problema

## 2.1 Instrução do Problema
|   |   |   |
|---|---|---|
| **Problema** | Gerenciamento Disciplinar | Processo manual e falta de organização, dificultando o acompanhamento de advertências, ocorrências e suspensões. |
| **Afetado(os)** | Coordenação | Impacta diretamente a eficiência da coordenação, prejudicando tomadas de decisão e aumentando retrabalho. |
| **Impacto** | Consequências Insuficientes | A ausência de registros confiáveis favorece a repetição de comportamentos inadequados no ambiente escolar. |
| **Solução** | Sistema de Gerenciamento Disciplinar | Desenvolver um sistema digital que registre, organize e acompanhe advertências e suspensões de forma padronizada. |

## 2.2 Problemas a serem resolvidos
| Problema | Descrição |
|---------|-----------|
| Falta de organização no registro disciplinar | O processo manual provoca perda de informações, inconsistências e dificuldade de visualizar o histórico de cada aluno. |
| Lista de Indisciplinas | Dificuldade de visualizar alunos com medidas disciplinares vigentes. Alguns alunos podem ter advertências, suspensões, etc. |
| Dificuldade de acesso ao histórico | A coordenação não consegue consultar rapidamente o histórico completo de ocorrências, prejudicando decisões e acompanhamentos. |
| Ausência de padronização | Cada funcionário registra advertências de forma diferente, comprometendo a precisão e confiabilidade dos dados. |
| Alto tempo gasto no processo | O fluxo manual demanda esforço operacional significativo e reduz a eficiência administrativa. |
| Risco de erro humano | Informações podem ser perdidas, duplicadas ou registradas incorretamente, prejudicando o processo disciplinar. |

---

# 3. Descrição da Parte Interessada e do Usuário

## 3.1 Partes Interessadas
| Interessado | Descrição |
|-------------|-----------|
| Professores | Responsáveis por registrar ocorrências e justificar cada evento disciplinar. |
| Coordenação | Responsável por supervisionar, validar e monitorar as ocorrências registradas, além de aplicar penalidades. |
| Alunos | Sujeitos às ocorrências, advertências e suspensões conforme o regulamento. |
| Responsáveis | Recebem notificações e acompanham o histórico disciplinar do aluno. |

## 3.2 Usuários
| Usuário | Descrição |
|---------|-----------|
| Professor | Registra ocorrências e acompanha seus envios. |
| Coordenação | Gerencia ocorrências, consulta histórico completo e aplica penalidades conforme regras automatizadas. |
| Aluno | Recebe notificações referentes às ocorrências e penalidades aplicadas. |
| Responsável | Consulta notificações e o histórico disciplinar do aluno. |

---

# 4. Visão Geral do Produto

## 4.1 Perspectiva do Produto
O sistema web de gerenciamento disciplinar atua como uma solução integrada ao fluxo institucional, substituindo registros manuais por um ambiente digital padronizado. Ele centraliza informações, padroniza procedimentos disciplinares e organiza todo o ciclo de registro, análise e aplicação de penalidades.

## 4.2 Resumo dos Recursos
O sistema disponibilizará:
* Registro estruturado de advertências e ocorrências  
* Consulta ao histórico disciplinar do aluno  
* Geração de relatórios institucionais  
* Notificação automática aos responsáveis  
* Gerenciamento baseado em perfis de acesso (coordenação e professores)

---

# 5. Recursos do Produto (Funcionalidades)

---

# 6. Casos de Uso

## 6.1 Diagrama de Casos de Uso

## 6.2 Fluxo de Casos de Uso

---

# 7. Restrições

## 7.1 Restrições de Design
- Interface responsiva  
- Arquitetura baseada em aplicação web  
- Padronização dos fluxos disciplinares  

## 7.2 Restrições de Segurança
- Controle de acesso por perfis  
- Registros imutáveis de ocorrências  
- Logs de auditoria  

## 7.3 Restrições de Metodologia (Processos e Ferramentas)
- Adoção das ferramentas definidas pela instituição  
- Conformidade com padrões documentais de engenharia de software  
- Aderência aos processos da disciplina de APS  
