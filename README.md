# Infraestrutura Corporativa Fortinet

**Gerenciamento centralizado com FortiManager e VPN IPsec Site-to-Site**

![Topologia da infraestrutura](diagrams/topologia.svg)

## Sobre o projeto

Este projeto documenta uma infraestrutura corporativa desenvolvida em laboratório utilizando soluções Fortinet. A arquitetura utiliza um FortiGate na matriz, uma filial remota conectada por VPN IPsec Site-to-Site e gerenciamento centralizado por meio do FortiManager.

O objetivo é demonstrar a implementação e a administração dos equipamentos, incluindo roteamento, políticas de firewall e conectividade segura entre unidades.

## Equipamentos e versões

| Equipamento | Unidade | Versão |
|---|---|---|
| FortiGate-VM64-KVM | Matriz SP (HUB) | FortiOS 7.2.4 build 1396 |
| FortiGate-VM64-KVM | Filial RJ (SPOKE) | FortiOS 7.2.4 build 1396 |
| FortiGate-VM64-KVM | Filial PR (SPOKE) | FortiOS 7.2.4 build 1396 (informado; não validado por configuração) |
| FortiManager-VM64-KVM | Matriz SP | FortiManager 7.2.2 build 1334 (GA) |

## Tecnologias utilizadas

- FortiGate e FortiOS
- FortiManager
- VPN IPsec Site-to-Site com IKEv2
- Políticas de firewall
- Rotas estáticas

## Arquitetura

O ambiente segue o modelo HUB-and-SPOKE:

- **Matriz SP (HUB):** unidade central, onde está localizado o FortiManager.
- **Filial RJ (SPOKE):** unidade remota cuja configuração foi analisada e que estabelece VPN IPsec com a matriz.
- **Filial PR (SPOKE):** unidade representada na topologia, ainda pendente de validação técnica.

## Objetivos

- Estabelecer comunicação segura entre unidades.
- Centralizar o gerenciamento dos FortiGate.
- Implementar VPN IPsec Site-to-Site.
- Controlar o tráfego por políticas de firewall.
- Documentar configurações e validações operacionais.

## Documentação

| Documento | Conteúdo |
|---|---|
| [Arquitetura](docs/01-arquitetura.md) | Visão geral da solução |
| [Plano de endereçamento](docs/02-plano-de-enderecamento.md) | Interfaces e endereços IP |
| [VPN IPsec](docs/03-vpn-ipsec.md) | Parâmetros do túnel |
| [FortiManager](docs/04-fortimanager.md) | Gerenciamento centralizado |
| [Políticas de firewall](docs/05-politicas-firewall.md) | Regras identificadas |
| [Validação operacional](docs/06-validacao-operacional.md) | Testes e verificações |

## Segurança

As configurações só devem ser publicadas após sanitização. Senhas, chaves pré-compartilhadas, números de série, identificadores únicos e demais informações sensíveis não devem ser divulgados.

## Escopo e observações

A configuração do HUB foi documentada a partir dos comandos `show` fornecidos, não de um backup integral. A configuração da Filial RJ foi analisada a partir do arquivo recebido. A Filial PR consta como unidade representada no diagrama e informada pelo usuário, mas não teve sua configuração validada neste projeto.