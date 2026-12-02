# LAB 02 — Execução de sudo como root no Wazuh

## Objetivo

Acompanhar a execução de `sudo su -` no Ubuntu, localizar o alerta da regra nativa `5402` no Threat Hunting e confirmar a abertura da sessão de `root` no log do endpoint.

## Ambiente

O Wazuh **4.14.11** roda em Docker, em arquitetura **single-node**, em uma VM Ubuntu 24.04 LTS na Google Cloud. A própria VM é monitorada pelo agente **`wazuh-server` (`001`)**. O teste foi realizado no Ubuntu do host.

![Visão geral do Wazuh](images/01-overview.webp)

## 1. Executar o comando e localizar os alertas

No terminal do Ubuntu, executei `sudo su -` com minha conta administrativa para abrir uma sessão de login como `root`. Em **Endpoints**, selecionei o agente `001` e abri **Threat Hunting → Events**.

![Lista de endpoints com o agente 001 destacado](images/02-endpoints.webp)

![Página do agente com o atalho Threat Hunting](images/03-agente.webp)

Na lista, localizei a regra **`5402`**, de nível **`3`**, com a descrição **“Successful sudo to ROOT executed.”**. No mesmo segundo de exibição, apareceram dois alertas da regra **`5501`**, com a descrição **“PAM: Login session opened.”**. Para isolar o alerta principal, é possível aplicar o filtro `rule.id: "5402"`.

![Alerta de sudo e eventos PAM próximos no Threat Hunting](images/04-eventos.webp)

## 2. Ler os detalhes da regra 5402

| Campo | Evidência |
| --- | --- |
| `agent.name` | `wazuh-server`, o endpoint que enviou o evento. |
| `location` | `/var/log/auth.log`, o arquivo de origem no Ubuntu. |
| `data.srcuser` | `paulo164_ph`, a conta que executou o sudo. |
| `data.dstuser` | `root`, a conta com a qual o comando foi executado. |
| `data.command` | `/usr/bin/su -`, o comando executado pelo sudo. |
| `data.pwd` e `data.tty` | `/home/paulo164_ph` e `pts/0`, o diretório de trabalho e o terminal que constam no registro do sudo. |
| `decoder.name` | `sudo`, o decoder que extraiu os campos da linha de log. |
| `full_log` | A linha original, com `USER=root` e `COMMAND=/usr/bin/su -`. |
| `rule.groups` | `syslog` e `sudo`, classificações do alerta. |

![Detalhes da regra 5402 e campos extraídos do log](images/05-alerta-5402.webp)

## 3. Confirmar a sessão no log original

No terminal, consultei o arquivo indicado em `location`. A linha de `sudo` com horário **20:02:40.664746 UTC** coincide com o `full_log` do alerta. Logo depois, o arquivo registra a abertura de sessão para `root(uid=0)` pelo PAM, primeiro no contexto de `sudo` e depois no de `su`.

![Registros do sudo, do su e do PAM em auth.log](images/06-auth-log.png)

A sequência mostra o caminho da evidência. **O Ubuntu registra a atividade em `/var/log/auth.log`, o agente coleta e envia o log, o Manager aplica a regra e o alerta indexado fica disponível no Threat Hunting.**

## Relação com SOC N1

O alerta permite identificar **quem executou o sudo, qual comando foi executado, em qual host e sob qual conta**. As linhas seguintes do PAM confirmam a abertura da sessão de `root`. Neste lab, a atividade foi administrativa e esperada. Em uma triagem real, eu cruzaria a conta, o comando, o horário e o contexto da mudança para avaliar se o uso de privilégio era autorizado.
