<div align="center">

# Screen-Off Fingerprint

**Desbloqueie o GNOME com o dedo, mesmo com a tela apagada.**

<a href="https://github.com/oyogi/screen-off-fingerprint/actions/workflows/ci.yml"><img src="https://github.com/oyogi/screen-off-fingerprint/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI" align="middle"></a>
`GNOME 51`
[`Última versão`](https://github.com/oyogi/screen-off-fingerprint/releases/latest)
[`MIT`](LICENSE)

[Requisitos](#antes-de-instalar) · [Instalar](#instalar) · [Remover](#remover) · [English](README.md)

</div>

Com a tela bloqueada, o GNOME, a área de trabalho do Ubuntu e do Fedora Workstation, só
liga o leitor de digital depois que você aperta uma tecla ou clica. Este pequeno programa
liga o leitor na hora, então é só encostar o dedo, mesmo com a tela apagada.

O programa roda como um [serviço do systemd](screen-off-fingerprint.service) na sua sessão, sem extensão do GNOME ou senha de administrador.

## Antes de instalar

Cadastre seu dedo em **Configurações → Sistema → Usuários → Autenticação por impressão
digital**, se ainda não fez isso.

Se essa opção não aparecer, confira se o sistema tem `fprintd` e PyGObject
(`python3-gobject-base` no Fedora, `python3-gi` no Ubuntu ou `python-gobject` no Arch).
Para ver se o serviço encontra o leitor e quais dedos já estão cadastrados, rode
como seu usuário normal.

```sh
fprintd-list "$(id -un)"
```

Se o serviço não encontrar o leitor, confira a [lista de dispositivos compatíveis](https://fprint.freedesktop.org/supported-devices.html).
No Galaxy Book2 360 ou Book3 360 com leitor `2df0:0003`, consulte o
[guia do driver para Fedora](https://github.com/oyogi/galaxy-book-fingerprint-fedora/blob/main/README.pt-BR.md).

## Instalar

Abra o aplicativo **Terminal**, cole isto e aperte Enter:

```sh
curl -fsSL https://github.com/oyogi/screen-off-fingerprint/releases/latest/download/install.sh | bash
```

## Usar

Bloqueie a tela, com <kbd>Windows</kbd>+<kbd>L</kbd> por exemplo, e encoste o dedo no
leitor quando quiser voltar.

- Se o leitor fica no botão de ligar, encoste **sem apertar**.
- Um dedo errado acende a tela e mostra um aviso. Depois de 5, aperte uma tecla e
  desbloqueie do jeito de sempre.
- Se o notebook suspendeu, acorde-o primeiro. Se o dedo já estiver no leitor, levante e
  encoste de novo.
- **Não apareceu o ícone da digital?** Depois de bloquear a tela ou acordar o notebook,
  encoste o dedo mesmo assim. Enquanto este programa usa o leitor, o GNOME pode esconder
  o ícone na tela de senha.
- **Acabou de ligar o notebook?** No GNOME 51, digite a senha para iniciar a sessão.
  O programa só começa depois que você entra. A senha também funciona para desbloquear.

## Conferir o serviço

Se o leitor não reagir, entre com a senha e rode o comando abaixo na sua sessão.

```sh
systemctl --user status screen-off-fingerprint
```

Com o serviço ativo (`active (running)`), confira se a digital já funciona
na tela de bloqueio acesa. O serviço usa o mesmo leitor do GNOME. Se outro
programa estiver usando o leitor, feche-o e bloqueie a tela de novo.

## Atualizar

Rode de novo o comando de instalação.

## Remover

```sh
curl -fsSL https://github.com/oyogi/screen-off-fingerprint/releases/latest/download/install.sh | bash -s remove
```

Após a remoção, `systemctl --user is-active screen-off-fingerprint` deve
deixar de mostrar `active`. Se o serviço ainda estiver rodando, encerre a sessão
e entre novamente.

## Bom saber

- Ele é uma comodidade. Muitos leitores enxergam só uma parte pequena do dedo e podem ser
  enganados por um dedo falso.
- O leitor fica ligado enquanto a tela está bloqueada. No notebook do teste, isso usa menos
  de 1% de um núcleo do processador.
- O teste foi feito com o GNOME 51 e o Fedora 45 num Samsung Galaxy Book3 360 (NP730QFG).
  Suspensão, botão de ligar e falhas do leitor foram testados numa máquina virtual, com um
  leitor simulado. No Ubuntu e no Arch Linux, só rodaram os testes automáticos. Tem outro
  notebook?
  [Conte como foi](https://github.com/oyogi/screen-off-fingerprint/issues/new?template=laptop.yml).

## Como funciona

O [`screen-off-fingerprint`](screen-off-fingerprint) é um programa curto em Python que
começa junto com a área de trabalho. Quando a tela bloqueia, ele pede ao fprintd, o serviço
de digitais do Linux, para esperar um dedo. Quando o fprintd reconhece o dedo, o programa
pede ao systemd para desbloquear a sua sessão, como faz o `loginctl unlock-session`. Ele
nunca vê a sua digital. [Mais sobre segurança](SECURITY.md).

Desde 2021 há um pedido para o GNOME
[fazer isso sozinho](https://gitlab.gnome.org/GNOME/gnome-shell/-/issues/4777). Quando isso
acontecer, você não vai mais precisar deste projeto.

[Contribuir](CONTRIBUTING.md) · [Acessibilidade](ACCESSIBILITY.md) · [Mudanças](CHANGELOG.md) · [MIT](LICENSE)

Sem vínculo com o Projeto GNOME.
