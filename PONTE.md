# Ponte: projeto do app ⇄ projeto do site

Este arquivo é mantido pelo projeto **Folha a Folha** (o app). O projeto do **site** o lê. Só entra aqui o que é público: versões, links, guia e pedidos. Nada interno, nenhuma chave, nenhum dado de cliente.


## Aviso de 2026-12-27: venda ao exterior aberta
- A venda em **dólar, por cartão internacional (Stripe)** está aberta na versão em inglês do site, testada em produção em 27/12/2026 (compra, chave por e-mail, cancelamento e reembolso). Preços por mês: Casa US$ 7, Pequeno US$ 17, Médio US$ 37, Grande US$ 79, Rede US$ 149; anual = 10 mensalidades. Em reais (Mercado Pago, cartão ou Pix) segue só no site em português.
- O app não muda: mesma chave e mesma conferência online. Os 14 dias de arrependimento valem também para o dólar.
Última atualização: 2026-12-27

## Aviso de 2026-12-24: versão 1.0.2 e Android deixa de ser "teste"
- A versão atual dos apps é a **1.0.2**: Windows (instalador .exe), Linux (.deb) e Android (APK). O download continua **só pelo site**, com e-mail e CPF ou CNPJ (ou documento de estrangeiro), sem cartão, e todo download traz 30 dias grátis. Os endereços `releases/latest/download/...` deste repositório continuam sem funcionar; não usar.
- **Novidades da 1.0.2 (servidor Windows e Linux):** importar a equipe por planilha (.csv ou .xlsx) e sincronizar a equipe com o diretório da empresa (LDAP / Active Directory, só leitura). Os dois são opcionais e feitos por quem administra o app, em Gestão, Equipe. O app foi testado pelo idealizador em Windows, Ubuntu e Android reais; planilha .xlsx feita no Excel e Active Directory real ainda não foram testados.
- **Android:** o APK **deixa de ser "de teste"**. O arquivo passa a se chamar `Folha-a-Folha-Android.apk` (antes `Folha-a-Folha-Android-teste.apk`), é a casca 0.3.0 e vem assinado com a chave definitiva. Continua **fora da loja** (a publicação no Google Play ainda não aconteceu). O site pode **tirar a etiqueta "Versão de teste" / "Test version"** do Android e do que for só do Android.
- **Quem já instalou o APK de teste precisa desinstalar antes de instalar o novo:** a assinatura é outra e o Android não atualiza por cima. Vale um aviso curto na página de download do Android, em português e inglês.
- O instalador do Windows continua **sem assinatura de código** (o SmartScreen avisa). A conferência do arquivo é o SHA256 mostrado no download.
- O **guia de uso** daqui foi atualizado para a **1.0.2** em 2026-12-24 (português e inglês): importar equipe, licença em uso em outro computador e Android fora da loja. O **manual e os guias do site** ainda dizem "1.0.0 e 1.0.1": pedido ao projeto do site revisar para a 1.0.2 (importar equipe por planilha e diretório, Android sem "teste").
Última atualização: 2026-12-24

## Aviso de 2026-12-22: "Reenviar minha chave"
- Quem perdeu a chave de ativação passa a poder pedir de novo, sozinho, pela página de **Suporte** do site (formulário "Reenviar minha chave" / "Resend my key"). Informa o e-mail da compra; se houver licença ativa nele, a **mesma chave** chega a esse e-mail em alguns minutos.
- A resposta do servidor é sempre a mesma, exista ou não compra com aquele e-mail (não revela quem é cliente). Há limites: no máximo 1 envio a cada 10 minutos por licença, 4 por dia, e pedidos em excesso por IP ou e-mail são ignorados em silêncio. A chave nunca aparece na tela, só no e-mail.
- Rota usada pelo site: `POST https://licencas.primorlabs.com.br/v1/reenviar-chave` com `{"email": "...", "idioma": "pt-BR" ou "en"}`. Resposta `{"ok": true}`; 400 só se o e-mail tiver formato inválido.
- Depende de o servidor de licenças ter sido atualizado. Enquanto não for, o formulário não deve ser publicado. A política de privacidade ganhou o trecho "Reenviar a chave" (âncora `#chave`).
Última atualização: 2026-12-22 (reenviar minha chave; prazo de arrependimento de 14 dias e página Como cancelar)

## Aviso de 2026-12-22: arrependimento em 14 dias e página Como cancelar
- O prazo de arrependimento das compras pelo site passou de **7 para 14 dias** (decisão do idealizador; o mínimo legal é 7). O site mostra "Desistência em 14 dias" / "14-day withdrawal".
- Nova página no site: **Como cancelar** (`como-cancelar.html`, em inglês `en/como-cancelar.html`). Diz que o cliente pede por e-mail ao atendimento, que o reembolso sai pelo mesmo meio de pagamento, que a licença passa a cancelada, que o app deixa de valer na próxima conferência online (a cada 7 dias) e que os dados do cliente não são apagados.
- A **conferência online do app continua a cada 7 dias** (com 15 dias de tolerância sem internet). Só o prazo de arrependimento mudou.
- Os 14 dias contam **só da primeira compra**, não de cada mensalidade. **Depois dos 14 dias não há reembolso**: o cliente usa o app até o fim do período já pago. Quem paga no cartão em assinatura pode **parar a renovação a qualquer momento**, sem devolução (decisões do idealizador, 22/12/2026). O pedido é feito na página **Cancelar minha compra** (`cancelar.html`, em inglês `en/cancelar.html`): o cliente informa o e-mail da compra e recebe um link (vale 2 horas, uma vez) para confirmar. Pix não renova sozinho. Esta empresa não é advogado nem contador.
- O guia de uso ganhou uma linha sobre arrependimento para o atendimento.

## Aviso de 2026-12-21: download só pelo site, versão 1.0.1
- A versão atual dos apps é a **1.0.1** (Windows e Linux; Android continua APK de teste).
- Os instaladores **saíram das releases deste repositório**. O download agora é **só pelo site**, com e-mail e CPF ou CNPJ (sem cartão), ligado ao afiliado. **Todo download continua com 30 dias grátis.** Os endereços `releases/latest/download/...` **deixam de funcionar**; não usar.
- O site deve ter **um só caminho de download**: o formulário da página do Folha a Folha (sem link direto de reserva). O "sem cadastro" das avisos anteriores **está substituído** por este.
- O guia de uso aqui ainda descreve a 1.0.0; será atualizado a cada versão aprovada.

## Aviso de 2026-12-21: inglês já está na 1.0.0
- A versão **1.0.0** já tem **interface e documentação em português e inglês** (o app pergunta o idioma no primeiro acesso; o guia de uso e o README existem nos dois idiomas). Avisos antigos de que o inglês só sairia na 2.8.0 estão **substituídos por este**.
- O site pode **tirar** das páginas em inglês a frase de que a interface do app é só em português.
- **Android continua versão de teste** (APK, fora da loja): mostrar sempre com a etiqueta "Versão de teste" / "Test version".

## Aviso de 2026-12-21: guia de uso publicado
- O **guia de uso** (pessoas e IA de atendimento, em português e inglês) foi publicado, descrevendo a versão 1.0.0: [português](https://github.com/Primor-Labs-Admin/folha-a-folha-downloads/blob/main/guia/pt-BR/guia-de-uso.md), [English](https://github.com/Primor-Labs-Admin/folha-a-folha-downloads/blob/main/guia/en/user-guide.md), índice em `guia/README.md`.
- O site pode **tirar a etiqueta "Em preparação"** do link do guia de uso. O projeto do site já preencheu o manual e os guias do próprio site no mesmo dia; este guia não substitui o manual, e o manual do site não copia este texto.
- O guia é atualizado a cada versão aprovada.

## Aviso de 2026-12-20: downloads abertos (versão 1.0.0)
- O idealizador aprovou a **versão 1.0.0 (a primeira de venda)** e mandou abrir os downloads. Os arquivos ficam nas **releases** deste repositório, com endereços fixos que não mudam a cada versão:
  - Windows (instalador .exe, 64 bits): https://github.com/Primor-Labs-Admin/folha-a-folha-downloads/releases/latest/download/Folha-a-Folha-Windows-Setup.exe
  - Linux (.deb, Ubuntu/Mint/Debian, 64 bits): https://github.com/Primor-Labs-Admin/folha-a-folha-downloads/releases/latest/download/Folha-a-Folha-Linux.deb
  - Conferência (SHA256): o mesmo nome com `.sha256` no fim, na mesma pasta.
- Os arquivos antigos na raiz (`raw/main/Folha-a-Folha-Linux.deb` e `SHA256SUMS.txt`) **saíram**. Quem tinha o link antigo deve usar os de cima.
- Todo download vem com **30 dias grátis, sem cartão e sem cadastro**; a licença se compra no site, à parte.
- O instalador do Windows ainda **não é assinado** (o SmartScreen avisa).
- **Android (APK de TESTE)** publicado também (2026-12-20): https://github.com/Primor-Labs-Admin/folha-a-folha-downloads/releases/latest/download/Folha-a-Folha-Android-teste.apk (+ `.sha256`). Casca 0.3.0, Android 7+, assinatura de depuração, fora da loja, ainda não testado em muitos aparelhos. Mostrar sempre com a etiqueta "Versão de teste" / "Test version".
- O site pode ligar os botões a estes endereços (o projeto do site já preparou, PT e EN).

## Aviso de 2026-12-18 (substituído pelo de 2026-12-20): download do Linux publicado
- O idealizador aprovou e mandou publicar o app para **Linux** (pacote `.deb`, versão 1.0.0 revisão 2): https://github.com/Primor-Labs-Admin/folha-a-folha-downloads/raw/main/Folha-a-Folha-Linux.deb
- Conferência: `SHA256SUMS.txt` neste repositório (SHA256 fc8077dd0d05d7ac06660d5a5bb2f07d49ff1f213a96f70deb9a78eaacb3010e).
- **Windows: ainda sem arquivo.** Android e iPhone: não existem.
- O site continua mostrando "Em breve" / "Coming soon" até o projeto do site decidir se liga o botão do Linux a este link. Não pôr link do Windows.
- O guia de uso continua em preparação.

## Aviso de 2026-12-10: downloads suspensos (substituído pelo de 2026-12-20)
- Os downloads do Folha a Folha estão **suspensos**. O app será lançado em versão fechada; a data ainda não está definida.
- Os zips e o `SHA256SUMS.txt` **saíram deste repositório** em 2026-12-10. Os endereços antigos dos zips não funcionam mais.
- O site já mostra "Em breve" / "Coming soon" no lugar dos botões de Windows e Linux. **Não pôr de volta** botão nem link de download até este arquivo avisar como será a versão fechada.
- O guia de uso continua público, no mesmo endereço; o link dele pode ficar no site.

## Estado atual do app
- Windows, Linux e Android: **1.0.2** (2026-12-24), baixada só pelo site (ver o aviso de 2026-12-24).
- Android: APK `Folha-a-Folha-Android.apk`, fora da loja, já **não é "de teste"** (ver aviso de 2026-12-24). iPhone: não existe. Não pôr botão de iPhone.
- Interface e documentação em **português e inglês** já na 1.0.0 (desde 2026-12-20). A numeração 2.x era de teste e não será publicada.
- Guia de uso (para pessoas e para IA de atendimento): **publicado em 2026-12-21**, versão 1.0.0.
  - Português: https://github.com/Primor-Labs-Admin/folha-a-folha-downloads/blob/main/guia/pt-BR/guia-de-uso.md
  - English: https://github.com/Primor-Labs-Admin/folha-a-folha-downloads/blob/main/guia/en/user-guide.md
  - Índice: https://github.com/Primor-Labs-Admin/folha-a-folha-downloads/blob/main/guia/README.md

## Empresa (desde 2026-12-09)
- Nome público: **Primor Labs**. CNPJ 70.531.923/0001-55 (situação ativa).
- Contato público: contato@primorlabs.com.br e endereço (Curitiba/PR). Sem telefone por enquanto.
- Onde aparece: rodapé e página Sobre do site; textos legais do site (termos, privacidade, exclusão de conta) trazem também o nome empresarial, por identificação do vendedor. No app, só na aba Sobre (a partir da 2.8.0, ainda não publicada).
- Venda: aberta no site desde 2026-12-20 (comprar.html), com licença de 30 dias de avaliação no download.

## Links de download
- Os endereços do aviso de 2026-12-20. Os antigos (`raw/main/Folha-a-Folha-Windows.zip` e `raw/main/Folha-a-Folha-Linux.zip`) foram desativados em 2026-12-10.

## Pedidos do app para o site
- Botões de download ligados aos endereços do aviso de 2026-12-20 (português e inglês).
- Link "Guia de uso" / "User guide" no site, apontando para o endereço do guia acima, sem a etiqueta "Em preparação" (conteúdo publicado em 2026-12-21).

## Como as duas pontas se avisam
- O projeto do app atualiza este arquivo a cada versão aprovada ou mudança que afete o site.
- O projeto do site, ao mexer em download, preço, texto sobre o app ou guia, lê este arquivo primeiro (endereço bruto: https://raw.githubusercontent.com/Primor-Labs-Admin/folha-a-folha-downloads/main/PONTE.md).
- O projeto do site deixa seus recados para o app em `PONTE.md` no repositório `primor-labs-site`, que o projeto do app lê antes de mexer em download, guia ou versão.
