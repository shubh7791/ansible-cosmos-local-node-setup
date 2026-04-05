# Cosmos Local Node Automation with Ansible

![Ansible](https://img.shields.io/badge/ansible-2.14+-blue)
![Go](https://img.shields.io/badge/go-1.25-blue)
![License](https://img.shields.io/badge/license-MIT-green)

Automate the setup of a **local Cosmos (Gaia) blockchain node** using **Ansible**.  
This playbook initializes a local testnet, creates a wallet, sets up a validator, and runs the node via systemd.

---

## 🚀 Features

- Installs dependencies: Go, Git, build tools
- Builds Gaia from source
- Initializes local blockchain (`localnet-1`)
- Creates a wallet and validator
- Starts node as a systemd service
- Fully automated via Ansible

---

## 📂 Project Structure

```
cosmos-node-ansible/
├── ansible.cfg
├── inventory/
│   └── hosts.ini
├── playbook.yml
└── roles/
    └── cosmos_node/
        ├── defaults/
        │   └── main.yml
        ├── tasks/
        │   ├── main.yml
        │   ├── install.yml
        │   ├── config.yml
        │   └── service.yml
        └── templates/
            └── gaiad.service.j2
```

---

## 📝 Prerequisites

- Ubuntu 22.04+ server
- Root access
- Ansible 2.14+ installed

---

## ⚡ Usage

### 1. Update inventory

Edit your inventory file:

```bash
nano inventory/hosts.ini
```

### 2. Run the playbook

```bash
ansible-playbook playbook.yml
```

### 3. Verify node status

```bash
systemctl status gaiad
journalctl -u gaiad -f
```

You should see block heights increasing:

```
block height=1
block height=2
...
```

### 4. Check wallet

```bash
/root/go/bin/gaiad keys list --keyring-backend test
```

### 5. Check balances

```bash
/root/go/bin/gaiad query bank balances <wallet_address>
```

---

## ⚙️ Notes

- Local testnet only; not mainnet
- Wallet uses test keyring backend (no password)
- Node auto-starts on boot via systemd

---

## 🧩 Optional Enhancements

- Multi-node local network
- REST & RPC enabled node
- Automated transactions between wallets
- Dockerized version for reproducibility
