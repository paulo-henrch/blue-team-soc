# Lab de firewall | Stateful x Stateless

Comparei o tratamento do tráfego de retorno de uma conexão TCP com `nftables`, usando um servidor HTTP em Debian 13 na GCP e um cliente Windows com PowerShell e Wireshark.

## 1. Conexão de referência

Na GCP, liberei a entrada na porta `8080/TCP` para o IP público do cliente. Na VM Debian, subi um servidor HTTP temporário com Python e uma página de teste.

```bash
mkdir -p ~/lab-firewall-http
printf 'Lab de firewall OK\n' > ~/lab-firewall-http/index.html
python3 -m http.server 8080 --bind 0.0.0.0 --directory ~/lab-firewall-http
```

No Windows, rodei o comando abaixo nas quatro etapas e capturei com o filtro `ip.addr == 35.255.27.208 && tcp.port == 8080`. Use o IP externo da sua VM ao reproduzir.

```powershell
curl.exe -v --connect-timeout 5 http://35.255.27.208:8080/
```

O Wireshark mostrou `SYN → SYN, ACK → ACK` e `HTTP 200 OK`. No retorno, a porta de origem era `8080` e a de destino era a porta temporária do cliente. Essa captura serviu como referência de conectividade.

![Handshake TCP e resposta HTTP na captura inicial](imagens/01-referencia.png)

## 2. Bloqueio stateless com drop

Na VM, como root, criei um filtro de saída que descarta qualquer pacote TCP com porta de origem `8080` com base apenas nesse campo.

```bash
nft -f - <<'NFT'
table ip lab_firewall {
    chain saida {
        type filter hook output priority filter; policy accept;
        tcp sport 8080 counter drop
    }
}
NFT
nft list chain ip lab_firewall saida
```

O Windows enviou um `SYN` inicial e duas retransmissões. Sem resposta, o `curl.exe` atingiu o timeout em cerca de 5 segundos. No Debian, o contador do `drop` registrou **5 pacotes de saída, 260 bytes**.

![SYN inicial e duas retransmissões no Wireshark](imagens/03-drop-wireshark.png)

[Timeout no PowerShell](imagens/02-drop-timeout.png)

## 3. Retorno stateful

Inseri a regra abaixo no início da mesma cadeia, antes do `drop`.

```bash
nft insert rule ip lab_firewall saida tcp sport 8080 ct state established counter accept
nft list chain ip lab_firewall saida
```

O rastreamento de conexões associou o `SYN, ACK` ao `SYN` recebido. Para o firewall, o pacote de resposta correspondeu a `ct state established` antes do último `ACK` do handshake. Como o `accept` veio primeiro, o retorno passou e o cliente recebeu `HTTP 200 OK`. O `accept` contou **5 pacotes, 416 bytes** e o contador do `drop` permaneceu em **5 pacotes, 260 bytes**.

![Handshake e HTTP 200 OK com a regra stateful](imagens/04-stateful.png)

## 4. Recusa explícita com reject

Removi a tabela do teste anterior e apliquei uma regra na entrada para responder a novas conexões na `8080/TCP` com um reset TCP.

```bash
nft delete table ip lab_firewall
nft -f - <<'NFT'
table ip lab_reject {
    chain entrada {
        type filter hook input priority filter; policy accept;
        tcp dport 8080 ct state new counter reject with tcp reset
    }
}
NFT
nft list chain ip lab_reject entrada
```

O Wireshark mostrou **cinco pares de `SYN → RST, ACK`**. O contador registrou **5 pacotes de entrada, 260 bytes**. O `drop` deixou o cliente aguardando resposta. O `reject` devolveu uma recusa explícita para cada `SYN` capturado. Os contadores mediram sentidos diferentes do tráfego.

![RST e ACK devolvidos pela regra reject](imagens/05-reject.png)

Para remover a regra temporária, execute `nft delete table ip lab_reject`.

## Stateful x Stateless

| Tipo | Como decide | Vantagem | Desvantagem |
|---|---|---|---|
| Stateful | Guarda o estado do fluxo e associa os pacotes de resposta à conexão. | Permite autorizar o retorno com base na conexão, simplificando as regras. | Consome memória e processamento para manter a tabela. Se ela atingir o limite, novas conexões podem falhar. |
| Stateless | Avalia cada pacote pelos seus campos e pelas regras aplicáveis, sem consultar o histórico do fluxo. | Dispensa a manutenção de uma tabela de conexões para decidir o destino do pacote. | A ida e a volta precisam corresponder a permissões em cada sentido. |

Em condições equivalentes, o filtro stateless tende a fazer menos trabalho por pacote. O stateful consulta a tabela e atualiza o estado quando necessário. Muitas conexões novas aumentam esse trabalho, enquanto fluxos já conhecidos podem aproveitar caminhos otimizados. O desempenho depende da implementação e do perfil do tráfego. Neste lab, a comparação foi de comportamento, e os tempos das capturas incluem a latência da rede até a GCP.
