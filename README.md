# Next Delivery!

![Unity](https://img.shields.io/badge/Unity-222c37?logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![Status](https://img.shields.io/badge/status-em_desenvolvimento-f9a825)

> Você é um entregador de pizza roqueiro. Seu chefe te odeia, mas você o vê como um ídolo. A última entrega do dia é numa casa estranha, e lá dentro há um culto tentando invocar Cthulhu.

**▶ Jogar:** em breve

![Fachada da pizzaria em estilo low poly, com o chefe acenando na porta](docs/images/pizzaria.png)

## Sumário

- [Sobre o jogo](#sobre-o-jogo)
- [Como jogar](#como-jogar)
- [Capturas de tela](#capturas-de-tela)
- [Como foi o projeto](#como-foi-o-projeto)
- [Tecnologias](#tecnologias)
- [Estrutura do código](#estrutura-do-código)
- [Sobre este repositório](#sobre-este-repositório)
- [Créditos](#créditos)
- [Autor](#autor)

## Sobre o jogo

Next Delivery! é um jogo em primeira pessoa que começa como um simulador de entregas e termina como um tiroteio numa masmorra. O protagonista é um entregador de pizza roqueiro, com um quê de Duke Nukem.

- Entregas de pizza de moto pela cidade
- Clientes e personagens em 2D feitos a partir de modelos 3D
- Diálogos dublados
- Uma escopeta para enfrentar os cultistas
- Inimigos que perseguem o jogador pela masmorra
- Armadilhas, como bolas de ferro em pêndulo

## Como jogar

<!-- CONFIRMAR: os controles não estão no repositório; ajuste se algum estiver diferente. -->

| Ação | Controle |
| --- | --- |
| Andar / pilotar | `W` `A` `S` `D` |
| Olhar | Mouse |
| Interagir | `E` |
| Atirar | Clique esquerdo |

## Capturas de tela

| Entrega | Culto |
| --- | --- |
| ![Cliente acenando na calçada, vista de cima da moto](docs/images/entrega.png) | ![Cultistas em frente a uma estátua de Cthulhu com olhos vermelhos](docs/images/culto.png) |

![Masmorra com bolas de ferro penduradas em correntes e velas no chão](docs/images/masmorra.png)

## Como foi o projeto

O jogo começou numa **game jam**. Mas os organizadores eram meio desorganizados e acabei saindo, mas gostei tanto da ideia que continuei o projeto mesmo assim.

**O que eu mais gostei de fazer**

- **Personagens 3D em 2D:** tirei prints de modelos 3D e animei esses quadros com o Animation da Unity. Adorei trabalhar nesse estilo.
- **Dublagem:** fiz todas as vozes, cada fala em um único take, para ficar tosco e engraçado. Quem jogou nem percebeu que era eu.

**Aprendizados**

- Foi a primeira vez que usei uma arquitetura baseada em componentes da forma certa.
- Aprendi a organizar a hierarquia de objetos e a criar efeitos visuais.
- Controlar as cenas continua sendo o maior desafio. Evoluí bastante nisso e quero ir além no próximo jogo.

**Status:** o jogo ainda está em desenvolvimento, mas falta pouco para terminar.

## Tecnologias

- **Unity**
- **C#**
- **Unity Input System**
- **NavMesh**, para a perseguição dos inimigos
- **Animation** da Unity, para animar os personagens 2D

## Estrutura do código

O projeto é organizado por funcionalidade em `Assets/Project`:

```text
Assets/Project
├── City         # Cenário da cidade
├── Core         # Áudio, troca e estado de cena, interfaces
├── Delivery     # Chefe, checagem de entrega, seta de destino, NPCs
├── Dungeon      # Armadilhas de pêndulo
├── Enemy        # Perseguição e vida dos inimigos
├── Guns         # Arma, tiro e projéteis
├── Interactable # Objetos que podem ser pegos
├── Moto         # Subir, descer e pilotar a moto
├── PizzaBox     # Caixas de pizza e controle das entregas
├── Player       # Movimento, câmera, mão, arma e interação
└── UI           # Menu, ícone central, interação e créditos
```

Alguns pontos do código:

- **`IInteractable`:** o jogador interage do mesmo jeito com o chefe, a moto, as caixas e os pontos de entrega.
- **`BossMB`:** o chefe é uma máquina de estados (`BossStateEnum`) que muda as falas e libera o caminho conforme as entregas avançam.
- **`MotoRideMB` e `MotoSO`:** a moto usa `CharacterController`, e velocidade, curva e gravidade ficam em um `ScriptableObject`.
- **`ShootMB` e `GunInfoSO`:** tiro com munição e tempo de recarga, com fumaça em partículas.
- **`EnemyChaseMB`:** os cultistas perseguem o jogador com `NavMeshAgent`.
- **`NPCRotationMB`:** os personagens 2D sempre ficam virados para a câmera (*billboard*).
- **`SceneStateControllerMB`:** guarda entre cenas se o jogador está na cidade, na masmorra ou saindo dela.

Convenção de nomes: `MB` indica `MonoBehaviour` e `SO` indica `ScriptableObject`.

## Sobre este repositório

Este repositório serve **apenas para consultar o código-fonte**. Ele contém só a pasta `Assets`, então **não abre diretamente na Unity**.

## Créditos

- **Vozes:** Carlos Eduardo Menegassi
- **Modelos, texturas, sons e músicas:** parte de pacotes de terceiros

> Vou procurar os assets que usei.

## Autor

**Carlos Eduardo Menegassi**

[GitHub](https://github.com/CarlosEM007) · [LinkedIn](https://www.linkedin.com/in/carlosemenegassi/)
