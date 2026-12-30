# Angelo Aprende — arquivos para gerar o APK

Este pacote prepara o app web **Angelo Aprende** para virar um APK Android,
usando Capacitor (um empacotador que abre o app web dentro de um app Android)
+ GitHub Actions (que faz o build do APK na nuvem, sem precisar instalar o
Android Studio no seu computador).

> Importante, com honestidade: o APK **não** sai pronto daqui.
> O que está pronto aqui é o projeto, já com o link público do app.
> O build do APK acontece no GitHub.

## O que já foi feito

- O bloqueio de publicação foi resolvido (imagens da categoria Corpo trocadas).
- O link público foi gerado em 2026-12-30 e **já está colocado** em
  `capacitor.config.ts`:
  `https://muse.ai/s/assistente-de-leitura-e-fala-bxq7akxf34vxyxr/TTXzRpmw9D2VMKqnXUBFP9iKCcHpI7sqSENQJOxFO54`

## Passo a passo — o que falta

### 1. Subir no GitHub
Crie um repositório no GitHub (ex.: `angelo-aprende-apk`) e suba todos os
arquivos desta pasta. No Muse, primeiro escolha quais repositórios eu posso
acessar — sua conta do GitHub já está conectada, falta só essa seleção.

### 2. Gerar o APK
No GitHub, abra a aba **Actions**, rode o workflow **Build APK** e, quando
terminar, baixe o arquivo `angelo-aprende-apk` em **Artifacts**.
Esse é um APK de debug — serve para instalar e testar no celular.
Para publicar na Play Store seria preciso gerar um APK assinado (release),
que é um passo à parte.

## O que o APK vai fazer — e o que não vai

- Vai abrir o Angelo Aprende em tela cheia, com ícone próprio.
- Precisa de internet, porque o app continua hospedado na web.
- O progresso (estrelas) continua salvo no app web, não no celular.
- Não funciona offline.
