# mTSP Heuristic Optimizer

A solver for the Multiple Traveling Salesman Problem on Turkey's 81 provinces, written in Java for the Object-Oriented Programming course (BIL553) in my MSc.

The problem: given `d` depots and `s` salesmen per depot, pick the depot cities and split all 81 cities into routes so that every city is visited once and the total distance is as small as possible. Distances are road distances between provinces (`TurkishNetwork.java`).

## How it works

1. Generate 100,000 random solutions and take the best one as the starting point.
2. Run hill climbing for 5,000,000 iterations. Each iteration picks one of five moves at random:
   - swap two cities in a route
   - swap a depot with a city in its route
   - swap two cities between routes
   - move a city to another position in its route
   - move a city to another route
3. If the move lowers the total cost it's kept, otherwise it's thrown away.

Each move is its own class behind a `MoveStrategy` interface (Strategy pattern), so adding a new move doesn't touch the optimizer. Moves work on a deep copy of the solution, so a bad move can just be discarded without touching the current best. The class diagram is in `Pattern_and_UML.pdf`.

With 4 depots and 2 salesmen per depot, the total distance goes from around 51,000 km for the starting solution to 15,084 km after optimization (the result in `solution.json`), about 70% shorter.

## Running

Requires Java 11+ and Maven.

```
mvn package
java -jar target/mTSP.jar -d 4 -s 2 -v
```

| Option | |
|---|---|
| `-d` | number of depots |
| `-s` | salesmen per depot |
| `-v` | print city names instead of indices |
| `-h` | help |

The program prints the initial and final solutions with their costs, and how many times each move improved the solution. The final solution is also written to `solution.json`.

Libraries: [JewelCLI](https://github.com/lexicalscope/jewelcli) for the command-line options, [Gson](https://github.com/google/gson) for the JSON output.
