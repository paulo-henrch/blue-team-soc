# Laboratório de firewall stateful × stateless

Comparei o comportamento de regras stateful e stateless usando uma máquina Debian local, uma VM na GCP com nftables e o Wireshark para analisar o tráfego. Usei um servidor HTTP na porta TCP `8080` para repetir o mesmo teste nos quatro testes.

## 1. Conexão de referência com o firewall da GCP

A regra de entrada da VPC permitia conexões TCP na porta `8080` apenas a partir do endereço IP público da minha conexão (`IP_PUBLICO_RESIDENCIAL`). Nesse primeiro teste, as cadeias do nftables estavam vazias e com política `accept`.

Fiz uma requisição HTTP do Debian para o endereço IP público da VM (`IP_PUBLICO_GCP`). No terminal do servidor, vi o `GET /` e o endereço IP público de origem (`IP_PUBLICO_RESIDENCIAL`). No terminal do Debian, recebi `200 OK`. No Wireshark, observei o handshake TCP completo (`SYN`, `SYN, ACK` e `ACK`). A porta `8080` apareceu como destino no `SYN` e como origem no `SYN, ACK`, que voltou para a porta `37284` do cliente.

O retorno funcionou sem uma regra explícita de saída para essa resposta. O firewall da GCP é stateful e permite o tráfego de retorno associado à conexão autorizada na entrada.

![Terminal do servidor com o GET e o status 200](prints/01-servidor.png)

![Terminal do Debian com o retorno HTTP 200 OK](prints/02-cliente.webp)

![Handshake TCP no Wireshark](prints/03-handshake-tcp.png)

## 2. Descarte do retorno com uma regra stateless

Na cadeia `output` do nftables, adicionei a regra `tcp sport 8080 counter drop` para descartar pacotes TCP de saída com porta de origem `8080`. **Esse foi o filtro stateless em ação.** A regra descartou o pacote com base na porta de origem, sem consultar o estado da conexão.

Ao repetir o teste, vi no Wireshark um `SYN` e quatro retransmissões, sem receber o `SYN, ACK`. O contador acumulado da regra mostrou 10 pacotes e 600 bytes descartados.

![SYN e retransmissões no Wireshark](prints/04-retransmissoes-syn.png)

## 3. Liberação do retorno com uma regra stateful

Na mesma cadeia, inseri a regra `tcp sport 8080 ct state established counter accept` para permitir os pacotes de saída da porta `8080` que o nftables reconheceu como parte de uma conexão. Observei que a ordem das regras na cadeia `output` fez diferença, pois o `accept` foi avaliado primeiro por estar acima do `drop`.

**A liberação que testei foi stateful.** Se eu usasse apenas `tcp sport 8080 accept`, teria uma regra de saída stateless, pois ela aceitaria pacotes pela porta de origem sem consultar o estado da conexão.

Ao repetir a requisição, vi o `SYN, ACK` voltar da porta `8080` do servidor para a porta `33004` do cliente. O handshake foi concluído e recebi `200 OK`. O contador de `accept` registrou 5 pacotes, enquanto o de `drop` permaneceu em 10.

![Handshake TCP e retorno HTTP 200 OK no Wireshark](prints/05-retorno-http.png)

## 4. Recusa explícita com reject

No último teste, removi a regra de `drop` da cadeia `output` e apliquei `reject with tcp reset` na cadeia `input` para os pacotes TCP destinados à porta `8080`.

Com o `drop`, o Debian enviou um `SYN` e, como ficou sem resposta, retransmitiu esse segmento. Com o `reject`, observei no Wireshark que a VM respondeu ao primeiro `SYN` com um `RST, ACK`, da porta `8080` para a porta `58602` do cliente. A tentativa terminou sem completar o handshake e sem retransmissões na captura.

![Resposta RST, ACK ao primeiro SYN no teste com reject](prints/06-reject-rst-ack.webp)

### Diferença entre drop e reject

Os dois bloqueiam o pacote que corresponde à regra. O `drop` descarta em silêncio. O `reject` envia uma resposta de recusa. Neste teste, escolhi um reset TCP e observei o `RST, ACK` no Wireshark. O estado da conexão é um critério que posso usar na regra. `drop` e `reject` são ações aplicadas depois que o pacote corresponde aos critérios.

Na prática, percebi que o `drop` dá menos informação a quem tenta se conectar. O silêncio pode ter várias causas, como filtragem ou perda de pacotes, enquanto o `reject` sinaliza que a tentativa foi recusada. Nos dois casos, a conexão foi bloqueada. A diferença está na informação que o cliente recebe.

## Camadas em que o filtro atuou

Tanto o filtro de pacotes stateless quanto o stateful podem analisar endereços IP de origem e destino na camada 3 (rede) e portas de origem e destino na camada 4 (transporte). No lab, usei o endereço IP de origem como critério na VPC e a porta TCP no nftables. Na regra stateful, usei também o estado da conexão.

## Conclusão

Na prática, comparei uma regra stateless, que decidiu pela porta TCP, com uma regra stateful, que também consultou o estado da conexão. Observei no Wireshark o descarte silencioso com `drop` e a recusa explícita com `reject`. Também identifiquei os critérios de filtragem das camadas 3 (endereços IP) e 4 (portas TCP).

## Relação com SOC N1

Na triagem de um alerta de rede, o analista de SOC N1 pode correlacionar os endereços IP e as portas de origem e destino com os horários e os registros do firewall. A análise do handshake TCP e das flags ajuda a distinguir uma conexão estabelecida, uma tentativa sem resposta e uma recusa explícita.
