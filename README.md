# Silakka54 · Layout Vial

Configuração pessoal do **Silakka54**, pensada para programação e produtividade no macOS, com QWERTY, símbolos de código acessíveis pelos polegares, navegação sem sair da posição de digitação e atalhos do sistema.

## O teclado

O [Silakka54](https://github.com/Squalius-cephalus/silakka54) é um projeto de teclado mecânico split de 54 teclas: cada metade tem 4 × 6 teclas principais, com colunas escalonadas (column stagger), e três teclas de polegar. O projeto original com fio utiliza controladores RP2040 Zero, soquetes hot-swap compatíveis com switches MX e firmware baseado em QMK/Vial. O layout abaixo é uma configuração independente, não um firmware nem um fork do hardware.

## Arquivo de configuração

- [layout-silakka54.vil](layout-silakka54.vil): exportação original do Vial (28/12/2026).
- 8 camadas disponíveis; 0, 1 e 2 configuradas. Camadas 3 a 7 transparentes, sem ativações próprias.
- Formato Vial versão 1; protocolos Vial 6 e VIA 9 reportados no arquivo. Não são versões do aplicativo.
- Sem macros, combos, Tap Dance ou Key Overrides personalizados ativos na exportação.

## Camadas

Os mapas representam as posições físicas da esquerda para a direita, sem reproduzir exatamente o escalonamento do teclado. A barra vertical central separa as metades. Nas teclas de dupla função, a primeira indicação corresponde ao toque e a segunda a segurar. A metade direita está espelhada em relação à ordem interna da matriz no arquivo Vial. As legendas de símbolos assumem **US ANSI** como fonte de entrada do sistema; ABNT2, outras fontes e remapeadores podem produzir caracteres ou atalhos diferentes. Cmd corresponde a GUI no QMK (Super/Windows em outros sistemas).

### Layer 0 — Base

```text
`           1           2           3           4           5            │  6           7           8           9           0           \
Tab         Q           W           E           R           T            │  Y           U           I           O           P           Backspace
Esc/Ctrl    A           S           D           F           G            │  H           J           K           L           ;           '
Hyper       Z           X           C           V           B            │  N           M           ,           .           /           Shift
                                    Alt         Cmd         Space/L1     │  Space/L2    Enter/Shift Ctrl
```

- Esc ao tocar, Ctrl esquerdo ao segurar (posição tradicional do Caps Lock).
- Hyper no canto inferior esquerdo: Ctrl + Alt/Option + Shift + GUI/Cmd juntos, para atalhos configurados no sistema. Não envia uma letra.
- Backspace no extremo direito da segunda fileira.
- Polegar esquerdo interno: toque = Espaço, segurar = Layer 1. Polegar direito interno: toque = Espaço, segurar = Layer 2.
- Polegar direito central: Enter ao tocar, Shift direito ao segurar. Shift direito também tem tecla dedicada.

### Layer 1 — Símbolos e funções

```text
`           F1          F2          F3          F4          F5           │  F6          F7          F8          F9          F10         F11
▽           !           @           #           $           %            │  |           {           }           [           ]           F12
▽           ~           _           -           +           =            │  :           (           )           <           >           ▽
▽           `           ^           &           *           \            │  ;           '           "           /           ?           ▽
                                    ▽           ▽           ▽            │  ▽           ▽           ▽
```

Segure **Space/L1** com o polegar esquerdo. A fileira numérica concentra F1–F11; F12 fica na posição do Backspace.

Referências para memorização (a posição é a tecla visível no Layer 0):

| Grupo | Posições e resultado (US ANSI) |
| --- | --- |
| ! @ # $ % | Q W E R T |
| Chaves e colchetes | U → `{`, I → `}`, O → `[`, P → `]` |
| Parênteses | J → `(`, K → `)` |
| Operadores | S → `_`, D → `-`, F → `+`, G → `=` |
| Comparação | L → `<`, ; → `>` |
| Pontuação | H → `:`, N → `;`, M → aspas simples, vírgula → aspas duplas |
| Barras | Y → barra vertical, B → barra invertida, ponto → barra normal, / → `?` |
| Outros | A → `~`, Z → crase, X → `^`, C → `&`, V → `*` |

### Layer 2 — Navegação, mídia e atalhos

```text
▽           Cmd+⇧+1     Cmd+⇧+2     Cmd+⇧+3     Cmd+⇧+4     Cmd+⇧+5      │  ▽           ▽           ▽           ▽           ▽           ▽
Caps        ▽           ▽           ▽           ▽           ▽            │  PgUp        Cmd+←       ↑           Cmd+→       ▽           Delete
▽           Ctrl        Alt         Cmd         Shift       ▽            │  PgDn        ←           ↓           →           ▽           Vol+
▽           ▽           ▽           ▽           ▽           ▽            │  Cmd+[       Cmd+]       Retroceder  Play/Pause  Avançar     Vol−
                                    ▽           ▽           ▽            │  ▽           ▽           ▽
```

Segure **Space/L2** com o polegar direito.

- Mão direita: **I = ↑, J = ←, K = ↓, L = →** (navegação em T invertido). U/O acionam Cmd+←/→ (início/fim de linha em muitos aplicativos macOS).
- Y/H = Page Up/Down; Backspace = Delete.
- A/S/D/F = Ctrl, Alt, Cmd e Shift dedicados enquanto a camada está ativa. Não são Home Row Mods no Layer 0.
- 1–5 = Cmd+Shift+1–5; o comportamento depende do aplicativo ou do sistema (por exemplo, Cmd+Shift+3/4/5 para captura de tela no macOS).
- N/M = Cmd+[ e Cmd+] (atalhos dependentes do aplicativo). Vírgula = retroceder, ponto = reproduzir/pausar, / = avançar. A posição de aspas aumenta o volume; Shift direito diminui.
- Tab vira Caps Lock.

`▽` significa transparente: usa a função da camada ativa inferior, não uma tecla desativada.

## Como carregar o layout

1. Baixe o [Vial](https://get.vial.today/download/) para seu sistema e o arquivo [layout-silakka54.vil](layout-silakka54.vil) (no GitHub, use Download raw file).
2. Com a alimentação USB desconectada, conecte as duas metades pelo cabo TRRS, se for a versão com fio que usa esse conector. Só depois conecte o USB. **Nunca insira ou retire o TRRS com o teclado energizado.**
3. Abra o Vial e selecione o Silakka54. Confirme que o dispositivo é compatível e tem as oito camadas. Tenha outro teclado disponível para recuperação.
4. Antes de modificar qualquer coisa, salve o layout atual em **File → Save current layout…** com outro nome, por exemplo `backup-original.vil`.
5. Em **File → Load saved layout…**, escolha `layout-silakka54.vil`. O Vial grava as configurações no teclado; isso substitui a configuração existente, não instala firmware.
6. Confira as camadas 0–2 na interface. Faça um teste de todas as teclas no Key Tester, incluindo ambas as metades, Espaço/Enter/Esc ao toque e os modificadores e camadas ao segurar. Teste os atalhos no sistema, em um editor sem dados importantes.
7. Desconecte e reconecte apenas o USB e confirme que o layout permaneceu salvo. Se necessário, restaure o backup pelo mesmo menu de carregamento.

Se o Vial recusar a importação, não force a alteração do identificador de teclado no arquivo. Confirme a revisão, o firmware, as dimensões da matriz e a quantidade de camadas do dispositivo. A versão wireless comercial do Silakka54 não é compatível com o firmware QMK/Vial original; este arquivo não é destinado a ela. Consulte a [wiki do projeto](https://github.com/Squalius-cephalus/silakka54/wiki). Não é necessário atualizar firmware para carregar um arquivo compatível.

## Como personalizar no Vial

1. Abra o teclado na aba **Keymap** e escolha o número da camada na parte superior.
2. Clique na tecla que deseja alterar no desenho e escolha sua nova função na paleta inferior (Basic, Layers, Quantum, Media etc.). Alterações de teclas são gravadas imediatamente no dispositivo.
3. Para uma função de toque/segurar, escolha Mod-Tap (Quantum) ou Layer-Tap (Layers). Defina a tecla enviada ao tocar e o modificador/camada correspondente ao segurar. Ex.: Esc/Ctrl, Enter/Shift ou Espaço/Layer 1.
4. Para teclas não expostas diretamente, clique duas vezes na posição ou escolha **Any** na paleta Basic e informe um keycode compatível com o firmware. Exemplos que constam neste layout:

| Keycode | Comportamento |
| --- | --- |
| `LCTL_T(KC_ESCAPE)` | Esc ao tocar, Ctrl ao segurar |
| `RSFT_T(KC_ENTER)` | Enter ao tocar, Shift ao segurar |
| `LT1(KC_SPACE)` | Espaço ao tocar, Layer 1 ao segurar |
| `LT2(KC_SPACE)` | Espaço ao tocar, Layer 2 ao segurar |
| `HYPR(KC_NO)` | Hyper |
| `LSFT(KC_1)` | Shift + 1 ( ! em US ANSI ) |
| `LGUI(KC_LEFT)` | Cmd + ← |
| `KC_TRNS` | Transparente |

Os nomes acima são os da exportação Vial; ao utilizar Any, verifique se o configurador aceita o nome ou use o controle gráfico equivalente. Não confunda `KC_TRNS` com `KC_NO` (sem ação). Preserve o acesso às camadas nos polegares, principalmente ao criar camadas novas.

Se uma tecla de dupla função dispara Espaço em vez de layer, ou Ctrl/Shift no lugar de Esc/Enter, revise **QMK Settings → Tap-Hold** (quando disponível). Ajuste o tapping term e teste em incrementos pequenos, mantendo um backup antes das mudanças. Macros, combos, Tap Dance e overrides são opcionais e não foram necessários para este layout.

## Manter o layout versionado

- Exporte novamente em **File → Save current layout…** após cada alteração validada; mantenha a extensão `.vil`.
- Substitua `layout-silakka54.vil` no repositório, revise as diferenças e atualize os mapas e a documentação quando mudar o mapa.
- Não edite manualmente o UID ou os campos de protocolo para contornar incompatibilidade. Antes de publicar novas exportações, verifique se macros não contêm senhas ou textos privados.
- Use commits descritivos para poder voltar a qualquer versão e compartilhar a mesma configuração entre teclados compatíveis.

## Referências

- [Silakka54 — projeto original](https://github.com/Squalius-cephalus/silakka54)
- [Silakka54 — guia de montagem e segurança TRRS](https://github.com/Squalius-cephalus/silakka54/wiki/Build-Guide)
- [Vial — primeiros passos](https://get.vial.today/manual/first-use.html), [camadas](https://get.vial.today/manual/layers.html), [Any key](https://get.vial.today/manual/any-key.html) e [Quantum](https://get.vial.today/manual/quantum.html)
- [QMK — keycodes](https://docs.qmk.fm/keycodes) e [Tap-Hold](https://docs.qmk.fm/tap_hold)

Validação documental: mapas derivados da exportação original. A importação em uma segunda unidade depende de teste físico.
