# 06 — Validação Operacional

## Objetivo

Registrar os comandos e critérios para verificar o túnel IPsec, o roteamento, as políticas e o gerenciamento centralizado.

## Status do túnel IPsec

No FortiGate:

```shell
get vpn ipsec tunnel summary
diagnose vpn tunnel list
```

## Tabela de roteamento

```shell
get router info routing-table all
```

Verificar a presença das rotas específicas para as redes remotas.

## Testes de conectividade

Exemplos de teste:

```shell
execute ping 192.168.40.10
execute ping 10.255.255.2
```

Os testes devem ser executados com origem e caminho adequados à topologia. Um ping isolado não comprova todos os fluxos previstos.

## Gerenciamento centralizado

```shell
get system central-management
```

No FortiManager, confirmar se os FortiGate estão registrados, autorizados e sincronizados.

## Políticas de firewall

```shell
show firewall policy
```

Conferir interfaces de entrada e saída, endereços, serviços, agendamento e logging.

## Critérios de aceite

- Túnel IPsec estabelecido.
- Phase 2 compatível entre HUB e SPOKE.
- Rotas necessárias instaladas.
- Tráfego esperado permitido pelas políticas.
- Dispositivos registrados e sincronizados no FortiManager.

## Resultado

Os resultados dos testes não foram fornecidos nesta etapa. Portanto, este documento descreve os procedimentos de validação, não declara o ambiente operacionalmente aprovado.