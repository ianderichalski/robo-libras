<div align="center">

[![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Arduino](https://img.shields.io/badge/Arduino-Firmata-00979D?style=flat-square&logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-0.10%2B-FF6F00?style=flat-square)](https://mediapipe.dev/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.30%2B-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=flat-square)](https://www.gnu.org/licenses/gpl-3.0)

<img src="docs/demo.gif" alt="Demonstração do RoboLibras" width="600">

---

#### RoboLibras: Objeto de Aprendizagem Multimodal para o Ensino do Alfabeto Manual da LIBRAS

<a href="#resumo">Resumo</a> •
<a href="#arquitetura">Arquitetura</a> •
<a href="#hardware">Hardware</a> •
<a href="#instalação">Instalação</a> •
<a href="#como-usar">Como usar</a> •
<a href="#calibração">Calibração</a> •
<a href="#publicação">Publicação</a> •
<a href="#citação">Citação</a>

</div>

---

## Resumo

O RoboLibras é uma ferramenta educacional para o ensino do alfabeto manual da LIBRAS que combina visão computacional, aprendizado de máquina e uma mão robótica de baixo custo. O sistema oferece cinco modos de aprendizagem: Modo Aula, Quiz, Soletração Livre, Espelhamento e Siga o Sinal, acessíveis via interface web, com ou sem Arduino conectado. Desenvolvido para uso em contextos escolares inclusivos, pode ser utilizado por professores e estudantes ouvintes e não ouvintes sem conhecimento prévio de LIBRAS.

---

## Arquitetura

<img src="docs/arquitetura.svg" alt="Arquitetura do sistema RoboLibras" width="900">

| Modalidade | Descrição | Implementação |
|---|---|---|
| **Texto** | Soletração sequencial a partir de texto digitado | `src/speller.py` |
| **Voz** | Reconhecimento de fala contínuo em pt-BR, em thread assíncrona | `src/voice.py` + Google Speech API |
| **Câmera** | Reconhecimento e espelhamento em tempo real via estimativa de pose da mão [1] | `src/camera.py` + MediaPipe |

---

## Hardware

| Componente | Qtd | Especificação |
|---|---|---|
| Arduino Uno / Nano | 1 | Qualquer placa compatível com StandardFirmata |
| Micro servo SG90 | 5 | Torque de 1,8 kgf·cm, rotação de 0 a 180°, alimentação de 4,8 a 6 V |
| Mão robótica | 1 | Impressão 3D com acionamento por tendões |
| Fios jumper M-M | ~16 | Conexão dos servos aos pinos digitais do Arduino |

> ⚠️ **Atenção:** recomenda-se fonte externa regulada de 5 V para os servos. Alimentar 5 servos SG90 simultaneamente pelo pino 5 V do Arduino pode exceder a corrente máxima suportada (~500 mA via USB), causando instabilidade ou danos à placa.

Pinagem padrão, configurável em `src/config.py` (`FINGER_PINS`):

| Dedo | Pino digital |
|---|---|
| Polegar | 10 |
| Indicador | 9 |
| Médio | 8 |
| Anelar | 7 |
| Mínimo | 6 |

---

## Instalação

**1 - Firmware do Arduino (apenas para os modos com mão robótica):**

Na Arduino IDE, carregue o StandardFirmata em: `Arquivo > Exemplos > Firmata > StandardFirmata > Upload`

**2 - Clone o repositório:**

```bash
$ git clone https://github.com/ianderichalski/robo-libras.git
$ cd robo-libras
```

**3 - Crie o ambiente e instale as dependências:**

> 💡 Use **Python 3.10**. A biblioteca `pyFirmata 1.1.0` utiliza `inspect.getargspec`, removido no Python 3.11+.

Com Conda:

```bash
$ conda create -n robolibras python=3.10 -y
$ conda activate robolibras
$ pip install -r requirements.txt
```

Com venv:

```bash
$ python --version   # confirme que é 3.10.x
$ python -m venv venv
$ source venv/bin/activate    # Linux/macOS
$ venv\Scripts\activate       # Windows
$ pip install -r requirements.txt
```

**4 - PyAudio (modo voz):**

| Sistema | Comando |
|---|---|
| **Windows** | `pip install pipwin && pipwin install pyaudio` |
| **Linux** | `sudo apt install portaudio19-dev python3-dev && pip install pyaudio` |
| **macOS** | `brew install portaudio && pip install pyaudio` |

O modo de voz requer conexão com a internet (Google Speech API).

**5 - Execute a aplicação:**

```bash
$ streamlit run app.py
```

A porta serial do Arduino é detectada automaticamente pela interface. O valor padrão pode ser ajustado em `src/config.py` (`SERIAL_PORT`).

---

## Como usar

Após iniciar a aplicação, a interface abre no navegador com os cinco modos de aprendizagem.

| Modo | Aba | Descrição | Requer Arduino |
|---|---|---|---|
| **Modo Aula** | Aprender | Explore o alfabeto A-Z com imagem e painel de dedos | Não |
| **Quiz** | Aprender | Identifique a letra correspondente ao sinal exibido | Não |
| **Soletração Livre** | Aprender | Digite ou fale uma palavra e a mão robótica soletra letra por letra | Sim |
| **Siga o Sinal** | Praticar | Pratique os sinais A-Z ou em modo aleatório, com reconhecimento via câmera | Não |
| **Espelhamento** | Praticar | Espelhe seus gestos na mão robótica em tempo real via câmera | Sim |

### Interface

<img src="docs/screenshots/inicio.png" width="80%">
<br>
<img src="docs/screenshots/modo_aula.png" width="80%">
<br>
<img src="docs/screenshots/quiz.png" width="80%">
<br>
<img src="docs/screenshots/siga_sinal.png" width="80%">

---

## Calibração

Os ângulos dos servos são específicos de cada montagem física. O procedimento de calibração, a codificação das poses e as boas práticas estão descritos em [CALIBRATION.md](CALIBRATION.md).

---

## Limitações e trabalhos futuros

| Limitação | Descrição |
|---|---|
| **Letras H, J, K, X, Z** | Envolvem movimento e não são detectáveis por classificação de pose estática |
| **Modo câmera** | Requer iluminação adequada e contraste com o fundo |
| **Modo voz** | Depende de internet e da Google Speech API, e é sensível a ruído ambiente |
| **Calibração** | Os ângulos de servo são específicos ao modelo físico utilizado |

Trabalhos futuros:

- Suporte a palavras e frases completas em LIBRAS;
- Suporte a gestos dinâmicos (letras H, J, K, X, Z) por meio de modelos de sequência temporal;
- Segunda mão robótica para sinais compostos;
- Testes formais de usabilidade em sala de aula.

---

## Publicação

RICHALSKI, Iandê de Freitas; PINTO, Letícia Bento; BONIDIA, Robson Parmezan. RoboLibras: objeto de aprendizagem multimodal para o ensino do alfabeto manual da LIBRAS. In: Anais Estendidos do XV Congresso Brasileiro de Informática na Educação (CBIE 2026). Porto Alegre: Sociedade Brasileira de Computação, 2026. DOI: [10.5753/cbie_estendido.2026.29763](https://doi.org/10.5753/cbie_estendido.2026.29763).

O trabalho foi aceito no concurso Apps.Edu 2026 e apresentado no CBIE 2026, em Goiânia.

---

## Citação

Se você utilizar este software em uma publicação científica, agradecemos a citação do artigo:

```bibtex
@inproceedings{richalski2026robolibras,
  author    = {Richalski, Iandê de Freitas and Pinto, Letícia Bento and Bonidia, Robson Parmezan},
  title     = {{RoboLibras}: objeto de aprendizagem multimodal para o ensino do alfabeto manual da {LIBRAS}},
  booktitle = {Anais Estendidos do XV Congresso Brasileiro de Informática na Educação (CBIE 2026)},
  year      = {2026},
  publisher = {Sociedade Brasileira de Computação},
  address   = {Porto Alegre, RS, Brasil},
  doi       = {10.5753/cbie_estendido.2026.29763}
}
```

---

## Referências

[1] Zhang, F., Bazarevsky, V., Vakunov, A., Tkachenka, A., Sung, G., Chang, C., and Grundmann, M. (2020). MediaPipe Hands: On-device Real-time Hand Tracking. *arXiv:2006.10214*. https://arxiv.org/abs/2006.10214

[2] Oliveira, W. (2024). *LIBRAS: Hand Landmarks Dataset*. Kaggle. https://www.kaggle.com/datasets/williansoliveira/libras

[3] Gonzalez Amador, K. D. (2025). *Low-Cost Open-Source Ambidextrous Robotic Hand with 23 Direct-Drive Servos for American Sign Language Alphabet.* arXiv:2509.03690. https://arxiv.org/abs/2509.03690

[4] Adeyanju, I. A. et al. (2023). Design and prototyping of a robotic hand for sign language using locally-sourced materials. *Scientific African*, 19, e01533. https://doi.org/10.1016/j.sciaf.2022.e01533

[5] INES, Instituto Nacional de Educação de Surdos. (2024). *Dicionário da Língua Brasileira de Sinais V3.* https://dicionario.ines.gov.br

---

## Licença

Este projeto é distribuído sob a licença GNU GPL v3. Consulte o arquivo [LICENSE](LICENSE) para mais informações.