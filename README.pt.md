English: [README.md](README.md)

<p align="center"><img src="assets/logo.svg" width="96" alt="Logótipo do Almighty Watchdog"></p>

# Almighty Watchdog

**Avisa quando um elemento escolhido de uma página web muda.**

Uma extensão de navegador que reabre a página a intervalos definidos, dentro do navegador, e compara o elemento. Os dados ficam no navegador.

Opera e Chrome · Sem conta · Sem nuvem

## Capturas de ecrã

![A lista de páginas vigiadas](docs/screenshots/pt/sites.png)

## O que resolve

Verificar à mão um preço, um stock ou o estado de uma encomenda demora tempo, e é fácil uma alteração passar despercebida. O Watchdog verifica o elemento escolhido e emite um aviso quando muda.

## Como funciona

1. O elemento é escolhido na página com o rato.
2. Ao intervalo definido, a página abre num separador em segundo plano, com a sessão já existente no navegador.
3. O elemento é comparado como texto ou como o primeiro número que contém.
4. Uma alteração, um elemento em falta ou uma verificação falhada dão origem a um aviso.

## Funcionalidades

- **Intervalo flexível**: de 1 minuto a 24 horas por vigilância.
- **Avisos**: notificação, sinal sonoro curto e contador no ícone.
- **Sem repetições**: um elemento em falta ou uma verificação falhada avisam uma vez, até recuperar.
- **Sessões iniciadas**: as páginas com início de sessão funcionam.
- **Lista de vigilâncias**: editar, pausar, verificar já ou remover.
- **Limites**: sem iframes de outra origem nem shadow DOM fechado; o navegador tem de estar aberto.

## Privacidade e dados

A lista de vigilâncias e os últimos valores ficam no navegador. As páginas vigiadas carregam como em qualquer visita. O único outro pedido é a verificação de atualizações (GitHub), ao abrir o separador Sobre ou com **Procurar agora**, sem credenciais nem cookies. Apenas verifica: nada é descarregado nem instalado. Para desligar: Sobre > **Procura automática**. Sem análises. Não são necessárias chaves.

## Idiomas

A interface está em ficheiros de idioma simples. Qualquer pessoa pode adicionar um idioma em falta sem alterar a aplicação. Ver [Adicionar um idioma](docs/manual.pt.md#adicionar-um-idioma).

## Obter

- [Versão mais recente](https://github.com/pmsnascimento/almighty-watchdog/releases/latest): `almighty-watchdog-opera.zip` ou `almighty-watchdog-chrome.zip`
- [Manual em português](docs/manual.pt.md) · [User manual (English)](docs/manual.md)

Início rápido: [instalar a extensão](docs/manual.pt.md#instalação), abrir uma página, clicar no ícone do Watchdog, depois em **+**, e escolher o elemento.

## Licença

Utilização pessoal gratuita. Não é permitida utilização comercial, cópia nem engenharia inversa. Ver [LICENSE](LICENSE).

## Detalhes técnicos

Manifest V3 · JavaScript · Opera e Chrome · Sem dependências
