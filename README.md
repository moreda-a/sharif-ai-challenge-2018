# Sharif AI Challenge 2018 · Team DOS

**First place in the minor challenge**

The Java bot tracks the towers along each path and updates its plans when the map changes. Most of the decision logic is in [`AI.java`](AIC_2018/src/client/AI.java).

- `doFirst` initializes the map and path data.
- `update` refreshes the state of the game. `removeDestroyedTowers` removes lost towers from the path records.
- `attack` and `defence` implement the two sides of the strategy.

The [client](AIC_2018/src/client/) uses the 2018 competition protocol. A live match requires a compatible game server.

Other seasons · [2016](https://github.com/moreda-a/sharif-ai-challenge-2016) · [2017](https://github.com/moreda-a/sharif-ai-challenge-2017) · [2019](https://github.com/moreda-a/sharif-ai-challenge-2019)
