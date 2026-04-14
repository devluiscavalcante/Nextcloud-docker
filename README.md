# Nextcloud - Docker Setup

> Implantação do Nextcloud via Docker Compose com banco de dados MariaDB, integração LDAP/Active Directory, monitoramento via Zabbix e dashboards no Grafana.

---

## Stack

| Tecnologia | Função |
|---|---|
| [Nextcloud](https://nextcloud.com/) | Plataforma de armazenamento e colaboração |
| [MariaDB 10.11](https://mariadb.org/) | Banco de dados relacional |
| [Docker Compose](https://docs.docker.com/compose/) | Orquestração dos containers |
| [Zabbix](https://www.zabbix.com/) | Monitoramento e alertas |
| [Grafana](https://grafana.com/) | Dashboards e visualização de métricas |

---

## Pré-requisitos

- Docker e Docker Compose instalados
- Acesso à rede local onde o serviço será exposto
- Servidor LDAP/Active Directory para autenticação integrada (Opcional) 

---

## Configuração

### 1. Clone o repositório

```bash
git clone https://github.com/devluiscavalcante/Nextcloud-docker.git
cd Nextcloud-docker
```

### 2. Configure as variáveis de ambiente

Copie o arquivo de exemplo e preencha com seus valores:

```bash
cp .env-example .env
```

| Variável | Descrição |
|---|---|
| `MYSQL_ROOT_PASSWORD` | Senha root do MariaDB |
| `MYSQL_DATABASE` | Nome do banco de dados |
| `MYSQL_USER` | Usuário do banco |
| `MYSQL_PASSWORD` | Senha do usuário do banco |

### 3. Suba os containers

```bash
docker compose up -d
```

O Nextcloud estará disponível em `http://<seu-ip>:8080`.

---

## Estrutura

```
nextcloud-docker/
├── docker-compose.yml
├── .env-example
└── .gitignore
```

---

## Monitoramento

### Zabbix

O monitoramento cobre os seguintes itens via HTTP Agent e Zabbix Agent:

- Status dos containers Docker
- Espaço livre no storage do Nextcloud
- Usuários ativos
- Uso de CPU e memória dos containers

### Grafana

Dashboards configurados para visualização das métricas coletadas pelo Zabbix. 

<img src="./assets/grafana-preview.png" alt="Grafana Dashboard" width="800px">
---

## Integração LDAP / Active Directory

A autenticação é integrada ao Active Directory via app LDAP do Nextcloud. Os usuários fazem login com `sAMAccountName` e o escopo pode ser restringido por grupo.

Configurações realizadas no painel do Nextcloud em **Configurações → LDAP/AD**.

---

## Segurança

- Credenciais gerenciadas via arquivo `.env
- Limites de memória definidos por container `mem_limit`
- Rede isolada entre os serviços `nextcloud-net`

---