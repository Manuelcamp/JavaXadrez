# Chess System

Jogo de xadrez completo para dois jogadores, no terminal, em **Java puro**. Projeto de estudo de Programação Orientada a Objetos.

![Tabuleiro no terminal, com os movimentos possíveis do bispo em azul](docs/tabuleiro.png)

*Em azul, as casas para onde o bispo de f1 pode ir.*

## O problema

No xadrez, cada peça se move de um jeito, e uma jogada só vale se não deixar o próprio rei em xeque. O desafio foi escrever essas regras sem virar um monte de `if` espalhado.

## O que o jogo faz

- Valida os movimentos de todas as peças e mostra as casas possíveis
- Controla turnos e peças capturadas
- Detecta xeque e xeque-mate
- Faz as jogadas especiais: roque, en passant e promoção

## Como rodar

Você só precisa do **JDK** e de um terminal com cores, como o Git Bash ou o Windows Terminal.

```bash
git clone https://github.com/Manuelcamp/JavaXadrez.git
cd JavaXadrez/chessSystem/src
javac -encoding UTF-8 -d ../bin application/*.java boardgame/*.java chess/*.java chess/pieces/*.java
java -cp ../bin application.Program
```

Digite a casa de origem e depois a de destino, por exemplo `e2` e `e4`.

## Organização

| Pacote | Responsabilidade |
|---|---|
| `boardgame` | Tabuleiro e peça genéricos |
| `chess` | Regras da partida: turno, xeque, xeque-mate e jogadas especiais |
| `chess.pieces` | O movimento de cada peça |
| `application` | Desenho do tabuleiro e leitura das jogadas |

## O que aprendi

- Usar herança e polimorfismo de verdade: cada peça responde por seus próprios movimentos.
- Separar o tabuleiro genérico das regras do xadrez.
- Criar exceções próprias (`BoardException` e `ChessException`) para recusar jogada inválida sem derrubar o jogo.

## Próximos passos

- [ ] Testes automatizados das regras com JUnit
