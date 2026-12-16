# Sakuga Engine Studio

Aplicação responsiva em português para organizar uma produção de anime: visão do projeto, quadro de cortes, episódios, storyboard/animatic, biblioteca de ativos aprovados, equipe, áudio e mapa do pipeline. O projeto inclui uma casca Android baseada em Capacitor para gerar um APK localmente.

## Iniciar e testar sem pagar

Requisitos: Node.js 22+ e npm.

```bash
npm ci
npm run dev
```

Abra o endereço que o Vite mostrar. O dashboard funciona localmente; os cortes criados são persistidos no armazenamento local do dispositivo/navegador.

## Gerar APK de depuração

A estrutura Android está em `android/`. Para compilar um APK localmente, instale gratuitamente o Android Studio (com Android SDK) e um JDK compatível com o Gradle do projeto. Depois:

```bash
npm ci
npm run cap:sync
cd android
./gradlew assembleDebug
```

No Windows, use `gradlew.bat assembleDebug`. O APK de depuração será criado em:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```

Também é possível abrir o projeto nativo com `npm run android:open` e compilar pelo Android Studio. Para distribuir na Play Store, será necessário criar uma assinatura de release e configurar os metadados de publicação.

## Funcionalidades locais desta versão

- Cortes: criar, arrastar entre etapas, editar responsável, prazo, prioridade, duração, plano e notas; estado salvo localmente.
- Storyboard: adicionar quadros, desenhar sobre os painéis com toque/mouse, navegar e reproduzir uma prévia temporizada; quadros e traços são salvos localmente.
- Ativos: importar imagens pequenas para a biblioteca local.
- Áudio: importar faixas pequenas, reproduzir e remover; arquivos permanecem no armazenamento local do navegador/dispositivo.
- Backup: exportar o projeto e seus dados locais em JSON pela ação “Exportar relatório”.
- APK: cada push nesta branch dispara o workflow do GitHub Actions. Ao concluir, o `app-debug.apk` fica anexado à versão correspondente em **GitHub → Releases** e também como artifact temporário em **Actions → Build Android APK**.

## Limites importantes

A edição de cortes, storyboard, importação de ativos/áudio e backup funcionam localmente. Isto ainda não é um serviço de produção multiusuário: sync entre pessoas, contas/permissões, criptografia ponta a ponta gerenciada, renderização/exportação de vídeo, mixagem multipista, marcação de lip-sync e modelos de IA ainda exigem implementação própria. Nenhum serviço pago ou chave de API é usado nesta versão.

A proposta de IA é deliberadamente assistiva: sugestões (por exemplo, in-betweens e cores) sempre exigem revisão humana. Qualquer integração futura deve usar material licenciado ou de domínio público; não há botão de geração automática de episódios.
