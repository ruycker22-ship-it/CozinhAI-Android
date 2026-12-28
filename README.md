# CozinhAI para Android

Aplicativo que importa receitas de links (YouTube, Instagram, TikTok e sites) ou de texto, organiza com IA e guarda tudo no seu celular. Receitas em outros idiomas são traduzidas para português do Brasil.

## Download

Baixe o APK mais recente em [**Releases**](../../releases/latest).

## Instalação

1. Baixe o arquivo `CozinhAI-v1.0.0.apk` no celular.
2. Abra o arquivo. Se o Android pedir, permita a instalação de apps desta fonte.
3. Instale e abra o CozinhAI.

Requer Android com internet.

## Para usar a IA: cadastre sua chave da OpenAI

A chave só é necessária para a análise com IA. Sem ela, você ainda cria, busca e organiza suas receitas normalmente.

A análise com IA usa a **sua** chave da OpenAI, e o custo vai para a sua conta.

1. Crie uma chave em https://platform.openai.com/api-keys (a conta precisa ter créditos).
2. No app, toque na engrenagem da tela inicial, cole a chave (`sk-...`) e toque em **Salvar chave**.

A chave fica guardada só no seu aparelho. Ela é enviada ao servidor apenas durante cada análise, para chamar a OpenAI, e não é armazenada.

## Observações

- Suas receitas ficam no próprio aparelho. Desinstalar o app apaga tudo, pois não há backup.
- O servidor de análise está num plano gratuito e pode levar alguns segundos para "acordar" na primeira análise.
- Em vídeos sem transcrição, o resultado pode ser menos completo.

## Verificação

SHA-256 do APK: veja `CozinhAI-v1.0.0.sha256.txt` na release.
