# Recados do DeskcommCRM

Este repositório guarda os recados que quem mantém o [DeskcommCRM](https://github.com/melgarafael/DeskcommCRM) envia a quem administra uma instalação: avisos sobre o sistema e oportunidades.

## Como funciona

- Cada instalação **busca** o arquivo `v1/publicado.json` daqui, de tempos em tempos. Ninguém envia nada para dentro da instalação, e a instalação não envia nenhum dado para cá.
- O arquivo é **assinado**. A instalação confere a assinatura com a chave pública que vem dentro do DeskcommCRM e descarta qualquer arquivo que não tenha sido assinado por quem mantém o sistema.
- Só quem administra a instalação vê os recados. Os dois tipos (avisos sobre o sistema e oportunidades) podem ser desligados em **Configurações › Recados**.

## O que há aqui

| Caminho | O que é |
|---|---|
| `v1/publicado.json` | O arquivo de recados em vigor. Enquanto ele não existir, nenhuma instalação mostra recado. |

## Contribuições

Este repositório não recebe pull requests de conteúdo: um arquivo sem a assinatura de quem mantém o DeskcommCRM é recusado por toda instalação. Sugestões e problemas vão para as [issues do DeskcommCRM](https://github.com/melgarafael/DeskcommCRM/issues).
