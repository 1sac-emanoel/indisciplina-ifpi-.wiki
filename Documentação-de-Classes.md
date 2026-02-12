# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.

![diagrama final](https://github.com/user-attachments/assets/c585a333-3232-4290-9ae2-8b40e5e2a1af)

# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

| Classe | Descrição | Atributos Principais |
| :---: | :---: | :---: |
| Pessoa | Superclasse abstrata que representa qualquer pessoa que interage com o sistema. | Nome,email,telefone,cpf |
| Aluno | Subclasse de Pessoa. Representa o estudante que cometeu a infração. | matricula, turma |
| Responsável | Subclasse de Pessoa. Representa o responsável pelo estudante que cometeu a infração. | nome, telefone | 
| Servidor | Superclasse abstrata que representa alguns servidores. | nome,email,telefone,matricula,cargo |
| Diretoria de Ensino | Subclasse que representa a Diretoria de Ensino, responsável por decisões administrativas e validação de medidas. | matricula, cargo |
| Coordenação | Subclasse de Servidor, responsável por supervisionar atividades pedagógicas. | matricula,cargo |
| Professor | Subclasse de Servidor que atua no processo de registrar medidas relacionadas aos alunos. | matricula, cargo |
| Infração | Classe abstrata que representa a infração cometida pelo aluno. | id,data,descrição |
| Relatório | Classe abstrata que representa o relatório produzido pela Diretoria de Ensino com as informações sobre as infrações do aluno. | id, tipo, descrição, data |
| Sistema | Classe abstrata que representa as ações do sistema. | --- |

# 4. Dicionário de Dados 
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio. 

| Classe | Atributo | Tipo | Descrição | Regras/Restrições |
| :---: | :---: | :---: | :---: | :---: | 
| Pessoa | nome | String(100) | Nome completo da pessoa. | Obrigatório |
| --- | ID | Integer | Identificador único de pessoa. | Obrigatório, único |
| --- | senha | String(8) | Senha de pessoa para fazer login no sistema. | Obrigatório |
| --- | endereço | String(60) | Endereço da pessoa. | Obrigatório |
| --- | telefone | String(11) | Telefone da pessoa. | Obrigatório |
| Responsável | nome | String(100) | Nome completo do responsável. | Obrigatório |
| --- | ID | Integer | Identificador único do responsável. | Obrigatório, único |
| --- | senha | String(8) | Senha do responsável para fazer login no sistema. | Obrigatório |
| --- | endereço | String(60) | Endereço do responsável. | Obrigatório |
| --- | telefone | String(11) | Telefone do responsável. | Obrigatório |
| Aluno | matricula | String(100) | Matrícula única do aluno. | Chave primária | 
| --- | curso | String(100) | Curso realizado pelo aluno. | Obrigatório |
| --- | turma | String(100) | Turma da qual o aluno faz parte. | Obrigatório |
| --- | responsavel | classe | Responsável pelo aluno. | Obrigatório |
| --- | infracoes | list | Todas as infrações cometidas pelo aluno. | Opcional |
| Servidor | matricula | Integer | Matricula do servidor. | Obrigatório |
| --- | senha | String(8) | Senha do servidor para acessar o sistema. | Obrigatório |
| --- | nome | String(100) | Nome do servidor. | Obrigatório |
| --- | endereco | String(60) | Endereço do servidor. | Obrigatório |
| --- | telefone | String(11) | Telefone do servidor. | Obrigatório |
| --- | cargo | String(50) | Cargo ocupado pelo servidor. | Obrigatório |
| Professor| matricula | Integer | Matricula do professor. | Obrigatório |
| --- | senha | String(8) | Senha do professor para acessar o sistema. | Obrigatório |
| --- | nome | String(100) | Nome do professor. | Obrigatório |
| --- | endereco | String(60) | Endereço do professor. | Obrigatório |
| --- | telefone | String(11) | Telefone do professor. | Obrigatório |
| Coordenacao | matricula | Integer | Matricula do(a) coordenador(a). | Obrigatório |
| --- | senha | String(8) | Senha do(a) coordenador(a) para acessar o sistema. | Obrigatório |
| --- | nome | String(100) | Nome do(a) coordenador(a). | Obrigatório |
| --- | endereco | String(60) | Endereço do(a) coordenador(a). | Obrigatório |
| --- | telefone | String(11) | Telefone do(a) coordenador(a). | Obrigatório |
| Diretoria Ensino| matricula | Integer | Matricula do(a) diretor(a). | Obrigatório |
| --- | senha | String(8) | Senha do(a) diretor(a) para acessar o sistema. | Obrigatório |
| --- | nome | String(100) | Nome do(a) diretor(a). | Obrigatório |
| --- | endereco | String(60) | Endereço do(a) diretor(a). | Obrigatório |
| --- | telefone | String(11) | Telefone do(a) diretor(a). | Obrigatório |
| Notificacao | id_Aluno | Integer | Identificador único do aluno. | Obrigatório |
| --- | tipo | String(20) | Tipo de infração cometida pelo aluno. | Obrigatório |
| --- | descricao | String(1000) | Descrição da infração cometida pelo aluno. | Obrigatório |
| --- | data | Integer | Data da infração cometida pelo aluno. | Obrigatório |
| Relatório | id_Aluno | Integer | Identificador único do aluno. | Obrigatório |
| --- | tipo | String(20) | Tipo de infração cometida pelo aluno. | Obrigatório |
| --- | descricao | String(1000) | Descrição da infração cometida pelo aluno. | Obrigatório |
| --- | data | Integer | Data da infração cometida pelo aluno. | Obrigatório |
| Infracao | id_Aluno | Integer | Identificador único do aluno. | Obrigatório |
| --- | tipo | String(20) | Tipo de infração cometida pelo aluno. | Obrigatório |
| --- | descricao | String(1000) | Descrição da infração cometida pelo aluno. | Obrigatório |
| --- | data | Integer | Data da infração cometida pelo aluno. | Obrigatório |
| --- | status | String | Mostra como está a situação da infração: pendente, devolvido, aprovado. | Obrigatório |
