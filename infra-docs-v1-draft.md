infrastructure-docs/
│
├── README.md
│   └── Общее описание проекта, цели, философия и логика инфраструктуры
│
├── 00-overview/
│   ├── architecture.md                  # High-level архитектура
│   ├── deployment-model.md              # Облако → Windows VM → VMware → Servers
│   ├── network-diagram.png              # Общая схема
│   ├── naming-conventions.md            # Именование серверов / VLAN / устройств
│   └── ip-addressing.md                 # IP-план и подсети
│
├── 01-cloud/
│   ├── provider.md                      # Облачный провайдер
│   ├── base-vm.md                       # Базовая VM (ресурсы, сеть)
│   └── security.md                      # Безопасность облачного уровня
│
├── 02-host/
│   ├── windows-10/
│   │   ├── installation.md              # Установка Windows 10
│   │   ├── hardening.md                 # Hardening хоста
│   │   ├── updates.md                   # Обновления
│   │   └── monitoring.md                # Мониторинг хоста
│   │
│   └── vmware/
│       ├── installation.md              # Установка VMware
│       ├── networking.md                # Virtual switches / NAT / Bridged
│       ├── storage.md                   # Datastore / диски
│       └── vm-templates.md               # Шаблоны VM
│
├── 03-network/
│   ├── opnsense/
│   │   ├── installation.md              # Установка OPNsense
│   │   ├── interfaces.md                # WAN / LAN / VLAN
│   │   ├── firewall-rules.md             # Правила фаервола
│   │   ├── nat.md                        # NAT / Port Forwarding
│   │   ├── freeradius.md                 # FreeRADIUS / 802.1X
│   │   └── certificates.md               # CA / TLS
│   │
│   ├── routeros-mikrotik/
│   │   ├── overview.md                   # Роль RouterOS в инфраструктуре
│   │   ├── device-list.md                # Список MikroTik (3–4 устройства)
│   │   ├── switching.md                  # Bridge / VLAN filtering
│   │   ├── wifi.md                       # Wi-Fi (WPA3, AP)
│   │   ├── vlan-trunking.md               # Trunk / Access
│   │   └── radius-integration.md         # Интеграция с RADIUS
│   │
│   └── vlans/
│       ├── vlan-list.md
│       ├── vlan-users.md
│       ├── vlan-admin.md
│       ├── vlan-servers.md
│       └── vlan-dmz.md
│
├── 04-virtual-machines/
│   ├── vm-list.md                        # Полный список VM
│   ├── windows/
│   │   ├── dc01.md                       # Domain Controller
│   │   ├── file-server.md
│   │   ├── terminal-server.md
│   │   └── management.md
│   │
│   └── linux/
│       ├── web-servers.md
│       ├── app-servers.md
│       └── db-servers.md
│
├── 05-identity/
│   ├── active-directory/
│   │   ├── dc-install.md
│   │   ├── dns.md
│   │   ├── dhcp.md
│   │   ├── ou-structure.md
│   │   ├── gpo.md
│   │   └── certificates.md
│   │
│   └── authentication.md                # AD / RADIUS / сервисы
│
├── 06-services/
│   ├── web/
│   │   ├── nginx.md
│   │   ├── apache.md
│   │   └── reverse-proxy.md
│   │
│   ├── applications/
│   │   ├── bitrix24.md
│   │   ├── jira.md
│   │   └── internal-apps.md
│   │
│   └── mail/
│       └── mail-server.md
│
├── 07-databases/
│   ├── overview.md                      # Архитектура БД
│   ├── mysql.md
│   ├── postgresql.md
│   ├── mongodb.md
│   ├── backups.md
│   └── replication.md
│
├── 08-monitoring/
│   ├── zabbix.md
│   ├── grafana.md
│   ├── prometheus.md
│   └── logging.md
│
├── 09-security/
│   ├── access-model.md
│   ├── hardening.md
│   ├── updates.md
│   ├── backup-policy.md
│   └── incident-response.md
│
├── 10-operations/
│   ├── onboarding.md
│   ├── troubleshooting.md
│   ├── maintenance.md
│   └── checklists.md
│
└── 99-appendix/
    ├── glossary.md
    ├── references.md
    └── changelog.md
