# packages_apps_Titanium

Titanium Browser prebuilt para sapphire (SM6225 / LOS 23.2).

Diferencial em relacao ao Brave: o APK NAO fica versionado (~324 MB). O `download.sh` busca o APK sob demanda usando a versao em `version.env`.

| Arquivo | Funcao |
|---|---|
| `version.env` | versao + URL do APK |
| `download.sh` | baixa `Titanium.apk` se ausente (idempotente) |
| `Android.bp` | modulo `android_app_import` `Titanium` |
| `.gitattributes` | prepara `*.apk` para Git LFS se quiser versionar depois |

Uso: clone em `device/xiaomi/sapphire/prebuilt/titanium`, rode `bash download.sh` e adicione `PRODUCT_PACKAGES += Titanium` ao `device.mk` da DT.
