# Fretee para o Claude

Este plugin liga o Claude à sua conta Fretee. Depois de conectar, você pergunta o preço e o prazo de um envio, compara as transportadoras e, se quiser, cria a etiqueta sem sair da conversa. As cotações usam os preços da sua própria conta e a etiqueta é cobrada da sua carteira Fretee.

## Como conectar

No Claude Code, instale com:

```
/plugin marketplace add tilogposte-design/fretee-claude-plugin
/plugin install fretee --marketplace tilogposte-design/fretee-claude-plugin
```

No Claude (site e celular), adicione o conector pela URL `https://app.frete.online/mcp`.

1. Instale o plugin e toque em **Conectar** quando o Claude pedir.
2. Entre com o seu login da Fretee e toque em **Autorizar**. Não é preciso copiar nenhuma chave.
3. Peça, por exemplo: "quanto custa mandar 500 g de São Paulo para o Rio, caixa 20 x 15 x 5 cm?".

## O que ele faz

- **Cotar frete:** compara serviços e prazos com os preços da sua conta.
- **Emitir etiqueta:** só depois de você confirmar no chat, com limite de R$ 150,00 por etiqueta e 20 por dia.
- **Consultar, pagar e acompanhar:** vê o estado da etiqueta, paga uma pendente com o saldo e gera um Pix para colocar saldo.

## Requisitos

- Uma conta Fretee do tipo Online.
- A emissão de etiquetas precisa estar liberada para a sua rede. Sem isso, o plugin só cota.

## Segurança

O plugin não guarda senhas nem chaves. Você pode desconectar a qualquer momento em Integrações, na lista de chaves da sua conta Fretee, desativando a chave marcada como conector.

## Privacidade

Política de privacidade da Fretee: https://frete.site/privacidade.html

## Suporte

Fale com o suporte da Fretee pelo site https://frete.site.
