# Pendências e Pontos de Atenção

Esta seção reúne os itens que precisam de revisão ou validação no ambiente.

1. **Endereçamento WAN da Filial PR:** o endereço 200.200.200.3/30 está representado na topologia. Com a máscara /30, esse é o endereço de broadcast da sub-rede 200.200.200.0/30 e não pode ser atribuído a uma interface. Corrigir o endereçamento após confirmar a rede WAN pretendida.
2. **Filial PR:** validar configuração do FortiGate, interfaces, endereçamento, VPN, rotas e políticas. A versão 7.2.4 build 1396 foi informada, mas não foi verificada por saída de sistema ou arquivo de configuração.
3. **Políticas do HUB:** revisar a semelhança entre as políticas IDs 1 e 10 e confirmar se ambas são necessárias.
4. **Criptografia IPsec:** planejar a modernização de DES-SHA1, após confirmar compatibilidade e janela de mudança nos dois peers.
5. **FortiManager:** confirmar registro, autorização e sincronização dos dispositivos.
6. **Política do SPOKE RJ:** confirmar a finalidade do fluxo VPN-RJ para port1 e os objetos associados.
7. **HUB — central management:** confirmar se há necessidade de configurar explicitamente um endereço de origem para comunicação com o FortiManager, considerando o roteamento existente.

Nenhum dos itens acima deve ser considerado resolvido até que a alteração ou verificação seja executada e registrada.