# 02 — Plano de Endereçamento

## Matriz SP — HUB

| Interface / elemento | Endereço |
|---|---|
| port1 | 192.168.40.20/24 |
| port3 | 200.200.200.1/30 |
| Rede local utilizada nos seletores VPN | 192.168.40.0/24 |
| FortiManager | 192.168.40.10 |

## Filial RJ — SPOKE

| Interface / elemento | Endereço |
|---|---|
| port1 | 200.200.200.2/30 |
| port3 | 10.255.255.2/32 |
| Rede remota utilizada nos seletores VPN | 192.168.40.0/24 |

A interface port3 do SPOKE está configurada com endereço /32. Não foi classificada como LAN no material, pois a configuração analisada não comprova essa função.

## Filial PR — SPOKE

| Elemento | Endereço representado |
|---|---|
| WAN | 200.200.200.3/30 |

**Pendente:** validar o endereço WAN da Filial PR. O endereço 200.200.200.3 é o broadcast da sub-rede 200.200.200.0/30, conforme a máscara representada, e não pode ser atribuído a um host.

## Rotas estáticas identificadas

### HUB

| Destino | Interface |
|---|---|
| 10.255.255.2/32 | VPN-RJ |

### SPOKE RJ

| Destino | Interface |
|---|---|
| 192.168.40.0/24 | VPN-RJ |

Os dados da Filial PR não foram confirmados em configuração de equipamento.