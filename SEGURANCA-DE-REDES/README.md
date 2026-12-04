# Segurança de Redes — Laboratórios práticos

Esta pasta reúne meus laboratórios de segurança de redes. O objetivo é observar como firewalls, segmentação e controles de acesso afetam a comunicação entre hosts e serviços. Nos testes, uso capturas de pacotes, logs e contadores de regras para verificar o que passou, o que foi bloqueado e em qual ponto da rede.

## Temas abordados

| Tema | Ferramentas e conceitos |
| --- | --- |
| Filtragem de tráfego | nftables, firewall stateful e stateless, ordem das regras, `drop` e `reject` |
| Firewall de borda | pfSense, interfaces WAN e LAN, regras por origem, destino e porta |
| Segmentação de rede | DMZ, VLANs 802.1Q e controle de tráfego entre zonas |
| Tradução de endereços | NAT e encaminhamento de portas |
| Detecção e análise de tráfego | Suricata, IDS, Wireshark e tcpdump |
| Centralização de logs | Syslog e Wazuh |
| WireGuard, OpenVPN, strongSwan, Wireshark e comandos de rede Linux |  Túnel e encapsulamento, criptografia e autenticação, VPN de acesso remoto e site-to-site, split tunnel e full tunnel, roteamento e DNS pela VPN |

## O que exploro nos laboratórios

- **Regras de firewall** — acompanhamento do estado das conexões, ordem de avaliação das regras e comportamento do cliente diante de um descarte silencioso ou de uma recusa explícita.
- **Firewall de borda e DMZ** — uso do pfSense para controlar o acesso entre WAN, LAN e DMZ e estudar como publicar um serviço preservando o isolamento da rede interna.
- **Segmentação e NAT** — controle da comunicação entre VLANs e comparação dos endereços e portas antes e depois da tradução.
- **Monitoramento de rede** — análise de capturas com Wireshark e tcpdump, alertas do Suricata e análise de logs de firewall no Wazuh.

## Relação com SOC N1

Na triagem de alertas, cruzar capturas e logs ajuda a identificar quem iniciou a conexão, qual serviço foi acessado e qual regra foi aplicada. Por exemplo, um timeout mostra que o cliente ficou sem resposta. Correlacionar o horário e os dados do fluxo com os registros do firewall ajuda a verificar se houve descarte e onde ele ocorreu.
