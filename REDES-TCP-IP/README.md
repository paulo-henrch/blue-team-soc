# Redes TCP/IP — Laboratórios práticos

Esta pasta reúne meus laboratórios sobre a pilha TCP/IP. O objetivo é observar como os protocolos se comportam em rede, interpretar capturas de pacotes e relacionar o tráfego observado ao funcionamento dos serviços.

Os laboratórios também permitem olhar por baixo dos panos e aprofundar o estudo da estrutura de cada protocolo. Ao examinar os cabeçalhos, os campos e a sequência das mensagens nas capturas, consigo entender como cada protocolo participa da comunicação e como eles trabalham em conjunto nas redes de computadores.

## Temas estudados

| Tema | Protocolos e conceitos |
| --- | --- |
| Comunicação na rede local | ARP |
| Endereçamento e diagnóstico | IPv4, IPv6, ICMP e ICMPv6 |
| Configuração automática de rede | DHCPv4 e DHCPv6 |
| Tradução de endereços | NAT, SNAT, PAT, DNAT |
| Transporte | TCP, UDP e PORTAS |
| Protocolos de aplicação | DNS, HTTP, HTTPS, FTP e FTPS |
| Segurança da comunicação | TLS, SSH e IPsec |

## O que exploro nos laboratórios

- **Rede local e endereçamento** — resolução de endereços com ARP, atribuição de endereços com DHCP e diagnóstico de conectividade com ICMP.
- **Conexões e portas** — estabelecimento e encerramento de conexões TCP, troca de datagramas UDP e identificação de portas de serviço e portas efêmeras.
- **Serviços de aplicação** — consultas DNS, requisições e respostas HTTP e conexões de controle e dados no FTP.
- **Comunicação protegida** — negociação TLS, acesso remoto seguro com SSH e estudo de como o IPsec protege o tráfego IP.

Nos laboratórios de captura, uso Wireshark e tcpdump para aplicar filtros, acompanhar a troca de pacotes e analisar campos como endereços, portas e flags TCP.

## Relação com SOC N1

A análise de tráfego ajuda a contextualizar alertas durante a triagem. As capturas permitem identificar quais hosts se comunicaram, quais serviços e portas foram usados e se uma conexão chegou a ser estabelecida. Essas informações ajudam a comparar a atividade observada com o comportamento esperado do ambiente.
