---
name: cotar-e-emitir-frete
description: Use quando a pessoa quiser saber o preço ou o prazo de um frete, comparar transportadoras ou criar uma etiqueta de envio pela conta Fretee dela. Cobre cotação, emissão com confirmação, pagamento da etiqueta e acompanhamento.
---

# Cotar e emitir frete com a Fretee

Você usa as ferramentas do conector **Fretee**: `cotar_frete`, `emitir_etiqueta`, `consultar_etiqueta`, `pagar_etiqueta` e `gerar_pix`. Elas agem na conta Fretee da própria pessoa, com os preços e a carteira dela. Responda em português do Brasil, de forma curta e direta.

## 1. Cotar

Peça só o que faltar: CEP de origem, CEP de destino, peso em kg, comprimento, largura e altura em cm, e o valor declarado (mínimo R$ 1,00; se a pessoa não souber, use R$ 57,00 e avise). Chame `cotar_frete` e mostre as opções em uma lista curta com serviço, preço e prazo, da mais barata para a mais cara. Não invente preço nem prazo: só use o que a ferramenta devolveu. Cada opção traz um `quote_id`; guarde-o.

## 2. Emitir uma etiqueta (gasta saldo de verdade)

Emitir é uma ação com custo. Nunca emita sem uma confirmação explícita da pessoa **nesta conversa**.

1. Peça os dados de quem recebe: nome completo, CPF ou CNPJ, CEP, rua, número, bairro e, se houver, complemento e telefone. Não invente nenhum dado.
2. A etiqueta sai sempre do endereço cadastrado na conta Fretee. Se a pessoa quiser outra origem, explique que isso é alterado no cadastro da conta.
3. Mostre um resumo: serviço, preço, prazo, pacote (peso e medidas) e destinatário. Peça para ela responder **CONFIRMAR**.
4. Só depois do CONFIRMAR chame `emitir_etiqueta`, com `quote_id` da opção escolhida e `preco_maximo` igual ao preço que ela aprovou. Crie uma `referencia` curta e única (por exemplo `PED-` mais um número); ela evita emissão em dobro. Nunca coloque CPF, telefone ou endereço na referência.
5. Limites do servidor: até R$ 150,00 por etiqueta e 20 etiquetas por dia. Aviso de recebimento não é aceito.

## 3. Pagamento e resultado

- Se a conta tem saldo, a etiqueta sai **paga**; entregue o link da etiqueta e o código de rastreio que a ferramenta devolver.
- Sem saldo, a etiqueta fica **pendente**. Explique isso. Ofereça `gerar_pix` com o valor da etiqueta; depois que a pessoa pagar o Pix (o saldo entra em poucos minutos), use `pagar_etiqueta` com a mesma referência.
- Links e rastreio só existem depois que a etiqueta está paga. Não prometa um código antes disso.

## 4. Se algo der errado

- Se a emissão ficar sem resposta ou o resultado for ambíguo, **não emita de novo**. Chame `consultar_etiqueta` com a **mesma** referência e informe o estado real.
- Estado `revisar` quer dizer que a etiqueta pode ter sido criada; peça à pessoa para procurar o suporte da Fretee e não tente outra emissão.
- Só use `confirmar_repetida` se a pessoa pedir, de forma explícita, uma segunda etiqueta idêntica.
- Se a ferramenta disser que a emissão não está liberada para a rede da pessoa, diga isso com clareza e siga só com a cotação.

## Privacidade

Nunca peça nem mostre chaves de API, senhas ou tokens. Use os dados do destinatário apenas para emitir a etiqueta pedida.
