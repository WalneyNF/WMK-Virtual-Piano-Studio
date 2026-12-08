# WMK Virtual Piano Studio

**Estúdio virtual de piano e composição musical para a web.**

O **WMK Virtual Piano Studio** é um projeto de código aberto desenvolvido por Walney Moreira Klein. A proposta é oferecer um ambiente musical que funcione diretamente no navegador, permitindo tocar piano, criar composições, editar sequências, trabalhar com acordes e salvar músicas em arquivos JSON.

> **Estado do projeto:** estrutura inicial. Este repositório está começando e os recursos descritos no roteiro representam objetivos de desenvolvimento, não funcionalidades já concluídas.

## Objetivos

- Disponibilizar um piano virtual interativo.
- Criar e editar melodias, acordes e sequências musicais.
- Reproduzir composições com controle de andamento (BPM), pausa, retomada e parada.
- Importar e exportar composições em JSON.
- Construir uma biblioteca de músicas e exemplos.
- Evoluir para um estúdio com múltiplas pistas e instrumentos.
- Manter uma aplicação leve, que possa ser executada localmente ou hospedada como site estático.

## Tecnologias

A implementação prioriza tecnologias nativas da plataforma web:

- **HTML5** — estrutura da aplicação.
- **CSS3** — interface responsiva e tema visual.
- **JavaScript** — lógica do piano, editor e sequenciador.
- **Web Audio API** — geração e processamento de áudio no navegador.

A arquitetura poderá combinar síntese de áudio própria com instrumentos baseados em SoundFont, conforme a evolução do projeto.

## Visão do produto

A direção visual planejada utiliza tema escuro, grafite, roxo e prata, com uma interface organizada em painéis.

### Módulos planejados

| Módulo | Objetivo |
| --- | --- |
| Piano virtual | Teclado interativo com várias oitavas |
| Motor de áudio | Síntese, envelopes, volume e instrumentos |
| Sequenciador | BPM, metrônomo, compassos, loop e transporte |
| Piano Roll | Edição visual de notas e durações |
| Editor de acordes | Criação e identificação de acordes |
| Biblioteca | Organização e carregamento de composições |
| JSON | Importação, validação e exportação de músicas |
| MIDI | Integração e exportação MIDI em etapa futura |

Consulte o histórico do projeto e as próximas versões para acompanhar o que já foi implementado.

## Formato de música JSON

O formato JSON será utilizado para armazenar composições. A estrutura inicial pode representar uma sequência de notas ou acordes:

```json
{
  "title": "Minha composição",
  "bpm": 120,
  "notes": [
    { "note": "C4", "duration": 0.5 },
    { "note": "E4", "duration": 0.5 },
    { "note": ["C4", "E4", "G4"], "duration": 1.0 }
  ]
}
```

A estrutura atual é uma referência inicial. A evolução do formato deverá preservar, sempre que possível, a compatibilidade com arquivos anteriores.

### Formato futuro com múltiplas pistas

A arquitetura planejada prevê uma versão de formato capaz de organizar faixas independentes, instrumentos, posição temporal e intensidade:

```json
{
  "version": 2,
  "title": "Minha composição",
  "bpm": 120,
  "timeSignature": "4/4",
  "tracks": [
    {
      "name": "Melodia",
      "instrument": "piano",
      "notes": [
        {
          "note": "C4",
          "start": 0,
          "duration": 1,
          "velocity": 100
        }
      ]
    }
  ]
}
```

Esse exemplo documenta uma proposta de formato e não implica que a reprodução multipista já esteja implementada.

## Como executar

Quando os arquivos da aplicação estiverem disponíveis:

1. Faça o download ou clone este repositório.
2. Abra a pasta do projeto.
3. Execute `index.html` em um navegador moderno.

Para desenvolvimento, recomenda-se utilizar um servidor HTTP local. Não é necessário instalar frameworks para a arquitetura básica.

## Compatibilidade

O projeto é direcionado a navegadores modernos com suporte à Web Audio API. O navegador pode exigir uma interação do usuário antes de liberar a reprodução de áudio.

## Roteiro de desenvolvimento

- [ ] Estrutura inicial da aplicação e identidade visual WMK.
- [ ] Piano virtual responsivo e teclado do computador.
- [ ] Motor de áudio com controle dos osciladores.
- [ ] Reprodução com BPM, pausa, retomada e parada precisos.
- [ ] Importação, validação e exportação de JSON.
- [ ] Biblioteca de músicas.
- [ ] Editor Piano Roll.
- [ ] Acordes, escalas e ferramentas de composição.
- [ ] Múltiplas pistas e instrumentos.
- [ ] Suporte a SoundFont.
- [ ] Exportação MIDI e gravação de áudio.

Os itens serão marcados conforme forem implementados e testados.

## Licença

Este projeto é distribuído sob a licença **MIT**. Consulte o arquivo [LICENSE](LICENSE) para conhecer os termos de uso, cópia, modificação e distribuição.

## Autor

**Walney Moreira Klein**

- GitHub: [@WalneyNF](https://github.com/WalneyNF)
- E-mail: walneyk@hotmail.com

---

Desenvolvido por **WMK — Walney Moreira Klein**.
