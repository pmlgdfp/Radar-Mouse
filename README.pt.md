# Radar Mouse

O rato como num sistema de radar.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/Radar-Mouse/releases/latest) · [Manual em PDF](manual/Radar-Mouse-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Radar-Mouse/total?label=downloads)

![Radar Mouse](images/radar-mouse.png)

## Instalar e usar, em resumo

1. Descarrega [`Radar-Mouse-Quick.exe`](https://github.com/pmlgdfp/Radar-Mouse/releases/latest/download/Radar-Mouse-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. Carrega na roda do rato para arrastar o mapa, e no botão direito para abrir o Radar Menu.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

O **Radar Mouse** muda o que o rato faz no radar: a roda carregada arrasta o mapa e o botão direito abre o Radar Menu do TopSky. No radar de solo, a roda faz zoom devagar e à volta do rato.

### Para que serve

- Mexer no mapa sem teclado.
- Abrir os menus onde está o rato.
- Aproximar o radar de solo sem saltos.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/Radar-Mouse/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Radar-Mouse-Quick.exe`](https://github.com/pmlgdfp/Radar-Mouse/releases/latest/download/Radar-Mouse-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`Radar-Mouse-Setup.exe`](https://github.com/pmlgdfp/Radar-Mouse/releases/latest/download/Radar-Mouse-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`Radar-Mouse.zip`](https://github.com/pmlgdfp/Radar-Mouse/releases/latest/download/Radar-Mouse.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Radar-Mouse.dll`](https://github.com/pmlgdfp/Radar-Mouse/releases/latest/download/Radar-Mouse.dll) | Só o plugin. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **Radar-Mouse-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **Radar Mouse** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **Radar-Mouse-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **Radar-Mouse-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **Radar-Mouse.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Radar-Mouse.dll**.
3. Clica em **Radar Mouse** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **Radar-Mouse-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **Radar-Mouse-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **Radar Mouse**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

## No radar

### Os botões

![Os botões](images/radar-mouse-numbered.png)

## Passo a passo

### Arrastar o mapa

1. Carrega na roda do rato e mexe-o, sem a largar.
2. Larga quando o mapa estiver onde queres. O zoom não muda.

### Abrir o Radar Menu

1. Clica com o botão direito num sítio vazio do mapa.
2. Em cima de uma etiqueta, de uma lista ou de uma janela, o botão direito faz o mesmo de sempre.

### Zoom no radar de solo

1. Põe o rato onde queres aproximar e roda.
2. Da próxima vez abre com o mesmo zoom e no mesmo sítio.

### Medir distâncias

1. O duplo clique no radar deixa de pôr a régua amarela. Para medir, usa as ferramentas do TopSky.

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| O botão direito não abre o menu. | Fecha e abre o EuroScope: o TopSky só lê a tecla nova quando abre. O TopSky tem de estar ligado. |
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Radar-Mouse/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Radar-Mouse
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
