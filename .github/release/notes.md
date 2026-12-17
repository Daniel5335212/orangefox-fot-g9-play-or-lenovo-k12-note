## EN
**Test build (beta), unofficial.** Tested only on Moto G9 Play XT2083-1 with LineageOS 24.0
(Android 17, security patch 2026-12-01, vendor 2022-09-01).

Works: boot, touch, ADB, `/data` decryption with password.
Does not work: MTP, secondary user with pattern lock. Permanent install (flash) is untested.

Use only `fastboot boot OrangeFox-R12.0-guamp-beta1.img`. With another Android version or
security patch, do not use it: `/data` may become unreadable. Back up first. No Wipe / Format Data.

## PT
**Versão de teste (beta), não oficial.** Testada apenas no Moto G9 Play XT2083-1 com LineageOS 24.0
(Android 17, patch 2026-12-01, vendor 2022-09-01).

Funciona: iniciar, toque, ADB, descriptografia do `/data` com senha.
Não funciona: MTP, usuário secundário com padrão. Instalação permanente (flash) não testada.

Use apenas `fastboot boot OrangeFox-R12.0-guamp-beta1.img`. Com outra versão do Android ou outro
patch, não use: o `/data` pode ficar ilegível. Faça backup. Não use Wipe nem Format Data.
