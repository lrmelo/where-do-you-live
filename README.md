# Where Do You Live

Mod de **código (Java)** para **Songs of Syx 0.70.x** que mostra, no mapa, **onde moram os
trabalhadores de um estabelecimento**.

Você abre o painel de uma sala, liga o destaque e vê as casas dos empregados daquela sala — mais os
próprios trabalhadores, reaproveitando o azul que o jogo já usa para marcar humanoides.

## O problema

O jogo responde só o caminho inverso. No painel de um cidadão dá para pular para a moradia dele, e
abrir o painel de uma sala destaca os funcionários andando no mapa — mas **nunca as casas onde eles
dormem**. Sem isso, decidir entre mudar uma casa de lugar ou mudar a produção vira tentativa e erro.

## Estado

Especificação fechada em 26/12/2026, após entrevista estruturada. Viabilidade confirmada por leitura
do código-fonte que acompanha o jogo (`info/SongsOfSyx-sources.jar`).

**Nada foi implementado e nada foi testado em jogo ainda.** Este repositório contém, por enquanto, só
a especificação.

## Decisões de projeto

- **O que é destacado:** as casas **e** os trabalhadores. Mostrar as duas pontas torna o vínculo
  casa↔trabalhador legível em vez de virar um conjunto de caixas soltas.
- **Aparência:** contorno grosso mais preenchimento leve, em **cor quente (amarelo/laranja)** — o azul
  já significa "trabalhador", e o contorno é o que sobrevive ao zoom afastado.
- **Comportamento:** o destaque é **alternável** — liga e permanece até ser desligado, em vez de sumir
  quando o painel fecha (que é a limitação da versão vanilla). Com o modo ligado, ele **segue a
  seleção**: abrir o painel de outra sala já troca o destaque para ela.
- **Gatilhos:** ícone dentro do painel do estabelecimento **e** atalho de teclado rebindável.
- **Abrangência:** o botão aparece em todas as salas que usam o sistema de emprego, mesmo com zero
  empregados, para que sua posição seja previsível.
- **Resumo no painel:** número de empregados, número de casas distintas e o empregado com pior
  deslocamento. Esse último não é inventado — o jogo já calcula um `Commute` por sala
  (`RoomEmploymentIns.proximity()`, derivado dos segundos de caminhada até a casa).
- **Casos de borda:** tratados explicitamente e exibidos como aviso no painel — por exemplo
  "7 empregados, 5 casas, 2 sem moradia" — em vez de simplesmente não desenhar nada. Cobre
  trabalhador sem casa, morador de quarto coletivo e cidadão que mora fora do mapa.
- **Carregamento:** forçado em jogos e saves existentes (`forceInit()`), já que o objetivo é usar na
  cidade atual. Como é só visualização, praticamente não salva estado.
- **Idioma:** strings centralizadas em um único arquivo, em português.

### Fora de escopo nesta fase

Destacar várias salas ao mesmo tempo; o caminho inverso (clicar numa casa e ver onde os moradores
trabalham); publicação na Steam Workshop. Todos são fases futuras, não esquecimentos.

## Como vai funcionar (verificado no código-fonte do jogo)

| Necessidade | De onde vem |
|---|---|
| Empregados de uma sala | `RoomInstance.employees().employees()` → `LIST<Humanoid>` |
| Moradia de cada cidadão | `STATS.HOME().GETTER` guarda o tile; `HOME.get(tx, ty)` resolve a moradia |
| Tiles da casa (para desenhar em cima) | `RoomInstance.body()` (implementa `AREA`) |
| Atalho de teclado | Precisa ser uma `Key` registrada — o hook `keyPush` do sistema de scripts não é chamado nesta versão |
| Renderização do destaque | Interface pública `ON_TOP_TILE` (ver risco abaixo) |
| Carregamento do jar | `<mod>/V70/script/*.jar`; `ScriptEngine` só carrega scripts listados no save ou com `forceInit()` |

**Risco técnico conhecido:** `SettOverlay.ents()` desenha no máximo **100 contornos por quadro**
(`objects = new ArrayList<>(100)`). Uma cidade grande estoura isso, então o destaque das casas precisa
de render próprio via `ON_TOP_TILE`, em vez de apenas empilhar em `SETT.OVERLAY().add(...)`.

## Requisitos

- Songs of Syx **0.70.x** (pasta de versão `V70`). O jogo traz um JDK completo em `jre/bin`, que é o
  compilador usado aqui.
- A V71 trocou o sistema de mods por completo — nada deste projeto vale para ela sem revisão.

## Estrutura prevista

```
where-do-you-live/
├── _Info.txt            metadados do mod (nome, autor, versão)
├── V70/
│   ├── assets/
│   │   ├── init/        regras, se houver
│   │   └── text/        strings de interface
│   └── script/          o jar compilado
└── src/                 código-fonte Java
```
