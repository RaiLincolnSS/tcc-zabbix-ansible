# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"

  # =========================================================
  # MÁQUINA 1: ZABBIX SERVER (Nó de Controle)
  # =========================================================
  config.vm.define "zabbix-server" do |server|
    server.vm.hostname = "zabbix-server"
    server.vm.network "public_network", ip: "192.168.3.200", bridge: "enp6s0"

    server.vm.provider "virtualbox" do |vb|
      vb.name = "tcc-zabbix-server"
      vb.memory = "2048"
      vb.cpus = 2
    end
  end

  # =========================================================
  # MÁQUINAS 2, 3 e 4: CLIENTES MONITORADOS
  # =========================================================
  (1..3).each do |i|
    config.vm.define "cliente-0#{i}" do |node|
      node.vm.hostname = "cliente-0#{i}"
      node.vm.network "public_network", ip: "192.168.3.20#{i}", bridge: "enp6s0"

      node.vm.provider "virtualbox" do |vb|
        vb.name = "tcc-cliente-0#{i}"
        vb.memory = "512"
        vb.cpus = 1
      end

      # Orquestração Ansible: só dispara após a última VM cliente (i == 3)
      if i == 3
        # 2. Configura os Agentes nos Clientes
        node.vm.provision "agents-setup", type: "ansible" do |ansible|
          ansible.playbook = "setup-zabbix.yml"
          ansible.inventory_path = "inventory.ini"
          ansible.limit = "zabbix_agentes"
          ansible.extra_vars = { ansible_ssh_retries: 10 }
        end

        # 3. Registra os Hosts via API (com Ansible Vault para credenciais)
        node.vm.provision "api-register", type: "ansible" do |ansible|
          ansible.playbook = "register-hosts.yml"
          ansible.inventory_path = "inventory.ini"
          ansible.limit = "zabbix_agentes"
          ansible.vault_password_file = ".vault_pass"
        end
      end
    end
  end

  # =========================================================
  # ORQUESTRAÇÃO COM ANSIBLE (Servidor)
  # =========================================================

  # 1. Configura o Servidor (com Ansible Vault para segredos)
  config.vm.provision "server-setup", type: "ansible" do |ansible|
    ansible.playbook = "setup-server.yml"
    ansible.inventory_path = "inventory.ini"
    ansible.limit = "zabbix_server"
    ansible.vault_password_file = ".vault_pass"
  end

end