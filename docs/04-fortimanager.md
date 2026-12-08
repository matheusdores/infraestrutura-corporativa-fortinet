# 04 — Gerenciamento Centralizado com FortiManager

## Informações do FortiManager

| Parâmetro | Informação |
|---|---|
| Plataforma | FortiManager-VM64-KVM |
| Versão | 7.2.2 build 1334 (GA) |
| Endereço de gerenciamento utilizado | 192.168.40.10 |
| Modo HA | Standalone |
| Status de licença mostrado | Valid |

## HUB — Matriz SP

A configuração fornecida contém:

```shell
config system central-management
    set type fortimanager
    set fmg "192.168.40.10"
end
```

Não foi identificado `fmg-source-ip` no trecho de configuração do HUB enviado.

## SPOKE — Filial RJ

A configuração analisada contém:

```shell
config system central-management
    set type fortimanager
    set fmg "192.168.40.10"
    set fmg-source-ip 10.255.255.2
end
```

## Objetivo

Centralizar a administração dos FortiGate por meio do FortiManager.

## Observação operacional

O apontamento para o servidor foi identificado nas configurações. Isso, isoladamente, não comprova que os dispositivos estejam autorizados, registrados e sincronizados. Esses estados precisam ser conferidos na interface do FortiManager.