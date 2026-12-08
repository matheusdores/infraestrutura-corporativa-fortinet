# 01 — Arquitetura da Solução

## Visão geral

A infraestrutura utiliza o modelo HUB-and-SPOKE, com a Matriz SP como unidade central e unidades remotas conectadas por VPN IPsec Site-to-Site.

O diagrama representa a Matriz SP, a Filial RJ e a Filial PR. A configuração analisada neste estágio cobre o HUB e o SPOKE RJ. A Filial PR permanece representada na topologia, mas sua implementação não foi validada.

## Matriz SP — HUB

- Equipamento: FortiGate-VM64-KVM
- Versão: FortiOS 7.2.4 build 1396
- Rede local identificada: 192.168.40.0/24
- FortiManager: 192.168.40.10
- WAN identificada: port3 — 200.200.200.1/30

## Filial RJ — SPOKE

- Equipamento: FortiGate-VM64-KVM
- Versão: FortiOS 7.2.4 build 1396
- WAN: port1 — 200.200.200.2/30
- Endereço configurado em port3: 10.255.255.2/32
- Túnel IPsec: VPN-RJ

## Filial PR — SPOKE

A Filial PR está representada no diagrama como unidade remota adicional. Sua configuração de interfaces, endereçamento, VPN e políticas ainda precisa ser verificada.

## Gerenciamento

O FortiManager está localizado na Matriz SP. HUB e SPOKE RJ possuem configuração de apontamento para o endereço 192.168.40.10. O registro e a sincronização efetiva dos dispositivos precisam ser confirmados no console do FortiManager.

## Fluxo lógico documentado

Matriz SP (HUB) ⇄ Internet ⇄ VPN IPsec ⇄ Filial RJ (SPOKE)

A Filial PR permanece como expansão representada, aguardando validação.