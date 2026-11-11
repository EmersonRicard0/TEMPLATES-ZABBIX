# DATACOM DM4610 OLT by SNMP — Zabbix 8.0

Template único e autônomo para a OLT DATACOM DM4610. Ele foi construído a partir do walk numérico completo da `OLT-DM-ARACATIACU` e não depende de MIBs instaladas, scripts externos ou outros templates vinculados.

## Importação

1. No Zabbix 8.0, acesse **Coleta de dados → Templates → Importar**.
2. Importe `template_datacom_dm4610_olt_snmp.yaml`.
3. Vincule o template ao host da OLT.
4. Crie no host uma interface **SNMP**, com o endereço da OLT, porta UDP 161 e SNMPv2c.
5. Defina a comunidade na interface SNMP do host. A comunidade não está gravada no template.
6. Aguarde a primeira execução das descobertas, que ocorre em até uma hora, ou use **Executar agora** nas regras LLD.

O template foi exportado com `version: '8.0'`. Não altere esse campo para a versão do firmware; ele representa a versão do formato de importação do Zabbix.

## Cobertura confirmada no walk

- disponibilidade por ICMP e disponibilidade da coleta SNMP;
- descrição, nome, localização, contato, sysObjectID, uptime SNMP e motivo do último reboot;
- CPU com média de cinco minutos;
- memória total, usada, disponível e percentual calculado;
- sete sensores de temperatura, incluindo limite, estado e falha de leitura;
- três ventoinhas, com RPM, estado e falha de leitura;
- fonte de alimentação, com descoberta sem script externo;
- 22 interfaces: 12 Gigabit Ethernet, 2 Ten Gigabit Ethernet e 8 GPON;
- tráfego de 64 bits, unicast, multicast, broadcast, erros e descartes por interface;
- inventário e DDM de 11 módulos ópticos, incluindo os 8 transmissores GPON;
- temperatura, tensão, potência Rx/Tx e corrente de bias;
- limites de alarme e aviso obtidos individualmente de cada transceptor.

As métricas ópticas usam os fatores observados no equipamento: temperatura, tensão, potência e bias são divididos por 100. A leitura Rx de `-40 dBm` nos PONs é tratada como sentinela sem medição e não abre alarme de potência baixa.

## Alertas e ajustes

Os nomes dos alertas, as descrições, os dados operacionais e os estados exibidos pelos mapas de valores estão em português do Brasil.

Os alertas usam persistência, limites próprios dos módulos, histerese e macros com contexto. Os principais controles são:

- `{$IF.ALERTS:"nome-da-interface"}=0`: desativa alertas de uma interface específica;
- `{$OPTICAL.ALERTS:"nome-da-interface"}=0`: desativa alertas ópticos de um módulo;
- `{$TEMP.ALERTS:"nome-do-sensor"}=0`: desativa alertas de um sensor;
- `{$FAN.ALERTS:"nome-da-ventoinha"}=0`: desativa alertas de uma ventoinha;
- `{$PSU.ALERTS:"1/PSU1"}=0`: desativa o alerta da fonte;
- `{$IF.ERRORS.WARN}` e `{$IF.DISCARDS.WARN}`: taxas sustentadas para erros e descartes;
- `{$IF.UTIL.MAX}`: utilização máxima de interfaces que fornecem velocidade pelo IF-MIB;
- `{$CPU.UTIL.WARN}`, `{$CPU.UTIL.CRIT}`, `{$MEMORY.UTIL.WARN}` e `{$MEMORY.UTIL.CRIT}`: limites de recursos.

O alerta de link down só abre quando uma interface administrativamente ativa muda de `up` para `down`, evitando problemas imediatos para portas que já estavam desconectadas ao vincular o template.

## Limitação encontrada no equipamento

O walk completo contém 2.187 OIDs e termina normalmente, mas o DmOS 5.10.2 deste equipamento não expôs as tabelas `GPON-ONU-IF-MIB` nem `DMOS-ONU-COUNTING-MIB`. Por isso este template monitora integralmente portas PON e seus transceptores, mas não inventa itens de ONU que retornariam “No Such Instance”.

Para adicionar quantidade de ONUs por GPON, estados `up`/`down`, descoberta, potência individual e alerta de queda em massa, gere um novo walk depois de atualizar ou habilitar essas MIBs no equipamento. O alerta de queda em massa deverá comparar a contagem atual com a anterior e depender do estado da porta GPON, para não gerar dezenas de alarmes quando a própria PON estiver inativa. O repositório oficial da DATACOM também separa o monitoramento de ONUs em templates GPON próprios: <https://github.com/datacom-teracom/dmos-zabbix-template>.

## Evidência usada

- equipamento: DATACOM DM4610 8GPON+8GX+4GT+2XS;
- DmOS: `5.10.2-002-1-g1c5ed1637e`;
- sysObjectID: `.1.3.6.1.4.1.3709.1.2.137`;
- walk completo: 2.187 linhas, zero erros;
- MIB-II: 1.494 objetos;
- árvore DATACOM: 643 objetos;
- LLDP: não exposto nesta visão SNMP.

Referências técnicas: [templates oficiais DATACOM para DmOS](https://github.com/datacom-teracom/dmos-zabbix-template) e [preprocessamento no Zabbix 8.0](https://www.zabbix.com/documentation/8.0/en/manual/config/items/preprocessing).
