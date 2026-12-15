# MUGVERSE Android

Repositório do aplicativo MUGVERSE para Android.

## Baixar o APK
A cada atualização na branch `main`, o GitHub Actions compila o aplicativo e publica um APK de teste em **Releases**:
https://github.com/darkjoker6991-ops/MUGVERSE-Android/releases

Também é possível baixar o artefato temporário na execução do workflow **Build MUGVERSE Android APK**.

## Código-fonte
O pacote-fonte completo está em `MUGVERSE_Android_Sources_v0.9.zip`. O workflow extrai esse pacote e compila o app com Capacitor, Android SDK e Gradle.

## Observações
O APK gerado é de depuração, destinado a instalação e testes diretos no Android. Não é uma versão assinada para publicação na Play Store. Recursos que ainda dependem de backend/implementação nativa estão documentados no README interno do pacote-fonte.
