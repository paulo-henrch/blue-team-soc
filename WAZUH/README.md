# Wazuh — Laboratórios práticos

Esta pasta reúne os laboratórios que realizo com o Wazuh como parte dos meus estudos em Blue Team e operações de SOC. Meu objetivo é acompanhar o caminho de um evento de segurança, do registro no sistema de origem à análise do alerta no dashboard.

## Ambiente de laboratório

Para aprender a utilizar a plataforma, instalei o **Wazuh 4.14.11** com Docker em uma máquina virtual no **Google Cloud Platform (GCP)**. Usei a arquitetura **single-node**, com o Wazuh Manager, o Indexer e o Dashboard executados na mesma instância. O ambiente conta com agentes em sistemas Windows e Linux.

O Wazuh reúne recursos de **SIEM**, como coleta e correlação de eventos, com capacidades de **EDR e XDR** voltadas à detecção e à resposta a ameaças em endpoints e à análise de sinais de diferentes fontes.

## Temas dos laboratórios

| Tema | O que analiso |
| --- | --- |
| Monitoramento de integridade de arquivos (FIM) | Eventos de criação e alteração de arquivos em diretórios monitorados no Windows e no Linux. |
| Eventos de autenticação | Registros de logins bem-sucedidos e de tentativas de login malsucedidas. |
| Detecção de força bruta via SSH | Correlação de falhas de autenticação em um cenário controlado e análise do mapeamento do alerta à técnica T1110 (Brute Force) do MITRE ATT&CK. |

## Relação com a rotina de um SOC N1

Nos laboratórios, pratico a triagem inicial de alertas. Analiso o evento de origem, identifico o ativo afetado, verifico qual regra foi acionada e busco eventos relacionados para entender o contexto. Os registros de cada cenário podem incluir filtros usados no dashboard, capturas de tela e uma conclusão sobre o que as evidências permitem afirmar.
