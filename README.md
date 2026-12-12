# Connecting City Zones with Kruskal’s Algorithm

This Java exercise models roads between six zones, A through F, as weighted edges.

## Walkthrough

Kruskal’s algorithm considers cheaper roads first. Union–find detects when a road would create a cycle. A spanning tree connecting all six zones needs five roads.

## Run with a JDK

If the first line starts with `public import`, remove `public` before compiling.

From the repository root, compile and run [the example](SmartCityKruskalMST.java).

```sh
javac SmartCityKruskalMST.java
java SmartCityKruskalMST
```
