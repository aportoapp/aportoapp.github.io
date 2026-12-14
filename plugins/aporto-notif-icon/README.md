# aporto-notif-icon

Plugin local do Capacitor que só carrega um recurso Android:
`android/src/main/res/drawable/ic_stat_aporto.xml`, a silhueta branca da
logo do Aportô (mesmo desenho de `icon-foreground.svg`).

Ele existe porque o ícone pequeno das notificações precisa ser um
*drawable* dentro do APK, e o projeto Android é gerado pelo workflow a
cada build — sem este plugin, o Android usa o ícone padrão "i"
(`ic_dialog_info`).

O `capacitor.config.json` aponta `LocalNotifications.smallIcon` para
`ic_stat_aporto` e o `iconColor` tinge a silhueta de verde.
