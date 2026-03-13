# ProjetodeBancodeDados
Tema 5: SISTEMA DE CONTROLE DE DESPESAS PESSOAIS

não utilizar caracteres especiais e nem acentos, descrição vira descricao.
Os nomes das tabelas começam sempre com letras maiúsculas, por exemplo: Receita e Despesa.
quando for inserir dados, coloque sempre ON CONFLICT (categoria) DO NOTHING; no final do seu comando.
exemplo de inserção:
INSERT INTO lancamento (valor, categoria, "data", descrição, formadepagamento)
VALUES (100, 'Receita', '2023-10-27', 'Venda', 'Pix')
ON CONFLICT (categoria) DO NOTHING;
