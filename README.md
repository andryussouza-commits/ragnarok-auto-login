# Ragnarok Auto Login (Monitor de Bots v4.7)

Utilitário para Windows focado no monitoramento automático de clientes e bots do Ragnarok (`MonitorBotsNovo.exe`).

> Faz parte dos projetos distribuídos pelo **[Kammal Entertainment Hub](https://github.com/andryussouza-commits/kammal-entertainment)**.

## O que ele faz

- **Monitoramento contínuo:** verifica periodicamente o status das instâncias configuradas via API.
- **Auto-start / Auto-login:** detecta quando um bot está parado e executa a inicialização com tentativas e confirmação automática.
- **Respeito a cooldowns e estados:** aguarda automaticamente sem clicar em iniciar durante cooldown de GM (lido do log com fallback configurável), relogin, abertura ou reconexão.
- **Abertura automática do jogo:** quando o Ragnarok está fechado, abre o jogo e seleciona o cliente automaticamente (`abrir_jogo_auto`).
- **Login em lote (aba própria):** com todos os Ragnaroks fechados (ex.: depois de um update), abre um Ragnarok por vez, espera o tempo configurado (padrão 90s), seleciona o Ragexe novo, inicia o bot para logar na conta e espera o intervalo (padrão 20s) antes do próximo.
- **Perfil da conta e mapa por bot no lote (v4.4):** na aba **Login em Lote** cada bot/porta tem campos de **Perfil** (perfil de login do ROS) e **Mapa (config)** (configuração do ROS; o mapa inicial vem do `TargetMap` da configuração). O lote aplica o perfil e o mapa escolhidos antes de abrir o Ragnarok de cada bot; campo vazio mantém o que já está selecionado no ROS. As escolhas ficam salvas em `lote_selecao` no `config.json`. Se o ROS recusar o perfil ou o mapa, aquele bot é marcado como falhou sem abrir o Ragnarok e o lote segue para o próximo.
- **Recuperação de quedas (*crash recovery*):** reinicia após falhas respeitando limites e tempo de cooldown configuráveis.
- **Resolução 640x480 forçada no ROS (v4.5):** antes de abrir o Ragnarok (no monitor, crash recovery e login em lote) e durante o monitoramento, garante que a configuração ativa do ROS esteja em `640x480` (`GameResolution: 2`) e recarrega via `POST /reload-config`.
- **Um Ragnarok por bot (v4.6):** o monitor garante que cada porta/bot use um `Ragexe.exe` (PID) diferente. O Ragexe novo é identificado pelo processo que realmente abriu, a seleção só é aceita quando o `/status` confirma o PID e nenhuma outra porta o usa (com retry em portas lentas), e bots que já estejam com o mesmo PID são corrigidos automaticamente antes de iniciar.
- **Avisos em amarelo / logs fixos (v4.7):** quando o log do bot informa **peso máximo** (`Player weight limit reached`), **inventário lotado** (`Player item count limit reached`) ou `Player limits reached`, o monitor grava um aviso em amarelo no Log e na aba própria **⚠️ Avisos**, com o **e-mail da conta** (lido do perfil de login do ROS), a porta/bot e a linha original. Os avisos ficam salvos em `monitor_avisos.txt`. Se o jogo ficar tentando conectar/reconectando ou desconectado por mais de **1 hora** (configurável em `aviso_reconexao_min`), também gera um aviso amarelo com a conta. A repetição dos avisos de peso/inventário é controlada por `aviso_limite_repetir_min` (padrão 5 min).
- **Gerenciamento de janelas:** minimiza automaticamente todas as janelas do Ragnarok a cada **20 minutos** por padrão (`intervalo_minimizar: 1200`, configurável em minutos na aba **Configurações**).
- **Watchdog e alertas:** monitora travamentos de log, ausência de resposta da API e envia notificações.

## Como usar

1. Instale diretamente pelo **Kammal Entertainment Hub** ou baixe o `MonitorBotsNovo.exe` na aba **[Releases](https://github.com/andryussouza-commits/ragnarok-auto-login/releases)**.
2. Caso queira ajustar parâmetros manualmente, copie [`config.example.json`](config.example.json) para `config.json` na mesma pasta do executável.
3. Execute o `MonitorBotsNovo.exe`.

## Login em lote com perfil e mapa (v4.4)

1. Feche **todos** os Ragnaroks (o lote só inicia com todos fechados).
2. Abra o monitor, vá na aba **🚀 Login em Lote** e clique em **🔄 Atualizar** para carregar os bots e as listas de perfis e mapas (configurações) de cada porta do ROS.
3. Em cada linha (`:8001`, `:8002`, ...) escolha o **Perfil** (conta) e o **Mapa (config)** (configuração do ROS, cujo `TargetMap` define o mapa inicial). Pode digitar o nome ou escolher na lista; vazio mantém o perfil/mapa atual do ROS.
4. Ajuste os tempos se quiser (espera após abrir e intervalo entre logins) e clique em **▶ Iniciar Login em Lote**. As escolhas são salvas em `lote_selecao` no `config.json` para a próxima vez.

Durante o lote o monitor normal e o botão de iniciar dos cartões ficam bloqueados; **⏹ Cancelar** interrompe a sequência (os Ragnaroks já abertos continuam abertos).
