# UPStation Console Inspector

Ferramenta web experimental de diagnóstico UART e inspeção de NOR do PS5.

## Acesso e publicação

- Aplicativo: https://lucasmelo735-lgtm.github.io/console-inspector/
- Central UPStation: https://lucasmelo735-lgtm.github.io/upstation-site/#ferramentas

Aplicativo estático, sem etapa de compilação. GitHub Settings → Pages → Deploy from a branch → main → / (root) → Save.

## UART

Chrome ou Edge no computador, HTTPS, USB-TTL 3,3 V, 115200 baud, 8N1. Cruze TX/RX, conecte GND comum e deixe VCC desconectado. Confirme os pontos da revisão exata antes de energizar.

Leitura e limpeza do histórico, monitor, comandos manuais, consulta de códigos, exportação e simulação. Análise NOR de 2 MiB somente leitura, com SHA-256 e comparação byte a byte. Dados processados localmente.

## Fotos dos pontos UART

Material externo do Console Service Tool, referenciado por link:

- [Guia completo](https://consoleservicetool.com/tsb/sony/playstation5/uart/pinouts)
- [EDM-010 / 020](https://consoleservicetool.com/assets/img/sony/ps5/EDM_010_020_UART.png)
- [EDM-03x](https://consoleservicetool.com/assets/img/sony/ps5/EDM_03x_UART.png)
- [EDM-04x+](https://consoleservicetool.com/assets/img/sony/ps5/EDM_04x_UART.png)
- [GBAtemp: PS5 UART Setup CH341A](https://gbatemp.net/threads/ps5-uart-setup-ch341a.647692/)

Não há confirmação de cobertura de todas as revisões posteriores, incluindo PS5 Pro.

## Estado

v0.1.1 alpha. Implementação independente, ainda sem validação física em bancada. A base externa de erros pode ser importada localmente; não foi redistribuída.
