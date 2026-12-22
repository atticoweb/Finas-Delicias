# Pendências — Finas Delícias

## 1. Keeta — ajustes MANUAIS (o site não altera a Keeta)
Não há integração com a Keeta neste projeto. Remover/atualizar manualmente no painel:

### Pizzas salgadas descontinuadas (remover)
Atum 2 · Caipira 2 · Champignon · Frango c/ Mussarela · Marguerita · Mussarela · Palmito · Portuguesa Especial · Pepperoni · Três Queijos · Cinco Queijos · Salame

### Pizzas doces descontinuadas (remover)
Chocolate c/ Brigadeiro · Chocolate c/ Morango · Chocolate c/ Banana · Especial Banana · Banana

### Pizzas doces permitidas (conferir/atualizar preço)
Oreo 55 · Oreo com morango 55 · Oreo com banana 55 · Oreo Especial 58 · M&M 55 · Brigadeiro 55

### Porções antigas descontinuadas (remover)
Fritas · Fritas com 2 Queijos · Fritas c/ Cheddar e Bacon · Fritas Max 3 Sabores · Calabresa Simples · Calabresa c/ Mussarela · Calabresa c/ Catupiry · Frango Meio c/ Qualquer Sabor · Frango Simples · Frango c/ Mandioca · Frango c/ Mussarela

### Demais preços alterados (Beirutes, pizzas grandes, Frango, Filé, Porções): revisar valores na Keeta.

## 2. 99Food
Não ativada, sem produtos cadastrados, sem integração.

## 3. Dúvidas para a cliente
1. Preço das marmitas de segunda a quinta: áudio diz R$ 18,00, folheto diz R$ 15,00. Estão SEM preço no site (campo `p: null` em `marmitas`).
2. "Molo cliente" (R$ 50,00): assumido como "Moda do Cliente" (erro de transcrição?). Confirmar o nome.
3. Pizzas salgadas que não estão na lista nova foram removidas (lista acima). Confirmar.
4. Brotos: o cardápio em PDF só tem o tamanho Grande, então o site agora também mostra só o Grande. Os preços de broto antigos continuam guardados no código; para voltar a mostrar a coluna "Broto" basta trocar `MOSTRAR_BROTO = false` por `true` no começo do bloco de dados. Confirmar se o broto ainda existe.
5. Hambúrgueres: incluídos no site (Hambúrguer R$ 15, X Hambúrguer R$ 20, X Salada R$ 28, X Bacon R$ 30, X Costela R$ 30, X Delícia R$ 38), igual ao cardápio em PDF.
6. Os números das pizzas salgadas agora seguem o cardápio em PDF (#01 a #26, em sequência). Os "Outros sabores" ficam sem número.
7. Sem ingredientes cadastrados: Brócolis, Presunto Especial e as pizzas doces. Enviar os ingredientes para incluir.
8. Saborosa: o texto de ingredientes foi copiado do cardápio antigo ("milho de pimenta ... cebola" aparece repetido). Conferir se está correto.
9. Calzone agora tem 3 tamanhos: Pequeno R$ 19, Médio R$ 28, Grande R$ 42 (mesmo preço para todos os sabores).
