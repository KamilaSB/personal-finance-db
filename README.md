# personal-finance-db

Sistema de Gestão de Finanças Pessoais - Banco de Dados Relacional
Este projeto consiste na modelagem e implementação de um banco de dados relacional para um ecossistema de finanças pessoais, desenvolvido para a disciplina de Banco de Dados.

Sobre o Projeto
O objetivo foi criar uma estrutura robusta capaz de gerenciar usuários, contas bancárias, categorias de gastos, transações, orçamentos e metas financeiras, garantindo a integridade dos dados e a escalabilidade do sistema.

Tecnologias e Conceitos Aplicados
SQL (MySQL): Escrita de scripts DDL (Criação) e DML (Manipulação).

Modelagem Relacional: Elaboração de Diagrama Entidade-Relacionamento (DER) e Modelo Físico.

Integridade de Dados: Implementação de Constraints (PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL) e restrições de exclusão em cascata (ON DELETE CASCADE).

Segurança: Estruturação de campos para armazenamento de hashes de senha e controle de acesso via comandos DCL (GRANT, CREATE USER).

Consultas Avançadas: Uso de JOINs, GROUP BY, UNION ALL e VIEWS para relatórios financeiros.

Estrutura do Banco
O banco conta com tabelas normalizadas para:

Usuários e Contas;

Transações (Entradas/Saídas) e Categorias;

Planejamento de Orçamentos e Metas de Economia.
