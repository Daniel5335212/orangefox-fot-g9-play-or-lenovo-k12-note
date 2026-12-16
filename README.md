# OrangeFox para Moto G9 Play (guamp) — port não oficial

**Estado: experimental. Ainda não foi testado em nenhum aparelho.**

Aparelho alvo: XT2083-1. Base do código: OrangeFox fox_12.1.

## Descriptografia (experimental)
Feita para LineageOS 24.0 (Android 17), patch 2026-12-01, vendor 2022-09-01.
Em outra versao ou patch, nao use sem ajustar o BoardConfig.mk. Faca backup antes.
**Nao use Format Data nem Wipe.**

## Como compilar
Aba **Actions** → **Compilar OrangeFox (guamp)** → **Run workflow**.
A imagem sai em **Artifacts**, no fim da página da execução.

## Como testar (sem gravar nada)
Precisa de bootloader desbloqueado (desbloquear apaga os dados).

    adb reboot bootloader
    fastboot boot recovery.img

Teste toque, ADB, MTP e a leitura do /data. Se algo falhar:

    adb pull /tmp/recovery.log

## Créditos
A árvore de dispositivo foi adaptada de
[PitchBlackRecoveryProject/android_device_motorola_guamp-pbrp](https://github.com/PitchBlackRecoveryProject/android_device_motorola_guamp-pbrp)
(branch android-12.1). O kernel, os módulos, o firmware e os blobs pertencem aos respectivos donos.
