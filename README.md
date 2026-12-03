# Laboratório SIEM com Wazuh: detecção de força bruta SSH

Laboratório pessoal para praticar o trabalho de um analista SOC Tier 1:
monitorar um ambiente, analisar um alerta e redigir um relatório de escalonamento.

## Arquitetura

- **Wazuh 4.14** (all-in-one) instalado no Ubuntu, na minha máquina (host)
- **VM Ubuntu Server 24.04** no VirtualBox, com o agente Wazuh
  (`soc-lab-server`, agente 001, IP 10.0.2.15)
- Rede NAT do VirtualBox, com acesso SSH por redirecionamento de portas
  (`127.0.0.1:2222` → `10.0.2.15:22`)

## O que foi feito

1. Instalação do Wazuh manager e do agente
2. Simulação de tentativas de login SSH com um usuário inexistente
3. Análise do alerta gerado (regra 5712, nível 10, MITRE T1110)
4. Relatório de escalonamento: [relatorio-escalonamento.md](relatorio-escalonamento.md)

## Resultado

O Wazuh detectou 8 eventos em 44 segundos a partir da mesma origem
e gerou o alerta 5712. Conclusão e classificação no relatório.

## Ferramentas

Wazuh, VirtualBox, Ubuntu, OpenSSH

## Limitações

É uma simulação: o "atacante" é a minha própria máquina. Por causa da NAT,
o IP de origem aparece como 10.0.2.2.

## Nota sobre o idioma

O português é meu segundo idioma. Este laboratório foi redigido em português
com ajuda de uma ferramenta de IA (Claude) e revisado por mim. O trabalho
técnico (montagem do ambiente, simulação, análise do alerta e conclusões)
é meu. Sugestões de correção são bem-vindas.
