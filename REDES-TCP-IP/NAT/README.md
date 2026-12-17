# LAB 5 — Análise de endereço endereço IP privado, endereço IP público e NAT

## Objetivo

Compreender a diferença entre endereços IPv4 públicos e privados, o funcionamento básico do NAT e como os endereços IP aparecem em uma captura de tráfego no Wireshark.

## 1. Endereço endereço IP privado e endereço IP público de saída

### Ambiente

- Sistema operacional: Debian (VM)
- Interface de rede: `enp0s3`
- Endereço endereço IP privado: `192.168.0.114/24`
- Gateway: `192.168.0.1`
- Endereço IP público de saída observado: `█████████████`
- Ferramentas: Wireshark e curl

### Comandos executados

Consultar o endereço IPv4 da VM:

```bash
ip -4 addr show enp0s3
```

Consultar o gateway padrão:

```bash
ip route show default
```

Identificar o endereço IPv4 público de saída:

```bash
curl -4 https://api.ipify.org
```

### Captura no Wireshark

Foi utilizado o seguinte filtro:

```text
tcp.port == 443 && ip.addr == 192.168.0.114
```

Durante a captura, foi identificada uma conexão HTTPS com as seguintes informações:

- Endereço endereço IP de origem: `192.168.0.114`
- Endereço IP de destino: `104.26.12.205`
- Porta de origem: `44792`
- Porta de destino: `443`

![Captura de tráfego HTTPS antes do NAT](nat.PNG)

### Minha análise

A VM utiliza internamente o endereço IPv4 privado `192.168.0.114`, enquanto o serviço externo identificou o endereço IPv4 público `█████████████`.

Na captura realizada pelo Wireshark, observei que o endereço endereço IP de origem era `192.168.0.114`, e não o endereço IP público `█████████████`.

#### Por que o Wireshark não mostrou o endereço IP público traduzido?

Isso aconteceu porque a captura foi realizada diretamente na interface de rede `enp0s3` da VM Debian, que possui o endereço endereço IP privado `192.168.0.114`.

O Wireshark capturou o pacote **antes de ele passar pelo roteador responsável pelo NAT**, considerando o cenário em que a tradução ocorre nesse equipamento.

Quando o pacote sai da VM, ele ainda utiliza o endereço endereço IP privado como origem. Ao passar pelo roteador, ocorre a tradução NAT, substituindo o endereço endereço IP privado pelo endereço IP público utilizado na comunicação com a internet.

Por esse motivo, o Wireshark mostrou o endereço endereço IP privado: **a captura ocorreu na interface da VM, antes da tradução**.

Se a captura fosse realizada na interface externa do equipamento responsável pelo NAT, após a tradução, seria possível observar o endereço endereço IP de origem já traduzido.

A captura também mostrou o estabelecimento da conexão TCP por meio do *three-way handshake* e a negociação TLS 1.3.

**Observação:** o endereço IP público retornado pelo serviço externo não comprova, isoladamente, que o NAT ocorreu no roteador local. Em redes com CGNAT, VPN ou proxy, a tradução ou a saída para a internet pode ocorrer em outro equipamento.

## 2. SNAT e PAT na saída da VM

No segundo teste, usei o Debian em modo NAT no VirtualBox. A VM estava com o endereço 10.0.2.15 e o host Windows com 192.168.0.90 na rede residencial. Iniciei uma captura no Debian e outra no Windows e fiz uma tentativa de conexão TCP para 200.17.202.197 na porta 80 a partir da VM.

| Ponto de captura | Horário do SYN | Origem | Destino |
| --- | --- | --- | --- |
| Debian | 22:29:27,837949377 | `10.0.2.15:37600` | `200.17.202.197:80` |
| Windows | 22:29:27,836971300 | `192.168.0.90:50572` | `200.17.202.197:80` |

![SYN na interface do Debian antes da tradução de origem](prints/01-snat-debian.webp)

![SYN na interface do Windows após a tradução de origem](prints/02-snat-windows.png)

Usei o destino e a diferença de menos de 1 ms entre os registros para correlacionar as capturas no teste. Como os horários vieram de relógios diferentes, usei essa diferença apenas para a correlação.

Na saída pelo Windows, observei que o endereço IP de origem passou de `10.0.2.15` para `192.168.0.90`. Essa mudança mostrou o **SNAT**. A porta TCP de origem também mudou, de `37600` para `50572`, mostrando a tradução de porta (**PAT**). O destino permaneceu igual. Nesse ponto, os dois endereços IP de origem eram privados. A captura do Windows foi feita na rede local, antes de uma eventual tradução na saída para a internet.

## 3. DNAT com redirecionamento de porta

No último teste, subi um servidor HTTP na porta TCP `8000` do Debian e configurei o VirtualBox para encaminhar conexões de `127.0.0.1:8080` no Windows para `10.0.2.15:8000` na VM. Fiz uma requisição com o curl e capturei o tráfego na interface de loopback do Windows e na interface de rede do Debian.

| Ponto de captura | Origem do SYN | Destino do SYN |
| --- | --- | --- |
| Loopback do Windows | `127.0.0.1:50978` | `127.0.0.1:8080` |
| Interface do Debian | `10.0.2.2:50978` | `10.0.2.15:8000` |

No Windows, observei o `SYN` para a porta `8080` e o `GET /` depois do handshake. No Debian, observei o `SYN` chegar à porta `8000`, seguido pelo `SYN, ACK` e pelo `ACK`. Do ponto de vista da VM, a conexão chegou com origem em `10.0.2.2`, o gateway virtual. A porta de origem foi `50978` nos dois lados.

![Handshake TCP e requisição GET na captura de loopback do Windows](prints/03-dnat-windows.webp)

![Handshake TCP na interface do Debian após o encaminhamento](prints/05-dnat-debian.webp)

No PowerShell, recebi `HTTP 200 OK` e o texto `Lab DNAT - resposta do Debian`. Assim, confirmei que a requisição chegou ao serviço na VM e que a resposta voltou ao cliente. A mudança que observei nesse teste foi no endereço IP e na porta de **destino**, de `127.0.0.1:8080` para `10.0.2.15:8000`.

![Resposta HTTP 200 OK e conteúdo servido pelo Debian](prints/04-dnat-powershell.webp)

## Conclusão

No primeiro teste, comparei o endereço IP privado da VM com o endereço IPv4 público de saída visto por um serviço externo. Depois, capturei nos dois lados do NAT do VirtualBox. Na saída da VM, observei a troca do endereço IP e da porta de origem. No encaminhamento para o Debian, observei a mudança do endereço IP e da porta de destino e confirmei o acesso pelo retorno HTTP.

## Relação com SOC N1

Na triagem de um alerta de rede, eu verificaria em qual interface cada evento foi registrado e cruzaria o horário, o protocolo, os endereços IP e as portas com os logs do firewall ou do equipamento que faz NAT. No teste de saída, essa correlação ajuda a identificar qual VM iniciou a conexão. No redirecionamento, ajuda a identificar qual serviço recebeu a requisição.
