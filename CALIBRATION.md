<div align="center">

#### Procedimento de calibração da mão robótica

<a href="#visão-geral">Visão geral</a> •
<a href="#codificação-das-poses">Codificação das poses</a> •
<a href="#procedimento">Procedimento</a> •
<a href="#validação">Validação</a> •
<a href="#solução-de-problemas">Solução de problemas</a>

</div>

---

## Visão geral

Cada servo SG90 move um dedo da mão robótica por meio de tendões. Folgas de montagem, tensão dos fios e tolerâncias da impressão 3D variam entre exemplares, de modo que os mesmos ângulos nominais produzem poses diferentes em montagens diferentes. A calibração ajusta, para cada dedo, os ângulos das posições aberta e fechada usados pelo sistema.

> ⚠️ **Atenção:** os ângulos padrão em `src/config.py` foram ajustados para o modelo físico do projeto. Ao replicar o hardware, execute a calibração antes de usar os modos com mão robótica (Soletração Livre e Espelhamento).

**Pré-requisitos:**

- Arduino com o StandardFirmata carregado (ver [README](README.md#instalação));
- Servos conectados aos pinos definidos em `FINGER_PINS` e alimentados por fonte externa de 5 V;
- Ambiente Python 3.10 com as dependências instaladas.

---

## Codificação das poses

Cada caractere é representado por um vetor de cinco valores discretos, um por dedo, mapeados a ângulos de servo na tabela `SERVO_ANGLES` de `src/config.py`.

| Valor | Estado | Descrição |
|---|---|---|
| `0` | Aberto | Dedo totalmente estendido |
| `0.33` | Pouco | Leve curvatura (~33% do curso) |
| `0.66` | Meio | Semiflexão (~66% do curso) |
| `1` | Fechado | Flexão máxima |

**Exemplo:** letra L.

```python
{"polegar": 0, "indicador": 0, "medio": 1, "anelar": 1, "minimo": 1}
#  aberto       aberto         fechado     fechado     fechado
```

O dicionário completo (`src/poses.py`) cobre as 26 letras do alfabeto manual da LIBRAS (A-Z), além dos dígitos 0-5 como suporte extra. Como as poses são definidas pelos valores acima, calibrar apenas os extremos de cada dedo (aberto e fechado) ajusta todas as letras de uma só vez.

---

## Procedimento

O calibrador exibe o ângulo atual de cada servo e aguarda comandos do teclado, permitindo mover um dedo por vez até a posição desejada.

**1 - Prepare o hardware:**

Conecte o Arduino ao computador e ligue a fonte externa dos servos.

**2 - Execute o calibrador:**

```bash
$ python -m tools.calibrate
```

Para informar a porta serial manualmente:

```bash
$ python -m tools.calibrate --port COM3
```

**3 - Ajuste cada dedo:**

Siga a ordem polegar > indicador > médio > anelar > mínimo. As teclas disponíveis são exibidas na própria interface do calibrador. Para cada dedo, registre o ângulo da posição aberta (dedo estendido) e da posição fechada (flexão máxima, sem forçar o limite mecânico).

**4 - Registre os valores:**

Atualize a tabela `SERVO_ANGLES` em `src/config.py` com os ângulos obtidos. Se a pinagem for diferente da padrão, ajuste também `FINGER_PINS`.

| Parâmetro | Descrição |
|---|---|
| `SERVO_ANGLES` | Ângulos de cada dedo para cada valor de flexão |
| `FINGER_PINS` | Pino digital do Arduino de cada dedo |
| `SERIAL_PORT` | Porta serial padrão do Arduino |

---

## Validação

Após registrar os valores, valide a calibração:

1. Inicie a aplicação (`streamlit run app.py`) e abra o **Modo Aula**.
2. Teste letras que exigem combinações diferentes de dedos, como A, L e Y.
3. Compare a pose da mão robótica com a imagem de referência exibida na interface.
4. Se algum dedo não atingir a posição esperada, repita o procedimento apenas para ele.

---

## Solução de problemas

| Sintoma | Causa provável | Ação |
|---|---|---|
| Servo vibra levemente na posição extrema | Curso no limite mecânico do SG90 | Reduza o ângulo extremo em alguns graus |
| Servos instáveis ou Arduino reinicia | Corrente insuficiente | Use fonte externa de 5 V para os servos |
| Calibrador não encontra o Arduino | Porta serial incorreta ou StandardFirmata ausente | Informe a porta com `--port` e confirme o firmware |
| Pose correta em algumas letras e errada em outras | Extremos de um dedo mal calibrados | Recalibre as posições aberta e fechada desse dedo |

---