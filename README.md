# Laboratório SIEM com Wazuh: detecção de força bruta SSH

Laboratório pessoal para praticar o trabalho de um analista SOC Tier 1:
monitorar um ambiente, analisar um alerta e redigir um relatório de triagem.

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
4. Relatório de triagem: [relatorio-triagem.md](relatorio-triagem.md)

## Resultado

O Wazuh detectou 8 eventos em 44 segundos a partir da mesma origem e gerou
o alerta 5712 (nível 10, MITRE T1110). Após a análise, o alerta foi
classificado como true positive de simulação autorizada, com risco baixo,
e encerrado sem escalonar para o Tier 2, pois não houve login bem-sucedido.
Detalhes no [relatório de triagem](relatorio-triagem.md).

## Ferramentas

Wazuh, VirtualBox, Ubuntu, OpenSSH

## Como reproduzir

1. Instalar o Wazuh manager (all-in-one) no host e o agente na VM
   Ubuntu Server 24.04, apontando para o IP do manager (10.0.2.2 na rede NAT).
2. Configurar o redirecionamento de portas no VirtualBox:
   `127.0.0.1:2222` → `10.0.2.15:22`.
3. No host, tentar login SSH com um usuário inexistente e digitar senhas
   erradas (fiz 2 conexões com 3 senhas cada):

   ```bash
   ssh -p 2222 falso@127.0.0.1
   ```

4. No dashboard do Wazuh, ir em Threat Hunting → Events, filtrar pelo agente
   `soc-lab-server` e procurar a regra 5712.
5. Confirmar o registro bruto na VM:

   ```bash
   sudo grep -a falso /var/log/auth.log
   ```

## Limitações

É uma simulação: o "atacante" é a minha própria máquina. Por causa da NAT,
o IP de origem aparece como 10.0.2.2.

## Nota sobre o idioma

O português é meu segundo idioma. Este laboratório foi redigido em português
com ajuda de uma ferramenta de IA (Claude) e revisado por mim. O trabalho
técnico (montagem do ambiente, simulação, análise do alerta e conclusões)
é meu. Sugestões de correção são bem-vindas.
