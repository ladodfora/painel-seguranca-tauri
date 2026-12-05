# 🛡️ Painel de Segurança — Debian

Painel gráfico em Rust + Tauri para gerenciar ferramentas de segurança e anonimato no Debian.

## ✨ Funcionalidades
- 🧅 **Tor** — Iniciar/Parar/Ver status
- 🔐 **WireGuard VPN** — Conectar/Desconectar
- 🛡️ **Firewall (nftables)** — Gerenciar regras
- 🦠 **ClamAV** — Antivírus e atualização
- 📊 **Monitoramento** — CPU, RAM, Disco, Rede, Temperatura, Processos

## 📦 Instalação
Baixe o pacote .deb na seção de Releases e instale:
```bash
sudo apt install ./painel-seguranca_1.0.0_amd64.deb
