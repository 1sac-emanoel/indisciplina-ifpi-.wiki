# 1. Escopo do Projeto

O projeto tem como objetivo desenvolver um sistema informatizado para gerenciar o processo disciplinar da instituição, substituindo os registros manuais e centralizando informações sobre ocorrências, advertências e suspensões. 

O sistema permitirá registrar todos os tipos de medidas disciplinares previstas institucionalmente — incluindo ocorrências e advertências orais, que atualmente não são documentadas — e possibilitará o acompanhamento da situação disciplinar de cada aluno de forma clara e acessível aos setores autorizados.

Além disso, o sistema incluirá mecanismos de comunicação automática e transparente entre coordenação, professores, pedagogia, responsáveis e demais setores envolvidos, garantindo que medidas vigentes sejam visualizadas de forma rápida. As notificações ocorrerão preferencialmente via WhatsApp, devido à baixa efetividade do uso de e-mail e ligações, conforme relatado pela direção.

O escopo também contempla funcionalidades de acompanhamento da reincidência, exibição de medidas disciplinares ativas, geração de relatórios e padronização do fluxo disciplinar.


# 2. Problema

## 2.1 Instrução do Problema
| Campo | Parte Interessada | Descrição |
|-------|-------------------|-----------|
| Problema | Coordenação | Processo disciplinar manual e fragmentado, dificultando registro, organização e acompanhamento de advertências e suspensões. |
| Afetado | Coordenação e Setores Institucionais | A falta de transparência impede que setores relevantes (pedagogia, secretaria, direção) acompanhem medidas vigentes. |
| Impacto | Instituição e Alunos | Ausência de controle e histórico confiável prejudica tomada de decisões e acompanhamento da indisciplina. |
| Solução | Sistema de Gerenciamento Disciplinar | Registro digital, comunicação automática, acesso controlado e acompanhamento contínuo da situação disciplinar. |

## 2.2 Problemas a serem resolvidos
| Problema | Descrição |
|---------|-----------|
| Falta de organização no registro disciplinar | O processo manual causa perda de informações e inconsistências. |
| Dificuldade de visualizar medidas disciplinares vigentes | A coordenação não consegue identificar rapidamente alunos com advertências ou suspensões ativas. |
| Falta de transparência entre setores | Pedagogia, secretaria e direção carecem de acesso adequado às informações disciplinares. |
| Ausência de registro de advertências orais | Advertências verbais, previstas no Art. 138, não são documentadas atualmente, prejudicando o histórico do aluno. |
| Comunicação ineficaz com responsáveis | Contato por e-mail e telefone é inviável; responsáveis deixam de ser informados. |
| Risco de falhas humanas | Dados podem ser perdidos, omitidos ou duplicados devido à informalidade do processo. |
| Acompanhamento insuficiente da reincidência | Não há monitoramento adequado da repetição de condutas inadequadas. |

# 3. Descrição da Parte Interessada e do Usuário

## 3.1 Partes Interessadas
| Interessado | Descrição |
|-------------|-----------|
| Professores | Registram ocorrências e relatam incidentes. |
| Coordenação | Supervisiona o processo disciplinar. |
| Direção | Consulta informações para tomada de decisões, valida registros e aplica penalidades. |
| Alunos | Sujeitos às ocorrências e penalidades. |
| Responsáveis | Devem ser notificados e acompanhar a situação disciplinar do aluno. |

## 3.2 Usuários do Sistema
| Usuário | Descrição |
|---------|-----------|
| Professor | Registra ocorrências e acompanha seus envios. |
| Coordenação | Gerencia registros, consulta histórico e aplica penalidades. |
| Direção | Consulta histórico e medidas vigentes. |
| Responsável | Recebe notificações via WhatsApp e verifica histórico. |
| Aluno | Recebe notificações de advertências e suspensões. |

# 4. Visão Geral do Produto

## 4.1 Perspectiva do Produto
O sistema se integrará ao fluxo disciplinar da instituição, eliminando o uso de documentos físicos e planilhas não padronizadas. Ele centralizará informações, padronizará registros e oferecerá acesso adequado aos profissionais autorizados.

O sistema dará suporte ao acompanhamento contínuo do comportamento do aluno, permitindo identificar rapidamente medidas ativas e reincidências.

## 4.2 Resumo dos Recursos
- Registro estruturado de advertências orais e escritas
- Registro de suspensões
- Painel com medidas disciplinares vigentes
- Histórico completo do aluno
- Acompanhamento da reincidência
- Notificações automáticas via WhatsApp
- Perfis de acesso (professores, coordenação, direção)
- Geração de relatórios
- Registro de evidências e justificativas
- Padronização dos formulários disciplinares

# 5. Recursos do Produto (Funcionalidades)
- Registrar advertência oral  
- Registrar advertência escrita  
- Registrar suspensão  
- Consultar histórico do aluno  
- Listar medidas disciplinares ativas  
- Enviar notificações automáticas via WhatsApp  
- Notificar responsáveis, professores e alunos  
- Gerar relatórios por aluno, turma ou tipo de ocorrência  
- Controlar permissões de acesso  
- Registrar justificativas e evidências do incidente  

# 6. Casos de Uso
## 6.1 Diagrama de Casos de Uso
<img width="772" height="721" alt="diagrama uso" src="https://github.com/user-attachments/assets/fb920e06-de9b-4774-b12e-7b8bb275aad4" />

# 6.2 Fluxos de Caso de Uso

## **Professor**

O professor acessa o sistema.  
Seleciona uma das opções:

### **Registrar Ocorrências**
- O sistema solicita: aluno, descrição e data.
- O professor preenche as informações.
- O sistema valida os dados.
- O sistema registra a ocorrência.
- O sistema disponibiliza a ocorrência para consulta pela Direção de Ensino.

Após o registro de qualquer ocorrência:  
- O professor pode acessar **Visualizar medidas vigentes**.
- O sistema exibe todas as medidas atuais relacionadas ao aluno.

## **Responsável**

- O responsável recebe uma notificação automática.
- O responsável acessa o sistema.
- Seleciona **Visualizar medidas vigentes**.
- O sistema apresenta as advertências e medidas registradas.
- O responsável pode selecionar **Consultar histórico**.
- O sistema lista todas as ocorrências e medidas anteriores do aluno.

## **Aluno**

- O aluno acessa o sistema.
- Seleciona **Visualizar medidas vigentes**.
- O sistema exibe as advertências e medidas atuais aplicadas ao aluno.
- O aluno pode consultar detalhes, conforme disponibilizado pela instituição.

## **Diretoria de Ensino**

- Acessar o sistema.
- Receber ocorrências dos professores.
- Aplica penalidades como advertência (oral ou escrita), suspensão.
- Encaminhar infrações graves para Direção-Geral.
- Fazer relatórios sobre as infrações do aluno.
- Verificar histórico.

### **Registrar advertência oral**
- O sistema solicita: aluno, descrição e data.
- Adicionar as informações da ocorrência dos professores.
- O sistema valida os dados.
- O sistema registra a advertência oral.
- O sistema disponibiliza a advertência para consulta pela coordenação.

### **Registrar advertência escrita**
- O sistema solicita: aluno, descrição e data.
- Adicionar as informações da ocorrência dos professores.
- O sistema valida os dados.
- O sistema registra a advertência escrita.
- O sistema aciona o caso de uso **Notificar responsáveis** e **Notificar aluno**.
- O responsável e o aluno são notificados automaticamente.

## **Coordenação**

A coordenação acessa o sistema e tem acesso às funcionalidades:

### **Visualizar medidas vigentes**
- O sistema exibe todas as medidas aplicadas aos alunos.

### **Notificar responsáveis**
- A coordenação recebe as penalidades da Diretoria de Ensino
- A coordenação pode enviar uma notificação.
- O sistema solicita: aluno e tipo de notificação.
- O sistema envia a notificação ao responsável.

### **Consultar histórico**
- A coordenação seleciona um aluno.
- O sistema exibe o histórico completo de advertências


# 7. Restrições

## 7.1 Restrições de Design
- Interface deve ser responsiva.
- Fluxo disciplinar deve seguir o Art. 138 e documentos institucionais.
- Uso de ambiente web.

## 7.2 Restrições de Segurança
- Controle de acesso por nível de permissão.
- Histórico imutável.
- Registro de Ações do Sistema.

## 7.3 Restrições de Metodologia (Processos e Ferramentas)
- Aderência às práticas definidas na disciplina de APS.
- Uso das ferramentas e regras documentais determinadas pelo professor.
