# FedoraLinuxRice
 configuracoes que uso no meu OS


#!/bin/bash
# Pós-instalação Fedora - Bruno Nobre

echo "==> Atualizando sistema..."
sudo dnf update -y
sudo dnf upgrade -y

echo "==> Instalando utilitários básicos..."
sudo dnf install -y gnome-tweaks gnome-extensions-app wget unzip git

echo "==> Instalando extensões do GNOME"
# Dash to Dock
gnome-extensions install dash-to-dock@micxgx.gmail.com.shell-extension.zip
# User Themes (já vem no repositório oficial)
gnome-extensions install user-theme@gnome-shell-extensions.gcampax.github.com.shell-extension.zip
# System Monitor
gnome-extensions install system-monitor@paradoxxx.zero.gmail.com.shell-extension.zip

echo "==> Ativando extensões..."
gnome-extensions enable dash-to-dock@micxgx.gmail.com
gnome-extensions enable user-theme@gnome-shell-extensions.gcampax.github.com
gnome-extensions enable system-monitor@paradoxxx.zero.gmail.com

echo "==> Instalando temas e ícones..."
# Cursor e icones. Vai baixar os arquivos de icons e cursor e extrair para sua pasta .icons
mkdir -p ~/.icons


# Shell Theme. Vai baixar a pasta themes e extrair para a sua pasta .themes
mkdir -p ~/.themes


echo "==> Aplicando temas com gsettings..."
gsettings set org.gnome.desktop.interface cursor-theme "Moga-Cursor"
gsettings set org.gnome.desktop.interface icon-theme "Colloid-Purple-Dracula"
gsettings set org.gnome.shell.extensions.user-theme name "Graphite-teal-Dark-nord"

echo "==> Configuração concluída ✅"

