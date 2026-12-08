# 05 — Políticas de Firewall

## Matriz SP — HUB

Foram identificadas as seguintes políticas nos trechos fornecidos:

| ID | Nome | Interface de entrada | Interface de saída | Ação |
|---|---|---|---|---|
| 1 | VPN-RJ-TO-FORTIMANAGER | VPN-RJ | port1 | ACCEPT |
| 2 | FORTIMANAGER-TO-VPN-RJ | port1 | VPN-RJ | ACCEPT |
| 10 | VPN-RJ-TO-FMG | VPN-RJ | port1 | ACCEPT |

As políticas 1 e 10 apresentam parâmetros semelhantes nos trechos analisados. A finalidade e a necessidade de ambas precisam ser revisadas antes de qualquer alteração.

## Filial RJ — SPOKE

Política identificada:

| ID | Nome | Interface de entrada | Interface de saída | Ação |
|---|---|---|---|---|
| 1 | HUB-TO-VPN-RJ | VPN-RJ | port1 | ACCEPT |

Parâmetros identificados:

- Origem: HUB-LAN
- Objeto HUB-LAN: 192.168.40.0/24
- Destino: all
- Serviço: ALL
- Agendamento: always
- Log de tráfego: all

## Observação

Em uma política FortiGate, `srcintf` indica a interface de entrada e `dstintf` indica a interface de saída. Portanto, a direção efetiva do fluxo deve ser interpretada por esses campos, em conjunto com os objetos de origem e destino, e não somente pelo nome da regra.

A finalidade do fluxo da política do SPOKE deve ser confirmada no laboratório.