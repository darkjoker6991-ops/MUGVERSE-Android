# MUGVERSE Android

Repositório do aplicativo MUGVERSE para Android.

## APK de instalação
Após a compilação bem-sucedida, o arquivo estará disponível em:
https://github.com/darkjoker6991-ops/MUGVERSE-Android/releases

O workflow **Build MUGVERSE Android APK** também salva o APK como artefato temporário na execução do GitHub Actions.

## Código-fonte
O código do aplicativo está empacotado em `MUGVERSE_Android_Sources_v0.9.tar.xz`. O workflow extrai o pacote e compila o app usando Capacitor, Android SDK e Gradle.

## Sobre esta versão
O APK do workflow é uma versão debug para instalação e testes no Android, não uma versão assinada para a Play Store. Compartilhamento de tela Android nativo, chamadas de mídia completas e backend de produção ainda exigem desenvolvimento e validação adicionais.