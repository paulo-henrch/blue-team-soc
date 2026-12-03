# LAB — IPv6 no Wireshark

## Objetivo

Analisar a estrutura do datagrama IPv6, comparar seus campos com os do IPv4 e acompanhar a cadeia de cabeçalhos em um pacote com extensão. Prática do curso Redes TCP/IP, de Gabriel Torres.

## Ambiente

- VM Debian com captura na interface de loopback (`lo`).
- Endereços de loopback `::1` (IPv6) e `127.0.0.1` (IPv4).
- Ferramentas usadas no Debian incluem Wireshark, ping e Python 3.

## 1. Estrutura do datagrama IPv6

Com a captura iniciada em `lo`, executei:

```bash
ping -6 -c 3 ::1
```

```wireshark
ipv6 && icmpv6
```

A captura mostrou três Echo Requests e três Echo Replies. Os endereços de origem e destino eram `::1`, pois a comunicação ocorreu dentro da VM. No primeiro Echo Request, o campo `Next Header` indicou ICMPv6 (58), imediatamente após o cabeçalho base IPv6.

![Primeiro Echo Request com o cabeçalho IPv6 expandido e os bytes em hexadecimal](imagens/01-ping-ipv6.webp)

![Diagrama do quadro com Ethernet, IPv6 e ICMPv6](imagens/02-diagrama-ipv6.webp)

O painel hexadecimal permite localizar os bytes de cada campo. O diagrama mostra sua posição no cabeçalho. Nele, o campo `Checksum` aparece dentro do **ICMPv6**. O cabeçalho base IPv6 dispensa uma soma de verificação própria.

## 2. Comparação entre os cabeçalhos IPv4 e IPv6

Na mesma interface, executei:

```bash
ping -4 -c 3 127.0.0.1
```

```wireshark
icmp && ip.addr == 127.0.0.1
```

![Echo Request IPv4 com o campo Total Length destacado no diagrama](imagens/03-ping-ipv4.webp)

| O que comparar | Echo Request IPv4 | Echo Request IPv6 |
| --- | --- | --- |
| Tamanho do cabeçalho IP | 20 bytes neste pacote. O campo IHL indica o tamanho do cabeçalho IPv4 | Cabeçalho base fixo de 40 bytes |
| Identificação do próximo cabeçalho | `Protocol: ICMP (1)` | `Next Header: ICMPv6 (58)` |
| Controle de saltos | `Time to Live (TTL): 64` | `Hop Limit: 64` |
| Campo de comprimento | `Total Length: 84` inclui o cabeçalho IPv4 e seu payload | `Payload Length: 64` conta os bytes após o cabeçalho base, incluindo eventuais extensões |

As duas mensagens de ping ocupam 64 bytes, incluindo o cabeçalho ICMP ou ICMPv6. No IPv4, esses bytes já estão dentro de `Total Length`. No IPv6, a eles se somam os 40 bytes do cabeçalho base para obter o tamanho do datagrama. A coluna `Length` mostra 98 e 118 bytes, respectivamente, pois inclui também os 14 bytes do Ethernet II apresentados na captura da interface `lo`.

O TTL e o Hop Limit limitam o encaminhamento. Cada roteador reduz o valor ao encaminhar o datagrama, e o pacote é descartado se o contador se esgotar. O valor 64 foi observado no loopback, sem roteadores no caminho. Nos dois pings, o IP encapsulou a mensagem de controle diretamente.

## 3. Cabeçalho de extensão Destination Options

Para observar o `Next Header` apontando primeiro para uma extensão, enviei um datagrama UDP local com **Destination Options**. A opção `PadN` ocupa o espaço de preenchimento do cabeçalho.

```wireshark
ipv6 && udp.dstport == 55555
```

```bash
sudo python3 - <<'PY'
import socket

options = bytes.fromhex("00 00 01 04 00 00 00 00")

with socket.socket(socket.AF_INET6, socket.SOCK_DGRAM) as receiver:
    receiver.bind(("::1", 55555))
    receiver.settimeout(2)

    with socket.socket(socket.AF_INET6, socket.SOCK_DGRAM) as sender:
        sender.sendmsg(
            [b"LAB IPv6"],
            [(socket.IPPROTO_IPV6, socket.IPV6_DSTOPTS, options)],
            0,
            receiver.getsockname(),
        )

    print("Recebido:", receiver.recv(1024))
PY
```

![Quadro 7 com Next Header apontando para Destination Options e depois para UDP](imagens/04-destination-options.webp)

No quadro 7, o primeiro `Next Header` vale **60** e aponta para **Destination Options**. Dentro da extensão, o segundo vale **17** e aponta para **UDP**. A coluna `Protocol` resume o pacote como UDP. Ao expandir os detalhes, aparece a cadeia completa **IPv6 → Destination Options → UDP**.

O cabeçalho de extensão ocupa 8 bytes. O campo `Length: 0` indica zero blocos adicionais de 8 bytes além do primeiro bloco. O `Payload Length: 24` do IPv6 inclui os 8 bytes da extensão e os 16 bytes do datagrama UDP. Desses 16 bytes, 8 são do cabeçalho UDP e 8 são da mensagem `LAB IPv6`.

## 4. Endereçamento, processamento e fragmentação

- **Endereçamento.** O IPv6 usa endereços de 128 bits, ante 32 bits no IPv4, o que amplia o espaço de endereços.
- **Processamento.** No IPv4, o IHL informa onde termina o cabeçalho, cujo tamanho varia de 20 a 60 bytes. No IPv6, a fronteira do cabeçalho base é fixa em 40 bytes. A ausência de checksum nesse cabeçalho dispensa o recálculo quando o roteador reduz o Hop Limit. O formato fixo simplifica a leitura dos campos básicos, mas o desempenho observado depende do equipamento, do tráfego e do tratamento das extensões.
- **Extensões.** Informações opcionais podem ser carregadas em cabeçalhos próprios. As informações de fragmentação do IPv6 ficam no cabeçalho de extensão **Fragment** quando a origem precisa fragmentar.
- **Fragmentação e MTU.** No IPv4, a origem ou um roteador pode fragmentar quando a fragmentação é permitida. No IPv6, somente a origem pode fragmentar. Se um roteador IPv6 não consegue encaminhar um pacote porque ele excede a MTU do enlace de saída, descarta-o e sinaliza o problema com **ICMPv6 Packet Too Big, tipo 2**, informando a MTU.
- **Limites de tamanho.** **1.280 bytes** é a MTU mínima de enlace exigida pelo IPv6. Pacotes IPv6 podem ser menores, como o do ping deste lab. O campo `Payload Length` comporta até **65.535 bytes** de payload, incluindo extensões. A opção **Jumbo Payload** permite jumbogramas em condições específicas, com suporte do caminho. MTU, fragmentação e jumbogramas foram abordados na teoria.

## Relação com o SOC N1

- Seguir a cadeia de cabeçalhos até identificar o protocolo e as portas usados, inclusive quando a coluna `Protocol` resume a captura como UDP.
- Conferir qual camada cada campo de comprimento mede antes de comparar tamanhos de quadros e datagramas.
- Em uma investigação de conectividade, correlacionar mensagens ICMPv6 Packet Too Big com o tráfego citado para avaliar se há um problema de MTU no caminho.

## Conclusão

Os pings em loopback permitiram comparar `Protocol` com `Next Header`, `TTL` com `Hop Limit` e `Total Length` com `Payload Length`. A captura UDP mostrou como uma extensão entra na contagem do payload IPv6 e como seguir a cadeia até o protocolo de transporte.

## Referências

- [RFC 791 — IPv4](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 8200 — IPv6](https://www.rfc-editor.org/rfc/rfc8200)
- [RFC 4443 — ICMPv6](https://www.rfc-editor.org/rfc/rfc4443)
- [RFC 2675 — IPv6 Jumbograms](https://www.rfc-editor.org/rfc/rfc2675)
