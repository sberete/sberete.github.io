# Crédits et licences

Ce dépôt contient le site de Salim Berete. La page `minishell.html` embarque, en plus du
site lui-même, un petit environnement Linux émulé dans le navigateur. Voici ce qu'il contient
et sous quelles licences.

## v86

Émulateur x86 écrit en JavaScript et WebAssembly, par Fabian Hemmer et les contributeurs de v86.
- Fichiers : `assets/v86/libv86.js`, `assets/v86/v86.wasm`, `assets/v86/seabios.bin`, `assets/v86/vgabios.bin`
- Licence : BSD 2-Clause
- Source : https://github.com/copy/v86
- Texte de licence : `assets/v86/LICENSE.v86` (BSD 2-Clause)
- Les BIOS (`seabios.bin`, `vgabios.bin`) proviennent du projet v86 : SeaBIOS, LGPL-3.0 — https://www.seabios.org/

## Linux et busybox (image de démarrage)

- Fichiers : `assets/v86/bzimage.bin` (noyau Linux 2.6.34) et `assets/v86/initrd.bin.gz`
  (image ext2 construite à partir de `root.bin` de l'image Buildroot publiée par v86)
- Origine des images : https://copy.sh/v86/images/ (dépôt https://github.com/copy/v86)
- Noyau Linux : GPL-2.0. Source correspondante : https://cdn.kernel.org/pub/linux/kernel/v2.6/linux-2.6.34.14.tar.xz
- busybox : GPL-2.0. Source : https://busybox.net/downloads/
- Buildroot (outils de construction de l'image) : GPL-2.0. Source : https://buildroot.org/downloads/

Ces composants sont redistribués tels quels, sans modification, à l'exception de l'ajout du
binaire `minishell` dans l'image de démarrage. Les sources complètes sont disponibles aux
adresses ci-dessus ; elles peuvent aussi être obtenues en écrivant à l'adresse de contact du site.

## minishell

Le binaire exécuté dans l'émulateur est compilé à partir du dépôt
https://github.com/sberete/minishell (code de Salim Berete), lié statiquement avec musl,
readline et ncurses. Aucune modification n'est apportée au dépôt d'origine.

- musl libc : MIT — https://musl.libc.org/
- GNU Readline : GPL-3.0 — https://tiswww.case.edu/php/chet/readline/rltop.html
- ncurses : X11 (MIT-like) — https://invisible-island.net/ncurses/

## Polices

Les polices utilisées par le site sont chargées depuis Google Fonts et suivent leurs licences
respectives (SIL Open Font License pour les familles concernées).
