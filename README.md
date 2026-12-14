# Harvest Invest

App Android pessoal para controlar dividendos de ações e FIIs. Funciona sem servidor: os dados ficam no celular.

- Página de download e atualizações: https://jhoonoliveira.github.io/harvest-invest/
- Cada alteração em `index.html` gera uma versão nova automaticamente (aba Actions). O app instalado baixa sozinho.
- Notificações locais de proventos: uma por dia de pagamento confirmado, às 07h, agrupando dividendos, JCP e rendimentos de todas as carteiras (projetados não entram). Exige o plugin `@capacitor/local-notifications` no APK; o ícone da notificação é a silhueta da logo, levada ao APK pelo plugin local `plugins/aporto-notif-icon`; mudanças nativas pedem subir `nativo.txt` e instalar o APK novo uma vez.
- Os secrets `CHAVE_BASE64` e `SENHA_CHAVE` (Settings > Secrets and variables > Actions) assinam o APK. Guarde a chave: sem ela não dá para atualizar o app instalado.

Este repositório não contém nenhum dado de investimentos.
