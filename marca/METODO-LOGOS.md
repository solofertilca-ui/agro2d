# Método: palavras que viram logo

Referência: reel "Turning Words Into Logos" (@evaderszn), analisado a partir de prints.
O vídeo não foi assistido com áudio; a lógica abaixo foi deduzida dos exemplos visíveis.

## Princípio
A palavra é o logo. Uma única letra (ou par de letras) muda para **encenar o significado
da palavra**; todo o resto fica numa tipografia neutra, de peso único, sem efeitos.
O "clique" vem de a letra **já ter a forma** do símbolo — a intervenção só revela isso.

## Tipos de intervenção (exemplos do vídeo)
| Tipo | Como funciona | Exemplos |
|---|---|---|
| Troca por símbolo parecido | letra vira um sinal de forma quase igual | Surpr**!**se (i→!), Calcula**+**or (t→+), Passw**\***rd (o→\*), **✓**ote (V→✓), Bra**⠿**e (ll→pontos braille) |
| Letra encena a ação | letra muda de posição para fazer o que a palavra diz | Lay**_**ng (o "i" deitado), **L**APTOP (L alongado = notebook aberto) |
| Letra vira o objeto | detalhe mínimo transforma a letra na coisa | mo**u**se (u com a rodinha), **u**nicorn (u girado com chifre), hea**dp**hones (d e p espelhados = fones) |
| Símbolo no miolo | o espaço interno da letra recebe o símbolo | N**O**RTH (bússola dentro do O) |

## Passos
1. **Defina o significado** que a palavra precisa carregar (uma ideia só).
2. **Liste as letras** da palavra e, para cada uma, os símbolos de forma parecida ligados ao significado.
3. **Escolha a correspondência mais óbvia** — a que a pessoa entende sem explicação.
4. **Faça uma única intervenção**, a menor possível. O resto da palavra não muda.
5. **Teste a leitura**: a palavra continua legível de relance? Se precisa ser explicada, descarte.
6. **Teste o tamanho**: o detalhe sobrevive em tamanho pequeno? Se não, engrosse ou simplifique.

## Critérios de corte
- Mais de uma intervenção na mesma palavra → corte uma.
- Símbolo sem forma parecida com a letra → é colagem, não o método.
- Clichê de categoria (ex.: "s"→"$" em finanças, seta subindo) → só se nada melhor existir.
- Peso do traço do elemento novo **igual** ao da fonte; diferenças aparecem na hora.

## Limite importante: logotipo ≠ ícone
O método gera **logotipos (palavra inteira)** — para cabeçalho, tela de abertura, relatórios e redes.
Ícone de app tem 29–60 px e não comporta uma palavra longa. Para o ícone, **extraia a letra
transformada** (ou o monograma) e aplique as regras de ícone: um símbolo, traço grosso, zona segura.

---

# Marca Agropecuária 2D (base para os próximos logos)

## Comunicação oficial (no app)
- Nome: **Agropecuária 2D** · nome curto: **Agro 2D**
- Descrição (manifest): *Gestão de custos, margem bruta e lucro por cultura*
- Subtítulo do cabeçalho: *Gestão de custos e resultados*
- Culturas citadas nas boas-vindas: milho, melancia, ovinos (🌽🍉🐑)
- Público: os sócios ("Resumo por sócio", "Conta 2D")

## Ícone atual (no ar desde dez/2026)
- Monograma **2D** derivado da logo original (sem a seta), "2" sobreposto ao "D" com folga.
- Miolo do D com **barras crescentes** → comunica gestão/lucro (tipo "símbolo no miolo").
- Cores: fundo `#2e5e2a` (verde do tema), letras `#f1ebdf` (creme). Fonte do desenho: `icon.svg`.
- Alternativas descartadas pelo usuário: folha vazada, folha solta, sol, sulcos, grão de café, gota.

## Palavras da marca já testadas com o método
Ver `marca/exercicio-palavras-logo.png`.
- **Agropecuária** — acento do "á" vira folha. *Mais forte: mudança mínima, forma já idêntica.*
- **Agro** — perna do "g" passa a linha do solo e vira raiz. *Forte, mas exige uma segunda cor.*
- **Lucro** — "L" vira eixos de gráfico, letras sobem. *Lê bem, mas mexe em várias letras.*
- **Margem** — "M" vira gráfico de linha subindo. *Funciona; o pico fino precisa de ajuste.*
- **Custos** — "s" vira "$". *Clichê; evitar.*

## Logotipo no app (desde dez/2026)
- Cabeçalho: "Agropecuária 2D" em **Poppins SemiBold convertida em contorno** (SVG inline no `index.html`,
  sem depender de fonte externa, funciona offline), com o **acento do "á" virando folha** `#9ccc5a`.
  Texto oculto para leitores de tela mantém o nome acessível.
- Emojis da marca removidos (🌽 do cabeçalho, 🌽🍉🐑 das boas-vindas).
- O "2D" do logotipo é o **monograma do ícone** (2 sobreposto ao D, barras no miolo), na altura das maiúsculas da Poppins.
- Convivem a folha (logotipo) e as barras (ícone): escolha do usuário.

## Decisões em aberto
- Poppins SemiBold é a fonte do logotipo; o restante da interface segue com a fonte do sistema.
- Os emojis funcionais da interface (abas, botões, avisos) continuam.

## Regra de processo
Mostrar opções e **esperar a escolha do usuário** antes de aplicar qualquer mudança visual no app.
