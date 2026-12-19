# Dados dos ensaios: braço robótico SO-101

Dados dos ensaios no braço real usados no Trabalho de Conclusão de Curso
*Braço robótico SO-101 de baixo custo: identificação e controle PID das
juntas e modelagem cinemática*. O trabalho foi feito no curso de Engenharia de
Controle e Automação do Ifes, campus Serra, em 2026. O repositório traz só os
ensaios que compõem as tabelas e figuras do Capítulo 4 do texto, todos da
mesma campanha, e as duas campanhas preliminares de PID que o texto cita
(`pid/preliminares/`). As demais sessões de desenvolvimento ficaram de fora. A pasta `videos/` traz
vídeos ilustrativos de três ensaios, e o programa usado nos ensaios está
disponível como executável para Windows (ver o fim deste arquivo).

A maior parte dos arquivos são séries medidas, amostra a amostra. Alguns são
resumos derivados e vêm indicados como tal nas tabelas abaixo.

Licença: [CC BY-NC 4.0](LICENSE). O uso é livre, com citação do trabalho e
sem fins comerciais.

## Convenções

- **Ângulos** em graus. O zero de cada junta é a pose de referência "L" do
  braço. Juntas: q1 base, q2 ombro, q3 cotovelo, q4 flexão do punho, q5
  rotação do punho.
- **Posições** em mm, no referencial da base. Sufixos:
  - `_cmd` ou `_alvo`: valor comandado ou desejado;
  - `_ik`: ângulo dado pela cinemática inversa;
  - `_med`: ângulo medido pelo encoder;
  - `_enc`: ponta calculada pela cinemática direta a partir dos ângulos medidos;
  - `_regua`: medição externa da ponta. Essas colunas estão vazias (`nan`)
    porque essa medição fica para a próxima etapa do trabalho.

  A tabela de Denavit–Hartenberg e as equações da cinemática estão no
  Capítulo 3 do texto.
- **Encoder:** 4096 passos por volta, ou seja, 1 passo = 0,088°.
- **Esforço** (`u`, `pwm`) em % do PWM máximo do servo.
- **Tempo:** `t` em s e `dt` em ms. A origem de `t` varia de arquivo para
  arquivo (ver cada seção), e só as diferenças importam.
- **Formato:** CSV com vírgula entre colunas e ponto decimal, em UTF-8.
  `nan` indica valor ausente ou não definido.
- **Nomes de pasta:** na campanha de PID, guardam a data e a hora do ensaio
  (AAAAMMDD_HHMMSS).
- **Nomes de pose:** compacto/compacta e esticado/esticada são as mesmas duas
  poses. A grafia muda de um arquivo para outro.

## `cinematica/`: servos em modo posição, com o PID interno de cada servo

Ganhos internos dos servos, em unidades do servo:

| Juntas | P / I / D | Observação |
|---|---|---|
| q2 a q4 (ombro, cotovelo e flexão do punho) | 32 / 4 / 32 | ganhos adotados |
| q1 (base) | 32 / 0 / 32 | sem integral, porque a base não sustenta peso |
| q5 (rotação do punho) | 16 / 0 / 32 | ganhos originais do servo |

Os ganhos do arquivo `oito/ganhos_P*_I*_D*.csv` valem para as juntas q1 a q4, e
a base fica sempre sem integral. A rotação do punho mantém os ganhos
originais.

| Arquivo | Ensaio | Seção do texto (Cap. 4) |
|---|---|---|
| `direta/rodada_1.csv` a `rodada_5.csv` | 6 poses comandadas por ângulo. Cada linha é a média de 10 leituras dos encoders (resumo). | Cinemática Direta |
| `direta/ganhos_P16_I0_D32.csv`, `direta/ganhos_P16_I4_D32.csv` | As mesmas 6 poses com os ganhos originais (P = 16, I = 0) e com P = 16, I = 4, uma rodada cada. | idem (efeito da gravidade com os ganhos originais) |
| `cubo/rodada_1_vertices.csv` a `rodada_5_vertices.csv` | 8 vértices de um cubo de 100 mm: ângulos da cinemática inversa e ponta alcançada. Cada linha é a média de 10 leituras (resumo). | Cinemática Inversa: Vértices de um Cubo de 10 cm |
| `cubo/rodada_1_arestas.csv` a `rodada_5_arestas.csv` | Ponta ao longo de 7 das 12 arestas (o percurso que liga os 8 vértices), a 30 mm/s. `t` recomeça em cada aresta. | idem |
| `oito/periodos_12_8_5s.csv` | Trajetória em 8 no plano x = 200 mm, com duas voltas para cada período (12, 8 e 5 s). `t` recomeça em cada período. | Análise de Movimento: Trajetória em Forma de 8 |
| `oito/ganhos_P*_I*_D*.csv` | Mesma curva, com T = 8 s e uma volta por combinação de ganhos, todas na mesma sessão. Com P = 64 o braço tremeu visivelmente. | idem (tabela de ganhos) |

Os erros relatados no texto são a distância entre `_alvo`/`_cmd` e `_enc`. No 8
há dois erros. O erro de seguimento compara cada amostra com o ponto desejado
no mesmo instante. O erro de contorno usa a distância até o ponto mais próximo
da curva desejada, amostrada em 4000 pontos.

## `interacao/`: PID no computador, com o servo em modo PWM

| Arquivo | Ensaio | Seção do texto (Cap. 4) |
|---|---|---|
| `gravidade_ombro.csv` | Ombro em −30°, cotovelo em 8 ângulos. Em cada ângulo, o ombro segue uma onda triangular de ±4°. Uma linha por ângulo (resumo): PWM médio subindo e descendo, carga = (subindo + descendo)/2, atrito = (subindo − descendo)/2 e torque da gravidade previsto pelo modelo dinâmico (`g_modelo_Nm`). | Acoplamento Gravitacional: Ombro × Cotovelo |
| `gravidade_ombro_resumo.txt` | Saída do programa no ensaio acima, com a reta ajustada. | idem |
| `inercia_base_ensaio_1.csv`, `inercia_base_ensaio_2.csv` | Base nas poses compacta e esticada, controlador P com Kp = 7,87 %/°: degraus de 7° e varredura de ±5° de 0,5 a 4 Hz, em dois ensaios. `trecho` = `degrau` ou `varredura`. `t` vem do relógio do computador. | Acoplamento Inercial: Base × Pose do Braço |
| `inercia_base_ensaio_*_resumo.txt` | Saída do programa em cada ensaio: inércia do modelo (`J_modelo`, com a parcela do rotor refletido), sobressinal médio (desvio-padrão populacional; o texto usa o amostral), pico de ressonância, modelo ajustado à varredura e τ + L. | idem |
| `pulsos_base_ensaio_*.csv` | Base em malha aberta: pulsos de ±15 % de PWM por 0,3 s, nas duas poses. `posicao_passos` é a posição em passos do encoder. `trecho` = `pulso` (PWM aplicado) ou `solto` (PWM zerado); no trecho `solto`, a coluna `pwm` só repete a amplitude do pulso. | idem |
| `pulsos_base_ensaio_*.json` | Ajuste por pulso. `L` e `tau` em s, `v` = velocidade de regime em °/s, `rms` = resíduo do ajuste, `first_move` = instante do primeiro passo do encoder em s, `write_ms` e `read_dt` = tempos de escrita e de leitura no barramento. | idem |

Foram quatro ensaios de pulsos, com 8 pulsos por pose em cada um (campo
`mesmo_sentido` do `.json`):

- **ensaios 1 e 2, alternados:** sentido trocado a cada pulso;
- **ensaios 3 e 4, mesmo sentido:** 4 pulsos a +15 % seguidos de 4 a −15 %.

## `pid/`: campanha de PID (identificar, projetar e registrar, verificar)

Seções do texto (Cap. 4): Identificação das Plantas da Base e do Ombro; Controle
PID das Juntas: Projeto e Verificação.

| Pasta | Conteúdo |
|---|---|
| `*_id_base`, `*_id_ombro` (3 de cada) | Identificação. `amostras.csv`: amostras a 200 Hz, com `trecho` = `atrito` (PI seguindo rampas, para atrito e carga) ou `varredura` (P em senoides de ±5°). Nas verificações, `trecho` = `espera` (parado antes do degrau) ou `degrau`. `pulsos.csv` (só na base): pulsos em malha aberta, com o deslocamento em passos do encoder. `identificacao.json`: parâmetros ajustados (resumo). |
| `*_projeto_*` | Modelo médio das 3 sessões, ganhos projetados pela margem de fase e resposta prevista, registrados antes da verificação. |
| `*_verif_*` | Degraus de verificação em blocos, com a ordem dos controladores sorteada. `amostras.csv` traz as amostras a 200 Hz e `degraus.csv` as métricas de cada degrau (resumo). |
| `ciclo_barramento.json` | Tempo de um ciclo de leitura das seis juntas e escrita do PWM, em cinco rodadas de 1000 ciclos (média, mediana, p99, mínimo e máximo, em ms), com o braço parado. |

**Campanhas preliminares (`pid/preliminares/`).** Antes da campanha relatada no texto, o mesmo
procedimento foi executado em duas campanhas preliminares, durante o desenvolvimento do programa e da
bancada, com as mesmas pastas e colunas:

- `20261203_*`: identificação da base e do ombro, verificação da base e 1ª e 2ª iterações do ombro;
- `20261205_*`: nova verificação da base (projeto sobre as identificações de `20261203`) e 3ª iteração
  do ombro, com a compensação de atrito; `20261205_preliminar_atrito_ombro.txt` é o ensaio exploratório
  da compensação.

Os resultados do texto vêm só da campanha relatada (pastas `pid/base/` e `pid/ombro/`).

**Colunas de `amostras.csv`.**

- `controlador`, `bloco` e `degrau` identificam o trecho.
- `referencia` e `medido` estão em graus.
- `u` é o esforço total. `p`, `i`, `d` e `ff` são as parcelas proporcional,
  integral, derivativa e de pré-alimentação, todas em % do PWM. `ff` vazio
  indica controlador sem pré-alimentação.
- `saturado` vale 1 quando o esforço bateu no limite de PWM. `limitado` vale 1
  quando o esforço foi zerado pela proteção de fim de curso. A saturação ocorreu
  só em dois degraus de ida do PID com pré-alimentação na 2ª iteração do
  ombro, que o texto exclui das tabelas. A limitação não
  ocorreu nas verificações usadas no texto.
- `atrito_comp` (só na 3ª iteração do ombro) é o termo de compensação de
  atrito somado ao esforço, em % do PWM. Ele já está incluído em `u`.

**Colunas de `degraus.csv`.**

- `sentido`: ida ou volta. `de` e `para`: ângulos inicial e final, em graus.
- `sobressinal_pct`: sobressinal em %. `subida_s` e `acomodacao_s`: tempos em
  s. `acomodacao_s` = `nan` indica que o degrau não acomodou na faixa.
- `erro_graus`: erro final. `integral_final_pct`: parcela integral no fim do
  degrau.
- `saturado_frac`: fração do degrau em saturação.
- `periodo_max_ms` e `periodos_longos`: maior período de amostragem e número
  de períodos acima de 1,5 vez o nominal (5 ms).

**Compensação de atrito.** Na 3ª iteração do ombro, o termo vale
nível × tanh((P + D)/largura), com nível de 8 % e largura de 3 %. Os
parâmetros estão em `parametros.compensacao_atrito` (identificação) e em
`compensacao_atrito` (projeto). Na identificação com compensação, `friction`
é o atrito residual, já descontado o termo de compensação.

**Chaves de `identificacao.json`, em `resultado`.**

- `friction`: atrito, em % do PWM.
- `load`: carga, em % do PWM.
- `K`: ganho, em (°/s)/%.
- `tau` e `delay`: constante de tempo e atraso, em s.
- `pulsos`: ajuste por pulso, com as mesmas chaves dos `.json` de pulsos acima.
- `bode`: uma linha por frequência, com frequência (Hz), razão de amplitude,
  fase (°) e resíduo do ajuste.

**Pares projeto e verificação.**

- **Base:** `20261207_195745_projeto_base` e `20261207_195749_verif_base`, com
  as sessões de identificação `194836`, `195258` e `195546`.
- **Ombro:** as sessões `20261207_200049`, `200417` e `200622` identificam o
  ombro com a pré-alimentação da gravidade. `200803`/`200807` é a 1ª iteração,
  com PI sem e com pré-alimentação. `200927`/`200928` é a 2ª iteração: um PID
  com margem de fase de 70°, sem e com pré-alimentação, verificado junto com o
  PI com pré-alimentação da 1ª iteração, que serve de referência.
  A 3ª iteração tem compensação de atrito. As sessões `201116`, `201323` e
  `201543` identificam o ombro com a compensação ligada. `201724`/`201728` é o
  par de projeto e verificação: um PID com pré-alimentação e compensação,
  verificado junto com o PID com pré-alimentação da 2ª iteração, que serve de
  referência. `20261207_comparativo_atrito_ombro.txt` é o resumo do ensaio
  comparativo das variantes de compensação, feito depois da verificação, com
  o PID da 2ª iteração e 2 pares de degraus por variante. Esse ensaio só
  guardou o resumo, sem as amostras.

**Caminhos antigos dentro dos projetos.** Os campos `sessoes` e `referencia`
dos `projeto.json` apontam para as pastas pelo caminho que elas tinham no
computador do ensaio (`ensaios_pid/campanha/...`, às vezes com `\`). Aqui
essas pastas estão em `pid/<junta>/`, com os mesmos nomes. Esses campos não
foram corrigidos porque fazem parte do conteúdo assinado (ver abaixo).

**Versão do software.** `commit` (e `+modificado`, quando havia alterações
locais) identifica a versão do programa de ensaio.

## Como conferir que a verificação usou o projeto registrado

Cada `projeto.json` traz a data do registro (`congelado_em`) e uma assinatura
SHA-256 do próprio conteúdo (`sha256`). O `verificacao.json` correspondente
repete essa assinatura em `metadados.projeto_sha256` e traz a data do ensaio em
`metadados.data`.

**Conferência simples:** compare o campo `sha256` do projeto com o campo
`projeto_sha256` da verificação e veja se `congelado_em` é anterior a
`metadados.data`. As datas são as que o programa gravou.

**Conferência completa:** recalcule a assinatura.

1. Retire a chave `sha256` do objeto raiz.
2. Serialize o restante em JSON:
   - numa única linha, sem indentação;
   - com as chaves de todos os objetos em ordem alfabética;
   - com os separadores `, ` e `: ` (com espaço);
   - com os caracteres não ASCII escritos diretamente, sem escapes `\u`;
   - com cada número real na forma mais curta que preserva o valor, mantendo o
     `.0` dos inteiros guardados como reais (por exemplo, `80.0`);
   - com `NaN` escrito como `NaN`.
3. Calcule o SHA-256 dos bytes em UTF-8.

O resultado deve ser igual ao campo `sha256`.

O arquivo `SHA256SUMS` lista o hash de todos os arquivos do repositório,
exceto o próprio `SHA256SUMS`.

## `videos/`: vídeos ilustrativos

Vídeos curtos, sem áudio, gravados para ilustrar três ensaios. São
ilustrativos: não foram usados em nenhuma medição, e os números do texto
vêm dos encoders. Nas gravações, a base foi girada para um lado, para caber
no enquadramento; o movimento relativo é o mesmo dos ensaios.

| Arquivo | Conteúdo |
|---|---|
| `vertices_cubo.mp4` | A ponta percorre os vértices do cubo de 100 mm. |
| `trajetoria_oito.mp4` | A ponta percorre a trajetória em 8. |
| `degraus_base_compacto_esticado.mp4` | Degraus de 7° na base com o controlador P, com o braço compacto e depois esticado. |

## Programa (executável para Windows)

O programa usado nos ensaios, descrito no Capítulo 3 do texto, está
disponível como executável para Windows na página de
[versões publicadas](https://github.com/Guilherme227/so101-dados-ensaios/releases/latest)
deste repositório (arquivo `SO101-PID-windows-20261219.zip`, cerca de 67 MB).
Não é preciso ter Python instalado.

1. Descompacte o `.zip` numa pasta com permissão de escrita.
2. Abra `SO101-PID.exe`.
3. Em **Porta**, escolha a porta serial do braço e clique em **Conectar**.
   Na primeira vez, use **Calibrar juntas**. A calibração
   (`calibration.json`) fica gravada ao lado do executável, e cada
   computador guarda a do seu braço. Sem o braço, escolha **Simulador**.

Os ensaios feitos pelas abas gravam os dados e as figuras em pastas ao lado
do executável. Para conferir a instalação sem o braço, rode
`SO101-PID.exe --selftest relatorio.json`. O relatório deve indicar
`"ok": true`. O gêmeo digital usa OpenGL. Em computadores sem aceleração
gráfica, o programa funciona normalmente, só sem o 3D.

SHA-256 do `.zip`:
`267f1bc8df4562029a32879a0629a328e0720087c12df92b03890f56dbf9cbf1`

O executável é distribuído nas mesmas condições da licença deste
repositório: uso livre, com citação do trabalho e sem fins comerciais.

## Como citar

OLIVEIRA, Guilherme Lopes de. **Braço robótico SO-101 de baixo custo:
identificação e controle PID das juntas e modelagem cinemática**. 2026.
Trabalho de Conclusão de Curso (Engenharia de Controle e Automação) – Instituto
Federal do Espírito Santo, Serra, 2026.
