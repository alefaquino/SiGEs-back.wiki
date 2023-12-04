Welcome to the SiGEs-back wiki!


CREATE TABLE alunos (
  id SERIAL PRIMARY KEY,
  nome_aluno VARCHAR(255) NOT NULL,
  nome_responsavel VARCHAR(255) NOT NULL,
  data_nascimento DATE NOT NULL,
  serie VARCHAR(50) NOT NULL,
  data_pagamento DATE NOT NULL
);
