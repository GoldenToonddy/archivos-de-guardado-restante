GoldenToonddy@fedora:~$ chmod +x ~/windows7-xfce-sonidos.sh
~/windows7-xfce-sonidos.sh
Deteniendo el observador anterior para evitar que siga ralentizando XFCE...

Instalando el tema desde: /home/GoldenToonddy/.sounds/win7_audios
Eventos GTK, FreeDesktop y eventos complementarios:
  [OK] dialog-error                 <- Windows Critical Stop.wav
  [OK] dialog-warning               <- Windows Exclamation.wav
  [OK] dialog-information           <- Windows Balloon.wav
  [OK] dialog-question              <- Windows User Account Control.wav
  [OK] dialog-ok                    <- Windows Ding.wav
  [OK] dialog-cancel                <- Windows Pop-up Blocked.wav
  [OK] notebook-tab-changed         <- Windows Navigation Start.wav
  [OK] item-selected                <- Windows Menu Command.wav
  [OK] link-pressed                 <- Windows Navigation Start.wav
  [OK] button-pressed               <- Windows Menu Command.wav
  [OK] menu-click                   <- Windows Menu Command.wav
  [OK] button-toggle-on             <- Windows Menu Command.wav
  [OK] button-toggle-off            <- Windows Menu Command.wav
  [OK] menu-popup                   <- Windows Navigation Start.wav
  [OK] menu-popdown                 <- Windows Menu Command.wav
  [OK] menu-replace                 <- Windows Navigation Start.wav
  [OK] tooltip-popup                <- Windows Information Bar.wav
  [OK] window-maximized             <- Windows Restore.wav
  [OK] window-unmaximized           <- Windows Restore.wav
  [OK] device-added                 <- Windows Hardware Insert.wav
  [OK] device-removed               <- Windows Hardware Remove.wav
  [OK] network-connectivity-error   <- Windows Hardware Fail.wav
  [OK] network-connectivity-lost    <- Windows Hardware Fail.wav
  [OK] phone-incoming-call          <- Windows Ringin.wav
  [OK] phone-outgoing-busy          <- Windows Ringout.wav
  [OK] service-login                <- Windows Logon Sound.wav
  [OK] service-logout               <- Windows Logoff Sound.wav
  [OK] desktop-login                <- Windows Logon Sound.wav
  [OK] desktop-logout               <- Windows Logoff Sound.wav
  [OK] trash-empty                  <- Windows Recycle.wav
  [OK] message-new-instant          <- Windows Feed Discovered.wav
  [OK] complete                     <- Windows Print complete.wav
  [OK] print-complete               <- Windows Print complete.wav
  [OK] software-update-urgent       <- Windows Critical Stop.wav
  [OK] software-update-available    <- Windows Information Bar.wav
  [OK] suspend-error                <- Windows Hardware Fail.wav
  [OK] speech-recognition-on        <- Speech On.wav
  [OK] speech-recognition-off       <- Speech Off.wav
  [OK] speech-recognition-sleep     <- Speech Sleep.wav
  [OK] speech-disambiguation        <- Speech Disambiguation.wav
  [OK] speech-misrecognition        <- Speech Misrecognition.wav
  [OK] infrared-begin               <- ir_begin.wav
  [OK] infrared-intermediate        <- ir_inter.wav
  [OK] infrared-end                 <- ir_end.wav

Recuperando la base estable de eventos de Windows 7 XFCE...

Instalación ligera completada.
  Sonidos GTK: 44 mapeados, 0 no encontrados.
  Agente: /home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/windows7-sound-agent.py
  Inicio automático: /home/GoldenToonddy/.config/autostart/windows7-xfce-sound-agent.desktop
  Feedback GTK/libcanberra: activado para menús, selección y botones; tooltip-popdown y sonidos de liberación quedan silenciados.
  Reproducción: multicanal; cada evento inicia inmediatamente y puede solaparse con sonidos aún activos.
  Observadores: X11 (ventanas reales; menús/panel excluidos), D-Bus (notificaciones y vaciado Nemo/Thunar), USB físico y navegación por títulos de carpetas.
  Registro detallado: /home/GoldenToonddy/.cache/windows7-xfce-sound-agent.log (usa --logs, --follow-log o --diagnose).
  Versión instalada: logtrace-2026-12-17.13 (comprueba con: /home/GoldenToonddy/windows7-xfce-sonidos.sh --version).
  Errores de arranque Python también se guardan en: /home/GoldenToonddy/.cache/windows7-xfce-sound-agent.log
  Sonidos rápidos: minimizar y restaurar lanzan sus tonos sin cortarse ni esperar a que termine el anterior.
  Menús/panel usan GTK/libcanberra (sin sonido doble de pulsar/soltar); Nemo/Thunar usan sus llamadas D-Bus EmptyTrash.
  No se instalaron paquetes ni se usó sudo.

Para detener temporalmente: python3 '/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/windows7-sound-agent.py' --stop
Para desinstalar y restaurar la configuración previa: bash '/home/GoldenToonddy/windows7-xfce-sonidos.sh' --uninstall
GoldenToonddy@fedora:~$ ~/windows7-xfce-sonidos.sh --version
Script Windows 7 XFCE: logtrace-2026-12-17.13
Ruta ejecutada: /home/GoldenToonddy/windows7-xfce-sonidos.sh
AGENT_BUILD = "logtrace-2026-12-17.13"
GoldenToonddy@fedora:~$ ~/windows7-xfce-sonidos.sh --clear-log
~/windows7-xfce-sonidos.sh --follow-log
Registro vaciado: /home/GoldenToonddy/.cache/windows7-xfce-sound-agent.log
Siguiendo el registro: /home/GoldenToonddy/.cache/windows7-xfce-sound-agent.log
2026-12-17T19:18:26.999-04:00 [000118] X11 window-state source=WM_STATE-header id=0x3e00329 raw='WM_STATE(WM_STATE):'
2026-12-17T19:18:27.001-04:00 [000119] X11 window-state source=WM_STATE-value id=0x3e00329 iconic=True raw='window state: Iconic'
2026-12-17T19:18:27.000-04:00 [000120] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:18:27.000-04:00 [000121] X11 window-state source=WM_STATE-header id=0x3e07045 raw='WM_STATE(WM_STATE):'
2026-12-17T19:18:27.001-04:00 [000122] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3e00329; window state: Iconic' count=1
2026-12-17T19:18:27.000-04:00 [000123] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:27.002-04:00 [000124] X11 active-window-change old='0x3e07045' new='0x3600005' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:27.002-04:00 [000125] X11 window-state source=WM_STATE-value id=0x3e07045 iconic=True raw='window state: Iconic'
2026-12-17T19:18:27.005-04:00 [000126] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=2
2026-12-17T19:18:27.006-04:00 [000127] QUEUE enqueued event='window-minimized' generation=2 window_id='0x3e00329' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:18:27.006-04:00 [000128] X11 window-state auxiliary id=0x3e00329 raw='icon window: 0x0'
2026-12-17T19:18:27.006-04:00 [000129] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=True maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_HIDDEN'
2026-12-17T19:18:27.005-04:00 [000130] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:18:27.006-04:00 [000131] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=88373 latency_ms=4.9 generation=2 window_id='0x3e00329' active_players=1 overlap=allowed
2026-12-17T19:18:27.006-04:00 [000132] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3e07045; window state: Iconic' count=2
2026-12-17T19:18:27.007-04:00 [000133] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=3
2026-12-17T19:18:27.007-04:00 [000134] QUEUE enqueued event='window-minimized' generation=3 window_id='0x3e07045' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:18:27.007-04:00 [000135] X11 window-state auxiliary id=0x3e07045 raw='icon window: 0x0'
2026-12-17T19:18:27.007-04:00 [000136] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=True maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_HIDDEN'
2026-12-17T19:18:27.007-04:00 [000137] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=True maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_HIDDEN'
2026-12-17T19:18:27.008-04:00 [000138] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=88374 latency_ms=1.8 generation=3 window_id='0x3e07045' active_players=2 overlap=allowed
2026-12-17T19:18:27.453-04:00 [000139] X11 window-state source=WM_STATE-header id=0x3e00329 raw='WM_STATE(WM_STATE):'
2026-12-17T19:18:27.453-04:00 [000140] X11 window-state source=WM_STATE-value id=0x3e00329 iconic=False raw='window state: Normal'
2026-12-17T19:18:27.453-04:00 [000141] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3e00329; window state: Normal' count=1
2026-12-17T19:18:27.453-04:00 [000142] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=4
2026-12-17T19:18:27.453-04:00 [000143] QUEUE enqueued event='window-unminimized' generation=4 window_id='0x3e00329' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:18:27.454-04:00 [000144] X11 window-state auxiliary id=0x3e00329 raw='icon window: 0x0'
2026-12-17T19:18:27.455-04:00 [000145] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=88389 latency_ms=1.7 generation=4 window_id='0x3e00329' active_players=3 overlap=allowed
2026-12-17T19:18:27.456-04:00 [000146] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:18:27.456-04:00 [000147] X11 window-state source=WM_STATE-header id=0x3e07045 raw='WM_STATE(WM_STATE):'
2026-12-17T19:18:27.457-04:00 [000148] X11 window-state source=WM_STATE-value id=0x3e07045 iconic=False raw='window state: Normal'
2026-12-17T19:18:27.457-04:00 [000149] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3e07045; window state: Normal' count=2
2026-12-17T19:18:27.458-04:00 [000150] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=5
2026-12-17T19:18:27.458-04:00 [000151] QUEUE enqueued event='window-unminimized' generation=5 window_id='0x3e07045' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:18:27.458-04:00 [000152] X11 window-state auxiliary id=0x3e07045 raw='icon window: 0x0'
2026-12-17T19:18:27.460-04:00 [000153] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:18:27.460-04:00 [000154] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=88390 latency_ms=3.0 generation=5 window_id='0x3e07045' active_players=4 overlap=allowed
2026-12-17T19:18:27.467-04:00 [000155] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:18:27.467-04:00 [000156] X11 active-window-change old='0x3600005' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:27.500-04:00 [000157] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:18:27.502-04:00 [000158] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e00329, 0x0
2026-12-17T19:18:27.503-04:00 [000159] X11 active-window-change old='0x0' new='0x3e00329' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:27.507-04:00 [000160] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:27.512-04:00 [000161] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:18:27.513-04:00 [000162] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:18:27.513-04:00 [000163] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:27.512-04:00 [000164] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:18:27.514-04:00 [000165] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:18:27.514-04:00 [000166] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:18:27.514-04:00 [000167] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:18:27.514-04:00 [000168] X11 active-window-change old='0x3e00329' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:27.514-04:00 [000169] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:18:27.514-04:00 [000170] X11 active-window-change old='0x0' new='0x3e07045' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:27.515-04:00 [000171] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:18:27.515-04:00 [000172] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:18:27.515-04:00 [000173] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:18:27.515-04:00 [000174] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:18:27.817-04:00 [000175] PLAYBACK finished event='window-minimized' pid=88373 exit_code=0 playback_total_ms=815.9 generation=2 window_id='0x3e00329'
2026-12-17T19:18:27.817-04:00 [000176] PLAYBACK finished event='window-minimized' pid=88374 exit_code=0 playback_total_ms=811.5 generation=3 window_id='0x3e07045'
2026-12-17T19:18:28.035-04:00 [000177] X11 window-state source=WM_STATE-header id=0x3e07045 raw='WM_STATE(WM_STATE):'
2026-12-17T19:18:28.035-04:00 [000178] X11 window-state source=WM_STATE-value id=0x3e07045 iconic=True raw='window state: Iconic'
2026-12-17T19:18:28.035-04:00 [000179] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3e07045; window state: Iconic' count=3
2026-12-17T19:18:28.035-04:00 [000180] X11 window-state source=WM_STATE-header id=0x3e00329 raw='WM_STATE(WM_STATE):'
2026-12-17T19:18:28.036-04:00 [000181] X11 window-state source=WM_STATE-value id=0x3e00329 iconic=True raw='window state: Iconic'
2026-12-17T19:18:28.036-04:00 [000182] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3e00329; window state: Iconic' count=4
2026-12-17T19:18:28.036-04:00 [000183] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=6
2026-12-17T19:18:28.037-04:00 [000184] QUEUE enqueued event='window-minimized' generation=6 window_id='0x3e07045' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:18:28.037-04:00 [000185] X11 window-state auxiliary id=0x3e07045 raw='icon window: 0x0'
2026-12-17T19:18:28.037-04:00 [000186] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=True maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_HIDDEN, _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:28.037-04:00 [000187] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=7
2026-12-17T19:18:28.037-04:00 [000188] QUEUE enqueued event='window-minimized' generation=7 window_id='0x3e00329' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:18:28.037-04:00 [000189] X11 window-state auxiliary id=0x3e00329 raw='icon window: 0x0'
2026-12-17T19:18:28.038-04:00 [000190] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=True maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_HIDDEN'
2026-12-17T19:18:28.036-04:00 [000191] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=88399 latency_ms=0.9 generation=6 window_id='0x3e07045' active_players=3 overlap=allowed
2026-12-17T19:18:28.039-04:00 [000192] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=88400 latency_ms=2.6 generation=7 window_id='0x3e00329' active_players=4 overlap=allowed
2026-12-17T19:18:28.048-04:00 [000193] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=True maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_HIDDEN'
2026-12-17T19:18:28.050-04:00 [000194] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:18:28.051-04:00 [000195] X11 active-window-change old='0x3e07045' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:28.084-04:00 [000196] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:28.087-04:00 [000197] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:18:28.087-04:00 [000198] X11 active-window-change old='0x0' new='0x3600005' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:28.469-04:00 [000199] PLAYBACK finished event='window-unminimized' pid=88389 exit_code=0 playback_total_ms=1015.4 generation=4 window_id='0x3e00329'
2026-12-17T19:18:28.469-04:00 [000200] PLAYBACK finished event='window-unminimized' pid=88390 exit_code=0 playback_total_ms=1011.6 generation=5 window_id='0x3e07045'
2026-12-17T19:18:28.715-04:00 [000201] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e00329, 0x0
2026-12-17T19:18:28.716-04:00 [000202] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:18:28.717-04:00 [000203] X11 window-state source=WM_STATE-header id=0x3e00329 raw='WM_STATE(WM_STATE):'
2026-12-17T19:18:28.718-04:00 [000204] X11 window-state source=WM_STATE-value id=0x3e00329 iconic=False raw='window state: Normal'
2026-12-17T19:18:28.717-04:00 [000205] X11 active-window-change old='0x3600005' new='0x3e00329' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:28.722-04:00 [000206] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e00329, 0x0
2026-12-17T19:18:28.721-04:00 [000207] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3e00329; window state: Normal' count=3
2026-12-17T19:18:28.723-04:00 [000208] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=8
2026-12-17T19:18:28.723-04:00 [000209] QUEUE enqueued event='window-unminimized' generation=8 window_id='0x3e00329' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:18:28.723-04:00 [000210] X11 window-state auxiliary id=0x3e00329 raw='icon window: 0x0'
2026-12-17T19:18:28.723-04:00 [000211] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:28.723-04:00 [000212] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:28.724-04:00 [000213] X11 window-state source=WM_STATE-header id=0x3e07045 raw='WM_STATE(WM_STATE):'
2026-12-17T19:18:28.725-04:00 [000214] X11 window-state source=WM_STATE-value id=0x3e07045 iconic=False raw='window state: Normal'
2026-12-17T19:18:28.725-04:00 [000215] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=88409 latency_ms=3.9 generation=8 window_id='0x3e00329' active_players=3 overlap=allowed
2026-12-17T19:18:28.727-04:00 [000216] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3e07045; window state: Normal' count=4
2026-12-17T19:18:28.740-04:00 [000217] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=9
2026-12-17T19:18:28.740-04:00 [000218] QUEUE enqueued event='window-unminimized' generation=9 window_id='0x3e07045' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:18:28.740-04:00 [000219] X11 window-state auxiliary id=0x3e07045 raw='icon window: 0x0'
2026-12-17T19:18:28.740-04:00 [000220] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:18:28.740-04:00 [000221] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:28.741-04:00 [000222] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:18:28.739-04:00 [000223] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:18:28.744-04:00 [000224] X11 active-window-change old='0x3e00329' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:28.744-04:00 [000225] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:18:28.744-04:00 [000226] X11 active-window-change old='0x0' new='0x3e07045' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:28.746-04:00 [000227] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=88412 latency_ms=19.3 generation=9 window_id='0x3e07045' active_players=4 overlap=allowed
2026-12-17T19:18:28.847-04:00 [000228] PLAYBACK finished event='window-minimized' pid=88400 exit_code=0 playback_total_ms=810.9 generation=7 window_id='0x3e00329'
2026-12-17T19:18:28.874-04:00 [000229] PLAYBACK finished event='window-minimized' pid=88399 exit_code=0 playback_total_ms=838.2 generation=6 window_id='0x3e07045'
2026-12-17T19:18:29.684-04:00 [000230] PLAYBACK finished event='window-unminimized' pid=88409 exit_code=0 playback_total_ms=963.1 generation=8 window_id='0x3e00329'
2026-12-17T19:18:29.684-04:00 [000231] PLAYBACK finished event='window-unminimized' pid=88412 exit_code=0 playback_total_ms=957.6 generation=9 window_id='0x3e07045'
2026-12-17T19:18:29.748-04:00 [000232] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:29.749-04:00 [000233] X11 window-state source=WM_STATE-header id=0x3e00329 raw='WM_STATE(WM_STATE):'
2026-12-17T19:18:29.749-04:00 [000234] X11 window-state source=WM_STATE-value id=0x3e00329 iconic=True raw='window state: Iconic'
2026-12-17T19:18:29.750-04:00 [000235] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3e00329; window state: Iconic' count=5
2026-12-17T19:18:29.749-04:00 [000236] X11 window-state source=WM_STATE-header id=0x3e07045 raw='WM_STATE(WM_STATE):'
2026-12-17T19:18:29.750-04:00 [000237] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:18:29.751-04:00 [000238] X11 active-window-change old='0x3e07045' new='0x3600005' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:29.751-04:00 [000239] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:18:29.751-04:00 [000240] X11 window-state source=WM_STATE-value id=0x3e07045 iconic=True raw='window state: Iconic'
2026-12-17T19:18:29.753-04:00 [000241] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3e07045; window state: Iconic' count=6
2026-12-17T19:18:29.753-04:00 [000242] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=11
2026-12-17T19:18:29.750-04:00 [000243] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=10
2026-12-17T19:18:29.753-04:00 [000244] QUEUE enqueued event='window-minimized' generation=10 window_id='0x3e00329' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:18:29.753-04:00 [000245] X11 window-state auxiliary id=0x3e00329 raw='icon window: 0x0'
2026-12-17T19:18:29.754-04:00 [000246] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=True maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_HIDDEN'
2026-12-17T19:18:29.752-04:00 [000247] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=88449 latency_ms=2.8 generation=10 window_id='0x3e00329' active_players=1 overlap=allowed
2026-12-17T19:18:29.753-04:00 [000248] QUEUE enqueued event='window-minimized' generation=11 window_id='0x3e07045' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:18:29.754-04:00 [000249] X11 window-state auxiliary id=0x3e07045 raw='icon window: 0x0'
2026-12-17T19:18:29.754-04:00 [000250] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=True maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_HIDDEN'
2026-12-17T19:18:29.754-04:00 [000251] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=True maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_HIDDEN'
2026-12-17T19:18:29.755-04:00 [000252] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=88450 latency_ms=2.3 generation=11 window_id='0x3e07045' active_players=2 overlap=allowed
2026-12-17T19:18:30.209-04:00 [000253] X11 window-state source=WM_STATE-header id=0x3e07045 raw='WM_STATE(WM_STATE):'
2026-12-17T19:18:30.209-04:00 [000254] X11 window-state source=WM_STATE-value id=0x3e07045 iconic=False raw='window state: Normal'
2026-12-17T19:18:30.209-04:00 [000255] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:18:30.209-04:00 [000256] X11 window-state source=WM_STATE-header id=0x3e00329 raw='WM_STATE(WM_STATE):'
2026-12-17T19:18:30.210-04:00 [000257] X11 window-state source=WM_STATE-value id=0x3e00329 iconic=False raw='window state: Normal'
2026-12-17T19:18:30.210-04:00 [000258] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3e00329; window state: Normal' count=6
2026-12-17T19:18:30.210-04:00 [000259] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3e07045; window state: Normal' count=5
2026-12-17T19:18:30.211-04:00 [000260] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=12
2026-12-17T19:18:30.211-04:00 [000261] QUEUE enqueued event='window-unminimized' generation=12 window_id='0x3e07045' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:18:30.211-04:00 [000262] X11 window-state auxiliary id=0x3e07045 raw='icon window: 0x0'
2026-12-17T19:18:30.211-04:00 [000263] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=13
2026-12-17T19:18:30.211-04:00 [000264] QUEUE enqueued event='window-unminimized' generation=13 window_id='0x3e00329' pending=2 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:18:30.211-04:00 [000265] X11 window-state auxiliary id=0x3e00329 raw='icon window: 0x0'
2026-12-17T19:18:30.212-04:00 [000266] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=88466 latency_ms=1.8 generation=12 window_id='0x3e07045' active_players=3 overlap=allowed
2026-12-17T19:18:30.213-04:00 [000267] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=88467 latency_ms=3.1 generation=13 window_id='0x3e00329' active_players=4 overlap=allowed
2026-12-17T19:18:30.233-04:00 [000268] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e00329, 0x0
2026-12-17T19:18:30.234-04:00 [000269] X11 active-window-change old='0x3600005' new='0x3e00329' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:30.233-04:00 [000270] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:30.233-04:00 [000271] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:18:30.234-04:00 [000272] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e00329, 0x0
2026-12-17T19:18:30.235-04:00 [000273] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:30.240-04:00 [000274] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:18:30.241-04:00 [000275] X11 active-window-change old='0x3e00329' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:30.241-04:00 [000276] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:18:30.241-04:00 [000277] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:18:30.242-04:00 [000278] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:18:30.244-04:00 [000279] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:18:30.244-04:00 [000280] X11 active-window-change old='0x0' new='0x3e07045' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:30.244-04:00 [000281] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:18:30.244-04:00 [000282] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:18:30.244-04:00 [000283] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:18:30.244-04:00 [000284] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:18:30.245-04:00 [000285] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:18:30.244-04:00 [000286] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:30.245-04:00 [000287] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:30.542-04:00 [000288] PLAYBACK finished event='window-minimized' pid=88449 exit_code=0 playback_total_ms=792.0 generation=10 window_id='0x3e00329'
2026-12-17T19:18:30.567-04:00 [000289] PLAYBACK finished event='window-minimized' pid=88450 exit_code=0 playback_total_ms=814.1 generation=11 window_id='0x3e07045'
2026-12-17T19:18:31.150-04:00 [000290] PLAYBACK finished event='window-unminimized' pid=88467 exit_code=0 playback_total_ms=939.5 generation=13 window_id='0x3e00329'
2026-12-17T19:18:31.201-04:00 [000291] PLAYBACK finished event='window-unminimized' pid=88466 exit_code=0 playback_total_ms=991.3 generation=12 window_id='0x3e07045'
2026-12-17T19:18:31.250-04:00 [000292] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:18:31.251-04:00 [000293] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e00329, 0x0
2026-12-17T19:18:31.251-04:00 [000294] X11 active-window-change old='0x3e07045' new='0x3e00329' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:31.260-04:00 [000295] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e00329, 0x0
2026-12-17T19:18:31.260-04:00 [000296] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:31.367-04:00 [000297] X11 window-state source=WM_STATE-header id=0x3e00329 raw='WM_STATE(WM_STATE):'
2026-12-17T19:18:31.367-04:00 [000298] X11 window-state source=WM_STATE-value id=0x3e00329 iconic=True raw='window state: Iconic'
2026-12-17T19:18:31.367-04:00 [000299] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3e00329; window state: Iconic' count=7
2026-12-17T19:18:31.371-04:00 [000300] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=14
2026-12-17T19:18:31.371-04:00 [000301] QUEUE enqueued event='window-minimized' generation=14 window_id='0x3e00329' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:18:31.371-04:00 [000302] X11 window-state auxiliary id=0x3e00329 raw='icon window: 0x0'
2026-12-17T19:18:31.371-04:00 [000303] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=True maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_HIDDEN'
2026-12-17T19:18:31.372-04:00 [000304] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=True maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_HIDDEN'
2026-12-17T19:18:31.371-04:00 [000305] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:31.371-04:00 [000306] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:18:31.373-04:00 [000307] X11 active-window-change old='0x3e00329' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:31.373-04:00 [000308] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:18:31.373-04:00 [000309] X11 active-window-change old='0x0' new='0x3e07045' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:31.373-04:00 [000310] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=88508 latency_ms=5.9 generation=14 window_id='0x3e00329' active_players=1 overlap=allowed
2026-12-17T19:18:32.154-04:00 [000311] PLAYBACK finished event='window-minimized' pid=88508 exit_code=0 playback_total_ms=787.0 generation=14 window_id='0x3e00329'
2026-12-17T19:18:32.765-04:00 [000312] X11 window-state source=WM_STATE-header id=0x3e07045 raw='WM_STATE(WM_STATE):'
2026-12-17T19:18:32.766-04:00 [000313] X11 window-state source=WM_STATE-value id=0x3e07045 iconic=True raw='window state: Iconic'
2026-12-17T19:18:32.766-04:00 [000314] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3e07045; window state: Iconic' count=8
2026-12-17T19:18:32.766-04:00 [000315] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=15
2026-12-17T19:18:32.766-04:00 [000316] QUEUE enqueued event='window-minimized' generation=15 window_id='0x3e07045' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:18:32.766-04:00 [000317] X11 window-state auxiliary id=0x3e07045 raw='icon window: 0x0'
2026-12-17T19:18:32.766-04:00 [000318] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=True maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_HIDDEN'
2026-12-17T19:18:32.766-04:00 [000319] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=True maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_HIDDEN'
2026-12-17T19:18:32.767-04:00 [000320] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:18:32.767-04:00 [000321] X11 active-window-change old='0x3e07045' new='0x3600005' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:32.768-04:00 [000322] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:32.768-04:00 [000323] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=88521 latency_ms=2.1 generation=15 window_id='0x3e07045' active_players=1 overlap=allowed
2026-12-17T19:18:32.772-04:00 [000324] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:18:33.547-04:00 [000325] PLAYBACK finished event='window-minimized' pid=88521 exit_code=0 playback_total_ms=781.4 generation=15 window_id='0x3e07045'
2026-12-17T19:18:36.170-04:00 [000326] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:18:36.173-04:00 [000327] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:18:36.174-04:00 [000328] X11 active-window-change old='0x3600005' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:36.200-04:00 [000329] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:18:36.201-04:00 [000330] X11 active-window-change old='0x0' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:36.204-04:00 [000331] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:43.802-04:00 [000332] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:18:43.802-04:00 [000333] X11 active-window-change old='0x320001c' new='0x4800017' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:43.803-04:00 [000334] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:18:43.804-04:00 [000335] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:43.808-04:00 [000336] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:18:44.808-04:00 [000337] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:18:44.809-04:00 [000338] X11 active-window-change old='0x4800017' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:44.808-04:00 [000339] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:44.808-04:00 [000340] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:18:44.809-04:00 [000341] X11 window-state source=WM_STATE-value id=0x4800017 iconic=True raw='window state: Iconic'
2026-12-17T19:18:44.809-04:00 [000342] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Iconic' count=9
2026-12-17T19:18:44.809-04:00 [000343] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=16
2026-12-17T19:18:44.811-04:00 [000344] QUEUE enqueued event='window-minimized' generation=16 window_id='0x4800017' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:18:44.812-04:00 [000345] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:18:44.811-04:00 [000346] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:18:44.813-04:00 [000347] X11 active-window-change old='0x0' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:44.813-04:00 [000348] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:18:44.814-04:00 [000349] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=88598 latency_ms=4.3 generation=16 window_id='0x4800017' active_players=1 overlap=allowed
2026-12-17T19:18:44.814-04:00 [000350] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:18:45.332-04:00 [000351] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:18:45.335-04:00 [000352] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:45.336-04:00 [000353] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:18:45.338-04:00 [000354] X11 active-window-change old='0x320001c' new='0x3600005' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:45.338-04:00 [000355] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:18:45.650-04:00 [000356] PLAYBACK finished event='window-minimized' pid=88598 exit_code=0 playback_total_ms=840.3 generation=16 window_id='0x4800017'
2026-12-17T19:18:51.118-04:00 [000357] HEARTBEAT uptime_s=65.0 observers=dbus_notification_observer:running,root_observer:running,udev_observer:running window_watchers=7 child_processes=10 active_players=0 player_pids=none event_counts=logon:1,window-minimized:9,window-unminimized:6
2026-12-17T19:18:56.250-04:00 [000358] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:18:56.250-04:00 [000359] X11 active-window-change old='0x3600005' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:56.250-04:00 [000360] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:18:56.250-04:00 [000361] X11 window-state source=WM_STATE-value id=0x3600005 iconic=True raw='window state: Iconic'
2026-12-17T19:18:56.250-04:00 [000362] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Iconic' count=10
2026-12-17T19:18:56.251-04:00 [000363] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=17
2026-12-17T19:18:56.251-04:00 [000364] QUEUE enqueued event='window-minimized' generation=17 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:18:56.251-04:00 [000365] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:18:56.252-04:00 [000366] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=88647 latency_ms=1.0 generation=17 window_id='0x3600005' active_players=1 overlap=allowed
2026-12-17T19:18:56.284-04:00 [000367] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:56.288-04:00 [000368] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:18:56.289-04:00 [000369] X11 active-window-change old='0x0' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:56.288-04:00 [000370] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:18:56.296-04:00 [000371] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:18:57.032-04:00 [000372] PLAYBACK finished event='window-minimized' pid=88647 exit_code=0 playback_total_ms=781.9 generation=17 window_id='0x3600005'
2026-12-17T19:18:59.068-04:00 [000373] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:18:59.068-04:00 [000374] X11 window-state source=WM_STATE-value id=0x4800017 iconic=False raw='window state: Normal'
2026-12-17T19:18:59.068-04:00 [000375] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Normal' count=7
2026-12-17T19:18:59.068-04:00 [000376] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=18
2026-12-17T19:18:59.068-04:00 [000377] QUEUE enqueued event='window-unminimized' generation=18 window_id='0x4800017' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:18:59.068-04:00 [000378] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:18:59.068-04:00 [000379] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:18:59.070-04:00 [000380] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=88664 latency_ms=1.5 generation=18 window_id='0x4800017' active_players=1 overlap=allowed
2026-12-17T19:18:59.084-04:00 [000381] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:18:59.085-04:00 [000382] X11 active-window-change old='0x320001c' new='0x4800017' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:59.086-04:00 [000383] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:18:59.086-04:00 [000384] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:59.086-04:00 [000385] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:18:59.741-04:00 [000386] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:18:59.743-04:00 [000387] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:18:59.744-04:00 [000388] X11 window-state source=WM_STATE-value id=0x4800017 iconic=True raw='window state: Iconic'
2026-12-17T19:18:59.744-04:00 [000389] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Iconic' count=11
2026-12-17T19:18:59.744-04:00 [000390] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:18:59.745-04:00 [000391] X11 active-window-change old='0x4800017' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:18:59.745-04:00 [000392] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:18:59.746-04:00 [000393] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=19
2026-12-17T19:18:59.747-04:00 [000394] QUEUE enqueued event='window-minimized' generation=19 window_id='0x4800017' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:18:59.747-04:00 [000395] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:18:59.747-04:00 [000396] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:18:59.747-04:00 [000397] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:18:59.747-04:00 [000398] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=88671 latency_ms=2.8 generation=19 window_id='0x4800017' active_players=2 overlap=allowed
2026-12-17T19:19:00.006-04:00 [000399] PLAYBACK finished event='window-unminimized' pid=88664 exit_code=0 playback_total_ms=937.9 generation=18 window_id='0x4800017'
2026-12-17T19:19:00.561-04:00 [000400] PLAYBACK finished event='window-minimized' pid=88671 exit_code=0 playback_total_ms=816.5 generation=19 window_id='0x4800017'
2026-12-17T19:19:01.271-04:00 [000401] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:19:01.271-04:00 [000402] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:01.273-04:00 [000403] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:19:01.273-04:00 [000404] X11 window-state source=WM_STATE-value id=0x320001c iconic=True raw='window state: Iconic'
2026-12-17T19:19:01.273-04:00 [000405] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Iconic' count=12
2026-12-17T19:19:01.273-04:00 [000406] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=20
2026-12-17T19:19:01.273-04:00 [000407] QUEUE enqueued event='window-minimized' generation=20 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:19:01.273-04:00 [000408] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:19:01.274-04:00 [000409] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=88689 latency_ms=1.2 generation=20 window_id='0x320001c' active_players=1 overlap=allowed
2026-12-17T19:19:01.283-04:00 [000410] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:19:01.286-04:00 [000411] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:19:01.287-04:00 [000412] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:01.288-04:00 [000413] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:19:01.288-04:00 [000414] X11 active-window-change old='0x0' new='0x1000020' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:01.831-04:00 [000415] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:19:01.832-04:00 [000416] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:19:01.832-04:00 [000417] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Normal' count=8
2026-12-17T19:19:01.832-04:00 [000418] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=21
2026-12-17T19:19:01.833-04:00 [000419] QUEUE enqueued event='window-unminimized' generation=21 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:19:01.833-04:00 [000420] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:19:01.832-04:00 [000421] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=88694 latency_ms=0.5 generation=21 window_id='0x320001c' active_players=2 overlap=allowed
2026-12-17T19:19:01.848-04:00 [000422] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:01.848-04:00 [000423] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:19:01.850-04:00 [000424] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR'
2026-12-17T19:19:01.852-04:00 [000425] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:01.852-04:00 [000426] X11 active-window-change old='0x1000020' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:01.854-04:00 [000427] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:19:02.062-04:00 [000428] PLAYBACK finished event='window-minimized' pid=88689 exit_code=0 playback_total_ms=788.6 generation=20 window_id='0x320001c'
2026-12-17T19:19:02.768-04:00 [000429] PLAYBACK finished event='window-unminimized' pid=88694 exit_code=0 playback_total_ms=936.4 generation=21 window_id='0x320001c'
2026-12-17T19:19:05.404-04:00 [000430] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:05.405-04:00 [000431] EVENT detected name='window-unmaximized' source='x11-window-state' detail='id=0x320001c; _NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED' count=1
2026-12-17T19:19:05.405-04:00 [000432] SOUND selected event='window-unmaximized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=22
2026-12-17T19:19:05.406-04:00 [000433] QUEUE enqueued event='window-unmaximized' generation=22 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:19:05.406-04:00 [000434] PLAYBACK started event='window-unmaximized' file='Windows Restore.wav' pid=88714 latency_ms=1.2 generation=22 window_id='0x320001c' active_players=1 overlap=allowed
2026-12-17T19:19:06.394-04:00 [000435] PLAYBACK finished event='window-unmaximized' pid=88714 exit_code=0 playback_total_ms=989.0 generation=22 window_id='0x320001c'
2026-12-17T19:19:06.756-04:00 [000436] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:06.756-04:00 [000437] EVENT detected name='window-maximized' source='x11-window-state' detail='id=0x320001c; _NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED' count=1
2026-12-17T19:19:06.757-04:00 [000438] SOUND selected event='window-maximized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=23
2026-12-17T19:19:06.757-04:00 [000439] QUEUE enqueued event='window-maximized' generation=23 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:19:06.761-04:00 [000440] PLAYBACK started event='window-maximized' file='Windows Restore.wav' pid=88729 latency_ms=4.6 generation=23 window_id='0x320001c' active_players=1 overlap=allowed
2026-12-17T19:19:07.718-04:00 [000441] PLAYBACK finished event='window-maximized' pid=88729 exit_code=0 playback_total_ms=961.7 generation=23 window_id='0x320001c'
2026-12-17T19:19:11.524-04:00 [000442] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:19:11.524-04:00 [000443] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:19:11.524-04:00 [000444] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:11.524-04:00 [000445] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:19:11.524-04:00 [000446] X11 window-state source=WM_STATE-value id=0x3600005 iconic=False raw='window state: Normal'
2026-12-17T19:19:11.524-04:00 [000447] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Normal' count=9
2026-12-17T19:19:11.524-04:00 [000448] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=24
2026-12-17T19:19:11.525-04:00 [000449] QUEUE enqueued event='window-unminimized' generation=24 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:19:11.525-04:00 [000450] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:19:11.525-04:00 [000451] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=88752 latency_ms=0.6 generation=24 window_id='0x3600005' active_players=1 overlap=allowed
2026-12-17T19:19:11.533-04:00 [000452] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:19:11.534-04:00 [000453] X11 active-window-change old='0x0' new='0x3600005' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:11.533-04:00 [000454] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:11.535-04:00 [000455] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:12.459-04:00 [000456] PLAYBACK finished event='window-unminimized' pid=88752 exit_code=0 playback_total_ms=934.8 generation=24 window_id='0x3600005'
2026-12-17T19:19:17.260-04:00 [000457] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:19:17.262-04:00 [000458] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:19:17.263-04:00 [000459] X11 active-window-change old='0x3600005' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:17.289-04:00 [000460] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:17.295-04:00 [000461] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:19:17.296-04:00 [000462] X11 active-window-change old='0x0' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:22.672-04:00 [000463] X11 state-listener stopped id=0x320001c
2026-12-17T19:19:22.674-04:00 [000464] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045
2026-12-17T19:19:22.675-04:00 [000465] X11 window-closed id=0x320001c
2026-12-17T19:19:22.675-04:00 [000466] EVENT detected name='window-close' source='x11-client-list' detail='id=0x320001c' count=1
2026-12-17T19:19:22.677-04:00 [000467] SOUND selected event='window-close' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Menu Command.wav' generation=25
2026-12-17T19:19:22.677-04:00 [000468] QUEUE enqueued event='window-close' generation=25 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=False
2026-12-17T19:19:22.678-04:00 [000469] PLAYBACK started event='window-close' file='Windows Menu Command.wav' pid=88794 latency_ms=2.5 generation=25 window_id='0x320001c' active_players=1 overlap=allowed
2026-12-17T19:19:22.717-04:00 [000470] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:22.718-04:00 [000471] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:19:22.720-04:00 [000472] X11 active-window-change old='0x320001c' new='0x3600005' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:22.906-04:00 [000473] PLAYBACK finished event='window-close' pid=88794 exit_code=0 playback_total_ms=230.4 generation=25 window_id='0x320001c'
2026-12-17T19:19:26.648-04:00 [000474] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x320001c
2026-12-17T19:19:26.648-04:00 [000475] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:19:26.665-04:00 [000476] X11 window-created id=0x320001c title='Carpeta personal' class='nemo Nemo' file_manager='nemo' dialog=False modal=False type='_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_NORMAL' state='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED' transient='WM_TRANSIENT_FOR:  not found.' question_candidate=False question_heuristic='none' classified_question=False raw_properties='_NET_WM_NAME(UTF8_STRING) = "Carpeta personal"\nWM_NAME(STRING) = "Carpeta personal"\nWM_CLASS(STRING) = "nemo", "Nemo"\n_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_NORMAL\n_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED\nWM_TRANSIENT_FOR:  not found.\n'
2026-12-17T19:19:26.665-04:00 [000477] EVENT detected name='window-new' source='x11-window-created' detail="id=0x320001c; title='Carpeta personal'; class='nemo Nemo'" count=1
2026-12-17T19:19:26.666-04:00 [000478] SOUND selected event='window-new' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Navigation Start.wav' generation=26
2026-12-17T19:19:26.666-04:00 [000479] QUEUE enqueued event='window-new' generation=26 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=False
2026-12-17T19:19:26.668-04:00 [000480] PLAYBACK started event='window-new' file='Windows Navigation Start.wav' pid=89185 latency_ms=2.0 generation=26 window_id='0x320001c' active_players=1 overlap=allowed
2026-12-17T19:19:26.668-04:00 [000481] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:19:26.672-04:00 [000482] X11 active-window-change old='0x3600005' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:26.672-04:00 [000483] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:19:26.685-04:00 [000484] FILEMANAGER watcher-attached id=0x320001c manager='nemo' title='Carpeta personal'
2026-12-17T19:19:26.688-04:00 [000485] X11 state-listener started id=0x320001c properties=_NET_WM_STATE,WM_STATE command=['xprop', '-spy', '-id', '0x320001c', '_NET_WM_STATE', 'WM_STATE', '_NET_WM_NAME', 'WM_NAME']
2026-12-17T19:19:26.702-04:00 [000486] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:26.702-04:00 [000487] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:19:26.703-04:00 [000488] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:19:26.703-04:00 [000489] X11 window-state baseline id=0x320001c minimized=False maximized=True
2026-12-17T19:19:26.703-04:00 [000490] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:19:26.796-04:00 [000491] PLAYBACK finished event='window-new' pid=89185 exit_code=0 playback_total_ms=130.1 generation=26 window_id='0x320001c'
2026-12-17T19:19:28.366-04:00 [000492] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:28.367-04:00 [000493] EVENT detected name='window-unmaximized' source='x11-window-state' detail='id=0x320001c; _NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED' count=2
2026-12-17T19:19:28.368-04:00 [000494] SOUND selected event='window-unmaximized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=27
2026-12-17T19:19:28.369-04:00 [000495] QUEUE enqueued event='window-unmaximized' generation=27 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:19:28.371-04:00 [000496] PLAYBACK started event='window-unmaximized' file='Windows Restore.wav' pid=89395 latency_ms=3.5 generation=27 window_id='0x320001c' active_players=1 overlap=allowed
2026-12-17T19:19:29.356-04:00 [000497] PLAYBACK finished event='window-unmaximized' pid=89395 exit_code=0 playback_total_ms=988.9 generation=27 window_id='0x320001c'
2026-12-17T19:19:30.183-04:00 [000498] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:19:30.183-04:00 [000499] X11 window-state source=WM_STATE-value id=0x320001c iconic=True raw='window state: Iconic'
2026-12-17T19:19:30.184-04:00 [000500] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Iconic' count=13
2026-12-17T19:19:30.184-04:00 [000501] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=28
2026-12-17T19:19:30.185-04:00 [000502] QUEUE enqueued event='window-minimized' generation=28 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:19:30.185-04:00 [000503] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:19:30.185-04:00 [000504] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=89412 latency_ms=1.3 generation=28 window_id='0x320001c' active_players=1 overlap=allowed
2026-12-17T19:19:30.214-04:00 [000505] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:19:30.215-04:00 [000506] X11 active-window-change old='0x320001c' new='0x3600005' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:30.216-04:00 [000507] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:19:30.216-04:00 [000508] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_HIDDEN'
2026-12-17T19:19:30.215-04:00 [000509] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:30.219-04:00 [000510] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_HIDDEN'
2026-12-17T19:19:30.595-04:00 [000511] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:19:30.595-04:00 [000512] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:19:30.595-04:00 [000513] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Normal' count=10
2026-12-17T19:19:30.596-04:00 [000514] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=29
2026-12-17T19:19:30.596-04:00 [000515] QUEUE enqueued event='window-unminimized' generation=29 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:19:30.596-04:00 [000516] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:19:30.597-04:00 [000517] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=89417 latency_ms=1.3 generation=29 window_id='0x320001c' active_players=2 overlap=allowed
2026-12-17T19:19:30.597-04:00 [000518] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:19:30.615-04:00 [000519] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:30.617-04:00 [000520] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:19:30.617-04:00 [000521] X11 active-window-change old='0x3600005' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:30.618-04:00 [000522] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:19:30.619-04:00 [000523] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:19:30.976-04:00 [000524] PLAYBACK finished event='window-minimized' pid=89412 exit_code=0 playback_total_ms=792.6 generation=28 window_id='0x320001c'
2026-12-17T19:19:31.558-04:00 [000525] PLAYBACK finished event='window-unminimized' pid=89417 exit_code=0 playback_total_ms=962.6 generation=29 window_id='0x320001c'
2026-12-17T19:19:32.037-04:00 [000526] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:32.037-04:00 [000527] EVENT detected name='window-maximized' source='x11-window-state' detail='id=0x320001c; _NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED' count=2
2026-12-17T19:19:32.037-04:00 [000528] SOUND selected event='window-maximized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=30
2026-12-17T19:19:32.037-04:00 [000529] QUEUE enqueued event='window-maximized' generation=30 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:19:32.038-04:00 [000530] PLAYBACK started event='window-maximized' file='Windows Restore.wav' pid=89431 latency_ms=1.1 generation=30 window_id='0x320001c' active_players=1 overlap=allowed
2026-12-17T19:19:33.024-04:00 [000531] PLAYBACK finished event='window-maximized' pid=89431 exit_code=0 playback_total_ms=986.9 generation=30 window_id='0x320001c'
2026-12-17T19:19:33.253-04:00 [000532] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:19:33.253-04:00 [000533] X11 window-state source=WM_STATE-value id=0x320001c iconic=True raw='window state: Iconic'
2026-12-17T19:19:33.253-04:00 [000534] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Iconic' count=14
2026-12-17T19:19:33.254-04:00 [000535] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=31
2026-12-17T19:19:33.254-04:00 [000536] QUEUE enqueued event='window-minimized' generation=31 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:19:33.254-04:00 [000537] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:19:33.254-04:00 [000538] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:19:33.254-04:00 [000539] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:19:33.256-04:00 [000540] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:33.256-04:00 [000541] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=89437 latency_ms=3.1 generation=31 window_id='0x320001c' active_players=1 overlap=allowed
2026-12-17T19:19:33.283-04:00 [000542] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:19:33.283-04:00 [000543] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:33.283-04:00 [000544] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:19:33.287-04:00 [000545] X11 active-window-change old='0x0' new='0x3600005' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:33.484-04:00 [000546] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:19:33.485-04:00 [000547] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:19:33.485-04:00 [000548] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Normal' count=11
2026-12-17T19:19:33.485-04:00 [000549] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=32
2026-12-17T19:19:33.485-04:00 [000550] QUEUE enqueued event='window-unminimized' generation=32 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:19:33.485-04:00 [000551] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:19:33.485-04:00 [000552] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:19:33.486-04:00 [000553] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=89440 latency_ms=1.0 generation=32 window_id='0x320001c' active_players=2 overlap=allowed
2026-12-17T19:19:33.515-04:00 [000554] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:19:33.517-04:00 [000555] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:33.519-04:00 [000556] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:19:33.522-04:00 [000557] X11 active-window-change old='0x3600005' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:33.523-04:00 [000558] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:19:33.715-04:00 [000559] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:19:33.715-04:00 [000560] X11 window-state source=WM_STATE-value id=0x320001c iconic=True raw='window state: Iconic'
2026-12-17T19:19:33.715-04:00 [000561] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Iconic' count=15
2026-12-17T19:19:33.716-04:00 [000562] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=33
2026-12-17T19:19:33.716-04:00 [000563] QUEUE enqueued event='window-minimized' generation=33 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:19:33.716-04:00 [000564] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:19:33.715-04:00 [000565] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:33.715-04:00 [000566] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:19:33.716-04:00 [000567] X11 active-window-change old='0x320001c' new='0x3600005' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:33.720-04:00 [000568] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:19:33.721-04:00 [000569] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:19:33.723-04:00 [000570] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=89445 latency_ms=7.8 generation=33 window_id='0x320001c' active_players=3 overlap=allowed
2026-12-17T19:19:33.726-04:00 [000571] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:19:33.883-04:00 [000572] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:19:33.883-04:00 [000573] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:19:33.883-04:00 [000574] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Normal' count=12
2026-12-17T19:19:33.884-04:00 [000575] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=34
2026-12-17T19:19:33.884-04:00 [000576] QUEUE enqueued event='window-unminimized' generation=34 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:19:33.884-04:00 [000577] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:19:33.884-04:00 [000578] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:19:33.885-04:00 [000579] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=89448 latency_ms=1.7 generation=34 window_id='0x320001c' active_players=4 overlap=allowed
2026-12-17T19:19:33.915-04:00 [000580] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:19:33.915-04:00 [000581] X11 active-window-change old='0x3600005' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:33.915-04:00 [000582] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:33.915-04:00 [000583] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:19:33.916-04:00 [000584] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:19:34.038-04:00 [000585] PLAYBACK finished event='window-minimized' pid=89437 exit_code=0 playback_total_ms=784.2 generation=31 window_id='0x320001c'
2026-12-17T19:19:34.082-04:00 [000586] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:19:34.083-04:00 [000587] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:34.084-04:00 [000588] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:19:34.084-04:00 [000589] X11 window-state source=WM_STATE-value id=0x320001c iconic=True raw='window state: Iconic'
2026-12-17T19:19:34.084-04:00 [000590] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Iconic' count=16
2026-12-17T19:19:34.085-04:00 [000591] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=35
2026-12-17T19:19:34.085-04:00 [000592] QUEUE enqueued event='window-minimized' generation=35 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:19:34.085-04:00 [000593] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:19:34.086-04:00 [000594] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=89452 latency_ms=1.7 generation=35 window_id='0x320001c' active_players=4 overlap=allowed
2026-12-17T19:19:34.099-04:00 [000595] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:19:34.099-04:00 [000596] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:19:34.100-04:00 [000597] X11 active-window-change old='0x0' new='0x3600005' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:34.101-04:00 [000598] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:34.101-04:00 [000599] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:19:34.439-04:00 [000600] PLAYBACK finished event='window-unminimized' pid=89440 exit_code=0 playback_total_ms=953.9 generation=32 window_id='0x320001c'
2026-12-17T19:19:34.515-04:00 [000601] PLAYBACK finished event='window-minimized' pid=89445 exit_code=0 playback_total_ms=799.4 generation=33 window_id='0x320001c'
2026-12-17T19:19:34.819-04:00 [000602] PLAYBACK finished event='window-unminimized' pid=89448 exit_code=0 playback_total_ms=935.3 generation=34 window_id='0x320001c'
2026-12-17T19:19:34.895-04:00 [000603] PLAYBACK finished event='window-minimized' pid=89452 exit_code=0 playback_total_ms=810.2 generation=35 window_id='0x320001c'
2026-12-17T19:19:36.165-04:00 [000604] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:19:36.166-04:00 [000605] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:19:36.168-04:00 [000606] X11 active-window-change old='0x3600005' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:36.169-04:00 [000607] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:19:36.171-04:00 [000608] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:19:36.171-04:00 [000609] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:19:36.172-04:00 [000610] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Normal' count=13
2026-12-17T19:19:36.172-04:00 [000611] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=36
2026-12-17T19:19:36.172-04:00 [000612] QUEUE enqueued event='window-unminimized' generation=36 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:19:36.172-04:00 [000613] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:19:36.173-04:00 [000614] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:36.173-04:00 [000615] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:36.175-04:00 [000616] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=89471 latency_ms=2.7 generation=36 window_id='0x320001c' active_players=1 overlap=allowed
2026-12-17T19:19:37.112-04:00 [000617] PLAYBACK finished event='window-unminimized' pid=89471 exit_code=0 playback_total_ms=939.9 generation=36 window_id='0x320001c'
2026-12-17T19:19:37.754-04:00 [000618] X11 state-listener stopped id=0x320001c
2026-12-17T19:19:37.766-04:00 [000619] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045
2026-12-17T19:19:37.769-04:00 [000620] X11 window-closed id=0x320001c
2026-12-17T19:19:37.770-04:00 [000621] EVENT detected name='window-close' source='x11-client-list' detail='id=0x320001c' count=2
2026-12-17T19:19:37.773-04:00 [000622] SOUND selected event='window-close' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Menu Command.wav' generation=37
2026-12-17T19:19:37.774-04:00 [000623] QUEUE enqueued event='window-close' generation=37 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=False
2026-12-17T19:19:37.776-04:00 [000624] PLAYBACK started event='window-close' file='Windows Menu Command.wav' pid=89484 latency_ms=5.7 generation=37 window_id='0x320001c' active_players=1 overlap=allowed
2026-12-17T19:19:37.803-04:00 [000625] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:37.805-04:00 [000626] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:19:37.808-04:00 [000627] X11 active-window-change old='0x320001c' new='0x3600005' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:37.978-04:00 [000628] PLAYBACK finished event='window-close' pid=89484 exit_code=0 playback_total_ms=207.5 generation=37 window_id='0x320001c'
2026-12-17T19:19:40.794-04:00 [000629] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:40.796-04:00 [000630] EVENT detected name='window-unmaximized' source='x11-window-state' detail='id=0x3600005; _NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED' count=3
2026-12-17T19:19:40.797-04:00 [000631] SOUND selected event='window-unmaximized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=38
2026-12-17T19:19:40.798-04:00 [000632] QUEUE enqueued event='window-unmaximized' generation=38 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:19:40.800-04:00 [000633] PLAYBACK started event='window-unmaximized' file='Windows Restore.wav' pid=89500 latency_ms=3.4 generation=38 window_id='0x3600005' active_players=1 overlap=allowed
2026-12-17T19:19:41.733-04:00 [000634] PLAYBACK finished event='window-unmaximized' pid=89500 exit_code=0 playback_total_ms=936.4 generation=38 window_id='0x3600005'
2026-12-17T19:19:42.423-04:00 [000635] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:42.423-04:00 [000636] EVENT detected name='window-maximized' source='x11-window-state' detail='id=0x3600005; _NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED' count=3
2026-12-17T19:19:42.424-04:00 [000637] SOUND selected event='window-maximized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=39
2026-12-17T19:19:42.424-04:00 [000638] QUEUE enqueued event='window-maximized' generation=39 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:19:42.425-04:00 [000639] PLAYBACK started event='window-maximized' file='Windows Restore.wav' pid=89516 latency_ms=1.2 generation=39 window_id='0x3600005' active_players=1 overlap=allowed
2026-12-17T19:19:43.360-04:00 [000640] PLAYBACK finished event='window-maximized' pid=89516 exit_code=0 playback_total_ms=936.4 generation=39 window_id='0x3600005'
2026-12-17T19:19:43.612-04:00 [000641] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:19:43.612-04:00 [000642] X11 window-state source=WM_STATE-value id=0x3600005 iconic=True raw='window state: Iconic'
2026-12-17T19:19:43.612-04:00 [000643] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Iconic' count=17
2026-12-17T19:19:43.613-04:00 [000644] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=40
2026-12-17T19:19:43.613-04:00 [000645] QUEUE enqueued event='window-minimized' generation=40 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:19:43.613-04:00 [000646] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:19:43.619-04:00 [000647] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=89526 latency_ms=6.4 generation=40 window_id='0x3600005' active_players=1 overlap=allowed
2026-12-17T19:19:43.631-04:00 [000648] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:43.633-04:00 [000649] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:19:43.634-04:00 [000650] X11 active-window-change old='0x3600005' new='0x1000020' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:43.634-04:00 [000651] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:19:43.634-04:00 [000652] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:19:43.642-04:00 [000653] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:19:44.505-04:00 [000654] PLAYBACK finished event='window-minimized' pid=89526 exit_code=0 playback_total_ms=893.0 generation=40 window_id='0x3600005'
2026-12-17T19:19:51.119-04:00 [000655] HEARTBEAT uptime_s=125.0 observers=dbus_notification_observer:running,root_observer:running,udev_observer:running window_watchers=6 child_processes=9 active_players=0 player_pids=none event_counts=logon:1,window-close:2,window-maximized:3,window-minimized:17,window-new:1,window-unmaximized:3,window-unminimized:13
2026-12-17T19:19:51.361-04:00 [000656] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x16005c9
2026-12-17T19:19:51.362-04:00 [000657] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR'
2026-12-17T19:19:51.404-04:00 [000658] X11 window-lifecycle-suppressed id=0x16005c9 reason=non-application-surface class='wrapper-2.0 Wrapper-2.0' title='Whisker Menu' type='_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_MENU'
2026-12-17T19:19:51.405-04:00 [000659] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:19:51.407-04:00 [000660] X11 active-window-change old='0x1000020' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:51.407-04:00 [000661] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:19:51.407-04:00 [000662] X11 active-window-change old='0x0' new='0x16005c9' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:19:56.700-04:00 [000663] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045
2026-12-17T19:19:56.700-04:00 [000664] X11 window-close-suppressed id=0x16005c9 reason=ignored-non-application-surface
2026-12-17T19:19:56.731-04:00 [000665] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_FOCUSED'
2026-12-17T19:19:56.731-04:00 [000666] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:19:56.731-04:00 [000667] X11 active-window-change old='0x16005c9' new='0x1000020' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:20:00.758-04:00 [000668] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x16005c9
2026-12-17T19:20:00.797-04:00 [000669] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR'
2026-12-17T19:20:00.801-04:00 [000670] X11 window-lifecycle-suppressed id=0x16005c9 reason=non-application-surface class='wrapper-2.0 Wrapper-2.0' title='Whisker Menu' type='_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_MENU'
2026-12-17T19:20:00.801-04:00 [000671] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:20:00.802-04:00 [000672] X11 active-window-change old='0x1000020' new='0x16005c9' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:20:00.802-04:00 [000673] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:20:03.147-04:00 [000674] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_FOCUSED'
2026-12-17T19:20:03.148-04:00 [000675] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:20:03.148-04:00 [000676] X11 active-window-change old='0x16005c9' new='0x1000020' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:20:03.148-04:00 [000677] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:20:03.155-04:00 [000678] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045
2026-12-17T19:20:03.155-04:00 [000679] X11 window-close-suppressed id=0x16005c9 reason=ignored-non-application-surface
2026-12-17T19:20:13.798-04:00 [000680] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:20:13.799-04:00 [000681] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR'
2026-12-17T19:20:13.799-04:00 [000682] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:20:13.800-04:00 [000683] X11 window-state source=WM_STATE-value id=0x3600005 iconic=False raw='window state: Normal'
2026-12-17T19:20:13.800-04:00 [000684] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Normal' count=14
2026-12-17T19:20:13.800-04:00 [000685] X11 active-window-change old='0x1000020' new='0x3600005' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:20:13.801-04:00 [000686] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=41
2026-12-17T19:20:13.801-04:00 [000687] QUEUE enqueued event='window-unminimized' generation=41 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:20:13.801-04:00 [000688] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:20:13.801-04:00 [000689] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:20:13.801-04:00 [000690] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:20:13.801-04:00 [000691] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:20:13.803-04:00 [000692] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=89733 latency_ms=2.5 generation=41 window_id='0x3600005' active_players=1 overlap=allowed
2026-12-17T19:20:14.785-04:00 [000693] PLAYBACK finished event='window-unminimized' pid=89733 exit_code=0 playback_total_ms=984.4 generation=41 window_id='0x3600005'
2026-12-17T19:20:15.839-04:00 [000694] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:20:15.840-04:00 [000695] X11 window-state source=WM_STATE-value id=0x3600005 iconic=True raw='window state: Iconic'
2026-12-17T19:20:15.840-04:00 [000696] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Iconic' count=18
2026-12-17T19:20:15.840-04:00 [000697] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=42
2026-12-17T19:20:15.841-04:00 [000698] QUEUE enqueued event='window-minimized' generation=42 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:20:15.841-04:00 [000699] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:20:15.841-04:00 [000700] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:20:15.840-04:00 [000701] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:20:15.841-04:00 [000702] X11 active-window-change old='0x3600005' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:20:15.841-04:00 [000703] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=89749 latency_ms=1.4 generation=42 window_id='0x3600005' active_players=1 overlap=allowed
2026-12-17T19:20:15.847-04:00 [000704] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_FOCUSED'
2026-12-17T19:20:15.847-04:00 [000705] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:20:15.847-04:00 [000706] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:20:15.849-04:00 [000707] X11 active-window-change old='0x0' new='0x1000020' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:20:16.648-04:00 [000708] PLAYBACK finished event='window-minimized' pid=89749 exit_code=0 playback_total_ms=807.6 generation=42 window_id='0x3600005'
2026-12-17T19:20:17.530-04:00 [000709] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:20:17.530-04:00 [000710] X11 window-state source=WM_STATE-value id=0x4800017 iconic=False raw='window state: Normal'
2026-12-17T19:20:17.530-04:00 [000711] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Normal' count=15
2026-12-17T19:20:17.530-04:00 [000712] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=43
2026-12-17T19:20:17.531-04:00 [000713] QUEUE enqueued event='window-unminimized' generation=43 window_id='0x4800017' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:20:17.531-04:00 [000714] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:20:17.530-04:00 [000715] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR'
2026-12-17T19:20:17.531-04:00 [000716] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=89762 latency_ms=0.7 generation=43 window_id='0x4800017' active_players=1 overlap=allowed
2026-12-17T19:20:17.533-04:00 [000717] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:20:17.533-04:00 [000718] X11 active-window-change old='0x1000020' new='0x4800017' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:20:17.533-04:00 [000719] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:20:17.534-04:00 [000720] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:20:17.536-04:00 [000721] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:20:18.380-04:00 [000722] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:20:18.380-04:00 [000723] X11 active-window-change old='0x4800017' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:20:18.381-04:00 [000724] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_FOCUSED'
2026-12-17T19:20:18.381-04:00 [000725] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:20:18.383-04:00 [000726] X11 window-state source=WM_STATE-value id=0x4800017 iconic=True raw='window state: Iconic'
2026-12-17T19:20:18.383-04:00 [000727] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Iconic' count=19
2026-12-17T19:20:18.382-04:00 [000728] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:20:18.384-04:00 [000729] X11 active-window-change old='0x0' new='0x1000020' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:20:18.384-04:00 [000730] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=44
2026-12-17T19:20:18.384-04:00 [000731] QUEUE enqueued event='window-minimized' generation=44 window_id='0x4800017' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:20:18.384-04:00 [000732] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:20:18.385-04:00 [000733] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:20:18.385-04:00 [000734] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:20:18.388-04:00 [000735] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=89770 latency_ms=5.0 generation=44 window_id='0x4800017' active_players=2 overlap=allowed
2026-12-17T19:20:18.492-04:00 [000736] PLAYBACK finished event='window-unminimized' pid=89762 exit_code=0 playback_total_ms=962.2 generation=43 window_id='0x4800017'
2026-12-17T19:20:18.999-04:00 [000737] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x16005c9
2026-12-17T19:20:19.033-04:00 [000738] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR'
2026-12-17T19:20:19.043-04:00 [000739] X11 window-lifecycle-suppressed id=0x16005c9 reason=non-application-surface class='wrapper-2.0 Wrapper-2.0' title='Whisker Menu' type='_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_MENU'
2026-12-17T19:20:19.043-04:00 [000740] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:20:19.043-04:00 [000741] X11 active-window-change old='0x1000020' new='0x16005c9' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:20:19.043-04:00 [000742] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:20:19.208-04:00 [000743] PLAYBACK finished event='window-minimized' pid=89770 exit_code=0 playback_total_ms=825.0 generation=44 window_id='0x4800017'
2026-12-17T19:20:23.980-04:00 [000744] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:20:23.981-04:00 [000745] X11 active-window-change old='0x16005c9' new='0x1000020' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:20:23.981-04:00 [000746] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_FOCUSED'
2026-12-17T19:20:23.982-04:00 [000747] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:20:24.030-04:00 [000748] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR'
2026-12-17T19:20:24.031-04:00 [000749] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:20:24.031-04:00 [000750] X11 active-window-change old='0x1000020' new='0x16005c9' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:20:24.038-04:00 [000751] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:20:24.068-04:00 [000752] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045
2026-12-17T19:20:24.069-04:00 [000753] X11 window-close-suppressed id=0x16005c9 reason=ignored-non-application-surface
2026-12-17T19:20:24.098-04:00 [000754] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_FOCUSED'
2026-12-17T19:20:24.098-04:00 [000755] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:20:24.099-04:00 [000756] X11 active-window-change old='0x16005c9' new='0x1000020' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:20:37.019-04:00 [000757] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:20:37.021-04:00 [000758] X11 window-state source=WM_STATE-value id=0x4800017 iconic=False raw='window state: Normal'
2026-12-17T19:20:37.021-04:00 [000759] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Normal' count=16
2026-12-17T19:20:37.022-04:00 [000760] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=45
2026-12-17T19:20:37.022-04:00 [000761] QUEUE enqueued event='window-unminimized' generation=45 window_id='0x4800017' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:20:37.022-04:00 [000762] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:20:37.022-04:00 [000763] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:20:37.022-04:00 [000764] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:20:37.021-04:00 [000765] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR'
2026-12-17T19:20:37.024-04:00 [000766] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=89878 latency_ms=2.3 generation=45 window_id='0x4800017' active_players=1 overlap=allowed
2026-12-17T19:20:37.023-04:00 [000767] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:20:37.027-04:00 [000768] X11 active-window-change old='0x1000020' new='0x4800017' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:20:37.028-04:00 [000769] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:20:37.999-04:00 [000770] PLAYBACK finished event='window-unminimized' pid=89878 exit_code=0 playback_total_ms=977.1 generation=45 window_id='0x4800017'
2026-12-17T19:20:51.119-04:00 [000771] HEARTBEAT uptime_s=185.0 observers=dbus_notification_observer:running,root_observer:running,udev_observer:running window_watchers=6 child_processes=9 active_players=0 player_pids=none event_counts=logon:1,window-close:2,window-maximized:3,window-minimized:19,window-new:1,window-unmaximized:3,window-unminimized:16
2026-12-17T19:21:51.120-04:00 [000772] HEARTBEAT uptime_s=245.0 observers=dbus_notification_observer:running,root_observer:running,udev_observer:running window_watchers=6 child_processes=9 active_players=0 player_pids=none event_counts=logon:1,window-close:2,window-maximized:3,window-minimized:19,window-new:1,window-unmaximized:3,window-unminimized:16
2026-12-17T19:22:01.059-04:00 [000773] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x16005c9
2026-12-17T19:22:01.105-04:00 [000774] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:22:01.163-04:00 [000775] X11 window-lifecycle-suppressed id=0x16005c9 reason=non-application-surface class='wrapper-2.0 Wrapper-2.0' title='Whisker Menu' type='_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_MENU'
2026-12-17T19:22:01.164-04:00 [000776] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:22:01.164-04:00 [000777] X11 active-window-change old='0x4800017' new='0x16005c9' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:22:01.165-04:00 [000778] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:22:05.720-04:00 [000779] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045
2026-12-17T19:22:05.722-04:00 [000780] X11 window-close-suppressed id=0x16005c9 reason=ignored-non-application-surface
2026-12-17T19:22:05.729-04:00 [000781] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:22:05.735-04:00 [000782] X11 active-window-change old='0x16005c9' new='0x4800017' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:22:05.740-04:00 [000783] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:22:07.217-04:00 [000784] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x4600007
2026-12-17T19:22:07.233-04:00 [000785] X11 window-created id=0x4600007 title='Terminal' class='xfce4-terminal Xfce4-terminal' file_manager=None dialog=False modal=False type='_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_NORMAL' state='_NET_WM_STATE(ATOM) =' transient='WM_TRANSIENT_FOR:  not found.' question_candidate=False question_heuristic='none' classified_question=False raw_properties='_NET_WM_NAME(UTF8_STRING) = "Terminal"\nWM_NAME(STRING) = "Terminal"\nWM_CLASS(STRING) = "xfce4-terminal", "Xfce4-terminal"\n_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_NORMAL\n_NET_WM_STATE(ATOM) = \nWM_TRANSIENT_FOR:  not found.\n'
2026-12-17T19:22:07.238-04:00 [000786] EVENT detected name='window-new' source='x11-window-created' detail="id=0x4600007; title='Terminal'; class='xfce4-terminal Xfce4-terminal'" count=2
2026-12-17T19:22:07.237-04:00 [000787] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:22:07.241-04:00 [000788] SOUND selected event='window-new' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Navigation Start.wav' generation=46
2026-12-17T19:22:07.242-04:00 [000789] QUEUE enqueued event='window-new' generation=46 window_id='0x4600007' pending=1 policy=launch-immediately-with-overlap window_transition=False
2026-12-17T19:22:07.243-04:00 [000790] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:22:07.245-04:00 [000791] X11 active-window-change old='0x4800017' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:22:07.252-04:00 [000792] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4600007, 0x0
2026-12-17T19:22:07.253-04:00 [000793] X11 active-window-change old='0x0' new='0x4600007' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:22:07.257-04:00 [000794] PLAYBACK started event='window-new' file='Windows Navigation Start.wav' pid=90375 latency_ms=19.5 generation=46 window_id='0x4600007' active_players=1 overlap=allowed
2026-12-17T19:22:07.276-04:00 [000795] X11 state-listener started id=0x4600007 properties=_NET_WM_STATE,WM_STATE command=['xprop', '-spy', '-id', '0x4600007', '_NET_WM_STATE', 'WM_STATE', '_NET_WM_NAME', 'WM_NAME']
2026-12-17T19:22:07.281-04:00 [000796] X11 window-state source=NET_WM_STATE id=0x4600007 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:22:07.282-04:00 [000797] X11 window-state source=WM_STATE-header id=0x4600007 raw='WM_STATE(WM_STATE):'
2026-12-17T19:22:07.282-04:00 [000798] X11 window-state source=WM_STATE-value id=0x4600007 iconic=False raw='window state: Normal'
2026-12-17T19:22:07.282-04:00 [000799] X11 window-state baseline id=0x4600007 minimized=False maximized=False
2026-12-17T19:22:07.282-04:00 [000800] X11 window-state auxiliary id=0x4600007 raw='icon window: 0x0'
2026-12-17T19:22:07.512-04:00 [000801] PLAYBACK finished event='window-new' pid=90375 exit_code=0 playback_total_ms=274.5 generation=46 window_id='0x4600007'
2026-12-17T19:22:09.821-04:00 [000802] X11 state-listener stopped id=0x4600007
2026-12-17T19:22:09.833-04:00 [000803] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045
2026-12-17T19:22:09.834-04:00 [000804] X11 window-closed id=0x4600007
2026-12-17T19:22:09.834-04:00 [000805] EVENT detected name='window-close' source='x11-client-list' detail='id=0x4600007' count=3
2026-12-17T19:22:09.834-04:00 [000806] SOUND selected event='window-close' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Menu Command.wav' generation=47
2026-12-17T19:22:09.836-04:00 [000807] QUEUE enqueued event='window-close' generation=47 window_id='0x4600007' pending=1 policy=launch-immediately-with-overlap window_transition=False
2026-12-17T19:22:09.836-04:00 [000808] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:22:09.835-04:00 [000809] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:22:09.837-04:00 [000810] X11 active-window-change old='0x4600007' new='0x4800017' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:22:09.836-04:00 [000811] PLAYBACK started event='window-close' file='Windows Menu Command.wav' pid=90416 latency_ms=2.5 generation=47 window_id='0x4600007' active_players=1 overlap=allowed
2026-12-17T19:22:10.101-04:00 [000812] PLAYBACK finished event='window-close' pid=90416 exit_code=0 playback_total_ms=266.8 generation=47 window_id='0x4600007'
2026-12-17T19:22:13.993-04:00 [000813] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x3200007
2026-12-17T19:22:14.004-04:00 [000814] X11 window-created id=0x3200007 title='Dispositivos Bluetooth' class='blueman-manager Blueman-manager' file_manager=None dialog=False modal=False type='_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_NORMAL' state='_NET_WM_STATE(ATOM) =' transient='WM_TRANSIENT_FOR:  not found.' question_candidate=False question_heuristic='none' classified_question=False raw_properties='_NET_WM_NAME(UTF8_STRING) = "Dispositivos Bluetooth"\nWM_NAME(STRING) = "Dispositivos Bluetooth"\nWM_CLASS(STRING) = "blueman-manager", "Blueman-manager"\n_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_NORMAL\n_NET_WM_STATE(ATOM) = \nWM_TRANSIENT_FOR:  not found.\n'
2026-12-17T19:22:14.004-04:00 [000815] EVENT detected name='window-new' source='x11-window-created' detail="id=0x3200007; title='Dispositivos Bluetooth'; class='blueman-manager Blueman-manager'" count=3
2026-12-17T19:22:14.006-04:00 [000816] SOUND selected event='window-new' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Navigation Start.wav' generation=48
2026-12-17T19:22:14.006-04:00 [000817] QUEUE enqueued event='window-new' generation=48 window_id='0x3200007' pending=1 policy=launch-immediately-with-overlap window_transition=False
2026-12-17T19:22:14.006-04:00 [000818] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:22:14.007-04:00 [000819] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:22:14.010-04:00 [000820] X11 active-window-change old='0x4800017' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:22:14.009-04:00 [000821] PLAYBACK started event='window-new' file='Windows Navigation Start.wav' pid=90634 latency_ms=5.4 generation=48 window_id='0x3200007' active_players=1 overlap=allowed
2026-12-17T19:22:14.033-04:00 [000822] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3200007, 0x0
2026-12-17T19:22:14.033-04:00 [000823] X11 active-window-change old='0x0' new='0x3200007' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:22:14.053-04:00 [000824] X11 state-listener started id=0x3200007 properties=_NET_WM_STATE,WM_STATE command=['xprop', '-spy', '-id', '0x3200007', '_NET_WM_STATE', 'WM_STATE', '_NET_WM_NAME', 'WM_NAME']
2026-12-17T19:22:14.084-04:00 [000825] X11 window-state source=NET_WM_STATE id=0x3200007 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:22:14.084-04:00 [000826] X11 window-state source=WM_STATE-header id=0x3200007 raw='WM_STATE(WM_STATE):'
2026-12-17T19:22:14.084-04:00 [000827] X11 window-state source=WM_STATE-value id=0x3200007 iconic=False raw='window state: Normal'
2026-12-17T19:22:14.084-04:00 [000828] X11 window-state baseline id=0x3200007 minimized=False maximized=False
2026-12-17T19:22:14.085-04:00 [000829] X11 window-state auxiliary id=0x3200007 raw='icon window: 0x0'
2026-12-17T19:22:14.161-04:00 [000830] PLAYBACK finished event='window-new' pid=90634 exit_code=0 playback_total_ms=157.5 generation=48 window_id='0x3200007'
2026-12-17T19:22:17.515-04:00 [000831] X11 state-listener stopped id=0x3200007
2026-12-17T19:22:17.521-04:00 [000832] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045
2026-12-17T19:22:17.522-04:00 [000833] X11 window-closed id=0x3200007
2026-12-17T19:22:17.522-04:00 [000834] EVENT detected name='window-close' source='x11-client-list' detail='id=0x3200007' count=4
2026-12-17T19:22:17.522-04:00 [000835] SOUND selected event='window-close' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Menu Command.wav' generation=49
2026-12-17T19:22:17.522-04:00 [000836] QUEUE enqueued event='window-close' generation=49 window_id='0x3200007' pending=1 policy=launch-immediately-with-overlap window_transition=False
2026-12-17T19:22:17.524-04:00 [000837] PLAYBACK started event='window-close' file='Windows Menu Command.wav' pid=90831 latency_ms=1.7 generation=49 window_id='0x3200007' active_players=1 overlap=allowed
2026-12-17T19:22:17.526-04:00 [000838] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:22:17.526-04:00 [000839] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:22:17.526-04:00 [000840] X11 active-window-change old='0x3200007' new='0x4800017' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:22:17.732-04:00 [000841] PLAYBACK finished event='window-close' pid=90831 exit_code=0 playback_total_ms=210.4 generation=49 window_id='0x3200007'
2026-12-17T19:22:51.120-04:00 [000842] HEARTBEAT uptime_s=305.0 observers=dbus_notification_observer:running,root_observer:running,udev_observer:running window_watchers=6 child_processes=9 active_players=0 player_pids=none event_counts=logon:1,window-close:4,window-maximized:3,window-minimized:19,window-new:3,window-unmaximized:3,window-unminimized:16
2026-12-17T19:23:10.651-04:00 [000843] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:23:10.651-04:00 [000844] X11 window-state source=WM_STATE-value id=0x3600005 iconic=False raw='window state: Normal'
2026-12-17T19:23:10.652-04:00 [000845] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Normal' count=17
2026-12-17T19:23:10.652-04:00 [000846] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=50
2026-12-17T19:23:10.652-04:00 [000847] QUEUE enqueued event='window-unminimized' generation=50 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:23:10.652-04:00 [000848] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:23:10.651-04:00 [000849] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:23:10.653-04:00 [000850] X11 active-window-change old='0x4800017' new='0x3600005' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:23:10.651-04:00 [000851] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:23:10.655-04:00 [000852] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=91065 latency_ms=3.2 generation=50 window_id='0x3600005' active_players=1 overlap=allowed
2026-12-17T19:23:10.655-04:00 [000853] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:23:10.656-04:00 [000854] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:23:10.658-04:00 [000855] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:23:11.615-04:00 [000856] PLAYBACK finished event='window-unminimized' pid=91065 exit_code=0 playback_total_ms=963.1 generation=50 window_id='0x3600005'
2026-12-17T19:23:47.867-04:00 [000857] USB interface-event-suppressed action=remove; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1/1-1:1.1; devtype=usb_interface; vendor=; product=
2026-12-17T19:23:47.889-04:00 [000858] USB interface-event-suppressed action=remove; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1/1-1:1.0; devtype=usb_interface; vendor=; product=
2026-12-17T19:23:51.121-04:00 [000859] HEARTBEAT uptime_s=365.0 observers=dbus_notification_observer:running,root_observer:running,udev_observer:running window_watchers=6 child_processes=9 active_players=0 player_pids=none event_counts=logon:1,window-close:4,window-maximized:3,window-minimized:19,window-new:3,window-unmaximized:3,window-unminimized:17
2026-12-17T19:23:52.000-04:00 [000860] USB interface-event-suppressed action=remove; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1/1-1:1.2; devtype=usb_interface; vendor=; product=
2026-12-17T19:23:52.009-04:00 [000861] USB device-event action=remove; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1; devtype=usb_device; vendor=; product=
2026-12-17T19:23:52.010-04:00 [000862] EVENT detected name='usb-remove' source='udev-usb-device' detail='action=remove; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1; devtype=usb_device; vendor=; product=' count=1
2026-12-17T19:23:52.012-04:00 [000863] SOUND selected event='usb-remove' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Hardware Remove.wav' generation=51
2026-12-17T19:23:52.012-04:00 [000864] QUEUE enqueued event='usb-remove' generation=51 window_id=None pending=1 policy=launch-immediately-with-overlap window_transition=False
2026-12-17T19:23:52.013-04:00 [000865] PLAYBACK started event='usb-remove' file='Windows Hardware Remove.wav' pid=91272 latency_ms=3.2 generation=51 window_id=None active_players=1 overlap=allowed
2026-12-17T19:23:52.624-04:00 [000866] PLAYBACK finished event='usb-remove' pid=91272 exit_code=0 playback_total_ms=613.4 generation=51 window_id=None
2026-12-17T19:23:52.810-04:00 [000867] USB device-event action=add; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1; devtype=usb_device; vendor=aicsemi; product=Aic_MSC
2026-12-17T19:23:52.812-04:00 [000868] EVENT detected name='usb-add' source='udev-usb-device' detail='action=add; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1; devtype=usb_device; vendor=aicsemi; product=Aic_MSC' count=1
2026-12-17T19:23:52.813-04:00 [000869] SOUND selected event='usb-add' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Hardware Insert.wav' generation=52
2026-12-17T19:23:52.815-04:00 [000870] PLAYBACK started event='usb-add' file='Windows Hardware Insert.wav' pid=91321 latency_ms=2.3 generation=52 window_id=None active_players=1 overlap=allowed
2026-12-17T19:23:52.816-04:00 [000871] QUEUE enqueued event='usb-add' generation=52 window_id=None pending=1 policy=launch-immediately-with-overlap window_transition=False
2026-12-17T19:23:52.843-04:00 [000872] USB interface-event-suppressed action=add; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1/1-1:1.0; devtype=usb_interface; vendor=; product=
2026-12-17T19:23:53.506-04:00 [000873] PLAYBACK finished event='usb-add' pid=91321 exit_code=0 playback_total_ms=693.8 generation=52 window_id=None
2026-12-17T19:23:55.802-04:00 [000874] USB interface-event-suppressed action=remove; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1/1-1:1.0; devtype=usb_interface; vendor=aicsemi; product=Aic_MSC
2026-12-17T19:23:56.288-04:00 [000875] USB device-event action=remove; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1; devtype=usb_device; vendor=aicsemi; product=AIC_Wlan
2026-12-17T19:23:56.288-04:00 [000876] EVENT detected name='usb-remove' source='udev-usb-device' detail='action=remove; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1; devtype=usb_device; vendor=aicsemi; product=AIC_Wlan' count=2
2026-12-17T19:23:56.288-04:00 [000877] SOUND selected event='usb-remove' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Hardware Remove.wav' generation=53
2026-12-17T19:23:56.288-04:00 [000878] QUEUE enqueued event='usb-remove' generation=53 window_id=None pending=1 policy=launch-immediately-with-overlap window_transition=False
2026-12-17T19:23:56.289-04:00 [000879] PLAYBACK started event='usb-remove' file='Windows Hardware Remove.wav' pid=91447 latency_ms=0.7 generation=53 window_id=None active_players=1 overlap=allowed
2026-12-17T19:23:56.893-04:00 [000880] PLAYBACK finished event='usb-remove' pid=91447 exit_code=0 playback_total_ms=605.0 generation=53 window_id=None
2026-12-17T19:23:57.646-04:00 [000881] USB device-event action=add; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1; devtype=usb_device; vendor=; product=
2026-12-17T19:23:57.647-04:00 [000882] EVENT detected name='usb-add' source='udev-usb-device' detail='action=add; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1; devtype=usb_device; vendor=; product=' count=2
2026-12-17T19:23:57.647-04:00 [000883] SOUND selected event='usb-add' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Hardware Insert.wav' generation=54
2026-12-17T19:23:57.648-04:00 [000884] QUEUE enqueued event='usb-add' generation=54 window_id=None pending=1 policy=launch-immediately-with-overlap window_transition=False
2026-12-17T19:23:57.649-04:00 [000885] PLAYBACK started event='usb-add' file='Windows Hardware Insert.wav' pid=91464 latency_ms=2.6 generation=54 window_id=None active_players=1 overlap=allowed
2026-12-17T19:23:57.662-04:00 [000886] USB interface-event-suppressed action=add; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1/1-1:1.0; devtype=usb_interface; vendor=AICSemi; product=AIC_8800D80
2026-12-17T19:23:57.728-04:00 [000887] USB interface-event-suppressed action=remove; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1/1-1:1.0; devtype=usb_interface; vendor=AICSemi; product=AIC_8800D80
2026-12-17T19:23:57.738-04:00 [000888] USB device-event action=remove; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1; devtype=usb_device; vendor=AICSemi; product=AIC_8800D80
2026-12-17T19:23:57.738-04:00 [000889] USB device-event-suppressed reason=physical-device-debounce delta_ms=1450.3 key=('remove', '/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1')
2026-12-17T19:23:57.950-04:00 [000890] USB device-event action=add; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1; devtype=usb_device; vendor=AICSemi; product=AIC_8800D80
2026-12-17T19:23:57.950-04:00 [000891] USB device-event-suppressed reason=physical-device-debounce delta_ms=303.8 key=('add', '/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1')
2026-12-17T19:23:57.957-04:00 [000892] USB interface-event-suppressed action=add; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1/1-1:1.1; devtype=usb_interface; vendor=AICSemi; product=AIC_8800D80
2026-12-17T19:23:57.961-04:00 [000893] USB interface-event-suppressed action=add; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1/1-1:1.0; devtype=usb_interface; vendor=; product=
2026-12-17T19:23:57.972-04:00 [000894] USB interface-event-suppressed action=add; devpath=/devices/pci0000:00/0000:00:01.2/0000:01:00.0/usb1/1-1/1-1:1.2; devtype=usb_interface; vendor=; product=
2026-12-17T19:23:58.292-04:00 [000895] PLAYBACK finished event='usb-add' pid=91464 exit_code=0 playback_total_ms=645.3 generation=54 window_id=None
2026-12-17T19:24:02.943-04:00 [000896] DBUS notification-call method call time=1797549842.943056 sender=:1.49 -> destination=org.freedesktop.Notifications serial=97 path=/org/freedesktop/Notifications; interface=org.freedesktop.Notifications; member=Notify
2026-12-17T19:24:02.943-04:00 [000897] EVENT detected name='notification' source='dbus-notifications' detail='Notify method called' count=1
2026-12-17T19:24:02.945-04:00 [000898] SOUND selected event='notification' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Balloon.wav' generation=55
2026-12-17T19:24:02.946-04:00 [000899] QUEUE enqueued event='notification' generation=55 window_id=None pending=1 policy=launch-immediately-with-overlap window_transition=False
2026-12-17T19:24:02.948-04:00 [000900] PLAYBACK started event='notification' file='Windows Balloon.wav' pid=91536 latency_ms=4.9 generation=55 window_id=None active_players=1 overlap=allowed
2026-12-17T19:24:02.991-04:00 [000901] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x2000cd8
2026-12-17T19:24:03.055-04:00 [000902] X11 window-lifecycle-suppressed id=0x2000cd8 reason=non-application-surface class='xfce4-notifyd Xfce4-notifyd' title='xfce4-notifyd' type='_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_NOTIFICATION'
2026-12-17T19:24:04.135-04:00 [000903] PLAYBACK finished event='notification' pid=91536 exit_code=0 playback_total_ms=1192.2 generation=55 window_id=None
2026-12-17T19:24:08.083-04:00 [000904] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:24:08.084-04:00 [000905] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:24:08.085-04:00 [000906] X11 window-state source=WM_STATE-value id=0x3600005 iconic=True raw='window state: Iconic'
2026-12-17T19:24:08.085-04:00 [000907] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Iconic' count=20
2026-12-17T19:24:08.086-04:00 [000908] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=56
2026-12-17T19:24:08.087-04:00 [000909] QUEUE enqueued event='window-minimized' generation=56 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:24:08.088-04:00 [000910] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:24:08.088-04:00 [000911] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=91641 latency_ms=2.9 generation=56 window_id='0x3600005' active_players=1 overlap=allowed
2026-12-17T19:24:08.089-04:00 [000912] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:24:08.089-04:00 [000913] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:24:08.086-04:00 [000914] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:24:08.098-04:00 [000915] X11 active-window-change old='0x3600005' new='0x4800017' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:24:08.102-04:00 [000916] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:24:08.975-04:00 [000917] PLAYBACK finished event='window-minimized' pid=91641 exit_code=0 playback_total_ms=890.0 generation=56 window_id='0x3600005'
2026-12-17T19:24:15.076-04:00 [000918] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x2000cd8, 0x320001c
2026-12-17T19:24:15.082-04:00 [000919] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:24:15.129-04:00 [000920] X11 window-created id=0x320001c title='Carpeta personal' class='nemo Nemo' file_manager='nemo' dialog=False modal=False type='_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_NORMAL' state='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED' transient='WM_TRANSIENT_FOR:  not found.' question_candidate=False question_heuristic='none' classified_question=False raw_properties='_NET_WM_NAME(UTF8_STRING) = "Carpeta personal"\nWM_NAME(STRING) = "Carpeta personal"\nWM_CLASS(STRING) = "nemo", "Nemo"\n_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_NORMAL\n_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED\nWM_TRANSIENT_FOR:  not found.\n'
2026-12-17T19:24:15.129-04:00 [000921] EVENT detected name='window-new' source='x11-window-created' detail="id=0x320001c; title='Carpeta personal'; class='nemo Nemo'" count=4
2026-12-17T19:24:15.131-04:00 [000922] SOUND selected event='window-new' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Navigation Start.wav' generation=57
2026-12-17T19:24:15.131-04:00 [000923] QUEUE enqueued event='window-new' generation=57 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=False
2026-12-17T19:24:15.132-04:00 [000924] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:24:15.132-04:00 [000925] X11 active-window-change old='0x4800017' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:24:15.132-04:00 [000926] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:24:15.133-04:00 [000927] X11 active-window-change old='0x0' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:24:15.133-04:00 [000928] PLAYBACK started event='window-new' file='Windows Navigation Start.wav' pid=92004 latency_ms=4.3 generation=57 window_id='0x320001c' active_players=1 overlap=allowed
2026-12-17T19:24:15.140-04:00 [000929] FILEMANAGER watcher-attached id=0x320001c manager='nemo' title='Carpeta personal'
2026-12-17T19:24:15.141-04:00 [000930] X11 state-listener started id=0x320001c properties=_NET_WM_STATE,WM_STATE command=['xprop', '-spy', '-id', '0x320001c', '_NET_WM_STATE', 'WM_STATE', '_NET_WM_NAME', 'WM_NAME']
2026-12-17T19:24:15.143-04:00 [000931] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:24:15.143-04:00 [000932] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:24:15.143-04:00 [000933] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:24:15.143-04:00 [000934] X11 window-state baseline id=0x320001c minimized=False maximized=True
2026-12-17T19:24:15.143-04:00 [000935] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:24:15.389-04:00 [000936] PLAYBACK finished event='window-new' pid=92004 exit_code=0 playback_total_ms=259.5 generation=57 window_id='0x320001c'
2026-12-17T19:24:18.490-04:00 [000937] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x320001c
2026-12-17T19:24:18.490-04:00 [000938] X11 window-close-suppressed id=0x2000cd8 reason=ignored-non-application-surface
2026-12-17T19:24:19.186-04:00 [000939] FILEMANAGER navigation manager='nemo' id=0x320001c old_title='Carpeta personal' new_title='.sounds'
2026-12-17T19:24:19.187-04:00 [000940] EVENT detected name='folder-open' source='nemo-window-title' detail="id=0x320001c; 'Carpeta personal' -> '.sounds'" count=1
2026-12-17T19:24:19.187-04:00 [000941] SOUND selected event='folder-open' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Navigation Start.wav' generation=58
2026-12-17T19:24:19.188-04:00 [000942] QUEUE enqueued event='folder-open' generation=58 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=False
2026-12-17T19:24:19.188-04:00 [000943] PLAYBACK started event='folder-open' file='Windows Navigation Start.wav' pid=92239 latency_ms=1.0 generation=58 window_id='0x320001c' active_players=1 overlap=allowed
2026-12-17T19:24:19.415-04:00 [000944] PLAYBACK finished event='folder-open' pid=92239 exit_code=0 playback_total_ms=227.5 generation=58 window_id='0x320001c'
2026-12-17T19:24:20.064-04:00 [000945] FILEMANAGER navigation manager='nemo' id=0x320001c old_title='.sounds' new_title='win7_audios'
2026-12-17T19:24:20.067-04:00 [000946] EVENT detected name='folder-open' source='nemo-window-title' detail="id=0x320001c; '.sounds' -> 'win7_audios'" count=2
2026-12-17T19:24:20.067-04:00 [000947] SOUND selected event='folder-open' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Navigation Start.wav' generation=59
2026-12-17T19:24:20.067-04:00 [000948] QUEUE enqueued event='folder-open' generation=59 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=False
2026-12-17T19:24:20.069-04:00 [000949] PLAYBACK started event='folder-open' file='Windows Navigation Start.wav' pid=92245 latency_ms=2.3 generation=59 window_id='0x320001c' active_players=1 overlap=allowed
2026-12-17T19:24:20.197-04:00 [000950] PLAYBACK finished event='folder-open' pid=92245 exit_code=0 playback_total_ms=130.3 generation=59 window_id='0x320001c'
2026-12-17T19:24:29.971-04:00 [000951] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x320001c, 0x4c00002
2026-12-17T19:24:29.994-04:00 [000952] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:24:30.000-04:00 [000953] X11 window-created id=0x4c00002 title='_NET_WM_NAME:  not found.' class='mpvk mpv' file_manager=None dialog=False modal=False type='_NET_WM_WINDOW_TYPE:  not found.' state='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED' transient='WM_TRANSIENT_FOR:  not found.' question_candidate=False question_heuristic='none' classified_question=False raw_properties='_NET_WM_NAME:  not found.\nWM_NAME:  not found.\nWM_CLASS(STRING) = "mpvk", "mpv"\n_NET_WM_WINDOW_TYPE:  not found.\n_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED\nWM_TRANSIENT_FOR:  not found.\n'
2026-12-17T19:24:30.000-04:00 [000954] EVENT detected name='window-new' source='x11-window-created' detail="id=0x4c00002; title='_NET_WM_NAME:  not found.'; class='mpvk mpv'" count=5
2026-12-17T19:24:30.001-04:00 [000955] SOUND selected event='window-new' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Navigation Start.wav' generation=60
2026-12-17T19:24:30.002-04:00 [000956] QUEUE enqueued event='window-new' generation=60 window_id='0x4c00002' pending=1 policy=launch-immediately-with-overlap window_transition=False
2026-12-17T19:24:30.003-04:00 [000957] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4c00002, 0x0
2026-12-17T19:24:30.004-04:00 [000958] X11 active-window-change old='0x320001c' new='0x4c00002' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:24:30.004-04:00 [000959] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4c00002, 0x0
2026-12-17T19:24:30.007-04:00 [000960] PLAYBACK started event='window-new' file='Windows Navigation Start.wav' pid=92325 latency_ms=7.1 generation=60 window_id='0x4c00002' active_players=1 overlap=allowed
2026-12-17T19:24:30.012-04:00 [000961] X11 state-listener started id=0x4c00002 properties=_NET_WM_STATE,WM_STATE command=['xprop', '-spy', '-id', '0x4c00002', '_NET_WM_STATE', 'WM_STATE', '_NET_WM_NAME', 'WM_NAME']
2026-12-17T19:24:30.021-04:00 [000962] X11 window-state source=NET_WM_STATE id=0x4c00002 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:24:30.022-04:00 [000963] X11 window-state source=WM_STATE-header id=0x4c00002 raw='WM_STATE(WM_STATE):'
2026-12-17T19:24:30.022-04:00 [000964] X11 window-state source=WM_STATE-value id=0x4c00002 iconic=False raw='window state: Normal'
2026-12-17T19:24:30.023-04:00 [000965] X11 window-state baseline id=0x4c00002 minimized=False maximized=False
2026-12-17T19:24:30.023-04:00 [000966] X11 window-state auxiliary id=0x4c00002 raw='icon window: 0x0'
2026-12-17T19:24:30.186-04:00 [000967] PLAYBACK finished event='window-new' pid=92325 exit_code=0 playback_total_ms=186.5 generation=60 window_id='0x4c00002'
2026-12-17T19:24:31.927-04:00 [000968] X11 state-listener stopped id=0x4c00002
2026-12-17T19:24:31.954-04:00 [000969] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x320001c
2026-12-17T19:24:31.954-04:00 [000970] X11 window-closed id=0x4c00002
2026-12-17T19:24:31.954-04:00 [000971] EVENT detected name='window-close' source='x11-client-list' detail='id=0x4c00002' count=5
2026-12-17T19:24:31.954-04:00 [000972] SOUND selected event='window-close' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Menu Command.wav' generation=61
2026-12-17T19:24:31.955-04:00 [000973] QUEUE enqueued event='window-close' generation=61 window_id='0x4c00002' pending=1 policy=launch-immediately-with-overlap window_transition=False
2026-12-17T19:24:31.955-04:00 [000974] PLAYBACK started event='window-close' file='Windows Menu Command.wav' pid=92358 latency_ms=1.2 generation=61 window_id='0x4c00002' active_players=1 overlap=allowed
2026-12-17T19:24:32.012-04:00 [000975] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:24:32.012-04:00 [000976] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:24:32.013-04:00 [000977] X11 active-window-change old='0x4c00002' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:24:32.159-04:00 [000978] PLAYBACK finished event='window-close' pid=92358 exit_code=0 playback_total_ms=205.4 generation=61 window_id='0x4c00002'
2026-12-17T19:24:33.178-04:00 [000979] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:24:33.178-04:00 [000980] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:24:33.178-04:00 [000981] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:24:33.180-04:00 [000982] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:24:33.180-04:00 [000983] X11 active-window-change old='0x0' new='0x4800017' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:24:33.180-04:00 [000984] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:24:51.121-04:00 [000985] HEARTBEAT uptime_s=425.0 observers=dbus_notification_observer:running,root_observer:running,udev_observer:running window_watchers=7 child_processes=10 active_players=0 player_pids=none event_counts=folder-open:2,logon:1,notification:1,usb-add:2,usb-remove:2,window-close:5,window-maximized:3,window-minimized:20,window-new:5,window-unmaximized:3,window-unminimized:17
2026-12-17T19:25:17.471-04:00 [000986] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:25:17.472-04:00 [000987] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:25:17.472-04:00 [000988] X11 active-window-change old='0x4800017' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:25:17.474-04:00 [000989] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:25:17.474-04:00 [000990] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:25:18.780-04:00 [000991] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:25:18.780-04:00 [000992] X11 window-state source=WM_STATE-value id=0x320001c iconic=True raw='window state: Iconic'
2026-12-17T19:25:18.780-04:00 [000993] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Iconic' count=21
2026-12-17T19:25:18.780-04:00 [000994] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=62
2026-12-17T19:25:18.780-04:00 [000995] QUEUE enqueued event='window-minimized' generation=62 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:25:18.780-04:00 [000996] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:25:18.780-04:00 [000997] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:25:18.781-04:00 [000998] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:25:18.781-04:00 [000999] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:25:18.783-04:00 [001000] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=92559 latency_ms=2.5 generation=62 window_id='0x320001c' active_players=1 overlap=allowed
2026-12-17T19:25:18.784-04:00 [001001] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:25:18.785-04:00 [001002] X11 active-window-change old='0x320001c' new='0x4800017' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:25:18.786-04:00 [001003] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:25:19.669-04:00 [001004] PLAYBACK finished event='window-minimized' pid=92559 exit_code=0 playback_total_ms=888.7 generation=62 window_id='0x320001c'
2026-12-17T19:25:25.378-04:00 [001005] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:25:25.379-04:00 [001006] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:25:25.379-04:00 [001007] X11 active-window-change old='0x4800017' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:25:25.380-04:00 [001008] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:25:25.380-04:00 [001009] X11 window-state source=WM_STATE-value id=0x3600005 iconic=False raw='window state: Normal'
2026-12-17T19:25:25.380-04:00 [001010] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Normal' count=18
2026-12-17T19:25:25.383-04:00 [001011] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=63
2026-12-17T19:25:25.384-04:00 [001012] QUEUE enqueued event='window-unminimized' generation=63 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:25:25.385-04:00 [001013] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:25:25.384-04:00 [001014] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=92588 latency_ms=4.1 generation=63 window_id='0x3600005' active_players=1 overlap=allowed
2026-12-17T19:25:25.399-04:00 [001015] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3600005, 0x0
2026-12-17T19:25:25.400-04:00 [001016] X11 active-window-change old='0x0' new='0x3600005' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:25:25.399-04:00 [001017] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:25:25.400-04:00 [001018] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:25:26.372-04:00 [001019] PLAYBACK finished event='window-unminimized' pid=92588 exit_code=0 playback_total_ms=991.7 generation=63 window_id='0x3600005'
2026-12-17T19:25:35.601-04:00 [001020] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:25:35.602-04:00 [001021] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:25:35.602-04:00 [001022] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Normal' count=19
2026-12-17T19:25:35.602-04:00 [001023] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=64
2026-12-17T19:25:35.604-04:00 [001024] QUEUE enqueued event='window-unminimized' generation=64 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:25:35.604-04:00 [001025] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:25:35.604-04:00 [001026] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:25:35.607-04:00 [001027] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=92635 latency_ms=5.4 generation=64 window_id='0x320001c' active_players=1 overlap=allowed
2026-12-17T19:25:35.628-04:00 [001028] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:25:35.629-04:00 [001029] X11 active-window-change old='0x3600005' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:25:35.629-04:00 [001030] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:25:35.628-04:00 [001031] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:25:35.628-04:00 [001032] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:25:36.569-04:00 [001033] PLAYBACK finished event='window-unminimized' pid=92635 exit_code=0 playback_total_ms=967.3 generation=64 window_id='0x320001c'
2026-12-17T19:25:51.121-04:00 [001034] HEARTBEAT uptime_s=485.0 observers=dbus_notification_observer:running,root_observer:running,udev_observer:running window_watchers=7 child_processes=10 active_players=0 player_pids=none event_counts=folder-open:2,logon:1,notification:1,usb-add:2,usb-remove:2,window-close:5,window-maximized:3,window-minimized:21,window-new:5,window-unmaximized:3,window-unminimized:19
2026-12-17T19:25:52.898-04:00 [001035] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:25:52.899-04:00 [001036] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:25:52.899-04:00 [001037] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:25:52.899-04:00 [001038] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:25:52.899-04:00 [001039] X11 active-window-change old='0x0' new='0x4800017' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:25:52.907-04:00 [001040] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:16.980-04:00 [001041] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:16.983-04:00 [001042] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:26:16.984-04:00 [001043] X11 active-window-change old='0x4800017' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:16.984-04:00 [001044] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:16.986-04:00 [001045] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:26:16.991-04:00 [001046] X11 active-window-change old='0x0' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:28.184-04:00 [001047] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x320001c, 0x16005c9
2026-12-17T19:26:28.189-04:00 [001048] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:28.230-04:00 [001049] X11 window-lifecycle-suppressed id=0x16005c9 reason=non-application-surface class='wrapper-2.0 Wrapper-2.0' title='Whisker Menu' type='_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_MENU'
2026-12-17T19:26:28.230-04:00 [001050] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:26:28.230-04:00 [001051] X11 active-window-change old='0x320001c' new='0x16005c9' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:28.230-04:00 [001052] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:26:28.659-04:00 [001053] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x320001c
2026-12-17T19:26:28.660-04:00 [001054] X11 window-close-suppressed id=0x16005c9 reason=ignored-non-application-surface
2026-12-17T19:26:28.680-04:00 [001055] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:28.681-04:00 [001056] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:26:28.681-04:00 [001057] X11 active-window-change old='0x16005c9' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:29.124-04:00 [001058] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x320001c, 0x16005c9
2026-12-17T19:26:29.129-04:00 [001059] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:29.168-04:00 [001060] X11 window-lifecycle-suppressed id=0x16005c9 reason=non-application-surface class='wrapper-2.0 Wrapper-2.0' title='Whisker Menu' type='_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_MENU'
2026-12-17T19:26:29.168-04:00 [001061] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:26:29.168-04:00 [001062] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:29.168-04:00 [001063] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:26:29.168-04:00 [001064] X11 active-window-change old='0x0' new='0x16005c9' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:29.544-04:00 [001065] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x320001c
2026-12-17T19:26:29.545-04:00 [001066] X11 window-close-suppressed id=0x16005c9 reason=ignored-non-application-surface
2026-12-17T19:26:29.545-04:00 [001067] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:29.545-04:00 [001068] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:26:29.546-04:00 [001069] X11 active-window-change old='0x16005c9' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:29.923-04:00 [001070] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x320001c, 0x16005c9
2026-12-17T19:26:29.961-04:00 [001071] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:29.976-04:00 [001072] X11 window-lifecycle-suppressed id=0x16005c9 reason=non-application-surface class='wrapper-2.0 Wrapper-2.0' title='Whisker Menu' type='_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_MENU'
2026-12-17T19:26:29.977-04:00 [001073] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:26:29.978-04:00 [001074] X11 active-window-change old='0x320001c' new='0x16005c9' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:29.979-04:00 [001075] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:26:30.262-04:00 [001076] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x320001c
2026-12-17T19:26:30.262-04:00 [001077] X11 window-close-suppressed id=0x16005c9 reason=ignored-non-application-surface
2026-12-17T19:26:30.293-04:00 [001078] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:30.295-04:00 [001079] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:26:30.295-04:00 [001080] X11 active-window-change old='0x16005c9' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:30.622-04:00 [001081] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x320001c, 0x16005c9
2026-12-17T19:26:30.627-04:00 [001082] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:30.671-04:00 [001083] X11 window-lifecycle-suppressed id=0x16005c9 reason=non-application-surface class='wrapper-2.0 Wrapper-2.0' title='Whisker Menu' type='_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_MENU'
2026-12-17T19:26:30.672-04:00 [001084] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:26:30.672-04:00 [001085] X11 active-window-change old='0x320001c' new='0x16005c9' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:30.672-04:00 [001086] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:26:30.998-04:00 [001087] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x320001c
2026-12-17T19:26:30.998-04:00 [001088] X11 window-close-suppressed id=0x16005c9 reason=ignored-non-application-surface
2026-12-17T19:26:31.010-04:00 [001089] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:31.011-04:00 [001090] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:26:31.011-04:00 [001091] X11 active-window-change old='0x16005c9' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:31.368-04:00 [001092] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x320001c, 0x16005c9
2026-12-17T19:26:31.376-04:00 [001093] X11 window-lifecycle-suppressed id=0x16005c9 reason=non-application-surface class='wrapper-2.0 Wrapper-2.0' title='Whisker Menu' type='_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_MENU'
2026-12-17T19:26:31.378-04:00 [001094] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:31.379-04:00 [001095] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:26:31.379-04:00 [001096] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:31.410-04:00 [001097] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:26:31.410-04:00 [001098] X11 active-window-change old='0x0' new='0x16005c9' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:32.613-04:00 [001099] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x320001c
2026-12-17T19:26:32.613-04:00 [001100] X11 window-close-suppressed id=0x16005c9 reason=ignored-non-application-surface
2026-12-17T19:26:32.644-04:00 [001101] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:32.645-04:00 [001102] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:26:32.645-04:00 [001103] X11 active-window-change old='0x16005c9' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:51.122-04:00 [001104] HEARTBEAT uptime_s=545.0 observers=dbus_notification_observer:running,root_observer:running,udev_observer:running window_watchers=7 child_processes=10 active_players=0 player_pids=none event_counts=folder-open:2,logon:1,notification:1,usb-add:2,usb-remove:2,window-close:5,window-maximized:3,window-minimized:21,window-new:5,window-unmaximized:3,window-unminimized:19
2026-12-17T19:26:51.778-04:00 [001105] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:51.780-04:00 [001106] X11 window-state source=WM_STATE-value id=0x4800017 iconic=True raw='window state: Iconic'
2026-12-17T19:26:51.780-04:00 [001107] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:51.780-04:00 [001108] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0xd22b2e
2026-12-17T19:26:51.780-04:00 [001109] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:51.781-04:00 [001110] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Iconic' count=22
2026-12-17T19:26:51.781-04:00 [001111] X11 window-state source=WM_STATE-value id=0x3600005 iconic=True raw='window state: Iconic'
2026-12-17T19:26:51.782-04:00 [001112] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Iconic' count=23
2026-12-17T19:26:51.781-04:00 [001113] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=65
2026-12-17T19:26:51.782-04:00 [001114] QUEUE enqueued event='window-minimized' generation=65 window_id='0x4800017' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:51.782-04:00 [001115] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:26:51.781-04:00 [001116] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:51.782-04:00 [001117] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=66
2026-12-17T19:26:51.782-04:00 [001118] QUEUE enqueued event='window-minimized' generation=66 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:51.782-04:00 [001119] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:26:51.784-04:00 [001120] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93038 latency_ms=2.8 generation=65 window_id='0x4800017' active_players=1 overlap=allowed
2026-12-17T19:26:51.784-04:00 [001121] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:51.784-04:00 [001122] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:51.784-04:00 [001123] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:51.786-04:00 [001124] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93039 latency_ms=4.0 generation=66 window_id='0x3600005' active_players=2 overlap=allowed
2026-12-17T19:26:51.787-04:00 [001125] X11 window-state source=WM_STATE-value id=0x320001c iconic=True raw='window state: Iconic'
2026-12-17T19:26:51.787-04:00 [001126] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Iconic' count=24
2026-12-17T19:26:51.787-04:00 [001127] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=67
2026-12-17T19:26:51.787-04:00 [001128] QUEUE enqueued event='window-minimized' generation=67 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:51.787-04:00 [001129] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:26:51.787-04:00 [001130] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:51.788-04:00 [001131] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93040 latency_ms=1.2 generation=67 window_id='0x320001c' active_players=3 overlap=allowed
2026-12-17T19:26:51.831-04:00 [001132] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:51.831-04:00 [001133] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:26:51.832-04:00 [001134] X11 active-window-change old='0x0' new='0x1000020' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:52.268-04:00 [001135] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:52.268-04:00 [001136] X11 window-state source=WM_STATE-value id=0x3600005 iconic=False raw='window state: Normal'
2026-12-17T19:26:52.269-04:00 [001137] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Normal' count=20
2026-12-17T19:26:52.269-04:00 [001138] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=68
2026-12-17T19:26:52.269-04:00 [001139] QUEUE enqueued event='window-unminimized' generation=68 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:52.269-04:00 [001140] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:26:52.270-04:00 [001141] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:52.268-04:00 [001142] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:52.270-04:00 [001143] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:26:52.270-04:00 [001144] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Normal' count=21
2026-12-17T19:26:52.270-04:00 [001145] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=69
2026-12-17T19:26:52.270-04:00 [001146] QUEUE enqueued event='window-unminimized' generation=69 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:52.271-04:00 [001147] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:26:52.271-04:00 [001148] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:52.270-04:00 [001149] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR'
2026-12-17T19:26:52.270-04:00 [001150] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0xd22d12
2026-12-17T19:26:52.270-04:00 [001151] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:52.272-04:00 [001152] X11 window-state source=WM_STATE-value id=0x4800017 iconic=False raw='window state: Normal'
2026-12-17T19:26:52.272-04:00 [001153] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Normal' count=22
2026-12-17T19:26:52.272-04:00 [001154] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=70
2026-12-17T19:26:52.272-04:00 [001155] QUEUE enqueued event='window-unminimized' generation=70 window_id='0x4800017' pending=2 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:52.272-04:00 [001156] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:26:52.272-04:00 [001157] X11 active-window-change old='0x1000020' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:52.272-04:00 [001158] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93052 latency_ms=3.3 generation=68 window_id='0x3600005' active_players=4 overlap=allowed
2026-12-17T19:26:52.274-04:00 [001159] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93053 latency_ms=4.1 generation=69 window_id='0x320001c' active_players=5 overlap=allowed
2026-12-17T19:26:52.275-04:00 [001160] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93054 latency_ms=3.0 generation=70 window_id='0x4800017' active_players=6 overlap=allowed
2026-12-17T19:26:52.288-04:00 [001161] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:26:52.289-04:00 [001162] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:52.291-04:00 [001163] X11 active-window-change old='0x0' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:52.291-04:00 [001164] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:52.608-04:00 [001165] PLAYBACK finished event='window-minimized' pid=93039 exit_code=0 playback_total_ms=826.1 generation=66 window_id='0x3600005'
2026-12-17T19:26:52.633-04:00 [001166] PLAYBACK finished event='window-minimized' pid=93038 exit_code=0 playback_total_ms=852.7 generation=65 window_id='0x4800017'
2026-12-17T19:26:52.634-04:00 [001167] PLAYBACK finished event='window-minimized' pid=93040 exit_code=0 playback_total_ms=847.0 generation=67 window_id='0x320001c'
2026-12-17T19:26:52.661-04:00 [001168] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:52.663-04:00 [001169] X11 window-state source=WM_STATE-value id=0x3600005 iconic=True raw='window state: Iconic'
2026-12-17T19:26:52.663-04:00 [001170] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Iconic' count=25
2026-12-17T19:26:52.664-04:00 [001171] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=71
2026-12-17T19:26:52.663-04:00 [001172] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:52.663-04:00 [001173] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0xd22ef7
2026-12-17T19:26:52.663-04:00 [001174] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:52.666-04:00 [001175] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:52.666-04:00 [001176] X11 window-state source=WM_STATE-value id=0x320001c iconic=True raw='window state: Iconic'
2026-12-17T19:26:52.667-04:00 [001177] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Iconic' count=26
2026-12-17T19:26:52.665-04:00 [001178] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:52.665-04:00 [001179] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93066 latency_ms=1.6 generation=71 window_id='0x3600005' active_players=4 overlap=allowed
2026-12-17T19:26:52.665-04:00 [001180] QUEUE enqueued event='window-minimized' generation=71 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:52.665-04:00 [001181] X11 window-state source=WM_STATE-value id=0x4800017 iconic=True raw='window state: Iconic'
2026-12-17T19:26:52.669-04:00 [001182] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Iconic' count=27
2026-12-17T19:26:52.669-04:00 [001183] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=72
2026-12-17T19:26:52.669-04:00 [001184] QUEUE enqueued event='window-minimized' generation=72 window_id='0x4800017' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:52.670-04:00 [001185] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:26:52.669-04:00 [001186] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:26:52.669-04:00 [001187] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=73
2026-12-17T19:26:52.673-04:00 [001188] QUEUE enqueued event='window-minimized' generation=73 window_id='0x320001c' pending=2 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:52.674-04:00 [001189] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:26:52.674-04:00 [001190] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:52.674-04:00 [001191] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93067 latency_ms=5.0 generation=72 window_id='0x4800017' active_players=5 overlap=allowed
2026-12-17T19:26:52.673-04:00 [001192] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:52.673-04:00 [001193] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:52.680-04:00 [001194] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93070 latency_ms=14.8 generation=73 window_id='0x320001c' active_players=6 overlap=allowed
2026-12-17T19:26:52.711-04:00 [001195] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:52.713-04:00 [001196] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:26:52.713-04:00 [001197] X11 active-window-change old='0x0' new='0x1000020' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:53.041-04:00 [001198] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR'
2026-12-17T19:26:53.042-04:00 [001199] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:53.042-04:00 [001200] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:26:53.042-04:00 [001201] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Normal' count=23
2026-12-17T19:26:53.042-04:00 [001202] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=74
2026-12-17T19:26:53.043-04:00 [001203] QUEUE enqueued event='window-unminimized' generation=74 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:53.043-04:00 [001204] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:53.043-04:00 [001205] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:53.044-04:00 [001206] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93077 latency_ms=1.4 generation=74 window_id='0x320001c' active_players=7 overlap=allowed
2026-12-17T19:26:53.043-04:00 [001207] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0xd23022
2026-12-17T19:26:53.046-04:00 [001208] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:26:53.047-04:00 [001209] X11 window-state source=WM_STATE-value id=0x4800017 iconic=False raw='window state: Normal'
2026-12-17T19:26:53.050-04:00 [001210] X11 window-state source=WM_STATE-value id=0x3600005 iconic=False raw='window state: Normal'
2026-12-17T19:26:53.051-04:00 [001211] X11 active-window-change old='0x1000020' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:53.052-04:00 [001212] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:53.053-04:00 [001213] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Normal' count=24
2026-12-17T19:26:53.053-04:00 [001214] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=75
2026-12-17T19:26:53.054-04:00 [001215] QUEUE enqueued event='window-unminimized' generation=75 window_id='0x4800017' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:53.054-04:00 [001216] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:26:53.054-04:00 [001217] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:53.053-04:00 [001218] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Normal' count=25
2026-12-17T19:26:53.054-04:00 [001219] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=76
2026-12-17T19:26:53.054-04:00 [001220] QUEUE enqueued event='window-unminimized' generation=76 window_id='0x3600005' pending=2 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:53.054-04:00 [001221] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:26:53.054-04:00 [001222] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:53.055-04:00 [001223] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93080 latency_ms=2.0 generation=75 window_id='0x4800017' active_players=8 overlap=allowed
2026-12-17T19:26:53.057-04:00 [001224] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93081 latency_ms=4.1 generation=76 window_id='0x3600005' active_players=9 overlap=allowed
2026-12-17T19:26:53.090-04:00 [001225] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:53.091-04:00 [001226] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:26:53.097-04:00 [001227] X11 active-window-change old='0x0' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:53.239-04:00 [001228] PLAYBACK finished event='window-unminimized' pid=93052 exit_code=0 playback_total_ms=970.1 generation=68 window_id='0x3600005'
2026-12-17T19:26:53.292-04:00 [001229] PLAYBACK finished event='window-unminimized' pid=93054 exit_code=0 playback_total_ms=1020.3 generation=70 window_id='0x4800017'
2026-12-17T19:26:53.311-04:00 [001230] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0xd2318e
2026-12-17T19:26:53.311-04:00 [001231] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:53.312-04:00 [001232] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:53.313-04:00 [001233] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:53.317-04:00 [001234] X11 window-state source=WM_STATE-value id=0x320001c iconic=True raw='window state: Iconic'
2026-12-17T19:26:53.317-04:00 [001235] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Iconic' count=28
2026-12-17T19:26:53.316-04:00 [001236] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:53.316-04:00 [001237] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:53.317-04:00 [001238] X11 window-state source=WM_STATE-value id=0x4800017 iconic=True raw='window state: Iconic'
2026-12-17T19:26:53.318-04:00 [001239] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Iconic' count=29
2026-12-17T19:26:53.318-04:00 [001240] PLAYBACK finished event='window-unminimized' pid=93053 exit_code=0 playback_total_ms=1048.0 generation=69 window_id='0x320001c'
2026-12-17T19:26:53.318-04:00 [001241] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=77
2026-12-17T19:26:53.317-04:00 [001242] X11 window-state source=WM_STATE-value id=0x3600005 iconic=True raw='window state: Iconic'
2026-12-17T19:26:53.320-04:00 [001243] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Iconic' count=30
2026-12-17T19:26:53.321-04:00 [001244] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=79
2026-12-17T19:26:53.320-04:00 [001245] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=78
2026-12-17T19:26:53.321-04:00 [001246] QUEUE enqueued event='window-minimized' generation=78 window_id='0x4800017' pending=2 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:53.321-04:00 [001247] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:26:53.321-04:00 [001248] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:53.320-04:00 [001249] QUEUE enqueued event='window-minimized' generation=77 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:53.321-04:00 [001250] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:26:53.321-04:00 [001251] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:53.321-04:00 [001252] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93089 latency_ms=4.4 generation=77 window_id='0x320001c' active_players=7 overlap=allowed
2026-12-17T19:26:53.321-04:00 [001253] QUEUE enqueued event='window-minimized' generation=79 window_id='0x3600005' pending=2 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:53.322-04:00 [001254] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:26:53.322-04:00 [001255] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:53.325-04:00 [001256] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93090 latency_ms=6.9 generation=78 window_id='0x4800017' active_players=8 overlap=allowed
2026-12-17T19:26:53.328-04:00 [001257] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93091 latency_ms=7.7 generation=79 window_id='0x3600005' active_players=9 overlap=allowed
2026-12-17T19:26:53.362-04:00 [001258] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:26:53.363-04:00 [001259] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:53.366-04:00 [001260] X11 active-window-change old='0x0' new='0x1000020' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:53.464-04:00 [001261] PLAYBACK finished event='window-minimized' pid=93066 exit_code=0 playback_total_ms=800.8 generation=71 window_id='0x3600005'
2026-12-17T19:26:53.488-04:00 [001262] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0xd2322d
2026-12-17T19:26:53.491-04:00 [001263] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:53.491-04:00 [001264] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:53.491-04:00 [001265] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:53.494-04:00 [001266] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR'
2026-12-17T19:26:53.497-04:00 [001267] X11 active-window-change old='0x1000020' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:53.498-04:00 [001268] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:26:53.499-04:00 [001269] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Normal' count=26
2026-12-17T19:26:53.499-04:00 [001270] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=80
2026-12-17T19:26:53.499-04:00 [001271] QUEUE enqueued event='window-unminimized' generation=80 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:53.499-04:00 [001272] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:26:53.499-04:00 [001273] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:53.499-04:00 [001274] X11 window-state source=WM_STATE-value id=0x3600005 iconic=False raw='window state: Normal'
2026-12-17T19:26:53.500-04:00 [001275] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Normal' count=27
2026-12-17T19:26:53.500-04:00 [001276] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=81
2026-12-17T19:26:53.500-04:00 [001277] QUEUE enqueued event='window-unminimized' generation=81 window_id='0x3600005' pending=2 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:53.500-04:00 [001278] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:26:53.500-04:00 [001279] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:53.499-04:00 [001280] X11 window-state source=WM_STATE-value id=0x4800017 iconic=False raw='window state: Normal'
2026-12-17T19:26:53.500-04:00 [001281] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Normal' count=28
2026-12-17T19:26:53.500-04:00 [001282] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=82
2026-12-17T19:26:53.500-04:00 [001283] QUEUE enqueued event='window-unminimized' generation=82 window_id='0x4800017' pending=3 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:53.500-04:00 [001284] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:26:53.500-04:00 [001285] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:53.501-04:00 [001286] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93099 latency_ms=2.2 generation=80 window_id='0x320001c' active_players=9 overlap=allowed
2026-12-17T19:26:53.504-04:00 [001287] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93100 latency_ms=4.4 generation=81 window_id='0x3600005' active_players=10 overlap=allowed
2026-12-17T19:26:53.511-04:00 [001288] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93101 latency_ms=10.4 generation=82 window_id='0x4800017' active_players=11 overlap=allowed
2026-12-17T19:26:53.537-04:00 [001289] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:26:53.554-04:00 [001290] PLAYBACK finished event='window-minimized' pid=93067 exit_code=0 playback_total_ms=884.7 generation=72 window_id='0x4800017'
2026-12-17T19:26:53.563-04:00 [001291] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:53.564-04:00 [001292] X11 active-window-change old='0x0' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:53.596-04:00 [001293] PLAYBACK finished event='window-minimized' pid=93070 exit_code=0 playback_total_ms=930.7 generation=73 window_id='0x320001c'
2026-12-17T19:26:53.675-04:00 [001294] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:53.675-04:00 [001295] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0xd232e3
2026-12-17T19:26:53.677-04:00 [001296] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:53.682-04:00 [001297] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:53.682-04:00 [001298] X11 window-state source=WM_STATE-value id=0x3600005 iconic=True raw='window state: Iconic'
2026-12-17T19:26:53.682-04:00 [001299] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Iconic' count=31
2026-12-17T19:26:53.682-04:00 [001300] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=83
2026-12-17T19:26:53.682-04:00 [001301] QUEUE enqueued event='window-minimized' generation=83 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:53.682-04:00 [001302] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:26:53.684-04:00 [001303] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93110 latency_ms=1.5 generation=83 window_id='0x3600005' active_players=10 overlap=allowed
2026-12-17T19:26:53.689-04:00 [001304] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:53.690-04:00 [001305] X11 window-state source=WM_STATE-value id=0x4800017 iconic=True raw='window state: Iconic'
2026-12-17T19:26:53.690-04:00 [001306] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Iconic' count=32
2026-12-17T19:26:53.690-04:00 [001307] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=84
2026-12-17T19:26:53.690-04:00 [001308] QUEUE enqueued event='window-minimized' generation=84 window_id='0x4800017' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:53.690-04:00 [001309] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:26:53.691-04:00 [001310] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93111 latency_ms=1.6 generation=84 window_id='0x4800017' active_players=11 overlap=allowed
2026-12-17T19:26:53.702-04:00 [001311] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:53.703-04:00 [001312] X11 window-state source=WM_STATE-value id=0x320001c iconic=True raw='window state: Iconic'
2026-12-17T19:26:53.703-04:00 [001313] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Iconic' count=33
2026-12-17T19:26:53.703-04:00 [001314] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:53.703-04:00 [001315] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:53.703-04:00 [001316] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=85
2026-12-17T19:26:53.703-04:00 [001317] QUEUE enqueued event='window-minimized' generation=85 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:53.703-04:00 [001318] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:26:53.703-04:00 [001319] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:53.717-04:00 [001320] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93112 latency_ms=14.3 generation=85 window_id='0x320001c' active_players=12 overlap=allowed
2026-12-17T19:26:53.731-04:00 [001321] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:26:53.731-04:00 [001322] X11 active-window-change old='0x0' new='0x1000020' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:53.743-04:00 [001323] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:53.842-04:00 [001324] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0xd233a6
2026-12-17T19:26:53.843-04:00 [001325] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:53.843-04:00 [001326] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:53.844-04:00 [001327] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:53.850-04:00 [001328] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR'
2026-12-17T19:26:53.850-04:00 [001329] X11 active-window-change old='0x1000020' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:53.853-04:00 [001330] X11 window-state source=WM_STATE-value id=0x3600005 iconic=False raw='window state: Normal'
2026-12-17T19:26:53.856-04:00 [001331] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:26:53.863-04:00 [001332] X11 window-state source=WM_STATE-value id=0x4800017 iconic=False raw='window state: Normal'
2026-12-17T19:26:53.871-04:00 [001333] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Normal' count=31
2026-12-17T19:26:53.872-04:00 [001334] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=86
2026-12-17T19:26:53.871-04:00 [001335] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Normal' count=29
2026-12-17T19:26:53.871-04:00 [001336] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Normal' count=30
2026-12-17T19:26:53.873-04:00 [001337] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=87
2026-12-17T19:26:53.873-04:00 [001338] QUEUE enqueued event='window-unminimized' generation=87 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:53.873-04:00 [001339] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:26:53.873-04:00 [001340] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:53.873-04:00 [001341] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=88
2026-12-17T19:26:53.873-04:00 [001342] QUEUE enqueued event='window-unminimized' generation=88 window_id='0x3600005' pending=2 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:53.873-04:00 [001343] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:26:53.873-04:00 [001344] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:53.873-04:00 [001345] QUEUE enqueued event='window-unminimized' generation=86 window_id='0x4800017' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:53.874-04:00 [001346] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:26:53.874-04:00 [001347] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:53.885-04:00 [001348] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:26:53.886-04:00 [001349] X11 active-window-change old='0x0' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:53.887-04:00 [001350] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93119 latency_ms=15.3 generation=86 window_id='0x4800017' active_players=13 overlap=allowed
2026-12-17T19:26:53.896-04:00 [001351] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:53.903-04:00 [001352] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93120 latency_ms=31.5 generation=87 window_id='0x320001c' active_players=14 overlap=allowed
2026-12-17T19:26:53.906-04:00 [001353] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93121 latency_ms=35.7 generation=88 window_id='0x3600005' active_players=15 overlap=allowed
2026-12-17T19:26:54.039-04:00 [001354] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0xd23452
2026-12-17T19:26:54.043-04:00 [001355] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:54.043-04:00 [001356] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:54.045-04:00 [001357] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:54.049-04:00 [001358] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:54.052-04:00 [001359] X11 window-state source=WM_STATE-value id=0x4800017 iconic=True raw='window state: Iconic'
2026-12-17T19:26:54.053-04:00 [001360] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Iconic' count=34
2026-12-17T19:26:54.052-04:00 [001361] X11 window-state source=WM_STATE-value id=0x3600005 iconic=True raw='window state: Iconic'
2026-12-17T19:26:54.054-04:00 [001362] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Iconic' count=35
2026-12-17T19:26:54.054-04:00 [001363] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=89
2026-12-17T19:26:54.054-04:00 [001364] QUEUE enqueued event='window-minimized' generation=89 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:54.054-04:00 [001365] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:26:54.055-04:00 [001366] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:54.054-04:00 [001367] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=90
2026-12-17T19:26:54.057-04:00 [001368] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93131 latency_ms=3.0 generation=89 window_id='0x3600005' active_players=16 overlap=allowed
2026-12-17T19:26:54.058-04:00 [001369] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:54.059-04:00 [001370] QUEUE enqueued event='window-minimized' generation=90 window_id='0x4800017' pending=2 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:54.062-04:00 [001371] X11 window-state source=WM_STATE-value id=0x320001c iconic=True raw='window state: Iconic'
2026-12-17T19:26:54.064-04:00 [001372] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Iconic' count=36
2026-12-17T19:26:54.067-04:00 [001373] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=91
2026-12-17T19:26:54.063-04:00 [001374] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:26:54.067-04:00 [001375] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:54.066-04:00 [001376] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93132 latency_ms=12.8 generation=90 window_id='0x4800017' active_players=17 overlap=allowed
2026-12-17T19:26:54.067-04:00 [001377] PLAYBACK finished event='window-unminimized' pid=93077 exit_code=0 playback_total_ms=1025.1 generation=74 window_id='0x320001c'
2026-12-17T19:26:54.068-04:00 [001378] PLAYBACK finished event='window-unminimized' pid=93081 exit_code=0 playback_total_ms=1014.7 generation=76 window_id='0x3600005'
2026-12-17T19:26:54.067-04:00 [001379] QUEUE enqueued event='window-minimized' generation=91 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:54.068-04:00 [001380] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:26:54.068-04:00 [001381] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:54.071-04:00 [001382] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93135 latency_ms=6.4 generation=91 window_id='0x320001c' active_players=16 overlap=allowed
2026-12-17T19:26:54.093-04:00 [001383] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:26:54.093-04:00 [001384] X11 active-window-change old='0x0' new='0x1000020' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:54.094-04:00 [001385] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:54.143-04:00 [001386] PLAYBACK finished event='window-unminimized' pid=93080 exit_code=0 playback_total_ms=1090.7 generation=75 window_id='0x4800017'
2026-12-17T19:26:54.151-04:00 [001387] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0xd234cc
2026-12-17T19:26:54.151-04:00 [001388] X11 active-window-change old='0x1000020' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:54.159-04:00 [001389] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:54.161-04:00 [001390] X11 window-state source=WM_STATE-value id=0x4800017 iconic=False raw='window state: Normal'
2026-12-17T19:26:54.161-04:00 [001391] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Normal' count=32
2026-12-17T19:26:54.161-04:00 [001392] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=92
2026-12-17T19:26:54.161-04:00 [001393] QUEUE enqueued event='window-unminimized' generation=92 window_id='0x4800017' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:54.161-04:00 [001394] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:26:54.161-04:00 [001395] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:54.160-04:00 [001396] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR'
2026-12-17T19:26:54.163-04:00 [001397] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93145 latency_ms=1.7 generation=92 window_id='0x4800017' active_players=16 overlap=allowed
2026-12-17T19:26:54.160-04:00 [001398] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:54.164-04:00 [001399] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:26:54.164-04:00 [001400] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Normal' count=33
2026-12-17T19:26:54.164-04:00 [001401] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=93
2026-12-17T19:26:54.164-04:00 [001402] QUEUE enqueued event='window-unminimized' generation=93 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:54.164-04:00 [001403] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:26:54.164-04:00 [001404] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:54.160-04:00 [001405] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:54.167-04:00 [001406] X11 window-state source=WM_STATE-value id=0x3600005 iconic=False raw='window state: Normal'
2026-12-17T19:26:54.167-04:00 [001407] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Normal' count=34
2026-12-17T19:26:54.168-04:00 [001408] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93146 latency_ms=3.7 generation=93 window_id='0x320001c' active_players=17 overlap=allowed
2026-12-17T19:26:54.172-04:00 [001409] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93147 latency_ms=5.0 generation=94 window_id='0x3600005' active_players=18 overlap=allowed
2026-12-17T19:26:54.170-04:00 [001410] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=94
2026-12-17T19:26:54.175-04:00 [001411] QUEUE enqueued event='window-unminimized' generation=94 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:54.175-04:00 [001412] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:26:54.175-04:00 [001413] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:54.199-04:00 [001414] PLAYBACK finished event='window-minimized' pid=93089 exit_code=0 playback_total_ms=881.6 generation=77 window_id='0x320001c'
2026-12-17T19:26:54.204-04:00 [001415] PLAYBACK finished event='window-minimized' pid=93091 exit_code=0 playback_total_ms=883.7 generation=79 window_id='0x3600005'
2026-12-17T19:26:54.205-04:00 [001416] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:26:54.205-04:00 [001417] X11 active-window-change old='0x0' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:54.228-04:00 [001418] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:54.257-04:00 [001419] PLAYBACK finished event='window-minimized' pid=93090 exit_code=0 playback_total_ms=939.5 generation=78 window_id='0x4800017'
2026-12-17T19:26:54.326-04:00 [001420] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0xd2357f
2026-12-17T19:26:54.327-04:00 [001421] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:54.328-04:00 [001422] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:54.329-04:00 [001423] X11 window-state source=WM_STATE-value id=0x3600005 iconic=True raw='window state: Iconic'
2026-12-17T19:26:54.332-04:00 [001424] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Iconic' count=37
2026-12-17T19:26:54.333-04:00 [001425] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:54.334-04:00 [001426] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=95
2026-12-17T19:26:54.335-04:00 [001427] QUEUE enqueued event='window-minimized' generation=95 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:54.335-04:00 [001428] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:26:54.336-04:00 [001429] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:54.335-04:00 [001430] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93157 latency_ms=3.5 generation=95 window_id='0x3600005' active_players=16 overlap=allowed
2026-12-17T19:26:54.368-04:00 [001431] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:26:54.372-04:00 [001432] X11 active-window-change old='0x0' new='0x1000020' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:54.371-04:00 [001433] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:54.371-04:00 [001434] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:54.371-04:00 [001435] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:54.374-04:00 [001436] X11 window-state source=WM_STATE-value id=0x4800017 iconic=True raw='window state: Iconic'
2026-12-17T19:26:54.378-04:00 [001437] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Iconic' count=38
2026-12-17T19:26:54.377-04:00 [001438] X11 window-state source=WM_STATE-value id=0x320001c iconic=True raw='window state: Iconic'
2026-12-17T19:26:54.381-04:00 [001439] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=96
2026-12-17T19:26:54.384-04:00 [001440] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Iconic' count=39
2026-12-17T19:26:54.386-04:00 [001441] QUEUE enqueued event='window-minimized' generation=96 window_id='0x4800017' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:54.386-04:00 [001442] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93160 latency_ms=8.4 generation=96 window_id='0x4800017' active_players=17 overlap=allowed
2026-12-17T19:26:54.388-04:00 [001443] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=97
2026-12-17T19:26:54.393-04:00 [001444] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:26:54.402-04:00 [001445] QUEUE enqueued event='window-minimized' generation=97 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:54.404-04:00 [001446] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93161 latency_ms=20.0 generation=97 window_id='0x320001c' active_players=18 overlap=allowed
2026-12-17T19:26:54.404-04:00 [001447] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:54.407-04:00 [001448] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:26:54.409-04:00 [001449] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:54.460-04:00 [001450] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:54.462-04:00 [001451] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:54.463-04:00 [001452] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0xd23611
2026-12-17T19:26:54.464-04:00 [001453] X11 window-state source=WM_STATE-value id=0x3600005 iconic=False raw='window state: Normal'
2026-12-17T19:26:54.465-04:00 [001454] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:26:54.467-04:00 [001455] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Normal' count=36
2026-12-17T19:26:54.467-04:00 [001456] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Normal' count=35
2026-12-17T19:26:54.466-04:00 [001457] X11 active-window-change old='0x1000020' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:54.467-04:00 [001458] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=98
2026-12-17T19:26:54.468-04:00 [001459] QUEUE enqueued event='window-unminimized' generation=98 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:54.468-04:00 [001460] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:26:54.468-04:00 [001461] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=99
2026-12-17T19:26:54.469-04:00 [001462] QUEUE enqueued event='window-unminimized' generation=99 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:54.469-04:00 [001463] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:26:54.468-04:00 [001464] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93166 latency_ms=1.1 generation=98 window_id='0x3600005' active_players=19 overlap=allowed
2026-12-17T19:26:54.469-04:00 [001465] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:54.469-04:00 [001466] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:54.471-04:00 [001467] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93167 latency_ms=4.2 generation=99 window_id='0x320001c' active_players=20 overlap=allowed
2026-12-17T19:26:54.495-04:00 [001468] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:54.495-04:00 [001469] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:26:54.497-04:00 [001470] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR'
2026-12-17T19:26:54.497-04:00 [001471] X11 window-state source=WM_STATE-value id=0x4800017 iconic=False raw='window state: Normal'
2026-12-17T19:26:54.499-04:00 [001472] X11 active-window-change old='0x0' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:54.504-04:00 [001473] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:54.513-04:00 [001474] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Normal' count=37
2026-12-17T19:26:54.517-04:00 [001475] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=100
2026-12-17T19:26:54.517-04:00 [001476] QUEUE enqueued event='window-unminimized' generation=100 window_id='0x4800017' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:54.517-04:00 [001477] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:26:54.517-04:00 [001478] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:54.524-04:00 [001479] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93172 latency_ms=11.0 generation=100 window_id='0x4800017' active_players=21 overlap=allowed
2026-12-17T19:26:54.602-04:00 [001480] PLAYBACK finished event='window-unminimized' pid=93100 exit_code=0 playback_total_ms=1102.1 generation=81 window_id='0x3600005'
2026-12-17T19:26:54.633-04:00 [001481] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:54.636-04:00 [001482] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:54.640-04:00 [001483] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0xd236bd
2026-12-17T19:26:54.644-04:00 [001484] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:54.647-04:00 [001485] X11 window-state source=WM_STATE-value id=0x3600005 iconic=True raw='window state: Iconic'
2026-12-17T19:26:54.649-04:00 [001486] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:54.653-04:00 [001487] PLAYBACK finished event='window-minimized' pid=93112 exit_code=0 playback_total_ms=950.8 generation=85 window_id='0x320001c'
2026-12-17T19:26:54.654-04:00 [001488] X11 window-state source=WM_STATE-value id=0x4800017 iconic=True raw='window state: Iconic'
2026-12-17T19:26:54.655-04:00 [001489] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:54.655-04:00 [001490] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Iconic' count=40
2026-12-17T19:26:54.658-04:00 [001491] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=101
2026-12-17T19:26:54.658-04:00 [001492] QUEUE enqueued event='window-minimized' generation=101 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:54.657-04:00 [001493] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Iconic' count=41
2026-12-17T19:26:54.658-04:00 [001494] X11 window-state source=WM_STATE-value id=0x320001c iconic=True raw='window state: Iconic'
2026-12-17T19:26:54.661-04:00 [001495] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Iconic' count=42
2026-12-17T19:26:54.659-04:00 [001496] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93178 latency_ms=4.4 generation=101 window_id='0x3600005' active_players=20 overlap=allowed
2026-12-17T19:26:54.659-04:00 [001497] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=102
2026-12-17T19:26:54.659-04:00 [001498] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:26:54.663-04:00 [001499] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:54.662-04:00 [001500] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=103
2026-12-17T19:26:54.663-04:00 [001501] QUEUE enqueued event='window-minimized' generation=103 window_id='0x320001c' pending=2 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:54.662-04:00 [001502] PLAYBACK finished event='window-unminimized' pid=93101 exit_code=0 playback_total_ms=1162.2 generation=82 window_id='0x4800017'
2026-12-17T19:26:54.663-04:00 [001503] QUEUE enqueued event='window-minimized' generation=102 window_id='0x4800017' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:54.665-04:00 [001504] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:26:54.670-04:00 [001505] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:26:54.673-04:00 [001506] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:54.672-04:00 [001507] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93179 latency_ms=15.0 generation=102 window_id='0x4800017' active_players=20 overlap=allowed
2026-12-17T19:26:54.673-04:00 [001508] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:54.677-04:00 [001509] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93180 latency_ms=17.3 generation=103 window_id='0x320001c' active_players=21 overlap=allowed
2026-12-17T19:26:54.695-04:00 [001510] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:54.701-04:00 [001511] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:26:54.702-04:00 [001512] X11 active-window-change old='0x0' new='0x1000020' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:54.711-04:00 [001513] PLAYBACK finished event='window-unminimized' pid=93099 exit_code=0 playback_total_ms=1211.6 generation=80 window_id='0x320001c'
2026-12-17T19:26:54.777-04:00 [001514] PLAYBACK finished event='window-minimized' pid=93111 exit_code=0 playback_total_ms=1087.8 generation=84 window_id='0x4800017'
2026-12-17T19:26:54.835-04:00 [001515] PLAYBACK finished event='window-minimized' pid=93110 exit_code=0 playback_total_ms=1153.1 generation=83 window_id='0x3600005'
2026-12-17T19:26:54.840-04:00 [001516] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:54.840-04:00 [001517] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0xd23777
2026-12-17T19:26:54.842-04:00 [001518] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR'
2026-12-17T19:26:54.843-04:00 [001519] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:54.845-04:00 [001520] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:54.856-04:00 [001521] X11 window-state source=WM_STATE-value id=0x3600005 iconic=False raw='window state: Normal'
2026-12-17T19:26:54.861-04:00 [001522] X11 active-window-change old='0x1000020' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:54.865-04:00 [001523] X11 window-state source=WM_STATE-value id=0x4800017 iconic=False raw='window state: Normal'
2026-12-17T19:26:54.866-04:00 [001524] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Normal' count=39
2026-12-17T19:26:54.866-04:00 [001525] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=104
2026-12-17T19:26:54.866-04:00 [001526] QUEUE enqueued event='window-unminimized' generation=104 window_id='0x4800017' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:54.866-04:00 [001527] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:26:54.866-04:00 [001528] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:54.865-04:00 [001529] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:26:54.867-04:00 [001530] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Normal' count=40
2026-12-17T19:26:54.867-04:00 [001531] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=105
2026-12-17T19:26:54.867-04:00 [001532] QUEUE enqueued event='window-unminimized' generation=105 window_id='0x320001c' pending=2 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:54.867-04:00 [001533] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:26:54.868-04:00 [001534] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:54.866-04:00 [001535] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Normal' count=38
2026-12-17T19:26:54.870-04:00 [001536] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=106
2026-12-17T19:26:54.870-04:00 [001537] QUEUE enqueued event='window-unminimized' generation=106 window_id='0x3600005' pending=3 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:54.870-04:00 [001538] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:26:54.870-04:00 [001539] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:54.889-04:00 [001540] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93191 latency_ms=22.9 generation=104 window_id='0x4800017' active_players=19 overlap=allowed
2026-12-17T19:26:54.892-04:00 [001541] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:26:54.895-04:00 [001542] X11 active-window-change old='0x0' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:54.901-04:00 [001543] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:54.914-04:00 [001544] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93193 latency_ms=47.0 generation=105 window_id='0x320001c' active_players=20 overlap=allowed
2026-12-17T19:26:54.927-04:00 [001545] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93197 latency_ms=61.2 generation=106 window_id='0x3600005' active_players=21 overlap=allowed
2026-12-17T19:26:55.028-04:00 [001546] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:55.032-04:00 [001547] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:55.033-04:00 [001548] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:55.037-04:00 [001549] X11 window-state source=WM_STATE-value id=0x320001c iconic=True raw='window state: Iconic'
2026-12-17T19:26:55.040-04:00 [001550] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0xd2383a
2026-12-17T19:26:55.042-04:00 [001551] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:55.045-04:00 [001552] X11 window-state source=WM_STATE-value id=0x4800017 iconic=True raw='window state: Iconic'
2026-12-17T19:26:55.052-04:00 [001553] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Iconic' count=43
2026-12-17T19:26:55.058-04:00 [001554] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:55.061-04:00 [001555] X11 window-state source=WM_STATE-value id=0x3600005 iconic=True raw='window state: Iconic'
2026-12-17T19:26:55.062-04:00 [001556] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Iconic' count=44
2026-12-17T19:26:55.062-04:00 [001557] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=107
2026-12-17T19:26:55.063-04:00 [001558] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Iconic' count=45
2026-12-17T19:26:55.064-04:00 [001559] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=109
2026-12-17T19:26:55.064-04:00 [001560] QUEUE enqueued event='window-minimized' generation=109 window_id='0x3600005' pending=2 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:55.064-04:00 [001561] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:26:55.063-04:00 [001562] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93202 latency_ms=11.3 generation=107 window_id='0x320001c' active_players=22 overlap=allowed
2026-12-17T19:26:55.064-04:00 [001563] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=108
2026-12-17T19:26:55.068-04:00 [001564] QUEUE enqueued event='window-minimized' generation=108 window_id='0x4800017' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:55.064-04:00 [001565] QUEUE enqueued event='window-minimized' generation=107 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:55.068-04:00 [001566] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:26:55.069-04:00 [001567] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:55.068-04:00 [001568] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:55.068-04:00 [001569] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:26:55.069-04:00 [001570] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:55.071-04:00 [001571] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93203 latency_ms=9.1 generation=108 window_id='0x4800017' active_players=23 overlap=allowed
2026-12-17T19:26:55.072-04:00 [001572] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93204 latency_ms=9.7 generation=109 window_id='0x3600005' active_players=24 overlap=allowed
2026-12-17T19:26:55.080-04:00 [001573] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:26:55.081-04:00 [001574] X11 active-window-change old='0x0' new='0x1000020' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:55.081-04:00 [001575] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:55.287-04:00 [001576] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:55.287-04:00 [001577] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:55.288-04:00 [001578] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0xd23934
2026-12-17T19:26:55.288-04:00 [001579] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR'
2026-12-17T19:26:55.292-04:00 [001580] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:55.292-04:00 [001581] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:26:55.294-04:00 [001582] X11 window-state source=WM_STATE-value id=0x4800017 iconic=False raw='window state: Normal'
2026-12-17T19:26:55.294-04:00 [001583] X11 active-window-change old='0x1000020' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:55.299-04:00 [001584] X11 window-state source=WM_STATE-value id=0x3600005 iconic=False raw='window state: Normal'
2026-12-17T19:26:55.300-04:00 [001585] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Normal' count=43
2026-12-17T19:26:55.300-04:00 [001586] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Normal' count=42
2026-12-17T19:26:55.301-04:00 [001587] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=110
2026-12-17T19:26:55.301-04:00 [001588] QUEUE enqueued event='window-unminimized' generation=110 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:55.301-04:00 [001589] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:26:55.301-04:00 [001590] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:55.301-04:00 [001591] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=111
2026-12-17T19:26:55.301-04:00 [001592] QUEUE enqueued event='window-unminimized' generation=111 window_id='0x4800017' pending=2 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:55.301-04:00 [001593] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:26:55.302-04:00 [001594] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:55.300-04:00 [001595] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Normal' count=41
2026-12-17T19:26:55.302-04:00 [001596] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=112
2026-12-17T19:26:55.302-04:00 [001597] QUEUE enqueued event='window-unminimized' generation=112 window_id='0x320001c' pending=3 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:55.302-04:00 [001598] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:26:55.302-04:00 [001599] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:55.303-04:00 [001600] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93213 latency_ms=3.1 generation=110 window_id='0x3600005' active_players=25 overlap=allowed
2026-12-17T19:26:55.307-04:00 [001601] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93214 latency_ms=6.6 generation=111 window_id='0x4800017' active_players=26 overlap=allowed
2026-12-17T19:26:55.312-04:00 [001602] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93215 latency_ms=12.6 generation=112 window_id='0x320001c' active_players=27 overlap=allowed
2026-12-17T19:26:55.331-04:00 [001603] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:26:55.335-04:00 [001604] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:55.343-04:00 [001605] X11 active-window-change old='0x0' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:55.503-04:00 [001606] PLAYBACK finished event='window-unminimized' pid=93121 exit_code=0 playback_total_ms=1632.5 generation=88 window_id='0x3600005'
2026-12-17T19:26:55.633-04:00 [001607] PLAYBACK finished event='window-unminimized' pid=93119 exit_code=0 playback_total_ms=1761.9 generation=86 window_id='0x4800017'
2026-12-17T19:26:55.662-04:00 [001608] PLAYBACK finished event='window-minimized' pid=93131 exit_code=0 playback_total_ms=1608.6 generation=89 window_id='0x3600005'
2026-12-17T19:26:55.695-04:00 [001609] PLAYBACK finished event='window-unminimized' pid=93120 exit_code=0 playback_total_ms=1820.5 generation=87 window_id='0x320001c'
2026-12-17T19:26:55.877-04:00 [001610] PLAYBACK finished event='window-minimized' pid=93135 exit_code=0 playback_total_ms=1812.4 generation=91 window_id='0x320001c'
2026-12-17T19:26:55.953-04:00 [001611] PLAYBACK finished event='window-minimized' pid=93132 exit_code=0 playback_total_ms=1899.9 generation=90 window_id='0x4800017'
2026-12-17T19:26:56.160-04:00 [001612] PLAYBACK finished event='window-minimized' pid=93157 exit_code=0 playback_total_ms=1827.8 generation=95 window_id='0x3600005'
2026-12-17T19:26:56.160-04:00 [001613] PLAYBACK finished event='window-minimized' pid=93160 exit_code=0 playback_total_ms=1782.6 generation=96 window_id='0x4800017'
2026-12-17T19:26:56.186-04:00 [001614] PLAYBACK finished event='window-unminimized' pid=93145 exit_code=0 playback_total_ms=2025.5 generation=92 window_id='0x4800017'
2026-12-17T19:26:56.212-04:00 [001615] PLAYBACK finished event='window-unminimized' pid=93147 exit_code=0 playback_total_ms=2044.6 generation=94 window_id='0x3600005'
2026-12-17T19:26:56.213-04:00 [001616] PLAYBACK finished event='window-minimized' pid=93161 exit_code=0 playback_total_ms=1828.5 generation=97 window_id='0x320001c'
2026-12-17T19:26:56.263-04:00 [001617] PLAYBACK finished event='window-unminimized' pid=93146 exit_code=0 playback_total_ms=2099.4 generation=93 window_id='0x320001c'
2026-12-17T19:26:56.416-04:00 [001618] PLAYBACK finished event='window-unminimized' pid=93166 exit_code=0 playback_total_ms=1949.7 generation=98 window_id='0x3600005'
2026-12-17T19:26:56.468-04:00 [001619] PLAYBACK finished event='window-minimized' pid=93178 exit_code=0 playback_total_ms=1813.1 generation=101 window_id='0x3600005'
2026-12-17T19:26:56.494-04:00 [001620] PLAYBACK finished event='window-unminimized' pid=93167 exit_code=0 playback_total_ms=2026.6 generation=99 window_id='0x320001c'
2026-12-17T19:26:56.495-04:00 [001621] PLAYBACK finished event='window-minimized' pid=93180 exit_code=0 playback_total_ms=1835.2 generation=103 window_id='0x320001c'
2026-12-17T19:26:56.521-04:00 [001622] PLAYBACK finished event='window-unminimized' pid=93172 exit_code=0 playback_total_ms=2007.8 generation=100 window_id='0x4800017'
2026-12-17T19:26:56.521-04:00 [001623] PLAYBACK finished event='window-minimized' pid=93179 exit_code=0 playback_total_ms=1864.0 generation=102 window_id='0x4800017'
2026-12-17T19:26:56.573-04:00 [001624] PLAYBACK finished event='window-minimized' pid=93202 exit_code=0 playback_total_ms=1521.2 generation=107 window_id='0x320001c'
2026-12-17T19:26:56.574-04:00 [001625] PLAYBACK finished event='window-minimized' pid=93203 exit_code=0 playback_total_ms=1512.5 generation=108 window_id='0x4800017'
2026-12-17T19:26:56.599-04:00 [001626] PLAYBACK finished event='window-minimized' pid=93204 exit_code=0 playback_total_ms=1536.7 generation=109 window_id='0x3600005'
2026-12-17T19:26:56.675-04:00 [001627] PLAYBACK finished event='window-unminimized' pid=93191 exit_code=0 playback_total_ms=1809.4 generation=104 window_id='0x4800017'
2026-12-17T19:26:56.701-04:00 [001628] PLAYBACK finished event='window-unminimized' pid=93193 exit_code=0 playback_total_ms=1833.7 generation=105 window_id='0x320001c'
2026-12-17T19:26:56.701-04:00 [001629] PLAYBACK finished event='window-unminimized' pid=93197 exit_code=0 playback_total_ms=1835.5 generation=106 window_id='0x3600005'
2026-12-17T19:26:56.720-04:00 [001630] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:56.720-04:00 [001631] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:56.721-04:00 [001632] X11 window-state source=WM_STATE-value id=0x4800017 iconic=True raw='window state: Iconic'
2026-12-17T19:26:56.722-04:00 [001633] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Iconic' count=46
2026-12-17T19:26:56.725-04:00 [001634] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=113
2026-12-17T19:26:56.728-04:00 [001635] QUEUE enqueued event='window-minimized' generation=113 window_id='0x4800017' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:56.728-04:00 [001636] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:56.729-04:00 [001637] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0xd23e7b
2026-12-17T19:26:56.731-04:00 [001638] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93255 latency_ms=9.1 generation=113 window_id='0x4800017' active_players=4 overlap=allowed
2026-12-17T19:26:56.732-04:00 [001639] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:56.733-04:00 [001640] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:26:56.735-04:00 [001641] X11 window-state source=WM_STATE-value id=0x3600005 iconic=True raw='window state: Iconic'
2026-12-17T19:26:56.736-04:00 [001642] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:56.737-04:00 [001643] X11 window-state source=WM_STATE-value id=0x320001c iconic=True raw='window state: Iconic'
2026-12-17T19:26:56.737-04:00 [001644] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Iconic' count=48
2026-12-17T19:26:56.737-04:00 [001645] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Iconic' count=47
2026-12-17T19:26:56.738-04:00 [001646] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=115
2026-12-17T19:26:56.739-04:00 [001647] QUEUE enqueued event='window-minimized' generation=115 window_id='0x3600005' pending=2 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:56.737-04:00 [001648] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:56.738-04:00 [001649] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=114
2026-12-17T19:26:56.739-04:00 [001650] QUEUE enqueued event='window-minimized' generation=114 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:56.740-04:00 [001651] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:26:56.739-04:00 [001652] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:26:56.740-04:00 [001653] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93256 latency_ms=2.4 generation=114 window_id='0x320001c' active_players=5 overlap=allowed
2026-12-17T19:26:56.740-04:00 [001654] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:56.741-04:00 [001655] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93257 latency_ms=4.0 generation=115 window_id='0x3600005' active_players=6 overlap=allowed
2026-12-17T19:26:56.744-04:00 [001656] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:56.744-04:00 [001657] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:26:56.746-04:00 [001658] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x1000020, 0x0
2026-12-17T19:26:56.746-04:00 [001659] X11 active-window-change old='0x0' new='0x1000020' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:56.768-04:00 [001660] PLAYBACK finished event='window-unminimized' pid=93213 exit_code=0 playback_total_ms=1468.0 generation=110 window_id='0x3600005'
2026-12-17T19:26:56.774-04:00 [001661] PLAYBACK finished event='window-unminimized' pid=93214 exit_code=0 playback_total_ms=1473.6 generation=111 window_id='0x4800017'
2026-12-17T19:26:56.799-04:00 [001662] PLAYBACK finished event='window-unminimized' pid=93215 exit_code=0 playback_total_ms=1499.7 generation=112 window_id='0x320001c'
2026-12-17T19:26:57.734-04:00 [001663] PLAYBACK finished event='window-minimized' pid=93257 exit_code=0 playback_total_ms=997.1 generation=115 window_id='0x3600005'
2026-12-17T19:26:57.759-04:00 [001664] PLAYBACK finished event='window-minimized' pid=93255 exit_code=0 playback_total_ms=1037.8 generation=113 window_id='0x4800017'
2026-12-17T19:26:57.785-04:00 [001665] PLAYBACK finished event='window-minimized' pid=93256 exit_code=0 playback_total_ms=1047.5 generation=114 window_id='0x320001c'
2026-12-17T19:26:57.786-04:00 [001666] X11 window-state source=WM_STATE-header id=0x4800017 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:57.786-04:00 [001667] X11 window-state source=WM_STATE-value id=0x4800017 iconic=False raw='window state: Normal'
2026-12-17T19:26:57.786-04:00 [001668] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x4800017; window state: Normal' count=44
2026-12-17T19:26:57.786-04:00 [001669] X11 window-state source=WM_STATE-header id=0x3600005 raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:57.786-04:00 [001670] X11 window-state source=WM_STATE-value id=0x3600005 iconic=False raw='window state: Normal'
2026-12-17T19:26:57.786-04:00 [001671] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3600005; window state: Normal' count=45
2026-12-17T19:26:57.787-04:00 [001672] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=116
2026-12-17T19:26:57.787-04:00 [001673] QUEUE enqueued event='window-unminimized' generation=116 window_id='0x3600005' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:57.787-04:00 [001674] X11 window-state auxiliary id=0x3600005 raw='icon window: 0x0'
2026-12-17T19:26:57.787-04:00 [001675] X11 window-state source=NET_WM_STATE id=0x3600005 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:57.787-04:00 [001676] X11 window-state source=NET_WM_STATE id=0x1000020 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_STICKY, _NET_WM_STATE_SKIP_PAGER, _NET_WM_STATE_SKIP_TASKBAR'
2026-12-17T19:26:57.788-04:00 [001677] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:26:57.788-04:00 [001678] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:26:57.788-04:00 [001679] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=117
2026-12-17T19:26:57.788-04:00 [001680] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0xd24299
2026-12-17T19:26:57.791-04:00 [001681] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93276 latency_ms=4.6 generation=116 window_id='0x3600005' active_players=1 overlap=allowed
2026-12-17T19:26:57.795-04:00 [001682] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Normal' count=46
2026-12-17T19:26:57.796-04:00 [001683] QUEUE enqueued event='window-unminimized' generation=117 window_id='0x4800017' pending=2 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:57.798-04:00 [001684] X11 active-window-change old='0x1000020' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:57.808-04:00 [001685] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93277 latency_ms=22.0 generation=117 window_id='0x4800017' active_players=2 overlap=allowed
2026-12-17T19:26:57.811-04:00 [001686] X11 window-state auxiliary id=0x4800017 raw='icon window: 0x0'
2026-12-17T19:26:57.813-04:00 [001687] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=118
2026-12-17T19:26:57.816-04:00 [001688] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93278 latency_ms=20.8 generation=118 window_id='0x320001c' active_players=3 overlap=allowed
2026-12-17T19:26:57.817-04:00 [001689] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:57.823-04:00 [001690] QUEUE enqueued event='window-unminimized' generation=118 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:26:57.823-04:00 [001691] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:26:57.826-04:00 [001692] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:57.869-04:00 [001693] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:26:57.870-04:00 [001694] X11 active-window-change old='0x0' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:57.870-04:00 [001695] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:26:58.269-04:00 [001696] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x320001c, 0x16005c9
2026-12-17T19:26:58.310-04:00 [001697] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:26:58.336-04:00 [001698] X11 window-lifecycle-suppressed id=0x16005c9 reason=non-application-surface class='wrapper-2.0 Wrapper-2.0' title='Whisker Menu' type='_NET_WM_WINDOW_TYPE(ATOM) = _NET_WM_WINDOW_TYPE_MENU'
2026-12-17T19:26:58.338-04:00 [001699] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:26:58.339-04:00 [001700] X11 active-window-change old='0x320001c' new='0x16005c9' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:58.339-04:00 [001701] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x16005c9, 0x0
2026-12-17T19:26:58.866-04:00 [001702] PLAYBACK finished event='window-unminimized' pid=93276 exit_code=0 playback_total_ms=1079.8 generation=116 window_id='0x3600005'
2026-12-17T19:26:58.917-04:00 [001703] PLAYBACK finished event='window-unminimized' pid=93277 exit_code=0 playback_total_ms=1130.7 generation=117 window_id='0x4800017'
2026-12-17T19:26:58.968-04:00 [001704] PLAYBACK finished event='window-unminimized' pid=93278 exit_code=0 playback_total_ms=1173.0 generation=118 window_id='0x320001c'
2026-12-17T19:26:59.251-04:00 [001705] X11 root-property _NET_CLIENT_LIST(WINDOW): window id # 0xe00008, 0x1000020, 0x3e00329, 0x3600005, 0x4800017, 0x3e07045, 0x320001c
2026-12-17T19:26:59.251-04:00 [001706] X11 window-close-suppressed id=0x16005c9 reason=ignored-non-application-surface
2026-12-17T19:26:59.277-04:00 [001707] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:26:59.277-04:00 [001708] X11 active-window-change old='0x16005c9' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:26:59.277-04:00 [001709] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:27:00.349-04:00 [001710] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:27:00.351-04:00 [001711] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:27:00.352-04:00 [001712] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:27:00.353-04:00 [001713] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:27:00.353-04:00 [001714] X11 window-state source=WM_STATE-value id=0x320001c iconic=True raw='window state: Iconic'
2026-12-17T19:27:00.353-04:00 [001715] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Iconic' count=49
2026-12-17T19:27:00.353-04:00 [001716] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=119
2026-12-17T19:27:00.354-04:00 [001717] QUEUE enqueued event='window-minimized' generation=119 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:27:00.354-04:00 [001718] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:27:00.354-04:00 [001719] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:27:00.353-04:00 [001720] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:27:00.355-04:00 [001721] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:27:00.358-04:00 [001722] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93322 latency_ms=5.2 generation=119 window_id='0x320001c' active_players=1 overlap=allowed
2026-12-17T19:27:00.358-04:00 [001723] X11 active-window-change old='0x0' new='0x4800017' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:27:01.153-04:00 [001724] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:27:01.153-04:00 [001725] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:27:01.153-04:00 [001726] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Normal' count=47
2026-12-17T19:27:01.154-04:00 [001727] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=120
2026-12-17T19:27:01.156-04:00 [001728] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:27:01.157-04:00 [001729] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93327 latency_ms=3.7 generation=120 window_id='0x320001c' active_players=2 overlap=allowed
2026-12-17T19:27:01.157-04:00 [001730] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:27:01.159-04:00 [001731] QUEUE enqueued event='window-unminimized' generation=120 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:27:01.164-04:00 [001732] X11 active-window-change old='0x4800017' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:27:01.164-04:00 [001733] PLAYBACK finished event='window-minimized' pid=93322 exit_code=0 playback_total_ms=811.3 generation=119 window_id='0x320001c'
2026-12-17T19:27:01.167-04:00 [001734] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:27:01.167-04:00 [001735] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:27:01.169-04:00 [001736] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:27:01.171-04:00 [001737] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:27:01.879-04:00 [001738] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:27:01.880-04:00 [001739] X11 window-state source=WM_STATE-value id=0x320001c iconic=True raw='window state: Iconic'
2026-12-17T19:27:01.881-04:00 [001740] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:27:01.882-04:00 [001741] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:27:01.884-04:00 [001742] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:27:01.884-04:00 [001743] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:27:01.884-04:00 [001744] X11 active-window-change old='0x0' new='0x4800017' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:27:01.883-04:00 [001745] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Iconic' count=50
2026-12-17T19:27:01.885-04:00 [001746] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=121
2026-12-17T19:27:01.886-04:00 [001747] QUEUE enqueued event='window-minimized' generation=121 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:27:01.886-04:00 [001748] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:27:01.887-04:00 [001749] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:27:01.887-04:00 [001750] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:27:01.887-04:00 [001751] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93331 latency_ms=4.3 generation=121 window_id='0x320001c' active_players=2 overlap=allowed
2026-12-17T19:27:02.143-04:00 [001752] PLAYBACK finished event='window-unminimized' pid=93327 exit_code=0 playback_total_ms=989.4 generation=120 window_id='0x320001c'
2026-12-17T19:27:02.401-04:00 [001753] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:27:02.401-04:00 [001754] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:27:02.401-04:00 [001755] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Normal' count=48
2026-12-17T19:27:02.401-04:00 [001756] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:27:02.401-04:00 [001757] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=122
2026-12-17T19:27:02.401-04:00 [001758] QUEUE enqueued event='window-unminimized' generation=122 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:27:02.401-04:00 [001759] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:27:02.401-04:00 [001760] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:27:02.402-04:00 [001761] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:27:02.401-04:00 [001762] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:27:02.402-04:00 [001763] X11 active-window-change old='0x4800017' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:27:02.403-04:00 [001764] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93337 latency_ms=1.6 generation=122 window_id='0x320001c' active_players=2 overlap=allowed
2026-12-17T19:27:02.404-04:00 [001765] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:27:02.684-04:00 [001766] PLAYBACK finished event='window-minimized' pid=93331 exit_code=0 playback_total_ms=801.1 generation=121 window_id='0x320001c'
2026-12-17T19:27:03.364-04:00 [001767] PLAYBACK finished event='window-unminimized' pid=93337 exit_code=0 playback_total_ms=963.0 generation=122 window_id='0x320001c'
2026-12-17T19:27:04.451-04:00 [001768] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:27:04.452-04:00 [001769] X11 window-state source=WM_STATE-value id=0x320001c iconic=True raw='window state: Iconic'
2026-12-17T19:27:04.452-04:00 [001770] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:27:04.454-04:00 [001771] X11 active-window-change old='0x320001c' new='0x4800017' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:27:04.454-04:00 [001772] EVENT detected name='window-minimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Iconic' count=51
2026-12-17T19:27:04.455-04:00 [001773] SOUND selected event='window-minimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Minimize.wav' generation=123
2026-12-17T19:27:04.455-04:00 [001774] QUEUE enqueued event='window-minimized' generation=123 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:27:04.455-04:00 [001775] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:27:04.455-04:00 [001776] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:27:04.461-04:00 [001777] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:27:04.463-04:00 [001778] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:27:04.464-04:00 [001779] X11 window-state source=NET_WM_STATE id=0x320001c hidden=True maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_HIDDEN'
2026-12-17T19:27:04.464-04:00 [001780] PLAYBACK started event='window-minimized' file='Windows Minimize.wav' pid=93353 latency_ms=10.5 generation=123 window_id='0x320001c' active_players=1 overlap=allowed
2026-12-17T19:27:05.032-04:00 [001781] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:27:05.032-04:00 [001782] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:27:05.032-04:00 [001783] X11 active-window-change old='0x4800017' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:27:05.033-04:00 [001784] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:27:05.034-04:00 [001785] X11 window-state source=WM_STATE-header id=0x320001c raw='WM_STATE(WM_STATE):'
2026-12-17T19:27:05.035-04:00 [001786] X11 window-state source=WM_STATE-value id=0x320001c iconic=False raw='window state: Normal'
2026-12-17T19:27:05.035-04:00 [001787] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x320001c; window state: Normal' count=49
2026-12-17T19:27:05.036-04:00 [001788] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=124
2026-12-17T19:27:05.036-04:00 [001789] QUEUE enqueued event='window-unminimized' generation=124 window_id='0x320001c' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:27:05.036-04:00 [001790] X11 window-state auxiliary id=0x320001c raw='icon window: 0x0'
2026-12-17T19:27:05.038-04:00 [001791] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:27:05.039-04:00 [001792] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93358 latency_ms=3.1 generation=124 window_id='0x320001c' active_players=2 overlap=allowed
2026-12-17T19:27:05.039-04:00 [001793] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:27:05.268-04:00 [001794] PLAYBACK finished event='window-minimized' pid=93353 exit_code=0 playback_total_ms=814.2 generation=123 window_id='0x320001c'
2026-12-17T19:27:05.998-04:00 [001795] PLAYBACK finished event='window-unminimized' pid=93358 exit_code=0 playback_total_ms=962.7 generation=124 window_id='0x320001c'
2026-12-17T19:27:10.735-04:00 [001796] X11 window-state source=WM_STATE-header id=0x3e07045 raw='WM_STATE(WM_STATE):'
2026-12-17T19:27:10.735-04:00 [001797] X11 window-state source=WM_STATE-value id=0x3e07045 iconic=False raw='window state: Normal'
2026-12-17T19:27:10.735-04:00 [001798] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3e07045; window state: Normal' count=50
2026-12-17T19:27:10.735-04:00 [001799] X11 window-state source=WM_STATE-header id=0x3e00329 raw='WM_STATE(WM_STATE):'
2026-12-17T19:27:10.736-04:00 [001800] X11 window-state source=WM_STATE-value id=0x3e00329 iconic=False raw='window state: Normal'
2026-12-17T19:27:10.736-04:00 [001801] EVENT detected name='window-unminimized' source='x11-wm-state-authoritative' detail='id=0x3e00329; window state: Normal' count=51
2026-12-17T19:27:10.736-04:00 [001802] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=125
2026-12-17T19:27:10.736-04:00 [001803] QUEUE enqueued event='window-unminimized' generation=125 window_id='0x3e00329' pending=1 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:27:10.736-04:00 [001804] X11 window-state auxiliary id=0x3e00329 raw='icon window: 0x0'
2026-12-17T19:27:10.736-04:00 [001805] SOUND selected event='window-unminimized' file='/home/GoldenToonddy/.local/share/sounds/Windows7-XFCE/extras/Windows Restore.wav' generation=126
2026-12-17T19:27:10.736-04:00 [001806] QUEUE enqueued event='window-unminimized' generation=126 window_id='0x3e07045' pending=2 policy=launch-immediately-with-overlap window_transition=True
2026-12-17T19:27:10.736-04:00 [001807] X11 window-state auxiliary id=0x3e07045 raw='icon window: 0x0'
2026-12-17T19:27:10.736-04:00 [001808] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:27:10.738-04:00 [001809] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:27:10.738-04:00 [001810] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93382 latency_ms=2.3 generation=125 window_id='0x3e00329' active_players=1 overlap=allowed
2026-12-17T19:27:10.739-04:00 [001811] PLAYBACK started event='window-unminimized' file='Windows Restore.wav' pid=93383 latency_ms=3.9 generation=126 window_id='0x3e07045' active_players=2 overlap=allowed
2026-12-17T19:27:10.745-04:00 [001812] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:27:10.747-04:00 [001813] X11 active-window-change old='0x320001c' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:27:10.777-04:00 [001814] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:27:10.778-04:00 [001815] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:27:10.779-04:00 [001816] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e00329, 0x0
2026-12-17T19:27:10.784-04:00 [001817] X11 active-window-change old='0x0' new='0x3e00329' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:27:10.786-04:00 [001818] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:27:10.788-04:00 [001819] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:27:10.789-04:00 [001820] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:27:10.792-04:00 [001821] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:27:10.792-04:00 [001822] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:27:10.791-04:00 [001823] X11 active-window-change old='0x3e00329' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:27:10.792-04:00 [001824] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:27:10.796-04:00 [001825] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:27:10.799-04:00 [001826] X11 active-window-change old='0x0' new='0x3e07045' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:27:10.799-04:00 [001827] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:27:10.799-04:00 [001828] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:27:10.799-04:00 [001829] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:27:10.799-04:00 [001830] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:27:10.799-04:00 [001831] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:27:11.684-04:00 [001832] PLAYBACK finished event='window-unminimized' pid=93383 exit_code=0 playback_total_ms=948.4 generation=126 window_id='0x3e07045'
2026-12-17T19:27:11.735-04:00 [001833] PLAYBACK finished event='window-unminimized' pid=93382 exit_code=0 playback_total_ms=998.9 generation=125 window_id='0x3e00329'
2026-12-17T19:27:18.061-04:00 [001834] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:27:18.061-04:00 [001835] X11 active-window-change old='0x3e07045' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:27:18.062-04:00 [001836] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x4800017, 0x0
2026-12-17T19:27:18.063-04:00 [001837] X11 active-window-change old='0x0' new='0x4800017' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:27:18.061-04:00 [001838] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:27:18.062-04:00 [001839] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:27:51.122-04:00 [001840] HEARTBEAT uptime_s=605.0 observers=dbus_notification_observer:running,root_observer:running,udev_observer:running window_watchers=7 child_processes=10 active_players=0 player_pids=none event_counts=folder-open:2,logon:1,notification:1,usb-add:2,usb-remove:2,window-close:5,window-maximized:3,window-minimized:51,window-new:5,window-unmaximized:3,window-unminimized:51
2026-12-17T19:28:31.146-04:00 [001841] X11 window-state source=NET_WM_STATE id=0x4800017 hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:28:31.147-04:00 [001842] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:28:31.148-04:00 [001843] X11 active-window-change old='0x4800017' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:28:31.181-04:00 [001844] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x320001c, 0x0
2026-12-17T19:28:31.182-04:00 [001845] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_STATE_FOCUSED'
2026-12-17T19:28:31.184-04:00 [001846] X11 active-window-change old='0x0' new='0x320001c' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:28:32.911-04:00 [001847] X11 window-state source=NET_WM_STATE id=0x320001c hidden=False maximized=True raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT'
2026-12-17T19:28:32.942-04:00 [001848] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e00329, 0x0
2026-12-17T19:28:32.943-04:00 [001849] X11 active-window-change old='0x320001c' new='0x3e00329' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:28:32.944-04:00 [001850] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:28:32.945-04:00 [001851] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x0, 0x0
2026-12-17T19:28:32.945-04:00 [001852] X11 active-window-change old='0x3e00329' new='0x0' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:28:32.945-04:00 [001853] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:28:32.945-04:00 [001854] X11 active-window-change old='0x0' new='0x3e07045' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:28:32.947-04:00 [001855] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:28:32.947-04:00 [001856] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:28:32.947-04:00 [001857] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e00329, 0x0
2026-12-17T19:28:32.950-04:00 [001858] X11 active-window-change old='0x3e07045' new='0x3e00329' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:28:32.950-04:00 [001859] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e00329, 0x0
2026-12-17T19:28:32.950-04:00 [001860] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:28:32.950-04:00 [001861] X11 active-window-change old='0x3e00329' new='0x3e07045' action=focus-change-only sound=none; minimize/restore is classified from WM_STATE or _NET_WM_STATE
2026-12-17T19:28:32.950-04:00 [001862] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:28:32.950-04:00 [001863] X11 root-property _NET_ACTIVE_WINDOW(WINDOW): window id # 0x3e07045, 0x0
2026-12-17T19:28:32.949-04:00 [001864] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='
2026-12-17T19:28:32.951-04:00 [001865] X11 window-state source=NET_WM_STATE id=0x3e07045 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:28:32.951-04:00 [001866] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) = _NET_WM_STATE_FOCUSED'
2026-12-17T19:28:32.952-04:00 [001867] X11 window-state source=NET_WM_STATE id=0x3e00329 hidden=False maximized=False raw='_NET_WM_STATE(ATOM) ='

