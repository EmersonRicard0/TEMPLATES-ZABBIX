# Templates Zabbix

Coleção de templates organizada por **fabricante → modelo → versão do Zabbix**.

## Fabricantes e modelos

| Fabricante | Modelo ou módulo | Zabbix | Monitoramento |
|---|---|---:|---|
| [DATACOM](DATACOM/) | [DM4610 OLT](DATACOM/DM4610-OLT/Zabbix-8.0/) | 8.0 | SNMP |
| [Huawei](HUAWEI/) | [MA5800-X2](HUAWEI/MA5800-X2/Zabbix-7.4/) | 7.4 | SNMP |
| [Huawei](HUAWEI/) | [NE8K BNG](HUAWEI/NE8K-BNG/Zabbix-7.4/) | 7.4 | SNMP |
| [Huawei](HUAWEI/) | [NE8000](HUAWEI/NE8000/Zabbix-8.0/) | 8.0 | SNMP |
| [Huawei](HUAWEI/) | [Módulos de interfaces](HUAWEI/Modulos-Interfaces-SNMP/Zabbix-7.4/) | 7.4 | SNMP |
| [Huawei](HUAWEI/) | [S6730-H24X6C](HUAWEI/S6730-H24X6C/Zabbix-8.0/) | 8.0 | SNMP |
| MikroTik | [CCR1036-8G-2S+](MIKROTIK/CCR1036-8G-2SPlus/Zabbix-8.0/) | 8.0 | SNMP |
| [ZTE](ZTE/) | [ZXA10 C6XX — legado](ZTE/ZXA10-C6XX/Zabbix-7.4/) | 7.4 | SNMP |
| [ZTE](ZTE/) | [ZXA10 C610](ZTE/ZXA10-C610/Zabbix-8.0/) | 8.0 | SNMP |
| [Proxmox](PROXMOX/) | Aguardando templates | — | — |

## Organização

```text
FABRICANTE/
└── MODELO/
    └── Zabbix-X.Y/
        ├── README.md
        └── template_*.yaml
```

Alguns templates antigos ainda não possuem documentação própria. Nesses casos, as informações disponíveis permanecem na descrição interna do arquivo YAML.

## Importação

1. Escolha o fabricante, o modelo e a versão compatível.
2. Leia o `README.md` quando estiver disponível.
3. No Zabbix, abra **Coleta de dados → Templates → Importar**.
4. Importe o arquivo YAML.
5. Configure a interface e as credenciais SNMP diretamente no host.

Os templates novos não contêm endereços IP, comunidades SNMP nem nomes dos equipamentos usados nas validações.

