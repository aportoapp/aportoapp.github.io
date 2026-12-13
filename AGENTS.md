# Aportô — regras para assistentes de desenvolvimento

Este repositório (`aportoapp/aportoapp.github.io`, branch `main`) é desenvolvido pelo Jhoonatas com **dois assistentes**: Claude Code e Muse. A última alteração pode ter sido feita pelo outro assistente, e não por você.

## Regra principal: sempre olhar antes de mexer

Antes de alterar qualquer arquivo:

1. Busque a versão mais recente da branch `main` no GitHub (`git fetch` / `git pull`, ou o equivalente na sua interface).
2. Veja os últimos commits e o que mudou desde a sua última sessão.
3. Trabalhe em cima dessa versão mais recente. Nunca sobrescreva, reverta ou apague alterações que você não fez sem o Jhoonatas pedir explicitamente.
4. Se houver divergência ou conflito entre a sua cópia e a `main`, pare e avise o Jhoonatas antes de continuar.
5. Antes de publicar (commit/push), confira de novo se a `main` não mudou enquanto você trabalhava.

Outras regras de coordenação:

- Um assistente de cada vez mexendo no mesmo arquivo ou na mesma funcionalidade.
- Mensagens de commit claras e descritivas, para o outro assistente entender o que mudou só de ler o histórico.
- Não presuma que o estado que você lembra da conversa anterior ainda é o estado atual do código: confira no repositório.

## Contexto rápido do projeto

- App Android pessoal de controle de dividendos/proventos (ações e FIIs), feito com Capacitor. O nome visível é **Aportô**; "Control Finance" / "HarvestInvest" aparecem só internamente.
- `index.html` concentra a interface e a lógica; `src/plugins-entry.js` expõe os plugins Capacitor em `window.HVN`; `android-src/MainActivity.java` é copiado para o projeto Android gerado.
- Todo push na `main` dispara o workflow `.github/workflows/gerar-app.yml`, que compila e assina o APK, publica a release e atualiza o GitHub Pages. Ou seja: publicar na `main` gera uma versão nova do app.
- `nativo.txt` é o marcador de versão nativa: aumente o número quando uma mudança exigir instalar um APK novo (por exemplo, ao adicionar um plugin nativo). Mudanças só de web/JS não precisam aumentar.
