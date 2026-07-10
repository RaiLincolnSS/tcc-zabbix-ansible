# TCC — Automação de Infraestrutura de Monitoramento com Zabbix e Ansible

Projeto de Trabalho de Conclusão de Curso (TCC) que demonstra o provisionamento e a configuração **totalmente automatizados** de um ambiente de monitoramento com **Zabbix 7.0 LTS**, utilizando **Ansible** como ferramenta de automação e **Vagrant + VirtualBox** para a criação do laboratório virtual.

Com um único comando (`vagrant up`), o ambiente completo é criado do zero: servidor Zabbix instalado e configurado, agentes implantados nos clientes e hosts registrados automaticamente no monitoramento via API — sem nenhuma etapa manual.

## 🏗️ Arquitetura do Ambiente

O laboratório é composto por 4 máquinas virtuais Ubuntu 22.04 (Jammy) em rede bridge:

| VM | Hostname | IP | Recursos | Função |
|---|---|---|---|---|
| 1 | `zabbix-server` | 192.168.3.200 | 2 vCPU / 2 GB RAM | Zabbix Server 7.0 + MySQL + Apache |
| 2 | `cliente-01` | 192.168.3.201 | 1 vCPU / 512 MB RAM | Host monitorado (Zabbix Agent 2) |
| 3 | `cliente-02` | 192.168.3.202 | 1 vCPU / 512 MB RAM | Host monitorado (Zabbix Agent 2) |
| 4 | `cliente-03` | 192.168.3.203 | 1 vCPU / 512 MB RAM | Host monitorado (Zabbix Agent 2) |

```
                        ┌──────────────────────────┐
                        │      zabbix-server       │
                        │      192.168.3.200       │
                        │  Zabbix 7.0 + MySQL +    │
                        │     Apache (Frontend)    │
                        └───────────┬──────────────┘
                                    │ (porta 10050/10051)
              ┌─────────────────────┼─────────────────────┐
              │                     │                     │
      ┌───────┴───────┐     ┌───────┴───────┐     ┌───────┴───────┐
      │  cliente-01   │     │  cliente-02   │     │  cliente-03   │
      │ 192.168.3.201 │     │ 192.168.3.202 │     │ 192.168.3.203 │
      │ Zabbix Agent2 │     │ Zabbix Agent2 │     │ Zabbix Agent2 │
      └───────────────┘     └───────────────┘     └───────────────┘
```

## ⚙️ Fluxo de Automação

O provisionamento é orquestrado pelo Vagrant em três fases sequenciais:

1. **`setup-server.yml`** — Instala e configura o Zabbix Server:
   - Adiciona o repositório oficial do Zabbix 7.0 LTS;
   - Instala Zabbix Server, Frontend PHP, Apache, Zabbix Agent 2 e MySQL Server;
   - Cria o banco de dados `zabbix` (utf8mb4) e o usuário com privilégios;
   - Importa o esquema inicial do banco de forma **idempotente** (arquivo de controle evita reimportação);
   - Configura a interface web automaticamente, dispensando o assistente (wizard) manual de instalação.

2. **`setup-zabbix.yml`** — Prepara os clientes monitorados:
   - Instala o Zabbix Agent 2 (7.0) nos três clientes;
   - Configura `Server`, `ServerActive` e `Hostname` no `zabbix_agent2.conf`;
   - Reinicia e habilita o serviço do agente.

3. **`register-hosts.yml`** — Registra os hosts no servidor via **API do Zabbix**:
   - Autentica na API JSON-RPC do Zabbix;
   - Cria cada host no grupo *Linux servers*;
   - Vincula automaticamente o template *Linux by Zabbix agent*.

## 🔐 Segurança

As credenciais sensíveis (senha do banco de dados e senha de administrador do Zabbix) **não estão em texto puro** no repositório. Elas são armazenadas em `group_vars/all/vault.yml`, criptografado com **Ansible Vault**, e descriptografadas em tempo de execução por meio do arquivo local `.vault_pass` (não versionado).

## 📁 Estrutura do Repositório

```
tcc-zabbix-ansible/
├── Vagrantfile              # Define as 4 VMs e orquestra o provisionamento
├── ansible.cfg              # Configurações do Ansible
├── inventory.ini            # Inventário (grupos zabbix_server e zabbix_agentes)
├── setup-server.yml         # Playbook: instalação do Zabbix Server + MySQL + Apache
├── setup-zabbix.yml         # Playbook: instalação do Zabbix Agent 2 nos clientes
├── register-hosts.yml       # Playbook: registro automático dos hosts via API
└── group_vars/
    └── all/
        └── vault.yml        # Segredos criptografados com Ansible Vault
```

## 📋 Pré-requisitos

- [Vagrant](https://www.vagrantup.com/) (2.x ou superior)
- [VirtualBox](https://www.virtualbox.org/) (7.x)
- [Ansible](https://docs.ansible.com/) (2.14 ou superior)
- Coleção `community.zabbix` do Ansible:

  ```bash
  ansible-galaxy collection install community.zabbix
  ```

> **Nota:** a rede utiliza modo *bridge* na interface `enp6s0` com IPs fixos na faixa `192.168.3.0/24`. Ajuste o `Vagrantfile` e o `inventory.ini` conforme a sua rede local.

## 🚀 Como Executar

1. Clone o repositório:

   ```bash
   git clone https://github.com/RaiLincolnSS/tcc-zabbix-ansible.git
   cd tcc-zabbix-ansible
   ```

2. Crie o arquivo `.vault_pass` com a senha do Ansible Vault (o mesmo usado para criptografar o `vault.yml`):

   ```bash
   echo "sua-senha-do-vault" > .vault_pass
   chmod 600 .vault_pass
   ```

3. Suba o ambiente completo:

   ```bash
   vagrant up
   ```

4. Ao final do provisionamento, acesse a interface web do Zabbix:

   - **URL:** http://192.168.3.200/zabbix
   - **Usuário:** `Admin`
   - **Senha:** definida no Ansible Vault

Os três clientes já estarão registrados e sendo monitorados com o template *Linux by Zabbix agent*.

## 🧰 Tecnologias Utilizadas

- **Zabbix 7.0 LTS** — Plataforma de monitoramento
- **Ansible** — Automação e gerenciamento de configuração (IaC)
- **Ansible Vault** — Criptografia de credenciais
- **Vagrant + VirtualBox** — Provisionamento do laboratório virtual
- **MySQL** — Banco de dados do Zabbix
- **Apache + PHP** — Frontend web do Zabbix
- **Ubuntu Server 22.04 LTS** — Sistema operacional das VMs

## 📄 Licença

Projeto acadêmico desenvolvido como Trabalho de Conclusão de Curso.

---

**Autor:** [RaiLincolnSS](https://github.com/RaiLincolnSS)
