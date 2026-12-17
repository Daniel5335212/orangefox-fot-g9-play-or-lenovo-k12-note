# OrangeFox for Moto G9 Play (guamp) — unofficial port / port não oficial

[English](#english) · [Português](#português)

---

## English

**Status: experimental (test build).** Base: OrangeFox fox_12.1.

### Devices
| Device | Status |
|---|---|
| Moto G9 Play XT2083-1 | Tested |
| Other XT2083 variants | Untested |
| Lenovo K12 Note (guamp) | Untested |

The image ships the same five touchscreen modules that LineageOS 24.0 loads for guamp
(Himax x2, Ilitek, Chipone, Novatek). Having the drivers does not guarantee it works.

### What works
| Feature | Status |
|---|---|
| Boot (`fastboot boot`), display, touch, brightness | Works |
| ADB | Works |
| USB OTG | Works |
| MTP | Does not work |
| `/data` decryption (Android 17, password) | Works |
| Secondary user with pattern lock | Does not decrypt |
| Permanent install (flash) | Not tested |

Download: see **Releases**. USB OTG was checked on an earlier build.

### Decryption warning
Built for LineageOS 24.0 (Android 17), security patch 2026-12-01, vendor patch 2022-09-01.
Do not use it with another version or patch level without editing `BoardConfig.mk`: a mismatch
can leave `/data` unreadable. Back up first. **Do not use Format Data or Wipe.**

### How to test (nothing is written to the phone)
Requires an unlocked bootloader (unlocking erases all data).

    adb reboot bootloader
    fastboot boot recovery.img

If something fails: `adb pull /tmp/recovery.log` (it contains your serial number).

### How to build
**Actions** → **Compilar OrangeFox (guamp)** → **Run workflow**. The image is under **Artifacts**.

---

## Português

**Estado: experimental (versão de teste).** Base: OrangeFox fox_12.1.

### Aparelhos
| Aparelho | Situação |
|---|---|
| Moto G9 Play XT2083-1 | Testado |
| Outras variantes XT2083 | Não testadas |
| Lenovo K12 Note (guamp) | Não testado |

A imagem traz os mesmos cinco módulos de toque que o LineageOS 24.0 carrega no guamp
(2 Himax, Ilitek, Chipone, Novatek). Ter os drivers não garante que funcione.

### O que funciona
| Recurso | Situação |
|---|---|
| Iniciar (`fastboot boot`), tela, toque, brilho | Funciona |
| ADB | Funciona |
| USB OTG | Funciona |
| MTP | Não funciona |
| Descriptografia do `/data` (Android 17, senha) | Funciona |
| Usuário secundário com padrão | Não descriptografa |
| Instalação permanente (flash) | Não testada |

Download: veja **Releases**. O USB OTG foi verificado em uma versão anterior.

### Aviso sobre a descriptografia
Feita para LineageOS 24.0 (Android 17), patch 2026-12-01, vendor 2022-09-01.
Não use com outra versão ou patch sem editar o `BoardConfig.mk`: a diferença pode deixar o
`/data` ilegível. Faça backup antes. **Não use Format Data nem Wipe.**

### Como testar (nada é gravado no celular)
Precisa de bootloader desbloqueado (desbloquear apaga os dados).

    adb reboot bootloader
    fastboot boot recovery.img

Se algo falhar: `adb pull /tmp/recovery.log` (o log contém o número de série).

### Como compilar
**Actions** → **Compilar OrangeFox (guamp)** → **Run workflow**. A imagem sai em **Artifacts**.

---

## Credits / Créditos
Device tree adapted from / Árvore adaptada de
[PitchBlackRecoveryProject/android_device_motorola_guamp-pbrp](https://github.com/PitchBlackRecoveryProject/android_device_motorola_guamp-pbrp)
(android-12.1). Kernel, modules, firmware and blobs belong to their owners /
pertencem aos respectivos donos.
