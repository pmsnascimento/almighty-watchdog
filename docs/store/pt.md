# Almighty Watchdog: ficha da loja

## Resumo

Escolher um elemento numa página web e receber notificação e som quando muda. Sem atualizar a página à mão.

## Descrição

À espera que um preço baixe, que um artigo volte a haver em stock ou que uma página de estado fique verde? Verificar à mão gasta tempo e a alteração pode passar despercebida na mesma. O Watchdog abre a página de tempos a tempos, compara o elemento escolhido e avisa quando muda.

Funcionalidades

- Elemento escolhido com o rato.
- Comparação como texto ou como o primeiro número do elemento.
- Verificação entre 1 minuto e 24 horas, definida em cada vigilância.
- Notificação e sinal sonoro para uma alteração, um elemento em falta ou uma verificação falhada. Cada tipo de aviso pode ser desligado.
- Editar, pausar, verificar já ou remover cada vigilância.
- As páginas com início de sessão funcionam, porque cada verificação usa a sessão já iniciada no navegador.
- Português europeu e inglês. É possível importar outros idiomas a partir de um ficheiro.

A saber

- O navegador tem de estar aberto.
- Cada verificação abre a página num separador em segundo plano e fecha-o no fim.
- Não é possível vigiar elementos em molduras de outro site nem em shadow DOM fechado.

Privacidade

- Sem estatísticas de utilização e sem conta.
- A lista de vigilâncias (endereço da página, elemento, nome e último valor) fica no navegador.
- O registo guarda apenas nomes de eventos e números de vigilância, nunca texto nem endereços das páginas.
- A rede é usada para abrir as páginas vigiadas e para procurar uma versão nova. Essa procura consulta a API pública de versões do GitHub ao abrir o separador Sobre (pode ser desligada) ou com Procurar agora, sem chaves de acesso nem cookies. Apenas procura: nada é descarregado nem instalado automaticamente. Desliga-se em Sobre > Atualizações > Procura automática.
- Um relatório de problema só sai quando é enviado pelo utilizador. Endereços, caminhos, emails e chaves são removidos do texto e há uma pré-visualização antes. Os ficheiros anexados não são alterados.

## Justificação das permissões

### storage

Guarda no navegador a lista de vigilâncias, o elemento que está a ser adicionado e os interruptores das notificações.

### alarms

Acorda a extensão à hora da verificação seguinte. Sem nada a vigiar, não há alarme.

### notifications

Mostra o aviso quando um elemento vigiado muda, desaparece ou não pode ser verificado.

### offscreen

Toca o sinal sonoro do aviso. A parte de uma extensão que corre em segundo plano não consegue tocar som sozinha.

### scripting

Coloca o seletor de elementos na página atual ao carregar no botão de adicionar e lê o texto do elemento vigiado na página aberta para a verificação.

### activeTab

Dá acesso ao separador atual apenas depois de abrir a extensão e carregar no botão de adicionar, para permitir escolher o elemento.

### Permissões opcionais de sites (http://*/*, https://*/*)

Necessárias para abrir e ler mais tarde uma página vigiada, sem qualquer clique. Nada é concedido na instalação: o navegador pede um site de cada vez, ao adicionar uma vigilância. Como é possível vigiar qualquer página web, o padrão tem de abranger qualquer site.

## Novidades

### Versão 0.9.3

- Dados guardados danificados já não impedem as verificações, a janela, o registo nem o relatório de problemas.
- Escolher um elemento numa página que não o permite mostra uma mensagem.
- A verificação de atualizações desiste ao fim de 10 segundos.
- O relatório de problemas também remove valores escritos como senha ou palavra-chave.

### Versão 0.9.2

- Os textos em português passam a usar uma forma impessoal.

### Versão 0.9.1

- Novo separador Estado, com o estado atual, contadores e quadros de resumo.
- Novo separador Notificações: cada tipo de aviso pode ser desligado.
- Campos numéricos melhorados, com botões próprios, roda do rato e setas do teclado.
- Botões do mesmo tamanho, interruptores nas opções de ligar e desligar e cores e dicas atualizadas.
- O separador Sobre passa a ter uma só ligação para as outras aplicações.
