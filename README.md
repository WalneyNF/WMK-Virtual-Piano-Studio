# WMK Virtual Piano Studio

<p align="center">
  <img src="wmk_logo.png" alt="Logotipo do WMK Virtual Piano Studio" width="520">
</p>

<p align="center"><strong>Crie • Toque • Aprenda</strong></p>

**Piano virtual, reprodutor de músicas JSON e gerador de sequências musicais.**

O **WMK Virtual Piano Studio** é um projeto de Walney Moreira Klein que permite tocar notas no navegador, carregar composições em JSON, reproduzir sequências musicais, montar acordes e gerar arquivos JSON a partir de uma notação simples ou avançada.

O projeto utiliza tecnologias nativas da web e pode ser executado localmente, sem instalação de frameworks ou dependências externas.

## Funcionalidades disponíveis

### Piano virtual

- Teclado visual com uma oitava exibida, de C4 a C5.
- Reprodução de notas por clique.
- Destaque visual da tecla durante a execução.
- Síntese sonora no navegador por meio da Web Audio API.
- Frequências cadastradas de C3 até G5, incluindo sustenidos.

### Reprodutor de músicas JSON

- Carregamento de arquivos `.json`.
- Reprodução de sequências de notas.
- Reprodução de acordes, representados por arrays de notas.
- Controles para tocar, pausar e parar.
- Biblioteca com músicas de exemplo.

### Gerador de músicas

O gerador possui dois modos:

**Modo simples**

Informe as notas separadas por espaços:

```text
C4 C4 D4 C4 F4 E4
```

Defina um título e uma duração padrão para gerar o JSON.

**Modo avançado**

Informe cada nota seguida de sua duração:

```text
C4:0.5 D4:0.5 E4:1.0
```

Para criar acordes, utilize colchetes:

```text
[C4,E4,G4]:1.0 [F4,A4,C5]:1.0
```

Depois de gerar a composição, é possível visualizar o JSON, copiá-lo, baixá-lo ou carregá-lo no reprodutor.

### Biblioteca de músicas

O projeto inclui exemplos incorporados ao código:

- Parabéns pra Você
- Brilha Brilha Estrelinha
- Jingle Bells
- Asa Branca
- Super Mario Bros

## Tecnologias utilizadas

| Tecnologia | Aplicação |
| --- | --- |
| HTML5 | Estrutura da interface |
| CSS3 | Estilização do piano e dos controles |
| JavaScript | Gerador, biblioteca e reprodução musical |
| Web Audio API | Geração de áudio por osciladores |
| JSON | Armazenamento e intercâmbio das composições |

Não são necessários frameworks ou bibliotecas externas para executar a versão atual.

## Estrutura do projeto

```text
WMK-Virtual-Piano-Studio/
│
├── index.html       # Interface principal
├── style.css        # Estilos da aplicação e do teclado
├── script.js        # Motor de áudio, gerador e biblioteca
├── musica.json      # Exemplo de sequência de notas
├── acordes.json     # Exemplo de composição com acordes
├── README.md        # Documentação do projeto
└── LICENSE          # Licença MIT
```

## Como executar

### Execução local

1. Baixe o repositório ou clone o projeto.
2. Extraia os arquivos, caso tenha baixado um ZIP.
3. Abra o arquivo `index.html` em um navegador moderno.
4. Clique em uma tecla do piano ou carregue um arquivo JSON para começar.

Também é possível utilizar um servidor HTTP local, como a extensão Live Server do Visual Studio Code.

### Clonar com Git

```bash
git clone https://github.com/WalneyNF/WMK-Virtual-Piano-Studio.git
cd WMK-Virtual-Piano-Studio
```

Em seguida, abra `index.html` no navegador.

## Formato dos arquivos JSON

A versão atual utiliza um formato simples, com título, BPM e uma lista sequencial de notas.

### Música com notas individuais

```json
{
  "title": "Exemplo de Música",
  "bpm": 120,
  "notes": [
    { "note": "C4", "duration": 0.5 },
    { "note": "D4", "duration": 0.5 },
    { "note": "E4", "duration": 0.5 },
    { "note": "C5", "duration": 1.0 }
  ]
}
```

### Música com acordes

```json
{
  "title": "Teste de Acordes",
  "bpm": 120,
  "notes": [
    { "note": ["C4", "E4", "G4"], "duration": 1.0 },
    { "note": ["F4", "A4", "C5"], "duration": 1.0 },
    { "note": ["G4", "B4", "D4"], "duration": 1.0 },
    { "note": ["C4", "E4", "G4"], "duration": 2.0 }
  ]
}
```

### Campos

| Campo | Descrição |
| --- | --- |
| `title` | Nome da composição |
| `bpm` | Andamento informado no arquivo |
| `notes` | Lista de notas ou acordes |
| `note` | Nome da nota, como `C4`, ou array de notas para um acorde |
| `duration` | Duração numérica utilizada pelo reprodutor |

**Observação sobre o BPM:** na implementação atual, a duração de cada evento é utilizada diretamente em segundos. O campo `bpm` é armazenado no JSON, mas ainda não altera o tempo de reprodução. A integração correta entre BPM e duração musical está prevista para uma evolução futura.

## Limitações conhecidas da versão atual

Esta versão é uma implementação inicial. Os pontos abaixo ainda precisam de evolução:

- A pausa interrompe o agendamento da sequência, mas a retomada ainda não preserva corretamente a posição: o comando Tocar reinicia a música.
- O comando Parar reinicia o índice da sequência; o encerramento imediato de sons já iniciados precisa ser aprimorado.
- O BPM ainda não controla o andamento real da reprodução.
- O teclado visual apresenta apenas uma oitava, embora o mecanismo tenha frequências cadastradas em uma faixa maior.
- O áudio utiliza osciladores com onda senoidal; ainda não há instrumentos acústicos baseados em amostras ou SoundFonts.
- A validação de arquivos JSON e das notas informadas no gerador pode ser aprimorada.
- Ainda não há editor Piano Roll, gravação de áudio, exportação MIDI ou reprodução multipista.

Esses itens são pontos de evolução, não recursos disponíveis na versão atual.

## Roteiro de evolução

- [ ] Corrigir o controle de reprodução, pausa, retomada e parada.
- [ ] Aplicar o BPM corretamente às durações musicais.
- [ ] Melhorar a validação e o tratamento de erros dos arquivos JSON.
- [ ] Expandir o teclado visual para várias oitavas.
- [ ] Adicionar controle de volume e formas de onda.
- [ ] Implementar envelopes ADSR mais completos.
- [ ] Criar editor visual de notas (Piano Roll).
- [ ] Adicionar pistas e reprodução simultânea.
- [ ] Integrar instrumentos SoundFont.
- [ ] Implementar importação e exportação MIDI.
- [ ] Adicionar gravação e exportação de áudio.

O roteiro será atualizado conforme os recursos forem implementados e testados.

## Licença

Este projeto está disponível sob a licença **MIT**. Consulte o arquivo [LICENSE](LICENSE) para obter o texto completo da licença e as condições de utilização, modificação e distribuição.

## Autor

**Walney Moreira Klein**

- GitHub: [@WalneyNF](https://github.com/WalneyNF)
- E-mail: walneyk@hotmail.com

---

Desenvolvido por **WMK — Walney Moreira Klein**.
