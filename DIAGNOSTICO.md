# Diagnóstico

<!-- Preencha cada seção abaixo. Não renomeie nem remova os títulos: a correção é automática
     e procura exatamente estes títulos. Comentários como este são ignorados. -->

## Agente e modelo
<!-- Qual agente de código e qual modelo você usou. -->

Claude Code (extensão para VS Code), com o modelo Claude Sonnet 5.6.

## Trecho do log entregue ao agente
<!-- Cole o trecho do log do GitHub Actions que você passou para o agente. -->

Job `test`, passo `Run pytest`, do primeiro run na `main` (commit `cf0fba0`):

```text
platform linux -- Python 3.12.16, pytest-9.2.0, pluggy-1.7.0

=================================== FAILURES ===================================
________________ test_pedido_feito_a_noite_conta_no_dia_da_loja ________________

    def test_pedido_feito_a_noite_conta_no_dia_da_loja():
        # Pedido feito às 22h30 do dia 1º de março no horário da loja.
        pedidos = [{"criado_em": instante(2026, 3, 2, 1, 30), "valor_centavos": 4990}]
>       assert vendas_por_dia(pedidos) == {"2026-03-01": 4990}
E       AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}

tests/test_relatorio.py:22: AssertionError
=========================== short test summary info ============================
FAILED tests/test_relatorio.py::test_pedido_feito_a_noite_conta_no_dia_da_loja - AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}
========================= 1 failed, 6 passed in 0.02s ==========================
Error: Process completed with exit code 1.
```

## Causa apontada pelo agente
<!-- Com suas palavras: qual foi a causa que o agente apontou para a falha. -->

A função `data_do_pedido`, em `loja/relatorio.py`, convertia o instante do pedido em data com
`datetime.fromtimestamp(criado_em)`, sem informar o fuso. Assim, o Python usa o fuso da máquina
onde o código roda. O pedido do teste foi feito às 01h30 UTC do dia 2 de março, que são 22h30 do
dia 1º em Campina Grande. Na minha máquina a data saía certa, mas o runner do GitHub está em UTC
e colocava a venda no dia 2. O erro era do código, não do teste nem do pipeline.

## A causa estava certa?
<!-- Sim ou não, e como você verificou. -->

Sim. Antes de alterar o código, o agente reproduziu a falha na minha máquina: com `TZ=UTC pytest`
o mesmo teste falhou, e com `TZ=America/Fortaleza pytest` os 7 testes passaram. Depois da
correção, os testes passaram nos fusos America/Fortaleza, UTC, Asia/Tokyo e Pacific/Honolulu, e o
run do commit `c3cd19d` ficou verde nos três jobs.

## Correção aplicada
<!-- O que foi alterado. Se o agente sugeriu alguma correção que você recusou, conte aqui. -->

- Em `loja/relatorio.py`, a data passou a ser calculada no fuso da loja:
  `datetime.fromtimestamp(criado_em, tz=ZoneInfo("America/Fortaleza"))`. É a zona da base IANA
  que cobre a Paraíba.
- Em `requirements.txt`, foi adicionado `tzdata`, para o `zoneinfo` funcionar também em sistemas
  sem base de fusos própria, como o Windows.

Nada em `tests/` foi alterado. Não precisei recusar nenhuma sugestão. O agente citou duas
alternativas e não as recomendou: definir `TZ` no `ci.yml`, que só esconderia o erro no runner e
é proibido pelo enunciado, e usar um deslocamento fixo de UTC-3, que não acompanharia uma mudança
de regra, como a volta do horário de verão.
