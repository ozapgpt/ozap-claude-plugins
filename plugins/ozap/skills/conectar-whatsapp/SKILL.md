---
name: conectar-whatsapp
description: Ajuda a conectar um número de WhatsApp ao oZapOnline, mostrando o QR no próprio terminal (ou gerando o link de conexão) e acompanhando o status. Use quando o usuário quiser conectar, reconectar ou trocar o número.
---

# Conectar um número

O oZapOnline tem dois tipos de conexão:

- **QR Code (WhatsApp Web):** o dono do número escaneia um QR no celular, como no WhatsApp Web. Não é uma API oficial da Meta; o número pode ser restringido pelo WhatsApp se mandar mensagens em massa ou para quem não pediu.
- **API oficial (WhatsApp Business Platform):** pelo cadastro da Meta, em aprovação; enquanto não for liberado no painel, a conexão nova é por QR Code. Mensagens fora da janela de 24 horas exigem modelo aprovado.

## Quem está com o celular?

**O próprio usuário, no computador onde você roda (o caso comum):** mostre o QR no terminal dele.

1. Gere o link com `create_connection_link` e `valid_hours: 1` (ele só precisa durar a leitura, e o comando fica no histórico do terminal).
2. Se a resposta trouxer `terminal_command`, peça para ele abrir **outra aba do terminal** e rodar esse comando exatamente como veio (algo como `npx -y ozaponline@latest conectar '<url>'`). O QR aparece em tela cheia e se renova sozinho; a tela avisa quando conectar. Precisa do Node 20 ou mais novo. Não rode você mesmo pelo Bash nem sugira o prefixo `!`: o programa precisa de um terminal de verdade, e lá o QR não apareceria.
3. Se `terminal_command` vier `null` (número de uma revendedora, ou fora do app do oZap), entregue a URL para ele abrir no navegador, como no caso de baixo.
4. No celular: WhatsApp › Dispositivos conectados › Conectar dispositivo, e apontar para o QR. Se a câmera não ler, acrescentar `--codigo 55DDDNUMERO` ao mesmo comando troca o QR por um código de 8 letras.

**Outra pessoa (o cliente de uma agência, por exemplo), ou não há terminal (claude.ai, app do celular):** gere o link com `create_connection_link` e entregue a URL ao usuário, para ele mandar ao dono do número. A pessoa abre no navegador e escaneia o QR de lá.

Nos dois casos, acompanhe com `get_connection_status` até aparecer conectado.

## Cuidados

- A URL do link é um segredo: quem a tem conecta um número nesta conta até ela vencer. Mostre só ao usuário, não grave em arquivo e não repita em resumos.
- Escanear o QR (ou digitar o código de pareamento) é passo humano, feito no celular.
- Nunca peça código de verificação, senha ou token no chat.
