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


# 4. Dicionário de Dados 
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio. 

| Classe | Atributo | Tipo | Descrição | Regras/Restrições |
| :---: | :---: | :---: | :---: | :---: | 
| Pessoa | nome | String(100) | Nome completo da pessoa. | Obrigatório 
| | email | string(100) | Email para login e notificações. | Obrigatório, Único |
| Aluno | matricula | String(100) | Matrícula única do aluno. | Chave primária | 


