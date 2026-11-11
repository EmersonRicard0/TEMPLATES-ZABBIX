# ZTE ZXA10 C610 OLT by SNMP — Zabbix 8.0

Template único e autônomo para a OLT ZTE ZXA10 C610. Foi construído com OIDs numéricos a partir da coleta SNMP da OLT Setor A, executando software V1.2.2, e não exige MIBs instaladas, scripts externos ou outros templates vinculados.

## Importação

1. No Zabbix 8.0, acesse **Coleta de dados → Templates → Importar**.
2. Importe `template_zte_zxa10_c610_snmp.yaml`.
3. Vincule o template ao host da OLT.
4. Crie no host uma interface **SNMP**, com o endereço da OLT, porta UDP 161 e SNMPv2c.
5. Defina a comunidade na interface SNMP do host. O arquivo não contém comunidade, IP ou nome do equipamento.
6. Aguarde a primeira execução das descobertas, que ocorre em até uma hora, ou use **Executar agora** nas regras LLD.

## Cobertura confirmada

- disponibilidade por ICMP e disponibilidade da coleta SNMP;
- descrição, sysObjectID, uptime, contato, nome e localização;
- CPU e memória da controladora descobertas pelo nome do recurso;
- duas fontes, com modelo, potência nominal, potência consumida, utilização e temperatura;
- inventário das placas instaladas, incluindo modelo, estado bruto, número de série e versão de software;
- 22 interfaces físicas encontradas no equipamento: 6 `xgei` e 16 `gpon_olt`;
- estado administrativo e operacional, velocidade, tráfego de 64 bits, erros e descartes;
- ONUs autorizadas, online e offline em cada porta PON;
- gráficos de tráfego, CPU/memória, fontes e quantidades de ONUs.

A regra de interfaces usa `ifName`, pois `ifDescr` retorna vazio nesta C610. Os contadores de ONU usam a tabela `.1.3.6.1.4.1.3902.1082.500.10.2.2.3.1`, validada em coleta da mesma família e versão.

## Alertas em português do Brasil

Todos os nomes de alertas, descrições, dados operacionais e mapas de valores estão em pt-BR. O template sinaliza:

- indisponibilidade ICMP e SNMP;
- perda e latência ICMP elevadas;
- reinício do uptime SNMP e alteração do nome do sistema;
- queda de interfaces, incluindo portas PON;
- taxas sustentadas de erros e descartes;
- CPU, memória, temperatura e utilização de fontes elevadas;
- queda em massa de ONUs quando a própria porta PON continua ativa.

O alerta de interface só abre quando uma porta administrativamente ativa muda de `Ativo` para `Inativo`. Isso evita alarmes imediatos para portas que já estavam desconectadas ao vincular o template.

O alerta de queda em massa exige, por padrão, a perda simultânea de pelo menos 5 ONUs e 20% da quantidade anteriormente online. Ele depende do estado ativo da porta PON; se a porta cair, o alerta da interface é usado. O alerta de nenhuma ONU online fica desativado por padrão até que a operação confirme quais PONs devem possuir clientes.

## Macros principais

- `{$IF.ALERTS:"nome-da-interface"}=0`: desativa alertas de uma interface específica;
- `{$PON.ONU.DROP.ALERTS:"nome-da-pon"}=0`: desativa queda em massa em uma PON específica;
- `{$PON.ONU.DROP.MIN}`: quantidade mínima de ONUs que devem cair entre duas coletas;
- `{$PON.ONU.DROP.PCT}`: percentual mínimo de ONUs que devem cair entre duas coletas;
- `{$PON.ZERO.ALERTS:"nome-da-pon"}=1`: habilita o alerta de nenhuma ONU online para uma PON específica;
- `{$CPU.UTIL.WARN}`, `{$CPU.UTIL.CRIT}`, `{$MEMORY.UTIL.WARN}` e `{$MEMORY.UTIL.CRIT}`: limites de recursos;
- `{$PSU.TEMP.WARN}` e `{$PSU.UTIL.WARN}`: limites das fontes;
- `{$IF.ERRORS.WARN}` e `{$IF.DISCARDS.WARN}`: limites de erros e descartes por segundo.

## Evidência e limites

- equipamento: ZTE ZXA10 C610;
- software: V1.2.2;
- sysObjectID: `.1.3.6.1.4.1.3902.1082.1001.610.1.1`;
- coleta principal: 862.960 objetos completos antes do limite de 30 minutos, sem erro no stderr;
- última árvore completa alcançada: `.1.3.6.1.4.1.3902.1082.500.4...`;
- contadores de ONU: confirmados por coleta direcionada anterior de C610 V1.2.2.

A coleta principal foi interrompida pelo limite de tempo antes da árvore `.500.10`; por isso a primeira execução da descoberta PON no Zabbix também serve como validação final dos contadores neste equipamento específico. Ventoinhas e outros códigos ambientais proprietários foram omitidos porque a coleta não permitiu atribuir significado seguro a seus estados.
