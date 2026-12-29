# Connect Four

A desktop Connect Four game built in Java Swing, featuring an AI opponent powered by the **[MiniMax](https://en.wikipedia.org/wiki/Minimax)** algorithm with **[Alpha-Beta pruning](https://en.wikipedia.org/wiki/Alpha–beta_pruning)**.
Can also be used as a move-suggester during external matches.

<p align="center">
  <img src="assets/preview.gif" alt="Connect Four Preview" width="35%">
</p>

---

## Features

- **AI Engine:** Minimax search (depth 9) optimized with Alpha-Beta pruning.
- **Turn Order:** Configurable first move for either the player or the AI.

---

## Build & Run

```bash
git clone https://github.com/sma1lo/ConnectFour && cd ConnectFour
./gradlew build
java -jar build/libs/ConnectFour-1.0-SNAPSHOT.jar
```
