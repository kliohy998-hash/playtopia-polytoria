# PlayTopia — tentativa de APK Android a partir do Polytoria

Cópia de trabalho baseada no Polytoria real (`Polytoria/polytoria-game`),
branch `playtopia-android` deste fork. O código continua sob a licença
MPL-2.0 do projeto original: veja `LICENSE` e os avisos em `Polytoria/licenses/`.
Nada aqui remove esses avisos.

## O que mudou nesta cópia (só o necessário para o APK de teste)

- `Polytoria/project.godot`: nome visível do projeto `PlayTopia`, versão `1.0.0`.
- `Polytoria/export_presets.cfg.template` (presets Android 8 e 9):
  - `package/name="PlayTopia"`
  - `package/unique_name="com.playtopia.client"` (pacote próprio; não é o pacote da marca Polytoria)
  - `version/name="1.0.0"`, `version/code=1`
  - `gradle_build/min_sdk="24"`, `gradle_build/target_sdk="35"`
  - continua só `arm64-v8a` (o Galaxy A32 é arm64)
- Ícones em `Polytoria/assets/textures/logo/client/*.png` e `Polytoria/icon.svg`
  substituídos por um desenho simples próprio (quadrado arredondado azul-marinho
  com triângulo de "play" branco), para o logo/marca Polytoria não aparecer como
  identidade do PlayTopia no ícone do app. O arquivo `mac.icns` (só macOS)
  não foi usado pelo build Android e ficou como está no original.
- `.github/workflows/playtopia-android.yml`: roda no GitHub Actions com
  Godot 4.7.0 .NET + export templates 4.7.0, .NET 10, JDK 17 e Android SDK,
  gera um keystore de debug temporário só dentro do runner e exporta o preset
  "Client Android APK". Nenhum keystore é commitado.

## Limites honestos desta tentativa

- Isto é o **cliente multiplayer** do Polytoria renomeado: mundos rodam num
  servidor/conta (fluxo online do projeto), não é um jogo offline sozinho.
- Textos dentro do jogo/servidor que citam o serviço original podem continuar
  aparecendo; a identidade PlayTopia aqui é nome do projeto, nome do pacote
  Android, nome visível do APK e ícone.
- O APK de teste é assinado com chave de debug temporária: serve para instalar
  e testar no celular com um adulto por perto, não para publicar na Play Store.
- Gerar o APK não prova que abre no Galaxy A32: instalar/abrir no aparelho
  continua sendo o teste final.
