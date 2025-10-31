##criacao banco de dados

CREATE DATABASE IF NOT EXISTS jessica_db -- cria o banco de dados caso ele não exista
	DEFAULT CHARACTER SET utf8mb4 		 -- definir o charset moderno (aceita emojis e acentos)
	COLLATE utf8mb4_general_ci;          -- define collation (cria regras de ordenação)