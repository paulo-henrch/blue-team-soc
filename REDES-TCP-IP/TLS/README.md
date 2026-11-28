# LAB — Análise de TLS 1.3 no Wireshark

## Objetivo

Identificar o início do handshake TLS, confirmar a versão negociada e comparar o que aparece na captura com o que o cliente consegue verificar no terminal.

## Ambiente

- Sistema operacional — Debian (VM)
- Interface de rede — `enp0s3`
- IP da VM — `192.168.0.114`
- Servidor — `phlabs.dev` (`199.36.158.100:443`)
- Ferramentas — Wireshark, OpenSSL e curl

## Minhas anotações

**TLS (Transport Layer Security)** — Segurança da Camada de Transporte. É o sucessor do SSL. A RFC 7568 proibiu o uso do SSLv3 em 2015. O TLS 1.3 foi especificado originalmente na [RFC 8446](https://www.rfc-editor.org/info/rfc8446/), substituída pela [RFC 9846](https://www.rfc-editor.org/info/rfc9846/).

- **Autenticação** — Confirmar a identidade da outra parte.
- **Integridade** — Confirmar que os dados não foram adulterados.
- **Confidencialidade** — Impedir que os dados sejam lidos caso sejam capturados por quem não tem as chaves.

No caso do HTTPS sobre TCP, o TLS opera entre a aplicação e o transporte. Sua função de cifrar dados é associada à camada 6 (apresentação) do modelo OSI. No modelo TCP/IP, as funções de apresentação e sessão são agrupadas na camada de aplicação. A aplicação usa o TLS como um canal de transporte seguro.

O TLS não é restrito a uma aplicação. Seu uso é iniciado pela aplicação ou pela biblioteca que ela utiliza. Ele protege os dados da aplicação, e os cabeçalhos IP e TCP continuam visíveis.

### Handshake

O handshake negocia os parâmetros da conexão, autentica as partes conforme o modo utilizado e estabelece as chaves.

- **Parâmetros** — Ao iniciar o TLS, o cliente envia um `ClientHello` com as versões de TLS e as *cipher suites* que oferece. O TLS suporta vários algoritmos. O servidor seleciona uma versão e uma *cipher suite* entre as oferecidas, conforme o que suporta e sua configuração.
- **Autenticação** — No HTTPS comum, o cliente autentica o servidor, e o certificado do cliente é opcional. O servidor envia um certificado digital que vincula seu nome a uma chave pública. Uma autoridade certificadora (CA) assina o certificado. O cliente verifica a cadeia de confiança, a validade e a correspondência com o nome esperado, normalmente sem consultar a CA diretamente. O servidor usa criptografia assimétrica para provar que possui a chave privada correspondente.
- **Troca de chaves** — Cliente e servidor estabelecem o material a partir do qual derivam as chaves usadas para proteger a comunicação.

### Registro (Record)

Os registros protegidos usam criptografia simétrica autenticada para garantir integridade e confidencialidade.

## Comandos executados

Verifiquei a conexão TLS e validei o certificado para o nome `phlabs.dev`:

```bash
openssl s_client \
  -connect phlabs.dev:443 \
  -servername phlabs.dev \
  -verify_hostname phlabs.dev \
  -verify_return_error \
  -tls1_3 \
  -brief < /dev/null
```

Enviei uma requisição HTTPS usando HTTP/1.1 e mostrei o código de resposta:

```bash
curl --http1.1 -sS -o /dev/null -w 'HTTP %{http_code}\n' \
  https://phlabs.dev/
```

![OpenSSL com TLS 1.3 e verificação bem-sucedida, seguido de curl com HTTP 200](imagens/03-terminal.png)

## Captura no Wireshark

Usei o SNI para localizar o `ClientHello`:

```wireshark
tls.handshake.extensions_server_name == "phlabs.dev"
```

Para acompanhar a sessão completa, usei `tcp.stream == N`, substituindo `N` pelo índice do fluxo TCP encontrado.

Na primeira captura, a VM `192.168.0.114:53412` abriu uma conexão com `199.36.158.100:443`. Os pacotes **565 a 567** mostram o handshake TCP (`SYN → SYN/ACK → ACK`). No pacote **568**, o cliente iniciou o handshake TLS com o `ClientHello` e enviou `phlabs.dev` no SNI. O servidor respondeu com o `ServerHello` no pacote **572**.

![Handshake TCP e ClientHello com SNI phlabs.dev](imagens/01-client-hello.png)

No `ServerHello`, a extensão `supported_versions` mostrou **TLS 1.3 (0x0304)**. A extensão `key_share` mostrou o grupo `X25519MLKEM768`.

![Versão TLS 1.3 selecionada no ServerHello](imagens/02-server-hello.png)

Na captura do teste HTTPS, a porta de origem foi `53924`. O pacote **56** mostrou o `ClientHello` com o SNI `phlabs.dev`, seguido do `ServerHello` no pacote **58** e de registros cifrados.

![Captura da sessão HTTPS com registros TLS cifrados](imagens/04-captura-https.png)

## Minha análise

### Por que o ClientHello mostrou TLS 1.2?

O `TLS 1.2 (0x0303)` exibido dentro do `ClientHello` é o valor do campo de versão legado, mantido por compatibilidade. O aviso *Deprecated* do Wireshark se refere ao campo. O cabeçalho do registro também pode mostrar `TLS 1.0 (0x0301)` por compatibilidade. Confirmei a versão selecionada em `ServerHello → supported_versions → Supported Version`.

### O que o SNI mostrou?

O SNI (*Server Name Indication*) indicou o hostname solicitado pelo cliente. Na captura, a conexão TCP foi aberta para o IP `199.36.158.100`, e o `ClientHello` informou `phlabs.dev`. O servidor pode usar esse nome para selecionar o certificado quando atende vários domínios no mesmo endereço.

### O que consegui verificar no terminal?

O OpenSSL exibiu `TLSv1.3`, a *cipher suite* `TLS_AES_128_GCM_SHA256`, o grupo `X25519MLKEM768`, `Verification: OK` e `Verified peername: phlabs.dev`. O `curl` mostrou `HTTP 200` para a requisição a `https://phlabs.dev/`.

Na captura sem as chaves da sessão, consegui observar o SNI e os registros cifrados. O certificado do servidor, o caminho `/` e o status `200` estavam protegidos. Em TLS 1.3, o rótulo `Application Data` também pode aparecer em registros que carregam mensagens cifradas do handshake.

## Relação com SOC N1

Em uma triagem de conexão TLS para um domínio incomum, posso registrar horário, IPs, portas, SNI quando visível e versão selecionada. Posso usar esses dados para correlacionar a sessão com a telemetria do endpoint e identificar o processo que iniciou a conexão. Para verificar a URL completa, posso consultar logs de endpoint ou de proxy, quando essas fontes registrarem o dado.

A validação do certificado confirma a identidade esperada segundo as verificações do cliente. A classificação da atividade também depende do contexto da conexão e do processo que a iniciou.

## Conclusão

Identifiquei onde termina o handshake TCP e onde começa o handshake TLS. Confirmei a seleção do TLS 1.3 no Wireshark, validei o certificado no OpenSSL e observei o status HTTP pelo curl. A comparação mostrou quais dados ficam disponíveis em uma captura passiva e quais pude verificar como cliente da conexão.
