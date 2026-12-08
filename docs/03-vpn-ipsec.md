# 03 — VPN IPsec Site-to-Site

## Visão geral

A comunicação entre a Matriz SP e a Filial RJ utiliza um túnel IPsec denominado VPN-RJ.

## Parâmetros identificados

| Parâmetro | HUB | SPOKE RJ |
|---|---|---|
| Nome da interface VPN | VPN-RJ | VPN-RJ |
| Interface de transporte | port3 | port1 |
| Gateway remoto | 200.200.200.2 | 200.200.200.1 |
| Versão IKE | IKEv2 | IKEv2 |
| Proposal Phase 1 | DES-SHA1 | DES-SHA1 |
| DH Group | 14 | 14 |
| DPD | on-idle | on-idle |

A chave pré-compartilhada existe na configuração, mas seu valor foi omitido intencionalmente.

## Seletores Phase 2

### HUB

- Origem: 192.168.40.0/24
- Destino: 10.255.255.2/32
- Proposal identificada: DES-SHA1
- DH Group: 14

### SPOKE RJ

- Origem: 10.255.255.2/32
- Destino: 192.168.40.0/24
- Proposal identificada: DES-SHA1
- DH Group: 14

Os seletores são inversos entre as extremidades.

## Rotas relacionadas

- HUB: rota para 10.255.255.2/32 pela VPN-RJ.
- SPOKE RJ: rota para 192.168.40.0/24 pela VPN-RJ.

## Observação de segurança

A configuração observada utiliza DES-SHA1, uma combinação criptográfica legada. Recomenda-se avaliar a migração para algoritmos atuais e seguros, verificando previamente a compatibilidade e planejando a alteração nos dois lados. Nenhuma alteração foi aplicada como parte desta documentação.