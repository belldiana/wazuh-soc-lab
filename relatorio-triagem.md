# Relatório de triagem tentativa de força bruta SSH com usuário inexistente

**ID do alerta:** 1795656238.1198945
**Data/hora:** 25/11/2026 22:23:58 (UTC-3, horário do dashboard)
**Classificação:** True positive (simulação autorizada em laboratório)

## O QUÊ

O Wazuh detectou no host `soc-lab-server` várias falhas de autenticação SSH
com um usuário que não existe no sistema (`falso`).

- Regra 5712, nível 10: "sshd: brute force trying to get access to the
  system. Non existent user."
- MITRE ATT&CK: T1110 (Brute Force), tática Credential Access

## QUEM

- **Origem:** 10.0.2.2 (gateway NAT do VirtualBox; neste laboratório, a
  máquina host)
- **Usuário tentado:** `falso` (inexistente)
- **Equipamento afetado:** `soc-lab-server`, agente 001, IP 10.0.2.15
- **Serviço:** SSH (sshd)

## EVIDÊNCIAS

- 8 eventos em 44 segundos (01:23:12 a 01:23:56 UTC) a partir do mesmo IP,
  em 2 conexões (portas 41086 e 40736)
- Último registro:
  `Nov 26 01:23:56 soc-lab sshd[5417]: Failed password for invalid user falso from 10.0.2.2 port 40736 ssh2`
- A regra 5712 dispara por frequência (várias falhas em uma janela de tempo).
  Uma única tentativa com usuário inexistente geraria a regra 5710.

![Alerta na lista de eventos](02-lista-eventos.png)

*Alerta 5712 do agente soc-lab-server no Threat Hunting.*

![Campos do alerta](03-campos-alerta.png)

*Campos do alerta: agente, IP de origem, usuário e log completo.*

![Frequência e MITRE](04-frequencia-mitre.png)

*`rule.frequency: 8`, `rule.mitre.id: T1110` e o histórico em `previous_output`.*

## RISCO

**Baixo.**

- O usuário `falso` não existe no sistema, portanto as tentativas não
  poderiam resultar em acesso.
- A atividade é de baixa escala: 8 eventos em 44 segundos, em 2 conexões,
  com um único usuário e um único IP de origem.
- A origem (10.0.2.2) é um endereço interno da rede NAT do laboratório,
  não um IP público.
- A busca por `data.srcip: "10.0.2.2"` não encontrou logins bem-sucedidos
  (regra 5715) associados às tentativas com o usuário `falso`, logo não há
  indício de comprometimento.

**Impacto potencial em um cenário real:** a força bruta SSH é um vetor
comum de acesso inicial. Se o usuário existisse e a senha fosse fraca,
o atacante poderia obter acesso ao servidor.

## PRÓXIMO PASSO

- **Decisão:** alerta encerrado como true positive de simulação autorizada.
  **Não escalonado** para o Tier 2, porque não houve acesso nem indício de
  comprometimento. O agente 001 segue em monitoramento.
- **Em um cenário real, eu verificaria também:**
  1. A reputação do IP de origem (se fosse um IP público).
  2. Se o mesmo IP tentou outros usuários ou outros serviços.
- **Recomendações de hardening:**
  1. Desativar autenticação por senha no SSH e usar apenas chaves.
  2. Limitar tentativas de conexão com `ufw limit 22/tcp`.
  3. Restringir o acesso SSH por IP de origem.
  4. Considerar uma resposta ativa do Wazuh (bloqueio automático do IP).
