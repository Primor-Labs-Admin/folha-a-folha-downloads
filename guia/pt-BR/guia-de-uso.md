# Folha a Folha: guia de uso

Versão descrita: **1.0.2** (Windows, Linux e Android). Atualizado em 24/12/2026.

Este guia é para duas leituras: **pessoas** que instalam e usam o Folha a Folha, e **assistentes de atendimento** (inclusive de IA) que respondem dúvidas de clientes. O passo a passo ilustrado fica no [manual do site](https://www.primorlabs.com.br/manual.html); os planos e preços, em [primorlabs.com.br/precos.html](https://www.primorlabs.com.br/precos.html). Este texto descreve só o que é seguro afirmar; onde algo depende do aparelho do cliente ou não foi testado, está dito.

## 1. O que é

O Folha a Folha controla **cotas de impressão por pessoa e por impressora**, em escolas, empresas e casas. Roda num computador do próprio lugar (Windows ou Linux), sem nuvem. A equipe usa pelo navegador do celular ou do computador, ou pelo cliente com janela própria (Windows e Linux).

- **Computador do sistema:** o computador do lugar onde o programa roda e onde as impressoras de verdade estão instaladas. Precisa ficar ligado e na rede.
- **Gestor:** quem administra (impressoras, cotas, equipe, regras, relatórios). Pode haver mais de um.
- **Usuário:** pessoa com cota. É o que o plano conta.

## 2. Instalar

Todo download vem com **30 dias grátis**, sem cartão. Para baixar, a página do produto pede **e-mail e CPF ou CNPJ** (para registrar o download; não há pagamento nessa etapa) e então entrega o link do arquivo, que vale por 15 minutos, junto com o código de conferência (SHA256). É sempre a versão mais recente.

**Windows (10 versão 1903 ou mais novo, ou 11; 64 bits).** Instalador único `Folha-a-Folha-Windows-Setup.exe`: pede permissão de administrador (libera o programa no firewall do Windows nas redes privadas), instala servidor e cliente (ou só um deles), já traz Python e SumatraPDF, e baixa Poppler e Ghostscript dos sites oficiais ao final (precisa de internet). A rede do Windows deve estar como **Privada**. O instalador **ainda não é assinado**: o SmartScreen pode avisar "editor desconhecido".

**Linux (Ubuntu, Linux Mint, Debian e derivados; 64 bits, com systemd e CUPS).** `sudo apt install ./Folha-a-Folha-Linux.deb`. O instalador pergunta se as impressoras de verdade devem ser escondidas (padrão: não). O serviço `folha-a-folha` liga sozinho. Opcionais: LibreOffice (Word, Excel, PowerPoint), Poppler (prévia), sane-utils (scanner), avahi (anúncio no Wi-Fi). Firewall `ufw`: `sudo ufw allow 8080/tcp`.

**Endereço:** `http://IP-do-computador:8080` (no próprio computador, `http://localhost:8080`). Recomenda-se reservar o IP do computador no roteador.

**Primeiro acesso:** o app pergunta idioma, tipo de instalação ("Só este lugar" é o normal), tipo de lugar (escola, empresa ou outra organização) e nome do lugar, e cria a conta do gestor (usuário e senha de 8 ou mais caracteres).

**Dados:** ficam fora da pasta do programa. Windows: `C:\ProgramData\Primor Labs\Folha a Folha\dados`. Linux: `/var/lib/folha-a-folha`. Nunca apagar.

**Atualizar:** copiar a pasta de dados (no Linux, com o serviço parado), baixar a versão nova e instalar do mesmo jeito (instalador novo no Windows; mesmo comando `apt install` com o novo `.deb` no Linux), conferir a versão no rodapé da tela de entrada e recarregar (F5) as abas abertas. A atualização foi desenhada para manter os dados, mas **a cópia antes continua sendo a garantia**.

## 3. Primeiros passos do gestor

1. Gestão, Impressoras, **Editar**: nome, impressora deste computador, cota mensal do grupo, custo por página (opcional). **Modo teste** desconta cota sem imprimir no papel.
2. Gestão, Equipe: cadastrar pessoas ou aprovar pedidos de **Criar meu cadastro**. Para muita gente de uma vez, use **Importar equipe por planilha** (.csv ou .xlsx) ou **Sincronizar com o diretório da empresa** (LDAP / Active Directory, só leitura). Os dois mostram uma **prévia** antes de gravar, não apagam ninguém, respeitam o limite de usuários do plano (se passar, nada é importado) e dão a cada pessoa nova uma senha provisória, mostrada uma vez. Mande só nome e usuário (ou e-mail); a organização responde pelo uso dos dados pessoais da equipe (isto não é parecer jurídico).
3. Impressoras, **Dividir igualmente** ou ajustar a cota de cada pessoa em Equipe.
4. Gestão, Ajustes, **Controle de impressão**: como perguntar para que é cada impressão (campo livre ou lista).
5. Estilo de instalação: **Como impressora** (recomendado) ou **Só pelo navegador**.
6. Gestão, Resumo do mês, **Imprimir cartaz** (nome do lugar, QR code e endereço).
7. Teste de cada aparelho; depois **Apagar impressões de teste** (Ajustes).

**Adicionar a impressora "Folha a Folha" em cada aparelho** (só no estilo "como impressora"): endereço em Gestão, Impressoras, no formato `http://IP:8080/ipp/print`. Windows: Adicionar impressora, "Selecionar uma impressora compartilhada pelo nome", driver **Microsoft IPP Class Driver**. Linux: aparece sozinha ou `sudo lpadmin -p Folha_a_Folha -E -v ipp://IP:8080/ipp/print -m everywhere`. Android: serviço de impressão padrão ligado. **iPhone e iPad não veem a impressora**: enviam o arquivo pela tela Imprimir.

## 4. Cotas e trocas

- Página impressa conta **1**; **frente e verso conta 2**.
- Aviso aos **80%**; trava ao acabar.
- A cota **recomeça todo dia 1º** e **não acumula**.
- A soma das cotas das pessoas não passa da **cota do grupo** da impressora; o que não foi dado a ninguém é a **reserva**.
- Se a impressora der erro, a página **não é descontada**. No Linux o app acompanha a fila e devolve sozinho; no Windows o gestor devolve em Relatórios, **Devolver páginas**.
- Falta de saldo: pedir **aumento** ao gestor (aprova tudo, parte ou recusa com motivo), pedir páginas a colegas ou à reserva. O gestor também pode liberar ou tirar páginas de alguém no mês atual e permitir cota negativa até um limite.
- **Trocas** (Gestão, Trocas), três regras: **com limite** (padrão: passar até 50% da própria cota e receber até 100%), **livre entre colegas** e **pela reserva** (até 20 páginas por pessoa por mês na hora; acima disso o gestor decide).
- Páginas trocadas valem só no mês. **Vender ou trocar páginas por dinheiro não é permitido.**

## 5. Imprimir e escanear

**Imprimir.** Dois caminhos: (a) de qualquer programa, pela impressora "Folha a Folha", e depois liberar o documento no app **no mesmo aparelho**; (b) enviando o arquivo na tela Imprimir. Aceita PDF, JPG, PNG e arquivos do Word, Excel, PowerPoint e LibreOffice (os de escritório precisam do **LibreOffice** no computador do sistema; a formatação pode mudar um pouco). Outros tipos: salvar como PDF.

- **Prévia** das folhas como vão sair, com confirmações (páginas, lados, orientação, cópias) antes de gastar a cota.
- **Prova:** imprimir só a 1ª folha ou 1 cópia e decidir se imprime o resto.
- **Vários arquivos** (até 20) e **Liberar todas**; a cota é conferida para o total antes de enviar: ou cabe tudo, ou nada sai.
- **Montagem:** fotos (1, 2, 4, 6 ou 9 por folha), banner em até 16 folhas, 1, 2 ou 4 páginas de PDF por folha.
- **Tamanho na folha:** Ajustar à folha (padrão), Original 100% ou 25% a 200%.
- **Imprimir como imagem:** para assinaturas digitais que saem tortas no papel (mais lento; precisa de Poppler, MuPDF ou Ghostscript).

**Escanear.** Usa o scanner do computador do sistema (WIA no Windows, SANE no Linux), gera PDF de várias páginas ou imagem e **não gasta cota**. Os recursos dependem do driver do scanner do cliente.

## 6. Gestão

Resumo do mês (cota, distribuído, impresso, gasto e economia mês a mês), conferência com o contador da impressora (SNMP por IP, ou anotação manual em impressora USB), **Relatórios** por período com filtros, pontos de atenção, planilha e PDF (o PDF não leva nomes de arquivos), **Denúncias** (bloqueio, denúncia de mensagem, filtro de palavras), cartaz com QR code, e Ajustes (tipo de lugar, bloqueio de tela, privacidade, licença).

**Privacidade.** O app **não guarda o conteúdo dos arquivos** (apagados após imprimir, em até 12 horas se enviados pelo app, ou no prazo da fila, 4 horas por padrão). O gestor vê nome do arquivo, páginas, data, impressora, custo e finalidade, não o conteúdo. Os dados ficam no computador do cliente; a única coisa que sai é a conferência da licença. Exclusão de conta: o nome vira "Pessoa removida" e mensagens e nomes de arquivos são apagados.

## 7. Licença e planos

- Sem chave: **30 dias** completos desde a instalação.
- Chave (começa com `FAF1.`) em Gestão, Ajustes, **Licença e ativação**, **Ativar**.
- Planos por **usuário** (pessoa com cota): Casa até 5, Pequeno 15, Médio 40, Grande 100, Rede 250. Acima do limite: aviso por 30 dias e depois só o cadastro de novas pessoas é bloqueado; ninguém para de imprimir. Valores: página de preços do site.
- Vencimento: aviso 15 dias antes e 15 dias de carência; depois impressão e liberação param até colar a chave de renovação. **Nada é apagado.**
- A cada 7 dias o app confere pela internet se a licença segue ativa, enviando só o número da licença, um código do computador, a versão e o sistema. Sem internet, segue 15 dias. A licença vale em **um computador de cada vez** (**Usar neste computador** para trocar).

## 8. Problemas comuns

| Sintoma | O que verificar |
| --- | --- |
| Celular não abre o endereço | Mesmo Wi-Fi; programa rodando; rede Privada e firewall liberado (Windows); `ufw allow 8080/tcp` (Linux); endereço que começa com `127.` só vale no próprio computador |
| Impressora "Folha a Folha" não aparece | Estilo precisa ser "Como impressora"; algumas redes bloqueiam o anúncio: adicionar pelo endereço |
| Imprimi e não apareceu no app | Abrir o app no mesmo aparelho; login próprio no computador: o gestor põe o nome na ficha em Equipe |
| "A impressão está parada" | Avaliação ou licença vencida: colar a chave; ou **Usar neste computador** / **Conferir agora**. Se a mensagem disser que a licença está **em uso em outro computador**, a chave vale para um computador por vez: **Usar neste computador** passa a licença para este, e o outro para |
| "Chave inválida" | Colar a chave inteira, de `FAF1.` ao fim |
| Word/Excel/PowerPoint recusado | Instalar o LibreOffice ou salvar como PDF |
| Prévia sem folhas desenhadas | Instalar Poppler, MuPDF ou Ghostscript |
| Scanner não aparece | Linux: grupos `scanner` e `lp`, `sane-utils`; Windows: scanner funcionando no Windows (WIA); modelos variam |
| Botão de imprimir apagado | Marcar as confirmações da prévia; informar para que é |
| Tela antiga depois de atualizar | Recarregar a página (F5) |

## 9. Limites e o que foi testado (não prometer além disto)

- Não controla **cópia no vidro** da multifuncional.
- Só controla o que passa por ele: quem imprime direto na impressora de verdade só é contado se ela estiver fechada para todos menos o computador do sistema. No Linux o gestor principal pode esconder as impressoras; em rede, fecha-se na própria impressora (em impressora alugada, combinar com a locadora).
- Depende do computador do sistema ficar ligado.
- Windows: desconto no envio e devolução manual; Linux: acompanha a fila e devolve sozinho.
- **Testado:** o instalador do Windows num Windows de verdade e o pacote do Linux num Ubuntu de verdade, ambos com impressora e scanner de verdade; o APK do Android num celular de verdade; a importação de equipe por planilha .csv no Windows. **Não coberto:** planilha .xlsx feita no Excel, Active Directory real, a janela própria e o ícone de bandeja do Linux em todos os ambientes de área de trabalho, todos os modelos de impressora e scanner, leitores de tela, celulares variados. Peça ao cliente para testar com os aparelhos dele antes de depender do sistema.
- **Android:** app instalado direto pelo APK, **fora da loja do Google Play** (ainda não está na loja); só abre a tela do servidor, que continua precisando do Windows ou do Linux na mesma rede. Quem instalou o APK de teste antigo precisa desinstalá-lo antes de instalar o novo. **iPhone e iPad:** só navegador, sem a impressora Folha a Folha. Não existe app para iPhone.
- O instalador do Windows não é assinado.

## 10. Para assistentes de atendimento (incluindo IA)

- Responda em português simples e direto. Pergunte primeiro: **sistema operacional, versão (rodapé da tela de entrada), a mensagem exata e o que a pessoa fez**.
- Use só o que está neste guia e no manual. Se não souber, diga que não sabe e indique o suporte: **contato@primorlabs.com.br**.
- **Não prometa** correção, prazo, compatibilidade com um modelo de impressora ou scanner, nem comportamento em aparelho que não foi testado. Diga o que foi só simulado.
- **Não peça** senha, chave de ativação completa nem dados de alunos ou funcionários. Nunca peça para apagar a pasta de dados.
- **Preço, desconto, cobrança e reembolso:** aponte a página de preços e o suporte; não invente valores.
- **Cancelamento e arrependimento:** quem compra pelo site tem 14 dias para desistir e receber o dinheiro de volta. O pedido é feito por e-mail ao atendimento; os passos estão na página "Como cancelar" do site (primorlabs.com.br/como-cancelar.html). Os 14 dias contam só da primeira compra, não de cada mensalidade. Depois deles não há reembolso: o cliente usa o app até o fim do período já pago. Quem paga no cartão em assinatura pode parar a renovação a qualquer momento, sem devolução, pedindo pelo mesmo caminho (página Como cancelar). Não prometa prazo de devolução do banco.
- **Lei e impostos:** a Primor Labs não é advogado nem contador; recomende consultar um profissional.
- **Concorrentes:** só fatos verificáveis; não compare com adjetivos nem dê orçamento de outras empresas.
- **Nunca** diga que o app é totalmente acessível a leitores de tela, que funciona em iPhone como impressora ou que o app Android está na loja do Google Play.

Contato: contato@primorlabs.com.br
