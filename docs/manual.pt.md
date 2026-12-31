# Watchdog: manual do utilizador

O resumo está no [README](../README.pt.md). Manual em português de Portugal.

## O que faz e como funciona
Seleciona-se um elemento da página, como um preço ou um estado de encomenda, e a extensão volta a lê-lo ao ritmo definido, comparando o texto ou o valor. Quando o conteúdo se altera, surge um aviso. Os dados ficam apenas no navegador.

**Privacidade.** As páginas vigiadas carregam no navegador, como em qualquer visita, e nada é enviado para fora. A lista de vigilâncias e os últimos valores ficam no navegador. O único outro pedido é a verificação de atualizações, que não envia credenciais nem cookies. Sem análises.

## Funcionalidades

- **Vigiar o que interessa.** Preços, stock, páginas de estado ou listas: uma notificação e um sinal sonoro avisam da mudança.
- **Seleção com o rato.** Comparação como texto ou como o primeiro número.
- **Intervalo à medida.** De 1 minuto a 24 horas por vigilância. Editar, pausar, verificar já, remover.
- **Com a sessão já iniciada.** Cada verificação abre a página num separador em segundo plano, por isso páginas com início de sessão funcionam.
- **Um só aviso.** Um elemento em falta ou uma verificação falhada avisam uma vez, até recuperar.
- **Limites.** Não cobre elementos em iframes de outra origem nem shadow DOM fechado. O navegador tem de estar aberto.

## Instalação

1. Descarregar `almighty-watchdog-opera.zip` (Opera) ou `almighty-watchdog-chrome.zip` (Chrome) da [versão mais recente](https://github.com/pmsnascimento/almighty-watchdog/releases/latest) e extrair para uma pasta permanente.
2. Em `opera://extensions` ou `chrome://extensions`, ativar **Developer mode** (modo de programador).
3. Clicar em **Load unpacked** (carregar sem compactação) e selecionar essa pasta.

## Como usar

1. Abrir a página e clicar no ícone do Watchdog, depois em **+**.
2. Clicar no elemento a vigiar. O navegador pede acesso uma vez por site.
3. Escolher de quanto em quanto tempo verificar (de 1 minuto a 24 horas) e se a comparação é feita como texto ou como o primeiro número do elemento.
4. Deixar o navegador aberto. Surge uma notificação e um sinal sonoro quando o elemento muda, desaparece ou a verificação falha.
5. Na lista é possível editar, pausar, verificar já ou remover cada vigilância.

![Escolher o elemento a vigiar numa página de demonstração](screenshots/pt/pick.png)

![O formulário para adicionar uma vigilância](screenshots/pt/add-watch.png)

![A lista de páginas vigiadas](screenshots/pt/sites.png)

![O formulário para editar uma vigilância](screenshots/pt/edit-watch.png)

![O separador Estado](screenshots/pt/status.png)

## Definições

O popup tem os separadores Estado, Sites, Notificações, Definições, Monitorização e Sobre. As **Definições** têm o tema e os interruptores da monitorização, da notificação de alerta e do som. O intervalo e o modo de comparação são de cada vigilância. **Exportar definições** e **Importar definições** usam um ficheiro JSON; a lista de vigilâncias não faz parte dele.

![O separador Definições](screenshots/pt/settings.png)

O separador **Notificações** tem um interruptor para cada tipo de aviso: alteração, elemento em falta e verificação falhada. Estão todos ligados por defeito.

![O separador Notificações](screenshots/pt/notifications.png)

## Monitorização

O separador **Monitorização** tem o registo (nível, tamanho do ficheiro, ficheiros a manter, retenção, copiar informação de diagnóstico) e um gráfico de recursos com os períodos ao vivo, 1 h, 24 h e 7 d. O código só é carregado quando o separador é aberto. O interruptor **Monitorização** (também nas Definições) pára a amostragem e a escrita do histórico; o histórico e o registo ficam.

- A memória é a memória JavaScript da janela aberta, não a do processo em segundo plano.
- O disco usado é a estimativa do navegador para os dados guardados. Os navegadores não dão às extensões valores de CPU nem de E/S de disco.
- O histórico grava-se depois de aberto o separador, enquanto a janela estiver aberta.
- Não há pasta de registos nem pasta de configuração.

![O separador Monitorização](screenshots/pt/monitoring.png)

## Idioma e atualizações

![O separador Sobre](screenshots/pt/about.png)

O separador **Sobre** tem a lista de idiomas, **Importar idioma** e a verificação de atualizações.

A extensão apenas procura atualizações: nada é descarregado nem instalado automaticamente e não há notificação.

- **Quando:** ao abrir o separador **Sobre** pela primeira vez, com **Procura automática** ligada (predefinição), e com **Procurar agora**. Não há procura em segundo plano.
- **O que é enviado:** um pedido à API pública de versões do GitHub (`api.github.com`), sem credenciais nem cookies. Como em qualquer pedido web, o GitHub vê o endereço IP.
- **Resultado:** a versão mais recente é indicada no separador e o botão **Obter** abre a página de versões no GitHub. Sem versão mais recente, o botão mostra **Atualizado**.
- **Desligar:** **Sobre** > **Atualizações** > **Procura automática**. **Procurar agora** continua a funcionar.
- **Para atualizar:** descarregar o novo zip, substituir os ficheiros na mesma pasta e recarregar a extensão na página de extensões. Manter a mesma pasta conserva as definições e os dados.

## Adicionar um idioma

1. No separador **Sobre**, clicar em **Exportar inglês**. É guardado o `en.json`, o ficheiro de referência, com todas as chaves de `locales/en.json`.
2. Definir `_code` (por exemplo `fr` ou `x-meu`) e `_name` (o nome mostrado na lista) e traduzir os restantes textos. Manter todas as chaves, sem acrescentar nenhuma. Nenhum texto pode ficar vazio.
3. No separador **Sobre**, clicar em **Importar idioma** e selecionar o ficheiro.

O ficheiro tem o limite de 1 MB e fica guardado no armazenamento da extensão. Um código novo acrescenta um idioma. O nome do ficheiro é livre; um ficheiro sem `_code` recebe o nome do código, como `fr.json`.

As traduções podem ser enviadas através de Issues.

## Comunicar um problema

O **Sobre** tem **Comunicar um problema**. A pré-visualização é exatamente o que sai: endereços, caminhos, emails, chaves e dados parecidos são removidos. **Guardar relatório em zip** descarrega-o, **Copiar para a área de transferência** copia-o e **Abrir problema no GitHub** abre um problema novo com o tipo e a descrição preenchidos; o zip é anexado lá manualmente. Depois de um erro inesperado, o arranque seguinte mostra o formulário uma vez.

Nenhum dado é recolhido nem enviado sem um clique explícito: sem telemetria, sem envios automáticos ou em segundo plano. As exceções são o que for configurado pelo utilizador e a verificação de atualizações, que pode ser desligada.

Os **Registos** levam a última sessão (desde o arranque do navegador), as últimas 24 horas (por defeito) ou os últimos 7 dias, até 2 MB de texto. **Adicionar ficheiro...** anexa capturas de ecrã ou outros ficheiros escolhidos manualmente (no máximo 5 ficheiros e 10 MB no total; nomes inseguros são recusados). Os nomes são limpos, mas o conteúdo **não é censurado**; vai só para o zip.

![O formulário Comunicar um problema](screenshots/pt/report.png)

## Licença

Utilização pessoal gratuita. Não é permitida utilização comercial, cópia nem engenharia inversa. Ver [LICENSE](../LICENSE).
