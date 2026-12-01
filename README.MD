Sistema de Almoxarifado — Lucas Benvenuti
Projeto simples desenvolvido para avaliação prática do SENAI. Construído em Python 3, utilizando apenas bibliotecas nativas (sem necessidade de Node.js, frameworks externos ou servidores de banco de dados separados).

Como Executar
Tenha o Python 3 instalado em seu computador.

Abra a pasta do projeto no VS Code.

No terminal integrado, execute o comando:

python app.py (ou py app.py no Windows, caso necessário).

Abra o navegador (Edge, Chrome ou Firefox) e acesse: [http://127.0.0.1:8000](http://127.0.0.1:8000)

O banco de dados (almoxarifado.db) será criado automaticamente na primeira execução.

Acessos Iniciais
Administrador: admin / admin123

Operador: operador / operador123

(Recomenda-se alterar as senhas após o primeiro acesso. O cadastro público realizado pela interface cria exclusivamente contas com perfil de operador).

Funcionalidades
Login e controle de acesso com identificação de perfis (Administrador e Operador).

Rotas da aplicação protegidas por sessão e nível de acesso.

Cadastro, consulta e atualização de produtos (exclusão restrita ao perfil de Administrador).

Paginação (10 itens por página), com filtros funcionais por nome e data.

Registro de entradas e saídas com atualização automática do saldo em estoque.

Validação e bloqueio rígido de saídas com quantidade superior ao saldo atual, exibindo mensagens claras com a quantidade disponível versus a solicitada.

Histórico detalhado contendo data/hora, usuário responsável, tipo de movimentação e quantidade.

Armazenamento local leve utilizando SQLite.

Testes Automatizados
Para executar os testes, utilize o comando no terminal:python -m unittest -v test_estoque.py

O plano de testes e os resultados detalhados encontram-se documentados nos arquivos docs/plano_testes.docx e resultados.docx.

As evidências individuais de execução ficam armazenadas na pasta docs/testes/.

Estrutura do Projeto
app.py: Servidor HTTP, banco de dados, regras de autenticação, lógica de negócio e interface.

test_estoque.py: Testes automatizados focados nas regras de validação de estoque e saída.

docs/: Documentação com o plano de testes e evidências.

resultados.docx: Relatório consolidado da execução dos testes.

Observação de Segurança
As credenciais iniciais fornecidas são exclusivamente para o primeiro acesso e demonstração do sistema. O servidor está configurado para escutar localmente (127.0.0.1), sendo adequado para a avaliação prática e ambiente de desenvolvimento local, não devendo ser exposto diretamente na internet sem as devidas etapas de segurança.