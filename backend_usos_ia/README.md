# Registro de Uso de IA

## Descrição

O projeto Registro de Uso de IA é uma API desenvolvida para cadastrar e consultar informações sobre a utilização de sistemas de Inteligência Artificial em empresas, escolas e outros ambientes.

## Diagrama de Classes

![Diagrama de Classes](docs/diagrama_classes_uso_ia.png)

## MER/DER

![MER/DER](docs/der_uso_ia.png)

## Tecnologias Utilizadas

- Node.js
- Express
- MariaDB
- MySQL2
- Insomnia
- Draw.io

## Passo a Passo para Testar

1. Abra o projeto no terminal;
2. Instale:

   ```bash
   npm install
   ```

3. Execute o arquivo `db/script.sql` no MariaDB para criar o banco de dados e as tabelas;
4. Confira a conexão com o banco no arquivo `src/db.js`;
5. Inicie o servidor:

   ```bash
   npm run dev
   ```

6. Abra o Insomnia;
7. Realize os testes das rotas da API.

## Prints dos Testes

### Cadastro de Usuário

![Cadastro](docs/testes/cadastrar_usuario_uso_ia.png)

### Login

![Login](docs/testes/login_usuario_uso_ia.png)

### Listagem de Usuários

![Listar](docs/testes/listar_uso_ia.png)

### Procurar Usuário por id

![Usuário por ID](docs/testes/procurar_usuario_por_id.png)

### Alterar Usuário

![Alterar Usuário](docs/testes/alterar_usuario_uso_ia.png)

### Cadastro de Uso de IA

![Cadastro Uso IA](docs/testes/cadastrar_uso_ia.png)

### Listagem de Uso de IA

![Listar Uso IA](docs/testes/listar_de_uso_ia.png)

### Resumo por Nível de Risco

![Resumo Risco](docs/testes/resumo_uso_ia.png)

### Deletar Uso de IA
![Deletar USO IA](docs/testes/deletar_uso_ia.png)