# Huawei S6730-H24X6C — template unificado para Zabbix 8.0

Template autônomo criado a partir de uma coleta real do equipamento:

- modelo: Huawei S6730-H24X6C;
- VRP: V200R022C00SPC500;
- `sysObjectID`: `1.3.6.1.4.1.2011.2.23.667`;
- destino: Zabbix 8.0;
- coleta: SNMPv2c, usando OIDs numéricos.

Não é necessário vincular o template oficial Huawei VRP. Todos os itens deste equipamento estão reunidos em `Huawei S6730-H24X6C by SNMP`.

## Instalação

1. Importe `template_huawei_s6730_h24x6c_snmp.yaml` em **Data collection → Templates → Import**.
2. Crie ou edite o host do switch e configure sua interface SNMPv2c.
3. Vincule somente o template `Huawei S6730-H24X6C by SNMP`.
4. Execute manualmente as regras de descoberta para validar sem esperar uma hora.
5. Em **Latest data**, confirme os itens de sistema, processamento, interfaces, ventoinhas, fontes e módulos ópticos.

A comunidade SNMP não está embutida no YAML. Configure-a na interface SNMP do host, preferencialmente usando uma macro secreta e acesso somente leitura.

## Cobertura

- disponibilidade por ICMP e SNMP;
- descrição, nome, localização, `sysObjectID` e uptime;
- reinicialização e alteração de nome do equipamento;
- CPU, memória e temperatura da placa MPU;
- capacidade elétrica total, usada e restante;
- quatro ventoinhas: presença, estado e velocidade;
- duas fontes: presença, estado, modo e potência nominal;
- descoberta das 76 interfaces encontradas no walk;
- estado administrativo e operacional, alias e velocidade da interface;
- tráfego RX e TX em bits por segundo usando contadores de 64 bits;
- utilização percentual RX e TX;
- erros de entrada e saída por segundo;
- descartes de entrada e saída por segundo;
- gráficos por interface de tráfego, utilização, erros e descartes;
- descoberta de módulos ópticos com DDM;
- fabricante, part number e número de série dos módulos;
- temperatura, tensão, corrente de bias, potência RX e potência TX;
- limites de alarme e advertência obtidos de cada transceptor;
- aviso quando um transceptor é substituído.

## Alertas de interface

Os nomes dos alertas, as descrições, os dados operacionais e os estados exibidos pelos mapas de valores estão em português do Brasil.

Os alertas exigem persistência, verificam o estado operacional e usam histerese. Uma interface só gera alerta de link down quando está administrativamente habilitada e permanece down por três coletas.

Valores iniciais:

- utilização sustentada: `90%`;
- erros sustentados: `1 erro/s`;
- descartes sustentados: `10 descartes/s`.

Os valores são macros e podem ser ajustados globalmente ou por interface. Para ignorar uma porta propositalmente desconectada:

```text
{$IF.ALERTS:"XGigabitEthernet0/0/10"} = 0
```

Também é possível controlar quais interfaces serão descobertas pelas macros `{$IF.NAME.MATCHES}`, `{$IF.NAME.NOT_MATCHES}`, `{$IF.TYPE.MATCHES}` e `{$IF.TYPE.NOT_MATCHES}`.

## Potência óptica

Neste firmware, `hwEntityOpticalRxPower` e `hwEntityOpticalTxPower` retornaram microwatts. O template converte para dBm com:

```text
10 × log10(microwatts / 1000)
```

Valores sentinela `-1` de limites DDM não suportados são descartados para evitar falsos alertas. Ao reutilizar em outro modelo ou firmware, compare um transceptor com `display transceiver interface ... verbose`.

## Estado observado na coleta

- capacidade do chassi: `1000 W`;
- capacidade usada: `254 W`;
- capacidade restante: `746 W`;
- placa `MPU Board 0`: CPU `28%`, memória `15%`, temperatura `34 °C`;
- ventoinhas `0/7` a `0/10`: presentes, normais e em `30%`;
- fonte `0/5`: DC, presente, fornecendo energia, nominal `1000 W`;
- fonte `0/6`: AC, presente, mas em estado `notSupply`, nominal `600 W`;
- 18 transceptores responderam com DDM;
- 76 interfaces responderam no IF-MIB.

A fonte `0/6` abrirá um problema de alta severidade. Se estiver propositalmente sem alimentação, configure no host:

```text
{$PSU.ALERTS:"0/6"} = 0
```

Para desativar os alertas ópticos de uma porta específica:

```text
{$OPTICAL.ALERTS:"XGigabitEthernet0/0/10"} = 0
```

## LLDP

O equipamento respondeu `No Such Object` para a árvore IEEE LLDP `1.0.8802.1.1.2`. Por isso esta versão não cria descoberta de vizinhos. Verifique se o LLDP está habilitado no VRP e se a view SNMP permite essa árvore antes de adicioná-lo.
