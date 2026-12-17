# Operações de SOC — Laboratórios práticos

Esta pasta reúne meus laboratórios e exercícios de operações de segurança. O objetivo é praticar a análise de eventos, a triagem de alertas e a investigação inicial de atividades suspeitas. Nos testes, uso registros de segurança, evidências e cenários simulados para identificar o que aconteceu, avaliar o contexto e documentar as conclusões.

## Temas abordados

| Tema | Ferramentas e conceitos |
| --- | --- |
| Auditoria de autenticação | Windows Event Viewer, eventos `4624`, `4625` e `4648`, tipos de logon, status e substatus |
| Auditoria de acesso a arquivos | Windows Event Viewer, `auditpol`, SACL, evento `4663`, `ReadAttributes` e `ReadData` |
| Análise de comportamentos suspeitos | PowerShell, execução de comandos codificados, contexto do usuário e do processo |
| Mapeamento de ameaças | MITRE ATT&CK, tática Execution, técnica T1059 e subtécnica T1059.001 |
| Triagem de alertas e gestão de casos | TheHive, falhas de autenticação SSH, severidade, observáveis, tarefas, classificação e escalonamento |

## O que exploro nos laboratórios

- **[Auditoria de logon no Windows](./soc-event-viewer/)** — análise de logons bem-sucedidos e malsucedidos, correlação de eventos pelo horário, conta, origem e tipo de logon.
- **[Auditoria de acesso a arquivos](./soc-event-viewer-audit-access/)** — análise do evento 4663 para identificar a conta, o arquivo, o processo e a operação realizada, diferenciando a leitura de atributos da leitura de conteúdo.
- **[Investigação de PowerShell com MITRE ATT&CK](./soc-mitre-attack-powershell/)** — exercício de análise de uma execução suspeita de PowerShell, mapeamento da subtécnica T1059.001 e identificação das evidências que seriam necessárias para aprofundar a investigação.
- **[Triagem de falhas de autenticação SSH no TheHive](./soc-thehive-triagem-ssh/)** — registro de um alerta simulado, validação da origem e da conta envolvida, documentação das tarefas, classificação do caso e decisão de escalonamento ao SOC N2.

## Relação com SOC N1

Na triagem de alertas, o ID do evento é um ponto de partida. A análise dos campos e a correlação com outros registros ajudam a identificar quem realizou a ação, em qual host, quando e com qual resultado.

Por exemplo, várias falhas de autenticação em uma janela curta podem indicar uma tentativa de brute force, mas é necessário validar a origem, a conta utilizada, a existência de autenticações bem-sucedidas e o contexto do acesso antes de concluir a análise. Registrar as evidências e as hipóteses no TheHive contribui para uma decisão de escalonamento fundamentada.
