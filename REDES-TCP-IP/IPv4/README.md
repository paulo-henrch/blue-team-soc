# LAB — IPv4 no Wireshark

## Objetivo

Analisar a estrutura do datagrama IPv4, observar como o TTL permite identificar saltos com o traceroute e verificar, com ping e Wireshark, o efeito da MTU e da flag DF sobre a fragmentação. Prática da Seção 12 do curso Redes TCP/IP, de Gabriel Torres.

## Ambiente

- Debian em VM com IPv4 `192.168.0.114` e interface `enp0s3`.
- Windows com IPv4 `192.168.0.90`.
- Gateway local `192.168.0.1`.
- Destino externo do traceroute `1.1.1.1`.
- Ferramentas usadas no Debian incluem Wireshark, ping, traceroute e ip. O Windows gerou o primeiro Echo Request.

## 1. Estrutura do datagrama IPv4

No terminal do Windows:

```powershell
ping -4 -n 1 192.168.0.114
```

Filtro na captura do Debian:

```wireshark
icmp && ip.addr == 192.168.0.114
```

**IPv4 é um protocolo da camada de rede (camada 3).** O nome *Internet Protocol* remete à comunicação entre redes. O protocolo define a estrutura do datagrama e os campos que os roteadores leem para tomar decisões de encaminhamento. O **endereço IP** é um identificador lógico que normalmente se atribui a uma interface. Origem e destino são dois dos campos do cabeçalho.

O IPv4 pode encapsular um segmento TCP, um datagrama UDP ou uma mensagem ICMP, como neste teste. O campo `Protocol` identifica o conteúdo por número: TCP (6), UDP (17) ou ICMP (1), por exemplo. O IPv4 funciona sem estabelecer conexão e oferece entrega por melhor esforço, sem confirmação própria. O Echo Reply é uma resposta do ICMP, transportada em outro datagrama IPv4.

| Campo | Valor no quadro 39 | Interpretação |
| --- | --- | --- |
| Version | 4 | Identifica o IPv4 |
| Header Length | 20 bytes (IHL 5) | Cinco palavras de 4 bytes, cabeçalho sem opções |
| Total Length | 60 bytes | Cabeçalho IPv4 mais a mensagem ICMP |
| Source → Destination | `192.168.0.90` → `192.168.0.114` | Windows enviou ao Debian |
| Protocol | ICMP (1) | A mensagem interna é Echo Request, tipo 8, código 0 |
| TTL | 128 | Valor observado na solicitação do Windows |
| DF / MF / Fragment Offset | 0 / 0 / 0 | Fragmentação permitida, datagrama observado inteiro |

Os 60 bytes do IPv4 correspondem a **20 de cabeçalho IPv4 + 8 de cabeçalho ICMP + 32 de dados ICMP**. Os 74 bytes capturados incluem também os 14 bytes do cabeçalho Ethernet. O Echo Reply do Debian aparece no quadro 40 com TTL 64. Cada host criou seu próprio datagrama, portanto a diferença entre os dois TTLs não informa a quantidade de saltos.

![Quadro 39 com o cabeçalho IPv4 expandido](imagens/01-cabecalho-ipv4.webp)

### Campo Differentiated Services

O campo DS contém **DSCP**, que pode orientar o tratamento do tráfego conforme a política de QoS, e **ECN**, que permite sinalizar congestionamento quando há suporte. Na captura, o Echo Request usou **CS0 (DSCP 0)** e **Not-ECT**. No teste seguinte, o IPv4 externo do ICMP Time Exceeded apareceu com **CS6 (DSCP 48)**. Essa marcação sozinha não comprova qual prioridade o tráfego recebeu.

## 2. TTL e identificação dos saltos

```bash
sudo traceroute -4 -I -n -m 4 -q 1 1.1.1.1
```

| Parâmetro | Função |
| --- | --- |
| `-4` | Usa IPv4 |
| `-I` | Envia ICMP Echo Requests |
| `-n` | Exibe os endereços sem resolver nomes |
| `-m 4` | Limita o teste ao quarto salto |
| `-q 1` | Envia uma tentativa por salto |

O destino de cada tentativa foi `1.1.1.1`, endereço de um resolvedor público da Cloudflare. Neste teste, o tráfego foi ICMP. O TTL ocupa **1 byte** no cabeçalho IPv4. A cada encaminhamento, o roteador o reduz e descarta o datagrama se o contador chegar a zero. Isso impede que datagramas circulem indefinidamente em um loop de roteamento.

O traceroute define o TTL inicial de cada tentativa. Ele começou em **1**, acima do qual enviou novas tentativas com **2, 3 e 4**. Um ping comum pode usar o TTL padrão do sistema, como o 128 observado no Windows. O `-m 4` limitou até onde o traceroute tentou medir a rota.

```wireshark
icmp.type == 8 || icmp.type == 11
```

No quadro **15443**, o Debian enviou um Echo Request para `1.1.1.1` com **TTL 1**. No quadro **15447**, o gateway `192.168.0.1` devolveu **ICMP Time Exceeded, tipo 11, código 0**. O IPv4 externo é o da resposta do gateway e tem TTL 64. O ICMP também cita o datagrama original, com os mesmos endereços e o mesmo `Identification` (`0x5e90`) da tentativa.

![Echo Request do Debian com TTL 1](imagens/02-traceroute-ttl-1.webp)

![ICMP Time Exceeded com o IPv4 original citado](imagens/03-icmp-time-exceeded.webp)

![Quatro saltos observados no terminal do Debian](imagens/04-traceroute-terminal.png)

O terminal listou `192.168.0.1`, `10.33.0.1`, `189.6.1.5` e `200.252.186.1`. O quarto roteador respondeu à tentativa de TTL 4, e o comando encerrou a medição nesse salto. O aviso `No response found!` do Wireshark refere-se à ausência de um Echo Reply associado à tentativa. O erro Time Exceeded aparece em um quadro próprio.

## 3. MTU da interface e flag DF

```bash
ip link show dev enp0s3
ping -4 -c 1 -M do -s 1472 192.168.0.1
ping -4 -c 1 -M do -s 1473 192.168.0.1
```

```wireshark
icmp && ip.addr == 192.168.0.114 && ip.addr == 192.168.0.1
```

A interface `enp0s3` mostrou **MTU de 1500 bytes**. O limite inclui o cabeçalho e o payload IPv4. O cabeçalho Ethernet fica fora dessa conta. Neste ping, `-s` define o tamanho dos dados ICMP e `-M do` ativa `DF` (*Don't Fragment*).

| Dados ICMP | Tamanho IPv4 | Resultado |
| --- | --- | --- |
| 1472 bytes | 1500 bytes | Echo Request no quadro 24 com `DF=1`. Gateway respondeu no quadro 27 |
| 1473 bytes | 1501 bytes | Debian recusou o envio com `sendmsg: Mensagem muito longa` |

![MTU 1500 e resultado dos dois pings no terminal](imagens/05-mtu-terminal.png)

![Echo Request de 1500 bytes com DF ativado](imagens/06-mtu-df.webp)

No primeiro teste, os **1480 bytes** mostrados na resposta no terminal incluem o cabeçalho ICMP e seus dados. No Wireshark, o IPv4 totaliza **1500 bytes**, e o quadro Ethernet capturado totaliza **1514 bytes**. No segundo teste, o erro de `sendmsg` e a ausência da tentativa na captura indicam falha local de envio.

### MTU do caminho

A MTU do caminho é o menor limite de MTU ao longo da rota. Em IPv4, se um roteador recebe um datagrama com **DF=1** que excede a MTU da sua interface de saída, ele descarta o datagrama e normalmente informa a origem com **ICMP Destination Unreachable, tipo 3, código 4** (*Fragmentation Needed*). A descoberta da MTU do caminho (PMTUD) usa esse retorno para ajustar o tamanho dos datagramas e evitar a fragmentação. Neste lab, o excesso ocorreu na interface da origem. O erro ICMP de um roteador é o comportamento teórico para o caso em trânsito.

## 4. Fragmentação e remontagem IPv4

```bash
ping -4 -c 1 -M dont -s 1473 192.168.0.1
```

```wireshark
ip.src == 192.168.0.114 && ip.dst == 192.168.0.1 &&
(ip.flags.mf == 1 || ip.frag_offset > 0)
```

Com **DF=0**, a origem ou um roteador pode fragmentar um datagrama IPv4 para que as partes caibam na MTU de saída. Neste teste, o próprio Debian fragmentou o datagrama antes do envio. Em IPv6, a fragmentação cabe apenas à origem. Quanto às flags IPv4, o bit reservado permaneceu em zero, DF indica se a fragmentação é proibida e MF indica se ainda há fragmentos depois daquele.

| Campo | Quadro 37 | Quadro 38 |
| --- | --- | --- |
| Identification | `0xb1ab` | `0xb1ab` |
| Total Length | 1500 bytes | 21 bytes |
| DF | 0 | 0 |
| MF | 1 | 0 |
| Fragment Offset | 0 | 1480 bytes, codificados como 185 unidades de 8 bytes |
| Faixa do payload IPv4 original | Bytes 0–1479 | Byte 1480 |

![Primeiro fragmento com 1480 bytes de payload e MF ativado](imagens/07-primeiro-fragmento.webp)

![Último fragmento com 1 byte de payload e remontagem no Wireshark](imagens/08-ultimo-fragmento.webp)

Cada fragmento tem seu próprio cabeçalho IPv4 de 20 bytes. O primeiro levou **1480 bytes** dos **1481 bytes** da mensagem ICMP. O segundo levou o último byte. O Wireshark exibiu o Echo Request remontado no quadro 38 e vinculou a resposta ao quadro 42, que pode ser visto com `frame.number == 42`.

O segundo cabeçalho é um exemplo do overhead da fragmentação. O destino precisa receber as partes para remontar o datagrama. Se faltar um fragmento, a remontagem não termina.

## Relação com o SOC N1

- Identificar origem, destino, protocolo encapsulado e tamanho do datagrama antes de correlacionar a captura com logs.
- Ler o IPv4 citado em um erro ICMP para associar a mensagem ao tráfego que a provocou.
- Correlacionar captura e terminal para distinguir um erro local de envio de um descarte sinalizado por um equipamento no caminho.
- Usar origem, destino, protocolo e Identification para correlacionar fragmentos. Um offset maior que zero com MF em zero identifica o último fragmento.
- Interpretar TTL, marcações de QoS e fragmentação no contexto da atividade observada.

## Conclusão

O laboratório mostrou a estrutura do IPv4 em um Echo Request, a relação entre TTL e saltos e o efeito da flag DF em uma interface com MTU de 1500 bytes. O datagrama de 1501 bytes foi recusado localmente com DF ativo e enviado em dois fragmentos quando a fragmentação foi permitida.
