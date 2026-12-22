# Ragnarok Auto Login (Monitor de Bots v4.2)

Utilitário para Windows focado no monitoramento automático de clientes e bots do Ragnarok (`MonitorBotsNovo.exe`).

> Faz parte dos projetos distribuídos pelo **[Kammal Entertainment Hub](https://github.com/andryussouza-commits/kammal-entertainment)**.

## O que ele faz

- **Monitoramento contínuo:** verifica periodicamente o status das instâncias configuradas via API.
- **Auto-start / Auto-login:** detecta quando um bot está parado e executa a inicialização com tentativas e confirmação automática.
- **Respeito a cooldowns e estados:** aguarda automaticamente sem clicar em iniciar durante cooldown de GM (lido do log com fallback configurável), relogin, abertura ou reconexão.
- **Abertura automática do jogo:** quando o Ragnarok está fechado, abre o jogo e seleciona o cliente automaticamente (`abrir_jogo_auto`).
- **Recuperação de quedas (*crash recovery*):** reinicia após falhas respeitando limites e tempo de cooldown configuráveis.
- **Gerenciamento de janelas:** minimiza automaticamente as janelas do Ragnarok no intervalo configurado.
- **Watchdog e alertas:** monitora travamentos de log, ausência de resposta da API e envia notificações.

## Como usar

1. Instale diretamente pelo **Kammal Entertainment Hub** ou baixe o `MonitorBotsNovo.exe` na aba **[Releases](https://github.com/andryussouza-commits/ragnarok-auto-login/releases)**.
2. Caso queira ajustar parâmetros manualmente, copie [`config.example.json`](config.example.json) para `config.json` na mesma pasta do executável.
3. Execute o `MonitorBotsNovo.exe`.
