# always-on-monitor

[English](README.md)

**Seu PC com Linux liga sem o monitor. Você conecta o monitor, e a tela continua preta. Este projeto resolve isso.**

![Antes: tela preta ao voltar o monitor. Depois: a tela de login está pronta.](assets/before-after.pt-BR.gif)

Isso pode acontecer quando:

- **o switch HDMI está em outro computador** enquanto este liga;
- **o cabo está desconectado** e você o conecta depois;
- **o monitor está desligado** e você o liga depois do PC. Este caso depende do monitor: muitos continuam se identificando mesmo desligados ou em espera.

Sem monitor na hora de ligar, a tela de login pode não iniciar direito, e você reinicia o PC só para entrar. O `always-on-monitor` salva a identidade do seu monitor e diz ao Linux que ele está sempre conectado. Assim, a tela de login inicia de qualquer forma.

- **Um comando para instalar, um para desfazer**
- **Nada rodando em segundo plano:** só arquivos de configuração, lidos ao ligar
- **Sem peça extra:** não precisa de um adaptador HDMI que simula monitor (dummy plug)

No computador em que o projeto nasceu, a tela de login ficou pronta 14 segundos depois de ligar, com o monitor ainda em outro computador.

[Instalar](#instalar) · [O que ele altera](#o-que-ele-altera)

## Requisitos

- Um sistema baseado em Debian (Linux Mint, Ubuntu, Debian) com GRUB e `initramfs-tools`
- Para placas NVIDIA: o driver da NVIDIA e uma sessão X11

## Onde foi testado

A solução foi testada no Linux Mint 22.3, kernel 7.0, X11, LightDM, RTX 3060 Ti com driver NVIDIA 620.73.04 e um monitor HDMI compartilhado por um switch. O caso do monitor desligado não foi testado. Este script generaliza essa configuração manual; a instalação completa dele ainda não foi testada em outros computadores. Placas AMD e Intel usam só a parte do kernel e não foram testadas.

## Instalar

Com o monitor conectado e mostrando este computador:

```bash
git clone https://github.com/Salv4d/always-on-monitor.git
cd always-on-monitor
sudo ./always-on-monitor install
```

Depois, reinicie. Se houver vários monitores conectados, escolha um:

```bash
sudo ./always-on-monitor install --connector HDMI-A-1 --x-output HDMI-0
```

`ls /sys/class/drm` lista os nomes dos conectores, e `xrandr` lista os nomes das saídas no X.

## Desfazer

```bash
sudo ./always-on-monitor remove
```

Depois, reinicie. Se a tela continuar preta, pressione `Ctrl+Alt+F3`, entre com seu usuário e execute o mesmo comando ali, dentro da pasta do projeto.

Execute `remove` antes de trocar de monitor ou de porta: os dados salvos só valem para aquele monitor naquela porta.

## Como funciona

Todo monitor envia ao computador um pequeno bloco de dados chamado EDID, com seu modelo e as resoluções que aceita. A ferramenta salva uma cópia dele e faz o kernel, e o Xorg em placas NVIDIA, usarem essa cópia e tratarem a saída como conectada.

## O que ele altera

| Arquivo | Função |
| --- | --- |
| `/usr/lib/firmware/edid/always-on-monitor.bin` | EDID salvo |
| `/etc/default/grub.d/99-always-on-monitor.cfg` | Diz ao kernel que a saída está conectada |
| `/etc/initramfs-tools/hooks/always-on-monitor` | Deixa o EDID disponível no início do boot |
| `/etc/X11/xorg.conf.d/99-always-on-monitor.conf` | Diz o mesmo ao Xorg (só NVIDIA) |

Ele também executa `update-grub` e `update-initramfs -u`. O EDID pode conter o número de série do seu monitor, então não publique esse arquivo.

## Licença

MIT
