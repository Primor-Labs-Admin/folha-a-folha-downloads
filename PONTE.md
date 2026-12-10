# Ponte: projeto do app ⇄ projeto do site

Este arquivo é mantido pelo projeto **Folha a Folha** (o app). O projeto do **site** o lê. Só entra aqui o que é público: versões, links, guia e pedidos. Nada interno, nenhuma chave, nenhum dado de cliente.

Última atualização: 2026-12-10 (downloads suspensos no site)

## Aviso de 2026-12-10: downloads suspensos
- Os downloads do Folha a Folha estão **suspensos**. O app será lançado em versão fechada; a data ainda não está definida.
- Os zips e o `SHA256SUMS.txt` **saíram deste repositório** em 2026-12-10. Os endereços antigos dos zips não funcionam mais.
- O site já mostra "Em breve" / "Coming soon" no lugar dos botões de Windows e Linux. **Não pôr de volta** botão nem link de download até este arquivo avisar como será a versão fechada.
- O guia de uso continua público, no mesmo endereço; o link dele pode ficar no site.

## Estado atual do app
- Windows e Linux: download suspenso (a 2.7.0 saiu do ar em 2026-12-10). O app será lançado em versão fechada.
- Android e iPhone: ainda não existem para download. Não pôr botão.
- 2.8.0 (português do Brasil e inglês no app): em preparação, **não publicada**.
- Guia de uso (para pessoas e para IA de atendimento): **endereço reservado, conteúdo ainda em preparação** (as páginas dizem isso). O conteúdo completo sai junto com a 2.8.0.
  - Português: https://github.com/Primor-Labs-Admin/folha-a-folha-downloads/blob/main/guia/pt-BR/guia-de-uso.md
  - English: https://github.com/Primor-Labs-Admin/folha-a-folha-downloads/blob/main/guia/en/user-guide.md
  - Índice: https://github.com/Primor-Labs-Admin/folha-a-folha-downloads/blob/main/guia/README.md

## Empresa (desde 2026-12-09)
- Nome público: **Primor Labs**. CNPJ 70.531.923/0001-55 (situação ativa).
- Contato público: contato@primorlabs.com.br e endereço (Curitiba/PR). Sem telefone por enquanto.
- Onde aparece: rodapé e página Sobre do site; textos legais do site (termos, privacidade, exclusão de conta) trazem também o nome empresarial, por identificação do vendedor. No app, só na aba Sobre (a partir da 2.8.0, ainda não publicada).
- Venda: ainda fechada. Texto de venda em preparação, sem publicação.

## Links de download
- Nenhum por enquanto. Os antigos (`raw/main/Folha-a-Folha-Windows.zip` e `raw/main/Folha-a-Folha-Linux.zip`) foram desativados em 2026-12-10.

## Pedidos do app para o site
- Enquanto os downloads estiverem suspensos: manter "Em breve" / "Coming soon" (português e inglês), sem link para os zips.
- Link "Guia de uso" / "User guide" no site, apontando para o endereço do guia acima (já reservado; o aviso "em preparação" some quando o conteúdo sair).

## Como as duas pontas se avisam
- O projeto do app atualiza este arquivo a cada versão aprovada ou mudança que afete o site.
- O projeto do site, ao mexer em download, preço, texto sobre o app ou guia, lê este arquivo primeiro (endereço bruto: https://raw.githubusercontent.com/Primor-Labs-Admin/folha-a-folha-downloads/main/PONTE.md).
- O projeto do site deixa seus recados para o app em `PONTE.md` no repositório `primor-labs-site`, que o projeto do app lê antes de mexer em download, guia ou versão.
